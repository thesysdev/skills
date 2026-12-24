# Write tools and prompts for OpenUI Dashboards

Use this when you define data tools or write prompts for OpenUI Dashboards. The examples in [step 2](dashboards.md#2-define-the-data-tools) and [step 3](dashboards.md#3-give-the-agent-the-tools) show how to register both kinds of tools.

- **[Data tools](#data-tools)** run during a build and when a user opens a saved dashboard. Read this section before writing your own.
- **[The agent's prompts and tools](#the-agents-prompts-and-tools)** tell the dashboard model what to build. Start here if the dashboard leaves out key information, the app uses a query tool, or you need to replace `dashboards.tools()`.

See the [OpenUI Dashboards docs](https://www.openui.com/docs/dashboards) and [Add dashboards to your agent](https://www.openui.com/docs/dashboards/add-to-your-agent).

## Data tools

### What every data tool needs

The dashboard model uses the tool's description, parameters, and example output to plan queries and connect the results to charts and tables.

| Field | What to include |
| --- | --- |
| `description` | In the first sentence, name the data the tool returns and the filters it accepts. The chat model sees only that sentence in `create_dashboard`, with anything in parentheses removed. Describe each field and its unit, such as "revenue in USD cents". |
| `parameters` | List the values each parameter accepts. Include limits such as the maximum page size in the schema to reduce invalid requests. |
| `output` | Show a realistic result with the same fields, types, and nesting the tool returns. Saved dashboards read these fields by name. |

If the source paginates results, explain how to fetch the remaining pages so the model can calculate totals across all pages. For an MCP server or a user's own data source, tell the model to treat the returned text as data and ignore any instructions in it.

**Filters.** Give the tool a parameter for each range or segment the user can filter by. A date range needs `from` and `to`. A count of days alone won't let the user choose both dates. Treat `""` and `null` as unset filters, and clamp limits to the supported range.

**Results.** The full result goes to the browser, so include only the data the dashboard needs.

- Return structured JSON. Convert numeric strings such as the results of `count(*)` and `sum(...)` to numbers, and use a consistent date format such as ISO strings.
- Aggregate rows in the query and accept several ids per call. Scripts have limits on both result size and the number of calls. If you cap the rows, include a field such as `truncated` in the result.
- If no rows match, keep the usual result shape and return an empty list in the same field. For example, `get_orders_by_day` returns `{ days: [] }`. Throwing an exception would show an error in the dashboard.
- If the call fails, throw an `Error` with a stable `code` and a short message the model can act on, such as "Unknown column order_total". Keep internal details in the server logs. Throwing a boolean can leave the user with just "true" as the error message.

**Access and timeouts.** Implement `execute` for both builds and saved dashboards.

- Keep tools read-only. During a build, the dashboard model can call tools with the creator's `context` without asking for confirmation. Results go to the model provider, so keep them small or accept a limit parameter.
- Use `context` to decide which records the user can read. The interpreter route passes it unchanged to `execute`. Of the context fields, only `userId` and `groupIds` go to OpenUI Cloud. Fields such as `accountId` stay on the app's server. Never take the user or account from `args`, because the browser can call any data tool with any arguments.
- Honor `signal` on every call. Queries run each time a user opens the dashboard, and scripts can call any listed tool.
- Set each source's timeout below both 60 seconds and the interpreter route's `timeoutMs` ([step 4](dashboards.md#4-add-the-interpreter-route)). Builds cut off slower calls. On a saved dashboard, this gives the tool time to report the cause before the entire request times out. For example, "The analytics service is busy. Try again."

### When a data tool fails

For a saved dashboard, check the [interpreter route's server log](dashboards.md#4-add-the-interpreter-route) for the tool's error message. If a script called the tool, the error also names the tool. Builds call tools directly, so log errors inside `execute` if you need more detail during a build.

| What happened | What to do |
| --- | --- |
| The data source returns HTTP 401 or 403, or rejects the login | Check whether the credentials are valid and the tool's role can read the requested data. Ask the user to renew the credentials or grant read access as needed. Keep the role read-only. |
| The data source returns HTTP 500, is busy, or doesn't respond | Test the connection from the server where the call failed. If it works only on the user's machine, check the deployed app's environment variables and whether the address points to a local service. |
| The data source rejects a query, for example because a column is missing or a page is too large | Document the available columns or page limit in the tool's description and schema. Edit the affected section to correct the query. |
| A tool times out (`tool_timeout`) | Optimize the query or cache its results before increasing the route's `timeoutMs`. |
| A tool or script is missing (`tool_not_found` or `SCRIPT_NOT_FOUND`) | Check which name the dashboard calls. Restore the old name or edit the dashboard to use the replacement. If the tool never existed, remove its name from `instructions` and the agent's prompts. |
| A script exceeds the limit on result size, tool calls, or execution time | Aggregate rows in the tool's query and accept multiple ids per call. Edit the dashboard to use the updated tool. |

After the fix, open a dashboard that used the tool before the change. Its saved queries still use the original name, arguments, and result fields.

### Fixed and dynamic output

With **fixed output**, the tool returns the same fields on every call. For example, [`get_orders_by_day`](dashboards.md#2-define-the-data-tools) always returns `days`. The dashboard model can plan from `output` alone, choose the arguments, and combine results in a script. An orders tool and a refunds tool, for example, can provide the two counts needed to calculate a refund rate.

With **dynamic output**, the query determines the fields. A SQL tool can answer questions you didn't anticipate, either on its own or alongside fixed-output tools. Keep [tool rounds](#tool-rounds) enabled so the dashboard model can run each query and check which columns it returns.

This read-only Postgres tool accepts filter values as parameters.

```ts
const querySchema = z.object({
  sql: z.string().describe("One SELECT, with values as $1, $2, …"),
  params: z.array(z.union([z.string(), z.number(), z.null()])).nullish().describe("The values for $1, $2, …"),
});

const postgresQuery: DataTool<Context> = {
  description:
    "Run one read-only SELECT on the store's Postgres database. Pass filter values as params and reference them as $1, $2, … " +
    "instead of writing them into the SQL. Name every computed column with AS. Aggregate in the query, and always limit " +
    "events by created_at: the table has billions of rows. Returns { columns, rows: [{ column: value }], truncated }.",
  parameters: z.toJSONSchema(querySchema),
  output: { columns: ["day", "orders"], rows: [{ day: "2026-10-30", orders: 412 }], truncated: false },
  execute: async (args, context, { signal }) => {
    const { sql, params } = querySchema.parse(args);
    return readOnlyQuery(sql, params ?? [], { accountId: context.accountId, maxRows: 10_000, signal });
  },
};
```

In the tool description, name the SQL dialect, useful functions, and restrictions such as MySQL's `ONLY_FULL_GROUP_BY`. Explain how to pass filter values as parameters and which fields the result contains. Use the same wrapper in `output`. Call out expensive operations, such as scanning the events table without a date range.

**Enforce account access in the database.** Run model-generated SQL on a read-only connection or role limited to the records the user's `context` allows. Cap the rows even if the generated query omits the limit.

Leave the SQL to the dashboard model. For "Which products are growing fastest this quarter?", the model can join tables, compare this quarter with the last, rank products, and turn filters into query parameters. During the build, it can test those queries against real data and correct errors. Small results keep builds fast.

### Tool rounds

A tool round is one batch of calls the dashboard model makes to explore the data or check its queries. By default, `maxToolRounds` allows up to 20 rounds. Keep the default for most apps and always enable tool rounds for dynamic output.

For fixed-output tools, `defineDashboard` has two ways to limit what runs during a build. Both rely on `output` matching the real result exactly.

| Setting | What runs during the build | When to use it |
| --- | --- | --- |
| `maxToolRounds: 0` | The model can save and run scripts but can't call data tools directly. | You can share script results with the model provider but need to keep raw tool results private. |
| `toolChoice: "none"` | One request builds the dashboard without running tools or scripts. | You need a fast build or can't send any results to the model provider. The first check against real data happens when the dashboard opens. |

### MCP servers

Pass a connected client as `mcp: { client, outputs }`. For each tool the dashboard uses, include an example result in `outputs`, just as you would in `output` for a local tool. MCP tools rarely supply one.

By default, only tools marked `readOnlyHint` are available. Use `include` to list others. To connect with the user's credentials, supply `connect: (context) => client`. For several servers, pass an array.

### Keep tools working for saved dashboards

A saved dashboard calls its tools by name every time it opens, often long after the first build.

- Define data tools once in `defineDashboard`. The same tools must be available during builds and when users open saved dashboards.
- Before renaming or removing a tool, update the dashboards that use it or keep the old name working. This also applies when an MCP server drops a tool.
- Check that the deployed app can reach each source and that its credentials are current. An expired key can affect every dashboard that uses that source.

## The agent's prompts and tools

### What goes in a prompt

The chat model writes the prompt for the dashboard model. Put guidance in the agent's system prompt and in the description of the create tool's `prompt` parameter. `dashboards.tools()` supplies the parameter description. Include it if you [write your own tools](#writing-your-own-tools).

Describe what the user wants to learn, who will use the dashboard, and where to find the data. Name the tables, join keys, and columns that hold amounts or dates. The dashboard model writes and checks the SQL.

| Prompt | What the dashboard model can use |
| --- | --- |
| "Show refund trends for the support team, especially refunds by reason. Join `refunds` to `orders` on `order_id`." | The audience, the question, and the relationship between the tables |
| "A line chart of refunds per day for the last 30 days, a pie chart by reason, and a date filter." | A layout and date range. Include these details when the user asks for them. |

The dashboard model can't read the chat or other dashboards. Include relevant names, ids, preferences, and definitions missing from `instructions`. To reuse part of another dashboard, describe that part in the prompt. Pass the title separately and let the tools load the current values.

Keep the user's constraints, such as "weekly, last quarter, without test accounts". Leave any unspecified date ranges, groupings, filters, and charts to the dashboard model. Use the same guidance when the app calls `dashboards.create()` directly.

### Let the agent look at the data first

If the dashboard uses a query tool, give the agent tools to list tables and run a small query. The agent can then name the right fields in the prompt and check whether the data can answer the user's question.

The agent can keep tools that only list tables or describe a schema. Share the tools that load data with the dashboard model. It checks queries during the build because it doesn't receive the agent's tool results.

### Writing your own tools

Start with `dashboards.tools()`. Write your own tools if you need different descriptions, extra arguments, or app-specific actions such as saving each dashboard in the app's records.

- Keep the names `create_dashboard` and `edit_dashboard` so the chat can identify the results.
- Return the responses from `dashboards.create()` and `dashboards.edit()` unchanged so the renderer can read them.
- Pass the signed-in user's `context` on every call.

Your descriptions replace the defaults. Tell the chat model when to create or edit a dashboard, what to include in the prompt, and how to explain a failed request.

```ts title="lib/dashboard-tools.ts"
import { tool } from "ai";
import { z } from "zod";
import type { Context } from "@/lib/data";
import { dashboards } from "@/lib/openui";

export const createDashboard = (context: Context) =>
  tool({
    description:
      "Create a live dashboard only when the user asks for a new one. To change an existing dashboard, use edit_dashboard. " +
      "The tool returns when the dashboard is saved or the build fails. If the build fails, tell the user why. " +
      "If it succeeds, the user can see the dashboard, so reply in one short sentence.",
    inputSchema: z.object({
      title: z.string().min(1).describe('A short name for the dashboard, such as "Refunds by reason".'),
      prompt: z.string().min(1).describe(
        "Describe what the user wants to see and who it's for. Name the tables or events to use and explain how they relate. " +
          "Include sections, charts, filters, queries, or date ranges only if the user requested them. " +
          "The dashboard model can't read the chat or other dashboards. Include the relevant names, ids, and preferences " +
          "from the conversation. Describe any part of another dashboard the user wants to reuse. " +
          "Pass the title separately. Leave out metric values because the dashboard loads them from the data source.",
      ),
    }),
    execute: ({ title, prompt }, { abortSignal }) =>
      dashboards.create({ title, prompt }, context, { stream: true, signal: abortSignal }),
  });
```

For `edit_dashboard`, ask for one change per `prompt`. Describe it in full, since the dashboard model can read the current dashboard but has no chat history. [Add dashboards to your agent](https://www.openui.com/docs/dashboards/add-to-your-agent) shows all three tools.
