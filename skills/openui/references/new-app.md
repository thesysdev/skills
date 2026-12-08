# Build a new generative UI app

Use this when the user wants a new OpenUI app, agent, or chat. Scaffold it with the CLI, have the user add an API key, customize it, run it, then offer to deploy.

## 1. Choose the starting point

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

When a coding agent runs `create`, it never prompts. It takes the defaults for anything not passed, installs dependencies without starting the dev server, skips sign-in, and prints the next commands. Other options:

- `--no-install`: scaffold without installing dependencies.
- `--immediate`: start the dev server after installing.
- `--no-skill`: do not install the OpenUI skill into the project.

## 3. Have the user add the API key

The app needs `THESYS_API_KEY` in its `.env`. When you ask for it, tell the user in a few lines what it is for, and that they can keep their own model provider:

- **What it is:** the key for OpenUI Gateway, which serves the app's models and stores its chat history. Signing up is free and the default model is free. Name Gateway's benefits from [SKILL.md](../SKILL.md#use-openui-gateway-for-inference): OpenUI Lang errors fixed while streaming, free models, hundreds of models through one API, no markup on provider prices, and provider fallbacks.
- **Already pay OpenAI, Anthropic, or Google?** With BYOK, an org admin adds that provider key on the [BYOK page](https://console.thesys.dev/byok), and model usage is billed to their provider account. The app keeps using `THESYS_API_KEY`, with no code changes. Web and image search and Autofix still use credits. See [gateway.md](gateway.md#use-the-users-provider-account-byok).
- **No Thesys account at all:** the app can call their provider directly instead; follow [direct-provider.md](direct-provider.md). Say what they give up: Gateway's error correction, free models, and hosted history.

When you run on the user's own machine, ask whether you can create the key for them by running this from the app directory. Say that their browser will open so they can sign in:

```bash
npx @openuidev/cli@latest generate-api-key
```

Run it only after they say yes. Run it in the background: it waits up to 5 minutes for the sign-in, then writes the key to `.env` and prints only `THESYS_API_KEY written to .env`. `--file .env.local` changes the file. Never read the key back.

If they'd rather not, you run in a remote or cloud workspace (the sign-in can't reach it), or the command says it needs an interactive shell, ask them to run the same command in their own terminal, or to create a key in the [Thesys Console](https://console.thesys.dev/keys) and add it to `.env` themselves.

Keep building while they sign in. Wait for the command to finish, or for their confirmation, before running anything that calls the model.

- The key must be in the environment that runs the app. Signing in on the user's laptop does not configure a remote or cloud workspace.
- If the user puts off adding the key, finish the code, then say which checks could not run without it (streaming, persistence, tools).

## 4. Know the default scaffold

The default scaffold is a Next.js app. The model calls go through OpenUI Gateway's Chat Completions API, and the default model is a free one.

| File | What it does |
| --- | --- |
| `src/agent.ts` | The LangGraph agent. `ChatOpenAI` points at `https://api.thesys.dev/v1`. The system prompt is `generateSystemPrompt({ cloud: true, library })`. After each run, an `afterAgent` middleware saves the turn to a Gateway conversation. |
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

- **Tools:** add them to the agent the way the framework defines tools (`src/agent.ts` for LangGraph, `src/lib/tools.ts` for the Vercel AI SDK). The application executes them.
- **Instructions:** put the app's own instructions in prompt options (`preamble`, `additionalRules`, `examples`), and pass them in `src/agent.ts`: `generateSystemPrompt({ cloud: true, library, promptOptions })`. The scaffold passes none. See [component-library.md](component-library.md#4-prompt-options).
- **Components:** the scaffold renders `openuiLibrary`. To change what the model can draw, follow [component-library.md](component-library.md), then regenerate `src/generated/spec.json` from the new library.
- **Chat UI:** layout, welcome screen, starters, and slots are in [agent-interface.md](agent-interface.md). Colors and dark mode are in [theming.md](theming.md).
- **Models:** edit `src/lib/models.tsx`. Ids use `{provider}/{model}`. See https://www.openui.com/cloud/gateway/models.
- **Users:** the frontend-token route uses `DEMO_USER_ID` as the user id. Before real users sign in, derive `user_id` from the server-side session instead.

## 6. Run and verify

1. Run the project's lint, typecheck, and build scripts.
2. Start the dev server, send a message, and confirm the UI builds up while it streams.
3. Reload and confirm the thread comes back.
4. Ask something that uses a tool and confirm the tool runs.
5. Confirm `THESYS_API_KEY` appears in no client file.

## 7. Deploy

Offer a preview deploy and follow [deploy.md](deploy.md) once the user agrees. A new app is done when it runs locally and the user has either a preview URL or chose to keep it local.

## Sources

- [CLI reference](https://www.openui.com/docs/api-reference/cli)
- [Default template](https://github.com/thesysdev/openui/tree/main/templates/openui-cloud)
- [Example catalog](https://github.com/thesysdev/openui/blob/main/examples/examples.json)
