# neatly MCP server

Check damage bills from rental car and car hire companies, vacation and holiday rental hosts, hotels and landlords (security deposits and rental bonds) against the company's own published rules and the law, in the US and Australia.

- **US endpoint:** `https://checkneatly.com/mcp`
- **Australia endpoint:** `https://getneatly.com.au/mcp`
- **Transport:** streamable HTTP
- **Auth:** none. Requests are rate limited.
- **Registry:** `com.checkneatly/neatly` and `au.com.getneatly/neatly` in the official MCP Registry

## Connect

```json
{
  "mcpServers": {
    "neatly": { "type": "http", "url": "https://checkneatly.com/mcp" }
  }
}
```

## What an agent can do

| Tool | What it does |
| --- | --- |
| `check_bill` | Free check of the user's bill and the photos they were sent: verdict, amount at stake, points they can dispute, report link |
| `get_damage_rules` | A company's damage rules, with sources |
| `check_deadlines` | Deadlines to reply, and the company's own time limits |
| `evidence_to_request` | What to ask the company for |
| `check_fee` | Whether a fee (loss of use, admin, diminished value) is allowed, by country or US state |
| `where_to_complain` | Card disputes, regulators and company contacts |
| `draft_evidence_request` | A free reply asking for evidence |
| `unlock_full_report` | A Stripe checkout link the user pays on themselves; agents never handle card details |
| `get_report`, `check_their_reply` | The full report once paid, and a read of the company's answer |
| `get_case_status` | Where a case stands when neatly handles the bill for the user |
| `list_companies`, `list_guides`, `get_guide`, `about_neatly` | Coverage, guides and the product |

Every rule cites its source and the date it was read. General information, not legal advice. neatly isn't a law firm.

## Links

- Website: https://checkneatly.com and https://getneatly.com.au
- For AI agents: https://checkneatly.com/ai-agents
- llms.txt: https://checkneatly.com/llms.txt
- Contact: hello@checkneatly.com

This repository holds the listing only. The server is hosted by neatly.
