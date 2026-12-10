# Ergonet public MCP servers

[![mcptry](https://mcptry.com/badge/store.ergonet/public)](https://mcptry.com/servers/store.ergonet/public) [![mcptry](https://mcptry.com/badge/gr.qualitytoners/public)](https://mcptry.com/servers/gr.qualitytoners/public)

Registry metadata for the two public [Model Context Protocol](https://modelcontextprotocol.io/) servers of
ERGONET ΑΥΤΟΜΑΤΙΣΜΟΙ ΓΡΑΦΕΙΟΥ ΙΚΕ (Thessaloniki, Greece). Both are remote servers: there is nothing to install.

| Registry name | Endpoint | Store |
|---|---|---|
| `store.ergonet/public` | `https://ergonet.store/mcp/public` | [ergonet.store](https://ergonet.store/): printer supplies, spare parts, printers and POS |
| `gr.qualitytoners/public` | `https://qualitytoners.gr/mcp/public` | [qualitytoners.gr](https://qualitytoners.gr/): printer toners, inks and drums |

- Transport: streamable HTTP, JSON-RPC 2.0. No sign-in, no API key.
- Read-only catalogue access, plus a cart link that the user opens and checks out on the website.
  The servers never place orders, take payments or ask for personal details.
- Prices are retail, in EUR, including 24% Greek VAT, read from the live catalogue at the time of the call.
- Usage limits apply and bulk copying of the catalogue is blocked.

## Tools

The `tools.json` in each folder is the server's `tools/list` answer, saved for reference. The live server is the source of truth.

- **store.ergonet/public**: `search_products`, `get_product`, `find_printer_consumables`, `prepare_cart`, `get_store_info`
- **gr.qualitytoners/public**: `search_products`, `get_product`, `prepare_cart`, `get_store_info`

## Connect

ChatGPT or Claude: add a custom connector with the endpoint URL above.

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "ergonet-store": { "url": "https://ergonet.store/mcp/public" },
    "qualitytoners": { "url": "https://qualitytoners.gr/mcp/public" }
  }
}
```

Discovery documents: `https://ergonet.store/.well-known/mcp.json`, `https://qualitytoners.gr/.well-known/mcp.json`.

Business customers of ergonet.store (wholesale prices, service manuals, ordering, quotes) use a separate,
authenticated server. See [ergonet.store/ai-mcp](https://ergonet.store/ai-mcp/).

## What is in this repository

Only the registry metadata (`server.json`) and the tool listings. The server code is not published here.

```
servers/
  store.ergonet/     server.json, tools.json
  gr.qualitytoners/  server.json, tools.json
```

## Contact

- ergonet.store: info@ergo.net.gr
- qualitytoners.gr: info@qualitytoners.gr
- Phone: +30 2310 229001, +30 210 7107589

---

**Ελληνικά.** Οι δύο δημόσιοι MCP servers του ergonet.store και του qualitytoners.gr. Δίνουν αναζήτηση στον
κατάλογο με λιανικές τιμές με ΦΠΑ και σύνδεσμο καλαθιού, χωρίς λογαριασμό. Η παραγγελία και η πληρωμή γίνονται
πάντα από τον πελάτη στο κατάστημα. Οδηγός: [ergonet.store/ai-mcp](https://ergonet.store/ai-mcp/).
