# Build with OpenUI Dashboards

OpenUI Dashboards is the part of OpenUI Cloud that builds, stores, and serves live dashboards. On these pages, "a dashboard" means one made with it, not a page you code by hand or the Thesys Console.

Use this when the user wants an agent that builds dashboards from a chat request: a layout of charts, tables, metrics, and filters that loads fresh data every time it opens. The agent builds a dashboard once. The user then reopens, filters, and refreshes it without another model call.

Docs: https://www.openui.com/docs/dashboards. The server APIs are in `@openuidev/server` (`OpenUIClient`, `defineDashboard`, `openui.artifacts`), and the browser APIs are in `@openuidev/react-ui/cloud` (`OpenUICloudProvider`, `LiveArtifactRenderer`, `useArtifactList`). This page needs `@openuidev/server` 0.9.4 and `@openuidev/react-ui` 0.20.7 or later, because older versions use other field names in the browser hooks. Upgrade an app that has older ones before writing code. For a Python server, read [dashboards-python.md](dashboards-python.md) as well: the steps are the same, with Python names.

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

It builds a chat app whose agent creates dashboards from public data. The chat and the dashboards both use `google/gemini-4-neon-free`, so it runs without credits; `OPENUI_MODEL` and `OPENUI_DASHBOARD_MODEL` change them. Have the user add the API key as in [new-app.md](new-app.md#3-get-the-api-key-before-building). This example keeps its key in `.env.local`, so run the command with `--file .env.local`. Then replace the example's data tools, `instructions` (or `preamble`), and agent system prompt with the user's domain. If the example sets `toolChoice: "none"`, remove it unless every new tool has a fixed output: with it, the dashboard model never runs a query before saving the dashboard.

Give the app its own `appId` too, where the example creates its client in `src/lib/openui.ts`: `new OpenUIClient({ baseUrl, appId: "coffee-shop" })`. The example has no sign-in, so every app made from it uses the same demo user, and without an `appId` the saved list also shows dashboards that other apps made with the same account. Set it before the first dashboard is made, because dashboards made without it no longer show once it's there.

## Add dashboards to an existing app

Get the API key first. Dashboards are built and stored in OpenUI Cloud, so they need `THESYS_API_KEY` even when the app's chat calls OpenAI, Anthropic, or Google directly with its own key. If the key is missing, ask the user how they want to create it, as in [quickstart.md](quickstart.md#4-api-key-before-any-build-or-integration-code), and wait for it before building: without it, every dashboard call fails with `missing_api_key`. The key is free to create, and so is the default dashboard model.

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
    'Show money in US dollars: {type: "currency", currency: "USD"}.',
    "Weeks start on Monday.",
  ].join("\n"),
});
```

- `library`: the library's JSON spec. `tools`, `mcp`, or both are required.
- `model`: `provider/model`. Use `google/gemini-4-neon-free`, the recommended dashboard model, unless the user picks another. See https://www.openui.com/docs/gateway/models. This model is separate from the chat's, and needs its own way to pay: a provider key the user added (BYOK) covers only that provider's models. With an OpenAI key, for example, the chat can run on `openai/*`, but a paid `google/*` dashboard model still needs credits or a Google key. When the chat works and every dashboard fails, check this first ([models-and-credits.md](models-and-credits.md)).
- `instructions`: the business context that goes with every build and edit: what the business does, who reads the dashboards, its terms and how key metrics are calculated, units, currency, calendar, and quirks in the data. Look for these in the app's UI text, enums, and schema, and ask the user about a definition you can't find, because the dashboard model would otherwise guess it. They're the same for every user, so leave out anything about one user or one request: that goes in the prompt.
- `promptOptions`: how to build dashboards rather than what the business is. It has three fields: `preamble` (the prompt's opening line), `examples` (example dashboards in OpenUI Lang, as strings), and `additionalRules` (house rules, such as "Start every dashboard with a row of KPI cards"). Without it, OpenUI's defaults apply, so add it only when the user wants a different style. To build on the library's own `promptOptions`, pass `examples` and `additionalRules` by name: the whole object is refused.
- `maxToolRounds` and `toolChoice`: how much the model may explore the data before it writes the dashboard. The defaults suit most apps, so read [Tool rounds](dashboards-tools.md#tool-rounds) before changing either.
- `reasoningEffort`: how much the model thinks, for models that can: `"minimal"`, `"low"`, `"medium"`, or `"high"`. Use `"low"` unless the user picks another.
- `OpenUIClient` also takes `apiKey`, `baseUrl`, and `appId` (separates apps that share one key). If you change `baseUrl`, set the same origin as `apiBaseUrl` on `OpenUICloudProvider`, or the browser looks for dashboards in the wrong place. Dashboards belong to the client's app: a client without `appId` only reaches dashboards made without one, so keep `appId` once users have dashboards made with it.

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

export type Context = { userId: string; groupIds?: string[]; accountId: string };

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

Type the context with `defineDashboard<Context>()` and `DataTool<Context>`.

**Before you write the tools, read [Data tools](dashboards-tools.md#data-tools) in dashboards-tools.md.** The dashboard model knows a tool only by its description, parameters, and example output, so how you write them decides how good the dashboards are. That part covers describing a tool, SQL and other query tools, MCP servers, how much the model explores the data before it builds, and keeping saved dashboards working. These matter most:

- Make `output` match the real result exactly, and say the unit of every number in the description. The model plans from both.
- Return numbers as numbers and data as JSON. Text, or a number sent as a string, breaks charts.
- Accept `""` and `null` for any filter, because that's how an unpicked filter arrives.
- Keep tools read-only, and limit the data with `context`, never `args`: the browser can call any data tool with any arguments.
- Don't rename or remove a tool once users have dashboards. A saved dashboard calls its tools by name every time it opens.

### 3. Give the agent the tools

The dashboard tools run the build inside the chat request until the dashboard is saved, with or without `stream`, so the route needs a timeout long enough for it. `maxDuration` is how Vercel sets it; other hosts have their own setting:

```ts title="app/api/chat/route.ts"
// The dashboard tools run the build inside this request; give it time to finish.
export const maxDuration = 300;
```

`dashboards.tools()` returns `create_dashboard`, `edit_dashboard`, and `get_dashboard`, with descriptions tuned for the model. Build them per request with the signed-in user from the app's session, and pass every field the data tools read from `context`, such as `accountId` here. With the Vercel AI SDK, pass `stream: true` and the request's signal, and add them to the agent's tools:

```ts title="app/api/chat/route.ts"
import { convertToModelMessages, stepCountIs, streamText } from "ai";
import { dashboards } from "@/lib/openui";

const tools = await dashboards.tools(
  { userId: session.user.id, groupIds: session.user.teamIds, accountId: session.user.accountId },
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
- the last, once the build ends: "Created…" or "Edited…" when it's saved, "Didn't create…" or "No changes to…" when the dashboard model says why it can't do it, and "Couldn't…" when it failed.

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

#### When the dashboard model says no

Sometimes the dashboard model answers in words instead of building, for example when no data tool has the data. The response is then "Didn't create the dashboard: <its reason>", or "No changes to the dashboard: <its reason>" for an edit, which leaves the dashboard as it was. This is a normal result, not an error.

Hand it to the agent's model as it is, like any other response, so the agent can explain the reason to the user and say what would help. Don't replace it with a general "something went wrong", shorten it, or retry the same prompt. If you wrote the agent's tools or system prompt yourself, tell the agent to do this: a rule such as "always reply in one short sentence" is only for dashboards that were built.

When the reason is missing data, add a data tool that returns it, then ask again.

"Created…" and "Edited…" can also end with "Check its data: …". The dashboard is saved, but a data tool or script it uses failed or came back empty in its last run: see [When a data tool fails](dashboards-tools.md#when-a-data-tool-fails).

#### When a build or edit fails

The "Couldn't…" message often comes without an error `type`, so go by its words, and show them to the user as they are:

| The message says | What to do |
| --- | --- |
| Credits, a limit, an API key, or "There was an error from your BYOK provider" | Follow [SKILL.md](../SKILL.md#send-api-errors-to-the-place-that-fixes-them), for the dashboard model rather than the chat's |
| "The model didn't return a usable dashboard" | Try once more. If it fails again, the dashboard may be too large for one reply: create a smaller one, then add the other sections with edits, one at a time. Or suggest a stronger dashboard model |
| "dashboard scripts are invalid" | A script still failed after a repair, often because a data tool failed when the model tested it. If the message names a tool, [fix that tool](dashboards-tools.md#when-a-data-tool-fails) first, then build again |
| "terminated", or "stream ended before the build did" | The connection dropped. Try again. If it keeps happening at about the same time into the build, raise the route's time limit |
| "Internal server error" | Try once more. If it still fails, give the user the time and the dashboard's id to report |
| "Managed openui config …" | The component library is missing or in the wrong form. Build with `defineDashboard`, which sends it, never by calling the dashboard API by hand. If the app already does, upgrade `@openuidev/server` and generate the spec again |

#### What the agent needs to know

The tool descriptions carry the guidance the model needs:
- create only when asked, and "it" means the latest dashboard;
- describe what to show and who it's for, with no numbers, and leave the layout, queries, and filters to the dashboard model unless the user asked for them;
- reply in one sentence, or, when nothing was built or changed, say so and why.

`create_dashboard` also lists the data tools dashboards can show, taken from `defineDashboard`. The agent's system prompt needs little more about dashboards:
- **Tell the agent not to list sections, charts, or filters unless the user asked for them**, and remove existing guidance that says to list them. The dashboard model builds what's listed and little else, so a layout the agent made up gives a thinner dashboard. A layout the user did ask for belongs in the prompt.
- **Help the agent find older dashboards.** It knows the ids from its own chat only. To let users change a dashboard from an earlier one, give the agent a tool that lists the user's dashboards with `openui.artifacts.list`, passing the `userId` and `groupIds` from the session: without them, the call lists every dashboard in the org.
- **Keep business terms in `instructions`**, because the dashboard model doesn't see the agent's system prompt.
- **Ask for what to show and who it's for, not a layout.** The dashboard model sees only the prompt, not the chat, so the prompt has to carry every name, id, and preference from the conversation.

[The agent's prompts and tools](dashboards-tools.md#the-agents-prompts-and-tools) in dashboards-tools.md has examples of good and bad prompts. Read it when dashboards use a query tool, because the agent then does better with its own tools to look at the data first, and when `dashboards.tools()` doesn't fit and you write the tools yourself.

### 4. Add the interpreter route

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
      // Everything the data tools read from `context`, not only the ids OpenUI needs.
      { userId: session.user.id, groupIds: session.user.teamIds, accountId: session.user.accountId },
      { signal: request.signal },
    );
    return Response.json({ result });
  } catch (error) {
    // The browser gets the error too, but only this line puts it in the server log.
    if (!request.signal.aborted) console.error("[dashboards] data load failed", error);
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

Without this route, dashboards render but load no data. Keep the `console.error` line, and return `code` and `message` unchanged: they say which tool failed and why, and the renderer reads `code` to reload a dashboard that changed. When a section shows an error or no data, the dashboard itself is usually fine, so don't rebuild it: read the logged error and [fix the data tool](dashboards-tools.md#when-a-data-tool-fails). Pass the same `context` here as to the agent's tools in [step 3](#3-give-the-agent-the-tools), with every field the data tools read: a missing `accountId` would leave a query without its account filter.

`timeoutMs` (default 60000) sets the total time budget for a request, tools included. Set it a little above the slowest script with caches empty, and raise the route's own limit to match. Too low, and sections fail when a source is slow; too high, and a stuck source keeps a section loading. Builds don't use this setting.

"The dashboard changed since it was shown" (`ARTIFACT_VERSION_MISMATCH`) means that an edit was saved while the page was open. `LiveArtifactRenderer` reloads by itself; a page that doesn't use it has to load the dashboard again.

### 5. Add the frontend token route and provider

#### The API key and the frontend token

The browser opens, lists, and shares dashboards by calling OpenUI Cloud directly, so it needs its own credential. For dashboards, the two work like this:

| | API key | Frontend token |
| --- | --- | --- |
| Runs in | The app's server, as `THESYS_API_KEY` | The browser |
| Acts as | Whichever user the call passes as `userId`, or the whole org when an `openui.artifacts` call passes none | The one user it was made for |
| Used for | Creating and editing dashboards, loading their data, admin tools | Showing, listing, and sharing dashboards |
| Lasts | Until it's revoked | 15 minutes, and the provider gets a new one by itself |

The API key works for every user, so anyone who has it can read and change every dashboard: never send it to the browser. A frontend token is safe there, because it's short-lived and can only do what its user can do.

The API key doesn't say which user is asking, so the app does, with the `userId` and `groupIds` from its own session. OpenUI Cloud has no user accounts to check them against, so use the same id everywhere. If the token is made with an email and the tools use a database id, nothing fails, but users can't open or list the dashboards they just made.

#### The route and the provider

If the app already has a frontend token route, for example for Gateway conversations, use that one, and add `groupIds` if dashboards are shared with groups. Otherwise, add it:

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

Return the token object unchanged, or the browser gets "Invalid frontend token". Wrap the part of the app that shows dashboards:

```tsx title="app/providers.tsx"
"use client";

import { OpenUICloudProvider } from "@openuidev/react-ui/cloud";

export function Providers({ children }: { children: React.ReactNode }) {
  return <OpenUICloudProvider token="/api/frontend-token">{children}</OpenUICloudProvider>;
}
```

When the token route needs custom headers, such as an `Authorization` header, pass `token` as an async function that fetches the route and returns the token string. The provider calls that function on every request, so reuse the token until a minute before its `expires_at`, then fetch a new one. With a route URL, the provider does this by itself.

### 6. Render the tool result

If the chat is `AgentInterface`, use `defineLiveArtifactRenderer({ library, interpreter })` from `@openuidev/react-ui/cloud/agent-interface`. Create it once, outside the component, and pass it in `artifactRenderers`: it handles everything in this step. In any other chat, render the tool's result yourself:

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
- Until the dashboard starts streaming, the renderer says what the build is doing: "Thinking…", then the tools it's calling by name, such as "Calling get_orders_by_day…", then "Building dashboard…".
- Default: a card in the chat that opens the dashboard under it.
- Side panel: pass the panel's element as `renderInHtmlElement`.
- In place: `preview={false}`, for a full page or an app-managed panel.
- `id` replaces `response` to open a saved dashboard.
- Slots (`Preview`, `Chrome`, `ChromeTitle`, `EditedNotice`, `Content`, `Loading`, `Error`, …) are passed as children to change or replace each part. A slot you give children shows only those, so when you customize `Content`, keep `Pending`, `Loading`, and `Error` in it: without them, the dashboard shows nothing while it builds, loads, or fails. `useArtifactRenderer()` inside a slot returns `isStreaming`, `isFetching`, `error`, `retry`, `isOwner`, `isEditable`, and `justUpdated`.
- Refresh: an open dashboard has a Refresh button in its bar (`@openuidev/react-ui` 0.20.8 or later). It runs the queries again without a model call, and keeps the filters and the current numbers while they load. It's hidden when the dashboard has no queries. If you replace the children of `ChromeActions`, add `RefreshButton` to keep it, and leave out `ChromeLoader`, because the button shows "Loading data…" itself. For your own button, call `refresh()` from `useArtifactRenderer()`.
- Data sources: `enableProvenance` adds a Sources button and an inspect toggle to the bar. Clicking a number or a component shows the query behind it, its result, and the formula in between. By default, a source shows the tool's name and arguments. With a query tool, pass `describeSource` to the `Provenance` slot, so users see the SQL that ran.
- An open dashboard checks for changes every 30s (`pollInterval` on `OpenUICloudProvider` or the renderer, at least 3s, `false` to turn off): a new version (a save, or an AI edit as it generates) streams in live with filters kept, a rename or access change updates the title, `isOwner` and `isEditable`, and a delete or unshare clears it, shows an error and drops it from lists (it comes back if shared again). Hide Edit and Share from `useArtifactRenderer().isEditable` so they react live.
- `ThemeProvider` from `@openuidev/dashboard-library` sets `"light"` or `"dark"` mode. See [theming.md](theming.md) for the app's own theme.

Save the tool result with the message. The card renders again when the chat reloads, with the latest version.

## List, share, and manage saved dashboards

Every dashboard is saved as soon as its build starts. To show users their saved dashboards, let them pin, rename, share, or delete one, or manage dashboards from the server, follow [dashboards-manage.md](dashboards-manage.md). It also covers who can do what.

## Auto-refresh and filters

The dashboard model adds filters that fit the data by itself. When the user wants a particular filter or a refresh, put it in the `create_dashboard` prompt or an edit, for example "refresh the open tickets every minute" or "add a status filter". Filters and refreshes reload data through the interpreter route without a model call.

## Rules

- **Take `userId` and `groupIds` from the session**, never from the request body. Use opaque ids rather than emails, because user ids can appear in request URLs and logs. Pass the same values everywhere: `create`, `edit`, `get`, `interpreter.execute`, `createFrontendToken`, and any `openui.artifacts` call made for a user.
- **Give the agent `get_dashboard` from `dashboards.tools()`, never `openui.artifacts.get`.** The model picks the id, so its reads must run as the signed-in user. `openui.artifacts` without a `userId` reads any dashboard in the org.
- **A dashboard always has a user.** `create`, `edit`, `get`, and the interpreter refuse a context without `userId`. OpenUI Cloud answers a dashboard request from the API key alone with 400 `needs_user`.
- **Treat the `create` and `edit` response as opaque.** Return it unchanged as the tool result, and pass it unchanged to `LiveArtifactRenderer`. Don't parse it or build it by hand.
- **One edit at a time.** While a dashboard is being created or edited, `edit` throws `OpenUIApiError` with status 409; it isn't queued. The tool throws it. The AI SDK, LangChain and Mastra hand its message to the model; with the OpenAI SDK there's no framework, so catch it yourself. The model can then ask the user to try again. If a build or edit stopped partway, the dashboard is free again within 5 minutes. If a dashboard's first build failed, there's nothing to edit, so create a new one.
- **Use one library on both sides.** The spec passed to `defineDashboard` and the `library` passed to the renderer must come from the same library and version. Regenerate the spec after changing the library.
- **Keep `THESYS_API_KEY` on the server.** The browser uses only the frontend token. The user creates the key (see [SKILL.md](../SKILL.md#never-handle-api-keys)).
- **Don't retry key and credit errors automatically.** A rejected provider key or missing credits fail the same way until someone fixes them, and a used-up free allowance until it resets, so a retry loop only adds failed requests. Show the error's `message`, which says what to fix and where, and follow [SKILL.md](../SKILL.md#send-api-errors-to-the-place-that-fixes-them).
- **Keep numbers out of prompts.** Dashboards load data through tools; numbers in a prompt go stale.

## Verify

1. The spec generates, and the app builds.
2. Asking for a dashboard calls `create_dashboard` with a prompt that lists no sections, charts, or filters the user didn't ask for: the card appears at once, shows the build steps, then the dashboard fills in, and the chat route doesn't time out.
3. The dashboard shows data, and the interpreter route returns `{ result }` with no errors in the server log.
4. A follow-up ("add a table of the largest orders") calls `edit_dashboard` with the same id, and the open dashboard updates.
5. After a reload, the chat shows the dashboard again, and it appears in `useArtifactList`.
6. A second user can't open the first user's dashboard unless it's shared with them or one of their groups. A viewer can't rename, edit or delete it (403). Removing the share hides it from them on their next request and drops any pin they made through it.
7. `get_dashboard` returns a dashboard for its owner and 404 for a user it isn't shared with. `openui.artifacts.list({ userId })` matches that user's `useArtifactList`.
