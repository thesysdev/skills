# Fix a dashboard that fails

Use this when a dashboard made with OpenUI Dashboards doesn't build, an edit fails, or a section shows an error or no data. To set dashboards up, follow [dashboards.md](dashboards.md).

## Find the error first

A dashboard can fail in two places, and each one reports it differently:

| What fails | Where the error is |
| --- | --- |
| **A build or an edit** | In the tool result, as a sentence: "Couldn't create the dashboard: …" or "Couldn't edit the dashboard: …". There's often no error `type`, so look up the message. A request refused before the build starts, such as an edit while another one is running, throws `OpenUIApiError` with a `code` and a `status` instead |
| **A section of a saved dashboard** | In the interpreter route's response, as `{ error: { code, message } }`, and in the dashboard's error alert. The app's server log has it only if the route logs it, as in [step 4](dashboards.md#4-add-the-interpreter-route). If it doesn't, add that line, then open the dashboard again |

Data tools also run during builds, without the interpreter route. When the message doesn't say which tool failed or why, log the error inside that tool's `execute` too, then repeat what failed.

Tell the user what failed and what fixes it, and show the message as it is. Don't rebuild a dashboard to fix its data: a data tool that fails for the old dashboard fails for the new one too.

## The build or edit failed

| The message says | Cause | What to do |
| --- | --- | --- |
| Credits, a free-model limit, a spend limit, an API key, or "There was an error from your BYOK provider" | Billing, a key, or the user's own provider account | Don't retry until it's fixed. Follow [SKILL.md](../SKILL.md#send-api-errors-to-the-place-that-fixes-them). Dashboards have their own model, so check that one, not the chat's ([models-and-credits.md](models-and-credits.md#where-the-model-id-lives)) |
| "still generating", "recently modified", "Another change to this artifact is in progress", or "changed while it was being built" | Another build or edit of this dashboard is running, or just finished | Try again in a few seconds. If a build stopped partway, the dashboard is free again within 5 minutes |
| "output is incomplete or truncated", or that the output limit was reached | Usually, the dashboard didn't fit in one reply | Try once more. If it fails again, create a smaller dashboard, then add the other sections with edits, one at a time |
| "openui-lang validation failed", with any other reason | The dashboard model wrote a dashboard that couldn't be repaired | Try once more. If it fails again, ask for less in one dashboard, or suggest a stronger dashboard model |
| "terminated", or "stream ended before the build did" | The connection dropped during the build | Try again. If it keeps happening at about the same time into the build, raise the chat route's time limit ([step 3](dashboards.md#3-give-the-agent-the-tools)) |
| "dashboard scripts are invalid" | A script the dashboard model wrote still failed after a repair, often because a data tool failed in its test runs | If the message names a tool, fix that tool first, as in [A section shows an error or no data](#a-section-shows-an-error-or-no-data). Then build again |
| "Internal server error" | A failure in OpenUI Cloud. On an edit, it can also mean that the model returned no changes | Try once more. For an edit, first name the section and the exact change, and check that a data tool has the data it needs. If it still fails, give the user the time and the dashboard's id to report |
| "Managed openui config …" | The request didn't carry the component library in the right form | Build dashboards with `defineDashboard`, which sends it, and never call the dashboard API by hand. If the app does use `defineDashboard`, upgrade `@openuidev/server` and generate the spec again |

If the model answers that it has no data for the request, no data tool returns it. Add a tool for that data, then ask again.

## A section shows an error or no data

When a data tool throws, the error is the tool's own message. If a script called the tool, it reads "Error in tool `<name>`: …". Either way the dashboard is fine, and the tool or its source needs the fix.

| The error | Cause | What to do |
| --- | --- | --- |
| The source answers 401 or 403, or refuses the login | Its credentials expired, are wrong, or can't read this data | Ask the user to renew them, or to give the tool's read-only role access to that data. Never widen it to write access |
| The source answers 500, is busy, or can't be reached | It's down, or this server can't reach it | Call the source from the server that failed. If it works on the user's machine only, check the deployed app's environment variables, and that the address isn't a local one |
| The source rejects the query, such as an unknown column or a page size over its limit | The dashboard model didn't know the source's rules | Put the rule in the tool's description and its parameters' schema, then edit the dashboard to fix that section ([Data tools](dashboards-tools.md#what-every-data-tool-needs)) |
| "Tool execution timed out" (`tool_timeout`) | The source is slower than the interpreter route's `timeoutMs` | Make the query faster or cache it, before raising the limit |
| "Unknown customer tool" (`tool_not_found`), or "isn't one of this dashboard's scripts, and your server has no tool by that name" (`SCRIPT_NOT_FOUND`) | The tool was renamed or removed after the dashboard was built, or never existed | Bring the old name back, or edit the dashboard to use another tool. If it never existed, look for its name in `instructions` and the agent's prompts, and remove it |
| Plain text where data was expected, or a message that isn't really an error | The tool returns text, or throws for a normal answer such as "No results" | Return JSON, and an empty list when there are no results. Throw only when the call failed |
| A message that says nothing, such as "true" | The tool threw a value that isn't a sentence | Throw `new Error("…")` with what failed |
| The script returned too much data, made too many tool calls, or took too long | The dashboard does work that the data tool should do | Total the rows in the tool's own query, and take many ids in one call. Then edit the dashboard to use it |
| "The dashboard changed since it was shown" (`ARTIFACT_VERSION_MISMATCH`) | An edit saved a new version while the page was open | `LiveArtifactRenderer` reloads by itself, as long as the interpreter route returns the error's `code` unchanged. In a page that doesn't use it, load the dashboard again |
| "This dashboard doesn't exist, or you can't open it" (404) | It was deleted or unshared, or the call runs as another user or app | Check that `userId`, `groupIds` and `appId` are the same as when it was made ([Rules](dashboards.md#rules)) |
| `node:sqlite` can't be found | The server's Node.js is too old | Use Node.js 22.13 or later, on the host as well, or another SQLite package |

A tool can also work when a dashboard opens and fail in every build. Check that its `execute` runs the real query in both cases: a placeholder that throws during builds leaves the dashboard model with no data to test on.

## The dashboard doesn't open or isn't listed

- **"Invalid frontend token":** return the token object from `createFrontendToken` unchanged. If the client sets `baseUrl`, set the same origin as `apiBaseUrl` on `OpenUICloudProvider`.
- **"Frontend token has expired":** the provider gets a new token by itself when `token` is a route or a function, so don't store one and reuse it.
- **No error, but the dashboard is missing:** the frontend token and the server calls use different user ids, or only one of them has an `appId` ([dashboards.md](dashboards.md#the-api-key-and-the-frontend-token)).

## Check the fix

Repeat what failed: open the same dashboard, or make the same request. After changing a data tool, open a dashboard made before the change too, because it still calls the tool the old way.
