# Set up OpenUI: the quickstart

Use this when the user asks to set up OpenUI or get started, or pastes the starter prompt: "Install the OpenUI skill with `npx skills add thesysdev/skills`, then use it to set up OpenUI." This file owns the conversation: what to ask, in what order, and what to say at each point. [new-app.md](new-app.md) and [existing-app.md](existing-app.md) hold the build steps.

A question or a bug fix never turns into setup. Answer it, and offer this flow only when the user asks to set something up.

## Work out where the user is

Before asking anything, check what is already there, in the folder you started in:

| State | How to tell | Start at |
| --- | --- | --- |
| Not set up | No project, or no `@openuidev/*` package in `package.json` | Step 1 |
| OpenUI app, no key | `@openuidev/*` is installed, and no env file sets `THESYS_API_KEY` | Step 4, then step 6 |
| Working on a free model | The key is set, and the model id ends in `-free`, Gateway's naming for free models | Step 7 |
| Working on a paid model | The key is set, and the model id has no `-free` | Nothing to set up. Help with what the user asks |
| Free limit hit | A request fails with `promotion_blocked` | [models-and-credits.md](models-and-credits.md) |
| No credits | A request fails with `insufficient_balance` | [models-and-credits.md](models-and-credits.md#no-credits-insufficient_balance) |

Check the key without printing it:

```bash
command grep -qsE '^THESYS_API_KEY=.?[[:alnum:]]' .env .env.local && echo "THESYS_API_KEY is set" || echo "THESYS_API_KEY is missing"
```

Keep `command`: some agents' shells wrap `grep`, and the wrapper fails when one of the two files doesn't exist, even if the key is in the other.

The skill can't read the credit balance, so it can't warn about low credits before a request fails.

## How to ask

Each choice below is a question the user answers, not information to read. Ask it, then stop until they answer.

- **Use your question tool** when you have one (`AskUserQuestion` in Claude Code), so the user clicks an option. The bold text is the option's label, the rest is its description, and the recommended option goes first. The tool adds its own free-text answer, so leave out "Something else".
- **Without one,** write the question and its lettered options, and end your message there.
- **Give an option's steps only after the user picks it.** Commands and links for every option at once leave nothing to answer.
- **One question at a time.** Skip a question the request already answers.

## Steps

### 1. New or existing app

First look for apps the user might mean: the folder you started in, and folders under it with a `package.json`, up to two levels deep. Don't search the rest of the machine. Then ask, offering up to two of them by name and path:

> Should I start a new OpenUI app, or add OpenUI to an app you already have?
>
> - **A. New app** (recommended when no app was found): scaffold a fresh Next.js app with the OpenUI CLI.
> - **B. Existing: `<app name>`** (`<path>`): integrate into it, keeping its framework, chat UI and auth.
> - **C. Something else:** type a folder path.

### 2. What to build (new app) or one confirm (existing app)

**New app.** Ask the kind of agent:

> What do you want to build with generative UI? OpenUI renders the model's replies as live components.
>
> - **A. General chat assistant:** replies come back as cards, tables, charts and forms instead of plain text.
> - **B. Data or analytics agent:** ask questions and get charts, stat tiles and tables back.
> - **C. Live dashboard builder, with OpenUI Dashboards:** an agent that creates and edits dashboards that load fresh data each time they open. Follow [dashboards.md](dashboards.md).
> - **D. Domain-specific agent:** something focused, such as a travel planner, shopping helper or support bot.

For D, ask the domain in its own turn: travel planner, shopping helper, recipe and meal planner, support bot, or something else they type. The answer sets the agent's instructions, tools and starters.

**Existing app.** Read it first ([existing-app.md](existing-app.md#1-inventory-the-app)), and run its tests if it has them. Then give a two-line summary and ask one question. Don't ask about the domain or the model: the app already has both. For example, for a music shop:

> This is a music shop. Its shopping assistant uses the OpenAI SDK with a tool loop on `gpt-6.2-sol`, plus a SQLite cart and checkout. All 17 tests pass.
>
> OpenUI drops in as a replacement: the same shopping assistant, with its replies rendered as live UI through OpenUI Gateway. Go ahead?
>
> - **A. Yes, same assistant with generative UI** (recommended): same tools, cart and checkout. I'll back up the files first, and it starts on a free model for the first test.
> - **B. Add live dashboards, with OpenUI Dashboards:** the assistant also creates and edits dashboards from the shop's data, which load fresh data each time they open. The rest of the app stays as it is.
> - **C. Change what it does first:** tell me what to add or change before I integrate.

For B, get the API key (step 4), back up the files, then follow [dashboards.md](dashboards.md#add-dashboards-to-an-existing-app) instead of step 5. The chat keeps its own model and provider. Offer B only when the app has data worth showing in a dashboard. If the user already asked for dashboards, don't ask this question: give the summary, say what you'll add, and go on.

### 3. Scaffold (new app only)

Run `create` as [new-app.md](new-app.md#1-choose-the-starting-point) says. Write no domain code yet.

### 4. API key, before any build or integration code

First find out which file the app keeps its key in, because apps differ: most scaffolds use `.env`, and many examples use `.env.local`. Use the file the app's README or its `generate:apiKey` script names, or else the one it already has. Only when there's neither, use `.env`. In Next.js and Vite, `.env.local` wins when both files set the same name, so a key saved in the other file can be ignored. The steps below say `.env`: name the app's file instead, to the user as well.

Say in one line why it's needed now, then ask how the user wants to create it. Don't show the command or the link yet:

> I scaffolded `workout-planner`. Before I build the workout parts, it needs a Thesys API key in `.env`, so I can test it with a real message as soon as it's built.
>
> How do you want to create the key?
>
> - **A. Use CLI command** (recommended): I run it, you approve the sign-in in your browser, and the key is saved to `.env`.
> - **B. Create it in the console:** you create the key in the Thesys Console and paste it into `.env`.

When they answer, do only the one they picked:

- **A.** Say that their browser is about to open, then run this yourself from the app folder:

  ```bash
  npx @openuidev/cli@latest generate-api-key
  ```

  - **Run it in the background,** or with a time limit above 5 minutes. It waits that long for the sign-in.
  - **Run it only when the key is missing.** Each run creates another key and replaces the one in the file.
  - **Add `--file .env.local` when the app keeps its key there.** Without it, the command writes to `.env`.
  - It's done when it prints `THESYS_API_KEY written to` and the file. It never prints the key. Check the key with the command above, never by opening or printing the file.
  - **If it says it needs an interactive shell,** no browser could open here, or the CLI is older than 0.6.5. Give the user the command to run instead, in its own `bash` block, starting with `cd <the app folder> &&`, and ask them to tell you when it's done. In Claude Code's desktop app, the block has a Run button that runs it in their Terminal panel.
  - **If the user clicks Deny,** the command stops with `Token exchange failed: authorization response from the server is an error`. Don't pass that on as it is. Say "You declined the sign-in. No key was created.", then ask whether to try again or use B.
  - **If the sign-in fails another way or times out,** say what it printed and ask the same question. After any failed sign-in, don't run the command again unasked: it opens their browser.
- **B.** Link https://console.thesys.dev/keys/create?from=agent, open `.env` in their editor if you can, and ask them to tell you when the key is saved. Then check it.

Then wait for the key. Don't build while you wait, and never offer "I'll add it later": with no key, nothing can be tested. In a remote or cloud workspace, the key must be in that workspace's environment; signing in on the user's laptop doesn't put it there.

### 5. Build or integrate

- **New app:** [new-app.md](new-app.md#5-customize). Keep the scaffold's chat UI, threads, model switcher and starters, and write only what the domain needs.
- **Existing app:** back up first, then [existing-app.md](existing-app.md#2-define-the-component-library) steps 2 to 5. It starts on a free model, with the model id in `OPENUI_MODEL`.

Say in one short list what you built or changed, and what stayed the same.

### 6. One test message

**First check a new app's model.** Ask this only if you scaffolded the app in this conversation. If the app was already there, keep its model and don't ask. Most templates start on a free model. A few come with a paid one: `conversational-analytics`, `booking-assistant` and `document-comparison` use `openai/gpt-5.5` (checked 2026-12-15). If the [model id](models-and-credits.md#where-the-model-id-lives) doesn't end in `-free`, ask before you send anything. Never change it without asking:

> This template comes with GPT-5.5, a paid model. Which model should the app use?
>
> - **A. Free model** (recommended): Gemini 4 Hydrogen. No credits needed, with limited quota.
> - **B. Keep GPT-5.5:** it needs credits, or your own OpenAI key.

For A, set `google/gemini-4-hydrogen-free` and say that you did. For B, ask whether they want to add credits or bring their own key, and follow [models-and-credits.md](models-and-credits.md#a-credits) for the one they pick. Wait until it's in place before you test.

Start the app, open it in a preview pane if there is one, and send one message that uses the app's main tool. If you added dashboards, ask for one dashboard, and check that it shows data. It works when the reply streams in, builds up the UI live and finishes with no console errors. Tell the user what you sent and what came back.

Offer the fuller checks in [new-app.md](new-app.md#6-run-and-verify) or [existing-app.md](existing-app.md#6-verify), but don't run them unasked. If the user's own dev server is still running the old code, say so and ask them to restart it.

### 7. The free-model card

When the first reply renders on a model whose id ends in `-free`, say:

> Your workout planner is running on a free model, Gemini 4 Hydrogen (`google/gemini-4-hydrogen-free`). It's great for testing, but it has limited quota. When you need more, you can upgrade to a frontier model by adding credits or bringing your own provider key. I'll give you the right link for whichever you pick.

When the app called a provider before, add one sentence: "Your app used OpenAI's `gpt-6.2-sol` before, so your OpenAI key would keep it." If the user picks one, follow [models-and-credits.md](models-and-credits.md).

Setup is done here. Don't offer to deploy the app: follow [deploy.md](deploy.md) only when the user asks for it.

## Rules for this conversation

- Every choice is a real question, asked as [How to ask](#how-to-ask) says.
- Don't ask which model to use before the first reply renders, unless a new app's template comes with a paid one (step 6). New apps and integrations start on a free model.
- Never offer "I'll add the key later", and never build while waiting for the key.
- Back up an existing app's files before editing them.
- Don't list Gateway's benefits during setup. The free-model card says the one thing the user needs then.

## Example: a new app

```text
User:   Install the OpenUI skill with `npx skills add thesysdev/skills`, then use it to set up OpenUI.
Claude: [installs the skill, finds no app in the folder]
        Should I start a new OpenUI app, or add OpenUI to an app you already have?  → A. New app
Claude: What do you want to build with generative UI?                                → D. Domain-specific agent
Claude: Which domain should the agent focus on?                                      → Workout planner
Claude: [runs create --name workout-planner]
        Before I build the workout parts, it needs a Thesys API key. How do you want to create it?  → A. Use CLI command
Claude: Your browser is about to open. Approve the sign-in there, and I'll carry on once the key is saved.
        [runs generate-api-key in workout-planner, in the background]
User:   [approves in the browser]
Claude: [the command prints: THESYS_API_KEY written to .env]
        [checks: THESYS_API_KEY is set] Building the workout parts now.
        [writes the instructions, two tools and three starters; typecheck and lint pass]
        [starts the dev server, sends "I benched 80 kg for 5 reps. What's my one-rep max?"]
        It streamed in and built up the UI, and estimate_one_rep_max ran. No console errors.
        Your workout planner is running on a free model, Gemini 4 Hydrogen (google/gemini-4-hydrogen-free) ...
```
