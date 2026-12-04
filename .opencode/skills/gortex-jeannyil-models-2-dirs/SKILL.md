---
name: gortex-jeannyil-models-2-dirs
description: "Work in the jeannyil/models +2 dirs area — 18 symbols across 3 files (73% cohesion)"
---

# jeannyil/models +2 dirs

18 symbols | 3 files | 73% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java`
- `books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java`
- `books-api-v2/src/main/java/io/jeannyil/models/Author.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java` | JsonAnyGetter |
| `books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java` | BooksApiRoute.<init> |
| `books-api-v2/src/main/java/io/jeannyil/models/Author.java` | getAdditionalProperties, name, Author, equals, other, ... |

## Entry Points

- `books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java::BooksApiRoute.<init>`

## How to Explore

```
analyze(operation:"communities", id:"community-5")
explore(operation:"context", task:"understand jeannyil/models +2 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"books-api-v2/src/main/java/io/jeannyil/camel/routes/BooksApiRoute.java::BooksApiRoute.<init>"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
