---
name: gortex-io-jeannyil-generateerrorresponse
description: "Work in the io/jeannyil · generateErrorResponse area — 10 symbols across 2 files (82% cohesion)"
---

# io/jeannyil · generateErrorResponse

10 symbols | 2 files | 82% cohesion

## When to Use

Use this skill when working on files in:
- `books-api-v2/src/main/java/io/jeannyil/camel/beans/ErrorResponseHelper.java`
- `books-api-v2/src/main/java/io/jeannyil/models/ErrorResponse.java`

## Key Files

| File | Symbols |
|------|---------|
| `books-api-v2/src/main/java/io/jeannyil/camel/beans/ErrorResponseHelper.java` | id, message, ErrorResponseHelper, generateErrorResponse, description |
| `books-api-v2/src/main/java/io/jeannyil/models/ErrorResponse.java` | ErrorResponse.<init>, error, ErrorResponse, ErrorResponse.<init>, error |

## Entry Points

- `books-api-v2/src/main/java/io/jeannyil/camel/beans/ErrorResponseHelper.java::ErrorResponseHelper.generateErrorResponse`

## How to Explore

```
analyze(operation:"communities", id:"community-12")
explore(operation:"context", task:"understand io/jeannyil · generateErrorResponse", format:"gcx")
relations(operation:"usages", target:{symbol:"books-api-v2/src/main/java/io/jeannyil/camel/beans/ErrorResponseHelper.java::ErrorResponseHelper.generateErrorResponse"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
