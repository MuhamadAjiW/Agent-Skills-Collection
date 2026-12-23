---
name: patt-fetcher
description: Fetch attack payloads from PayloadsAllTheThings on demand. Use when another skill needs live payloads for a specific vulnerability class on an authorized target.
---

# PATT Fetcher

Fetch payloads for one vulnerability class from the PayloadsAllTheThings project, on demand, when another skill is probing an authorized target and needs more than its built-in payloads.

## Method

Run from the sandbox shell. The sandbox is root with network, so it can reach the files directly.

- **One file:** fetch it with curl and save it under `/workspace` for reuse this session.

  ```bash
  curl -fsSL \
    "https://raw.githubusercontent.com/swisskyrepo/PayloadsAllTheThings/master/SQL%20Injection/README.md" \
    -o /workspace/patt-sqli.md
  ```

  The URL is `.../master/<Topic>/README.md`. Spaces in the topic become `%20`.

- **Several files from one topic:** shallow clone instead, then read what you need.

  ```bash
  git clone --depth 1 https://github.com/swisskyrepo/PayloadsAllTheThings \
    /workspace/patt
  ```

## Topic directories

Common `<Topic>` names (exact, with spaces):

- `SQL Injection`
- `XSS Injection`
- `Command Injection`
- `Server Side Template Injection`
- `XXE Injection`
- `Upload Insecure Files`
- `Server Side Request Forgery`

Each holds a `README.md` with the payloads, plus supporting files.

## Rule

Use fetched payloads only against a target you are authorized to test.
