---
name: gortex-jeannyil-camel
description: "Work in the jeannyil/camel area — 10 symbols across 2 files (86% cohesion)"
---

# jeannyil/camel

10 symbols | 2 files | 86% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v2/src/main/java/io/jeannyil/camel/constants/APIConstants.java`
- `books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v2/src/main/java/io/jeannyil/camel/constants/APIConstants.java` | ERROR_DESCRIPTION, ERROR_ID, APIConstants, ERROR_MESSAGE |
| `books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java` | logName, DEPLOYMENT_HTTP_LOCATION_HEADER, books, camelctx, configure, ... |

## Entry Points

- `books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java::BooksApiRoute.configure`

## How to Explore

```
analyze(operation:"communities", id:"community-4")
explore(operation:"context", task:"understand jeannyil/camel", format:"gcx")
relations(operation:"usages", target:{symbol:"books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java::BooksApiRoute.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
