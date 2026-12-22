# Frontend: Effect UI, Tailwind, effectcn

> Examples were run against Effect 4.2 in December 2026. They show the shape to aim for. If one
> doesn't compile, the API has moved: check the installed types and `ai-docs/`, not older examples.

Effect UI is part of the `effect` package (`effect/ui`, `effect/ui/html`, `effect/ui/kit`). It's new
and changing fast, and code for it found online is likely wrong. Before writing a component, read
these in the installed package (`ai-docs/` is inside `node_modules/effect/`):

1. The Effect UI section of `node_modules/effect/AGENTS.md`.
2. `ai-docs/src/90_ui/01_basics/LLMS.md`, then the guide for what you're doing (data, forms, routing,
   testing, kit).
3. `ai-docs/src/90_ui/02_composition/70_project-structure.ts` for how to organise the app. Follow it
   inside `lib/web/`.

Then follow https://www.effectcn.com/docs/installation.md, adapted to this layout.

## Setup

Add `vite`, `tailwindcss`, `@tailwindcss/vite` and `@effect/ui-devtools` (an inspector, development
only).

- **Paths.** The app is in `lib/web/`, and the browser entry is `cmd/web/main.ts`. `index.html` is at
  the root and loads `/cmd/web/main.ts`.
- **Subpath imports.** `"imports": { "#*": "./lib/web/*.ts" }` in `package.json` covers effectcn's
  `#ui/...` and `#lib/...` and your own folders. Node, TypeScript, Vite and Vitest all read it.
- **tsconfig.** Add the `dom` and `dom.iterable` libs and the `vite/client` types. Effect UI needs
  `strict` and `exactOptionalPropertyTypes`. In a flat package the server code sees DOM types too;
  that's the cost of one package.
- **Lint.** The Effect rules warn about `effect/ui` until it's allow-listed in the tsconfig plugin
  options (see tooling.md).

```ts
// vite.config.ts
import { DevToolsVite } from "@effect/ui-devtools/node";
import tailwindcss from "@tailwindcss/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [DevToolsVite.plugin(), tailwindcss()],
  // Same-origin requests in development, so the server needs no CORS setup.
  server: { proxy: { "/api": "http://localhost:3000" } },
});
```

`components.json`, for the shadcn CLI:

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "base-nova",
  "tailwind": {
    "css": "lib/web/styles/tailwind.css",
    "baseColor": "neutral"
  },
  "aliases": {
    "components": "#ui",
    "ui": "#ui",
    "lib": "#lib",
    "utils": "#lib/cn"
  },
  "registries": {
    "@effectcn": "https://www.effectcn.com/r/{name}.json"
  }
}
```

## Adding effectcn components

effectcn is a shadcn registry, not a package. You own the files it writes to `lib/web/ui/`.

```sh
pnpm dlx shadcn@latest add @effectcn/button
```

- Always write the `@effectcn/` prefix. A bare name installs from a different registry.
- The first component also adds `cn.ts`, the theme tokens and the Tailwind mapping. In a project
  without `src/`, the CLI may write `tokens.css` and `themes.css` to a `styles/` folder at the root.
  Move them next to `tailwind.css`, which imports them from `./`.
- Later components ship the same base files again. Without a terminal, the CLI stops at "`cn.ts` already
  exists, overwrite?" and exits 0 having written nothing. With your work staged or committed, add
  `--yes --overwrite`. Then restore `cn.ts` with `git checkout`, delete the stray root `styles/`
  folder, and check that the component's file exists. Read the diff of `tailwind.css` and don't just
  revert it: some components add rules they need (Dialog resets the browser's dialog styles). Keep
  those, and remove any duplicates.
- Run the formatter and `check` afterwards, and read the diff.
- Use `effect/ui/kit` and effectcn for menus, dialogs, selects and so on. They handle focus, keyboard
  and ARIA, which is easy to get wrong by hand.

## The pieces

Components hold pure `init`, `update` and `view`. I/O goes in `Query.Service` and `Command.Service`,
which call a service built on a typed `HttpApiClient` for the shared `Api`. Don't write `fetch` calls
or second copies of the schemas.

```ts
// lib/web/tasks/services/Tasks.ts
import { Context, Effect, Layer } from "effect";
import { HttpApiClient } from "effect/http-api";
import { TaskRequestFailed } from "#domain/Task";
import { Api } from "../../../api/Api.ts";
import type { Task } from "../../../api/models/Task.ts";

/** The UI's task I/O, over a typed client for the shared `Api`. */
export class Tasks extends Context.Service<
  Tasks,
  { readonly list: Effect.Effect<ReadonlyArray<typeof Task.json.Type>, TaskRequestFailed> }
>()("web/Tasks") {
  static readonly layerHttp = Layer.effect(
    Tasks,
    Effect.gen(function* () {
      const client = yield* HttpApiClient.make(Api, { baseUrl: window.location.origin });
      return Tasks.of({
        list: client.tasks
          .list()
          .pipe(Effect.mapError(({ message }) => new TaskRequestFailed({ message }))),
      });
    }),
  );
}
```

```ts
// lib/web/tasks/queries/ListTasks.ts
import { Effect, Schema } from "effect";
import { Query } from "effect/ui";
import { TaskRequestFailed } from "#domain/Task";
import { Task } from "../../../api/models/Task.ts";
import { Tasks } from "../services/Tasks.ts";

export class ListTasks extends Query.Service<ListTasks>()("tasks/ListTasks", {
  success: Schema.Array(Task.json),
  error: TaskRequestFailed,
  staleTime: "30 seconds",
}) {
  static readonly layer = this.toLayer(
    Effect.gen(function* () {
      const tasks = yield* Tasks;
      return () => tasks.list;
    }),
  );
}
```

```ts
// lib/web/App.ts
import { Layer, Schema } from "effect";
import { AsyncResult } from "effect/reactivity";
import { Component, UiSchema } from "effect/ui";
import { Html } from "effect/ui/html";
import { ListTasks } from "#tasks/queries/ListTasks";
import { Tasks } from "#tasks/services/Tasks";
import { Button } from "#ui/button";

export const AppMessage = UiSchema.TaggedEnum({ ClickedToggle: {} });

/** Without its Layers, so tests can provide fakes. */
export const AppNoDeps = Html.component({
  name: "App",
  model: Schema.Struct({ open: Schema.Boolean }),
  message: AppMessage,
  queries: { tasks: { query: ListTasks, args: () => ({}) } },
}).make({
  init: () => ({ open: true }),
  update: { ClickedToggle: ($) => $.evolve({ open: (open) => !open }) },
  view: (h, model) =>
    h.main.class("mx-auto max-w-xl space-y-4 p-8").children(
      Button(h, { onPress: AppMessage.ClickedToggle() }).children(model.open ? "Hide" : "Show"),
      model.open &&
        AsyncResult.match(h.queries.tasks, {
          onInitial: () => h.p("Loading…"),
          onFailure: () => h.p("Couldn't load tasks."),
          onSuccess: ({ value }) =>
            h.ul(value.map((t) => h.li.key(String(t.id)).children(t.title))),
        }),
    ),
});

export const App = AppNoDeps.pipe(
  Component.provide(ListTasks.layer.pipe(Layer.provide(Tasks.layerHttp))),
);
```

```ts
// cmd/web/main.ts
import { Effect, Layer } from "effect";
import { FetchHttpClient } from "effect/http";
import { BrowserHost } from "effect/ui/html";
import { App } from "../../lib/web/App.ts";

// Only platform Layers here; components provide their own domain Layers.
const Main = BrowserHost.mount(App, {}, document.getElementById("root")!).pipe(
  Layer.provide(FetchHttpClient.layer),
);

Layer.launch(Main).pipe(Effect.runFork);
```

Fetched data stays in query results, not in the component's Model. Components provide their own
domain layers; the entry provides only platform ones. Test `update` and views with `Story` and
`Scene` (`ai-docs/src/90_ui/10_testing/LLMS.md`).

Scripts: `"dev:web": "vite"`, `"build:web": "vite build"`.
