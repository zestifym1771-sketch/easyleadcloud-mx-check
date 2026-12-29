# easyleadcloud-mx-check

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zestifym1771-sketch-easyleadcloud-mx-check-7a661754/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zestifym1771-sketch-easyleadcloud-mx-check-7a661754)

Zero-dependency CLI & MCP server that checks live **DNS MX, SPF, and DMARC** records before you send outbound emails — helping prevent hard bounces and protect domain reputation.

Prefer a browser UI with zero install? Use the free **[EasyLeadCloud MX Email Checker](https://easyleadcloud.com/tools/mx-email-checker)**.

## Quick Start (Node / npx — zero dependencies)

```bash
# Check one domain or email address
npx -y github:zestifym1771-sketch/easyleadcloud-mx-check easyleadcloud.com

# Structured JSON output
npx -y github:zestifym1771-sketch/easyleadcloud-mx-check hello@example.com --json

# Check a list from a file
npx -y github:zestifym1771-sketch/easyleadcloud-mx-check --file domains.txt
```

## Quick Start (Python / pip — zero dependencies)

```bash
pip install git+https://github.com/zestifym1771-sketch/easyleadcloud-mx-check.git
elc-mx-check easyleadcloud.com --json
```

Uses DNS-over-HTTPS (`dns.google` with `cloudflare-dns.com` fallback), so it runs cleanly even on networks that block port 53.

## MCP Server Setup (Claude Desktop, Cursor, Windsurf)

Add this to your MCP client config:

```json
{
  "mcpServers": {
    "easyleadcloud-mx-check": {
      "command": "npx",
      "args": ["-y", "--package=github:zestifym1771-sketch/easyleadcloud-mx-check", "easyleadcloud-mx-mcp"]
    }
  }
}
```

### Exposed Tools
- `check_mx_domain` — Check MX, SPF, and DMARC records for one domain or email address.
- `check_mx_batch` — Check up to 50 domains or emails in parallel.

## Sample Output

```json
{
  "input": "gmail.com",
  "domain": "gmail.com",
  "valid_domain": true,
  "mx_valid": true,
  "mx_records": [
    { "priority": 5, "exchange": "gmail-smtp-in.l.google.com" }
  ],
  "has_spf": true,
  "has_dmarc": true,
  "deliverability_hint": "ready_mx_spf_dmarc",
  "web_checker": "https://easyleadcloud.com/tools/mx-email-checker"
}
```

## About EasyLeadCloud

Built by [EasyLeadCloud](https://easyleadcloud.com/) — self-serve B2B business data across 244 countries with free [MX email verification](https://easyleadcloud.com/tools/mx-email-checker), [USDOT carrier lookup](https://easyleadcloud.com/lookup), and pay-as-you-go credit packs.

## License

MIT
