---
name: reconnaissance
description: Domain and web application reconnaissance — subdomain discovery, port scanning, service and endpoint enumeration, API and JS-route mapping, attack-surface analysis. Use when mapping an authorized target's external surface.
---

# Reconnaissance

Map the external surface of a target you are authorized to test.
Work one phase at a time, newest findings feeding the next. No fan-out.

## Phases

1. Subdomain discovery — passive DNS and certificate transparency first.
2. Port scanning — nmap, focused profile by archetype.
3. Service enumeration — versions, banners, protocol hints.
4. Web mapping — directories, endpoints, APIs, JS routes.
5. Surface analysis — categorize and prioritize by risk.

## Tooling in Travail

Run everything from the sandbox shell. It is root, has network, and lasts until the container stops.
No pentest tools are preinstalled. Install what a phase needs, once:

```bash
apt-get update && apt-get install -y nmap ffuf gobuster jq dnsutils curl
# ProjectDiscovery tools via go (or grab release binaries):
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
# amass:
apt-get install -y amass || go install github.com/owasp-amass/amass/v4/...@master
```

The browser tools reach public pages only; they refuse localhost and private IPs.
Use them to eyeball a live site; use the shell for all scanning.

## Subdomain discovery

CT-log enumeration is mandatory on any apex domain, even when hostnames were handed to you — those are seeds, not the surface.

```bash
DOMAIN=example.tld; mkdir -p /workspace/recon/{inventory,analysis,raw}
curl -s "https://crt.sh/?q=%25.${DOMAIN}&output=json" \
  | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u > /workspace/recon/raw/crtsh.txt
subfinder -d ${DOMAIN} -all -silent -o /workspace/recon/raw/subfinder.txt
amass enum -passive -d ${DOMAIN} -o /workspace/recon/raw/amass.txt
cat /workspace/recon/raw/*.txt | grep -E "\.${DOMAIN}$" | sort -u \
  > /workspace/recon/inventory/subdomains.txt
httpx -l /workspace/recon/inventory/subdomains.txt -silent -title -sc -cl \
  -o /workspace/recon/inventory/subdomains-live.txt
```

Passive sources before any active brute force.

## Port and service scanning

```bash
TARGET=192.0.2.10
nmap -Pn --top-ports 1000 -sV -sC -oA /workspace/recon/raw/top1k-${TARGET} ${TARGET}
```

Windows DC archetype (any of 53/88/135/139/389/445 open) — run the focused 13-port scan first, not `-p-`:

```bash
nmap -Pn -sC -sV -p 53,88,135,139,389,445,464,593,636,3268,3269,5985,5986,9389 \
  -oA /workspace/recon/raw/ad-${TARGET} ${TARGET}
```

## Vhost leaks and hidden vhosts

Response headers on the raw IP often leak internal hostnames DNS never shows:

```bash
curl -sI "http://${TARGET}/" | grep -iE 'X-Backend-Server|X-Forwarded-Host|X-Served-By|X-Upstream'
```

A wildcard SAN (`*.domain.tld`) implies hidden vhosts. Brute with a Host header, filtering the default-page size:

```bash
ffuf -u "http://${TARGET}/" -H "Host: FUZZ.${DOMAIN}" \
  -w subdomains.txt -mc all -fs <baseline_size> -o /workspace/recon/raw/vhost.json -of json
```

Fallback when ffuf is absent:

```bash
for sub in admin dev api portal dashboard staging git internal; do
  code=$(curl -s -o /dev/null -w "%{http_code}:%{size_download}" \
    -H "Host: ${sub}.${DOMAIN}" "http://${TARGET}/"); echo "${sub}: ${code}"
done
```

Keep names whose size differs from the default page.

## Web and API mapping

```bash
BASE=https://api.example.tld
ffuf -u "${BASE}/FUZZ" -w wordlist.txt -mc 200,201,204,301,302,401,403,500
for p in /openapi.json /swagger.json /api-docs /graphql /robots.txt /sitemap.xml; do
  echo "$(curl -sk -o /dev/null -w '%{http_code}' ${BASE}${p}) ${p}"; done
curl -sk "${BASE}/" | grep -oE '/[^" ]+\.js' | sort -u   # pull JS, grep for /api/ routes
```

Check self-documenting endpoints and JS routes before brute forcing.

## Evidence

Write every result under `/workspace/recon/`:
`inventory/` — subdomains, ports, endpoints; `analysis/` — attack surface; `raw/` — tool output.
A wordlist that returned nothing is still a recorded data point.

## Rules

- Only recon a target the operator is authorized to test.
- Passive before active; verify a host is live before scanning it deep.
- Save all raw output; re-running scans is expensive.
- Judge responses by size and content hash, not status code alone.
