---
name: gortex-jeannyil-models-3-dirs
description: "Work in the jeannyil/models +3 dirs area — 8 symbols across 5 files (68% cohesion)"
---

# jeannyil/models +3 dirs

8 symbols | 5 files | 68% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v1/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java`
- `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java`
- `books-api-v2/src/main/java/io/jeannyil/camel/routes/HttpErrorRoute.java`
- `books-api-v2/src/main/java/io/jeannyil/models/Author.java`
- `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v1/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java` | Override |
| `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java` | toString |
| `books-api-v2/src/main/java/io/jeannyil/camel/routes/HttpErrorRoute.java` | logName, HttpErrorRoute, configure |
| `books-api-v2/src/main/java/io/jeannyil/models/Author.java` | getName, toString |
| `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java` | toString |

## Entry Points

- `books-api-v2/src/main/java/io/jeannyil/camel/routes/HttpErrorRoute.java::HttpErrorRoute.configure`
- `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java::BookV1.toString`
- `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java::BookV2.toString`
- `books-api-v2/src/main/java/io/jeannyil/models/Author.java::Author.toString`

## How to Explore

```
analyze(operation:"communities", id:"community-6")
explore(operation:"context", task:"understand jeannyil/models +3 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"books-api-v2/src/main/java/io/jeannyil/camel/routes/HttpErrorRoute.java::HttpErrorRoute.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
