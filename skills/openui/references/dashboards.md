# Build live dashboards

Use this when the user wants an agent that builds dashboards from a chat request: a layout of charts, tables, metrics, and filters that loads fresh data every time it opens. The agent builds a dashboard once. The user then reopens, filters, and refreshes it without another model call.

Docs: https://www.openui.com/docs/dashboards. The server APIs are in `@openuidev/server` (`OpenUIClient`, `defineDashboard`, `openui.artifacts`), and the browser APIs are in `@openuidev/react-ui/cloud` (`OpenUICloudProvider`, `LiveArtifactRenderer`, `useArtifactList`). This page needs `@openuidev/server` 0.9.4 and `@openuidev/react-ui` 0.20.7 or later, because older versions use other field names in the browser hooks. Upgrade an app that has older ones before writing code. For a Python server, see [Use a Python server](#use-a-python-server).

## How it fits together

1. **Set up:** the server defines dashboards once with a component library, a model, and data tools.
2. **Generate:** the agent's `create_dashboard` tool, from `dashboards.tools()`, calls `dashboards.create()` with `{ stream: true }`, so the dashboard shows while it's being built. The first response arrives as soon as the dashboard has an id, and the renderer shows it building, with its steps. The last arrives once the dashboard is saved, and the agent returns it as the tool result. Without `stream`, the call resolves with that last response, once the dashboard is saved or failed.
3. **Render:** the chat mounts `LiveArtifactRenderer` as soon as the tool call starts and passes it the tool result when it arrives, so the user sees the dashboard from the first moment of the build.
4. **Load data:** each time the dashboard opens, the renderer sends its queries to an interpreter route on the app's server. The route runs the data tools, and generated scripts run in OpenUI's JS interpreter, which has no network or file access.
5. **Edit:** the agent's `edit_dashboard` tool calls `dashboards.edit()` with the dashboard's id. Only the parts the prompt describes change.
6. **Read:** the agent's `get_dashboard` tool calls `dashboards.get()` to see what a dashboard shows before explaining or changing it.

Two models are involved. The agent knows the user and the conversation, and decides when to create or edit a dashboard. The **dashboard model**, the `model` in `defineDashboard`, writes the queries, layout, and filters, and calls the data tools during the build to check its queries on real data. It never sees the chat or the agent's system prompt, only the prompt the agent writes, `instructions`, and the data tools, so anything it needs to know has to be in one of those.

## Start a new app

When the user has no app yet, scaffold the dashboards example:

```bash
npx @openuidev/cli@latest create --example assistant-ui-dashboards
```

It builds a chat app whose agent creates dashboards from public data. The chat and the dashboards both use `google/gemini-4-neon-free`, so it runs without credits; `OPENUI_MODEL` and `OPENUI_DASHBOARD_MODEL` change them. Have the user add the API key as in [new-app.md](new-app.md#3-get-the-api-key-before-building), then replace the example's data tools, `instructions` (or `preamble`), and agent system prompt with the user's domain. If the example sets `toolChoice: "none"`, remove it unless every new tool has a fixed output: with it, the dashboard model never runs a query before saving the dashboard.

## Add dashboards to an existing app

Install the packages with the project's package manager:

```bash
npm install @openuidev/server @openuidev/react-ui @openuidev/react-lang @openuidev/dashboard-library
```

`@openuidev/react-ui` re-exports `@openuidev/react-headless`, so the app doesn't need to install it. If the app already lists it, upgrade it along with `react-ui`.

### 1. Define dashboards

```ts title="lib/openui.ts"
import { OpenUIClient } from "@openuidev/server";
import spec from "../generated/spec.json";
import { dataTools } from "./data";

export const openui = new OpenUIClient(); // reads THESYS_API_KEY

export const dashboards = openui.defineDashboard({
  library: spec,
  model: "google/gemini-4-neon-free",
  reasoningEffort: "low",
  tools: dataTools,
  instructions: [
    "An online store. Dashboards are read by the support team and the founders.",
    "Revenue is in USD cents and excludes refunded orders. An active customer ordered in the last 30 days.",
    "Weeks start on Monday.",
  ].join("\n"),
});
```

- `library`: the library's JSON spec. `tools`, `mcp`, or both are required.
- `model`: `provider/model`. Use `google/gemini-4-neon-free`, the recommended dashboard model, unless the user picks another. See https://www.openui.com/docs/gateway/models.
- `instructions`: the business context that goes with every build and edit: what the business does, who reads the dashboards, its terms and how key metrics are calculated, units, currency, and calendar. Look for these in the app's UI text, enums, and schema, and ask the user about a definition you can't find, because the dashboard model would otherwise guess it. They're the same for every user, so leave out anything about one user.
- `promptOptions`: how to build dashboards rather than what the business is, such as "Start every dashboard with a row of KPI cards" in `additionalRules`. Without it, OpenUI's defaults apply, so add it only when the user wants a different style. To build on the library's own `promptOptions`, pass `examples` and `additionalRules` by name: the whole object is refused.
- `maxToolRounds`: how many rounds of tool calls the model may make before it must write the dashboard. Default on OpenUI Cloud: 20. With `0` the model calls no data tool directly, but still saves and runs its scripts.
- `toolChoice`: `"none"` builds in one request, without running any tool or script. Use it when builds must be fast or no results may go to the model provider, and only with tools whose `output` matches the real result exactly, because nothing is checked before the dashboard is saved.
- `reasoningEffort`: how much the model thinks, for models that can: `"minimal"`, `"low"`, `"medium"`, or `"high"`. Use `"low"` unless the user picks another.
- `OpenUIClient` also takes `apiKey`, `baseUrl`, and `appId` (separates apps that share one key). Dashboards belong to the client's app: a client without `appId` only reaches dashboards made without one, so keep `appId` once users have dashboards made with it.

Generate the spec from a file that re-exports the library, and run it before `dev` and `build`:

```ts title="lib/dashboard-library.ts"
export { library } from "@openuidev/dashboard-library";
```

```json title="package.json"
{
  "scripts": {
    "generate": "openui generate lib/dashboard-library.ts --spec --out generated/spec.json",
    "predev": "npm run generate",
    "prebuild": "npm run generate"
  }
}
```

Start with `@openuidev/dashboard-library`. To use the app's own design system, build an OpenUI library ([component-library.md](component-library.md)), generate its spec the same way, and pass the same library to the renderer.

### 2. Define the data tools

A data tool is a server function that returns JSON:

```ts title="lib/data.ts"
import type { DataTool } from "@openuidev/server";
import { z } from "zod";

const ordersByDay = z.object({
  from: z.string().nullish().describe("First day to include, as YYYY-MM-DD. Default: 30 days ago."),
  to: z.string().nullish().describe("Last day to include, as YYYY-MM-DD. Default: today."),
  status: z.enum(["paid", "refunded", "all", ""]).nullish().describe("Default: all."),
});

type Context = { userId: string; accountId: string };

export const dataTools: Record<string, DataTool<Context>> = {
  get_orders_by_day: {
    description: "Order count and revenue per day between two dates, filterable by status: paid, refunded or all. Newest last; revenue is in USD cents.",
    parameters: z.toJSONSchema(ordersByDay),
    output: {
      days: [
        { date: "2026-10-30", orders: 412, revenue: 3_840_500 },
        { date: "2026-10-31", orders: 398, revenue: 3_712_000 },
      ],
    },
    execute: async (args, context, { signal }) => {
      const { from, to, status } = ordersByDay.parse(args);
      return {
        days: await db.ordersByDay({
          from: from || daysAgo(30),
          to: to || today(),
          status: status || "all",
          accountId: context.accountId,
          signal,
        }),
      };
    },
  },
};
```

- Name what the tool returns and its filters in the first sentence of `description`. The agent's `create_dashboard` lists only that sentence, without anything in parentheses, so a filter named later looks unavailable to it.
- `output` is an example the model reads to plan its queries and bind components to fields. Match the real shape exactly.
- Tools are called during the build with the creator's `context`, without asking the user, and their results go to the model provider: keep them read-only, return small results or accept a limit parameter, and answer within 60 s. A slower call is cut off.
- Take the ranges and segments readers filter by, such as `from` and `to` dates or a region. A dashboard filter can only drive a parameter, so a tool that takes only a number of days gets no date filter.
- Read arguments leniently: an unpicked filter arrives as `""` or `null`. Treat it as unset, and clamp limits instead of rejecting them.
- Scope data with `context`, which `execute` receives unchanged from the interpreter route. Never take the user or account from `args`: the browser can call any data tool with any arguments.
- Return numbers as numbers. Many database drivers return `count(*)` and `sum(...)` as strings, which break charts and scripts.
- Return only what the dashboard shows: results go to the browser as is.
- Honor `signal`: queries run on every view, and scripts can call any listed tool.
- Don't rename or remove a tool once users have dashboards. A saved dashboard calls its tools by name every time it opens, so its sections would fail.
- Type the context with `defineDashboard<Context>()` and `DataTool<Context>`.

Tools with a fixed output can answer only what they return. When users will ask questions you didn't plan for, add a query tool, such as one that runs SQL, and let the dashboard model write the queries. In its description, name the dialect, the tables, how to pass values as parameters, and the costly mistakes, such as scanning a huge table without a time range. The SQL comes from a model, so don't trust it to filter by account: run it on a read-only connection or role limited to what `context` may see, and cap the rows.

To offer an MCP server's tools, pass a connected client as `mcp: { client, outputs }`. Only tools marked `readOnlyHint` are offered unless `include` lists others. `connect: (context) => client` creates a client with the user's credentials. Pass an array for several servers.

### 3. Add the interpreter route

```ts title="app/api/interpreter/route.ts"
import { OpenUIApiError, ToolExecutionError } from "@openuidev/server";
import { dashboards } from "@/lib/openui";
import { getSession } from "@/lib/auth"; // the app's session lookup

export async function POST(request: Request) {
  const session = await getSession(request);
  if (!session) return new Response("Unauthorized", { status: 401 });

  try {
    const result = await dashboards.interpreter.execute(
      await request.json(),
      { userId: session.user.id, groupIds: session.user.teamIds },
      { signal: request.signal },
    );
    return Response.json({ result });
  } catch (error) {
    const known = error instanceof ToolExecutionError || error instanceof OpenUIApiError;
    return Response.json(
      {
        error: {
          code: known ? error.code : "internal_error",
          message: error instanceof Error ? error.message : String(error),
        },
      },
      { status: known ? (error.status ?? 500) : 500 },
    );
  }
}
```

Without this route, dashboards render but load no data. `timeoutMs` (default 60000) sets the total time budget.

### 4. Add the frontend token route and provider

```ts title="app/api/frontend-token/route.ts"
import { OpenUIApiError } from "@openuidev/server";
import { openui } from "@/lib/openui";
import { getSession } from "@/lib/auth";

export async function POST(request: Request) {
  const session = await getSession(request);
  if (!session) return new Response("Unauthorized", { status: 401 });

  try {
    const token = await openui.createFrontendToken(
      { userId: session.user.id, groupIds: session.user.teamIds },
      { signal: request.signal },
    );
    return Response.json(token, { headers: { "Cache-Control": "private, no-store" } });
  } catch (error) {
    const status = error instanceof OpenUIApiError ? (error.status ?? 500) : 500;
    return Response.json({ error: "Could not create a frontend token." }, { status });
  }
}
```

Return the token object unchanged. Wrap the part of the app that shows dashboards:

```tsx title="app/providers.tsx"
"use client";

import { OpenUICloudProvider } from "@openuidev/react-ui/cloud";

export function Providers({ children }: { children: React.ReactNode }) {
  return <OpenUICloudProvider token="/api/frontend-token">{children}</OpenUICloudProvider>;
}
```

When the token route needs custom headers, such as an `Authorization` header, pass `token` as an async function that fetches the route and returns the token string.

### 5. Give the agent the tools

The dashboard tools run the build inside the chat request until the dashboard is saved, with or without `stream`, so the route needs a timeout long enough for it. `maxDuration` is how Vercel sets it; other hosts have their own setting:

```ts title="app/api/chat/route.ts"
// The dashboard tools run the build inside this request; give it time to finish.
export const maxDuration = 300;
```

`dashboards.tools()` returns `create_dashboard`, `edit_dashboard`, and `get_dashboard`, with descriptions tuned for the model. Build them per request with the signed-in user. With the Vercel AI SDK, pass `stream: true` and the request's signal, and add them to the agent's tools:

```ts title="app/api/chat/route.ts"
import { convertToModelMessages, stepCountIs, streamText } from "ai";

const tools = await dashboards.tools(
  { userId: session.user.id, groupIds: session.user.teamIds },
  { stream: true, signal: request.signal },
);

const result = streamText({
  model,
  system,
  messages: await convertToModelMessages(messages),
  tools: { ...tools, ...appTools },
  stopWhen: stepCountIs(5), // without it, the model never replies after the tool call
});
```

With `stream: true`, create and edit yield two responses:
- the first as soon as the dashboard has an id ("Started…" for a new dashboard), so the renderer shows it building;
- the last, "Created…", "Edited…", or "Couldn't…", once it's saved or failed.

The model reads the last one, which also says whether the build failed. `signal` stops a build when the chat request ends.

Frameworks that can't stream tool output take the tools without `stream`. The call resolves with the last response, once the dashboard is saved or failed, so it also says whether the build failed. For each tool `t`:
- **LangChain or LangGraph:** `tool(t.execute, { name: t.name, description: t.description, schema: t.inputSchema })`.
- **Mastra:** `createTool({ id: t.name, description: t.description, inputSchema: t.inputSchema, execute: t.execute })`.
- **OpenAI SDK:** declare `{ type: "function", function: { name: t.name, description: t.description, parameters: t.inputSchema } }`. Answer each call with `{ role: "tool", tool_call_id, content: await tools[name].execute(JSON.parse(args)).catch((e) => e.message) }`. The `.catch` hands a thrown error to the model; without it, the error ends the chat request.

What `execute` returns:
- **create and edit:** OpenUI Cloud's response, followed by a one-line reply reminder for the model. The renderer reads the response and ignores the reminder.
- **get:** the dashboard's `name`, `content`, and `isEditable` as JSON, read as the user. A dashboard they can't open throws `OpenUIApiError` with status 404.

A failed build returns its "Couldn't…" message. Other refusals, such as a busy dashboard, throw OpenUI Cloud's `OpenUIApiError` as is.

Keep the agent's existing model and tools. If that model is a paid Gateway model and the user has no credits or provider key, it is refused: see [models-and-credits.md](models-and-credits.md#no-credits-insufficient_balance). The free model for dashboards is `google/gemini-4-neon-free`.

The tool result must reach the browser. Check the stream format in [artifacts.md](artifacts.md#use-a-stream-that-carries-tool-results): Chat Completions SSE does not carry tool results.

The tool descriptions carry the guidance the model needs:
- create only when asked, and "it" means the latest dashboard;
- describe what to show and who it's for, with no numbers, and leave the layout, queries, and filters to the dashboard model;
- reply in one sentence.

`create_dashboard` also lists the data tools dashboards can show, taken from `defineDashboard`. The agent's system prompt needs little more about dashboards:
- **Don't tell the agent to list sections, charts, or filters**, and remove existing guidance that does. The dashboard model builds what's listed and little else, so a listed layout gives a thinner dashboard.
- **Let the agent look at the data first.** When dashboards use a query tool, give the agent its own tools to list the tables and run a small query. It then names the right tables and fields in its prompt, and the build spends less time looking for them.
- **Keep business terms in `instructions`**, because the dashboard model doesn't see the agent's system prompt.

### 6. Render the tool result

```tsx
import { library } from "@openuidev/dashboard-library";
import { LiveArtifactRenderer } from "@openuidev/react-ui/cloud";

if (part.type === "tool-create_dashboard" || part.type === "tool-edit_dashboard") {
  const response = part.state === "output-available" ? (part.output as string) : undefined;
  // isRunning: the chat is still streaming this message. A call that failed or was stopped has no dashboard to wait for.
  if (part.state === "output-error" || (!response && !isRunning)) {
    return <p key={part.toolCallId}>Couldn't build the dashboard.</p>;
  }
  return (
    <LiveArtifactRenderer
      key={part.toolCallId}
      response={response}
      library={library}
      interpreter={interpreter} // { url: "/api/interpreter" }, defined outside the component
    />
  );
}
```

- Mount the renderer as soon as the call starts. Without a `response`, it shows that the dashboard is on its way, so the user isn't left with an empty chat until the first response.

- With the streamed tools, `output-available` fires for the first response and again for the last one. Keep `key={part.toolCallId}` so the same renderer gets each one.
- Until the dashboard starts streaming, the renderer says what the build is doing: "Reading your data" while the model calls tools, "Preparing your data" while it saves scripts.
- Default: a card in the chat that opens the dashboard under it.
- Side panel: pass the panel's element as `renderInHtmlElement`.
- In place: `preview={false}`, for a full page or an app-managed panel.
- `id` replaces `response` to open a saved dashboard.
- Slots (`Preview`, `Chrome`, `ChromeTitle`, `EditedNotice`, `Content`, `Loading`, `Error`, …) are passed as children to change or replace each part. `useArtifactRenderer()` inside a slot returns `isStreaming`, `isFetching`, `error`, `retry`, `isOwner`, `isEditable`, and `justUpdated`.
- Data sources: `enableProvenance` adds a Sources button and an inspect toggle to the bar. Clicking a number or a component shows the query behind it, its result, and the formula in between.
- An open dashboard checks for changes every 30s (`pollInterval` on `OpenUICloudProvider` or the renderer, at least 3s, `false` to turn off): a new version (a save, or an AI edit as it generates) streams in live with filters kept, a rename or access change updates the title, `isOwner` and `isEditable`, and a delete or unshare clears it, shows an error and drops it from lists (it comes back if shared again). Hide Edit and Share from `useArtifactRenderer().isEditable` so they react live.
- `ThemeProvider` from `@openuidev/dashboard-library` sets `"light"` or `"dark"` mode. See [theming.md](theming.md) for the app's own theme.

Save the tool result with the message. The card renders again when the chat reloads, with the latest version.

## List saved dashboards

```tsx
import { useArtifactList } from "@openuidev/react-ui/cloud";

const { artifacts, isLoading, error, hasMore, loadMore, refresh } = useArtifactList({
  filter: { kind: "dashboard" }, // also name, pinned, isOwner, limit
});
```

Each item has `id`, `name`, `kind`, `updatedAt`, `pinned` (by this user), `isOwner`, and `isEditable`; editors also get `shares`. The list holds the user's own dashboards and the ones shared with them: `isOwner: true` keeps only theirs, `false` only shared ones. Open one with `<LiveArtifactRenderer id={id} … />`. A dashboard joins the list as soon as its build starts, and shows there by itself once a renderer opens it. If the build fails, the dashboard is deleted and leaves the list on the next refresh. Pins are per user.

Actions have their own hooks, each returning `isPending` and `error` for its last call:

| Hook | Returns |
| --- | --- |
| `useArtifactPin()` | `pin(id)` |
| `useArtifactUnpin()` | `unpin(id)` |
| `useArtifactUpdate()` | `update(id, { name })`, which renames the dashboard |
| `useArtifactDelete()` | `deleteArtifact(id)` (owner only) |

The actions update every list and renderer right away and revert if the request fails. After pinning or unpinning across separate pinned and unpinned lists, `refresh` both. A deleted dashboard can't be restored: add a confirmation step before `deleteArtifact`. Show delete only when `isOwner`, and rename only when `isEditable` (see [Share dashboards](#share-dashboards)).

## Share dashboards

A dashboard is private to the user who made it. Its owner, and users it's shared with to edit, can share it with a user (`{ type: "user", id }`, the id passed as `userId`) or a group (`{ type: "group", id }`: every user whose `groupIds` include it), at `view` or `edit` access. Groups are the app's own: pass the user's groups as `groupIds` next to `userId` on the frontend token and in every server call, for example `{ userId: session.user.id, groupIds: session.user.teamIds }`. There's no "everyone" share: share with a group everyone is in.

```tsx
import { useArtifactShare, useArtifactShares, useArtifactUnshare } from "@openuidev/react-ui/cloud";

const { shares, isLoading, error, refresh } = useArtifactShares(id);
const { share } = useArtifactShare();
const { unshare } = useArtifactUnshare();

await share(id, { type: "group", id: "team:sales", access: "view" });
await unshare(id, { type: "group", id: "team:sales" });
```

- Data tools run with the viewer's own `context`, so a shared dashboard shows each viewer their own data.
- Show delete only when `isOwner`, and rename, edit and share only when `isEditable`. A user who can open a dashboard but lacks the access gets 403 `insufficient_access`. One who can't open it gets 404, as if it didn't exist.
- Shares are part of the dashboard, and only users with `isEditable` see them. For others, `shares` is empty and changes fail.
- Sharing with a target that's already shared changes its access. Sharing with the owner is refused.
- Anyone who can share can remove any share, including their own, which is how an editor leaves a dashboard.
- Removing a share takes effect on the next request, and unpins the dashboard for users who pinned it only through that share.
- Groups ride on the frontend token, so a user removed from a group keeps its dashboards until their next token (up to 15 minutes).

| Limit | Value | Error |
| --- | --- | --- |
| Groups per user (`groupIds`) | 10 | 400 `invalid_input` |
| Length of a user or group id | 1–64 characters | 400 `invalid_input` |
| Shares per dashboard | 100, at most 10 of them groups | 409 `share_limit_reached` |
| Pins per user | 500 | 409 `pin_limit_reached` |

## Manage dashboards from the server

Use `openui.artifacts` where there's no browser: a route handler, a background job, an admin tool.

```ts title="app/api/dashboards/route.ts"
import { openui } from "@/lib/openui";
import { getSession } from "@/lib/auth"; // your session lookup

export async function GET(request: Request) {
  const session = await getSession(request);
  if (!session) return new Response("Unauthorized", { status: 401 });

  const page = await openui.artifacts.list({
    userId: session.user.id,
    groupIds: session.user.teamIds,
    kind: "dashboard",
    signal: request.signal,
  });
  return Response.json(page.data.map(({ id, name, updatedAt }) => ({ id, name, updatedAt })));
}
```

- `openui.artifacts` has `list`, `get`, `update`, `delete`, `pin`, `unpin`, `share`, and `unshare`.
- **With `userId`** (and the user's `groupIds`), a call acts as that user and gets what their frontend token would. The client also sends its `appId`.
- **Without `userId`**, it acts as the org: it reads, renames, shares, and deletes every user's dashboards. It has no pins, so `pin` and `unpin` need a `userId`.
- The server and the browser hooks use the same field names, such as `name` and `kind`. In the hooks, `title`, `type`, and the `search` filter are the old names: they still work, but are deprecated.
- Without the SDK, pass `?user_id=…&app_id=…&group_ids=…` (repeat `group_ids`) on `/v1/artifacts` routes. A `user_id` in the body is ignored, and the call runs as the org.

## Auto-refresh and filters

The dashboard model adds filters that fit the data by itself. When the user wants a particular filter or a refresh, put it in the `create_dashboard` prompt or an edit, for example "refresh the open tickets every minute" or "add a status filter". Filters and refreshes reload data through the interpreter route without a model call.

## Use a Python server

`openui-server` on PyPI is `@openuidev/server` in Python, so don't port the JavaScript code. It needs Python 3.11 or later, and this page needs 0.9.4 or later. The browser side stays React, and generating the library spec still needs Node: point `--out` at a path the Python server ships with.

The steps above are the same, with Python names:

```python title="app/openui.py"
import json

from openui_server import DataTool, OpenUIClient

openui = OpenUIClient()  # reads THESYS_API_KEY

with open("generated/spec.json") as spec:
    library = json.load(spec)

dashboards = openui.define_dashboard(
    library=library,
    model="google/gemini-4-neon-free",
    reasoning_effort="low",
    tools={
        "get_orders_by_day": DataTool(
            description="Order count and revenue per day between two dates. Revenue is in USD cents.",
            parameters=ORDERS_BY_DAY_SCHEMA,  # JSON Schema
            output={"days": [{"date": "2026-10-30", "orders": 412, "revenue": 3_840_500}]},
            execute=get_orders_by_day,  # (args, context) -> JSON data
        )
    },
    instructions="An online store. Revenue is in USD cents and excludes refunded orders.",
)

context = {"user_id": session.user_id, "group_ids": session.team_ids}

token = openui.create_frontend_token(**context)  # the frontend token route
result = dashboards.interpreter.execute(body, context)  # the interpreter route; return {"result": result}
tools = dashboards.tools(context)  # the agent's tools: name, description, input_schema, execute
page = openui.artifacts.list(**context, kind="dashboard")
```

- Build the context, the token, and the tools inside each request, from the session, as in the TypeScript steps.
- `OpenUIClient` is for sync code. In FastAPI, declare its routes with `def` rather than `async def`, so a build doesn't block every other request. `AsyncOpenUIClient` has the same calls, awaited, and MCP servers need it.
- `execute` gets no `signal`, so give each data source its own timeout, under 60 seconds. Return plain JSON data: convert `Decimal` to a number and dates to ISO strings.
- Errors are `OpenUIApiError` and `ToolExecutionError`, with `code`, `message`, and `status`. Return them from the interpreter route in the same shape as above.
- Full reference: https://www.openui.com/docs/api-reference/server-python.

## Rules

- **Take `userId` and `groupIds` from the session**, never from the request body. Pass the same values everywhere: `create`, `edit`, `get`, `interpreter.execute`, `createFrontendToken`, and any `openui.artifacts` call made for a user.
- **Give the agent `get_dashboard` from `dashboards.tools()`, never `openui.artifacts`.** The model picks the id, so its reads must run as the signed-in user. `openui.artifacts` without a `userId` reads any dashboard in the org.
- **A dashboard always has a user.** `create`, `edit`, `get`, and the interpreter refuse a context without `userId`. OpenUI Cloud answers a dashboard request from the API key alone with 400 `needs_user`.
- **Treat the `create` and `edit` response as opaque.** Return it unchanged as the tool result, and pass it unchanged to `LiveArtifactRenderer`. Don't parse it or build it by hand.
- **One edit at a time.** While a dashboard is being created or edited, `edit` throws `OpenUIApiError` with status 409; it isn't queued. The tool throws it. The AI SDK, LangChain and Mastra hand its message to the model; with the OpenAI SDK there's no framework, so catch it yourself. The model can then ask the user to try again.
- **Use one library on both sides.** The spec passed to `defineDashboard` and the `library` passed to the renderer must come from the same library and version. Regenerate the spec after changing the library.
- **Keep `THESYS_API_KEY` on the server.** The browser uses only the frontend token. The user creates the key (see [SKILL.md](../SKILL.md#never-handle-api-keys)).
- **Keep numbers out of prompts.** Dashboards load data through tools; numbers in a prompt go stale.

## Verify

1. The spec generates, and the app builds.
2. Asking for a dashboard calls `create_dashboard` with a prompt that lists no sections, charts, or filters the user didn't ask for: the card appears at once, shows the build steps, then the dashboard fills in, and the chat route doesn't time out.
3. The dashboard shows data, and the interpreter route returns `{ result }` with no errors in the server log.
4. A follow-up ("add a table of the largest orders") calls `edit_dashboard` with the same id, and the open dashboard updates.
5. After a reload, the chat shows the dashboard again, and it appears in `useArtifactList`.
6. A second user can't open the first user's dashboard unless it's shared with them or one of their groups. A viewer can't rename, edit or delete it (403). Removing the share hides it from them on their next request and drops any pin they made through it.
7. `get_dashboard` returns a dashboard for its owner and 404 for a user it isn't shared with. `openui.artifacts.list({ userId })` matches that user's `useArtifactList`.
