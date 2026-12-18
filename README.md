# @pipeworx/eu-net-shorts

Public net short positions (at or above 0.5% of issued share capital) published
by national regulators under the EU Short Selling Regulation 236/2012. Live:
**CNMV (Spain)** and **AMF (France)**. Sibling of `fca-shorts` (UK).

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5649+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `eu_short_positions(isin?, issuer?, regulator?)` - current positions for an issuer, per position holder. At least one of `isin` / `issuer`.
- `eu_largest_shorts(top_n?, regulator?)` - the largest current positions, ranked by %.
- `eu_short_changes(isin?, issuer?, regulator?, since?, top_n?)` - each holder's latest position against its previous one, with the delta in points. With no filter: the largest moves in the last 30 days of each file.

Every row carries `regulator`, `as_of` (the file's own date), `issuer`, `isin`, `holder`, `net_short_position_pct`, `position_date`, and the LEI the regulator publishes: `issuer_lei` (CNMV) or `holder_lei` (AMF). The other is `null` because that regulator does not publish it.

## Auth

Keyless. Each call reads the regulator's file; nothing is stored.

## Sources

| Regulator | File | Format | ISIN | LEI |
|---|---|---|---|---|
| CNMV | https://www.cnmv.es/DocPortal/Posiciones-Cortas/NetShortPositions.xls (linked from https://www.cnmv.es/portal/Consultas/Busqueda.aspx?id=29) | legacy Excel, sheets Current / Series / Previous | yes | issuer |
| AMF | AMF open data, "Historique des positions courtes nettes" (dataset 62738e33f1be79935d3e5553, Licence Ouverte 2.0) | CSV, `;`-separated | yes | holder |

"Current" for AMF is derived: the file is a history of every published row, so a
holder's current position is its latest row, kept if the ratio is at or above 0.5
(a later row below 0.5 is the closing notification) and AMF is still publishing it.
The file's last column, "Date de fin de publication position", is the date AMF
stopped publishing a row: a holder's latest row with that date set is not current
(2026-12-17: 30 of 241 derived rows, e.g. UBS Asset Management (UK) on Viridien,
8.11% from 2016-07-15, ended 2017-10-25 with no closing row). A blank end date is
reported as AMF states it, with its position_date, however old.

## Not available

- **CONSOB (Italy)**: the public list is `PncPubbl.xlsx` linked from consob.it/web/consob-and-its-activities/short-selling. Fetched without a browser it returns a bot-protection captcha page (HTTP 200, HTML), so it is not read.
- **CMVM (Portugal)**: the list sits behind a JavaScript-only application page (cmvm.pt/PInstitucional/Content?Input=...); no static file or documented endpoint was found.

Passing `regulator: "CONSOB"` or `"CMVM"` returns an explicit error, never an empty list.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "eu-net-shorts": {
      "url": "https://gateway.pipeworx.io/eu-net-shorts/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/eu-net-shorts/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/eu-net-shorts/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/eu-net-shorts/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5649+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/eu_short_positions \
  -H 'Content-Type: application/json' \
  -d '{"isin":"ES0132105018"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/eu_short_positions`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-eu-net-shorts` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/eu-net-shorts/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "eu-net-shorts": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-eu-net-shorts"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Eu Net Shorts data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
