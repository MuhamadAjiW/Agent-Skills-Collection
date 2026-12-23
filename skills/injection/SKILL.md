---
name: injection
description: Injection testing — SQL, NoSQL, OS command, SSTI, XXE, LDAP/XPath. Use when probing input vectors for injection on an authorized target.
---

# Injection

Test input vectors for injection on a target you are authorized to test. Covers SQL, NoSQL, OS command, SSTI, XXE, and LDAP/XPath.

## Vectors to test

Query and path parameters, form fields, JSON and XML bodies, headers (Host, Referer, User-Agent), and cookies.

## Techniques

- SQL: in-band (UNION, error-based), blind (boolean, time-based), out-of-band.
- NoSQL: operator injection (`$ne`, `$gt`), JavaScript injection, aggregation-pipeline abuse.
- OS command: separators (`;`, `|`, `&&`, backticks, `$()`), blind via timing or DNS callback.
- SSTI: detect the engine with `${7*7}` or `{{7*7}}`, then escape the sandbox toward file read or RCE.
- XXE: external-entity file read, SSRF via an entity, blind XXE through parameter entities and an out-of-band DTD.
- LDAP/XPath: filter manipulation (`*)(uid=*`, `' or '1'='1`), auth bypass, blind char-by-char extraction.

## Workflow

1. Enumerate the vectors above for the request under test.
2. Send one minimal probe per type and read the response for errors, timing, or reflected structure.
3. Confirm with a context-matched payload before escalating.
4. Escalate deliberately: extract data, read a file, or prove command execution.
5. Save a reproducible PoC — the exact request and response — to the findings file.

## Tooling in Travail

- Run everything from the sandbox shell. It is root with network and lasts until the container stops.
- Install what you need and reuse it: `apt-get install -y sqlmap`, or `nuclei`, `ffuf`.
- Send raw requests with `curl`; reach a local target at `host.docker.internal` or on the local network.
- Use the browser tools only for a rendered or JavaScript-driven sink, and only on a public address — they refuse localhost and private IPs.
- There is no Burp. Repeat and mutate requests with `curl` or `sqlmap`, not a proxy UI.

## Evidence

Write each finding to a file under the project (`/workspace`): the vector, the payload, the request, the response, the impact, and a fix. Browser screenshots go to the chat, not to a file.

## Rules

- Only test a target the operator is authorized to test.
- Confirm before you escalate; a reflected probe is a lead, not proof.
- Prefer a read or a benign marker over a destructive payload.
