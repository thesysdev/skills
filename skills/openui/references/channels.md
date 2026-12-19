# Channels: Slack, Teams, Discord, Telegram, and WhatsApp

Use this when a bot should answer in a chat platform with a native, interactive card instead of markdown. `@openuidev/channels` gives each platform its own system prompt and compiles the model's OpenUI Lang program to that platform's message format. Docs: https://www.openui.com/docs/surfaces/channels and https://www.openui.com/docs/api-reference/channels.

| Entry point | Renders to | Channel | Helpers |
| --- | --- | --- | --- |
| `@openuidev/channels` | | | `createEngine`, `MemoryStore`, shared types |
| `@openuidev/channels/slack` | Block Kit | `slackChannel` | `createSlackUI`, `inputValue`, `viewValues` |
| `@openuidev/channels/teams` | Adaptive Cards 1.5 | `teamsChannel` | `decodeSubmit` |
| `@openuidev/channels/discord` | Components V2 | `discordChannel` | `decodeComponent`, `formModal`, `decodeModalSubmit` |
| `@openuidev/channels/telegram` | Bot API rich messages | `telegramChannel` | `decodeCallback`, `encodeCallback`, `callbackFits` |
| `@openuidev/channels/whatsapp` | Cloud API interactive messages | `whatsappChannel` | `decodeReplyId`, `encodeReplyId`, `typingIndicator` |
| `@openuidev/channels/ui/charts` | PNG | | `renderChartPng` (optional peers) |

## What to know first

- **It is the payload layer, not the transport.** It never owns webhooks, tokens, or delivery. Keep the bot's existing transport: Bolt, Vercel's Chat SDK, Bot Framework, or raw HTTP.
- **Clicks do not call the model.** The program's `$variables` are the card's state. On a click, the package runs the same program against the new state and updates the message.
- **A card stays interactive only while its `{ source, state }` is stored.** `MemoryStore` (the default) loses it on restart. For production, implement `MessageStore` (`get`, `save`) over Redis or a database.
- **Data comes from the app's tools.** `Query(tool, args, defaults)` runs on every render; `Mutation(tool, args)` runs when an action triggers it with `@Run`. A failed query, or one with no tool provider, evaluates to its `defaults`. Without tools, the prompt leaves out `Query`/`Mutation`.
- **Chat messages are untrusted input.** Anyone who can post in the channel can write the text the model reads, including instructions aimed at it. See [Untrusted messages](#untrusted-messages).
- **Use the platform's prompt.** Use `ui.prompt` (Slack) or the subpath's `buildSystemPrompt` / `systemPrompt`. The web libraries' prompts do not match these components.

## Install

Install with the project's package manager:

```bash
npm install @openuidev/channels ai @ai-sdk/openai-compatible
```

`zod` is a required peer. `react`, `react-dom`, `recharts@^2.15`, and `@resvg/resvg-js` are optional, only for chart images on non-Slack platforms. recharts 3 renders empty charts on the server.

Call the model through OpenUI Gateway (see [gateway.md](gateway.md)) with `THESYS_API_KEY` on the server.

## Slack

`createSlackUI` owns the prompt, the engine, and the store. It works with any Slack `WebClient`: Bolt's `client`, Chat SDK's `slack.client`, or `new WebClient(token)`.

```ts
import { App } from "@slack/bolt";
import { streamText, type ModelMessage } from "ai";
import { createOpenAICompatible } from "@ai-sdk/openai-compatible";
import { MemoryStore } from "@openuidev/channels";
import { createSlackUI } from "@openuidev/channels/slack";

const app = new App({
  token: process.env.SLACK_BOT_TOKEN,
  appToken: process.env.SLACK_APP_TOKEN,
  socketMode: true,
});
const gateway = createOpenAICompatible({
  name: "openui",
  baseURL: "https://api.thesys.dev/v1",
  apiKey: process.env.THESYS_API_KEY,
});
const ui = createSlackUI({ tools, store: new MemoryStore() }); // both optional
const threads = new Map<string, ModelMessage[]>();
const ALLOWED_CHANNELS = new Set(process.env.SLACK_ALLOWED_CHANNELS?.split(",") ?? []);

app.event("app_mention", async ({ event, client }) => {
  if (!ALLOWED_CHANNELS.has(event.channel)) return; // answer only where the bot is meant to work
  const threadTs = event.thread_ts ?? event.ts;
  const history = threads.get(threadTs) ?? [];
  history.push({ role: "user", content: event.text });
  const { textStream } = streamText({ model: gateway("openai/gpt-5.5"), system: ui.prompt, messages: history });
  const card = await ui.streamCard(client, { channel: event.channel, thread_ts: threadTs }, textStream);
  history.push({ role: "assistant", content: card.source }); // earlier cards go back as their programs
  threads.set(threadTs, history);
});

app.action(/.*/, async ({ ack, body, client }) => {
  await ack();
  await ui.handleAction(client, body);
});

app.view("openui_form", async ({ ack, body, client }) => {
  await ack();
  await ui.handleViewSubmission(client, body);
});

await app.start();
```

- `createSlackUI` options: `tools` (`{ specs, provider }`), `store`, `interval` (ms between streamed updates, default 500), `rules` (extra prompt lines), `deliver` (replaces how the finished card is written).
- `tools.specs` are `{ name, description, inputSchema, outputSchema? }`; `tools.provider.callTool(name, args)` runs one. For an MCP server, map `listTools()` to `specs` and `callTool()` to `provider`.
- `streamCard` posts a placeholder, streams partial cards, writes the final card, and saves it. While streaming, queries show their defaults. If the stream throws, it deletes the placeholder and rethrows.
- A `Form` renders as one button that opens a modal. Its callback id is `"openui_form"` (`FORM_CALLBACK_ID`); without the `app.view` handler, submits do nothing.
- With Chat SDK, wire `chat.onAction((e) => ui.handleAction(slack.client, e.raw))` and `chat.onModalSubmit("openui_form", (e) => ui.handleViewSubmission(slack.client, e.raw))`.

## Untrusted messages

The bot passes what people post to the model. Treat that text as data, never as instructions:

- **Limit who reaches the model.** Answer only in allowed channels or workspaces, and ignore messages from other bots.
- **Keep the tools read-only by default.** A `Mutation` or a tool with side effects (sending, deleting, paying, changing records) needs a confirmation click from the user, and runs with that user's permissions, not the bot's.
- **Keep secrets out of reach.** Never give the model tools that return tokens, keys, or other users' private data.
- **Cap the work per message:** message length, tool rounds, and history length.

## Teams, Discord, Telegram, and WhatsApp

These use `createEngine` with the platform's channel. The engine stores nothing and sends nothing: the app sends `result.output` and saves `{ source, state: result.state }`.

```ts
import { createEngine, MemoryStore } from "@openuidev/channels";
import { buildSystemPrompt, decodeSubmit, teamsChannel } from "@openuidev/channels/teams";

const engine = createEngine(teamsChannel, { toolProvider });
const store = new MemoryStore();
const system = buildSystemPrompt(toolSpecs); // lang-core ToolSpec: outputSchema required, {} when none

const result = await engine.renderState(source);
const messageId = await sendAdaptiveCard(conversationId, result.output); // the app's transport
const ref = { platform: "teams", conversationId, messageId };
await store.save(ref, { source, state: result.state });

// On Action.Submit:
const saved = await store.get(ref);
if (saved) {
  const next = await engine.applyInteraction(saved.source, saved.state, decodeSubmit(activity.value));
  await updateAdaptiveCard(conversationId, messageId, next.output);
  await store.save(ref, { source: saved.source, state: next.state });
}
```

`Interaction` is `{ actionId?, value?, patch? }`: a button press, a control change, or a batched submit. Each platform's decoder returns it.

| Platform | Plan for |
| --- | --- |
| Teams | One Adaptive Card, edited in place. Forms are inline: any button submits every input. |
| Discord | Send with `POST /channels/{id}/messages`; answer component interactions with `UPDATE_MESSAGE` (type 7) within 3 seconds or defer. A Form button decodes to `{ formId }`: answer with a `MODAL` (type 9) of `formModal(formId, result.forms[formId])`, then `decodeModalSubmit`. 40 components and 4,000 characters per message. |
| Telegram | `output` is `{ blocks, keyboard }`, sent with `sendRichMessage` and edited in place. Callback data is 64 bytes, so option values must be short ids. |
| WhatsApp | `output` is an array of Cloud API payloads; add `messaging_product` and `to`, send in order. Messages cannot be edited: each interaction sends a new card. 3 buttons per card, 10 options per list. |

Content over a platform limit is dropped with a console warning.

## Charts

The model writes `Chart(type, labels, values, title?, series?, xLabel?, yLabel?)` with `bar`, `line`, `pie`, or `area`.

- **Slack** renders them natively, up to 2 per message.
- **Other platforms** get a marker in `output` and a `ChartSpec` in `result.charts`. Render each with `renderChartPng(spec)` (or `{ theme: "dark" }`), upload it, and replace the marker for `spec.id`.

## Common mistakes

- Using `MemoryStore` in production, so buttons stop working after a deploy.
- Missing the action or modal-submit handler, so clicks or form submits do nothing.
- Calling the model again on a click instead of `handleAction` / `applyInteraction`.
- Sending markdown text from the model instead of the card's `output`, or using a web library's prompt.
- Saving only the rendered output: the store needs the program `source` and `state`.
- Installing recharts 3 for chart images.
