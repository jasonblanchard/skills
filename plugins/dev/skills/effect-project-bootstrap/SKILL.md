---
name: effect-project-bootstrap
description: Bootstraps a new TypeScript project on Effect, pnpm, HttpApi, SQL stores, Effect UI, oxlint/oxfmt, @effect/tsgo, GitHub Actions CI and a Nix flake / devenv environment, following the user's house conventions. Use this whenever the user wants to start, scaffold, set up, init or bootstrap a new project, app, service, API, backend, full-stack app or TypeScript repo, even if they don't mention Effect, and when they ask for a project "like my other ones" or "with my usual stack". Also use it to add one of these pieces (CI, devenv, a store, the test harness, a frontend) to a young project that already follows these conventions. Don't use it for routine feature work in an established codebase, or when the user names a different stack.
---

# Bootstrap an Effect project

Sets up a new project with the user's preferred stack and conventions. This is a guideline, not a
template: the conventions are stable, but versions, APIs and install steps are not. Get the first
from here and the second from current documentation.

## Look things up, don't remember them

Effect moves quickly, and most Effect code online (and in training data) is for v3. Code written
from memory will look right and fail. So, for every tool you set up:

1. **Install the latest stable version.** Ask the registry (`pnpm view <pkg> version`, or
   `pnpm add <pkg>` with no version). Don't type a version number from memory or copy one from
   this skill.
2. **Read the tool's current install guide** before configuring it. If it disagrees with this
   skill about *how* to do something, follow the guide and tell the user. If it disagrees about
   *what the user wants* (layout, naming, stores), follow this skill.
3. **Read what's installed.** After installing `effect`, read `node_modules/effect/AGENTS.md`. It
   ships with the package, matches the installed version, and links runnable examples in
   `ai-docs/` for SQL, HttpApi, testing and Effect UI. Check any API you're unsure of in
   `node_modules/effect/dist/**/*.d.ts`; if it isn't there, it doesn't exist.

"Latest" has two limits:

- `@effect/tsgo` patches specific versions of `typescript`, `oxlint` and `oxlint-tsgolint`. Its
  README lists the supported ones. Use the newest versions in that table, which can be a release
  behind the newest published.
- All `effect` and `@effect/*` packages released with Effect must be on the same version.
  (`@effect/tsgo` has its own version numbers.)

| Topic | Where to look |
| --- | --- |
| Effect, HttpApi, SQL, testing, Effect UI | `node_modules/effect/AGENTS.md` and its `ai-docs/` |
| @effect/tsgo | `node_modules/@effect/tsgo/README.md`; `docs/README.md` in github.com/Effect-TS/tsgo for oxlint |
| effectcn | https://www.effectcn.com/llms.txt (any page also has a `.md` version) |
| pnpm | https://pnpm.io |
| oxlint, oxfmt | https://oxc.rs |
| Tailwind with Vite | https://tailwindcss.com/docs |
| devenv | https://devenv.sh |
| GitHub Actions | each action's README, for its current major version |

## Decide the shape

Work out which parts the project needs from the request. Include a database and frontend only if
the project has a use for them; leave out the matching sections otherwise. Ask only if the answer
changes what you build and you can't infer it. Otherwise state your assumption and carry on.

- **One flat package** by default. Use pnpm workspaces only if the user asks for a monorepo,
  workspaces or several packages; then read [references/workspaces.md](references/workspaces.md).
- **Postgres** when it needs a database and the user names none.
- **Out of scope:** Dockerfiles, infrastructure as code and deployment. Don't add them or suggest
  them as part of the bootstrap. Don't add authentication or other features nobody asked for.

## Layout

```
AGENTS.md  package.json  pnpm-lock.yaml  tsconfig.json
.oxlintrc.json  .oxfmtrc.json  .nvmrc  .gitignore  .env.example
flake.nix  flake.lock  devenv.nix  .envrc
.github/workflows/ci.yaml
cmd/                      runnable entrypoints, one folder per process
  http/main.ts            the API server
  migrate/main.ts         applies pending migrations
  web/main.ts             the browser entry (with a frontend)
lib/                      everything else
  api/                    the HTTP contract: definitions only, imports nothing but `effect`
    Api.ts                the top-level HttpApi
    <Name>Api.ts          one HttpApiGroup with its schemas and errors
    models/<Name>.ts      Model.Class domain models
  http/                   ApiLayer.ts, KnownOrDie.ts, and one <Name>Layer.ts of handlers per group
  db/                     Migrations.ts and migrations/<id>_<name>.ts
  <Name>Store.ts          all SQL for one area; other services sit beside it
  Database.ts  Logger.ts
  test/                   TestApiClient.ts, TestDatabase.ts
  web/                    the Effect UI app
```

- **`cmd/` holds entrypoints and nothing else.** A `main.ts` composes layers and runs them. Logic
  there can't be imported by a test, so it belongs in `lib/`, where nothing runs at import time.
- **`lib/api/` stays free of I/O and server imports**, because the browser and the tests import
  it too. Models live here, next to the endpoints that expose them.
- Tests sit beside the file they test (`TaskStore.test.ts`).
- Name things for the project's own domain. `Task` in the references is only an example.

## Build it in this order

Get each step passing before the next, so a failure has one possible cause.

1. **Repository and toolchain.** Read [references/tooling.md](references/tooling.md). `git init`
   if needed, then pnpm, TypeScript, `@effect/tsgo`, oxlint, oxfmt. Prove the Effect lint rules
   are active before you rely on them.
2. **Local environment.** Read [references/devenv.md](references/devenv.md). A Nix flake
   built on devenv supplies Node, pnpm, the services and the `devenv` command. Use the flake, not
   the standalone devenv CLI.
3. **API and server.** Read [references/backend.md](references/backend.md). Start with a health
   endpoint, then one small real resource from the user's domain that goes through every layer:
   model, endpoint, handler, store, migration. It shows later work the pattern to copy.
4. **Tests.** Read [references/testing.md](references/testing.md). One HTTP test on mock stores,
   one store test on a real database.
5. **Frontend**, if there is one. Read [references/frontend.md](references/frontend.md).
6. **CI.** See "CI" in [references/tooling.md](references/tooling.md).
7. **AGENTS.md.** Read [references/agents-md.md](references/agents-md.md). Write it last, so it
   describes what exists.

## Conventions

These are the user's preferences. Keep them even where a guide shows another style.

- **Services:** `class X extends Context.Service<X>()("X", { make }) { static readonly layer = ... }`.
  Dependencies come from the context, not from function arguments. Other layers are named
  `<Name>Layer` (not `*Live`), in a file of the same name.
- **SQL stays in `<Name>Store` classes.** Nothing else touches `SqlClient`. Inside, queries go
  through `SqlSchema`, so rows are decoded by the model and not cast.
- **One model, all variants.** `Model` from `effect/schema` gives the row, insert and JSON shapes.
  Endpoints use `X.json` and `X.jsonCreate`; don't write a second wire schema.
- **Expected failures are typed** with `Schema.TaggedError`, and each one an endpoint returns has an
  HTTP status. Everything else becomes a defect. Never `throw`.
- **Configuration comes from `Config`**, never `process.env`. Secrets use `Config.Redacted`.
- **Logs are JSON by default**, because production is what must work unconfigured. `LOG_PRETTY=true`
  opts in to readable logs, and the devenv shell sets it.
- **Run effects only in `cmd/`.** No `Effect.runPromise` or `runSync` in `lib/`.
- **No build step for server code.** Node runs the TypeScript directly, which needs erasable syntax
  only (no `enum`, no parameter properties) and `.ts` extensions on relative imports. Only the
  browser app is bundled.

## Before you call it done

Run these, and report what you ran and anything you couldn't:

1. From a clean install: format check, lint, typecheck and tests all pass with zero warnings.
2. The server starts, `/api/health` answers, and the example resource works with `curl`, including
   its not-found error. Logs are JSON, and readable with `LOG_PRETTY=true`.
3. Migrations apply to an empty database, and a second run reports nothing pending.
4. With a frontend: the production build succeeds, and the page loads data from the API in a real
   browser with no console errors.
5. `nix develop --no-pure-eval` evaluates, `devenv` is on `PATH` inside it, and `devenv up` starts
   the services in order. If Nix isn't installed, say this part is untested; don't install Nix
   without asking.

Then summarise the choices you made, the versions you installed, and anything a current guide made
you do differently from this skill. Leave committing to the user unless they asked for it.
