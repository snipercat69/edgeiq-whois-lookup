# EdgeIQ WHOIS Lookup

**Free WHOIS lookup tool** — get domain registration info, expiry dates, registrar, nameservers, and DNSSEC status using the modern RDAP protocol. No port 43, no WHOIS socket needed.

![WHOIS Lookup](https://edgeiqlabs.com)

## What it does

Uses the public RDAP (Registration Data Access Protocol) network — the modern replacement for WHOIS — to return structured registration data for any domain. Fast, reliable, no API key required.

## Features

- **Full registration data** — registrar, registrant name, registration/expiry dates
- **DNSSEC status** — signed or unsigned
- **Nameservers** — all registered nameservers
- **Abuse contact** — email/phone for abuse reports
- **RDAP protocol** — no port 43 socket needed, no rate limits
- **Free forever** — no API key, no account required

## Installation

### Quick (curl)

```bash
curl -s -X POST https://edgeiq-whois-lookup.gpalmieri21.workers.dev \
  -H "Content-Type: application/json" \
  -d '{"domain": "google.com"}'
```

### As a Python module

```bash
pip install requests
python3 -c "
import requests, json
r = requests.post('https://edgeiq-whois-lookup.gpalmieri21.workers.dev',
    json={'domain': 'github.com'})
print(json.dumps(r.json(), indent=2))
"
```

## Usage

```bash
# Basic WHOIS lookup
curl -s -X POST https://edgeiq-whois-lookup.gpalmieri21.workers.dev \
  -H "Content-Type: application/json" \
  -d '{"domain": "stripe.com"}'
```

## Response format

```json
{
  "domain": "google.com",
  "found": true,
  "handle": "https://github.com/keyword-subdomains",
  "registrar": "MarkMonitor Inc.",
  "nameServers": ["NS1.GOOGLE.COM", "NS2.GOOGLE.COM"],
  "dates": {
    "registered": "1997-09-15T04:00:00Z",
    "expires": "2028-09-14T04:00:00Z",
    "updated": "2025-11-02T09:34:22Z"
  },
  "dnssec": true,
  "abuseContact": { "email": "abusecomments@google.com" },
  "status": ["client delete prohibited", "server delete prohibited"]
}
```

## API Endpoint

| Method | URL |
|--------|-----|
| POST | `https://edgeiq-whois-lookup.gpalmieri21.workers.dev` |

**Request body:**
```json
{ "domain": "example.com" }
```

## Deploy your own

```bash
npm install -g wrangler
wrangler login
git clone https://github.com/snipercat69/edgeiq-whois-lookup.git
cd edgeiq-whois-lookup
wrangler deploy
```

## License

MIT — free to use, modify, and distribute.

---

Part of [EdgeIQ Labs](https://edgeiqlabs.com) — security intelligence tools for developers and security teams.
