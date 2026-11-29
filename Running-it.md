# Running it

## What you need

- [Bun](https://bun.sh) 1.3.14
- [Go](https://go.dev) 1.26 or newer
- [uv](https://docs.astral.sh/uv/) for the agent
- Docker, for the local database

## Set up and check

From the repository root:

```bash
scripts/setup
scripts/verify
```

`scripts/setup` installs the JavaScript workspaces and the Python tools once. `scripts/verify` runs lint, formatting, type checks, tests and the pre-commit hooks.

## Run the parts

The api, with a local database:

```bash
docker compose -f deploy/compose.yaml up -d postgres
cd apps/api && go run ./cmd/api
```

The web app against fake data, with no api needed:

```bash
VITE_API_MODE=mock bun run --filter web dev
```

The web app against a real local stack: start `scripts/dev-stack`, then run `bun run --filter web dev` with the mode unset.

Tests per part:

```bash
cd apps/api && go test ./...
bun run --filter web test
bun run --filter discord test
uv run --directory apps/agent pytest
```

## Before a pull request

CI runs unit and integration tests only. If you touched `apps/web` or `apps/discord`, also run the end-to-end suites locally:

```bash
VITE_API_MODE=mock bun run --filter web test:e2e
bun run --filter discord test:e2e
```

More in [CONTRIBUTING.md](https://github.com/piyushsatti/chronicler/blob/main/CONTRIBUTING.md).
