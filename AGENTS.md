# AGENTS.md

This repository is a small Go CLI + library that stubs command execution output based on a YAML config.

## Shared guidance

Use [bin/AGENTS.md](bin/AGENTS.md) for shared skills and cross-repository defaults.

## Local workflow

Use the Go toolchain specified in `go.mod`. For a fresh checkout, follow the
submodule setup in [README.md](README.md). Once `bin/` is initialized, use
`make submodule` to synchronize it and `make help` to discover available targets.

Common checks from the repository root follow this sequence.

```bash
make dep
make lint
make build
make specs
make fuzzes
```

Run `make build` before `make specs` because `exec/exec_test.go` invokes the
`tausch` binary built in the repository root. The shared `bin/build/make/go.mak`
fragment owns `specs` and its prerequisites. Keep the build-before-specs order
in CI and contributor instructions.

Run `make coverage` after `make specs` generates a fresh profile under
`test/reports/`.

## Project structure

- `main.go`: CLI entrypoint; calls `internal/cmd.Run(...)` and exits with returned status code.
- `internal/cmd/`: CLI orchestration (parse flags, load config, find command entry, write stdout/stderr).
- `internal/flag/`: argument parsing and config path resolution.
- `internal/config/`: YAML config decoding and command lookup.
- `internal/io/`: decodes `kind:data` values and writes bytes to the requested writer.
- `exec/`: library wrapper around `os/exec` that runs the `tausch` binary transparently.
- `test/`: fixtures (example configs and recorded stdout/stderr) and `test/reports/` output directory.

## Runtime behavior and conventions

### CLI invocation shape

The CLI is designed to be invoked as:

```bash
tausch -config path/to/config.yml -- <your command as a string>
```

Internally, `Values.Name` in `internal/flag/values.go` joins the args after `--`
with spaces. That string must match the `name` field in the YAML config.

### Config file discovery

`Values.Config` in `internal/flag/values.go` resolves the config path in this
order:

1. `-config <path>`
2. `TAUSCH_CONFIG` environment variable
3. `os.UserConfigDir()/tausch/config.yml` (for example `$HOME/.config/tausch/config.yml` on many Unix-like systems)

### Encoding format for stdout/stderr

`stdout` / `stderr` values in config are strings with a `kind:data` prefix:

- `text:<literal text>`
- `base64:<base64-encoded bytes>`
- `file:<path to file>`

Relative `file:` paths are resolved from the directory containing the config file.

If the prefix is unknown, decoding fails with `ErrKindNotFound`.

### Library (`exec` package)

The `exec` package returns an `*exec.Cmd` that actually executes the `tausch` binary:

- The `executable` helper in `exec/exec.go` resolves the binary via
  `exec.LookPath("tausch")` and falls back to `TAUSCH_PATH` if not found.
- The `commandArgs` helper in `exec/exec.go` prefixes arguments with `--`
  before the real command.

Tests in `exec/exec_test.go` rely on the `tausch` binary being present (either via `PATH` including an absolute repo root or via `TAUSCH_PATH`). Do not rely on `PATH=.`; Go's `exec.LookPath` can reject current-directory matches and cause the wrapper to fall back to `TAUSCH_PATH`.

## Testing patterns

- Uses `github.com/stretchr/testify/require` assertions.
- Tests are table-driven in places (e.g., encoding/io decode/write tests).
- Fixture files live under `test/configs/`, `test/stdout/`, and `test/stderr/`.

## Style / formatting

- `.editorconfig` specifies:
  - Go files: tab indentation.
  - General files: 2-space indentation, LF endings, trim trailing whitespace.
- Linting is enforced via `.golangci.yml`.

## CI / release

- The [CircleCI configuration](.circleci/config.yml) defines the full validation sequence.
- GoReleaser config: `.goreleaser.yml`.

## Gotchas

- **Command name matching**: command lookup is string-based (joined args after
  `--`). Shell spacing or quoting that produces the same argument tokens does
  not matter. Only differences that change the derived string, such as case
  changes, added non-whitespace content, or embedded literal whitespace, cause
  `command not found` errors.
