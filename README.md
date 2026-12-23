# Agent Skills Collection

A curated Pi plugin of agent skills for authorized security testing, shaped for Travail's agent runtime.

Each skill lives under `skills/<name>/SKILL.md`. Install the repo as a plugin and Pi loads every skill in it.

Skills are self-contained: they carry their own method and payloads, and reference no other skill or external file. They assume the operator is authorized to test the target.

Adapted from the Transilience AI community tools (MIT) and rewritten for a single local model, the sandbox shell, and the public-only browser.
