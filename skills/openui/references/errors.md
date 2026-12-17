# Fix API errors

For Gateway refusals, see [Send API errors to the place that fixes them](../SKILL.md#send-api-errors-to-the-place-that-fixes-them).

## Read the failure

- **Cloud API (`/v1/artifacts`):** Read `error.code` and `error.message`, or the top-level `message` for an uncoded error. With `@openuidev/server`, inspect `OpenUIApiError.status`, `.code`, and `.message`. A generic `http_error` is not a diagnosis.
- **Streams:** HTTP 200 only means the stream opened. Check for failed or incomplete Responses results, dashboard build messages such as `Couldn't create the dashboard: …`, and artifact stream `error` events. If the stream closes without a result or a reason, inspect the endpoint and stream handling. Try a non-streaming reproduction only if it is safe to repeat the request.

Use the endpoint, status, type or code, and message together. Never echo keys, authorization headers, or env file contents.

## Reliability

| Status and signal | What it means | What to do | One human action |
| --- | --- | --- | --- |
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

For other 400s, fix the request named in the message: check the dashboard's library config and model, and send tool results with the previous reply's `artifact_id`. For unknown errors, keep the message and a request ID if available; do not invent a diagnosis or a console action.

## Recover from CLI key setup failures

- `generate-api-key` opens browser sign-in and needs an interactive terminal. If it says the shell is non-interactive, do not run it again as the agent. If the user is using the CLI flow, hand them the command it printed to run in their own terminal. For a console handoff instead, use only [create a server key](https://console.thesys.dev/keys).
- If it says no organization was found, or picks the wrong organization (it uses the first one on the account), send the user to [create a server key](https://console.thesys.dev/keys) in the intended organization.
- Check the CLI's message and exit status. On success, it reports which variable and file it wrote; do not read the key. Check that the running app loads that file. There is no separate `login`, `doctor`, or `error-explain` command.

## Hand off to the human

1. Fix everything you can in the app first. If a person must act in the console, pick **one** exact HTTPS URL on `console.thesys.dev` for the diagnosed cause, even if the error used a bare domain or suggested several options.
2. Open that page if you can hand the browser to the user; otherwise give them the single clickable link. In one sentence, say what to click, for example: “Open [Credits](https://console.thesys.dev/credits) and click **Add credits**.” Don't send a list of links or ask for keys. Let the user make the change themselves.
3. Keep building what is not blocked. After the user confirms, rerun the failing call if safe, and verify the result or the terminal stream state. For a write, check the prior attempt before retrying it.
