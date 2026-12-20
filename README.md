[![Prow — trade perpetuals, spot and prediction markets](assets/cover.png)](https://prowdex.com/)

<p align="center">
  <strong><a href="https://app.prowdex.com/markets">Open Prow</a></strong>
  &nbsp;&nbsp;&nbsp; <a href="https://github.com/prowdex/prow-api">API examples</a>
  &nbsp;&nbsp;&nbsp; <a href="https://app.prowdex.com/settings/api/new">Get an API key</a>
  &nbsp;&nbsp;&nbsp; <a href="https://prowdex.com/docs/api/quick-start">Documentation</a>
</p>

**Prow is a non-custodial trading terminal.** Compare prices and funding rates across venues, trade from your wallet and manage your bots in one place.

[![Explore Hyperliquid, Aster, Lighter, Phoenix, GMTrade, GRVT, Polymarket and predict.fun](assets/venues.png)](https://prowdex.com/venues)

## Build with Prow

[**prow-api**](https://github.com/prowdex/prow-api) includes Node.js and Python clients, a hosted MCP connection guide and nine runnable examples. Try the offline demo with Node.js 20 or later. No account or API key required.

```bash
git clone https://github.com/prowdex/prow-api.git
cd prow-api
node prow.mjs demo
```

To check connectivity, run `node prow.mjs spec`. It reads the live [OpenAPI document](https://app.prowdex.com/api/v1/openapi.json) without credentials. For current quotes, [create a read-only key](https://app.prowdex.com/settings/api/new).

- **Build a market dashboard** with [JavaScript](https://github.com/prowdex/prow-api#read-a-quote-in-javascript) or [Python](https://github.com/prowdex/prow-api/tree/main/python). Compare BTC funding rates, look up spot pairs and search prediction markets.
- **Connect an AI agent** through [hosted MCP](https://github.com/prowdex/prow-api/tree/main/mcp) or the [agent skill](https://github.com/prowdex/prow-api/tree/main/skills/prow-bots). Start with a read-only key.
- **Prepare a trading bot** with the [Grid, DCA, Ladder, arbitrage, funding and hedge examples](https://github.com/prowdex/prow-api/tree/main/examples). Validate the settings, then review and sign in Prow.

[Explore markets](https://prowdex.com/perp-markets) &nbsp;&nbsp; [Compare fees](https://prowdex.com/fees) &nbsp;&nbsp; [Browse public API tools](https://prowdex.com/docs/api/tools)
