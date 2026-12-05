---
"@vicacha-devs/medusa-payment-bold": patch
---

Use relative imports in the source files that are exported as raw TypeScript (`./hooks`, `./lib`, `./types`). They imported through the internal `@payment-bold/*` path alias, which only exists in this package's own tsconfig, so consumers type-checking against the exported source could not resolve it.
