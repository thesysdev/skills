# Use OpenUI Dashboards from a Python server

Use this with [dashboards.md](dashboards.md) when the app's server is in Python.

`openui-server` on PyPI is `@openuidev/server` in Python, so use it for everything it covers. If it's missing something that these pages use from the TypeScript SDK, implement a matching version in Python. It needs Python 3.11 or later, and OpenUI Dashboards needs `openui-server` 0.9.4 or later. The browser side stays React, and generating the library spec still needs Node: point `--out` at a path the Python server ships with.

The steps in [dashboards.md](dashboards.md) are the same, with Python names:

```python title="app/openui.py"
import json

from openui_server import DataTool, OpenUIClient

openui = OpenUIClient()  # reads THESYS_API_KEY

with open("generated/spec.json") as spec:
    library = json.load(spec)

dashboards = openui.define_dashboard(
    library=library,
    model="google/gemini-4-neon-free",
    reasoning_effort="low",
    tools={
        "get_orders_by_day": DataTool(
            description="Order count and revenue per day between two dates. Revenue is in USD cents.",
            parameters=ORDERS_BY_DAY_SCHEMA,  # JSON Schema
            output={"days": [{"date": "2026-10-30", "orders": 412, "revenue": 3_840_500}]},
            execute=get_orders_by_day,  # (args, context) -> JSON data
        )
    },
    instructions="An online store. Revenue is in USD cents and excludes refunded orders.",
)

user = {"user_id": session.user_id, "group_ids": session.team_ids}
context = {**user, "account_id": session.account_id}  # everything the data tools read

tools = dashboards.tools(context)  # the agent's tools: name, description, input_schema, execute
result = dashboards.interpreter.execute(body, context)  # the interpreter route; return {"result": result}
token = openui.create_frontend_token(**user)  # the frontend token route
page = openui.artifacts.list(**user, kind="dashboard")
```

- Build the context, the token, and the tools inside each request, from the session, as in the TypeScript steps.
- `OpenUIClient` is for sync code. In FastAPI, declare its routes with `def` rather than `async def`, so a build doesn't block every other request. `AsyncOpenUIClient` has the same calls, awaited, and MCP servers need it.
- The client waits up to 10 minutes for a build. If you pass your own `http_client`, give it a timeout of several minutes, because httpx's default of 5 seconds cuts every build off.
- `execute` gets no `signal`, so give each data source its own timeout, under 60 seconds. Return plain JSON data: convert `Decimal` to a number and dates to ISO strings.
- Errors are `OpenUIApiError` and `ToolExecutionError`, with `code`, `message`, and `status`. Log them in the interpreter route, and return them in the same shape as in [step 4](dashboards.md#4-add-the-interpreter-route). To fix one, see [When a data tool fails](dashboards-tools.md#when-a-data-tool-fails).
- Full reference: https://www.openui.com/docs/api-reference/server-python.
