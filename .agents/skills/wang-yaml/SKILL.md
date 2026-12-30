---
name: wang-yaml
description: "Parse a safe indentation-based YAML subset to flat keys."
---

<!-- wang-library-agent-skill:v1 -->
# wang-yaml

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-yaml`, manifest version `0.2.0`, entry `src/Yaml.wang`.
- Source revision: `95d2bd5123d82a2c076fcec080cf9d104f937aeb` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Yaml.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `YamlCodec = { git = "https://github.com/neko233-com/wang-yaml", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import YamlCodec;`. Do not silently update an existing lock.

## Choose the API

Bounded YAML **map-only subset** using the compiler's recoverable YamlConfig.try_parse_number_text, not a complete YAML implementation. Parse returns Parsed.Ok/Data/Error, no partial map on failure. Case-sensitive ASCII path segments ([A-Za-z0-9_-], ≤256 chars), nested maps flatten to dotted keys. Literal dotted keys, duplicates, lists, tags/anchors/aliases, ambiguous keys and nested empty maps reject; root must be map or empty document. Numeric lexemes remain exact strings; quoted strings preserve decoded values, true/false/null normalize to canonical text. Limits 1MiB UTF-8 input, 8192 scalars per line, depth32, 4096 parser items. DumpChecked(data,maximumBytes) returns typed Ok/Text/Error, reconstructs nested map from dotted paths with safe quoted scalar output and rejects conflicting parent/child paths, invalid keys and limits; 1MiB output hard cap, 4096 map items. DumpFlat convenience returns empty when invalid or valid empty. No config execution.

## Boundaries

- Check Ok/Error and never consume a refused result.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Yaml.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Yaml.test.wang --strict -j 1` and `CWANG=0 wang test tests/Yaml.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual version0.2 source SHA256 c13982be50f608b3287aae4840e8d358d37515449013407fb176e3e460e9952c, strict19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 CWANG=0 root/test and 4/4 VM, earlier source revision historical.
