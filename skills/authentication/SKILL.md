---
name: authentication
description: Authentication testing — auth bypass, JWT attacks, OAuth flaws, password attacks, 2FA/OTP bypass, session management. Use when probing login, tokens, or session handling on an authorized target.
---

# Authentication

Test login, tokens, 2FA and sessions on a target you are authorized to test.

## Recon

- Find auth endpoints: `/login`, `/signin`, `/auth`, `/oauth`, `/sso`, `/api/auth`.
- Pull OAuth/OIDC discovery: `curl https://target/.well-known/openid-configuration | jq`.
- Note the method: form login, OAuth/SSO redirect, API key, JWT bearer, or MFA step.

## Auth bypass

- Default creds: `admin:admin`, `admin:password`, vendor defaults.
- Forced browse: skip the gated step, request `/dashboard` with the post-password cookie.
- Response tamper: flip `success:false`→`true` or `2fa_required:true`→`false` in the reply.
- Username enum: compare error text, body length, and timing (send a 100-char password).

## JWT

- Decode: `echo <token> | cut -d. -f2 | base64 -d 2>/dev/null | jq`.
- `alg:none` — rebuild header `{"alg":"none"}`, keep payload, end with a trailing dot. Try `None`, `nOnE`, `[ "none" ]` variants.
- Weak secret — crack HMAC offline (see Tooling), then forge with the found secret.
- Algorithm confusion — if RS256 and a public key sits at `/.well-known/jwks.json`, sign HS256 using the PEM as the secret.
- `kid` abuse — point it at `../../../../dev/null` and sign with a null byte, or try SQLi/path values if `kid` is reflected.
- `jku`/`jwk` — if the header URL or embedded key is trusted, serve your own key and forge.
- Claim tampering — once forgery works, set `sub`,`role`,`is_admin`,`permissions`,`exp:9999999999`.

## OAuth

- `redirect_uri` — try `https://attacker.com`, `https://target.com.attacker.com`, `https://target.com@attacker.com`, `//attacker.com`, path traversal, and param pollution (two `redirect_uri`).
- `state` — replay the callback with any state; a 200 means CSRF-grade missing validation.
- PKCE — send the token request with no `code_verifier`; a 200 means PKCE not enforced.
- Implicit leak — `response_type=token` lands tokens in the URL fragment.
- Code reuse — submit the same `code` twice; a second 200 means it is not single-use.

## Password attacks

- Reset tokens — request several, look for sequential, time-based, or low-entropy tokens.
- Host-header poisoning — `curl -H "Host: attacker.com" .../reset -d email=victim@target` and check where the link points.
- Token edge cases — `token=`, `token=null`, `token[]=ABC`.
- Spraying/stuffing — one or two common passwords across accounts you are authorized to test; throttle and stop at lockout. Never mass-brute real accounts.
- Rate-limit checks — note whether `X-Forwarded-For` or a batched request resets the counter; report it, do not weaponize it.

## 2FA / OTP

- Forced browse past the OTP page to the authenticated route.
- OTP param tamper: empty, null, array.
- Code reuse: replay a spent OTP.
- Brute a short OTP only on an authorized test account, throttled, and only to prove the missing limit.

## Session management

- Fixation — check if the session id is reissued after login.
- Weak tokens — decode the cookie (`base64 -d`), look for guessable or editable fields.
- Invalidation — confirm logout and password change kill existing sessions.
- Flags — verify `Secure`, `HttpOnly`, `SameSite`.

## Tooling in Travail

- Run everything from the sandbox shell. It is root with network and lasts until the container stops.
- The browser tools refuse localhost and private IPs; for a local target use `curl` from the shell.
- Install a cracker when needed: `apt-get install -y hashcat` (JWT HS256 = mode 16500) or `pip install jwt_tool`. Forge with `python3` + `pyjwt`/`jwcrypto`.
- Keep OTP and password attempts low-rate and on authorized accounts only.

## Evidence

Write each finding to a file under the project (/workspace): the request, the forged token or payload, and the response that proves it.

## Rules

- Only test a target the operator is authorized to test.
