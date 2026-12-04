---
name: gortex-jeannyil-models-bookv2
description: "Work in the jeannyil/models · BookV2 area — 22 symbols across 1 files (72% cohesion)"
---

# jeannyil/models · BookV2

22 symbols | 1 files | 72% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java` | copies, copies, author, getYear, year, ... |

## Entry Points

- `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java::BookV2.equals`

## Connected Communities

- **jeannyil/models +2 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-8")
explore(operation:"context", task:"understand jeannyil/models · BookV2", format:"gcx")
relations(operation:"usages", target:{symbol:"books-api-v2/src/main/java/io/jeannyil/models/BookV2.java::BookV2.equals"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
