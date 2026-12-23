---
name: essential-tools
description: Shared methodology and reporting for authorized security testing — the phases, the start-of-engagement tool check, and the finding and report format. Load first on any web, API, or binary assessment the operator is authorized to run.
---

# Essential Tools

The shared method and reporting standard for every assessment. Load this first, then the skill for the vulnerability class you are testing.

## Method

Work the phases in order. Finish one before the next.

1. Recon — map the target's surface: hosts, subdomains, endpoints, ports, TLS, exposed files.
2. Map — catalog every input vector: parameters, headers, cookies, forms, uploads, APIs.
3. Test by class — probe each vector for one vulnerability class at a time.
4. Exploit — confirm a finding with a reproducible proof of concept. No PoC, no finding.
5. Report — write each finding to `/workspace` in the format below.

Two rules hold across every phase:

- Passive before active. Observe and read before you send a payload that changes state.
- Real tools before hand-rolled HTTP. Reach for the installed scanner or client before a curl loop you wrote; record a gap, never paper over it.

## Tool check at start

Before you call recon complete, check the tools from the sandbox shell:

```
command -v nmap httpx nuclei sslscan subfinder ffuf sqlmap nikto
```

Install any that are missing — the shell is root with network: `apt-get install -y <pkg>`, `pip install <pkg>`, or `go install`.
If a whole tool class cannot be installed, write it into the report as an explicit limitation. Never declare a phase complete having skipped a class in silence.

## Tooling in Travail

- Sandbox shell — root, network, persists until the container stops. Run every tool and raw request here. `curl` for raw HTTP; install anything else you need.
- Browser tools — for rendered checks on a live page: how it loads, runs script, and behaves. Public addresses only; they refuse localhost and private IPs.
- Files — read, write, edit, grep, find, ls over `/workspace`, `/harness`, `/skills`, `/plugins`. Keep notes, output, findings, and the report under `/workspace`.

## Finding format

One Markdown file per finding under `/workspace/findings/`. Each carries:

- Title — the vulnerability in one line.
- Severity — Critical / High / Medium / Low / Info (scale below).
- CWE — the identifier, e.g. CWE-89.
- Affected — the endpoint, parameter, or file and line.
- PoC — the exact request or steps to reproduce, runnable as written.
- Impact — what an attacker gains.
- Remediation — the concrete fix.

Severity scale:

- Critical — remote code execution, full auth bypass, mass data exposure.
- High — significant data exposure or privilege escalation.
- Medium — needs a precondition or yields limited access.
- Low — minor leak or hardening gap.
- Info — observation, no direct security impact.

## Report

Collect the findings into `/workspace/report.md`: scope, method, each finding highest severity first, and the limitations from the tool check. Markdown only — no PDF, no branded template.

Before delivery, check:

- Every finding has a PoC that reproduces.
- Severity matches the scale.
- Each affected endpoint or file is named exactly.
- Missing tool classes are listed as limitations.
- Every target touched was in authorized scope.

## Rules

- Only test a target the operator is authorized to test.
- One operator, one model, no parallel work. Drive each phase yourself in sequence.
