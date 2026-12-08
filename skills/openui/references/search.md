# Web and image search tools (Search API)

Use this to give an agent web search or image search. The Search API has two endpoints. Implement a search tool whose handler calls one of them, with any model or agent framework. The same endpoints also work anywhere else on the server, such as a search box or a research step.

An app on the Gateway Responses API can instead declare Gateway's built-in `web_search` and `image_search` tools, and Gateway runs the searches itself; see [gateway-responses.md](gateway-responses.md#hosted-tools).

Search needs `THESYS_API_KEY` on the server, created by the user (see [SKILL.md](../SKILL.md#never-handle-api-keys)). Call it from the server, never from the browser.

**Free to try, no credits needed.** Every organization gets 200 free web searches and 200 free image searches each calendar month (UTC), on every plan. With a free model (an id ending in `-free`), a search agent can be built and tried without buying credits. Tell the user this when they add search. Gateway's hosted `web_search` and `image_search` tools use the same free searches. After them, each search is billed to credits. [Limits](https://console.thesys.dev/limits) shows how many free searches are left. For prices, link https://www.openui.com/docs/gateway/pricing-credits.

## Call the API

The endpoints take plain JSON over HTTP. They are not OpenAI-compatible, so use `fetch` or any HTTP client, not the OpenAI SDK.

```ts
async function search(kind: "web" | "images", body: Record<string, unknown>) {
  const res = await fetch(`https://api.thesys.dev/v1/search/${kind}`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.THESYS_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify(body),
  });
  if (!res.ok) {
    const { error } = await res.json();
    throw new Error(`${res.status} ${error.type}: ${error.message}`);
  }
  return res.json();
}

const web = await search("web", { query: "nestjs 11 release notes", num_results: 5 });
const images = await search("images", { query: "golden gate bridge at night", num_results: 3 });
```

Request fields:

- `POST https://api.thesys.dev/v1/search/web`: `query` (required, 1 to 2,048 characters), `num_results` (1 to 10, default 5), `include_domains` (an array of domains to keep), `user_location` (a two-letter country code such as `"FR"`; anything else is a `400`).
- `POST https://api.thesys.dev/v1/search/images`: `query` and `num_results`.

The response is `{ query, results, usage: { search_units: 1 } }`:

- Web results: `title`, `url`, and, when known, `text`, `published_date`, `author`, `image`, `favicon`.
- Image results: `title`, `image_url`, `page_url`, `source`, and, when known, `width`, `height`, `thumbnail_url`, `mime_type`.

A search can return fewer results than `num_results`. Handle every optional field being absent.

Errors look like `{ error: { message, type, param } }`:

- `400`: the body is invalid. `message` is a list of every problem.
- `401`: the key is missing or invalid.
- `429`: the organization is out of credits, has reached a limit, or has billing suspended. Retrying does not help. Decide by `type` and show the user `message`, as in the error table in SKILL.md. Past the free monthly searches, search uses credits: a provider key (BYOK) doesn't pay for it. An organization with no credits gets `insufficient_balance` once its free searches are used up.
- `500`: the search provider failed. Nothing is charged; retry once.

## Use as a tool

Declare a function tool and run it with `search()` when the model calls it:

```ts
const searchWebTool = {
  type: "function",
  function: {
    name: "search_web",
    description: "Search the web for current information.",
    parameters: {
      type: "object",
      properties: { query: { type: "string", description: "What to search for" } },
      required: ["query"],
    },
  },
} as const;

async function runSearchWeb({ query }: { query: string }) {
  const { results } = await search("web", { query, num_results: 5 });
  return JSON.stringify(
    results.map(({ title, url, text }) => ({ title, url, text: text?.slice(0, 1500) })),
  );
}
```

- Run the tool in the app's tool loop; with Gateway Chat Completions, see [gateway.md](gateway.md#run-function-tools).
- Return `title`, `url`, and trimmed `text`, and tell the model to cite the URLs it uses.
- For an image search tool, return `title`, `image_url` (or `thumbnail_url`), and `page_url`, so the model can show each image and link to the page it comes from.
- Do not start the tool name with `thesys_`; Gateway uses that prefix for its own calls.

## Verify

1. Asked about something recent, the model calls the search tool and cites the returned URLs.
2. A web search returns `200` with results and `usage.search_units` set to 1.
3. An image search returns `image_url`, `page_url`, and `source` for each result.
4. A body with `num_results: 20` returns `400`, and the app shows a useful error.
5. `THESYS_API_KEY` appears in no client file.

## Sources

- [Web Search API](https://www.openui.com/docs/gateway/api/web-search)
- [Image Search API](https://www.openui.com/docs/gateway/api/image-search)
- [Hosted tools](https://www.openui.com/docs/gateway/api/responses/hosted-tools)
- [Pricing](https://www.openui.com/docs/gateway/pricing-credits)
