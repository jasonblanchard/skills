# Nix flake and devenv

The project's `flake.nix` provides Node, pnpm, the services and the `devenv` command, so a new
contributor needs only Nix (with flakes enabled) and, optionally, direnv. **Don't** use the
standalone devenv setup (`devenv init`, `devenv.yaml`, `devenv.lock`). It needs the `devenv`
binary installed globally, and without it `devenv up` fails with "command not found".

Read https://devenv.sh/guides/using-with-flakes/ and https://devenv.sh/processes/ first, and check
the template (`nix flake init --template github:cachix/devenv`) for changes since this was written.

## Files

`flake.nix`. `devenv.lib.mkShell` evaluates `devenv.nix` and puts a `devenv` wrapper on `PATH` in
the shell, with `devenv up`, `devenv test` and `devenv tasks`:

```nix
{
  description = "<app> development environment";

  inputs = {
    nixpkgs.url = "github:cachix/devenv-nixpkgs/rolling";
    systems.url = "github:nix-systems/default";
    devenv.url = "github:cachix/devenv";
    devenv.inputs.nixpkgs.follows = "nixpkgs";
  };

  nixConfig = {
    extra-trusted-public-keys = "devenv.cachix.org-1:w1cLUi8dv3hnoSPGAuibQv+f9TZLr6cv/Hm9XgU50cw=";
    extra-substituters = "https://devenv.cachix.org";
  };

  outputs =
    {
      nixpkgs,
      devenv,
      systems,
      ...
    }@inputs:
    let
      forEachSystem = nixpkgs.lib.genAttrs (import systems);
    in
    {
      devShells = forEachSystem (
        system:
        let
          pkgs = nixpkgs.legacyPackages.${system};
        in
        {
          default = devenv.lib.mkShell {
            inherit inputs pkgs;
            modules = [ ./devenv.nix ];
          };
        }
      );
    };
}
```

`devenv.nix`, the environment itself:

```nix
{ pkgs, ... }:

{
  packages = [
    pkgs.nodejs_26 # the newest one nixpkgs has; same version as .nvmrc
    pkgs.pnpm
  ];

  services.postgres = {
    enable = true;
    package = pkgs.postgresql_18; # same major version as CI
    listen_addresses = "127.0.0.1";
    port = 5432;
    initialDatabases = [
      {
        name = "app";
        user = "app";
        pass = "app";
      }
    ];
  };

  # Local defaults only. Secrets go in the untracked .env, which .envrc loads.
  env.DATABASE_URL = "postgres://app:app@127.0.0.1:5432/app";
  env.PORT = "3000";
  env.LOG_PRETTY = "true";

  processes.api = {
    exec = "pnpm run dev";
    after = [ "devenv:processes:postgres" ]; # starts once Postgres passes its health check
  };

  processes.web.exec = "pnpm run dev:web";

  enterShell = ''
    echo "Run 'devenv up' to start everything, and 'pnpm run migrate' to apply migrations."
  '';
}
```

`.envrc`, for direnv:

```bash
use flake . --no-pure-eval
dotenv_if_exists
```

Commit `flake.nix`, `flake.lock`, `devenv.nix` and `.envrc`. Ignore `.devenv*`, `devenv.local.nix`
and `.direnv`.

## Using it

- Enter the shell with `nix develop --no-pure-eval`, or run `direnv allow` once. `--no-pure-eval`
  is required because devenv needs to read the project directory.
- `devenv up` starts the processes in the process-compose TUI. Without a terminal (from an agent or
  a script), run `devenv up -t=false` in the background, or `devenv up -D` to detach.
- Run one-off commands with `nix develop --no-pure-eval -c pnpm run migrate`.

## Gotchas

- **A flake sees only files git knows about.** Run `git init` and `git add` `flake.nix`,
  `devenv.nix` and every file the shell needs before the first `nix develop`. Otherwise evaluation
  fails with "path does not exist", or quietly uses an old copy of the file.
- **Flakes must be enabled.** If Nix says "experimental Nix feature 'flakes' is disabled", tell the
  user to add `experimental-features = nix-command flakes` to their Nix config, and pass
  `--extra-experimental-features 'nix-command flakes'` until then. Don't change their Nix config
  yourself.
- **Don't add the devenv input's own package** (`devenv.packages.${system}.devenv`) to the shell.
  `mkShell` already provides `devenv`. That package is also cached only on devenv.cachix.org, which
  Nix ignores unless the user is a trusted user ("ignoring untrusted substituter"). Nix then
  compiles it from source with a whole Rust toolchain, which is slow and can fill the disk.
- **`dotenv.enable` doesn't work with flakes.** Load `.env` with direnv's `dotenv_if_exists`
  instead.
- **Process ordering.** `after = [ "devenv:processes:<name>" ]` becomes a `process_healthy`
  dependency in process-compose. The option has changed between devenv releases, so check
  https://devenv.sh/processes/.
- **Node version.** Use the newest Node major that nixpkgs carries. nixpkgs can lag behind Node's
  latest patch release, so run `node -v` in the shell and put that version in `.nvmrc` and
  `engines.node`. Then everyone, CI included, runs the same Node.
- **pnpm version.** `packageManager` in `package.json` is the pin. The pnpm from nixpkgs switches to
  that version on its own.
- **Ports.** If another project may already use 5432 or 3000, pick other ports and change the URLs
  to match.
- Add services with `services.<name>` (Redis, MinIO and so on), not with Docker Compose.

## Verify

```bash
nix develop --no-pure-eval -c bash -c 'devenv version && node -v && pnpm -v'
```

Then run `devenv up -t=false` in the background, wait for `/api/health`, run
`nix develop --no-pure-eval -c pnpm run migrate`, and stop the processes you started.
