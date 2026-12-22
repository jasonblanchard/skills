# Writing AGENTS.md

AGENTS.md tells a coding agent what it can't learn by reading the code: which rules matter, where
things go, and what usually goes wrong. Write it for this project once the code exists, and check
every command and path in it. Leave out anything the project doesn't have, and don't repeat
tutorials that ship with a package. Link to them.

Cover these, in this order:

1. **What it is.** One or two sentences, and the folder layout with a line for each part.
2. **Effect: read this first.**
   - Which major version the project uses, and that most examples online are for v3.
   - Before writing Effect code, read `node_modules/effect/AGENTS.md`. Verify APIs against
     `node_modules/effect/dist/**/*.d.ts`, not memory.
   - A short table of v3 names to avoid and what to write instead. Check each row against the
     installed types. Common ones: `Context.Tag` → `Context.Service`, `Effect.catchAll` →
     `Effect.catch`, `Either` → `Result`, `@effect/schema` → `effect`, `@effect/platform` →
     `effect/http` and `effect/http-api`.
   - The conventions from the skill: services and layers, typed errors, `Config`, running effects
     only in `cmd/`.
3. **Where things go.** `cmd/` and `lib/`, the API contract, stores, and the steps to add an
   endpoint: model → endpoint → migration → store → handler → tests.
4. **Toolchain.** Node and pnpm and where they're pinned, why there's no build step and what that
   rules out, that `prepare` patches the tools with the Effect rules, and how to update: check
   tsgo's support table before updating TypeScript or oxlint, and update all Effect packages
   together.
5. **Commands.** A table, with the one command that must pass before a change is finished
   (`pnpm run check`, then `pnpm test`), and that warnings count as failures.
6. **Database and tests.** Never edit an applied migration; add a new one. HTTP tests use mock
   stores, store tests use a real database.
7. **Frontend**, if there is one: the layout, that Effect UI's guides in `node_modules/effect` are
   the reference, and how to add an effectcn component.
8. **Environment variables.** A table with defaults, matching `.env.example`.

Use direct sentences and give the reason for a rule when it isn't obvious. A wrong line is worse
than a missing one, so update AGENTS.md in the same change as what it describes.
