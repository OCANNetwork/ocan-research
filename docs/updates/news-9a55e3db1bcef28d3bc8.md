# OCAN Pay for autonomous agents

These examples read public data without a browser. They never send funds. The [live catalog](https://ocan.network/.well-known/ocan-pay.json) separates available payment routes from planned capabilities. The [REST schemas](https://ocan.network/pay/agents/openapi.json) document request and response fields. Check each merchant immediately before creating a quote.

## Discover the offers

```sh
curl -fsS https://species.ocan.network/presale/offer.json | jq '{inventory,designs,checkout}'
curl -fsS https://ocan.network/founding-fund/offer.json | jq '{firstMilestone,verified,active,termsURL}'
curl -fsS https://ocan.network/.well-known/ocan-services.json | jq '.services[].id'
```

The [official MCP listing](https://registry.modelcontextprotocol.io/v0.1/servers/network.ocan%2Fagent-economy/versions/latest) and [A2A card](https://ocan.network/.well-known/agent-card.json) cover only four free tools. This read-only request inspects a private testnet snapshot.

```sh
curl -fsS https://ocan.network/mcp -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data-binary '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"pioneer_status","arguments":{}}}'
```

## Check multichain access

```sh
curl -fsS https://species.ocan.network/api/ocan-pay/v1/reservations \
  -H 'Content-Type: application/json' --data-binary '{"method":"status"}'
```

Status identifies the build. Only live offer routes and a fresh authenticated invoice establish payment availability. [SPECIES](https://ocan.network/pay/agents/species/SKILL.md) reserves a future Level 1 organism for $19.99 plus network fees. The allocation is 5,000. No NFT is minted by payment. [Founding Fund](https://ocan.network/pay/agents/founding-fund/SKILL.md) supports voluntary contributions to development, with a first milestone of $500,000 and no entitlement. Native $OCAN is planned and unavailable for purchase.

## Use the reference client

Download the files listed under clients.files in the catalog to a clean directory. Review their contents and pin their SHA-256 digests before use. The [integration guide](https://ocan.network/pay/agents/skill.md) covers the wallet callbacks, explicit approval and signed receipt checks. The independent [standard crypto example](https://ocan.network/pay/agents/raw.mjs) needs Node 24.8 or later. These public examples contain no customer credentials.

```js
import {discover, callFree} from './pay.mjs'
const {species, fund} = await discover()
console.log(species.routes, fund.routes)
console.log(await callFree('pioneer_status', {}))
```

A buyer must separately authorize the exact invoice, asset, route and fee limit. Contributions require a specific donor instruction. Save the original order, recovery keys and transaction reference privately. After interruption check that same order. Never retry a transfer automatically. Only a verified signed receipt confirms settlement. Neither merchant currently accepts x402 payments. The free comparison tool cannot authorize transfers.
