# Review: sessions, traces, and annotations

Use this when the user asks to set up OpenUI Review, or wants to read their users' sessions, trace an answer step by step, or annotate responses with their team. The terms used here are defined in [SKILL.md](../SKILL.md#openui-cloud).

Review works through Gateway only. Every request through Gateway is recorded as a step of a session, with its latency, tokens, and status.

## Set it up

1. **Move the app onto Gateway.** Plan the change and confirm it with the user before editing. Follow [existing-app.md](existing-app.md#3-point-the-backend-at-gateway) (or [gateway.md](gateway.md) for a new backend). If the user wants to keep their provider account, offer BYOK ([gateway.md](gateway.md#use-the-users-provider-account-byok)). An app that stays on its own provider can't use Review: say so.
2. **One app per key.** Each server key belongs to one app, and sessions are grouped by app. If the user ships several products or agents, suggest a key for each ([create one](https://console.thesys.dev/keys/create?from=agent)).
3. **Turn on OpenUI Sessions.** The user turns it on in the [organization settings](https://console.thesys.dev/org). It is off by default. Without it, Review keeps each request's steps, tokens, timings, status, and errors, but not what users asked or what they got back. Remind the user; you can't turn it on.
4. **Verify.** Run one conversation in the app and ask the user to confirm it appears at https://console.thesys.dev/sessions.

To keep one request's content out of Review, send it with the header `x-thesys-store-content: false`. Add it only where the user asks, for example on requests that carry personal data.

## What the user gets

- **Sessions:** every conversation, turn by turn, with the app and model behind it.
- **Traces:** the steps behind each answer: model calls, tool calls, the time each took, and tokens in and out.
- **Annotations:** the team's comments on a session or a turn, with mentions, resolved once handled.

All three are in the Console; there is nothing more to add to the app.

## Sources

- [Review](https://www.openui.com/docs/review)
- [Setup](https://www.openui.com/docs/review/setup)
