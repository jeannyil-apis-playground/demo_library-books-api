---
name: gortex-io-jeannyil-bookv1
description: "Work in the io/jeannyil · BookV1 area — 29 symbols across 2 files (84% cohesion)"
---

# io/jeannyil · BookV1

29 symbols | 2 files | 84% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v1/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java`
- `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v1/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java` | books, logName, camelctx, configure, DEPLOYMENT_HTTP_LOCATION_HEADER, ... |
| `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java` | setYear, BookV1.<init>, getAuthorName, copies, getTitle, ... |

## Entry Points

- `books-api-v1/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java::BooksApiRoute.configure`
- `books-api-v1/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java::BooksApiRoute.<init>`

## How to Explore

```
analyze(operation:"communities", id:"community-2")
explore(operation:"context", task:"understand io/jeannyil · BookV1", format:"gcx")
relations(operation:"usages", target:{symbol:"books-api-v1/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java::BooksApiRoute.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
