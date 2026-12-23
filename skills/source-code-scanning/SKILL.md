---
name: source-code-scanning
description: Security audit and SAST of source at /workspace — scan for OWASP Top 10 and CWE Top 25 bugs, CVEs in dependencies, hardcoded secrets, malicious code, and insecure patterns. Use when asked to audit, scan, review code security, check dependencies for CVEs, find vulnerabilities, or given a repo path or source code.
---

# Source Code Security Review

Audit the code at `/workspace` you are authorized to review.
Read and grep it in place; drive every step yourself in this one chat.

## Workflow

1. Enumerate — languages, frameworks, package managers.
2. SAST — run the scanner for each stack present.
3. Dependency CVEs — scan manifests and lockfiles.
4. Secrets — detect hardcoded credentials and keys.
5. Manual review — trace user input to high-risk sinks.
6. Malicious code — check for backdoors and obfuscation.
7. Report — one file per finding under `/workspace`.

## 1. Enumerate

```bash
cd /workspace
ls **/*.{py,js,ts,java,go,rb,php,cs,rs} 2>/dev/null
find . -name package.json -o -name requirements.txt -o -name go.mod \
  -o -name pom.xml -o -name Gemfile -o -name composer.json -o -name Cargo.toml
```

Note entry points (`main`, `index.*`, `app.*`, `server.*`) and config (`.env*`, `*.yaml`).

## 2. SAST (install what the stack needs)

The sandbox shell is root with network; installs last the session.

- Any language: `pip install semgrep && semgrep --config=auto --json -o /workspace/semgrep.json .`
- Python: `pip install bandit && bandit -r . -f json -o /workspace/bandit.json`
- JS/TS: `pip install njsscan && njsscan --json -o /workspace/njsscan.json .`
- Go: `go install github.com/securego/gosec/v2/cmd/gosec@latest && gosec -fmt json -out /workspace/gosec.json ./...`

## 3. Dependency CVEs

- npm/yarn/pnpm: `npm audit --json > /workspace/npm-audit.json`
- Python: `pip install pip-audit && pip-audit -r requirements.txt --format json`
- Go: `go install golang.org/x/vuln/cmd/govulncheck@latest && govulncheck ./...`
- Any ecosystem (fallback): `trivy fs --severity HIGH,CRITICAL .` or `grype dir:.`

Install trivy/grype from their release scripts if absent.

## 4. Secrets

```bash
trufflehog filesystem /workspace --only-verified --json
gitleaks detect --source /workspace --report-format json --report-path /workspace/gitleaks.json
```

Manual high-signal grep:

```bash
grep -rnE "(password|secret|api_key|token)\s*=\s*['\"][^'\"]+['\"]" /workspace
grep -rnE "AKIA[0-9A-Z]{16}|BEGIN (RSA|EC) PRIVATE KEY|sk-|ghp_|xoxb-" /workspace
```

Skip placeholders (`your_password_here`, `REPLACE_ME`) and env reads (`os.getenv`, `process.env`).

## 5. Manual review — trace sources to sinks

Sources: `req.query`, `req.body`, `request.params`, headers, cookies, `argv`, `getenv`.
Grep each sink and confirm user input reaches it unsanitized.

- Command exec: `exec`, `system`, `popen`, `subprocess`, `os.system`, `shell_exec`, `Runtime.exec`
- Eval / template: `eval`, `render_template_string`, `Function(`
- SQL: string-concatenated `query`/`execute`; `ORDER BY ${col}` is a blind-SQLi sink parametrized binders miss
- Deserialize: `pickle.loads`, `yaml.load`, `unserialize`, `ObjectInputStream`, `BinaryFormatter.Deserialize`
- Path from user: `open`, `readFile`, `sendFile`, `Path(user_input)` — look for `../`
- Weak crypto: `md5`, `sha1`, `DES`, `AES.MODE_ECB`, `random.random` for tokens, hardcoded keys
- SSRF: `requests.get(url)`, `fetch(url)` on user-supplied URLs
- HTML sink: `innerHTML`, `document.write`, `dangerouslySetInnerHTML`

Also check: missing authorization before an action, JWT decoded with `verify_signature: False`, token compared with `==` instead of constant-time.

## 6. Malicious code

```bash
grep -rnE "eval\s*\(atob|exec\s*\(\s*(compile|__import__|base64)" /workspace
grep -rn "String.fromCharCode" /workspace --include=*.js
grep -rnE '"[A-Za-z0-9+/]{100,}=*"' /workspace        # long base64 blobs
```

Inspect npm lifecycle scripts for network calls: `jq '.scripts' package.json`.
Flag typosquatted dep names, env vars posted to external URLs, reverse-shell patterns (`/dev/tcp`, `nc -e`).

## Severity

| Severity | CVSS | Examples |
|---|---|---|
| Critical | 9.0+ | RCE, SQLi with exfil, auth bypass, insecure deserialization |
| High | 7.0–8.9 | Stored XSS, SSRF, hardcoded production secret |
| Medium | 4.0–6.9 | Reflected XSS, info disclosure, IDOR |
| Low | 0.1–3.9 | Missing headers, verbose errors |

## Report

Write to `/workspace`, one file per finding:

```
findings/<severity>-<vuln-type>-<file>-<line>.md
```

Each finding: CWE or CVE id · `file:line` · severity · proof of concept · remediation.
Write a `findings/summary.md` listing every finding, worst first.

## Rules

- Only review code the operator is authorized to review.
- Never execute untrusted target code during the review.
- Verify each CVE against the version actually pinned in the lockfile, not the manifest range.
- Treat a finding as unconfirmed until you trace the path by hand.
