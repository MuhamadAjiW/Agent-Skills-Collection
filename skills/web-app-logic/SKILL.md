---
name: web-app-logic
description: Web application logic testing — business logic flaws, race conditions, broken access control and IDOR, web cache poisoning and deception, information disclosure. Use when probing an authorized web app for logic and authorization bugs that scanners miss.
---

# Web App Logic

Test a web app for logic, authorization and caching flaws on a target you are authorized to test.
These are application-specific bugs no scanner finds: map the rules, then break the assumptions.

## Classes and detection

- **Business logic.** The server trusts a client-supplied value.
  - Price/quantity: resend the order with `price=0`, `price=-1`, `price=0.01`, or a huge `quantity`. Flaw if the total reflects it.
  - Workflow bypass: skip a step — call the final endpoint without the prior one. Flaw if it completes.
  - Coupon/feature abuse: stack codes, reapply a one-time code, flip a `role`/`isAdmin` field in the body (mass assignment).

- **Race conditions (TOCTOU).** A check-then-use gap, non-atomic. Targets: one-time coupons, gift cards, balance spend, quotas, registration.
  - Baseline first: send twice in sequence, record status, body length, timing.
  - Then fire concurrent identical requests (below). Flaw if more succeed in parallel than in sequence — double-spend, coupon reused N times, limit overrun.

- **Broken access control / IDOR.** Authorization missing or only "is authenticated", not "owns this".
  - Authenticate as a low-privilege user. Swap an identifier in the URL, query, or body (`/order/1001` → `/order/1002`, `{"id":123}` → `124`).
  - Horizontal: read/act on a peer's object. Vertical: hit an admin route as a normal user.
  - Enumerate IDs near your own; decode opaque ones first (`base64 -d`, hex) — an encoded integer is not a secret.
  - Forced browsing: request admin/API paths not linked in the UI.
  - Flaw if you get `200` with another user's data instead of `403`/`404`. Compare body size, not just status — some return `200` empty for invalid IDs.

- **Web cache poisoning/deception.**
  - Deception: append a static suffix to a private page, `GET /my-account/x.js`. Flaw if the origin returns account data AND it caches (`X-Cache: miss` then `hit`); a second fetch of the same URL serves the victim's data.
  - Poisoning: add an unkeyed header/param (`X-Forwarded-Host`, extra query) and see if it is reflected in a cached response others receive.

- **Information disclosure.** Force an exception: send a string where a number is expected, `id=-1`, `id='`, a bad method (`TRACE`, `OPTIONS`). Read stack traces, framework/version, file paths, internal IPs. Check debug endpoints, `.git/`, backups, source maps, and verbose headers (`X-Powered-By`).

## Race conditions in Travail

There is no single-packet-attack proxy UI. Fire concurrent requests from the sandbox shell.

```bash
# N parallel copies of the same request, collect status codes
seq 20 | xargs -P20 -I{} curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST "$URL" -H "Cookie: session=$SESSION" -d "coupon=PROMO20"
```

Or a backgrounded loop, then `wait`:

```bash
for i in $(seq 1 20); do
  curl -s -X POST "$URL" -H "Cookie: session=$SESSION" -d "$DATA" \
    -o "/workspace/race_$i.txt" -w "%{http_code}\n" & done; wait
```

More successes than the sequential baseline (e.g. 3× `200` where 1 is expected) is the signal.
Retry ~10 times; over half succeeding means it is exploitable, not noise.
If one cookie serializes (session locking), provision several sessions and spread requests across them.

## Workflow

1. Map the workflows, state transitions and trust boundaries.
2. Enumerate state-dependent and limit-enforcing operations.
3. For each: establish the sequential baseline, then test the edge case or parallel volley.
4. Verify access control from a low-privilege account across every object and route.
5. Reproduce, then record impact with a concrete PoC.

## Tooling in Travail

- Run everything from the sandbox shell. It is root with network and lasts until the container stops.
- `curl` is the workhorse; install `jq`, `ffuf`, `python3` if a probe needs them.
- For a local target use bash/curl against `host.docker.internal` or the local IP — the browser tools refuse localhost and private IPs.
- Use the browser tools only for public pages (JS bundles, source maps, reconnaissance).
- Send untrusted values with `curl --form-string`, not `-F`.

## Evidence

Write each finding to a file under the project (/workspace): the request, the response, the baseline it deviates from, and the reproduction steps.

## Rules

- Only test a target the operator is authorized to test.
