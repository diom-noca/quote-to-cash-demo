# Quote-to-cash: approve a discount and download the quote

[Quote-to-cash automation](https://noca.ai/solutions/quote-to-cash/) is the Noca solution this demo belongs to. This repository holds a short prompt for a public page with fictional data. It does not connect to a live system.

## What the demo does

The page shows a quote from Northwind Labs to Harbor Analytics GmbH, with two line items, calculated totals, and a discount approval status. The Download button saves the quote PDF. It does not sign in to a CRM.

Open the live page at https://app.noca.ai/s/hi4lsM0.

## Flow

```mermaid
flowchart LR
  page[Public page] --> change[Change the discount approval status]
  change --> file[Download quote PDF]
```

## Quick start

1. Open the live demo: https://app.noca.ai/s/hi4lsM0
2. Change the discount approval status and download the quote PDF.
3. To rebuild it, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=quote-to-cash-demo).

## The exact prompt

```text
Create a public page for a fictional quote. Prefill seller Northwind Labs and customer Harbor Analytics GmbH. Include two line items, a discount approval status, calculated totals, and a Download button for the quote PDF. No login and no CRM.
```

## How it works

The prompt asks for the page and the fictional records. Noca builds the page. This repository stores the prompt and the product links. It does not call an outside API. The published view link above is the live demo.

## FAQ

### Where is the live demo?

Open the live page linked in this repo. It shows the fictional quote and does not connect to a live CRM.

### Does this demo connect to a live CRM?

No. Harbor Analytics GmbH, Northwind Labs, and Maya Cohen are fictional. Do not add a live CRM connection to this sample.

### What should happen when the discount approval status changes?

The page should download an updated quote PDF. A dialog with only Done is not enough for this demo.

### Can I run this from Claude or ChatGPT?

Yes, through the Noca MCP Server, once a real connection exists. Do not paste a workspace URL into this repo.

### Why is there no local script?

A local script would not show the Noca solution. The published page is the demo.

### How is this different from the invoice automation demo?

The invoice demo is an approved invoice PDF. This demo is the quote, with a discount approval status, before an invoice exists.

## Related Noca products

- [Quote-to-cash automation](https://noca.ai/solutions/quote-to-cash/)
- [Document Generation](https://noca.ai/document-generation/)
- [E-Signature](https://noca.ai/e-signature/)
- [Salesforce Integration](https://noca.ai/integrations/salesforce/)
- Solution: [Quote-to-cash automation](https://noca.ai/solutions/quote-to-cash/)
- Customer story: [Cymulate](https://noca.ai/customers/cymulate/)
- Comparison: [Noca vs PandaDoc](https://noca.ai/compare/noca-vs-pandadoc/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
