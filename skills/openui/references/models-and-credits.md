# Models and credits

Use this when an app should move off a free model, when a request fails with `promotion_blocked` or `insufficient_balance`, or when the user asks to change the model. [SKILL.md](../SKILL.md#send-api-errors-to-the-place-that-fixes-them) says where each error sends the user. This file says how to make the switch.

## Where the model id lives

| App | Model id |
| --- | --- |
| An `openui create` scaffold | `src/lib/models.tsx`: `DEFAULT_MODEL`, and the list the model switcher shows. The chat route accepts only the ids in that list |
| An existing app set up with this skill | `OPENUI_MODEL` in `.env` (see [existing-app.md](existing-app.md#3-point-the-backend-at-gateway)) |
| An `--example` scaffold | Often `OPENUI_MODEL` in the file that holds the key (`.env` or `.env.local`), with the default in the route that calls Gateway. Some set it in `src/lib/env.ts` or the agent's file: search the code for the default id |
| Anything else | The `model` string in the route that calls Gateway |
| OpenUI Dashboards, in any app | `model` in `defineDashboard`. The dashboards example reads it from `OPENUI_DASHBOARD_MODEL` |

Model ids are `{provider}/{model}`, and free ones end in `-free`. The full list is at https://www.openui.com/cloud/gateway/models.

**The recommended frontier model** (checked 2026-12-15): `anthropic/claude-sonnet-5.5`, Claude Sonnet 5.5. Check the models page before suggesting it, and name it only here and in what you say to the user.

**Switching** always means two things: change the model id where it lives, then send one test message and confirm it rendered. Never change the model without telling the user.

**An app that uses OpenUI Dashboards has two models,** one for the chat and one that builds dashboards, and each needs its own switch and its own test. Changing only the chat's model leaves dashboards on the old one, so a used-up free allowance keeps failing there while the chat looks fixed. A BYOK key covers only its own provider, so check that it fits both models. Create a test dashboard as well as sending the test message.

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

Link https://console.thesys.dev/credits/add?from=agent and ask the user to tell you when the credits are in. The skill can't read the balance, so take their word. Then switch to the recommended model and send the test message. Say that calls now bill to their credits. If the test fails, see [below](#when-the-test-fails-after-a-switch).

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

A paid model needs credits, or a BYOK key for its provider. Once the user has one, switch and send the test message. If it fails, see [below](#when-the-test-fails-after-a-switch).

### C. The user's own provider key (BYOK)

Suggest a model from that provider: the one the app used before, if any. An org admin adds the key at https://console.thesys.dev/byok/add?provider=openai&from=agent (or `anthropic`, `google`); ask the user to tell you when it's saved. Then switch to that provider's id and send the test message. If it fails, see [below](#when-the-test-fails-after-a-switch).

Tell the user that `anthropic/*` (or `openai/*`, `google/*`) calls now bill their own provider account. Web and image search, after the free monthly searches, and Autofix API calls still use Thesys credits. The app keeps `THESYS_API_KEY`, with no other code change. See [gateway.md](gateway.md#use-the-users-provider-account-byok).

## When the test fails after a switch

The app now uses a model that doesn't work, so every new chat fails. Don't switch the model back on your own. Tell the user that the app is failing, why, and the fix you suggest. Show Gateway's `message` as it is, then ask how they want to fix it.

After a switch to their own key:

> Your app isn't working right now. Every message fails because your OpenAI key (BYOK) is failing: OpenAI rejected it.
>
> How do you want to fix it?
>
> - **A. Update your OpenAI key** (recommended): replace it on the BYOK page.
> - **B. Use OpenUI Gateway credits instead:** remove the key and add credits. The model stays the same.

After a switch to credits:

> Your app isn't working right now. Every message fails because there are no credits on this organization.
>
> How do you want to fix it?
>
> - **A. Check your credits** (recommended): they may be in another organization, or not added yet.
> - **B. Bring your own key:** use your OpenAI, Anthropic or Google key.

Ask with exactly the options shown for the case. Don't add others, not even as a tip. If the user asks for something else, do that. Say what failed, from the error:

| After | Error | What to tell the user | Suggest |
| --- | --- | --- | --- |
| BYOK | `insufficient_balance` | Their key isn't being used, because Gateway found no active key for that provider in this organization | At https://console.thesys.dev/byok, check that the key is listed and active, in the same organization as the app's `THESYS_API_KEY` |
| BYOK | `byok_key_rejected` | Their key is failing: the provider rejected it | Delete the old key at https://console.thesys.dev/byok, then add the new one at https://console.thesys.dev/byok/add?from=agent |
| BYOK | `byok_no_credit`, `byok_access_denied` | Their key is failing: their provider account has no credit, or no access to this model | Fix it in the provider's own console |
| BYOK | `byok_rate_limited`, `byok_provider_unavailable` | Their provider is busy or down | Wait, then send the test once more |
| Credits | `insufficient_balance` | No credits are present on this organization yet | At https://console.thesys.dev/credits, check that the credits are in the same organization as the app's `THESYS_API_KEY` |

**Moving from BYOK to credits takes two steps.** While a provider key is active, Gateway uses it for that provider's models and never falls back to credits. So the user deletes the key at https://console.thesys.dev/byok and adds credits at https://console.thesys.dev/credits/add?from=agent.

## No credits: `insufficient_balance`

Show Gateway's `message`, then say that no credits are present and ask how to continue. Don't say that credits ran out: a new organization may never have had any.

> There are no credits on your organization, so your app can't use paid models right now. How do you want to continue?

Offer exactly the options in the matching row, in that order, with the first one recommended. Don't add others, not even as a tip. If the user asks for something else, do that:

| The app | Options |
| --- | --- |
| A new app that still has its template's model, before any credits or provider key were added | **Use the free model:** no credits needed, with limited quota. **Add credits:** the model stays as it is. **Bring your own key:** use your OpenAI, Anthropic or Google key |
| Any other app | **Add credits:** the model stays as it is, and autopay can top them up for you. **Bring your own key:** use your OpenAI, Anthropic or Google key |

For credits, link https://console.thesys.dev/credits/add?from=agent, where autopay is too. For their own key, see [above](#c-the-users-own-provider-key-byok).

An app on BYOK can still get this error, because inbuilt tools and Autofix API calls always use credits. Then only credits help. `org_blocked` means only free models are allowed: also send the user to Credits. Only org admins can open Credits; ask the user to involve one if they can't.

## Example: an existing app hits the free limit

```text
User:   My app's chat is showing an error.
Claude: [reads the server log: 429, error.type = "promotion_blocked"]
        Gateway says: <its message, as it is>
        Your app is on a free model, and its limited quota ran out. To keep going now, you can:
          C. Bring your own key: use your OpenAI key and keep gpt-6.2-sol   (recommended: your app used OpenAI before)
          A. Upgrade to Sonnet 5.5: add credits, and I'll switch the model
          B. Pick your own model
User:   C, use my OpenAI key.
Claude: Add your OpenAI key at https://console.thesys.dev/byok/add?provider=openai&from=agent, then tell me when it's saved.
User:   Saved it.
Claude: [.env: OPENUI_MODEL=google/gemini-4-hydrogen-free → OPENUI_MODEL=openai/gpt-6.2-sol]
        [sends one test message: it rendered]
        Switched back to GPT-6.2 Sol. Calls bill to your OpenAI account. Web search and Autofix API calls still use Thesys credits.
```
