# Build live dashboards on a Python server

Use this when the app's server is Python. `openui-server` has the same calls as `@openuidev/server`, with Python names. The browser side is always React.

Read [How it works](dashboards.md#how-it-works) first, then do every step in order.

## 1. Install

```bash
pip install --upgrade openui-server
```

Use the project's own tool, such as `uv add openui-server`. It needs Python 3.11 or later, and this file needs `openui-server` 0.9.4 or later.

In the frontend project:

1. Install the React packages: `@openuidev/react-ui`, `@openuidev/react-headless`, `@openuidev/react-lang`, and `@openuidev/dashboard-library`, all at `@latest`, and `@openuidev/cli@latest` as a dev dependency.
2. Generate the library spec as in [dashboards.md](dashboards.md#1-generate-the-library-spec), and point `--out` at a path the Python server ships with, such as `../server/generated/spec.json`.

Pick one client:

- **`OpenUIClient`** for sync code. The rest of this file uses it. In FastAPI, declare its routes with `def`, never `async def`, so a build doesn't block the event loop.
- **`AsyncOpenUIClient`** for asyncio code, MCP servers, and LangGraph. The calls are the same, awaited.

## 2. Write the data tools

```python title="app/data.py"
from openui_server import DataTool


def get_orders_by_day(args, context):
    # An unpicked filter arrives as "" or None: fall back to a default.
    start = args.get("from") or days_ago(30)
    end = args.get("to") or today()
    return {"days": db.orders_by_day(start=start, end=end, account_id=context["account_id"])}


data_tools = {
    "get_orders_by_day": DataTool(
        description="Order count and revenue per day between two dates, newest last. Revenue is in USD cents.",
        parameters={
            "type": "object",
            "properties": {
                "from": {
                    "type": "string",
                    "description": "First day to include, as YYYY-MM-DD. Default: 30 days ago.",
                },
                "to": {
                    "type": "string",
                    "description": "Last day to include, as YYYY-MM-DD. Default: today.",
                },
            },
        },
        output={
            "days": [
                {"date": "2026-10-30", "orders": 412, "revenue": 3_840_500},
                {"date": "2026-10-31", "orders": 398, "revenue": 3_712_000},
            ]
        },
        execute=get_orders_by_day,
    )
}
```

Follow every rule in [Write the data tools](dashboards.md#2-write-the-data-tools), and these:

- Return JSON data: convert `Decimal` to a number, and `date` and `datetime` to ISO strings.
- `execute` takes `(args, context)`. There's no `signal`, so give each source its own timeout, under 60 seconds.
- On `OpenUIClient`, `execute` must be a plain `def`. On `AsyncOpenUIClient`, it can also be `async def`.

## 3. Define dashboards

```python title="app/openui.py"
import json

from openui_server import OpenUIClient

from app.data import data_tools

openui = OpenUIClient()  # reads THESYS_API_KEY

with open("generated/spec.json") as spec:
    library = json.load(spec)

dashboards = openui.define_dashboard(
    library=library,
    model="google/gemini-4-neon-free",
    reasoning_effort="low",
    tools=data_tools,
    instructions="\n".join(
        [
            "An online store. Dashboards are read by the support team and the founders.",
            "Revenue is in USD cents and excludes refunded orders. An active customer ordered in the last 30 days.",
            "Weeks start on Monday. The fiscal year starts in April.",
        ]
    ),
)


def context_for(session):
    """The signed-in user, from the session. Pass it to every dashboard call."""
    return {
        "user_id": session.user_id,
        "group_ids": session.team_ids,  # only when users share with groups
        "account_id": session.account_id,  # whatever else the data tools read
    }
```

- Create the client and define dashboards once, at module level.
- Fill in `instructions` as in [Define dashboards](dashboards.md#3-define-dashboards). `prompt_options` takes `preamble`, `examples`, and `additional_rules`.
- Leave `max_tool_rounds` and `tool_choice` unset, except [to limit what the model sees](dashboards.md#choose-what-the-dashboard-model-sees).
- A client waits up to 10 minutes for a build. When you pass your own `http_client`, give it a timeout of several minutes: httpx's default is 5 seconds.

**An MCP server** needs `AsyncOpenUIClient`:

```python
from openui_server import AsyncOpenUIClient, McpConfig

openui = AsyncOpenUIClient()

dashboards = openui.define_dashboard(
    library=library,
    model="google/gemini-4-neon-free",
    reasoning_effort="low",
    mcp=McpConfig(
        client=mcp_session,  # a connected mcp.ClientSession
        include=["list_invoices"],
        outputs={
            "list_invoices": {"invoices": [{"id": "in_1", "amount_due": 12000, "status": "open"}]}
        },
    ),
)
```

Give an example in `outputs` for every tool dashboards use. When each user has their own credentials, pass `connect`, a function that takes the context and returns that user's client.

## 4. Add the interpreter and token routes

```python title="app/main.py"
from fastapi import Body, Depends, FastAPI
from fastapi.responses import JSONResponse
from openui_server import OpenUIApiError, ToolExecutionError

from app.auth import Session, get_session  # the app's session lookup, 401 when signed out
from app.openui import context_for, dashboards, openui

app = FastAPI()


@app.post("/api/interpreter")
def interpreter(body: dict = Body(), session: Session = Depends(get_session)):
    try:
        result = dashboards.interpreter.execute(body, context_for(session))
    except (ToolExecutionError, OpenUIApiError) as error:
        return JSONResponse(
            {"error": {"code": error.code, "message": error.message}},
            status_code=error.status or 500,
        )
    except Exception as error:
        return JSONResponse(
            {"error": {"code": "internal_error", "message": str(error)}}, status_code=500
        )
    return {"result": result}


@app.post("/api/frontend-token")
def frontend_token(session: Session = Depends(get_session)):
    token = openui.create_frontend_token(user_id=session.user_id, group_ids=session.team_ids)
    return JSONResponse(token, headers={"Cache-Control": "private, no-store"})
```

- Return `{"result": …}`, errors with their `code` and `status`, and the token object unchanged.
- When the slowest script needs more than 60 seconds with caches empty, pass `timeout` (in seconds) to `execute`, a little above that time.
- When the frontend is on another origin, allow it in the server's CORS settings, and use full URLs in the provider's `token` and the renderer's `interpreter`.

Then wrap the frontend in `OpenUICloudProvider`, as in [step 5](dashboards.md#5-add-the-frontend-token-route-and-provider).

## 5. Give the agent the tools

`dashboards.tools(context)` returns `create_dashboard`, `edit_dashboard`, and `get_dashboard`. Call it on every request, with the signed-in user.

**OpenAI SDK:**

```python title="app/main.py"
import json


@app.post("/api/chat")
def chat(body: ChatRequest, session: Session = Depends(get_session)):
    tools = dashboards.tools(context_for(session))
    definitions = [
        {
            "type": "function",
            "function": {"name": t.name, "description": t.description, "parameters": t.input_schema},
        }
        for t in tools.values()
    ]
    history = [{"role": "system", "content": SYSTEM_PROMPT}, *body.messages]

    for _ in range(10):
        completion = client.chat.completions.create(model=MODEL, messages=history, tools=definitions)
        message = completion.choices[0].message
        history.append(message.model_dump(exclude_none=True))
        if not message.tool_calls:
            break

        for call in message.tool_calls:
            tool = tools.get(call.function.name)
            try:
                content = (
                    tool.execute(json.loads(call.function.arguments))
                    if tool
                    else f"There is no tool named {call.function.name}."
                )
            except Exception as error:  # the model reads the message and tells the user
                content = str(error)
            history.append({"role": "tool", "tool_call_id": call.id, "content": content})

    return {"messages": history[1:]}
```

**LangChain, LangGraph** (with `AsyncOpenUIClient`):

```python
from langchain_core.tools import StructuredTool

dashboard_tools = [
    StructuredTool.from_function(
        coroutine=lambda t=t, **args: t.execute(args),  # LangChain passes keyword arguments
        name=t.name,
        description=t.description,
        args_schema=t.input_schema,
    )
    for t in (await dashboards.tools(context_for(session))).values()
]
```

- `execute` returns once the dashboard is saved or failed, often after a minute or more. Allow 300 seconds in every timeout in front of the route.
- To show the dashboard while it's built, pass `stream=True`. Each `execute` then returns an iterator: send every message to the browser as the tool's result so far, such as with LangGraph's `get_stream_writer()`, and give the model the last one.
- Return each result unchanged, send it to the browser, and save it with the conversation.
- Write the system prompt as in [step 7](dashboards.md#7-write-the-agents-system-prompt).

## 6. Render the tool result

Follow [step 8](dashboards.md#8-render-the-tool-result). With the OpenAI route above, use the rule for plain Chat Completions messages.

## Build dashboards without an agent

```python
response = dashboards.create(
    title="Orders, last 30 days",
    prompt="Orders and revenue over the last 30 days for the operations team. They watch refunds and the largest orders.",
    context=context_for(session),
)
dashboards.edit(
    id=dashboard_id,
    prompt="Switch the revenue chart to weekly totals.",
    context=context_for(session),
)
dashboard = dashboards.get(id=dashboard_id, context=context_for(session))
```

Pass `response` to `LiveArtifactRenderer` unchanged.

## Manage saved dashboards

`openui.artifacts` lists, reads, renames, pins, shares, and deletes them:

```python
as_user = {"user_id": session.user_id, "group_ids": session.team_ids}

page = openui.artifacts.list(**as_user, kind="dashboard", limit=20)
while page.has_more:
    page = openui.artifacts.list(**as_user, kind="dashboard", limit=20, after=page.last_id)

openui.artifacts.update(dashboard_id, name="Orders by region", **as_user)
openui.artifacts.pin(dashboard_id, **as_user)
openui.artifacts.share(dashboard_id, group="team:sales", access="view", **as_user)
openui.artifacts.unshare(dashboard_id, group="team:sales", **as_user)
openui.artifacts.delete(dashboard_id, **as_user)
```

Always pass the user from the session. Without one, the call acts as the whole org and reaches every user's dashboards. For the browser hooks, access rules, and limits, see [dashboards-manage.md](dashboards-manage.md).

## Rules and checks

The [rules](dashboards.md#rules), [fixes](dashboards.md#fix-problems), and [checks](dashboards.md#verify) in dashboards.md all apply. Run every check before telling the user it works.

## Docs

- [`openui-server` reference](https://www.openui.com/docs/api-reference/server-python)
- [Add to your agent](https://www.openui.com/docs/dashboards/add-to-your-agent), which has full Python routes and your own tool definitions
