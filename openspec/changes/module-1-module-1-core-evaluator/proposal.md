---
schema_version: v1
doc_type: change-request-feature
last_reviewed: 2026-05-13
refs:
  - vision.md
  - constraints.md
  - interfaces.md
depends_on: []
---

## Module 1: Core Evaluator

Implement a recursive-descent parser and evaluator in `src/evaluate.ts`.

* Exported function `evaluate(expr: string): number`
* Supports `+`, `-`, `*`, `/` and parentheses
* Throws on division by zero: `throw new Error('division by zero')`
* No external runtime dependencies; no `eval` / `Function()`

**Acceptance:** `pnpm test` passes with ≥5 test cases covering: basic ops, parentheses, negative result, division by zero error.
