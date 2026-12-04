# Fix API errors

Use this when OpenUI Gateway, Cloud dashboards or artifacts, or the Reliability SDK fails. Diagnose the error and fix the app before asking the user to do anything.

## Read the failure

- **Gateway Chat Completions and Responses:** For an HTTP error, read `error.type` and `error.message` from `{ "error": { "message": "...", "type": "..." } }`. The HTTP status alone does not tell you what to fix. For example, insufficient credits is **429**, not 402, and not every 429 is a billing error or every 401/403 a bad server key.
- **Cloud API (`/v1/artifacts`):** Read `error.code` and `error.message`, or the top-level `message` for an uncoded error. With `@openuidev/server`, inspect `OpenUIApiError.status`, `.code`, and `.message`. A generic `http_error` is not a diagnosis.
- **Streams:** HTTP 200 only means the stream opened. Check Chat Completions error chunks, Responses `error` events and failed or incomplete results, dashboard build messages such as `Couldn't create the dashboard: …`, and artifact stream `error` events. If the stream closes without a result or a reason, inspect the endpoint and stream handling. Try a non-streaming reproduction only if it is safe to repeat the request.

Use the endpoint, status, type or code, and sanitized message together. Never echo keys, authorization headers, raw error bodies, or env file contents.

## Gateway, billing, and Reliability

| Status and signal | What it means | What to do | One human action |
| --- | --- | --- | --- |
| 401 `invalid_api_key`, or 403 when checking a suspected unknown, expired, or revoked key | The server bearer key is missing, malformed, or no longer valid. A generic 403 alone is not proof. | Check the endpoint and bearer configuration. Check that `THESYS_API_KEY` is set without reading or printing its value, in the environment that actually runs the server. Restart or redeploy after it changes. Do not substitute a client key. | If a key is needed, [create a server key](https://console.thesys.dev/keys) for the correct organization and app. |
| 429 `insufficient_balance` | That model requires credits or a compatible provider key, or the organization's credits ran out. | Confirm the intended model and org. Use a compatible free model only if it meets the user's requirements. | [Click Add credits](https://console.thesys.dev/billing) if keeping the paid model. |
| 429 `limit_exceeded`; message says **spend limit** | The organization reached its own spending cap. | Do not retry or buy more credits to work around a cap. | Ask an admin to [adjust the spend limit](https://console.thesys.dev/limits) only if they intend to spend more. |
| 429 `limit_exceeded` (API calls or plan cap) or `ERR_QUOTA_EXCEEDED` | The plan allowance is exhausted. | Check the message; this is not a spend-limit setting. | [Upgrade the plan](https://console.thesys.dev/billing) if the user wants more capacity. |
| 429 `promotion_blocked` or `ERR_FREE_MODEL_LIMIT` | The free-model allowance ran out. | Use the UTC reset time in the message. Switch to another compatible free model only if its allowance is available and it meets the user's requirements. Otherwise wait, or use credits or BYOK if the user prefers to continue now. | Choose one: [Add credits](https://console.thesys.dev/billing) if paying through Gateway, or [add a provider key](https://console.thesys.dev/byok) if using their provider. Never send both links. |
| 429 `org_blocked` | The organization can only use free models right now. | Use a compatible free model if it meets the user's requirements. | [Click Add credits](https://console.thesys.dev/billing) if they need the paid model. |
| 429 `org_inactive` or `ERR_BILLING_THRESHOLD_EXCEEDED` | Billing is paused or suspended. | Confirm the organization and follow the specific message. Do not keep retrying or assume a top-up lifts a suspension. | [Check the billing status](https://console.thesys.dev/billing) if the message directs you there; if it directs you to support, do not claim a console button will fix it. |
| 409 `enrollment_incomplete` | Billing setup is incomplete. | Confirm the organization. | [Finish billing setup](https://console.thesys.dev/billing). |
| 403 `org_deleted` | The request is tied to an organization that no longer exists. | Check which organization the app should use. Retrying the same credential won't help. | If there is a replacement organization, [create a server key](https://console.thesys.dev/keys) there. |
| 409 `reservation_conflict` | A billing request conflicted with an earlier request. | Check whether the original operation already ran before retrying. If it recurs, keep its request ID for support. | None: do not change billing settings. |
| `billing_unavailable`, HTTP 5xx, or a prematurely closed stream | The API or an upstream service may be temporarily unavailable. | Use bounded retries with backoff for safe calls. For a dashboard build or other write, check whether it started before attempting it again. | None: retry later. |
| 401/403; message says the configured **BYOK** key was rejected | The provider refused its own credential, not the Gateway server key. | Identify the provider and check the request targets the intended model. Even if the message mentions billing, send the BYOK page. | Ask an org admin to [update the provider key](https://console.thesys.dev/byok). |
| Model not found, unsupported, or not allowed | The ID is wrong, unavailable, or incompatible with the endpoint or configuration. | Check the [Gateway model catalog](https://www.openui.com/cloud/gateway/models) and [Gateway configuration](gateway.md#configure-the-client) for a supported exact ID. Check the app's allowlist and required capabilities. | None: fix in code. |
| 429 `rate_limit_error` or a provider rate-limit message without a billing code | Request throttling, not necessarily a credit problem. | Honor `Retry-After` if present, back off, and reduce concurrency. For BYOK, use the provider's limits rather than assuming a Gateway billing change helps. | None for the Gateway console: retry later. |
| Content filtering or a refusal | A request was rejected or filtered; it need not be an HTTP failure. | Inspect the finish reason or response state and handle the refusal in the app. Do not retry the same blocked request unchanged. | None: handle in code. |
| Reliability SDK 401 `invalid publishable api key` | The browser is missing a valid client key or is using the wrong key type. | Check SDK initialization and the browser env binding without reading the key. Never use the server bearer key in client code. | [Create a client key](https://console.thesys.dev/client-api-keys). |
| No production Reliability events | The app may not be sending events yet. | Verify Gateway or Autofix usage, or check that the standalone SDK initializes before rendering and that ingest accepts events. See [Reliability setup](reliability.md#track-errors-in-production-reliability-monitoring). | If needed, [open Reliability](https://console.thesys.dev/reliability) and use the setup controls for the integration. If the only missing piece is a client key, use the client-key row instead. |

## Dashboards and artifacts

| Status and signal | What it means | What to do |
| --- | --- | --- |
| 400 `needs_user` | The dashboard build or operation needs an end-user identity. | Send the app's authenticated `user_id` from the server with the API key, or use a frontend token that binds the user. Don't send identity overrides alongside a frontend token. For the build endpoint, keep the master key on the server. |
| 401 frontend-token failure such as `fct_expired` | The short-lived frontend token is expired or invalid. | Mint a fresh token on the server for the correct user and retry a safe request. Do not move the master key to the browser. |
| 403 `insufficient_access` | The caller can read the artifact but cannot perform that operation. | Check user identity and access level. If access really is missing, ask the owner to grant the needed access or perform the action. There is no generic console fix link for this. |
| 404 `Artifact not found` | The artifact may be missing, deleted, or not visible to this caller. | Verify the artifact ID and the calling organization, app, and user. Do not assume the artifact exists or was deleted. |
| 409 `edit_conflict` or a message about an in-progress edit, generation, or save | The current version is not ready to change. | Wait, fetch the latest state, and retry the intended operation only if still applicable. If the message says the dashboard was deleted, confirm the user wants a new build. |
| 409 `pin_limit_reached` or `share_limit_reached` | The user has reached the pin limit or the artifact has reached a sharing limit. | Unpin an unused artifact or remove an unneeded share only with the user's approval and the right permission. This is not a billing limit. |
| 413, `The value is larger than 256 KB` | The artifact query-results value is too large. | Reduce the stored data; send only what the dashboard needs. |

For other 400s, fix the request named in the message: check the dashboard's library config and model, and send tool results with the previous reply's `artifact_id`. For unknown errors, keep the sanitized message and a request ID if available; do not invent a diagnosis or a console action.

## Recover from CLI key setup failures

- `generate-api-key` opens browser sign-in and needs an interactive terminal. If it says the shell is non-interactive, do not run it again as the agent. If the user is using the CLI flow, hand them the command it printed to run in their own terminal. For a console handoff instead, use only [create a server key](https://console.thesys.dev/keys).
- If it says no organization was found, or picks the wrong organization (it uses the first one on the account), send the user to [create a server key](https://console.thesys.dev/keys) in the intended organization.
- Check the CLI's message and exit status. On success, it reports which variable and file it wrote; do not read the key. Check that the running app loads that file. There is no separate `login`, `doctor`, or `error-explain` command.

## Hand off to the human

1. Fix everything you can in the app first. If a person must act in the console, pick **one** exact HTTPS URL on `console.thesys.dev` for the diagnosed cause, even if the error used a bare domain or suggested several options.
2. Open that page if you can hand the browser to the user; otherwise give them the single clickable link. In one sentence, say what to click, for example: “Open [Billing](https://console.thesys.dev/billing) and click **Add credits**.” Don't send a list of links or ask for keys. Let the user make the change themselves.
3. Keep building what is not blocked. After the user confirms, rerun the failing call if safe, and verify the result or the terminal stream state. For a write, check the prior attempt before retrying it.
