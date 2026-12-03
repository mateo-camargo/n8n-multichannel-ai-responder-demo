# n8n Multichannel AI Responder (demo)

A **lean multichannel AI responder** built in [n8n](https://n8n.io): one AI agent answers customer questions
arriving over WhatsApp or email, grounded in a Notion knowledge base — no branching complexity, just a clean
intake-to-reply pipeline. This is a **sanitized demo template** (mock credentials, no real data) of the base
pattern behind more advanced variants (see the fallback-enabled version in this author's other repos).

> Public demo — the real system runs private on self-hosted infra. No secrets, no real data in this repo.

## What it does
- **Two intake channels** — WhatsApp (webhook) and Gmail (trigger) — normalized into one shape regardless
  of source.
- **Knowledge lookup** — reads reference data (e.g. tours/FAQ/policies) from a Notion database.
- **AI-generated reply** — an LLM (GPT) drafts an answer grounded in the Notion data.
- **Reply delivery** — sends the AI's answer back over WhatsApp or email.

## Architecture
```
WhatsApp Webhook ─┐
                  ├─▶ Normalize Input ─▶ Get Notion Data ─▶ AI Generate Reply ─▶ Send Reply
Gmail Trigger ─────┘
```
7 nodes: 2 triggers → normalize → Notion read → LLM → reply.

## Stack
n8n · OpenAI (GPT) · Notion · WhatsApp (HTTP API) · Gmail (send + trigger)

> The LLM step is OpenAI-compatible, so any provider can plug in. My production bots run GLM-5.3-flash through Ollama Cloud.

## Run it
1. Import `workflow.json` into your n8n.
2. Set your own credentials in n8n's Credentials manager (this template ships none).
3. Point `databaseId` in "Consultar Notion Tours" at your own Notion database.
4. Connect your WhatsApp send channel (swap the HTTP Request node for your provider) and Gmail account.
5. Activate. Message a question over WhatsApp or email and get an AI reply grounded in your Notion data.

## Notes
- This is the base pattern — no human-in-the-loop fallback or validity gating. For a version that
  auto-escalates to a human when the AI can't answer, see `n8n-ai-agent-human-fallback-demo`.
- Swap the Notion schema, the LLM, or the channels without changing the overall shape.

## License
MIT — use it, fork it, build on it.

— **Mateo Camargo** · AI Automation Engineer · [LinkedIn](https://linkedin.com/in/mateo-camargo) · [site](https://mateo-camargo.com)
