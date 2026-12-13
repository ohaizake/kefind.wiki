# CLI Reference

## Commands

```bash
kefind <query> [folder]         # search directory (default folder: . or config search_dir)
kefind search <query> [folder]  # explicit search command (use for literal "index" or "list")
kefind index [folder]           # build or rebuild .kefind/ index
kefind list [folder]            # list indexed relative file paths
```

To pass literal terms like `index` or `list` without the `search` command, use the `--` terminator:

```bash
kefind -- "index" ./docs
```

## Query Modes

- **Fuzzy (default `0.2`):** Tolerates minor spelling errors (`--no-fuzzy` or `--fuzzy 0` disables).
- **Boolean combining:** `OR` by default; `--and` requires all query terms.
- **Prefix (`--prefix`):** Matches partial word prefixes.
- **Phrase (`--phrase`):** Accent-normalized substring check against both `title` and body `content`.

## Output Formats

- `text`: Metadata comment + bulleted results + numbered snippets.
- `json`: `{ query, execution_time_ms, total_results, results: [...] }`.
- `llm-context` (`--md`): YAML frontmatter + Markdown blocks without line-number prefixes.
