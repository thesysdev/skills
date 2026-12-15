# Models and credits

Use this when an app should move off a free model, when a request fails with `promotion_blocked` or `insufficient_balance`, or when the user asks to change the model. [SKILL.md](../SKILL.md#send-api-errors-to-the-place-that-fixes-them) says where each error sends the user. This file says how to make the switch.

## Where the model id lives

| App | Model id |
| --- | --- |
| An `openui create` scaffold | `src/lib/models.tsx`: `DEFAULT_MODEL`, and the list the model switcher shows. The chat route accepts only the ids in that list |
| An existing app set up with this skill | `OPENUI_MODEL` in `.env` (see [existing-app.md](existing-app.md#3-point-the-backend-at-gateway)) |
| Anything else | The `model` string in the route that calls Gateway |

Model ids are `{provider}/{model}`, and free ones end in `-free`. The full list is at https://www.openui.com/cloud/gateway/models.

**The recommended frontier model** (checked 2026-12-15): `anthropic/claude-sonnet-5.5`, Claude Sonnet 5.5. Check the models page before suggesting it, and name it only here and in what you say to the user.

**Switching** always means two things: change the model id where it lives, then send one test message and confirm it rendered.

## Free limit hit: `promotion_blocked`

1. Show Gateway's `message` as it is. It says which free-model allowance ran out and when it resets.
2. Ask how the user wants to keep going, with one option recommended, and wait for the answer ([how to ask](quickstart.md#how-to-ask)):

   > The app is on a free model, Gemini 4 Hydrogen, and its limited quota ran out. Gateway's message says when it resets. How do you want to keep going?
   >
   > - **A. Upgrade to Sonnet 5.5:** add credits, and I'll switch the model.
   > - **B. Pick your own model:** choose from the OpenUI model list.
   > - **C. Bring your own key:** use your OpenAI, Anthropic or Google key.

   Recommend A for a new app. Recommend C, and list it first, when the app called OpenAI, Anthropic or Google before it moved to Gateway. Waiting for the reset is also fine; say when, from the message.
3. Then follow the answer. Give its link only once they've picked it.

### A. Credits

Link https://console.thesys.dev/credits/add and ask the user to tell you when the credits are in. The skill can't read the balance, so take their word. Then switch to the recommended model and send the test message. Say that calls now bill to their credits. If the test fails with `insufficient_balance`, the credits haven't arrived: see [below](#out-of-credits-insufficient_balance).

### B. The user's own pick

Show a short list grouped by provider, with the full list's link:

- In a scaffold, read the paid ids in `src/lib/models.tsx`.
- Otherwise, take them from the models page.

```text
Anthropic   Claude Sonnet 5.5   anthropic/claude-sonnet-5.5
            Claude Haiku 5.5    anthropic/claude-haiku-5.5
OpenAI      GPT-6.2 Sol         openai/gpt-6.2-sol
Google      Gemini 4 Hydrogen   google/gemini-4-hydrogen
Full list: https://www.openui.com/cloud/gateway/models
```

A paid model needs credits, or a BYOK key for its provider. Once the user has one, switch and send the test message.

### C. The user's own provider key (BYOK)

Suggest a model from that provider: the one the app used before, if any. An org admin adds the key at https://console.thesys.dev/byok/add?provider=openai (or `anthropic`, `google`); ask the user to tell you when it's saved. Then switch to that provider's id and send the test message.

Tell the user that `anthropic/*` (or `openai/*`, `google/*`) calls now bill their own provider account. Web and image search, after the free monthly searches, and Autofix still use Thesys credits. The app keeps `THESYS_API_KEY`, with no other code change. See [gateway.md](gateway.md#use-the-users-provider-account-byok).

## Out of credits: `insufficient_balance`

Show Gateway's `message`, then:

> Your credits ran out, so Tempo can't call paid models right now. Add credits to get it running again. Autopay can keep it running without manual recharges.

Link https://console.thesys.dev/credits/add, where both are. An app on BYOK can still get this error, because inbuilt tools and Autofix always use credits. `org_blocked` means only free models are allowed: also send the user to Credits. Only org admins can open Credits; ask the user to involve one if they can't.

## Example: an existing app hits the free limit

```text
User:   Tempo's chat is showing an error.
Claude: [reads the server log: 429, error.type = "promotion_blocked"]
        Gateway says: <its message, as it is>
        Tempo is on a free model, and its limited quota ran out. To keep going now, you can:
          C. Bring your own key: use your OpenAI key and keep gpt-6.2-sol   (recommended: Tempo used OpenAI before)
          A. Upgrade to Sonnet 5.5: add credits, and I'll switch the model
          B. Pick your own model
User:   C, use my OpenAI key.
Claude: Add your OpenAI key at https://console.thesys.dev/byok/add?provider=openai, then tell me when it's saved.
User:   Saved it.
Claude: [.env: OPENUI_MODEL=google/gemini-4-hydrogen-free → OPENUI_MODEL=openai/gpt-6.2-sol]
        [sends one test message: it rendered]
        Switched back to GPT-6.2 Sol. Calls bill to your OpenAI account. Web search and Autofix still use Thesys credits.
```
