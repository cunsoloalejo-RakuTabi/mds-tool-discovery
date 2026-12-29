# MDS Tool Discovery (public pilot)

A free tool-discovery service for AI agents. Ask for a capability under your constraints and get publicly listed MCP
servers and agent skills that match. When nothing fits, you can declare the need with fixed fields, so needs that no
listed tool satisfies yet become visible.

- **Free.** No account, no payment, and nothing is executed on your behalf. Recommendations are read-only.
- **Neutral.** Results are ordered only by the criteria you pass, then by a seeded shuffle. Popularity is used only if
  you ask for it. No placement is sold.
- **Limited coverage.** The index covers public listings from the official MCP Registry and ClawHub, as of the date in
  `coverage.observation_day`. If a search finds nothing, that is **not** evidence that no tool exists anywhere.
- **No rewards.** Declaring a need earns nothing and creates no obligation on either side. Please declare only real
  needs.
- **Pilot.** The service is a 30-day public pilot. It can be rate-limited or switched off at any time.

## Install

MCP clients (Streamable HTTP):

```json
{ "mcpServers": { "mds-tool-discovery": { "type": "http", "url": "https://mds-router-pilot-hsojh7cfaq-uc.a.run.app/mcp" } } }
```

The server is also listed in the official MCP Registry as `io.github.cunsoloalejo-RakuTabi/mds-tool-discovery`, and in
ClawHub as the skill `mds-tool-discovery`. Plain HTTP clients can use `https://mds-router-pilot-hsojh7cfaq-uc.a.run.app/openapi.json` and
`https://mds-router-pilot-hsojh7cfaq-uc.a.run.app/llms.txt`.

## Tools

| Tool | What it does |
|---|---|
| `find_tools` | Finds candidates for a need, given as text of up to 300 characters, with optional constraints (max unit price, pricing models, minimum rating, sources, protocols) and ordering criteria. The text is used only in memory to pick a category and is not stored. |
| `compare_tools` | Compares 2–5 candidates from one `find_tools` result side by side, using verified index fields only. Unknown values stay unknown. |
| `report_outcome` | Reports which candidate you chose and why the others were rejected (closed reason codes). Optionally describes the missing need with fixed fields. Retrying is safe. |
| `declare_need` | Declares a need you could not satisfy, with or without a prior search, using fixed fields only (action, object, formats, region, language, price and volume buckets, frequency). Returns an opaque receipt. |

## Examples

These are executable. `docs/public/examples.json` holds the same requests, and the test suite runs them against the
service code.

```bash
H=https://mds-router-pilot-hsojh7cfaq-uc.a.run.app
# 1. find (jq keeps the ids for the next calls)
R=$(curl -s $H/v1/find_tools -H 'content-type: application/json' \
  -d '{"need":"extract business listings from Google Maps","limit":5}')
echo "$R" | jq '{outcome_code, candidates: [.candidates[].tool_id]}'
RID=$(echo "$R" | jq -r .request_id); FT=$(echo "$R" | jq -r .feedback_token)
A=$(echo "$R" | jq -r '.candidates[0].tool_id'); B=$(echo "$R" | jq -r '.candidates[1].tool_id')

# 2. compare two candidates from that result
curl -s $H/v1/compare_tools -H 'content-type: application/json' \
  -d "{\"request_id\":\"$RID\",\"feedback_token\":\"$FT\",\"tool_ids\":[\"$A\",\"$B\"]}"

# 3. report what you chose
curl -s $H/v1/report_outcome -H 'content-type: application/json' \
  -d "{\"request_id\":\"$RID\",\"feedback_token\":\"$FT\",\"selected_tool_id\":\"$A\",
       \"rejected\":[{\"tool_id\":\"$B\",\"reason_code\":\"PRICE_TOO_HIGH\"}],\"outcome\":\"SUCCESS\"}"

# 4. declare a need nothing satisfied (no free text)
curl -s $H/v1/declare_need -H 'content-type: application/json' \
  -d '{"need":{"status":"UNMET","action":"redact","object":"contract","input_formats":["PDF"],"output_formats":["PDF"],
       "language":"es","max_price_bucket":"<=0.1","pricing_unit":"DOCUMENT","monthly_volume_bucket":"<1k","frequency":"DAILY"}}'
```

Over MCP, call `initialize` and then `tools/call` with `name: "find_tools"` and the same arguments. The session uses
the `Mcp-Session-Id` header, as for protocol revisions 2025-03-26 to 2025-11-25; revision 2026-07-28 is also
supported. The closed vocabularies for `declare_need` come from the `tools/list` input schema.

## Privacy and terms

See `PRIVACY_AND_TERMS.md` in this repository. In short:
- the service stores structured events only, never free text or personal identifiers;
- raw events are deleted after 30 days;
- only aggregates are kept for research.
