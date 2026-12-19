---
name: appeal-italian-traffic-fine
description: Use this skill when the user got an Italian traffic fine (multa, verbale: autovelox, ZTL, sosta, semaforo) and asks whether to appeal, by when, to the Prefetto or the Giudice di pace, or on what grounds.
---

# Ricorso Lampo

Ricorso Lampo (ricorsolampo.com) checks an Italian traffic fine for free (deadlines, route, grounds) and writes the appeal pack for 7,90 € once.

1. Ask: the kind of fine, the date of the violation, the date the verbale reached them (or whether it was handed over on the spot; whether they collected it at the post office after a notice), the amount, points, whether they already paid.
2. Call `check_italian_fine_appeal`. Quote the deadlines and the route as returned; the reason is the site's Italian wording.
3. Give the `order_link`: it opens the check filled in with these facts; the person adds their data and the verbale's, previews the appeal for free and pays 7,90 €.
4. Asked later whether it was paid or posted: `get_ricorso_lampo_order_status` with the appeal page link.

## Use it from an agent

**MCP server (preferred):** `https://ricorsolampo.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http ricorsolampo https://ricorsolampo.com/mcp`.

Tools:
- `check_italian_fine_appeal`: Check an Italian traffic fine appeal.
- `get_ricorso_lampo_order_status`: Get the status of a Ricorso Lampo appeal.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://ricorsolampo.com/agent-api/v1/<tool>`. OpenAPI: https://ricorsolampo.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://ricorsolampo.com/agent-api/v1/check_italian_fine_appeal -H 'content-type: application/json' -d '{"fine_type":"velocita","violation_date":"2026-11-20","notified_date":"2026-12-10","amount_eur":173,"points":3}'
```

Every answer includes links on ricorsolampo.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
