# OpenUI Skill

Agent-ready guidance for building generative UI with [OpenUI](https://www.openui.com/). This repository contains one skill that helps AI coding assistants build OpenUI apps, add generative UI to existing apps, and run them on OpenUI Gateway.

## Installation

```bash
npx skills add thesysdev/skills
```

Once installed, try prompts such as:

- "Set up OpenUI." The skill asks whether to build a new app, build a live dashboards app, or move your existing one onto OpenUI Gateway.
- "Build a generative UI agent that answers questions about our sales data."
- "Start a new OpenUI app with the shadcn design system."
- "Add generative UI to my assistant-ui chat."
- "Move my OpenAI Chat Completions backend to OpenUI Gateway."
- "Build a custom OpenUI component library for these domain objects."
- "Add an agent that builds live dashboards from our orders data."
- "Deploy this app and give me a preview URL."
- "Make our Slack bot answer with interactive cards instead of markdown."

## Skill contents

| File | Covers |
| --- | --- |
| [`SKILL.md`](skills/openui/SKILL.md) | What OpenUI is, which reference to read for each job, the rules every task follows, and the package map |
| [`quickstart.md`](skills/openui/references/quickstart.md) | The setup conversation: where the user is, new or existing app, the API key before any code, one test message, and the free-model card |
| [`new-app.md`](skills/openui/references/new-app.md) | Scaffolding with `npx @openuidev/cli@latest create`, the API key before building, the default scaffold, customizing, and verifying with one message |
| [`existing-app.md`](skills/openui/references/existing-app.md) | Adding a component library, pointing the backend at Gateway, and rendering in assistant-ui, CopilotKit, or a custom chat |
| [`models-and-credits.md`](skills/openui/references/models-and-credits.md) | Where the model id lives, moving off a free model (credits, another model, or BYOK), and out-of-credits errors |
| [`gateway.md`](skills/openui/references/gateway.md) | Gateway with Chat Completions: client setup, BYOK, the system prompt, conversation storage, tools, and security |
| [`gateway-responses.md`](skills/openui/references/gateway-responses.md) | Apps that already use the Responses API: history models and hosted tools |
| [`direct-provider.md`](skills/openui/references/direct-provider.md) | Apps that call their own model provider directly: provider client, full prompt, app-owned storage |
| [`autofix.md`](skills/openui/references/autofix.md) | Correcting OpenUI Lang when inference stays with the user's provider |
| [`search.md`](skills/openui/references/search.md) | Web and image search: the Responses API's built-in tools, the Search API endpoints for an agent's own search tools, and the free search quota |
| [`component-library.md`](skills/openui/references/component-library.md) | Defining and extending libraries, generating the spec, and keeping stored responses compatible |
| [`agent-interface.md`](skills/openui/references/agent-interface.md) | Agent Interface: stream adapters, storage, shell slots, and navigation |
| [`artifacts.md`](skills/openui/references/artifacts.md) | Tool output as artifacts: renderers, parser inputs, and storage |
| [`dashboards.md`](skills/openui/references/dashboards.md) | OpenUI Dashboards, live dashboards an agent builds: `defineDashboard`, data tools, create, edit, and get tools, the interpreter route, the frontend token, and rendering |
| [`dashboards-tools.md`](skills/openui/references/dashboards-tools.md) | Tools and prompts for OpenUI Dashboards: describing data tools, SQL and other query tools, tool rounds, MCP servers, teaching the agent to write dashboard prompts, and writing its dashboard tools yourself |
| [`dashboards-python.md`](skills/openui/references/dashboards-python.md) | OpenUI Dashboards from a Python server |
| [`dashboards-manage.md`](skills/openui/references/dashboards-manage.md) | Managing OpenUI Dashboards: who can do what, listing, pinning, renaming, sharing, and deleting, and managing them from the server |
| [`dashboards-errors.md`](skills/openui/references/dashboards-errors.md) | Fixing OpenUI Dashboards: failed builds and edits, and sections that show an error or no data |
| [`theming.md`](skills/openui/references/theming.md) | `ThemeProvider`, tokens, and light/dark/system mode |
| [`reliability.md`](skills/openui/references/reliability.md) | DevTools, Reliability (Monitor, Debug, Autofix), and fixing generation errors |
| [`deploy.md`](skills/openui/references/deploy.md) | `npx @openuidev/cli@latest deploy` and its options |
| [`openui-lang.md`](skills/openui/references/openui-lang.md) | OpenUI Lang 1.0: syntax, state, queries, actions, errors, and validation |
| [`examples.md`](skills/openui/references/examples.md) | Where the example catalog lives and how to use it |
| [`ios.md`](skills/openui/references/ios.md) | SwiftUI apps: install, typed components, forms, actions, tools, the library, spec export, streamed rendering, and common mistakes |
| [`android.md`](skills/openui/references/android.md) | Jetpack Compose apps: install, KSP components, forms, actions, tools, the library, spec export, streamed rendering, and common mistakes |
| [`channels.md`](skills/openui/references/channels.md) | Slack, Microsoft Teams, Discord, Telegram, and WhatsApp bots: `createSlackUI`, `createEngine`, interactions, the message store, platform limits, and charts |

## Learn more

- [OpenUI documentation](https://www.openui.com/docs)
- [OpenUI Gateway](https://www.openui.com/docs/gateway)
- [Reliability](https://www.openui.com/docs/reliability)
- [OpenUI source and examples](https://github.com/thesysdev/openui)
- [OpenUI Lang specification](https://github.com/thesysdev/openui/tree/main/spec)
