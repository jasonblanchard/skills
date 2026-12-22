# Toolchain and CI

> Examples were run against Effect 4.2 in December 2026. They show the shape to aim for. If one
> doesn't compile, the API has moved: check the installed types and `ai-docs/`, not older examples.

Contents: pnpm and package.json · TypeScript · @effect/tsgo and oxlint · oxfmt · git ignores · CI

## pnpm and package.json

- Pin pnpm with `packageManager` (for example by running `pnpm pkg set packageManager=pnpm@<latest>`),
  and set `engines.node`. Use `"type": "module"` and `"private": true`.
- Add dependencies with `pnpm add`, so the registry chooses the version. Don't write versions by hand.
- If pnpm refuses a release because it's too new or wants approval for a build script, read the
  message and allow that one package if it's justified. Don't turn the protection off.
  These settings live in `pnpm-workspace.yaml`, so a flat package can have that file too. It only
  becomes a workspace when it lists `packages`.

Scripts, with the database and frontend ones only if they apply:

```json
{
  "prepare": "effect-tsgo patch --typescript --oxlint",
  "typecheck": "tsc",
  "lint": "oxlint . --deny-warnings",
  "lint:fix": "oxlint . --fix",
  "format": "oxfmt .",
  "format:check": "oxfmt . --check",
  "check": "pnpm run format:check && pnpm run lint && pnpm run typecheck",
  "test": "vitest run"
}
```

Packages: `effect`, `@effect/platform-node`, and `@effect/sql-pg` with a database. Development:
`typescript`, `@types/node`, `@effect/tsgo`, `oxlint`, `oxlint-tsgolint`, `oxfmt`, `vitest`,
`@effect/vitest`.

## TypeScript

TypeScript only checks types. Node runs the source, so the options keep the code to what Node can
strip.

```json
{
  "$schema": "./node_modules/@effect/tsgo/schema.json",
  "compilerOptions": {
    "target": "es2024",
    "lib": ["es2024", "dom", "dom.iterable"],
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "types": ["node", "vite/client"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "plugins": [
      {
        "name": "@effect/language-service",
        "diagnostics": false,
        "allowedUnstableApis": [
          "effect/http",
          "effect/http-api",
          "effect/sql",
          "effect/schema/Model",
          "effect/reactivity",
          "@effect/platform-node/NodeHttpServer",
          "@effect/platform-node/NodeRuntime",
          "@effect/platform-node/NodeServices",
          "@effect/sql-pg",
          "@effect/vitest"
        ],
        "allowedExperimentalApis": ["@effect/ui-devtools", "effect/ui"]
      }
    ]
  },
  "include": ["cmd", "lib", "vite.config.ts"]
}
```

That's the version with a frontend. Without one, drop `dom`, `dom.iterable`, `vite/client`,
`vite.config.ts` and the UI entries.

## @effect/tsgo and oxlint

`@effect/tsgo` adds Effect's diagnostics to `tsc` and oxlint. They catch the mistakes that matter most
here, such as an Effect that's created and never run. Read its README and oxlint guide, then:

1. Check the support table in its README, and install `typescript`, `oxlint` and `oxlint-tsgolint`
   versions it lists. Pin those exactly, so an update can't move past what tsgo supports.
2. Set it up. `effect-tsgo setup --help` describes a non-interactive mode that edits `tsconfig.json`
   and `package.json`, or write the config by hand as here.
3. The `prepare` script applies the patch on a full install, but `pnpm add` doesn't run it. After
   changing any of these packages, run `pnpm run prepare`. If oxlint reports
   `Unknown plugin: 'effecttsgo'`, the patch isn't applied, or that oxlint version isn't supported.

```json
{
  "$schema": "./node_modules/@effect/tsgo/oxlint-schema.json",
  "extends": ["./node_modules/@effect/tsgo/oxlint-presets/recommended.json"],
  "plugins": ["typescript", "unicorn", "oxc", "import", "node", "promise", "effecttsgo"],
  "categories": {
    "correctness": "error",
    "suspicious": "warn",
    "perf": "warn"
  },
  "env": {
    "node": true,
    "es2024": true
  },
  "ignorePatterns": ["dist/**", "node_modules/**"]
}
```

- `"diagnostics": false` in the tsconfig plugin stops each Effect problem being reported twice, by
  `tsc` and by oxlint.
- Effect marks some modules unstable or experimental, and a rule warns when you use one. Add the
  modules the project uses on purpose to `allowedUnstableApis` or `allowedExperimentalApis`. Don't
  turn the rule off: the list records what may break on an upgrade. A module can move between the two
  from one release to the next, so go by what the warning says.

**Prove it works.** A lint setup that silently does nothing looks the same as clean code. Write a
temporary file with a bare `Effect.log("x");` statement inside an `Effect.gen`, run the linter, confirm
it reports `floating-effect`, and delete the file.

## oxfmt

```json
{
  "$schema": "./node_modules/oxfmt/configuration_schema.json",
  "printWidth": 100,
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "ignorePatterns": ["dist/**", "pnpm-lock.yaml"]
}
```

## Git ignores

`node_modules/`, `dist/`, `.env`, `.devenv*`, `devenv.local.nix`, `.direnv`, `.DS_Store`. Commit
`.env.example` with every variable and no real values.

## CI

One GitHub Actions workflow runs typecheck, format check, lint and tests. Look up the current major
version of each action before writing it; the ones here will age. pnpm also publishes `pnpm/setup`,
which can replace the two setup steps. Check its README and choose.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    # Only with a database. Same major version as devenv.nix.
    services:
      postgres:
        image: postgres:18
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: app
          POSTGRES_DB: app
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U app"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      DATABASE_URL: postgres://app:app@localhost:5432/app
    steps:
      - uses: actions/checkout@v7
      # Installs the pnpm version in `packageManager`.
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: pnpm
      # Also runs `prepare`, which patches tsc and oxlint.
      - id: install
        run: pnpm install --frozen-lockfile
      # Each check runs even if an earlier one failed, so one push reports every problem.
      - name: Typecheck
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: pnpm run typecheck
      - name: Format check
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: pnpm run format:check
      - name: Lint
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: pnpm run lint
      - name: Test
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: pnpm run test
```

With a frontend, add a step that runs `pnpm run build:web`. If the default branch isn't `main`, change
the trigger.
