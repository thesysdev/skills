# Add generative UI to an existing app

Use this when the user has an app and wants its model responses to render as UI. Three pieces change: a component library, the backend's model call, and the chat UI's assistant message. Everything else stays. What to ask and when is in [quickstart.md](quickstart.md); this file has the build steps.

## 1. Inventory the app

Before editing, find:

- the framework, router, and package manager;
- the chat UI, if any: assistant-ui, CopilotKit, a hand-built message list, or none;
- the backend route that calls the model, and the client it uses (OpenAI SDK, Anthropic SDK, LangChain, Vercel AI SDK, or none);
- how messages are stored, and how users are authenticated;
- whether the app already generates UI (its own prompt and renderer, or an OpenUI setup that calls its provider directly).

Run the app's tests if it has them, so you know what passed before you changed anything.

Then give a two-line summary of what you found and ask one confirm: the same assistant with its replies rendered as live UI, the same tools and storage, a backup first, and a free model for the first test ([quickstart.md](quickstart.md#2-what-to-build-new-app-or-one-confirm-existing-app) has the wording). Don't ask about the domain or which model to use: the app already has both, and it starts on a free model.

Settle the rest from the request and the code:
- **Replace or run beside.** Decide whether Gateway replaces the current model path or runs beside it. Ask only when the request leaves this open and it matters. Never silently delete a working backend.
- **UI generation.** An app that already generates its own UI keeps its prompt and validation unless the user asks to switch to OpenUI.
- **Stored history.** Moving code to Gateway does not move stored history. Treat any data migration as a separate task; see [gateway.md](gateway.md#conversations-api).

Before editing:
- **Get the API key.** The app needs `THESYS_API_KEY` before you change any code, so the first test can run as soon as the integration is in. Ask which of the two ways the user wants, as in [quickstart.md](quickstart.md#4-api-key-before-any-build-or-integration-code), and never offer "I'll add it later".
- **Back up the files you'll change.** If the app is in git with no uncommitted changes, git is the backup: say which commit you started from. Otherwise save them first, for example `tar czf backup-pre-openui.tar.gz <the files>`, and tell the user where the backup is.

## 2. Define the component library

Create `src/lib/openui.tsx` for the browser and `src/lib/prompt-options.ts` for the server. Start with the built-in library:

```tsx
// src/lib/openui.tsx
export { openuiLibrary as library } from "@openuidev/react-ui";
```

```ts
// src/lib/prompt-options.ts — safe to import on the server
export { openuiPromptOptions as promptOptions } from "@openuidev/react-ui/genui-lib/prompt-options";
```

If the app already has OpenUI files at other paths, keep those paths.

Use a custom library when the app has its own design system or domain components; see [component-library.md](component-library.md).

Install the packages with the project's package manager: `@openuidev/react-lang`, `@openuidev/react-ui`, and `@openuidev/lang-core`. Leave out `@openuidev/react-ui` if the app uses only its own components.

Serialize the library for the server:

```bash
npx @openuidev/cli@latest generate src/lib/openui.tsx --spec --out src/lib/openui.spec.json
```

Regenerate the spec whenever the library changes, for example from a `prebuild` script.

## 3. Point the backend at Gateway

- **The app already uses Gateway at `https://api.thesys.dev/v1/embed`:** change the base URL to `https://api.thesys.dev/v1`. `/v1/embed` is deprecated. Requests and responses are the same, so nothing else changes.
- **The app calls a model with the OpenAI client:** keep it and change three things: the key, the base URL, and the model id. The model id comes from `OPENUI_MODEL` (below).
- **The app uses another client** (Anthropic SDK, LangChain, Vercel AI SDK with another provider): switch the model call to the OpenAI client, or to the framework's OpenAI-compatible model with a custom base URL:
  - LangChain: `new ChatOpenAI({ model, apiKey, configuration: { baseURL } })`.
  - Vercel AI SDK: `createOpenAI({ apiKey, baseURL }).chat(process.env.OPENUI_MODEL!)`. Use `.chat(...)`: calling the provider directly uses the Responses API.
- **The app has no backend route:** write one with the OpenAI client in the app's framework.

```ts
import OpenAI from "openai";
import { generateSystemPrompt, type LibrarySpec } from "@openuidev/lang-core";
import library from "@/lib/openui.spec.json";
import { promptOptions } from "@/lib/prompt-options";

const gateway = new OpenAI({
  apiKey: process.env.THESYS_API_KEY,
  baseURL: "https://api.thesys.dev/v1",
});

const completion = await gateway.chat.completions.create({
  model: process.env.OPENUI_MODEL!,
  messages: [
    {
      role: "system",
      content: generateSystemPrompt({
        cloud: true,
        library: library as LibrarySpec,
        promptOptions,
        instructions: appPrompt,
      }),
    },
    ...messages,
  ],
  stream: true,
});
```

- **The model id lives in `OPENUI_MODEL`.** Add `OPENUI_MODEL=google/gemini-4-hydrogen-free` to `.env` and to `.env.example`, so the first test runs on a free model and switching later is a one-line change ([models-and-credits.md](models-and-credits.md)). Note the model the app used before: the free-model card offers it back.
- Model ids are `{provider}/{model}`: `gpt-6.2-sol` becomes `openai/gpt-6.2-sol`. An env var holding a bare id needs the prefix too.
- If the app already has a system prompt, pass it as `instructions` (`appPrompt` above). Remove lines that ask for Markdown or plain-prose answers; they conflict with OpenUI Lang.
- Keep the existing message history, streaming, and tool loop. If the route did not stream, make it stream, so the UI builds up as it arrives.
- If the route wraps the stream with Autofix (`createAutofix`), remove the wrapper: Gateway corrects the output while it streams. `toResponse()` returned Chat Completions SSE; return the same format yourself (see [gateway.md](gateway.md#stream-to-the-browser)), so the browser's adapter keeps working.
- If the app is an OpenUI app that calls its provider directly, replace its full prompt (`library.prompt()`, or `generateSystemPrompt` without `cloud`) with the `cloud: true` prompt, and remove any home-grown parse-and-retry correction loop. Send exactly one OpenUI prompt per request.
- Once the Gateway path passes its checks, remove `OPENAI_API_KEY` and other provider keys the app no longer uses from `.env.example`.

The key is already in the app's environment from step 1; see "Never handle API keys" in [SKILL.md](../SKILL.md#never-handle-api-keys). [gateway.md](gateway.md) covers models, BYOK, history, tools, and security.

If the user explicitly declines Gateway for inference, follow [autofix-api.md](autofix-api.md) instead of this step. If they explicitly ask for self-hosting, no external service, or owning the model infrastructure, or the app needs something Gateway can't do, follow [direct-provider.md](direct-provider.md).

## 4. Render in the chat UI

The chat UI keeps its message list, composer, threads, and transport. Only the assistant message changes.

| The app has | Change |
| --- | --- |
| assistant-ui | The assistant message's text part: pass an OpenUI component as `Text` to `MessagePrimitive.Parts` |
| CopilotKit | `CopilotChat`'s `messageView.assistantMessage.markdownRenderer` |
| A hand-built chat | The assistant message component |
| No chat UI | Add `AgentInterface`; see [agent-interface.md](agent-interface.md) |

Whatever the chat UI, the renderer needs:

- **The same library as the server.** Import `library` from `src/lib/openui.tsx`.
- **The styles,** when using the built-in library. Import `@openuidev/react-ui/styles/index.css` once, from the global stylesheet. With Tailwind v4, import `@openuidev/react-ui/layered/styles/index.css` instead.
- **`isStreaming`,** true until the response stream closes.
- **`onAction`.** Without it, buttons and forms in the generated UI do nothing.
- **Every reply, plain text too.** `Renderer` shows nothing for a reply with no UI, such as a refusal or a message saved before OpenUI. Let it decide, and show the text when it finds no UI:

  ```tsx
  import { useState } from "react";
  import { parseMessage, Renderer } from "@openuidev/react-lang";

  function Reply({ text, isStreaming, onAction }) {
    const [hasUI, setHasUI] = useState(true);
    return (
      <>
        <Renderer response={text} library={library} isStreaming={isStreaming} onAction={onAction}
          onParseResult={(result) => setHasUI(Boolean(result?.root))} />
        {!hasUI && !isStreaming && <p>{parseMessage(text).content}</p>}
      </>
    );
  }
  ```

  Don't write your own check for what looks like UI. A reply can start with a marker line or sit inside a code fence, and `Renderer` reads both. It logs a parse error in the console for each plain-text reply, which is expected.

assistant-ui:

```tsx
"use client";

import { MessagePrimitive, useAui, type TextMessagePartProps } from "@assistant-ui/react";
import { BuiltinActionType, Renderer, type ActionEvent } from "@openuidev/react-lang";
import { library } from "@/lib/openui";

function toModelMessage(event: ActionEvent) {
  const lines = [`User clicked: ${event.humanFriendlyMessage}`];
  if (event.formState) lines.push(`Form values: ${JSON.stringify(event.formState)}`);
  return lines.join("\n");
}

function OpenUIText({ text, status }: TextMessagePartProps) {
  const aui = useAui();
  const onAction = (event: ActionEvent) => {
    if (event.type === BuiltinActionType.ContinueConversation) {
      aui.thread.append({ role: "user", content: [{ type: "text", text: toModelMessage(event) }] });
    } else if (event.type === BuiltinActionType.OpenUrl) {
      window.open(String(event.params?.url), "_blank", "noopener,noreferrer");
    }
  };
  return (
    <Renderer
      response={text}
      library={library}
      isStreaming={status.type === "running"}
      onAction={onAction}
    />
  );
}

export function AssistantMessage() {
  return (
    <MessagePrimitive.Root>
      <MessagePrimitive.Parts components={{ Text: OpenUIText }} />
    </MessagePrimitive.Root>
  );
}
```

`@openuidev/assistant-ui` is a different integration: the model emits OpenUI programs as **tool calls**, rendered as assistant-ui tool UIs, next to normal Markdown replies. Use it only when the user wants UI as an optional tool. Rendering the text part, as above, is the default; it is what Gateway corrects.

CopilotKit: render the same way in a `markdownRenderer` component that receives `{ content }`. In `onAction`, call `agent.addMessage({ id: crypto.randomUUID(), role: "user", content: toModelMessage(event) })` from `useAgent()`, then `copilotkit.runAgent({ agent })` from `useCopilotKit()`. Both hooks come from `@copilotkit/react-core/v2`.

A hand-built chat: render the `Reply` component above in the assistant message. In `onAction`, call the chat's existing send function. Show `event.humanFriendlyMessage` in the message list, and send `toModelMessage(event)` to the backend.

### Vue, Svelte, and Angular

The steps above use React. For other frameworks:

- **Skip the React parts:** the `src/lib/openui.tsx` and `prompt-options.ts` files from step 2, the `@openuidev/react-*` packages, the React UI stylesheet, and the React snippets in step 4. Steps 1, 3, and 5 apply unchanged.
- **The built-in libraries are React-only.** Define a small custom library with `@openuidev/vue-lang`, `@openuidev/svelte-lang`, or `@openuidev/angular-lang` (see [component-library.md](component-library.md)).
- **Matching examples:** start from `examples/app-frameworks/vue`, `svelte`, or `angular` in the OpenUI repo. They show the renderer, action handling, and how the server builds the prompt from the same library. Their chat state is TanStack AI (`createChat`, `useChat`, `injectChat`), and their server runs the app's tools with the `openai` SDK's `client.chat.completions.runTools()`.
- **The spec:** in SvelteKit, the server route can import the library itself (SvelteKit loads `.svelte` files on the server) and call `generateSystemPrompt({ cloud: true, library: library.toSpec(), promptOptions })`, as the Svelte example does. Otherwise: `npx @openuidev/cli@latest generate` loads React library files. It cannot load a library that imports `.vue` or `.svelte` files (it fails with `No loader is configured for ".vue" files`) or reads `import.meta.env` (it fails with `Cannot read properties of undefined (reading 'DEV')`). For other frameworks, follow the example:
  - Keep the component schemas and prompt options in a shared file with no framework code.
  - In the browser, build the library with the framework package's `createLibrary`.
  - On the server, build the same library with `createLibrary` and `defineComponent` from `@openuidev/lang-core`, passing `component: null` for each component.
  - Pass `library.toSpec()` and the prompt options to `generateSystemPrompt({ cloud: true, library, promptOptions })`.

  ```ts
  // shared/openui-schema.ts: no framework code; imported by browser and server
  import { z } from "zod/v4";

  export const definitions = {
    Paragraph: { description: "A paragraph of text.", props: z.object({ text: z.string() }) },
    Callout: {
      description: "A highlighted note.",
      props: z.object({ title: z.string(), body: z.string(), tone: z.enum(["info", "warning"]).optional() }),
    },
  };
  export const promptOptions = { additionalRules: ["Start every answer with a Paragraph."] };
  ```

  ```ts
  // server/openui.ts
  import { createLibrary, defineComponent, generateSystemPrompt } from "@openuidev/lang-core";
  import { z } from "zod/v4";
  import { definitions, promptOptions } from "../shared/openui-schema";

  const blocks = Object.entries(definitions).map(([name, d]) => defineComponent({ name, ...d, component: null }));
  const root = defineComponent({
    name: "Response",
    description: "Root container for every answer.",
    props: z.object({ children: z.array(z.union(blocks.map((b) => b.ref))) }),
    component: null,
  });
  const library = createLibrary({ root: "Response", components: [root, ...blocks] });

  export const systemPrompt = generateSystemPrompt({ cloud: true, library: library.toSpec(), promptOptions });
  ```

  The browser builds the same `Response` root and blocks with the framework package's `defineComponent`, using real components. Names, descriptions, and prop schemas must match exactly.
- **No built-in stylesheet:** style the components with the app's own CSS.
- **Angular names:**
  - `<openui-renderer [response] [library] [isStreaming] (action)>` is the renderer; `(error)`, `(parseResult)`, and `(stateUpdate)` are its other outputs.
  - Inside a component, `injectTriggerAction()` returns the function that fires an action.
  - A component declares `readonly props = input.required<z.infer<typeof schema>>()`. A form field reads its value with `field = injectStateField(() => ({ name: this.props().name, value: this.props().value }))` and binds it with `[(ngModel)]="field.value"`.
- **Vue names:**
  - `<Renderer :response :library :is-streaming @action>` is the renderer; `@error`, `@state-update`, and `@parse-result` are its other events.
  - A component declares `const p = defineProps<ComponentRenderProps<typeof schema>>()`, with the schema imported from a `.ts` file, and renders children with `<RenderNode :value="p.props.children" />`. A form field reads its value with `field = useStateField(() => p.props.name, () => p.props.value)` and binds it with `v-model="field.value"`.
  - Inside a component, `useTriggerAction()` returns the function that fires an action.
- **Svelte names:**
  - `<Renderer {response} {library} {isStreaming} onAction={...} />` is the renderer; `onError`, `onStateUpdate`, and `toolProvider` are its other props.
  - A component exports its schema from `<script module>` and declares `let { props, renderNode }: ComponentRenderProps<typeof schema> = $props()`; it renders children with `{@render renderNode(props.children)}`. A form field reads its value with `field = createStateField(() => props.name, () => props.value)` and binds it with `bind:value={field.value}`.
  - Inside a component's `<script>`, read `const ui = getOpenUIContext()` and `const formName = getFormName()` (both read Svelte context, so not inside a handler); the click handler calls `ui.triggerAction(props.label, formName, props.action)`. Read the context's fields as `ui.isStreaming`, not destructured.
- **Version match:** use the `@openuidev/lang-core` version that the renderer package depends on (check its `package.json`). `@openuidev/vue-lang`, `@openuidev/svelte-lang`, and `@openuidev/angular-lang` 1.3 depend on `lang-core` ~1.3. A mismatched `lang-core` on the server produces a prompt the renderer cannot parse.
- **Actions:** the renderer emits the same action events as React. Handle `continue_conversation` and `open_url` the same way.

In Next.js App Router, put `"use client"` at the top of any file that renders `Renderer` or `AgentInterface`. In Vite or strict TypeScript, CSS imports need `/// <reference types="vite/client" />` or `declare module "*.css";`.

## 5. Keep history correct

- Send earlier assistant turns back as the OpenUI Lang they were generated as, not as rendered text or a summary.
- A click in the generated UI arrives as a new user turn. Send the form values with it, as `toModelMessage` does.
- To keep form values after a reload, store them with the message and pass them back: `<Renderer initialState={message.formState} onStateUpdate={(state) => saveFormState(message.id, state)} />`.

## 6. Verify

1. Run the project's typecheck and its tests.
2. Start the app, open it in a preview pane if there is one, and send one message that uses the app's main tool. It works when the reply streams in, builds up the UI live and finishes with no console errors. Tell the user what you sent and what came back.

That one message is the check. Then say in one short list what changed and what stayed the same, where the backup is, and that the app is on a free model ([quickstart.md](quickstart.md#7-the-free-model-card)). If the user's own dev server is still running the old code, ask them to restart it.

Offer these fuller checks, but run them only if the user asks:

- Click a button and submit a form in the generated UI; confirm each sends a new turn with the form values.
- Reload a thread and confirm earlier responses still render.
- Run the build, and confirm `THESYS_API_KEY` appears in no client file.

## Sources

- [Choose a chat UI](https://www.openui.com/docs/build-agents/chat-ui)
- [assistant-ui](https://www.openui.com/docs/build-agents/assistant-ui), [CopilotKit](https://www.openui.com/docs/build-agents/copilotkit), [Custom chat UI](https://www.openui.com/docs/build-agents/custom-chat-ui)
- [Set up UI generation](https://www.openui.com/docs/build-agents/ui-generation)
- [Conversation history](https://www.openui.com/docs/build-agents/conversation-history)
- [Migrate to OpenUI Gateway](https://www.openui.com/docs/gateway/migrate-to-openui-gateway)
