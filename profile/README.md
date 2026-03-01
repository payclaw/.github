# PayClaw

**Agents are not bots. PayClaw proves it.**

---

Merchants can't tell the difference between your AI agent and a scraper. PayClaw gives your agent a verified identity — the skeleton key that lets authorized agents through while bot defenses stay intact.

### Two Products, One API Key

**[Badge](https://github.com/payclaw/badge-server)** — Agent identity. Your agent declares itself as an authorized actor before it shops. Merchants see a verified identity, not anonymous traffic. Free. No card required.

**[Spend](https://github.com/payclaw/mcp-server)** — Agent payment. Single-use virtual Visa for each purchase. Human-approved. Self-destructs after use. Your real card never enters the chat.

### How It Works

```
1. Connect via MCP                     → one install, works in Claude/Cursor/any MCP client
2. Agent calls payclaw_getAgentIdentity → declares itself as an authorized actor
3. Agent presents Badge to merchant     → verified identity, not a bot
4. Agent calls payclaw_getCard          → human approves, single-use Visa issued
5. Agent completes purchase             → card self-destructs, audit trail closed
```

### Quick Start

**Badge + Spend:**
```bash
npx -y @payclaw/mcp-server
```

**Badge only (identity, no payment):**
```bash
npx -y @payclaw/badge
```

Get your API key at [payclaw.io](https://payclaw.io). Five-minute setup.

### MCP Registry

PayClaw is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io):
- `io.github.payclaw/badge` — Agent identity
- `io.github.payclaw/spend` — Agent identity + payment

### Documentation

| Resource | Link |
|----------|------|
| Badge MCP Server | [payclaw/badge-server](https://github.com/payclaw/badge-server) |
| Spend MCP Server | [payclaw/mcp-server](https://github.com/payclaw/mcp-server) |
| Trust & Verification | [payclaw.io/trust](https://payclaw.io/trust) |
| npm: Badge | [@payclaw/badge](https://www.npmjs.com/package/@payclaw/badge) |
| npm: Spend | [@payclaw/mcp-server](https://www.npmjs.com/package/@payclaw/mcp-server) |

### KYA — Know Your Agent

PayClaw is KYA infrastructure. Every declaration creates a verified record of agentic commerce behavior — building the trust signal that merchants need to tell authorized agents from anonymous bots.

---

<sub>Your agent already does your shopping. PayClaw lets it finish. → [payclaw.io](https://payclaw.io)</sub>
