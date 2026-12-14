# Digital Business Portal: remote MCP servers

Read-only MCP servers for US and EU compliance and public-records data, from Digital Business Portal (Los Angeles).
They run as **remote MCP servers over Streamable HTTP**. Nothing to install and no API key for the free tier.

| Server | URL | What it answers |
|---|---|---|
| US compliance data | `https://digitalbusinessportal.com/mcp` | Email and phone risk checks, a one-page web reader that respects robots.txt, a contractor-licence snapshot (CA/TX/FL/WA, not a live check), appliance-repair coverage by California ZIP, and `find_service` |
| FMCSA carrier check | `https://digitalbusinessportal.com/mcp/fmcsa` | Carrier authority, insurance filings, suspension notices and BOC-3 by USDOT or MC/FF/MX number, plus a 2027 UCR fee estimate |
| USAC funding data | `https://digitalbusinessportal.com/mcp/usac` | E-Rate, Rural Health Care and Lifeline data: SPIN audits, open bids, expiring FRNs, school Category 2 budgets |
| FDA device and drug data | `https://digitalbusinessportal.com/mcp/fda` | openFDA 510(k) predicates, device recalls, drug shortages, MAUDE adverse events, establishments, GUDID |
| EU Tenders | `https://digitalbusinessportal.com/mcp/eu-tenders` | Open EU tenders and single-bidder contract awards from TED |

## Setup (Cline, Claude, Cursor and other MCP clients)

Add a remote server with the URL from the table, for example:

```json
{
  "mcpServers": {
    "dbp-fmcsa": {
      "type": "streamableHttp",
      "url": "https://digitalbusinessportal.com/mcp/fmcsa"
    }
  }
}
```

No key is needed. Every server is read-only: no tool writes, books or sends anything.

## Pricing

- **Free:** every tool, with daily limits. Some tools return totals and a few sample rows.
- **FMCSA, $0.50 per call:** full authority history, every insurance filing, each suspension notice and the BOC-3 agent, paid per call with a card (Machine Payments Protocol, HTTP 402).
- **USAC and FDA, $19 one-time key:** up to 250 rows per call. See https://digitalbusinessportal.com/usac-audit and https://digitalbusinessportal.com/fda-audit.

## Data sources and limits

- FMCSA: public Motus files on data.transportation.gov. A snapshot that may be up to 1 hour old, not a live FMCSA check, not a safety rating, and not a consumer report under the FCRA.
- USAC: USAC Open Data, which can be a few days behind USAC's own systems.
- FDA: openFDA (open.fda.gov). Do not rely on it to make decisions about medical care.
- EU Tenders: TED, (c) European Union, reused under Commission Decision 2011/833/EU.
- Contractor licences: a snapshot, not a live licence check.

Not affiliated with or endorsed by FMCSA, USDOT, USAC, the FCC, the FDA or the European Union.

## Contact

support@digitalbusinessportal.com · https://digitalbusinessportal.com

This repository holds documentation only. The servers are hosted by Digital Business Portal; their source code is not published here.
