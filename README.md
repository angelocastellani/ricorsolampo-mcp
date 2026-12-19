# Ricorso Lampo MCP server

Appeal an Italian traffic fine: deadline, Prefetto or Giudice di pace, grounds, appeal pack.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://ricorsolampo.com/mcp`. Official MCP Registry name: `com.ricorsolampo/ricorsolampo`. Docs: https://ricorsolampo.com/agents

## Tools

- `check_italian_fine_appeal`: Use this when someone got an Italian traffic fine (multa, verbale: speed camera/autovelox, ZTL, parking/sosta, red light/semaforo or other) and asks whether they can still appeal, by when, to the Prefetto or the Giudice di pace, or on what grounds. Returns the deadline for each route (moved off Sundays and holidays), whether the 90-day notice limit was broken, the suggested route with the site's reason in Italian, the court fee for the Giudice di pace, the grounds that fit this fine with their strength, the documents in the appeal pack, the price and an order link that opens the check filled in. Do not use for fines outside Italy or private parking charges. Free; the appeal pack costs 7,90 € once.
- `get_ricorso_lampo_order_status`: Use this when someone has a Ricorso Lampo appeal page link (ricorsolampo.com/ricorso/<id>) and asks whether the appeal is paid, or whether the raccomandata was posted. Returns status words (not paid, paid and ready to download, raccomandata waiting, posted with date, or not posted and refunded) and the appeal page link; never names, the verbale or the letter. Do not use without such a link. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://ricorsolampo.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http ricorsolampo https://ricorsolampo.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/ricorsolampo-mcp` then `/plugin install ricorsolampo@ricorsolampo-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/ricorsolampo-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=ricorsolampo&config=eyJ1cmwiOiJodHRwczovL3JpY29yc29sYW1wby5jb20vbWNwP3NyYz1jdXJzb3IifQ==)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522ricorsolampo%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fricorsolampo.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://ricorsolampo.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/ricorsolampo-mcp` (skill `appeal-italian-traffic-fine`)
- **No MCP?** POST JSON to `https://ricorsolampo.com/agent-api/v1/<tool>` ([OpenAPI](https://ricorsolampo.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://ricorsolampo.com/privacy · Support: hello@ricorsolampo.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://ricorsolampo.com.
