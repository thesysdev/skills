# Build with OpenUI Dashboards

Use this when users want to create or edit live dashboards in chat. OpenUI Cloud builds and stores each dashboard. Users can reopen it, change filters, and refresh the data without another model call.

This guide covers [OpenUI Dashboards](https://www.openui.com/docs/dashboards). Hand-coded dashboard pages and the Thesys Console are outside its scope.

| Where | Package | APIs |
| --- | --- | --- |
| Server | `@openuidev/server` 0.9.4 or later | `OpenUIClient`, `defineDashboard`, `openui.artifacts` |
| Browser | `@openuidev/react-ui` 0.20.7 or later | `OpenUICloudProvider`, `LiveArtifactRenderer`, and `useArtifactList` from `@openuidev/react-ui/cloud` |

Upgrade older versions before you start. Earlier browser hooks use different field names. For a Python server, follow these steps with [dashboards-python.md](dashboards-python.md).

## How it fits together

The **chat model** reads the conversation and decides when to call the agent's dashboard tools. The **dashboard model** writes queries and chooses the layout and filters. Set it with `model` in `defineDashboard`. It can call data tools during the build to check its queries against real data.

The dashboard model has no access to the chat or the agent's system prompt. Put business definitions in `instructions` and details from the conversation in the prompt the agent sends with each request.

1. On the server, define the component library, dashboard model, and data tools once. For each request, use `dashboards.tools()` to give the agent three tools for the signed-in user.
2. To create a dashboard, the agent calls `create_dashboard`, which runs `dashboards.create()`. With `stream: true`, the chat receives the dashboard id as soon as the build starts and the outcome when it finishes.
3. Mount `LiveArtifactRenderer` when the tool call starts. Pass each response to the same renderer so the user can follow the build.
4. Each time a user opens the dashboard, the renderer sends queries to the app's interpreter route. The server runs the data tools. OpenUI's JavaScript interpreter runs generated scripts without network or file access.
5. Before explaining or changing a dashboard, the agent reads it with `get_dashboard` (`dashboards.get()`). To change it, `edit_dashboard` calls `dashboards.edit()` with the same id and a prompt describing the change.

## Start a new app

Use the CLI to create a chat app that builds dashboards from public data.

```bash
npx @openuidev/cli@latest create --example assistant-ui-dashboards
```

Both models default to `google/gemini-4-neon-free`, so you can try the app without credits. Set `OPENUI_MODEL` to change the chat model and `OPENUI_DASHBOARD_MODEL` to change the dashboard model.

1. Have the user [create the API key](new-app.md#3-get-the-api-key-before-building). The example reads `.env.local`, so pass `--file .env.local` to the key command.
2. Set an `appId` in `src/lib/openui.ts` before creating the first dashboard. For example, use `new OpenUIClient({ baseUrl, appId: "coffee-shop" })`. The example uses a shared demo user without sign-in. Apps on the same account that omit `appId` can show each other's dashboards. Adding `appId` later hides dashboards created without it.
3. Adapt the data tools, `instructions` (or `preamble`), and the agent's system prompt to the user's business. If the example sets `toolChoice: "none"`, remove it unless every tool has fixed output. That setting skips query checks during the build.

## Add dashboards to an existing app

Check for `THESYS_API_KEY` first. OpenUI Cloud builds and stores dashboards even when the chat uses its own OpenAI, Anthropic, or Google key. Without `THESYS_API_KEY`, dashboard calls fail with `missing_api_key`.

If the key is missing, ask the user [how they want to create it](quickstart.md#4-api-key-before-any-build-or-integration-code) and wait for the key before building. Both the key and the default dashboard model are free.

Install the packages with the project's package manager.

```bash
npm install @openuidev/server @openuidev/react-ui @openuidev/react-lang @openuidev/dashboard-library
```

`@openuidev/react-ui` re-exports `@openuidev/react-headless`. If the app already lists `react-headless` as a dependency, upgrade both packages together.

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

- `library` takes the component library's JSON spec. Supply data tools through `tools`, `mcp`, or both.
- `model` takes a [model id](https://www.openui.com/docs/gateway/models) in the form `provider/model`. Use `google/gemini-4-neon-free` unless the user chooses another dashboard model.
- Use `instructions` for guidance that applies to every build and edit. Describe the business, who reads the dashboards, how to calculate key metrics, and which units, currency, and calendar to use. Include any quirks in the data and the [refresh instruction](#refresh-and-filters). Check the app's UI text, enums, and schema first. Ask the user about missing definitions. Keep details specific to a user or request in the prompt.
- `promptOptions` lets you change the default style. Use `preamble` for the opening line, `examples` for OpenUI Lang strings, and `additionalRules` for rules such as "Start every dashboard with a row of KPI cards". To reuse the library's options, pass `examples` and `additionalRules` by name. The API rejects the full library options object.
- `maxToolRounds` and `toolChoice` control how the dashboard model explores the data. Keep the defaults for most apps. See [Tool rounds](dashboards-tools.md#tool-rounds) before changing either.
- `reasoningEffort` accepts `"minimal"`, `"low"`, `"medium"`, or `"high"` on models that support it. Use `"low"` unless the user chooses another value.

**If chat works but dashboard builds fail**, check the dashboard model's [credits or provider key](models-and-credits.md). A provider key (BYOK) covers only that provider's models. For example, an OpenAI key covers an `openai/*` chat model. A paid `google/*` dashboard model still needs credits or a Google key.

`OpenUIClient` also accepts `apiKey`, `baseUrl`, and `appId`. If you set `baseUrl`, use the same origin for `apiBaseUrl` on `OpenUICloudProvider`. Keep `appId` consistent across requests. A client without `appId` can access only dashboards created without one.

Re-export the library from a file in the app and generate its spec before both `dev` and `build`.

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

Start with `@openuidev/dashboard-library`. If the app has its own design system, you can [build a component library](component-library.md), generate its spec the same way, and pass that library to the renderer.

### 2. Define the data tools

A data tool is a server function that returns JSON. Before writing one, read [Data tools](dashboards-tools.md#data-tools) for guidance on fixed results, SQL queries, MCP servers, and compatibility with saved dashboards.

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

Use the same `Context` type in `defineDashboard<Context>()` and `DataTool<Context>`.

- Match `output` to the actual result and include units in the description. In this example, revenue is in USD cents.
- Return numbers as JSON numbers. Numeric strings can break charts and scripts.
- Accept `""` and `null` for unset filters.
- Keep tools read-only. Use `context` to limit which records a user can read. The browser can supply any values in `args`.
- Keep tool names and result fields stable. Saved dashboards use both each time they open.

### 3. Give the agent the tools

A build runs inside the chat request, even with streaming enabled. Allow enough time for the build to finish. On Vercel, set `maxDuration` on the chat route. Other hosts have their own timeout settings.

```ts title="app/api/chat/route.ts"
// The dashboard tools run the build inside this request; give it time to finish.
export const maxDuration = 300;
```

Call `dashboards.tools()` for each request. Pass the signed-in user's id and groups from the session, along with every field the data tools need, such as `accountId`. With the Vercel AI SDK, pass `stream: true` and the request's `signal`, then add the dashboard tools to the agent's existing tools.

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

With `stream: true`, create and edit return two responses. The first includes the dashboard id ("Started…" for a new dashboard) so the renderer can show progress. The chat model reads the final response, which reports whether the build succeeded. Aborting the request's `signal` stops the build.

If the framework can't stream tool output, omit `stream`. The call waits for the final response. Register each tool `t` with the framework the app uses.

- **LangChain or LangGraph.** Use `tool(t.execute, { name: t.name, description: t.description, schema: t.inputSchema })`.
- **Mastra.** Use `createTool({ id: t.name, description: t.description, inputSchema: t.inputSchema, execute: t.execute })`.
- **OpenAI SDK.** Declare `{ type: "function", function: { name: t.name, description: t.description, parameters: t.inputSchema } }`. Answer each call with `{ role: "tool", tool_call_id, content: await tools[name].execute(JSON.parse(args)).catch((e) => e.message) }`. The `.catch` passes thrown errors to the chat model so the chat can continue.

| Tool | What `execute` returns |
| --- | --- |
| `create_dashboard` and `edit_dashboard` | OpenUI Cloud's response and a one-line reminder for the chat model. The renderer ignores the reminder. A failed build returns a message. If the dashboard is busy, the tool throws `OpenUIApiError`. |
| `get_dashboard` | The dashboard's `name`, `content`, and `isEditable` as JSON for the signed-in user. If the user can't open it, the tool throws `OpenUIApiError` with status 404. |

Keep the existing chat model and tools. If the chat uses a paid Gateway model, it still needs [credits or a provider key](models-and-credits.md#no-credits-insufficient_balance) even when dashboards use the free model.

Choose a stream format that [delivers tool results to the browser](artifacts.md#use-a-stream-that-carries-tool-results). Chat Completions SSE omits tool results.

#### When a build or edit fails

Pass the tool result unchanged to the chat model. If the dashboard model declines a request, the agent should explain why and avoid retrying. For example, if none of the tools can supply the requested data, tell the user which data is missing.

A failed build or edit may return only a message, with no error `type`. The wording can vary, so match the message to the cause below.

| What happened | What to do |
| --- | --- |
| The message mentions credits, a limit, an API key, or the provider | Check which provider and model the dashboard uses. Follow the [API error guidance](../SKILL.md#send-api-errors-to-the-place-that-fixes-them) for that model. |
| The model didn't produce a usable dashboard | Retry once. If the dashboard is too large for one response, start with a smaller dashboard and add one section per edit. You can also suggest a stronger dashboard model. |
| A generated script still fails after a repair | If the message names a data tool, [check that tool](dashboards-tools.md#when-a-data-tool-fails) and fix any errors before rebuilding. |
| The stream or connection ended early | Check whether the dashboard or edit was saved before retrying. If the connection drops at the same point in each build, check the chat route's timeout and increase it if needed. |
| The server returned an internal error | Retry once. If the error persists, give the user the time of the failure and the dashboard id to report. |
| The `openui` configuration is missing or invalid | Use `defineDashboard` to send the component library spec. Avoid calling the dashboard API directly. If the app already uses `defineDashboard`, upgrade `@openuidev/server` and regenerate the spec. |

#### What the agent needs to know

The descriptions in `dashboards.tools()` tell the chat model when to create or edit a dashboard. `create_dashboard` also lists the data tools from `defineDashboard`.

- Create a dashboard only when the user asks for a new one. For a follow-up like "add a filter to it", edit the dashboard the agent most recently created or changed.
- Describe what to show, who it's for, and which data to use. Include names, ids, and preferences from the conversation. Keep shared business definitions in `instructions`.
- Leave the layout, sections, charts, queries, and filters to the dashboard model unless the user specifies them. Remove any instruction in the agent's system prompt that requires a list of sections or charts. That list can limit what the dashboard model includes.
- Pass along any [refresh interval](#refresh-and-filters) the user requests, such as "refresh every 10 seconds". Use the interval in `instructions` for other queries.
- After a successful build or edit, reply in one short sentence. If the request fails, tell the user what failed and why.

By default, the agent can refer only to dashboard ids in the current chat. To find dashboards from earlier chats, give it a tool that calls `openui.artifacts.list` with `userId` and `groupIds` from the session. Omitting `userId` lists dashboards across the org.

See [The agent's prompts and tools](dashboards-tools.md#the-agents-prompts-and-tools) for prompt examples, ways to inspect the data before requesting a dashboard, and custom alternatives to `dashboards.tools()`.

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

The renderer calls this route to load data. Without it, the dashboard can display the layout but no data. Pass the same `context` as in [step 3](#3-give-the-agent-the-tools). For example, omitting `accountId` would leave the orders query without its account filter.

- **Errors.** Keep `console.error` in the route so you can trace a failed call on the server. Preserve the tool's `code` and user-facing `message`. If a section shows an error or no data, check the logs and [troubleshoot the data tool](dashboards-tools.md#when-a-data-tool-fails) before rebuilding the dashboard.
- **Timeouts.** `timeoutMs` defaults to 60,000 milliseconds for the entire request, including tool calls. Set it just above the time the slowest script takes with empty caches. Allow at least that long on the route itself. This setting applies only to requests through the route. Builds call the tools separately.
- **Version changes.** `ARTIFACT_VERSION_MISMATCH` means someone saved an edit while the dashboard was open. `LiveArtifactRenderer` uses this code to reload the dashboard automatically. If you use a different renderer, reload the dashboard when you receive this code.

### 5. Add the frontend token route and provider

#### The API key and the frontend token

The server uses an API key to call OpenUI Cloud. The browser uses a frontend token to open, list, and share dashboards as the signed-in user.

| | API key | Frontend token |
| --- | --- | --- |
| Where to use it | On the app's server as `THESYS_API_KEY` | In the browser |
| Who it acts as | The user identified by `userId`, or the whole org for `openui.artifacts` calls without `userId` | The user the token was issued to |
| What it does | Creates and edits dashboards, loads data, and runs admin operations | Displays, lists, and shares dashboards |
| How long it lasts | Until revoked | 15 minutes |

**Keep the API key on the server.** Anyone with the key can read and change dashboards across the org. A frontend token grants only the access its user has.

OpenUI Cloud relies on the app to identify the user. Take `userId` and `groupIds` from the session and use the same values for the token and the server calls. If the token uses an email address and the tools use a database id, the dashboard can build successfully but be missing from the user's list.

#### The route and the provider

Reuse the app's frontend token route if it already has one for Gateway conversations. Include `groupIds` for dashboards shared with groups. If the app needs a route, add one like this.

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

Return the token object unchanged. `OpenUICloudProvider` reads `token` and `expires_at` from the response. Wrap the part of the app that displays dashboards in the provider.

```tsx title="app/providers.tsx"
"use client";

import { OpenUICloudProvider } from "@openuidev/react-ui/cloud";

export function Providers({ children }: { children: React.ReactNode }) {
  return <OpenUICloudProvider token="/api/frontend-token">{children}</OpenUICloudProvider>;
}
```

With a route URL, the provider caches the token. When a request arrives with less than a minute left on the token, the provider fetches a new one. If the route needs custom headers such as `Authorization`, you can pass an async function as `token`. The provider calls it on every request. Have the function return the token string and reuse it within the same session until a minute before `expires_at`.

If a user switches accounts, clear any cached token and remount the provider for the new session. If a request returns HTTP 401, check that the token function can fetch a fresh token for the retry.

### 6. Render the tool result

For `AgentInterface`, import `defineLiveArtifactRenderer` from `@openuidev/react-ui/cloud/agent-interface`. Call `defineLiveArtifactRenderer({ library, interpreter })` once outside the component. Pass the result in `artifactRenderers` to handle the steps below.

In other chats, render the tool result with `LiveArtifactRenderer`.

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

Mount the renderer when the call starts, even before `response` is available. As the build progresses, users see status updates such as "Thinking…", "Calling get_orders_by_day…", and "Building dashboard…". For streamed tools, `output-available` fires for both the first and final responses. Keep `key={part.toolCallId}` so the same renderer receives both.

Save the tool result with the message. When the chat reloads, the card links to the latest version of the dashboard. To open a saved dashboard directly, pass `id` in place of `response`.

| Where to show the dashboard | How to render it |
| --- | --- |
| Below a card in the chat | Use the default preview. |
| In a side panel | Pass the panel's element as `renderInHtmlElement`. |
| On a full page or in a panel the app manages | Set `preview={false}`. |

**Customize the renderer.** Pass slots such as `Preview`, `Chrome`, `ChromeTitle`, `EditedNotice`, and `Content` as children. Inside a slot, `useArtifactRenderer()` exposes `isStreaming`, `isFetching`, `error`, `retry`, `isOwner`, `isEditable`, and `justUpdated`.

- A slot with custom children renders only those children. Keep `Pending`, `Loading`, and `Error` inside `Content` so users can see when a build starts, data loads, or a request fails.
- The default bar includes a [Refresh button](#refresh-and-filters) in `@openuidev/react-ui` 0.20.8 or later. If you replace the children of `ChromeActions`, include `RefreshButton` and omit `ChromeLoader`. The button already shows "Loading data…". For a custom button, call `refresh()` from `useArtifactRenderer()`.
- `enableProvenance` adds a Sources button and an inspect toggle to the bar. Selecting a value or component shows the query, result, and formula behind it. By default, each source shows the tool's name and arguments. For SQL tools, pass `describeSource` to the `Provenance` slot to show the query that ran.
- Use `ThemeProvider` from `@openuidev/dashboard-library` for `"light"` or `"dark"` mode. See [theming.md](theming.md) for the app's theme.

**Changes to an open dashboard.** The renderer checks for edits, renames, and access changes every 30 seconds. Set `pollInterval` on `OpenUICloudProvider` or the renderer to change the interval (at least 3,000 ms) or use `false` to turn off polling.

- Edits stream into the open dashboard without clearing the user's filters.
- A rename or a change in access updates the title, `isOwner`, and `isEditable`. Show Edit and Share only when `isEditable` is true.
- If the dashboard is deleted or the user loses access, the renderer clears the dashboard, shows an error, and removes it from lists. The dashboard reappears if the user regains access.

## List, share, and manage saved dashboards

OpenUI Cloud saves a dashboard as soon as the build starts. If the first build fails, the next list refresh removes the dashboard. See [Manage OpenUI Dashboards](dashboards-manage.md) for permissions, list and sharing hooks, pinning, renaming, deletion, and server calls.

## Refresh and filters

**Configure automatic refresh for every dashboard.** To keep data current while a dashboard is open, include this rule in `instructions` for every build and edit.

```text
Set the fourth argument of every Query to the refresh interval in seconds. Use 30 or 60 seconds unless the user requests a different interval.
```

For example, `Query("get_orders_by_day", {}, {days: []}, 60)` reloads the orders every minute. Changes to `instructions` apply to a saved dashboard the next time it's edited.

Users can also select Refresh in the dashboard bar (`@openuidev/react-ui` 0.20.8 or later). The dashboard keeps the current filters and displays the previous values while new data loads.

The dashboard model chooses filters based on the data. If the user requests a specific filter, include it in the `create_dashboard` or `edit_dashboard` prompt, for example "add a status filter". Refreshing the data or changing a filter runs the queries without another model call.

## Rules

- **Use the signed-in user's session.** Take `userId` and `groupIds` from the session, never the request body. Use opaque ids because they can appear in URLs and logs. Pass the same values to `create`, `edit`, `get`, `interpreter.execute`, `createFrontendToken`, and every `openui.artifacts` call made for the user.
- **Give the agent `get_dashboard` from `dashboards.tools()`.** The chat model chooses the id, so reads must run as the signed-in user. Never give the agent `openui.artifacts.get`. Without `userId`, that call can read any dashboard in the org.
- **Include `userId` in every dashboard context.** `create`, `edit`, `get`, and the interpreter reject a context without it. OpenUI Cloud returns 400 `needs_user` for dashboard requests with only the API key.
- **Preserve the tool result.** Return the `create` or `edit` response unchanged and pass it to `LiveArtifactRenderer`. Don't parse or reconstruct it.
- **Make one edit at a time.** During a build or edit, another `edit` throws `OpenUIApiError` with status 409. The AI SDK, LangChain, and Mastra pass the message to the chat model. With the OpenAI SDK, catch the error yourself. Ask the user to try again later. An interrupted build or edit releases the lock within 5 minutes. If the first build failed, create a new dashboard.
- **Set a refresh interval on every query.** Include the [refresh instruction](#refresh-and-filters) in `instructions`.
- **Use the same library and version on both sides.** Generate the spec for `defineDashboard` from the library the renderer uses. Regenerate it when the library changes.
- **Keep `THESYS_API_KEY` on the server.** The [user creates the key](../SKILL.md#never-handle-api-keys). The browser uses only the frontend token.
- **Don't retry key or credit errors automatically.** Show the error's `message` and follow [SKILL.md](../SKILL.md#send-api-errors-to-the-place-that-fixes-them). Wait until the key or billing issue is resolved or the free allowance resets.
- **Keep metric values out of prompts.** Use data tools to load current values.

## Verify

1. Generate the spec and build the app.
2. Ask the agent to create a dashboard. Check the prompt passed to `create_dashboard`. It should specify sections, charts, or filters only if the user requested them. The card should appear immediately, show build progress, and load the dashboard before the chat route times out.
3. Check that the dashboard shows data, the interpreter route returns `{ result }`, and the server log shows no errors. In the `content` returned by `get_dashboard`, check that every `Query(...)` has a refresh interval in seconds as its fourth argument.
4. Ask the agent to "add a table of the largest orders". Check that `edit_dashboard` uses the same id and the open dashboard updates.
5. Reload the chat. Check that the dashboard reappears in the message and in `useArtifactList`.
6. Open the dashboard as a second user. They should need a direct or group share to view it. With view access only, renaming, editing, and deleting should return 403. Removing their only share should hide the dashboard on their next request and remove their pin.
7. Check that `get_dashboard` returns the dashboard for its owner and 404 for a user without access. For the same user, compare `openui.artifacts.list({ userId })` with `useArtifactList`. Both lists should contain the same dashboards.
