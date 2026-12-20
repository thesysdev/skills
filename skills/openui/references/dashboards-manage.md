# Manage OpenUI Dashboards

Use this when users list, open, pin, rename, share, or delete dashboards made with OpenUI Dashboards, or when the app does it for them from the server. To build dashboards first, follow [dashboards.md](dashboards.md): this page uses its `openui` client, frontend token route, and `OpenUICloudProvider`.

Docs: https://www.openui.com/docs/dashboards.

## Who can do what

A dashboard belongs to the user who created it, and stays private to them until it's shared. A share gives `view` or `edit` access, and what a user can do follows from that:

| Action | Owner | `edit` | `view` |
| --- | --- | --- | --- |
| Open it, find it in their lists, and load its data | Yes | Yes | Yes |
| Pin it, for themselves only | Yes | Yes | Yes |
| Change it with a prompt, or rename it | Yes | Yes | No |
| See and change who it's shared with | Yes | Yes | No |
| Delete it | Yes | No | No |

In the browser, `isEditable` is true for the owner and users with `edit` access, and `isOwner` only for the owner. Show rename, edit, and share only when `isEditable`, and delete only when `isOwner`. This only tidies the UI, because OpenUI Cloud checks every request itself: a user who can open a dashboard but lacks the access gets 403 `insufficient_access`, and one who can't open it gets 404, as if it didn't exist.

The table applies to calls made as a user. The browser hooks always are, because they use that user's [frontend token](dashboards.md#the-api-key-and-the-frontend-token). Server calls can also act as the whole org, which no share limits: see [Manage dashboards from the server](#manage-dashboards-from-the-server).

## List saved dashboards

```tsx
import { useArtifactList } from "@openuidev/react-ui/cloud";

const { artifacts, isLoading, error, hasMore, loadMore, refresh } = useArtifactList({
  filter: { kind: "dashboard" }, // also name, pinned, isOwner, limit
});
```

Each item has `id`, `name`, `kind`, `updatedAt`, `pinned` (by this user), `isOwner`, and `isEditable`; editors also get `shares`. The list holds the user's own dashboards and the ones shared with them: `isOwner: true` keeps only theirs, `false` only shared ones. Open one with `<LiveArtifactRenderer id={id} … />`. A dashboard joins the list as soon as its build starts, and shows there by itself once a renderer opens it. If the build fails, the dashboard is deleted and leaves the list on the next refresh. Pins are per user.

Actions have their own hooks, each returning `isPending` and `error` for its last call:

| Hook | Returns |
| --- | --- |
| `useArtifactPin()` | `pin(id)` |
| `useArtifactUnpin()` | `unpin(id)` |
| `useArtifactUpdate()` | `update(id, { name })`, which renames the dashboard |
| `useArtifactDelete()` | `deleteArtifact(id)` (owner only) |

The actions update every list and renderer right away and revert if the request fails. After pinning or unpinning across separate pinned and unpinned lists, `refresh` both. A deleted dashboard can't be restored: add a confirmation step before `deleteArtifact`. Don't let users delete a dashboard while it's being created or edited: the build fails with a 409 when it next tries to save, and the agent reports that the dashboard was deleted. Show each action only to the users who can take it: see [Who can do what](#who-can-do-what).

## Share dashboards

A dashboard's owner, and users it's shared with to edit, can share it with a user (`{ type: "user", id }`, the id passed as `userId`) or a group (`{ type: "group", id }`: every user whose `groupIds` include it), at `view` or `edit` access. Groups are the app's own: OpenUI Cloud never stores who is in one, so it only knows a user's groups from what the app sends. Pass the user's groups as `groupIds` next to `userId` on the frontend token and in every server call, for example `{ userId: session.user.id, groupIds: session.user.teamIds }`. There's no "everyone" share: share with a group everyone is in.

```tsx
import { useArtifactShare, useArtifactShares, useArtifactUnshare } from "@openuidev/react-ui/cloud";

const { shares, isLoading, error, refresh } = useArtifactShares(id);
const { share } = useArtifactShare();
const { unshare } = useArtifactUnshare();

await share(id, { type: "group", id: "team:sales", access: "view" });
await unshare(id, { type: "group", id: "team:sales" });
```

- Sharing a dashboard shares its layout and queries, never the sharer's data. Data tools run with the viewer's own `context`, so each viewer sees their own data.
- A user gets the highest access any of their shares gives, so an `edit` share to one of their groups beats a `view` share to them.
- Shares are part of the dashboard, and only users with `isEditable` see them. For others, `shares` is empty and changes fail.
- Sharing with a target that's already shared changes its access. Sharing with the owner is refused.
- Anyone who can share can remove any share, including their own, which is how an editor leaves a dashboard.
- Removing a share takes effect on the next request, and unpins the dashboard for users who pinned it only through that share.
- Groups ride on the frontend token, so a user removed from a group keeps its dashboards until their next token (up to 15 minutes).

| Limit | Value | Error |
| --- | --- | --- |
| Groups per user (`groupIds`) | 10 | 400 `invalid_input` |
| Length of a user or group id | 1–96 characters | 400 `invalid_input` |
| Shares per dashboard | 100, at most 10 of them groups | 409 `share_limit_reached` |
| Pins per user | 500 | 409 `pin_limit_reached` |

## Manage dashboards from the server

Use `openui.artifacts` where there's no browser: a route handler, a background job, an admin tool.

```ts title="app/api/dashboards/route.ts"
import { openui } from "@/lib/openui";
import { getSession } from "@/lib/auth"; // your session lookup

export async function GET(request: Request) {
  const session = await getSession(request);
  if (!session) return new Response("Unauthorized", { status: 401 });

  const page = await openui.artifacts.list({
    userId: session.user.id,
    groupIds: session.user.teamIds,
    kind: "dashboard",
    signal: request.signal,
  });
  return Response.json(page.data.map(({ id, name, updatedAt }) => ({ id, name, updatedAt })));
}
```

- `openui.artifacts` has `list`, `get`, `update`, `delete`, `pin`, `unpin`, `share`, and `unshare`.
- **With `userId`** (and the user's `groupIds`), a call acts as that user and gets what their frontend token would. The client also sends its `appId`.
- **Without `userId`**, it acts as the org: it reads, renames, shares, and deletes every user's dashboards. Use this for admin tools and background jobs only, and pass the user everywhere else: a call that forgets `userId` doesn't fail, it returns everyone's dashboards. The org has no pins, so `pin` and `unpin` need a `userId`.
- The server and the browser hooks use the same field names, such as `name` and `kind`. In the hooks, `title`, `type`, and the `search` filter are the old names: they still work, but are deprecated.
- Without the SDK, pass `?user_id=…&app_id=…&group_ids=…` (repeat `group_ids`) on `/v1/artifacts` routes. A `user_id` in the body is ignored, and the call runs as the org.
