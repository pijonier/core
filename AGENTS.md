# AGENTS.md — Pijonier `core`

The shared core: the client of the server, the local cache, the rules and the view-models the apps render; and `pij`, the command-line client built on it. The org-wide rules (language, public and generic, commits, git workflow) are in
[`pijonier/.dev`](https://github.com/pijonier/.dev/blob/main/AGENTS.md) and apply here; what to
build, and in what order, is in [`pijonier/spec`](https://github.com/pijonier/spec).

## Scope

- `core`: everything that is not drawing.
- `client`: the connection to a server.
- `pij`: the command-line client.

## Commit scopes

`scopes.json`: `core`, `client`, `pij`, `docs`, `ai`, `ci`, `deps`.
