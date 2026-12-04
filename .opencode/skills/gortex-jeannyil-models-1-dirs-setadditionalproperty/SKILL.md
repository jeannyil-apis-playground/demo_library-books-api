---
name: gortex-jeannyil-models-1-dirs-setadditionalproperty
description: "Work in the jeannyil/models +1 dirs · setAdditionalProperty area — 10 symbols across 3 files (85% cohesion)"
---

# jeannyil/models +1 dirs · setAdditionalProperty

10 symbols | 3 files | 85% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java`
- `books-api-v2/src/main/java/io/jeannyil/models/Author.java`
- `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java` | value, JsonAnySetter, setAdditionalProperty, name |
| `books-api-v2/src/main/java/io/jeannyil/models/Author.java` | value, setAdditionalProperty, name |
| `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java` | value, setAdditionalProperty, name |

## Entry Points

- `books-api-v1/src/main/java/io/jeannyil/models/BookV1.java::BookV1.setAdditionalProperty`
- `books-api-v2/src/main/java/io/jeannyil/models/Author.java::Author.setAdditionalProperty`
- `books-api-v2/src/main/java/io/jeannyil/models/BookV2.java::BookV2.setAdditionalProperty`

## How to Explore

```
analyze(operation:"communities", id:"community-10")
explore(operation:"context", task:"understand jeannyil/models +1 dirs · setAdditionalProperty", format:"gcx")
relations(operation:"usages", target:{symbol:"books-api-v1/src/main/java/io/jeannyil/models/BookV1.java::BookV1.setAdditionalProperty"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
