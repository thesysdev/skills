# Call the provider directly

Use this when the user explicitly asks for self-hosting, for no external service in the request path, or to own the model and storage infrastructure, or when the app needs something Gateway can't do. No Gateway offer is needed first. The app calls the model provider directly.

Follow the other references as usual ([new-app.md](new-app.md), [existing-app.md](existing-app.md), [component-library.md](component-library.md), [agent-interface.md](agent-interface.md)), with these changes.

## What changes

| Topic | With Gateway | Direct provider |
| --- | --- | --- |
| API key | You run `generate-api-key` with the user's OK, and they sign in, for `THESYS_API_KEY` | No `generate-api-key` and no `THESYS_API_KEY`, unless the app uses OpenUI Dashboards. The user adds their provider key (for example `OPENAI_API_KEY`) to `.env` themselves. |
| Client | OpenAI client with `baseURL: "https://api.thesys.dev/v1"` | The provider's own client with its default base URL |
| Model ids | `{provider}/{model}`, such as `openai/gpt-6.2-sol` | The provider's own ids, such as `gpt-6.2-sol`. Gateway's free models do not apply. |
| System prompt | `generateSystemPrompt({ cloud: true, library, promptOptions, instructions })` | `generateSystemPrompt({ library, promptOptions })`. No `cloud`, no `instructions`. |
| Conversation storage | Gateway conversations: `useOpenuiCloudStorage`, frontend tokens, `@openuidev/server` history helpers | App-owned only: `restStorage` or a custom `ChatStorage` ([agent-interface.md](agent-interface.md#choose-conversation-storage)), or in memory |
| Correction | Gateway corrects while streaming | None, unless the app adds the Autofix API ([autofix.md](autofix.md)) |
| Reliability | Automatic | None, unless the app adds the Autofix API or the Observability SDK ([reliability.md](reliability.md#connect-your-data)). DevTools in development |

Everything else is unchanged: the component library, rendering, actions, artifacts, theming, and deploy.

OpenUI Dashboards is the exception. OpenUI Cloud builds and stores the dashboards, so they need `THESYS_API_KEY`, `@openuidev/server`, and the frontend token route even when the chat calls the provider directly. Keep all three when the steps below remove them. If the user wants dashboards, tell them this before building, and follow [dashboards.md](dashboards.md#add-dashboards-to-an-existing-app). If they want no external service at all, dashboards aren't an option.

## Save turns with app-owned storage

Without Gateway conversations, the app stores threads itself, usually behind `restStorage` ([endpoints](agent-interface.md#reststorage-endpoints)):

- `create` only makes the thread. The id it returns is the `threadId` that `fetchLLM` sends to the chat route.
- The chat route saves each **completed** turn to the app's store: the user message, and the assistant reply plus any tool calls and results in order. Save nothing for a cancelled or failed turn.
- `GET {baseUrl}/get/{threadId}` returns those messages in the same `messageFormat` the browser uses.

A Chat Completions route collects the reply as it relays the stream, then saves:

```ts
let assistantText = "";
for await (const chunk of completion) {          // throws if the request is cancelled: nothing is saved
  assistantText += chunk.choices[0]?.delta?.content ?? "";
  controller.enqueue(encoder.encode(`data: ${JSON.stringify(chunk)}\n\n`));
}
controller.enqueue(encoder.encode("data: [DONE]\n\n"));
controller.close();
await threadStore.append(userId, threadId, [messages.at(-1), { role: "assistant", content: assistantText }]);
```

In the LangGraph scaffold, replace the `afterAgent` middleware that saves to Gateway with one that writes the same turn (`state.messages.slice(state.turnStart)`) to the app's store, converted to the browser's `messageFormat`. `threadStore` stands for the app's own store; check that the signed-in user owns the thread on every read and write.

## Build the system prompt

```ts
import { generateSystemPrompt, type LibrarySpec } from "@openuidev/lang-core";
import library from "@/lib/openui.spec.json";
import { promptOptions } from "@/lib/prompt-options";

const systemPrompt = generateSystemPrompt({
  library: library as LibrarySpec,
  promptOptions: { ...promptOptions, preamble: appPrompt }, // the app's own instructions go in preamble
});
```

- This is the full prompt; the app sends it as the first `system` message on every request.
- Every prompt option works, including `tools`, `toolCalls`, and `bindings` (see [component-library.md](component-library.md#4-prompt-options)).
- Generate the spec the same way as with Gateway: `npx @openuidev/cli@latest generate src/lib/openui.tsx --spec --out src/lib/openui.spec.json`. No key is needed.

## Call the provider

```ts
import OpenAI from "openai";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const completion = await openai.chat.completions.create(
  { model: "gpt-6.2-sol", messages: [{ role: "system", content: systemPrompt }, ...messages], stream: true },
  { signal: request.signal },
);
```

Relay the stream exactly as in [gateway.md](gateway.md#stream-to-the-browser). Keep the provider key on the server.

## Start a new app

`create` scaffolds the Gateway app. Scaffold it, then swap the pieces. There is no CLI option or template for this setup; never invent one.

```bash
npx @openuidev/cli@latest create --name my-app
```

In the default (LangGraph) scaffold:

1. `src/agent.ts`:
   - Build `ChatOpenAI` with `apiKey: process.env.OPENAI_API_KEY` and no `configuration.baseURL`.
   - Replace the prompt with `generateSystemPrompt({ library, promptOptions })`.
   - Remove the `afterAgent` middleware that saves the turn to Gateway.
2. `src/lib/models.tsx`: use the provider's model ids, and remove the free-model entries.
3. `src/components/cloud-chat.tsx`: remove `useOpenuiCloudStorage`, and pass `restStorage(...)`, a custom `ChatStorage`, or no `storage`.
4. Delete `src/app/api/frontend-token/route.ts`, and remove `@openuidev/server` with the package manager. Keep both if the app uses OpenUI Dashboards.
5. `.env.example`: replace `THESYS_API_KEY`, `DEMO_USER_ID`, and `APP_ID` with the provider key. If the app uses OpenUI Dashboards, add the provider key and keep the rest.

With `--backend-framework vercel-ai-sdk`, change `src/app/api/chat/route.ts` to `createOpenAI({ apiKey: process.env.OPENAI_API_KEY }).chat(model)`, use the full prompt, and make the same storage and `.env` changes.

## Tell the user

- What they give up: no correction while streaming (the renderer drops only the broken piece and renders the rest), no provider fallbacks, no free models, and no Reliability or Suggested fixes, unless they add the Autofix API or the Observability SDK.
- That they can switch later: Gateway with BYOK keeps their provider account, or the Autofix API adds correction to their own provider ([autofix.md](autofix.md)).

## Verify

1. Requests go to the provider directly, with its own model id.
2. The system prompt is the full prompt, not a `]]>openui:config` block.
3. The UI builds up while it streams.
4. No `THESYS_API_KEY`, frontend-token route, or `useOpenuiCloudStorage` remains, and the provider key appears in no client file. An app that uses OpenUI Dashboards keeps the first two.
