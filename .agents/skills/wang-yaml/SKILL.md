---
name: wang-yaml
description: "Parse a safe indentation-based YAML subset to flat keys."
---

<!-- wang-library-agent-skill:v1 -->
# wang-yaml

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-yaml`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `95d2bd5123d82a2c076fcec080cf9d104f937aeb` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `yaml = { git = "https://github.com/neko233-com/wang-yaml", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import yaml;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `Get`, `DumpFlat`

- Check parse result, inspect nested dotted keys/scalar conversion and preserve explicit configuration policy.

## Boundaries

- No arbitrary object tags or full YAML conformance; parser alone does not authorize configuration.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Yaml.test.wang`.
- Example from repo root: `wang test tests/Yaml.test.wang --strict -j 1` and `wang test tests/Yaml.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
