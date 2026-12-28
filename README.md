# neatly MCP server

Check a damage bill from a rental car or car hire company, a hotel, a landlord (security deposits and rental bonds) or a vacation or holiday rental host against the company's own published rules and the law, in the US and Australia. Then neatly can handle the dispute with the company for the user: nothing upfront, and a fee only if it saves them money.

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
| `have_neatly_handle_it` | neatly's page where the user authorizes neatly to deal with the company and saves a card. Nothing is charged upfront |
| `get_case_status` | Where the case stands, and whether neatly needs the user's decision |
| `answer_case_question` | Passes on the user's own decision: accept an offer, keep going, stop, or tell neatly the company already dropped it |
| `get_damage_rules` | A company's damage rules, with sources |
| `check_deadlines` | Deadlines to reply, and the company's own time limits |
| `evidence_to_request` | What to ask the company for |
| `check_fee` | Whether a fee (loss of use, admin, diminished value) is allowed, by country or US state |
| `where_to_complain` | Card disputes, regulators and company contacts |
| `draft_evidence_request` | A free reply asking for evidence |
| `unlock_full_report` | For users who'd rather send it themselves: a Stripe checkout link for the full report and a reply ready to send |
| `get_report`, `check_their_reply` | The full report once paid, and a read of the company's answer |
| `list_companies`, `list_guides`, `get_guide`, `about_neatly` | Coverage, guides and the product |

## When neatly handles it

For bills answered by email (rental car and car hire claims teams, landlords and agents, hotels, lease-end bills), neatly emails the company in the user's name from cases@checkneatly.com with them copied, reads every answer and sends the next round, up to three, until the company settles in writing. It asks the user before accepting any offer, and stops if a debt collector or court is mentioned.

The fee is 30% of what neatly saves the user, up to US$300 or A$450 per bill. It's charged to the card the user saved, only once the company confirms the lower amount in writing, and nothing is charged if nothing is saved. Bills inside Airbnb, Vrbo, Booking.com, Turo and other apps take replies in the app, so for those the user gets the full report with a reply to paste in.

An agent can't give the user's permission for them, and never handles card details. Every rule cites its source and the date it was read. General information, not legal advice. neatly isn't a law firm.

## Links

- Website: https://checkneatly.com and https://getneatly.com.au
- How neatly handles it: https://checkneatly.com/handle-it
- For AI agents: https://checkneatly.com/ai-agents
- llms.txt: https://checkneatly.com/llms.txt
- Contact: hello@checkneatly.com

This repository holds the listing only. The server is hosted by neatly.
