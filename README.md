# AI Customer Support Agent (Lite) for n8n + Claude

A small n8n workflow that puts an AI support assistant on your website chat. It answers customer questions **only** from a knowledge base you write, says "I don't know" (and gives your contact) when the answer isn't there, and never pretends to be human.

![workflow](workflow.png)

## What's inside
- **Website Chat**: n8n's hosted chat (you get a public chat URL, or embed it)
- **Store Settings + Knowledge**: one Set node with your store name, support contact and FAQs (plain text, edit it right in n8n)
- **Support Agent**: AI Agent node with Claude + per-conversation memory

## Setup (about 5 minutes)
1. In n8n: **Workflows → Import from File** → `ai-support-agent-lite.json`
2. Open the **Claude** node and add your Anthropic API credential
3. Open **Store Settings + Knowledge** and replace the sample store (Aroma House) with your own name, contact and FAQs
4. Publish/activate the workflow, open **Website Chat** and copy the chat URL

## Writing the knowledge base
Use short sections and one fact per line, e.g.

```
## Shipping
- Orders ship within 1–2 business days.
## Returns
- 30-day returns on unused items.
```

The agent is told to answer only from this text, so if something is missing it will say so instead of guessing. Test it with a few questions you *didn't* include.

## Limits of the lite version
- Website chat only (no email)
- No order lookup
- No escalation alerts or conversation log
## Full version
 Need email replies, secure order lookup and human handoff? The full template adds:
- Gmail inbox replies in the same thread
- Order status with an identity check that runs in code before the AI (email match or last 4 phone digits). Failed tries are counted per order, so a new chat doesn't reset them; after 3, the customer goes to a human
- Escalation alerts and a conversation log
- A 15-page setup guide
It's a paid template: https://aiacademyar.com/?lang=en#ai-customer-agent-en

## License
MIT. Use it, change it, ship it.
