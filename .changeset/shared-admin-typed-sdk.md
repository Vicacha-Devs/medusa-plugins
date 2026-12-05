---
"@vicacha-devs/medusa-shared-admin": patch
---

Fix the published type declarations: `sdk` was emitted as `any` (declaration build used Node16 resolution, which can't resolve `@medusajs/js-sdk`'s default export, and `noCheck` hid the error). Declarations now use Bundler resolution, so `sdk` is typed as `Medusa`.
