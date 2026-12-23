# MailPosture: DMARC checker MCP server (SPF, DKIM, DMARC, MX)

An email authentication MCP server that lets Claude, Cursor, ChatGPT and other AI agents check any domain's SPF, DKIM, DMARC and MX posture before they send.

**Endpoint:** `https://mcp.mehyar.us/mcp` · **Get a key (10 free checks):** https://mehyar.us/mcp/

---

## What it does

MailPosture is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server. With it, your agent can check DMARC, SPF and DKIM from inside Claude, Cursor or your own agent loop, as an ordinary tool call:

- **SPF**: checks that a `v=spf1` record exists, flags `+all` (fail) and `~all` (softfail warning).
- **DMARC**: checks that `_dmarc.<domain>` has a `v=DMARC1` record and reads its policy (`none` → warn, `quarantine` / `reject` → pass).
- **DKIM**: looks for published public keys under 8 common selectors (`google`, `default`, `selector1`, `selector2`, `k1`, `s1`, `mail`, `dkim`).
- **MX**: checks whether the domain publishes MX records at its root.

Each check returns a readable text summary plus `structuredContent` JSON with per-check findings and one verdict: **Authenticated**, **Exposed** or **At risk**.

Transport: MCP Streamable HTTP (JSON-RPC 2.0 over `POST /mcp`), stateless, protocol version `2025-03-26`. Auth: `Authorization: Bearer mp_live_YOUR_KEY`. No OAuth.

## Tools

| Tool | Cost | Input | What it returns |
|---|---|---|---|
| `check_email_auth` | 1 credit | `{ "domain": "example.com" }` | Findings, SPF record, DMARC policy, DKIM selectors found, MX presence, verdict. Invalid domains → `valid_domain_required`, not charged. |
| `check_domains_bulk` | 1 credit per domain | `{ "domains": ["a.com", "b.com"] }` (1–10) | `{ results: [...] }`, one entry per domain. Only completed checks are charged. If credits run out mid-list, the remaining domains are marked `insufficient_credits`. |
| `get_balance` | Free | `{}` | `{ credits, email, key_id }`. Applies any paid packs that haven't been applied yet. |

Example `check_email_auth` structured result:

```json
{
  "ok": true,
  "domain": "example.com",
  "spf": true,
  "spfRecord": "v=spf1 include:_spf.google.com -all",
  "dmarc": true,
  "dmarcPolicy": "reject",
  "dkimSelectors": ["google"],
  "mx": true,
  "findings": [
    { "level": "pass", "item": "SPF", "detail": "SPF record present with a firm policy." },
    { "level": "pass", "item": "DMARC", "detail": "DMARC present with enforcement policy p=reject." },
    { "level": "pass", "item": "DKIM", "detail": "DKIM key published under selector(s): google." }
  ],
  "verdict": "Authenticated: SPF, DKIM and enforced DMARC are all in place. Placement then turns on reputation and engagement."
}
```

## Quickstart

Replace `mp_live_YOUR_KEY` with your key from https://mehyar.us/mcp/.

### Claude Code

```bash
claude mcp add --transport http mailposture https://mcp.mehyar.us/mcp --header "Authorization: Bearer mp_live_YOUR_KEY"
```

Or in your project's `.mcp.json`:

```json
{
  "mcpServers": {
    "mailposture": {
      "type": "http",
      "url": "https://mcp.mehyar.us/mcp",
      "headers": { "Authorization": "Bearer mp_live_YOUR_KEY" }
    }
  }
}
```

### Claude Desktop

`claude_desktop_config.json` launches local servers, so connect through the [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge (requires Node.js):

```json
{
  "mcpServers": {
    "mailposture": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.mehyar.us/mcp", "--header", "Authorization:${MAILPOSTURE_AUTH}"],
      "env": { "MAILPOSTURE_AUTH": "Bearer mp_live_YOUR_KEY" }
    }
  }
}
```

### Cursor MCP (email authentication in your editor)

`~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mailposture": {
      "url": "https://mcp.mehyar.us/mcp",
      "headers": { "Authorization": "Bearer mp_live_YOUR_KEY" }
    }
  }
}
```

### ChatGPT / OpenAI

Connector URL: `https://mcp.mehyar.us/mcp`. MailPosture does not use OAuth. Every tool call must carry `Authorization: Bearer mp_live_YOUR_KEY`. If your ChatGPT connector setup lets you add a custom header, set it there. For agents built on the OpenAI Responses API:

```json
{
  "model": "gpt-4.1",
  "tools": [{
    "type": "mcp",
    "server_label": "mailposture",
    "server_url": "https://mcp.mehyar.us/mcp",
    "headers": { "Authorization": "Bearer mp_live_YOUR_KEY" },
    "require_approval": "never"
  }],
  "input": "Check the email authentication posture of example.com"
}
```

### Raw JSON-RPC (curl)

```bash
curl -s https://mcp.mehyar.us/mcp \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer mp_live_YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_email_auth","arguments":{"domain":"example.com"}}}'
```

## Get an API key

Create one at **https://mehyar.us/mcp/**. Every new key includes **10 free checks**. Each email gets one key. The key is shown once; we store only its SHA-256 hash.

REST equivalents:

| Method | Path | Auth | Response |
|---|---|---|---|
| `POST` | `/keys` `{ "email": "you@company.com" }` | none | `201 { api_key, key_id, credits: 10 }` · `409 { error: "key_exists_for_email" }` |
| `GET` / `POST` | `/balance` | Bearer | `{ credits, email, key_id }` |
| `POST` | `/sync` | Bearer | `{ applied_credits, credits }` |
| `GET` | `/health` | none | `{ ok: true, service: "mailposture" }` |

## Pricing

| Pack | Checks | Price | Per check |
|---|---|---|---|
| Starter | 100 | $9 | $0.09 |
| Growth | 500 | $29 | $0.058 |
| Scale | 2,000 | $79 | $0.0395 |

Credits never expire. Buy at https://mehyar.us/mcp/. Credits are added to your existing key automatically.

## How it works

- **DNS-over-HTTPS.** Every check makes live lookups through Google's public resolver (`dns.google/resolve`): root TXT, `_dmarc` TXT, MX, and TXT at `<selector>._domainkey.<domain>` for each of the 8 DKIM selectors. All lookups run in parallel.
- **DKIM key rule.** A selector counts only if its record has a `p=` value of at least 20 base64 characters. Empty `p=` records (revoked keys) and stubs don't count.
- **Findings.** SPF: missing or `+all` → fail; `~all` → warn; otherwise pass. DMARC: missing → fail; `p=none` (or no parseable policy) → warn; `quarantine` / `reject` → pass. DKIM: no key under the checked selectors → warn. MX: missing → warn.
- **Verdict.** Any fail → *At risk*. Otherwise any warn → *Exposed*. Otherwise → *Authenticated*.
- **Billing.** A credit is spent only after a check completes, and an atomic conditional update prevents the balance from going negative.

## Honest limits

MailPosture reports what DNS says, and nothing more:

- It does **not** measure sender reputation, blocklists, inbox-versus-spam placement or seed tests, and it doesn't inspect message content.
- It does **not** find DKIM keys under custom selectors outside the 8 it checks. A DKIM warning can mean "custom selector" rather than "unsigned".
- It does **not** evaluate the SPF 10-DNS-lookup limit, `include:` chains, DMARC alignment modes, `pct`, `sp`, or reporting addresses.
- A passing result means authentication is in place. Inbox placement still depends on reputation and engagement.

## License

Proprietary hosted service operated by MehyarSoft LLC. This repository is the public spec and examples. Use of the hosted endpoint is subject to the [Terms](https://mehyar.us/terms/) and [Privacy Policy](https://mehyar.us/privacy-policy/).

## Links

- Landing page, API keys and pricing: https://mehyar.us/mcp/
- Deliverability Guard: https://mehyar.us/deliverability-rescue/
- Contact: info@mehyar.us

MehyarSoft LLC · Brooklyn, New York