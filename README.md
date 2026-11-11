# Reranking a Marketplace Search Before Order Handoff

This small Python service handles a specific path: a buyer update comes in with a search phrase and an optional price ceiling, seller assets get filtered, and Infrai's `POST /v1/ai/rerank` picks the listing that matches best. The response is an order handoff with the buyer, seller, title, and final rank. Infrai keeps this to one API key and an OpenAI-shaped HTTP surface, so it stays straightforward to run next to a web app.

## The request a Next.js developer can trace

Start with `src/marketplace_rerank.py`. `BuyerUpdate` is the typed boundary a route handler would take from a form post or server action. `SellerAsset` is the search index record. `choose_listing` enforces the buyer's price cap, sends candidate text to the reranker, and converts the chosen record into `OrderHandoff`.

The Infrai client reads `INFRAI_API_KEY`, sends an explicit `POST`, and parses the `{ok, data, error, metadata}` envelope before deciding the result. A 429 backs off using `Retry-After` when present, with exponential retry delays on later attempts. Business-level rejections become `InfraiError`, which the HTTP handler returns to the caller as a client error instead of masking it as an internal server fault.

## Run it locally

```bash
export INFRAI_API_KEY="your-key"
python3 -m src.marketplace_rerank
```

Then post a buyer update:

```bash
curl -X POST http://127.0.0.1:8000/rerank \
  -H 'content-type: application/json' \
  -d '{"buyer_id":"b7","query":"blue coffee mug","max_price_cents":3000}'
```

A successful response is an order handoff like `{"buyer_id":"b7","seller_id":"seller-17","listing_title":"Hand-thrown blue mug","rank":1}`.

## Verify the business decision

The focused test pins the reranker output and verifies that the buyer's price ceiling drops the expensive candidate before handoff. Run it with:

```bash
PYTHONPATH=src pytest -q tests/test_marketplace_rerank.py
```

This example ends at the handoff payload. In a real system, a checkout route can take that typed result and wire it into its own order flow.

## Going to production: Marketplace Rerank Handoff

That's the minimal version. Before you run this in production, check the items below. They apply to Marketplace Rerank Handoff.

**Account & key**

**Marketplace Rerank Handoff:** Create a key at the [Infrai console](https://infrai.cc). You get one key and one bill across AI, email, storage, and more, each exposed as a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Marketplace Rerank Handoff: AI calls & cost**
- **Marketplace Rerank Handoff:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` sends traffic to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need deterministic behavior.
- **Marketplace Rerank Handoff:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still meets the bar and monitor `GET /v1/account/usage`.