# Workspaces (only when asked)

Same conventions as the flat layout, split by who imports what:

| Workspace | Holds |
| --- | --- |
| `packages/api` | `lib/`: the HttpApi definitions and models. Depends on `effect` only. |
| `packages/server` | `cmd/http`, `cmd/migrate`, and `lib/` with stores, handlers, `db/` and `test/` |
| `packages/web` | `cmd/web` and `lib/` with the Effect UI app |

Create only the packages the project needs. Split by dependency boundary, not by feature.

- **`pnpm-workspace.yaml`** lists `packages/*` and a `catalog:` with every shared version.
  Workspaces write `"effect": "catalog:"`, so Effect packages can't drift apart. Add a dependency to
  the catalog first. See https://pnpm.io/catalogs.
- **Internal dependencies** are `"api": "workspace:*"`. Each library package exports its TypeScript
  source (`"exports": { ".": "./lib/index.ts" }`), and others import it by package name, never by a
  relative path into another package. Don't run Node with `--preserve-symlinks`: it refuses to strip
  types from files under `node_modules`.
- **Shared config lives at the root:** `tsconfig.base.json`, `.oxlintrc.json`, `.oxfmtrc.json`. Each
  package has a small `tsconfig.json` and `.oxlintrc.json` that extend them. Give `web` the DOM
  libs and leave them out elsewhere, so server code can't use browser globals by accident.
- **Scripts:** every package defines `typecheck`, `lint`, `lint:fix`, `format` and `format:check`
  (and `test` where it has tests). The root runs them with `pnpm -r run <script>`. The root's own
  format script also covers root files. The tsgo `prepare` script goes in the root only.
- **AGENTS.md:** the root one holds shared rules and a table of packages. Each package has its own,
  with its layout and the rules that apply only there.
- **Vite and the api package:** Vite pre-bundles workspace dependencies, so restart with
  `vite --force` after changing `api`. If the optimizer crashes on macOS over two modules that
  differ only in case (`effect/schema` and `effect/Schema`), add `api` to `optimizeDeps.include`.
