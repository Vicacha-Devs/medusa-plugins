---
"@vicacha-devs/medusa-plugin-documents": patch
"@vicacha-devs/medusa-plugin-stories": patch
"@vicacha-devs/medusa-plugin-product-extensions": patch
---

Run the full build (including `tsc-alias --resolve-full-paths`) on `prepublishOnly`. The published output had extensionless relative imports (`./service`) that fail under Node ESM with `ERR_MODULE_NOT_FOUND` when consumers run `medusa build`.
