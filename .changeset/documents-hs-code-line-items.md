---
"@vicacha-devs/medusa-plugin-documents": patch
"@vicacha-devs/medusa-plugin-product-extensions": patch
---

documents: include the HS code on order line items (fetched from variant/product, rendered in the clean react-pdf template and exposed to Handlebars templates). product-extensions: guard against undefined template metadata when merging config-defined templates.
