# Configuration

`kefind` loads an optional `kefind.json` using this precedence order (later wins):

1. Built-in defaults (`src/constants.js`)
2. `kefind.json` inside target `[folder]` (if passed)
3. `kefind.json` in `process.cwd()`
4. Explicit CLI flags

## Example (`kefind.json`)

```json
{
  "search_dir": "docs",
  "context": 2,
  "limit": 10,
  "fuzzy": 0.2,
  "boost": {
    "title": 3,
    "headings": 2,
    "text": 1,
    "date": 1
  },
  "ignore": ["drafts", "archive/old"],
  "extensions": [".md", ".mdx"],
  "output": "text",
  "cache_dir": ".kefind"
}
```

## Resolution Notes

- `search_dir` resolves relative to the directory containing `kefind.json`.
- `ignore` matches directory/file segment names (`drafts`) or normalized relative path prefixes (`archive/old`).
- Dot-prefixed directories (`.git`, `.obsidian`, `.kefind`), `node_modules`, and the resolved `cache_dir` are always skipped.
