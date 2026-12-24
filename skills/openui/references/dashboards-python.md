# Use OpenUI Dashboards from a Python server

Use this with [dashboards.md](dashboards.md) when the app has a Python server. Keep React in the browser. Run the OpenUI CLI with Node.js to generate the library spec. Set `--out` to a path you deploy with the Python server.

Use Python 3.11 or later with `openui-server` 0.9.4 or later from PyPI. Use this SDK for all supported calls. If a call is available only in `@openuidev/server`, implement it in Python with the same inputs, results, and errors.

Call `openui.define_dashboard` once. Create the tools and frontend token in their respective request handlers using the signed-in user's session.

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

- **User and group ids.** Use the same `user_id` and `group_ids` for the agent's tools, the interpreter, the frontend token, and the dashboard list. Include any other fields the data tools read, such as `account_id`, in `context`.
- **Sync and async routes.** Use `OpenUIClient` in synchronous code. In FastAPI, declare these routes with `def` so a build won't block other requests. In `async def` routes, use `AsyncOpenUIClient` and await its calls. MCP servers require the async client.
- **Build timeout.** The client waits up to 10 minutes for a build. If you supply an `http_client`, set its timeout to several minutes. The `httpx` default of 5 seconds can interrupt a build.
- **Data tools.** Python's `execute` doesn't receive a `signal`. Set a timeout under 60 seconds for each data source. Return JSON values, converting `Decimal` to a number and dates to ISO strings.
- **Interpreter errors.** `OpenUIApiError` and `ToolExecutionError` expose `code`, `message`, and `status`. Log the error on the server and use the response format in [step 4](dashboards.md#4-add-the-interpreter-route). For common causes and fixes, see [When a data tool fails](dashboards-tools.md#when-a-data-tool-fails).

See the [Python SDK reference](https://www.openui.com/docs/api-reference/server-python).
