---
name: api-security
description: API security testing — REST (BOLA/IDOR, BFLA, mass assignment, excessive data exposure, rate-limit bypass), GraphQL (introspection, batching, deep-query DoS, field authz), WebSocket (origin, upgrade auth, message tampering). Use when probing an authorized API for access-control and injection flaws.
---

# API Security

Test an API for security flaws across REST, GraphQL and WebSocket.
Only test a target the operator is authorized to test.

## Recon first

- Load the contract before sending payloads. An OpenAPI/Swagger JSON or a GraphQL introspection result enumerates every endpoint and operation; exercise them with curl.
- Map auth: where the token or cookie rides, and which roles exist. Get two sessions (low-priv and high-priv) so cross-role tests are possible.
- Save the contract and both sessions' headers under /workspace, then work from them.

## REST

- BOLA/IDOR: fetch an object by id as user A, then replay the same request with user B's token. A 200 with A's data is the finding. Enumerate sequential or guessable ids.
- BFLA: call an admin or privileged operation (OPTIONS reveals hidden PATCH/PUT/DELETE) with a low-priv token. Success is the finding.
- Mass assignment: diff GET response fields against the POST/PATCH body, then inject privileged fields the UI never sends. Try every casing: `is_admin`, `isAdmin`, `IsAdmin`, `admin`, `role`, `verified`. Confirm on the next GET — a 200 can hide the change.
- Excessive data exposure: read full responses for fields the client never renders (password hashes, tokens, internal ids, other users' PII).
- Rate-limit bypass: if throttled, retry varying `X-Forwarded-For`, casing, trailing slash, API version prefix, or a second content-type the server also accepts.

## GraphQL

- Introspection: `curl -sX POST https://TARGET/graphql -H 'Content-Type: application/json' -d '{"query":"query{__schema{queryType{name} types{name fields{name}}}}"}'`. If filtered, retry with whitespace/newline tricks (`__schema%0a{`) and inline fragments.
- Field-level authz: call a sensitive field or mutation with a low-priv token; the schema lists what exists, so probe each.
- Batching abuse: send many aliased copies in one request to bypass per-request rate limits: `{a:login(...){ok} b:login(...){ok} c:...}`. "Too many operations" means an operation-level limit caught it.
- Deep/nested query DoS: if the schema has cycles and no depth limit, nest a cyclic relation many levels and watch latency climb. Keep depth modest on a shared target — prove the cost, do not exhaust it.

## WebSocket

- Discovery: find the upgrade path (`/ws`, `/socket.io`, `/realtime`), note how the handshake carries auth.
- Upgrade auth: open the socket with no cookie/token. A connection that stays open and serves data is broken auth.
- Origin check (CSWSH): repeat the handshake with a foreign `Origin` header. If cookie-only auth and no CSRF token on the handshake, a cross-site page can hijack it. `SameSite=Lax/Strict` cookies blunt this; `None` does not.
- Message tampering: after connecting, send frames with another user's id, wildcards (`*`, `null`) or classic injection payloads (SQLi, XSS, command) — same payloads as REST, different transport. Wildcards on dashboards/notifications often return rows ownership should hide.

## Tooling in Travail

- Run everything from the sandbox shell. It is root, has network (internet, local, host.docker.internal) and persists until the container stops; install what you need (`curl`, `jq`, `wscat`, `websocat`, python `websockets`).
- For a local or private-IP target use bash/curl — the browser tools refuse localhost and private addresses.
- For a public API you may drive the live client with the browser tools to capture real requests, then replay and mutate them with curl.
- Send one request a time; there is no fan-out. Pick one channel (curl, or a short python script) and keep it consistent for reproducibility.

## Evidence

Write each finding to a file under the project (/workspace): the request, the response, the roles involved, and why it is a flaw.

## Rules

- Only test a target the operator is authorized to test.
- Do not run a destructive or exhausting load against a shared target; prove the flaw, do not weaponize it.
