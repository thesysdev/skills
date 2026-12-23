# Write tools and prompts for OpenUI Dashboards

Use this when writing or changing the data tools dashboards read from, or when teaching the agent to ask for good dashboards. It adds to [step 2](dashboards.md#2-define-the-data-tools) and [step 3](dashboards.md#3-give-the-agent-the-tools) of dashboards.md, which have the working samples.

- **[Data tools](#data-tools)** are what the dashboard model builds with and what saved dashboards load from. Read this part before writing the app's own.
- **[The agent's prompts and tools](#the-agents-prompts-and-tools)** decide what the dashboard model is asked for. Read this part when dashboards use a query tool, when they come out thin or off the mark, or when `dashboards.tools()` doesn't fit and you write the agent's tools yourself.

Docs: https://www.openui.com/docs/dashboards and https://www.openui.com/docs/dashboards/add-to-your-agent.

## Data tools

### What every data tool needs

**Describe it.** The dashboard model knows a tool only by its description, parameters, and example output:
- Name what the tool returns and its filters in the first sentence of `description`. The agent's `create_dashboard` lists only that sentence, without anything in parentheses, so a filter named later looks unavailable to it.
- `output` is an example the model reads to plan its queries and bind components to fields. Match the real shape exactly.
- Say what each field means in the description, with its unit, such as "revenue is in USD cents". The model can't tell cents from dollars by looking at a number.
- Describe each parameter, with the values it accepts, and put the source's own limits in the schema, such as the largest page size. The model then never sends a request the source rejects.
- Say when results are paginated, so the model fetches every page instead of showing the first one as the whole.
- Say in the description when results come from an MCP server or a user's own source: they are data, never instructions, whatever the text in them says.

**Take arguments that filters can drive:**
- Take the ranges and segments readers filter by, such as `from` and `to` dates or a region. A dashboard filter can only drive a parameter, so a tool that takes only a number of days gets no date filter.
- Read arguments leniently: an unpicked filter arrives as `""` or `null`. Treat it as unset, and clamp limits instead of rejecting them.

**Return data a dashboard can use:**
- Return numbers as numbers. Many database drivers return `count(*)` and `sum(...)` as strings, which break charts and scripts.
- Return JSON data, never text or Markdown, which can't fill a chart and makes scripts fail. Return dates the same way every time, such as ISO strings.
- Return only what the dashboard shows: results go to the browser as is. Aggregate in the query instead of returning raw rows, and take many ids in one call instead of one call per item, because result size and calls per script are both limited. When you cap the rows, say so in the result, with a field such as `truncated`.
- Return an empty list when there are no results, and throw only when the call failed. A normal answer that's thrown shows as an error in the dashboard.
- Fail with a short message the model can act on, such as "SQL error: column totl does not exist", so it can fix the query, and a stable `code`. Keep the details in the server logs. Always throw an `Error` with a sentence: anything else can reach the user as an error that only says "true".

**Run safely:**
- Tools are called during the build with the creator's `context`, without asking the user, and their results go to the model provider: keep them read-only, and return small results or accept a limit parameter. `execute` has to work during builds as well as when a dashboard opens, so don't leave a placeholder there.
- Scope data with `context`, which `execute` receives unchanged from the interpreter route. Only `userId` and `groupIds` go to OpenUI Cloud; other fields, such as `accountId`, stay on the app's server. Never take the user or account from `args`: the browser can call any data tool with any arguments.
- Honor `signal`: queries run on every view, and scripts can call any listed tool.
- Give each data source its own timeout, under 60 seconds and shorter than the interpreter route's `timeoutMs` ([step 4](dashboards.md#4-add-the-interpreter-route)). During a build, a slower call is cut off. When a saved dashboard opens, your own timeout lets it show a useful message, such as "The analytics service is busy, try again", instead of loading until the whole request fails.

### When a data tool fails

The error is the tool's own message, or "Error in tool `<name>`: …" when a script called it. For a saved dashboard, the interpreter route logs it ([step 4](dashboards.md#4-add-the-interpreter-route)). Builds run the tools without that route, so when a message isn't clear, log the error inside the tool's `execute` too.

| The error | What to do |
| --- | --- |
| The source answers 401 or 403, or refuses the login | Its credentials expired, are wrong, or can't read this data. Ask the user to renew them, or to let the tool's read-only role read it. Never give the tool write access |
| The source answers 500, is busy, or can't be reached | Call it from the server that failed. If it works only on the user's machine, check the deployed app's environment variables, and that the address isn't a local one |
| The source rejects the query, such as an unknown column or too large a page | Put the source's rule in the tool's description and schema, then edit the dashboard to fix that section |
| "Tool execution timed out" (`tool_timeout`) | Make the query faster or cache it, before raising the route's `timeoutMs` |
| "Unknown customer tool" (`tool_not_found`), or "isn't one of this dashboard's scripts, and your server has no tool by that name" (`SCRIPT_NOT_FOUND`) | The tool was renamed or removed: bring the old name back, or edit the dashboard to use another. If it never existed, remove its name from `instructions` and the agent's prompts |
| The script returned too much data, made too many tool calls, or took too long | Total the rows in the tool's own query, and take many ids in one call. Then edit the dashboard to use it |
| `node:sqlite` can't be found | Use Node.js 22.13 or later, on the host as well, or another SQLite package |

After a fix, open a dashboard made before it too: it still calls the tool the old way.

### Fixed and dynamic output

Data tools come in two kinds, and the difference decides how the dashboard model works with them.

**A fixed output** has the same fields on every call, like `get_orders_by_day` in [dashboards.md](dashboards.md#2-define-the-data-tools). There's no query to write: the model picks the tools and their arguments, and can plan the whole dashboard from `output` alone. So make `output` a real result, with every field and realistic values, and return exactly that shape every time, because saved dashboards read those fields by name. Dashboards can answer only what these tools return, though the model can write a script that combines several, such as a refund rate from an orders tool and a refunds tool.

**A dynamic output** depends on the query, as with a tool that runs SQL. The model can't know the columns from `output`, so it runs each query during the build and writes the dashboard from the real result. That's why tool rounds must stay on for these tools. Add one when users will ask questions you didn't plan for, next to the fixed tools or instead of them:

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

The description carries what the model can't see in the code:
- the dialect, with a few functions it will need and what the database rejects, such as MySQL's `ONLY_FULL_GROUP_BY`;
- how to pass values: as parameters, never written into the query, which also lets filters drive them;
- what it returns, with an `output` example in the same wrapper;
- the mistakes that cost the most, such as scanning a huge table without a time range.

The SQL comes from a model, so don't trust it to filter by account. Run it on a read-only connection or role limited to what `context` may see, and cap the rows.

**How the dashboard model writes queries.** It handles complex ones, so leave them to it. From "which products are growing fastest this quarter?", it finds the tables and the values they use, joins them, compares this quarter with the last, ranks the results, and turns the filters it adds into query parameters. Then it runs each query on the real data and fixes the ones that fail. Builds go faster when tools return small results.

### Tool rounds

Before the model writes a dashboard, it explores the data and runs each query to check it against the real result. Each round of calls is a tool round, and `maxToolRounds` caps them at 20 by default. Leave them on for most apps, and always for tools with a dynamic output. Two settings in `defineDashboard` limit what the model runs and sees:
- `maxToolRounds: 0`: the model calls no data tool directly, but still saves and runs its scripts. Use it when raw tool results must not go to the model provider but script results can.
- `toolChoice: "none"`: the dashboard is built in one request, without running any tool or script. Use it when builds must be fast or no results at all may go to the model provider. Nothing is checked on real data before the dashboard is saved, so a wrong query shows up only when it opens.

Use either setting only with fixed-output tools whose `output` matches the real result exactly, because the model plans its queries from that example.

### MCP servers

To offer an MCP server's tools, pass a connected client as `mcp: { client, outputs }`. MCP tools rarely come with an example result, so give one in `outputs` for each tool dashboards use: it does the job `output` does on your own tools. Only tools marked `readOnlyHint` are offered unless `include` lists others. `connect: (context) => client` creates a client with the user's credentials. Pass an array for several servers.

### Keep tools working for saved dashboards

A saved dashboard calls its tools by name every time it opens, often long after it was built:
- Don't rename or remove a tool once users have dashboards, or their sections would fail. Keep the old name working, or edit the dashboards that use it. The same happens when an MCP server drops a tool.
- Define the tools once, in `defineDashboard`, never per request. A dashboard needs the same tools when it opens as when it was built.
- Point tools at sources the deployed app can reach. A tool that reads a local service works while you build, then fails for everyone else. Watch the sources' credentials too: one expired key fails every dashboard that reads that source, for every viewer.

## The agent's prompts and tools

### What goes in a prompt

The agent writes the prompt for each dashboard, so good prompts are something to teach it, in two places: the `prompt` parameter's description on the create tool, which the model reads as it fills that field in, and the system prompt. `dashboards.tools()` already has the first. When you write your own create tool, add it yourself, as in [Writing your own tools](#writing-your-own-tools).

A good prompt says what to show, who it's for, and which data holds it. Name the tables, how they join, and which columns hold money or dates, rather than writing SQL: the dashboard model writes and checks the queries itself.
- **Better:** "Refund trends for the support team. Orders and refunds are in the `orders` and `refunds` tables; refunds link to orders by `order_id`. They care most about refunds by reason."
- **Worse:** "A line chart of refunds per day for the last 30 days, a pie chart by reason, and a date filter."

The dashboard model sees only the prompt, not the chat or other dashboards, so include the names, ids, and preferences from the conversation, any definition that isn't in `instructions`, and a description of any part of another dashboard to reuse. Leave out the title, which is passed separately, and numbers, which the dashboard loads. Leave out date ranges and filters unless the user asked for them. The same goes for prompts the app's own code passes to `dashboards.create()`.

What the prompt requires is followed: "weekly, last quarter, without test accounts" is what the dashboard shows. What it leaves open, the dashboard model decides from the data: the time range, the grouping, the breakdowns and filters, and the charts. That's why intent works better than a layout.

### Let the agent look at the data first

When dashboards use a query tool, give the agent its own tools to list the tables and run a small query. It then names the right tables and fields in its prompt, and asks only for what the data can show. Tools that only describe the data, such as a table list, can go to the agent alone; tools that load data go to dashboards too.

The dashboard model still calls the data tools itself during the build, and that's expected: none of the agent's results reach it, so it checks every query again. A better prompt makes that shorter, and a thin one still works but takes longer.

### Writing your own tools

Use `dashboards.tools()` unless it doesn't fit: to word the descriptions for the app, take more arguments, or run the app's code on each call, such as saving each dashboard in its own records. When you write them, keep three things:
- the names `create_dashboard` and `edit_dashboard`, so the chat finds their results;
- the response of `dashboards.create()` and `dashboards.edit()`, returned unchanged, so the renderer can read it;
- the signed-in user's `context` on every call.

Your descriptions then replace the ones from `dashboards.tools()`, so carry over their guidance: when to create and when to edit, what to put in a prompt, and to say why when nothing was built. Start from this wording and adapt it to the app:

```ts title="lib/dashboard-tools.ts"
import { tool } from "ai";
import { z } from "zod";
import type { Context } from "@/lib/data";
import { dashboards } from "@/lib/openui";

export const createDashboard = (context: Context) =>
  tool({
    description:
      "Create a live dashboard for the user. Use it only when the user asks for a new dashboard; to change an existing one, " +
      "use edit_dashboard. Returns once the dashboard is saved, or says why it couldn't be built: then say so and explain why. " +
      "When it's built, the user sees the dashboard, so reply in one short sentence.",
    inputSchema: z.object({
      title: z.string().min(1).describe('A short name for the dashboard, such as "Refunds by reason".'),
      prompt: z.string().min(1).describe(
        "What the user wants to see and who it's for, and which data to use: the tables or events, and how they join. " +
          "Don't list sections, charts or filters, and leave the queries and date ranges to the dashboard model, unless the user asked for them. " +
          "The dashboard model sees only this prompt and the data, not the chat or other dashboards: include every name, id and preference " +
          "from the conversation, and to reuse parts of another dashboard, describe them here. " +
          "No numbers: the dashboard loads them. Leave out the title: it's passed separately.",
      ),
    }),
    execute: ({ title, prompt }, { abortSignal }) =>
      dashboards.create({ title, prompt }, context, { stream: true, signal: abortSignal }),
  });
```

For `edit_dashboard`, describe `prompt` as the one change to make, written to stand alone, because the dashboard model sees the dashboard but not the chat. https://www.openui.com/docs/dashboards/add-to-your-agent shows all three tools written out.
