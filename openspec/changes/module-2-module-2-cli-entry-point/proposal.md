---
schema_version: v1
doc_type: change-request-feature
last_reviewed: 2026-05-13
refs:
  - vision.md
  - constraints.md
  - interfaces.md
depends_on:
  - module-1-module-1-core-evaluator
---

## Module 2: CLI Entry Point

Implement `src/index.ts` as the CLI entry point.

* Reads `process.argv[2]` as the expression string
* Calls `evaluate()` and prints result to stdout
* On `Error('division by zero')` → prints error to stderr and exits with code 1
* On any other error → prints error to stderr and exits with code 1

**Build:** `pnpm build` compiles to `dist/`; `node dist/index.js "2 + 3"` outputs `5`.

## ADR 候選

* ADR-001: 選擇 recursive-descent parser 而非 eval
