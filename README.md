# wang-yaml

English | [简体中文](README-CN.md)

Bounded YAML **map-only subset** using the compiler's recoverable YamlConfig.try_parse_number_text, not a complete YAML implementation. Parse returns Parsed.Ok/Data/Error, no partial map on failure. Case-sensitive ASCII path segments ([A-Za-z0-9_-], ≤256 chars), nested maps flatten to dotted keys. Literal dotted keys, duplicates, lists, tags/anchors/aliases, ambiguous keys and nested empty maps reject; root must be map or empty document. Numeric lexemes remain exact strings; quoted strings preserve decoded values, true/false/null normalize to canonical text. Limits 1MiB UTF-8 input, 8192 scalars per line, depth32, 4096 parser items. DumpChecked(data,maximumBytes) returns typed Ok/Text/Error, reconstructs nested map from dotted paths with safe quoted scalar output and rejects conflicting parent/child paths, invalid keys and limits; 1MiB output hard cap, 4096 map items. DumpFlat convenience returns empty when invalid or valid empty. No config execution.

Use consumer alias `YamlCodec` and `import YamlCodec;` (distribution ID unchanged). Main version 0.2.0 corrects legacy invalid input behavior; prior tags unchanged. Actual CWANG=0 strict compiler 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 root/test ownership strict and primary VM4/4, no new native/platform claim.
