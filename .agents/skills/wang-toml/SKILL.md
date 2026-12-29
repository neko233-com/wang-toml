---
name: wang-toml
description: "Parse Wang TOML subset with literal and typed value access."
---

<!-- wang-library-agent-skill:v1 -->
# wang-toml

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-toml`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `6938025d8606cece75e6fbceb8c311f095decf92` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `toml = { git = "https://github.com/neko233-com/wang-toml", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import toml;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `Get`, `GetInt`, `GetBool`, `Has`, `Keys`

- Check Toml.Ok/Error, distinguish raw value text from typed getters and dotted key lookup.

## Boundaries

- Subset parser, not full TOML conformance or arbitrary config execution.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Toml.test.wang`.
- Example from repo root: `wang test tests/Toml.test.wang --strict -j 1` and `wang test tests/Toml.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
