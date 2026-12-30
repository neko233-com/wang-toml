---
name: wang-toml
description: "Parse Wang TOML subset with literal and typed value access."
---

<!-- wang-library-agent-skill:v1 -->
# wang-toml

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-toml`, manifest version `0.2.0`, entry `src/Toml.wang`.
- Source revision: `6938025d8606cece75e6fbceb8c311f095decf92` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Toml.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Toml = { git = "https://github.com/neko233-com/wang-toml", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Toml;`. Do not silently update an existing lock.

## Choose the API

Bounded strict TOML **subset**, not a full TOML implementation. `Parse(text)->Toml` returns Ok/Error/Entries; failure returns no partial keys, with a line number. Case-sensitive bare ASCII/dotted keys, tables, comments, single-line basic/literal strings (standard simple escapes and valid Unicode escapes), signed decimal int64, booleans, validated single-line arrays and inline tables exposed as original trimmed raw text. Duplicate/conflicting paths, repeated tables, malformed strings/containers, unsupported scalars and invalid line controls refuse. Quoted keys, floats, datetime, radices/underscores, multiline values and array-of-tables are intentionally unsupported. Limits: 1 MiB UTF-8, 8192 lines, 8192 Unicode scalars/line, 4096 entries, 32 key segments, 256 chars/segment, 256 items/container, nesting depth 16. `Get/Has/Keys`, `GetInt` checks decimal int64 syntax/range (fallback on absent or malformed, including quoted values), `GetBool` exact true/false. No general TOML serialization or config execution.

## Boundaries

- Always inspect Ok/Error, never use partial or invalid documents.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Toml.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Toml.test.wang --strict -j 1` and `CWANG=0 wang test tests/Toml.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual version0.2 source SHA256 afd7c0b04f4a32797fbc7150214fea209c22fe8544af98aaed9b48601b9ea3d3, exact compiler19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 strict root/test and primary VM4/4. Earlier source revision historical.
