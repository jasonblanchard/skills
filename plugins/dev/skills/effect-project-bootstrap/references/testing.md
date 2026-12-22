# Tests

> Examples were run against Effect 4.2 in December 2026. They show the shape to aim for. If one
> doesn't compile, the API has moved: check the installed types and `ai-docs/`, not older examples.

Use `vitest` with `@effect/vitest`. There are two kinds of test, and the split is deliberate:

| Test | Runs against | Covers |
| --- | --- | --- |
| `lib/http/<Name>Layer.test.ts` | `TestApiClient` with mock stores | routing, decoding, status codes, what's on the wire |
| `lib/<Name>Store.test.ts` | `TestDatabaseLayer`, a real database | SQL, constraints, ordering, scoping by owner |

HTTP tests are fast and need no database. Store tests never mock SQL, because a mocked query proves
nothing about the query.

## TestApiClient

A typed client for `Api` whose `fetch` calls the handlers in-process: the full HTTP path, with no
server and no port. The services it takes can't have requirements, so passing a real store (which
needs a `SqlClient`) is a type error.

```ts
// lib/test/TestApiClient.ts
import { NodeHttpServer } from "@effect/platform-node";
import { ConfigProvider, Context, Effect, Layer } from "effect";
import { FetchHttpClient, HttpRouter } from "effect/http";
import { HttpApiClient } from "effect/http-api";
import { Api } from "../api/Api.ts";
import { ApiHandlersLayer } from "../http/ApiLayer.ts";
import type { TaskStore } from "../TaskStore.ts";

/** Every service the handlers and middleware depend on. Add each new store here. */
export type ApiServices = TaskStore;

/**
 * A `Fetch` that serves the API in-process: each request goes straight to a web handler built
 * from `ApiHandlersLayer`. No server, no port.
 */
const InProcessFetchLayer = <E>(
  services: Layer.Layer<ApiServices, E>,
  env: Record<string, string>,
) =>
  Layer.effect(
    FetchHttpClient.Fetch,
    Effect.gen(function* () {
      const { handler } = yield* Effect.acquireRelease(
        Effect.sync(() =>
          HttpRouter.toWebHandler(
            ApiHandlersLayer.pipe(
              Layer.provide(services),
              Layer.provide(NodeHttpServer.layerHttpServices),
              Layer.provide(ConfigProvider.layer(ConfigProvider.fromEnvRecord(env))),
            ),
            { disableLogger: true },
          ),
        ),
        ({ dispose }) => Effect.promise(dispose),
      );
      return (input, init) => handler(new Request(input, init));
    }),
  );

/** A typed client for {@link Api}, calling the handlers in-process. */
export class TestApiClient extends Context.Service<
  TestApiClient,
  HttpApiClient.ForApi<typeof Api>
>()("TestApiClient") {
  /**
   * Serves the API on `services`: mock stores, such as `Layer.mock(TaskStore, { ... })`. They
   * can't have requirements, so passing a real store (which needs `SqlClient`) is a type error.
   */
  static readonly layer = <E>(
    services: Layer.Layer<ApiServices, E>,
    options: { readonly env?: Record<string, string> } = {},
  ) =>
    Layer.effect(this, HttpApiClient.make(Api, { baseUrl: "https://localhost" })).pipe(
      Layer.provide(FetchHttpClient.layer),
      Layer.provide(InProcessFetchLayer(services, options.env ?? {})),
    );
}
```

Add each new store to `ApiServices`. If the API uses cookies or sessions, give the client a cookie
jar with `HttpClient.withCookiesRef` and add a `TestApiClient.signedIn(...)` layer that signs in once.

Effect also ships `HttpApiTest` (`effect/http-api`), which wires a client to chosen groups. Keep
`TestApiClient` as the interface tests use, since it serves the app's real router.

```ts
// lib/http/TasksLayer.test.ts
import { assert, layer } from "@effect/vitest";
import { DateTime, Effect, Layer, Option } from "effect";
import { Task } from "../api/models/Task.ts";
import { TaskNotFound } from "../api/TasksApi.ts";
import { TaskStore } from "../TaskStore.ts";
import { TestApiClient } from "../test/TestApiClient.ts";

const task = Task.make({
  id: 1,
  title: "Write tests",
  internal_note: "secret",
  created_at: DateTime.makeUnsafe("2020-01-01T00:00:00Z"),
});

const TestLayer = TestApiClient.layer(
  // A member left out fails with a defect if a handler calls it.
  Layer.mock(TaskStore, {
    findById: (id) => Effect.succeed(id === task.id ? Option.some(task) : Option.none()),
  }),
);

layer(TestLayer)("TasksLayer", (it) => {
  it.effect("returns a task without its internal note", () =>
    Effect.gen(function* () {
      const client = yield* TestApiClient;
      const found = yield* client.tasks.get({ params: { id: 1 } });
      assert.strictEqual(found.title, "Write tests");
      assert.notProperty(found, "internal_note");
    }),
  );

  it.effect("fails with TaskNotFound", () =>
    Effect.gen(function* () {
      const client = yield* TestApiClient;
      const error = yield* Effect.flip(client.tasks.get({ params: { id: 2 } }));
      assert.instanceOf(error, TaskNotFound);
    }),
  );
});
```

`Layer.mock` fails with a defect if a handler calls a member the test didn't supply, so an
unexpected call is loud.

## TestDatabase

Each test file gets its own freshly migrated Postgres schema, dropped afterwards. Each test runs in a
transaction that always rolls back. Tests can then run in parallel and share one database, and every
run also tests the migrations.

```ts
// lib/test/TestDatabase.ts
import { randomUUID } from "node:crypto";
import { NodeServices } from "@effect/platform-node";
import { PgClient } from "@effect/sql-pg";
import { Config, Context, Data, Effect, Layer } from "effect";
import type { Exit } from "effect";
import { Reactivity } from "effect/reactivity";
import { SqlClient, SqlError } from "effect/sql";
import { runMigrations } from "../db/Migrations.ts";

const url = Config.Redacted("DATABASE_URL");

/**
 * A Postgres schema created for one test run, named `test_<random>`, and dropped (with
 * everything in it) when the layer is released.
 */
export class TestSchema extends Context.Service<TestSchema, { readonly name: string }>()(
  "TestSchema",
) {
  static readonly layer = Layer.effect(
    this,
    Effect.gen(function* () {
      const name = `test_${randomUUID().replaceAll("-", "")}`;
      // A separate single-connection client, so the schema outlives the test client's pool.
      const admin = yield* PgClient.make({ url: yield* url, maxConnections: 1 });
      yield* Effect.acquireRelease(admin`CREATE SCHEMA ${admin(name)}`, () =>
        admin`DROP SCHEMA ${admin(name)} CASCADE`.pipe(Effect.orDie),
      );
      return { name };
    }),
  ).pipe(Layer.provide(Reactivity.layer));
}

/** A Postgres client whose every connection uses the test schema as its `search_path`. */
const TestClientLayer = Layer.unwrap(
  Effect.gen(function* () {
    const schema = yield* TestSchema;
    return PgClient.layerConfig({
      url,
      startupParameters: Config.succeed({ search_path: schema.name }),
    });
  }),
);

/** Applies every migration in `db/migrations` to the test schema. */
const MigrationsLayer = Layer.effectDiscard(runMigrations()).pipe(
  Layer.provide(NodeServices.layer),
);

/**
 * `PgClient` / `SqlClient` connected to `DATABASE_URL`, pointed at a freshly migrated schema
 * that exists only for this test run. Provide it to a test file with `layer(...)` from
 * `@effect/vitest` with `excludeTestServices: true`, and wrap each test in {@link withRollback}
 * so tests don't see each other's rows. Without that option the pool runs on `TestClock` and its
 * test scheduler, and moving the clock can stall queries.
 */
export const TestDatabaseLayer = MigrationsLayer.pipe(
  Layer.provideMerge(TestClientLayer),
  Layer.provideMerge(TestSchema.layer),
);

class ForceRollback<A, E> extends Data.TaggedError("ForceRollback")<{
  readonly exit: Exit.Exit<A, E>;
}> {}

/**
 * Runs `self` inside a transaction and always rolls it back, then returns (or fails with)
 * whatever `self` produced. Everything `self` writes through `SqlClient` is discarded.
 */
export const withRollback = <A, E, R>(
  self: Effect.Effect<A, E, R>,
): Effect.Effect<A, E | SqlError.SqlError, R | SqlClient.SqlClient> =>
  Effect.gen(function* () {
    const sql = yield* SqlClient.SqlClient;
    const exit = yield* sql
      .withTransaction(
        // Failing the transaction body is what makes `withTransaction` issue ROLLBACK.
        Effect.exit(self).pipe(
          Effect.flatMap((result) => Effect.fail(new ForceRollback({ exit: result }))),
        ),
      )
      .pipe(Effect.catchTag("ForceRollback", (rollback) => Effect.succeed(rollback.exit)));
    return yield* exit;
  });
```

```ts
// lib/TaskStore.test.ts
import { assert, layer } from "@effect/vitest";
import { Effect, Layer, Option } from "effect";
import { TaskStore } from "./TaskStore.ts";
import { TestDatabaseLayer, withRollback } from "./test/TestDatabase.ts";

const TestLayer = TaskStore.layer.pipe(Layer.provideMerge(TestDatabaseLayer));

layer(TestLayer, { excludeTestServices: true })("TaskStore", (it) => {
  it.effect("creates a task and finds it by id", () =>
    withRollback(
      Effect.gen(function* () {
        const tasks = yield* TaskStore;
        const created = yield* tasks.create({ title: "hello" });
        assert.deepStrictEqual(yield* tasks.findById(created.id), Option.some(created));
      }),
    ),
  );

  it.effect("returns None for a missing task", () =>
    withRollback(
      Effect.gen(function* () {
        const tasks = yield* TaskStore;
        assert.isTrue(Option.isNone(yield* tasks.findById(0)));
      }),
    ),
  );
});
```

- `excludeTestServices: true` matters: without it the connection pool runs on `TestClock`, and
  queries can hang.
- Inside a transaction, Postgres `now()` is the transaction's start time, so rows created in one test
  share a timestamp. Set timestamps explicitly to test ordering.
- Migrations must not name a schema (`public.tasks`), or they escape the test schema.
