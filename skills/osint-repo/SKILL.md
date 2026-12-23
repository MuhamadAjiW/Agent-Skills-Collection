---
name: osint-repo
description: Repository and code exposure recon — public and leaked repos, hardcoded secrets and API keys, git history, CI and config leakage. Use when probing an authorized target's code for exposed credentials and infrastructure.
---

# OSINT: repositories

Find secrets and infrastructure exposed in a target's code and git history.
Covers public and leaked repos, hardcoded keys, deleted-but-still-present secrets, and CI or config leakage.
Secrets removed in a later commit stay in history until the repo is rewritten, and stay valid until rotated.

## What to look for

- Hardcoded API keys, tokens, passwords, and private keys in current code and in history.
- Connection strings: database URLs, `mongodb+srv`, `redis://`, `jdbc:`.
- Internal hostnames, RFC1918 IPs, service names, and environment names.
- CI and config leakage: Actions, GitLab CI, Jenkinsfile, Dockerfile, compose, Terraform.

## Discovery

Install `gh` and authenticate it, then enumerate the org's repos:

```bash
gh repo list <org> --limit 200 --json name,description,updatedAt,primaryLanguage
gh search code 'org:<org> filename:.env'
```

Try org name variants: `company`, `company-eng`, `company-dev`, product and codenames.
Search engines with no clone needed: grep.app, sourcegraph.com, `gitlab.com/<org>`, `bitbucket.org/<org>`.

High-value code-search dorks:

```
org:<org> "AWS_SECRET_ACCESS_KEY"
org:<org> "private_key" extension:pem
org:<org> "BEGIN RSA PRIVATE KEY"
org:<org> "password" filename:.env
org:<org> "DATABASE_URL"
org:<org> "STRIPE_SECRET" OR "SENDGRID_API_KEY" OR "SLACK_WEBHOOK"
```

## Secret scanning

Scan each repo and its full history. Use `--only-verified` to cut noise, then re-run without it for a full pass.

```bash
trufflehog git https://github.com/<org>/<repo> --json > /workspace/trufflehog-<repo>.json
trufflehog github --org=<org> --json > /workspace/trufflehog-org.json
gitleaks detect --source /workspace/<repo> --report-format json --report-path /workspace/gitleaks-<repo>.json
```

After cloning, grep history for credentials that were removed but likely not rotated:

```bash
git clone https://github.com/<org>/<repo> /workspace/<repo>
git -C /workspace/<repo> log --all --full-history -p -- '*.env' '*.cfg' '.htpasswd' 'docker-compose*' | grep -iE 'pass|secret|key|token'
```

Devs regress redacted secrets in older commits, so `git log -p` on auth-related files is high yield.

## Code intelligence

From a clone, extract infrastructure and auth literals:

```bash
grep -rE '(https?://[a-z0-9.-]+\.(internal|corp|local|dev|staging))' /workspace/<repo>
grep -rE '\b(10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.)' /workspace/<repo>
grep -rEi '(authorization|bearer|api_key|secret|password)\s*[=:]\s*["'\''][^"'\'']{8,}' /workspace/<repo>
```

Review CI and infra files: `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Jenkinsfile`, `Dockerfile`, `docker-compose.yml`, `*.tf`.
Read dependency manifests (`package.json`, `requirements.txt`, `pom.xml`) for version-specific CVE candidates.

## Tooling in Travail

- Run everything from the sandbox shell. It is root, has network, and lasts until the container stops.
- Install what you need once and reuse it: `pip install trufflehog gitleaks`, `apt-get install -y gh git`, or fetch release binaries.
- The browser tools reach only public addresses, so use them for public search pages, not for localhost or internal hosts.

## Severity

- CRITICAL: verified active cloud key, DB connection string with credentials, private SSH or TLS key.
- HIGH: API key for a payment or auth provider.
- MEDIUM: internal hostname or IP with a service version; hardcoded staging credentials.
- LOW: tech stack and dependency versions; internal endpoint paths.

## Evidence

Write each finding to a file under /workspace: the repo, file and commit, the detector, whether it verified, the secret type (never the raw value in a shared report), the impact, and the fix.

## Rules

- Only test a target the operator is authorized to test.
