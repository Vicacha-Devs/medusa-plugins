# @vicacha-devs/medusa-plugin-documents

## 0.1.4

### Patch Changes

- eda6a72: Run the full build (including `tsc-alias --resolve-full-paths`) on `prepublishOnly`. The published output had extensionless relative imports (`./service`) that fail under Node ESM with `ERR_MODULE_NOT_FOUND` when consumers run `medusa build`.

## 0.1.3

### Patch Changes

- 1c29c39: documents: include the HS code on order line items (fetched from variant/product, rendered in the clean react-pdf template and exposed to Handlebars templates). product-extensions: guard against undefined template metadata when merging config-defined templates.

## 0.1.2

### Patch Changes

- e70532c: Admin i18n coverage across plugins, config-defined barcode label templates (with custom HTML/ZPL renderers), config-defined product attribute templates, a notifications create-template modal and template detail route, media picker i18n, and filter-group fixes.
- da6924f: Fix admin overview navigation card layout (plain button instead of nowrap `Button`) and add the `nav.settings` label for the documents settings route across all locales.
- 2ef0d63: Add `repository` metadata (required for npm provenance) and ship the first release published with git tags and GitHub Releases.

## 0.1.1

### Patch Changes

- 5e32c5a: Add `repository` metadata (required for npm provenance) and ship the first release published with git tags and GitHub Releases.

## 0.1.0

### Minor Changes

- 6171c5b: **BREAKING — ESM-only packages.** Every `@vicacha-devs/*` plugin is now `"type": "module"` and publishes ES module output only (no CommonJS `require` condition).
  
  - Source keeps extensionless relative imports; the build (`tsc-alias --resolve-full-paths`) adds `.js` extensions to the emitted output so it loads in Node ESM.
  - The package root (`.`) no longer re-exports React/admin code (`./hooks`, `./ui`, `adminI18n`, `SUPPORTED_UI_LOCALES`). Import these from the existing `./hooks`, `./ui` and `./admin` subpaths instead.
  - The `./admin` export now points at `.medusa/server/src/admin/index.js` (previously `index.mjs`/`index.js`).
  - `@mikro-orm/migrations` is declared as a devDependency where migrations exist.
  - `plugin:new` scaffolds ESM packages with a working build.
- e49bdda: **BREAKING / MIGRATION NOTICE — Medusa `v2.23.0` (Express 5, React 19, Vite 8, Tailwind CSS 4, TanStack Table v9)**
  
  Upgraded all `@vicacha-devs/*` Medusa plugins and shared admin components to **Medusa `2.23.0`** and **`@medusajs/ui` `4.3.0`**:
  
  - **Minimum Requirements**: Node.js `>=22.22.0`, Medusa `2.23.0`, React `^19.3.1`, Vite `^8.3.8`, `react-i18next` `18.0.1`, `@tanstack/react-query` `5.107.1`, `@tanstack/react-table` `9.3.1`, `zod` `4.6.7`.
  - **Host App Side Effects (see `MIGRATIONS.md`)**:
    - Do **not** install alongside React 18 / Vite 7 plugins (dual copies cause runtime `"Invalid hook call"` errors in Medusa Admin).
    - Rebuilt all admin bundles with Vite 8 (Rolldown/Oxc), updated Tailwind CSS 4 class names (`outline-none` -> `outline-hidden`, `flex-shrink-0` -> `shrink-0`), updated 4-arg TanStack Query mutation callbacks, and updated TanStack Table v9 typings.
    - Deploy all Redis/BullMQ 6 backend instances together (no downgrade against the same Redis DB) and review RBAC role policies (`search_index:*`, `workflow_execution:create`, `view_configuration`, `layout_configuration`) after startup.

### Patch Changes

- ec97748: Fix TypeScript typecheck errors: add the missing `PageSize` import, load the ESM-only `@react-pdf/renderer` explicitly, replace a dynamic import with a static one, and bump `@types/node` to 22.x.
- b4c1e87: Add the `medusa-plugin-integration` npm keyword for discoverability.
- be52434: Fix lint errors: service methods in automations and einvoicing now return `Promise<...>` (callers await them), Zod is imported from `@medusajs/framework/zod`, and Bold routes use `ContainerRegistrationKeys`.
