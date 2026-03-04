---
name: recoll-search
description: Search the local filesystem or notes using Recoll - use this to decide whether to use the MCP tools, Python API, or CLI for the task
---

## Decision tree

**Use MCP tools** if `recoll-search` is in `claude mcp list`:
- Prefer for simple searches where structured results are needed without writing code
- Check with `claude mcp list` if unsure

**Use Python API** (preferred when writing code or doing anything non-trivial):
- Need to iterate, filter, or process results programmatically
- Need per-result metadata (path, mimetype, date, snippet)
- Building something reusable or combining with other operations

**Use CLI** (quick one-offs only):
- Just need to glance at results or pipe to other shell tools
- Don't need structured data

---

## Python API

```python
import recoll

db = recoll.connect()
query = db.query()
nresults = query.execute("search terms here")
for i in range(min(nresults, 20)):
    doc = query.fetchone()
    print(doc.url, doc.filename, doc.mtype, doc.abstract)
db.close()
```

**Key result fields:** `url`, `filename`, `mtype`, `fmtime`, `abstract`, `title`, `author`

**Date range:**
```python
query.execute("query date:2025-01-01/2025-12-31")
```

**Filetype:**
```python
query.execute("query mime:text/markdown")
# Common types: text/markdown, application/pdf, text/plain, text/html
```

**Query syntax:** AND, OR, NOT, "exact phrase", wildcard*

---

## CLI (one-liners only)

```bash
recoll -t -q "query terms"          # plain text, default 10 results
recoll -t -n 20 -q "AND term1 term2" # limit results, boolean
```

---

## Index

- Config: `~/.config/recoll/recoll.conf`
- Currently indexed: `~/Nextcloud/notes/` (expandable)
- Rebuild: `recollindex -c ~/.config/recoll`
