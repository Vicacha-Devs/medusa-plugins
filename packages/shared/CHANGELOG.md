# @vicacha-devs/medusa-shared-admin

## 0.0.4

### Patch Changes

- 820b3c1: Fix the published type declarations: `sdk` was emitted as `any` (declaration build used Node16 resolution, which can't resolve `@medusajs/js-sdk`'s default export, and `noCheck` hid the error). Declarations now use Bundler resolution, so `sdk` is typed as `Medusa`.

## 0.0.3

### Patch Changes

- ec906e2: Update the README: the package is published to npm and no longer described as private.

## 0.0.2

### Patch Changes

- 5c3cb18: Make `@vicacha-devs/medusa-shared-admin` publishable: drop `private`, add `publishConfig.access: public`, a `files` allowlist and a build on `prepublishOnly`, and point the `./admin` export at the built `dist` output.
