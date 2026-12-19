# List, share, and manage saved dashboards

Use this when the user wants a list of dashboards, or wants people to pin, rename, delete, or share them. Dashboards must already work in the app ([dashboards.md](dashboards.md)).

- **In the browser:** use the hooks from `@openuidev/react-ui/cloud`. They act as the signed-in user, and must sit inside `OpenUICloudProvider`.
- **On the server:** use `openui.artifacts`, for routes, background jobs, and admin tools. For an agent, use `get_dashboard` from `dashboards.tools()` instead.

## Show the list

```tsx title="components/dashboard-list.tsx"
"use client";

import { useArtifactList } from "@openuidev/react-ui/cloud";

export function DashboardList({ onOpen }: { onOpen: (id: string) => void }) {
  const { artifacts, isLoading, error, hasMore, loadMore } = useArtifactList({
    filter: { kind: "dashboard" },
  });

  if (error) return <p>Couldn't load your dashboards.</p>;
  if (isLoading && !artifacts.length) return <p>Loading…</p>;
  if (!artifacts.length) return <p>No dashboards yet.</p>;

  return (
    <>
      <ul>
        {artifacts.map((dashboard) => (
          <li key={dashboard.id}>
            <button onClick={() => onOpen(dashboard.id)}>{dashboard.name}</button>
          </li>
        ))}
      </ul>
      {hasMore && <button onClick={() => loadMore()}>Load more</button>}
    </>
  );
}
```

- Open the picked dashboard with `<LiveArtifactRenderer id={id} library={library} interpreter={interpreter} preview={false} />`.
- The list holds the user's own dashboards and those shared with them, newest first. Each has `id`, `name`, `kind`, `conversationId`, `updatedAt`, `pinned`, `isOwner`, `isEditable`, and, for editors, `shares`.
- Filter with `pinned`, `isOwner`, and `name` (for a search box). `isOwner: false` gives only those shared with the user. `limit` sets the page size.
- A new dashboard joins the list while it's being built. A failed build deletes it, and it leaves the list on the next `refresh`.

## Pin, rename, and delete

```tsx title="components/dashboard-actions.tsx"
"use client";

import {
  useArtifactDelete,
  useArtifactPin,
  useArtifactUnpin,
  useArtifactUpdate,
  type ArtifactListItem,
} from "@openuidev/react-ui/cloud";

export function DashboardActions({ dashboard }: { dashboard: ArtifactListItem }) {
  const { id, name, pinned, isEditable, isOwner } = dashboard;
  const { pin } = useArtifactPin();
  const { unpin } = useArtifactUnpin();
  const { update } = useArtifactUpdate();
  const { deleteArtifact, isPending } = useArtifactDelete();
  const failed = () => window.alert("That didn't work. Try again.");

  function rename() {
    const next = window.prompt("New name", name)?.trim();
    if (next) update(id, { name: next }).catch(failed);
  }

  function remove() {
    if (window.confirm(`Delete "${name}"? This can't be undone.`)) deleteArtifact(id).catch(failed);
  }

  return (
    <>
      <button onClick={() => (pinned ? unpin(id) : pin(id)).catch(failed)}>
        {pinned ? "Unpin" : "Pin"}
      </button>
      {isEditable && <button onClick={rename}>Rename</button>}
      {isOwner && (
        <button disabled={isPending} onClick={remove}>
          Delete
        </button>
      )}
    </>
  );
}
```

Use the app's own dialogs and messages in place of the browser's.

- Show rename, edit, and share only when `isEditable`, and delete only when `isOwner`.
- Always confirm a delete: a deleted dashboard can't be restored.
- Disable delete while a dashboard is being built or edited. Deleting it then fails the build with a 409.
- Catch every action. A failed one rejects, sets the hook's `error`, and puts the list back as it was.
- After a pin or unpin, `refresh` both lists when the app shows pinned dashboards apart from the rest. Pins belong to each user.

## Add a share dialog

```tsx title="components/share-dialog.tsx"
"use client";

import {
  useArtifactShare,
  useArtifactShares,
  useArtifactUnshare,
  type ArtifactShareTarget,
} from "@openuidev/react-ui/cloud";

type Target = ArtifactShareTarget & { name: string };

/** `targets`: the people and teams from the app's own directory. */
export function ShareDialog({ id, targets }: { id: string; targets: Target[] }) {
  const { shares, error } = useArtifactShares(id);
  const share = useArtifactShare();
  const unshare = useArtifactUnshare();

  if (error) return <p>Couldn't load who this dashboard is shared with.</p>;

  return (
    <>
      <ul>
        {targets.map(({ name, ...target }) => {
          const current = shares.find((s) => s.type === target.type && s.id === target.id);
          const set = (access: string) =>
            (access === "none"
              ? unshare.unshare(id, target)
              : share.share(id, { ...target, access: access as "view" | "edit" })
            ).catch(() => {}); // the hooks' `error` shows below
          return (
            <li key={`${target.type}:${target.id}`}>
              <label>
                {name}
                <select value={current?.access ?? "none"} onChange={(e) => set(e.target.value)}>
                  <option value="none">No access</option>
                  <option value="view">Can view</option>
                  <option value="edit">Can edit</option>
                </select>
              </label>
            </li>
          );
        })}
      </ul>
      {(share.error || unshare.error) && <p role="alert">Couldn't change the access. Try again.</p>}
    </>
  );
}
```

- A new dashboard is private to the user who made it.
- A target is `{ type: "user", id }`, with the id the app passes as `userId`, or `{ type: "group", id }`.
- `view` opens the dashboard, runs it, and pins it. `edit` also changes it with a prompt, renames it, and shares it.
- Sharing never shares the sharer's data: data tools run with each viewer's own context.
- Offer only people and groups from the app's own directory, limited to what the user may see. OpenUI doesn't check that an id exists.

## Share with groups

1. Choose group ids from stable ids, such as `team:42` or `company:7`, never names.
2. Return the user's groups as `groupIds` in [`contextFor`](dashboards.md#3-define-dashboards), so every call and the frontend token carry the same ones.
3. Share with `{ type: "group", id: "team:42" }`.

- To share with everyone in a company, put all its users in one group, such as `company:7`. Never use one `everyone` group in an app that serves several companies.
- Groups only decide who can open a dashboard. Data tools decide what each viewer sees.
- Removing a share takes effect on the next request. A user who leaves a group keeps its dashboards until their next frontend token, up to 15 minutes later.

## Manage dashboards from the server

```ts title="app/api/dashboards/route.ts"
import { getSession } from "@/lib/auth";
import { contextFor } from "@/lib/dashboard-context";
import { openui } from "@/lib/openui";

export async function GET(request: Request) {
  const session = await getSession(request);
  if (!session) return new Response("Unauthorized", { status: 401 });

  const { userId, groupIds } = contextFor(session);
  const page = await openui.artifacts.list({ userId, groupIds, kind: "dashboard", signal: request.signal });
  return Response.json(page.data.map(({ id, name, updatedAt }) => ({ id, name, updatedAt })));
}
```

```ts
const asUser = { userId, groupIds };

const dashboard = await openui.artifacts.get(id, asUser); // with its program, as `content`
await openui.artifacts.update(id, { name: "Orders by region", ...asUser });
await openui.artifacts.pin(id, asUser);
await openui.artifacts.unpin(id, asUser);
await openui.artifacts.share(id, { type: "group", id: "team:42", access: "view", ...asUser });
await openui.artifacts.unshare(id, { type: "group", id: "team:42", ...asUser });
await openui.artifacts.delete(id, asUser);
```

- **Pass the user from the session in every call made for a user.** The call then reaches only what that user can.
- Leave the user out only in admin tools and background jobs. The call then acts as the whole org: it reads, renames, shares, and deletes every user's dashboards. Pins, `pinned`, and `isOwner` always need a user.
- To load every page, pass `lastId` back as `after` while `hasMore`.
- In Python, see [dashboards-python.md](dashboards-python.md#manage-saved-dashboards).

## Access

| Action | Owner | `edit` | `view` | Org (no user) |
| --- | :---: | :---: | :---: | :---: |
| Open and list | ✓ | ✓ | ✓ | ✓ |
| Run its queries | ✓ | ✓ | ✓ | |
| Pin, for themselves | ✓ | ✓ | ✓ | |
| Edit with a prompt | ✓ | ✓ | | |
| Rename | ✓ | ✓ | | ✓ |
| See and change its shares | ✓ | ✓ | | ✓ |
| Delete | ✓ | | | ✓ |

- A user gets the highest access any of their shares gives.
- Anyone who can share can remove any share, including their own, which is how an editor leaves a dashboard.
- Removing a share also unpins the dashboard for users who pinned it only through that share.

## Errors and limits

| Status | `code` | What to do |
| --- | --- | --- |
| 400 | `needs_user` | Pass `userId`: `pinned` and `isOwner` need one |
| 400 | `invalid_input` | Fix the user id, group ids, or share target. A user has at most 10 groups, and an id has 1 to 96 characters |
| 400 | `invalid_share_target` | Leave the owner out of the share targets |
| 403 | `insufficient_access` | The user can open the dashboard, but not do this. Hide the action |
| 404 | `http_error` | It doesn't exist, or the user can't open it. Show both the same way |
| 409 | `share_limit_reached` | A dashboard has at most 100 shares, 10 of them groups. Share with a group instead of more people |
| 409 | `pin_limit_reached` | A user has at most 500 pins. Ask them to unpin some |

## Verify

1. A new dashboard shows in the list without a page reload, and opens from it.
2. A rename, pin, and delete show in every open list at once, and are still there after a reload.
3. Share a dashboard with a second user to view. It shows in their list with their own data, and they see no rename, share, or delete.
4. Change the share to edit. They can now edit and rename it.
5. Remove the share. They can't open it on their next request.
6. Share with a group. A member can open it, and a user outside the group can't.

## Docs

- [List dashboards](https://www.openui.com/docs/dashboards/manage/list), [Share dashboards](https://www.openui.com/docs/dashboards/manage/sharing), [Manage dashboards](https://www.openui.com/docs/dashboards/manage)
