# Build a new generative UI app

Use this when the user wants a new OpenUI app, agent, or chat. Scaffold it with the CLI, have the user add an API key, customize it, and send one test message. What to ask and when is in [quickstart.md](quickstart.md); this file has the build steps.

## 1. Choose the starting point

Know what to build first: the kind of agent and, for a domain-specific one, its domain ([quickstart.md](quickstart.md#2-what-to-build-new-app-or-one-confirm-existing-app)). A live dashboard builder uses OpenUI Dashboards: follow [dashboards.md](dashboards.md).

Read the example catalog at https://github.com/thesysdev/openui/blob/main/examples/examples.json. Each entry has a `path` and a `description`.

- **An example matches the request** (a framework, design system, platform, or use case it names): scaffold that example. Its name is the last segment of its `path`, for example `shadcn` for `design-systems/shadcn` or `fastapi` for `app-frameworks/fastapi`.

  ```bash
  npx @openuidev/cli@latest create --name my-app --example shadcn
  ```

- **No example matches:** scaffold the default agent and build the rest yourself. Choose the backend framework the user asked for; otherwise keep the default, `langgraph`.

  ```bash
  npx @openuidev/cli@latest create --name my-app
  npx @openuidev/cli@latest create --name my-app --backend-framework vercel-ai-sdk
  npx @openuidev/cli@latest create --name my-app --backend-framework vercel-eve
  ```

`--example` and `--backend-framework` cannot be combined. An existing `--name` directory is an error.

If the user explicitly asks for self-hosting, no external service, or owning the model infrastructure, or the app needs something Gateway can't do, follow [direct-provider.md](direct-provider.md) instead of steps 3 and 4.

## 2. Run `create`

When a coding agent runs `create`, it never prompts (checked with `@openuidev/cli` 0.6.4 on 2026-12-15). It takes the defaults for anything not passed, installs dependencies without starting the dev server, skips sign-in, and prints the next commands. Other options:

- `--no-install`: scaffold without installing dependencies.
- `--immediate`: start the dev server after installing.
- `--no-skill`: do not install the OpenUI skill into the project.

## 3. Get the API key before building

Do this right after `create`, before writing any domain code, so the app can be tested the moment it's built. The app needs `THESYS_API_KEY` in its `.env`, or in `.env.local` if that's the file its README names, as in many examples. It is the key for OpenUI Gateway, which serves the app's models and stores its chat history. Signing up and the default model are free.

- A user who already pays OpenAI, Anthropic, or Google can use BYOK: an org admin adds that provider key on the [Add a provider key page](https://console.thesys.dev/byok/add?from=agent), and model usage is billed to their provider account. The app keeps using `THESYS_API_KEY`, with no code changes. Web and image search and Autofix API calls still use credits. See [gateway.md](gateway.md#use-the-users-provider-account-byok).
- A user who wants no Thesys account can call their provider directly: follow [direct-provider.md](direct-provider.md). The app then has no streaming error correction, free models, or hosted history.

Ask the user which of two ways they want, and wait for the answer. [quickstart.md](quickstart.md#4-api-key-before-any-build-or-integration-code) has the question, and what to do for each answer:

- **A. Use CLI command.** You run `npx @openuidev/cli@latest generate-api-key` from the app folder, with `--file .env.local` if the app keeps its key there, in the background, and they approve the sign-in. If the command can't open a browser, they run it themselves.
- **B. Create it in the console.** They create a key at https://console.thesys.dev/keys/create?from=agent and paste it into the same file.

Then check the key without printing it:

```bash
command grep -qsE '^THESYS_API_KEY=.?[[:alnum:]]' .env .env.local && echo "THESYS_API_KEY is set" || echo "THESYS_API_KEY is missing"
```

Keep `command`: some agents' shells wrap `grep`, and the wrapper fails when one of the two files doesn't exist, even if the key is in the other.

Wait for the key before building. Never offer "I'll add it later", and never read the key back.

- The key must be in the environment that runs the app. Signing in on the user's laptop does not configure a remote or cloud workspace.

## 4. Know the default scaffold

The default scaffold is a Next.js app. The model calls go through OpenUI Gateway's Chat Completions API, and the default model is a free one.

| File | What it does |
| --- | --- |
| `src/agent.ts` | The LangGraph agent. `ChatOpenAI` points at `https://api.thesys.dev/v1`. The system prompt is `generateSystemPrompt({ library, promptOptions })`, the same prompt as without Gateway. After each run, an `afterAgent` middleware saves the turn to a Gateway conversation. |
| `src/app/api/chat/route.ts` | Validates the request and streams the agent's LangGraph events. |
| `src/app/api/frontend-token/route.ts` | Mints the short-lived browser token for conversation storage. |
| `src/components/cloud-chat.tsx` | `AgentInterface`, wired with `fetchLLM`, `langGraphAdapter()`, `langGraphMessageFormat`, and `useOpenuiCloudStorage`. |
| `src/generated/spec.json` | The library spec the server sends to the model. |
| `src/lib/models.tsx` | The model list for the model switcher. The route accepts only these ids. |
| `src/lib/tools/` | A sample `get_weather` tool. |

The overlays change the backend:

- **`vercel-ai-sdk`:** `src/app/api/chat/route.ts` calls `streamText` with `createOpenAI({ baseURL: "https://api.thesys.dev/v1" })`. The browser uses `vercelAIAdapter()` and `vercelAIMessageFormat`. The route does not save turns to the Gateway conversation.
- **`vercel-eve`:** an Eve agent under `agent/`, rendered through Agent Interface.

An `--example` scaffold has its own layout. Read its README before editing.

## 5. Customize

Keep the scaffold's chat UI, threads, model switcher and starters. Write only what the domain needs: the instructions, the tools, the starter prompts, the welcome text and the app's name. In test runs, rebuilding parts the scaffold already had made builds take over five minutes.

- **Tools:** add them to the agent the way the framework defines tools (`src/agent.ts` for LangGraph, `src/lib/tools.ts` for the Vercel AI SDK). The application executes them.
- **Instructions:** append the app's own instructions after the OpenUI prompt in `src/agent.ts`: `[generateSystemPrompt({ library, promptOptions }), instructions].join("\n\n")`. The scaffold already passes `promptOptions`, which teach the model its component library, so keep them. To teach it new components, see [component-library.md](component-library.md#4-prompt-options).
- **Components:** the scaffold uses `library` from `@openuidev/intelligent-ui-library`. `src/lib/library.ts` exports it for the server's spec, and `src/components/cloud-chat.tsx` renders it. To change what the model can draw, follow [component-library.md](component-library.md), use the new library in both files, then run `npm run generate` to update `src/generated/spec.json`.
- **Chat UI:** layout, welcome screen, starters, and slots are in [agent-interface.md](agent-interface.md). Colors and dark mode are in [theming.md](theming.md).
- **Models:** keep the free default model until the first reply renders, and don't ask the user to choose one before then. If the template comes with a paid model, ask first ([quickstart.md](quickstart.md#6-one-test-message)). To switch later, follow [models-and-credits.md](models-and-credits.md).
- **Users:** the frontend-token route uses `DEMO_USER_ID` as the user id. Before real users sign in, derive `user_id` from the server-side session instead.

## 6. Run and verify

1. Run the project's lint and typecheck scripts.
2. Check that the model is a free one, or that the user chose to keep a paid one ([quickstart.md](quickstart.md#6-one-test-message)).
3. Start the dev server, open the app in a preview pane if there is one, and send one message that uses the app's main tool. It works when the reply streams in, builds up the UI live, shows the tool's result and finishes with no console errors. Tell the user what you sent and what came back.

That one message is the check. Offer these fuller checks, but run them only if the user asks:

- Run the build script.
- Reload, and confirm the thread comes back.
- Confirm `THESYS_API_KEY` appears in no client file.

## 7. Done

The app is done when the first reply renders. Then say it's on a free model and offer the upgrade ([quickstart.md](quickstart.md#7-the-free-model-card)).

Don't offer to deploy it. Follow [deploy.md](deploy.md) only when the user asks.

## Sources

- [CLI reference](https://www.openui.com/docs/api-reference/cli)
- [Default template](https://github.com/thesysdev/openui/tree/main/templates/openui-cloud)
- [Example catalog](https://github.com/thesysdev/openui/blob/main/examples/examples.json)
