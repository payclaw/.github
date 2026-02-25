# PayClaw

**Virtual cards for AI agents.** Your agent pays — your real card stays safe.

---

AI agents are learning to shop, book, and order on your behalf. But giving an agent your real credit card? That's a trust problem no one's solved cleanly — until now.

PayClaw issues disposable virtual cards with hard spend limits, merchant restrictions, and real-time approval. Your agent gets a scoped payment instrument. Your real card is never exposed.

### How it works

1. **Fund your PayClaw balance** — add funds from your debit or credit card
2. **Connect your agent via MCP** — one tool call, that's it
3. **Agent declares intent** — what it wants to buy, where, and roughly how much
4. **PayClaw issues a virtual card** — scoped to that purchase, with your limits enforced
5. **Agent completes checkout** — reports back what it bought
6. **You see everything** — full transaction log with intent matching and audit trail

### Why PayClaw?

- 🔒 **Your real card is never exposed** — agents operate on isolated virtual cards
- 🎯 **Intent-based authorization** — agents must declare what they're buying before getting card access
- ⚡ **One MCP tool call** — not 29 API endpoints, just `payclaw_getCard`
- 🛑 **Instant kill switch** — freeze the card in one click if anything looks off
- 📊 **Full audit trail** — every purchase logged with agent attribution and intent verification

### Get Started

```bash
npm install -g @payclaw/mcp-server
```

→ [Quick Start Guide](https://github.com/payclaw/mcp-server) · [Documentation](https://payclaw.io/docs)

---

<sub>Built for developers who give their agents real tasks — and want to stay in control.</sub>
