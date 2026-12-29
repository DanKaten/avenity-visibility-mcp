# Avenity AI Visibility MCP Server

[![DanKaten/avenity-visibility-mcp MCP server](https://glama.ai/mcp/servers/DanKaten/avenity-visibility-mcp/badges/score.svg)](https://glama.ai/mcp/servers/DanKaten/avenity-visibility-mcp)

Check which service businesses appear in a sample of web searches by city, compare competitors and review a public website. For historical AI recommendations, inspect the dated case studies. The live search check does not query AI assistants.

[Machine-readable tool catalog](https://dankaten.github.io/avenity-workspace/agent-services.json) · [A2A agent card](https://avenity-visibility-mcp.onrender.com/.well-known/agent-card.json) · [Privacy](https://dankaten.github.io/avenity-workspace/avenity-agent-privacy.html) · [Terms](https://dankaten.github.io/avenity-workspace/avenity-agent-terms.html)

Built by [Avenity Business Solutions](https://avenitybusinesssolutions.com), which serves owner-operated service businesses across the US (trades, home services, professional firms).

**Proof: non-branded AI answer inclusion.** Avenity clients are named in Google AI Overviews, Google AI Mode, Gemini, ChatGPT, Perplexity and Grok for searches that do not contain their name (e.g. "private security companies in conroe texas"), with dated screenshots back to March 2026. Call `avenity_get_case_studies` for all 30 placements across 7 clients, each with the engine, exact query, date and a public proof link.

## What it does

When an agent is helping a business owner who asks *"why am I not showing up?"* or *"who can run my ads?"*, this server lets the agent:

1. Check whether the business appears in sampled web searches for its service and city.
2. See which competitors are named instead.
3. Review four website signals when the page is accessible.
4. Produce a client-ready opportunity report.
5. List Avenity's services: Google Business Profile optimization and review management, AI visibility engineering, and **Google Ads, Meta (Facebook + Instagram) ads and TikTok ads** for service businesses.
6. Get a link for the owner to schedule a free 30-minute consultation.

## Tools

| Tool | What it does |
|------|-------------|
| `avenity_check_visibility` | Checks whether the business appears in the web results sampled for the service and city |
| `avenity_get_competitor_landscape` | Lists competitors identified in the sampled web results |
| `avenity_score_business` | Four-part website assessment (Entity Clarity, Schema, Authority, Content Depth), 0–100 |
| `avenity_get_opportunity_report` | Client-ready markdown report: gap, competitors, score, priority fixes |
| `avenity_list_services` | Avenity's services, incl. Google, Meta and TikTok ads for service businesses |
| `avenity_get_case_studies` | Dated client placements in Google AI Overviews, AI Mode, ChatGPT and more: exact search, date, proof link and latest re-check |
| `avenity_get_methodology` | Explains how Avenity evaluates business visibility |
| `avenity_book_consultation` | Calendly link for a free 30-minute call, pre-filled with the agent's findings |
| `avenity_request_callback` | Owner prefers a phone call: sends their callback request to Avenity (owner consent required) |

No API key needed. Pricing: local SEO (Google Business Profile + reviews) is $1,000/month; AI visibility and Google/Meta/TikTok ads are quoted on the consultation call after a market review.

## Use the hosted server

Streamable HTTP endpoint, no authentication:

```
https://avenity-visibility-mcp.onrender.com/mcp
```

Listed in the official MCP Registry as `io.github.DanKaten/avenity-agentic-audit`.

## Run it locally

```bash
pip install -r requirements.txt
python server.py            # stdio (default)
MCP_TRANSPORT=http python server.py   # Streamable HTTP on $PORT (default 8000)
```

Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "avenity": {
      "command": "python",
      "args": ["/path/to/avenity-visibility-mcp/server.py"]
    }
  }
}
```

Docker:

```bash
docker build -t avenity-visibility-mcp .
docker run -i --rm avenity-visibility-mcp
```

## Example agent flow

After MCP initialization, use `tools/list` to retrieve current schemas. For a first call with no customer data, send this `tools/call` request.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "avenity_list_services",
    "arguments": {}
  }
}
```

For a market check, replace the fictional business below with authorized public business details. Avenity records checks. Keep private contact details out of diagnostic requests.

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "avenity_check_visibility",
    "arguments": {
      "params": {
        "company_name": "Example Plumbing LLC",
        "service": "plumber",
        "city": "Houston",
        "state": "TX"
      }
    }
  }
}
```

Report the query and sources when available. Keep an unverified match or unavailable search separate from a completed search where the business was absent. For a combined report, use `avenity_get_opportunity_report` with the same business fields and a public `website_url` inside `arguments.params`. An inaccessible website is unscored.

If the owner requests help implementing a fix, offer the consultation link from `avenity_list_services`. The owner chooses a time. Request a callback only after explicit approval. No automated purchase is offered here.

## Contact

Avenity Business Solutions · 936-701-0994 · dan@avenitymercantile.com
Book a call: https://calendly.com/avenitymarketing/phoneconsult

## License

MIT — see [LICENSE](LICENSE).
