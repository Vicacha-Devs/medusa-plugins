---
"@vicacha-devs/medusa-shared-admin": patch
---

Make `@vicacha-devs/medusa-shared-admin` publishable: drop `private`, add `publishConfig.access: public`, a `files` allowlist and a build on `prepublishOnly`, and point the `./admin` export at the built `dist` output.
