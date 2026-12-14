# Build live dashboards

Use this when the user wants an agent that builds dashboards from a chat request: a layout of charts, tables, metrics, and filters that loads fresh data every time it opens. The agent builds a dashboard once. The user then reopens, filters, and refreshes it without another model call.

Docs: https://www.openui.com/docs/dashboards. To list, get, pin, update, delete, or share saved dashboards, see https://www.openui.com/docs/dashboards/manage. The server APIs are in `@openuidev/server` (`OpenUIClient`, `defineDashboard`, `openui.artifacts`), and the browser APIs are in `@openuidev/react-ui/cloud` (`OpenUICloudProvider`, `LiveArtifactRenderer`, `useArtifactList`). Check that the installed versions export them before writing code. Tool rounds, `{ stream: true }`, `maxToolRounds` and `reasoningEffort` need `@openuidev/server` 0.5.2 or later; the build steps in the renderer need `@openuidev/react-ui` 0.19.0 or later.

## How it fits together

1. **Set up:** the server defines dashboards once with a component library, a model, and data tools.
2. **Generate:** the agent's `create_dashboard` tool calls `dashboards.create()` with `{ stream: true }`, so the dashboard shows while it's being built. The first response arrives as soon as the dashboard has an id, and the renderer shows it building, with its steps. The last arrives once the dashboard is saved, and the agent returns it as the tool result. Without `stream`, the call resolves once the dashboard starts generating, after the model has checked the data.
3. **Render:** the chat passes the tool result to `LiveArtifactRenderer`, which shows the dashboard as it's built.
4. **Load data:** each time the dashboard opens, the renderer sends its queries to an interpreter route on the app's server. The route runs the data tools, and generated scripts run in OpenUI's JS interpreter, which has no network or file access.
5. **Edit:** the agent's `edit_dashboard` tool calls `dashboards.edit()` with the dashboard's id. Only the parts the prompt describes change.
6. **Read:** the agent's `get_dashboard` tool calls `dashboards.get()` to see what a dashboard shows before explaining or changing it.

The agent never calls the data tools itself. They belong to the dashboard definition, and the model that builds a dashboard calls them to see their real output.

## Start a new app

When the user has no app yet, scaffold the dashboards example:

```bash
npx @openuidev/cli@latest create --example assistant-ui-dashboards
```

It builds a chat app whose agent creates dashboards about npm packages and GitHub repositories. The chat and the dashboards both use `google/gemini-4-neon-free`, so it runs without credits; `OPENUI_MODEL` and `OPENUI_DASHBOARD_MODEL` change them. Have the user add the API key as in [new-app.md](new-app.md#3-have-the-user-add-the-api-key), then replace the example's data tools, `preamble`, and agent system prompt with the user's domain.

## Add dashboards to an existing app

Install the packages with the project's package manager:

```bash
npm install @openuidev/server @openuidev/react-ui @openuidev/react-headless @openuidev/react-lang @openuidev/dashboard-library
```

### 1. Define dashboards

```ts title="lib/openui.ts"
import { promptOptions } from "@openuidev/dashboard-library";
import { OpenUIClient } from "@openuidev/server";
import spec from "../generated/spec.json";
import { dataTools } from "./data";

export const openui = new OpenUIClient(); // reads THESYS_API_KEY

export const dashboards = openui.defineDashboard({
  library: spec,
  model: "google/gemini-4-neon-free",
  tools: dataTools,
  promptOptions: {
    preamble: "You build dashboards about the store's orders, customers, and refunds.",
    examples: promptOptions.examples,
    additionalRules: promptOptions.additionalRules,
  },
});
```

- `library`: the library's JSON spec. `tools`, `mcp`, or both are required.
- `model`: `provider/model`. Use `google/gemini-4-neon-free`, the recommended dashboard model, unless the user picks another. See https://www.openui.com/docs/gateway/models.
- `preamble`: describe the domain. Keep the library's `examples` and `additionalRules` unless the user wants a different style.
- `maxToolRounds`: how many rounds of tool calls the model may make before it must write the dashboard. Default on OpenUI Cloud: 20. With `0` the model calls no data tool directly, but still saves and runs its scripts.
- `reasoningEffort`: how much the model thinks, for models that can: `"minimal"`, `"low"`, `"medium"`, or `"high"`.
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
  days: z.number().int().min(1).max(365).describe("How many days back to include."),
  status: z.enum(["paid", "refunded", "all"]).optional(),
});

type Context = { userId: string; accountId: string };

export const dataTools: Record<string, DataTool<Context>> = {
  get_orders_by_day: {
    description: "Order count and revenue per day, newest last. Revenue is in USD cents.",
    parameters: z.toJSONSchema(ordersByDay),
    output: {
      days: [
        { date: "2026-10-30", orders: 412, revenue: 3_840_500 },
        { date: "2026-10-31", orders: 398, revenue: 3_712_000 },
      ],
    },
    execute: async (args, context, { signal }) => {
      const { days, status = "all" } = ordersByDay.parse(args);
      return { days: await db.ordersByDay({ days, status, accountId: context.accountId, signal }) };
    },
  },
};
```

- `output` is an example the model reads to plan its queries and bind components to fields. Match the real shape exactly.
- Tools are called during the build with the creator's `context`, without asking the user, and their results go to the model provider: keep them read-only, return small results or accept a limit parameter, and answer within 60 s. A slower call is cut off.
- Read arguments leniently: an unpicked filter arrives as `""` or `null`. Treat it as unset, and clamp limits instead of rejecting them.
- Scope data with `context`, which `execute` receives unchanged from the interpreter route.
- Return only what the dashboard shows: results go to the browser as is.
- Honor `signal`: queries run on every view, and scripts can call any listed tool.
- Type the context with `defineDashboard<Context>()` and `DataTool<Context>`.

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
      { userId: session.user.id },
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
    const token = await openui.createFrontendToken({ userId: session.user.id }, { signal: request.signal });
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

The dashboard tools run the build inside the chat request, with `stream: true` until the dashboard is saved, so the route needs a timeout long enough for it. `maxDuration` is how Vercel sets it; other hosts have their own setting:

```ts title="app/api/chat/route.ts"
// The dashboard tools run the build inside this request; give it time to finish.
export const maxDuration = 300;
```

With the Vercel AI SDK, stream each tool's output with `{ stream: true }`. Each call yields two responses: the first as soon as the dashboard has an id ("Started…" for a new dashboard), so the renderer shows it building, and the last, "Created…", "Edited…", or "Couldn't…", once it's saved or failed. The model reads the last one, which also says whether the build failed.

```ts title="lib/dashboard-tools.ts"
import { tool } from "ai";
import { z } from "zod";
import { dashboards } from "./openui";

export function dashboardTools(context: { userId: string; groupIds?: string[] }) {
  return {
    create_dashboard: tool({
      description:
        "Create a live dashboard. It loads its data every time it opens, so describe which data to show and how, without numbers. Returns once the dashboard starts generating.",
      inputSchema: z.object({
        title: z.string().min(1).describe('A short title, such as "Orders, last 30 days".'),
        prompt: z
          .string()
          .min(1)
          .describe("What to build: the sections, metrics, charts, tables, and filters, and which data each shows."),
      }),
      async *execute({ title, prompt }, { abortSignal }) {
        for await (const message of dashboards.create({ title, prompt }, context, {
          stream: true,
          signal: abortSignal,
        })) {
          yield message;
        }
      },
    }),
    edit_dashboard: tool({
      description:
        "Change a dashboard in place, such as adding a chart or a section. Returns once the change starts.",
      inputSchema: z.object({
        id: z.string().min(1).describe("The dashboard's id, from its tool result."),
        prompt: z.string().min(1).describe("The change to make."),
      }),
      async *execute({ id, prompt }, { abortSignal }) {
        for await (const message of dashboards.edit({ id, prompt }, context, {
          stream: true,
          signal: abortSignal,
        })) {
          yield message;
        }
      },
    }),
    get_dashboard: tool({
      description: "Read a dashboard the user can open, to see what it shows.",
      inputSchema: z.object({
        id: z.string().min(1).describe("The dashboard's id, from its tool result."),
      }),
      execute: async ({ id }, { abortSignal }) => {
        const { name, content, isEditable } = await dashboards.get({ id }, context, {
          signal: abortSignal,
        });
        return { name, content, isEditable };
      },
    }),
  };
}
```

Build the tools per request with the signed-in user: `dashboardTools({ userId: session.user.id, groupIds: session.user.teamIds })`. Where the framework can't stream tool output, drop `stream: true` and return the one response: it arrives once the dashboard starts generating, after the model has checked the data, and doesn't report a later failure. With the OpenAI SDK, declare the same three function tools and, for each call, push `{ role: "tool", tool_call_id, content: await dashboards.create(...) }` (or `edit`; for `get`, the picked fields as JSON). Keep the agent's existing model and tools. If that model is a paid Gateway model and the user has no credits or provider key, it is refused: suggest `google/gemini-4-neon-free`.

`dashboards.get()` reads as the user in `context`: a dashboard they can't open throws `OpenUIApiError` with status 404. Return only what the model needs; the full dashboard also lists its shares.

The tool result must reach the browser. Check the stream format in [artifacts.md](artifacts.md#use-a-stream-that-carries-tool-results): Chat Completions SSE does not carry tool results.

Add guidance to the agent's system prompt:

```text
Dashboards load their own data from these tools every time they open:
- get_orders_by_day: order count and revenue per day

- When the user asks for a dashboard, call create_dashboard with a short title and a prompt describing the sections, metrics, charts, tables, and filters, and which data each shows. Don't put numbers in the prompt.
- To change a dashboard, call edit_dashboard with the id from the tool result that created it. "It" means the latest dashboard. Create a new one only when asked.
- To see what a dashboard shows, call get_dashboard with its id.
- The user watches the dashboard being built. Don't repeat the tool result.
- After a tool call, reply in one or two sentences: what the dashboard shows and one change they could ask for.
- You can't see the data, so don't state numbers.
```

List the data tools in the prompt so the agent knows what dashboards can show.

### 6. Render the tool result

```tsx
import { library } from "@openuidev/dashboard-library";
import { LiveArtifactRenderer } from "@openuidev/react-ui/cloud";

if (part.type === "tool-create_dashboard" || part.type === "tool-edit_dashboard") {
  if (part.state === "output-available") {
    return (
      <LiveArtifactRenderer
        key={part.toolCallId}
        response={part.output as string}
        library={library}
        interpreter={{ url: "/api/interpreter" }}
      />
    );
  }
}
```

- With the streamed tools, `output-available` fires for the first response and again for the last one. Keep `key={part.toolCallId}` so the same renderer gets each one.
- Until the dashboard starts streaming, the renderer says what the build is doing: "Reading your data" while the model calls tools, "Preparing your data" while it saves scripts.
- Default: a card in the chat that opens the dashboard under it.
- Side panel: pass the panel's element as `renderInHtmlElement`.
- In place: `preview={false}`, for a full page or an app-managed panel.
- `id` replaces `response` to open a saved dashboard.
- Slots (`Preview`, `Chrome`, `ChromeTitle`, `EditedNotice`, `Content`, `Loading`, `Error`, …) are passed as children to change or replace each part. `useArtifactRenderer()` inside a slot returns `isStreaming`, `isFetching`, `error`, `retry`, `isOwner`, `isEditable`, and `justUpdated`.
- Data sources: `enableProvenance` adds a Sources button and an inspect toggle to the bar. Clicking a number or a component shows the query behind it, its result, and the formula in between. Needs `@openuidev/react-ui` 0.19.0 or later.
- An open dashboard checks for changes every 30s (`pollInterval` on `OpenUICloudProvider` or the renderer, at least 3s, `false` to turn off): a new version (a save, or an AI edit as it generates) streams in live with filters kept, a rename or access change updates the title, `isOwner` and `isEditable`, and a delete or unshare clears it, shows an error and drops it from lists (it comes back if shared again). Hide Edit and Share from `useArtifactRenderer().isEditable` so they react live.
- `ThemeProvider` from `@openuidev/dashboard-library` sets `"light"` or `"dark"` mode. See [theming.md](theming.md) for the app's own theme.

Save the tool result with the message. The card renders again when the chat reloads, with the latest version.

## List saved dashboards

```tsx
import { useArtifactList } from "@openuidev/react-ui/cloud";

const { artifacts, isLoading, error, hasMore, loadMore, refresh } = useArtifactList({
  filter: { type: "dashboard" }, // also pinned, isOwner, search, limit
});
```

Each item has `id`, `title`, `type`, `updatedAt`, `pinned` (by this user), `isOwner`, and `isEditable`; editors also get `shares`. The list holds the user's own dashboards and the ones shared with them: `isOwner: true` keeps only theirs, `false` only shared ones. Open one with `<LiveArtifactRenderer id={id} … />`. A dashboard joins the list as soon as its build starts; call `refresh` when the renderer for a new dashboard mounts to show it right away. If the build fails, the dashboard is deleted and leaves the list on the next refresh. Pins are per user.

Actions have their own hooks, each returning `isPending` and `error` for its last call:

| Hook | Returns |
| --- | --- |
| `useArtifactPin()` | `pin(id)` |
| `useArtifactUnpin()` | `unpin(id)` |
| `useArtifactUpdate()` | `update(id, { title })`, which renames the dashboard |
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
- Server results use `name` and `kind`; the browser hooks use `title` and `type`.
- Without the SDK, pass `?user_id=…&app_id=…&group_ids=…` (repeat `group_ids`) on `/v1/artifacts` routes. A `user_id` in the body is ignored, and the call runs as the org.

## Auto-refresh and filters

The model writes both from the prompt. Ask for them in the `create_dashboard` prompt or an edit, for example "refresh the open tickets every minute" or "add a status filter". Filters and refreshes reload data through the interpreter route without a model call.

## Rules

- **Take `userId` and `groupIds` from the session**, never from the request body. Pass the same values everywhere: `create`, `edit`, `get`, `interpreter.execute`, `createFrontendToken`, and any `openui.artifacts` call made for a user.
- **Give the agent `dashboards.get()`, never `openui.artifacts`.** The model picks the id, so its reads must run as the signed-in user. `openui.artifacts` without a `userId` reads any dashboard in the org.
- **A dashboard always has a user.** `create`, `edit`, `get`, and the interpreter refuse a context without `userId`. OpenUI Cloud answers a dashboard request from the API key alone with 400 `needs_user`.
- **Treat the `create` and `edit` response as opaque.** Return it unchanged as the tool result, and pass it unchanged to `LiveArtifactRenderer`. Don't parse it or build it by hand.
- **One edit at a time.** While a dashboard is being created or edited, `edit` throws `OpenUIApiError` with status 409; it isn't queued. Return the error's message to the model so it can ask the user to try again.
- **Use one library on both sides.** The spec passed to `defineDashboard` and the `library` passed to the renderer must come from the same library and version. Regenerate the spec after changing the library.
- **Keep `THESYS_API_KEY` on the server.** The browser uses only the frontend token. The user creates the key (see [SKILL.md](../SKILL.md#never-handle-api-keys)).
- **Keep numbers out of prompts.** Dashboards load data through tools; numbers in a prompt go stale.

## Verify

1. The spec generates, and the app builds.
2. Asking for a dashboard calls `create_dashboard`: the card appears at once, shows the build steps, then the dashboard fills in, and the chat route doesn't time out.
3. The dashboard shows data, and the interpreter route returns `{ result }` with no errors in the server log.
4. A follow-up ("add a table of the largest orders") calls `edit_dashboard` with the same id, and the open dashboard updates.
5. After a reload, the chat shows the dashboard again, and it appears in `useArtifactList`.
6. A second user can't open the first user's dashboard unless it's shared with them or one of their groups. A viewer can't rename, edit or delete it (403). Removing the share hides it from them on their next request and drops any pin they made through it.
7. `get_dashboard` returns a dashboard for its owner and 404 for a user it isn't shared with. `openui.artifacts.list({ userId })` matches that user's `useArtifactList`.
