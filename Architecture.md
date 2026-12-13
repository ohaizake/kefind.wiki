# Architecture

Pure ESM (`Node.js >=20.0.0`), zero build step, single runtime dependency (`minisearch`).

## Module Map

| File | Responsibility |
| --- | --- |
| `bin/kefind.js` | Thin CLI entry point |
| `src/index.js` | Public ESM API exports |
| `src/constants.js` | Shared defaults and `SCHEMA_VERSION` |
| `src/config.js` | `kefind.json` loader and `search_dir` resolution |
| `src/formatters.js` | `formatText`, `formatJson`, `formatLlm` |
| `src/cli/args.js` | `node:util` `parseArgs` wrapper and validation |
| `src/cli/run.js` | Injectable CLI runner (`stdout`, `stderr`, `cwd`) |
| `src/core/files.js` | Directory walk, ignore matching, SHA-256 signature |
| `src/core/markdown.js` | Frontmatter (+ `contentLineOffset`), metadata, NFD normalization |
| `src/core/snippet.js` | Structured snippet lines using true 1-based file line numbers |
| `src/core/indexer.js` | `.kefind/index.json` + `meta.json` build/load/recovery |
| `src/core/search.js` | Query execution, `AND`/`OR`, phrase filter, score normalization |

## Cache Invalidation

`meta.json` stores `schemaVersion` (`4` in `v1.0.0`) and a SHA-256 hash over:
- Normalized `extensions` and `ignore` arrays
- Sorted `relativePath`, `size`, and `mtimeMs` for every indexed file

Any file edit, rename, deletion, or config filter change invalidates the signature and triggers an automatic rebuild.
