---
name: gortex-jeannyil-models-1-dirs-error
description: "Work in the jeannyil/models +1 dirs · Error area — 22 symbols across 3 files (73% cohesion)"
---

# jeannyil/models +1 dirs · Error

22 symbols | 3 files | 73% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java`
- `books-api-v2/src/main/java/io/jeannyil/models/Error.java`
- `books-api-v2/src/main/java/io/jeannyil/models/ErrorResponse.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java` | JsonProperty |
| `books-api-v2/src/main/java/io/jeannyil/models/Error.java` | setId, setDescription, Error, id, getId, ... |
| `books-api-v2/src/main/java/io/jeannyil/models/ErrorResponse.java` | setError, error, getError |

## How to Explore

```
analyze(operation:"communities", id:"community-11")
explore(operation:"context", task:"understand jeannyil/models +1 dirs · Error", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
