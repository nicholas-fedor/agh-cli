# Agent Instructions

These instructions apply to automated contributors working in this repository.

## Repository facts

- Module: `github.com/nicholas-fedor/agh-cli`
- Minimum Go version: the `go` directive in `go.mod`
- Build toolchain: the `toolchain` directive in `go.mod`, which CI and releases use
- Public library: `pkg/adguard`
- CLI entry point: `main.go`
- Canonical command tree: `cmd.NewRootCommand()`
- Canonical local task interface: `Taskfile.yml`
- Release tagging: `task tag:bump-patch`, `tag:bump-minor`, or `tag:bump-major` pushes the next `vX.Y.Z` tag from a clean `main` that matches `origin/main`, which starts `release-stable.yaml`. It is a state-changing Git command, so run it only when the user authorizes that release.
- Canonical lint configuration: `build/golangci-lint/golangci-lint.yaml`
- Canonical Mockery configuration: `build/mockery/mockery.yaml`
- Generated CLI docs: `www/content/cli-reference/`
- Default credential store service: `agh-cli`

## Non-negotiable rules

- Do not use `rtk`; it is not installed on the development host.
- Do not run destructive or state-changing Git commands unless the user explicitly authorizes them.
- Never commit, push, reset, checkout, stash, or clean without explicit authorization.
- Preserve all pre-existing uncommitted work. Inspect overlapping files before editing.
- Never hand-edit generated Go code, generated Mockery files, or Hugo `public/` output.
- Never change `issues.fix` away from `true` in the golangci-lint configuration. Autofix is intentional.
- For a one-off non-mutating lint check, use the CLI flag `--fix=false`; do not copy or modify the configuration.
- Do not add file-wide `//nolint` directives. Suppressions are item-scoped, specific, and require a concrete reason.
- Suppress a verified gosec false positive with `// #nosec <rule> -- <reason>` on the flagged line. The standalone gosec scan in the security workflow ignores `//nolint`.
- Do not weaken lint policy merely to silence a finding.
- Do not commit credentials, real `config.yaml` files, tokens, or private endpoints.

## Architecture

The intended dependency direction is:

```text
main.go
  -> cmd
    -> internal/prompt
    -> internal/flags -> internal/output
    -> internal/output -> internal/app and the domain value types
    -> internal/app
      -> internal/client | internal/filtering | internal/rewrite
        -> pkg/adguard
      -> internal/connection
        -> pkg/adguard
      -> internal/config | internal/credentials | internal/instance | internal/execution
```

- `cmd` contains Cobra command definitions only. A command binds an `internal/flags` container and calls `internal/app`. It hands the result to `internal/output`. A helper that holds logic belongs in the package that owns the concern, never in `cmd`, and that includes validation and formatting.
- `internal/flags` owns every command's flag values and bindings. It also owns flag validation that Cobra does not provide, and it turns flag values into requests and selections.
- `internal/output` owns rendering, from tables and reports to result lines and the layout of multi-instance output. It also declares the sort columns of each table. Every writer takes an `io.Writer`, so the command chooses the stream.
- `internal/prompt` owns operator input: hidden secret reads, redirected input, and confirmations.
- `internal/flags` and `internal/output` sit beside `cmd`. They read the result and request types of `internal/app` and the domain packages, and `internal/flags` takes the sort columns from `internal/output`. Neither is imported by `internal/app` or a domain package.
- `internal/app` is the glue between commands, domain packages, `pkg/adguard`, instance selection, and execution. Every use case a command runs is an `internal/app` call, the credential use cases included. `internal/app` never hands a command a domain object to call.
- The credential store of a run is carried on the context. A run that attaches none uses the operating system credential store, and a test attaches its own with `app.WithCredentialStore`.
- Requests from `cmd` carry only the operator's intent, such as selected names or `--all`. `internal/app` reads the configured instances from the run configuration itself.
- Domain packages own use cases, validation, request shaping, wildcard behavior, and result shaping.
- `pkg/adguard` owns transport, auth, timeouts, bounded responses, strict decoding, typed errors, and public domain types.
- `internal/config` owns local YAML persistence and resolving which file a run uses: the search order, the per-user path, and the write-path fallback. `internal/app` loads the resolved file and attaches it to the command context.
- `internal/credentials` owns the credential store adapter, the mounted-secret and environment readers, credential resolution, and the credential use cases in `Manager`. Commands reach `Manager` only through `internal/app`. It reaches the configuration through an interface it defines and never imports `internal/config`.
- `internal/instance` owns validated instance configuration and catalog selection.
- `internal/execution` owns ordered multi-target execution, cancellation, outcomes, error aggregation, and collecting per-target results.
- `internal/connection` builds the `pkg/adguard` client for a configured instance. It owns the base URL, the authentication choice, and the one request timeout every feature uses.

Do not let `cmd` import `pkg/adguard` for feature operations. Route feature behavior through `internal/app` and its domain package.

`cmd` may import the domain packages `internal/client`, `internal/filtering`, `internal/rewrite`, and `internal/credentials` for their value types only, such as requests, results, and sentinel errors. It never calls into them, not even a constructor, a method, or a conversion, so every behavior still goes through `internal/app`. `internal/app` does not copy or re-export a domain type that `cmd` can name directly. `cmd` never imports `pkg/adguard`, `internal/config`, `internal/instance`, `internal/execution`, or `internal/connection` in production code. Production `cmd` code declares no interface, because a command needs no seam of its own.

## Command construction

Every command tree must be constructed fresh:

- `cmd.NewRootCommand()` returns a new root tree.
- Each feature package exports `NewCommand()`.
- Each leaf command has an unexported constructor.
- Flags bind to an `internal/flags` container owned by the constructed command.
- No package-level Cobra command or flag state.
- No `init()` registration.
- Wiring shared by a family of subcommands, such as one constructor for several mutation commands, belongs in the owning package's `cmd.go`.
- Logic does not belong in `cmd`. It goes to the package that owns it:
  - rendering to `internal/output`
  - operator input to `internal/prompt`
  - flag validation and request shaping to `internal/flags`
  - composition to `internal/app`
  - domain rules to their domain package
- Do not create `wiring.go` or `output.go` aggregation files under `cmd`.

## Go and comment conventions

- The `go` directive in `go.mod` sets the syntax and standard library baseline. It names a language version, such as `1.27`, with no patch number. Raise it only to adopt a newer language version or standard library API.
- The `toolchain` directive names the exact Go release that every CI job and release build uses. A standard library security fix is a `toolchain` bump, which Renovate proposes.
- After a Go toolchain upgrade, run `task modernize`. It fails when the `go fix` modernizers would change the code, and `task modernize FIX=true` applies them.
- Prefer `errors.AsType`, `errors.Join`, `slices`, `maps`, and iterator helpers where appropriate.
- Use short, consistent receivers: `c` for `Client`, `i` for `Instance`, `m` for `Manager`, `t` for `TableWriter`.
- Do not mix pointer and value receivers on one type.
- Do not use named returns.
- Struct field order follows betteralign: `task fmt` applies it and `task lint` fails on a struct it would reorder. A struct whose field order is meaningful carries `// betteralign:ignore` on its `type` line and a doc comment that says why. Two cases come up: embedded fields, which `embeddedstructfieldcheck` requires first, and a field order that sets the key order of a JSON document.
- Wrap errors with lowercase context and `%w`.
- Use sentinel errors for matchable failure categories.
- Every Go file requires the copyright and SPDX header.
- Every declaration requires an identifier-first comment.
- Non-test functions use `Parameters:` and `Returns:` sections when applicable.
- Test functions have behavioral-summary comments only.
- Test helpers document only meaningful non-`t` parameters and real return values.
- Omit empty sections; never write `None`.

## Testing

- Unit tests belong in the package under test.
- Integration and contract tests belong in the external `_test` package when they exercise public behavior.
- Use `httptest.NewTestServer` for real HTTP contract coverage.
- Use `t.Context()` and `t.Parallel()` unless the test mutates process-global state, such as with `t.Setenv` or `t.Chdir`.
- Command tests execute with a context from `internal/app/apptest`, which carries a loaded configuration and a credential store. The default store is a generated mock with no expectations, so a command under test never reaches the host credential store. A test that exercises the store supplies its own with `apptest.StoreContext`.
- A command test controls a hidden prompt through `cmd.SetIn` with an input that implements `prompt.TerminalInput`.
- `pkg/adguard` domains have unit, integration, and fuzz files named:
  - `<domain>_test.go`
  - `<domain>_integration_test.go`
  - `<domain>_fuzz_test.go`
- Public library integration suites must cover request contracts, decoding, optional presence, malformed input, structured errors, response limits, and cancellation.
- Fuzz targets must be bounded, offline, deterministic, and assert structured error kinds.
- Preserve minimized fuzz corpora under `pkg/**/testdata/fuzz/`.

## Mockery

- Service interfaces live in their `pkg/adguard` domain files.
- Interfaces remain small and feature-scoped.
- Compile-time assertions that `*adguard.Client` satisfies each interface stay beside the interface.
- Run `task mocks` after interface changes.
- Generated mocks are disposable outputs; never edit them manually.
- Use generated mocks in consumer/application tests, not in `pkg/adguard` HTTP contract tests.

## Configuration safety

- Use `example/config.yaml` as the starting template. It documents every credential source.
- The lookup order is explicit `--config`, the per-user configuration file, then `./config.yaml`. The per-user file is `agh-cli/config.yaml` under the platform configuration root: `$XDG_CONFIG_HOME/agh-cli/config.yaml` (defaulting to `~/.config/agh-cli/config.yaml`) on Unix, `~/Library/Application Support/agh-cli/config.yaml` on macOS, and `%AppData%\agh-cli\config.yaml` on Windows. Resolve it with [os.UserConfigDir], never a hardcoded home path.
- The first write creates the per-user configuration file and its directory. A write never invents a path in the current working directory.
- Resolve and load the configuration file exactly once, in the root command's pre-run through `internal/app`, and attach the loaded configuration to the command context. Every read and every write of the run uses it. Never keep it in process-global state, and never configure a second search, because two resolutions drift and the explicit path then behaves differently from the default one.
- The configuration file is YAML only. `internal/config` refuses an extension other than `.yaml`, `.yml`, or none, because every write is YAML.
- Keys and instance names are case-sensitive. A name that differs from another only by letter case is refused by `instance add` and by the catalog, and is reported at load.
- A file with no content is not an error. Whitespace alone, including a tab, is an empty configuration that the first write replaces, because YAML forbids a tab as indentation and would otherwise reject a file that is visually empty.
- Every configuration error names the file that failed.
- A write preserves top-level keys agh-cli does not own, re-emitting them ahead of the keys it owns. Never silently drop an annotation or a key another tool reads.
- A write follows a symlinked configuration to its target. A rename onto the link path would replace the link and leave the file the operator named unchanged.
- A write refuses to overwrite a file that changed after it was read, so a concurrent editor or a second process cannot have its change discarded silently.
- Instances that fail validation are reported as a warning at load, never as a load failure, because a hard failure would make a broken instance impossible to remove. A stanza that cannot be decoded is reported the same way and written back unchanged. A key agh-cli does not read inside an instance or credential stanza is reported as well and kept on every write.
- Use `chmod 600 config.yaml` for files containing credentials. The configuration manager already writes mode 600.
- Never treat local test credentials as repository content, and never include them in output, tests, or commits.

## Credential safety

- Instance passwords belong in the operating system credential store by default. `internal/credentials` wraps it behind the project-owned `Store` interface.
- Do not expose the keyring library's error taxonomy or platform-specific behavior through `cmd`, `internal/app`, or `pkg/adguard`. Wrap it in `internal/credentials`.
- A secret must never appear in an error, a status value, a log line, a test fixture, or documentation. Errors may carry the service, the credential key, the file path, or the variable name.
- Supported `credential.source` values are `keyring`, `file`, `env`, `plaintext`, and `none`. A configured source is the only source that is read; an unreadable credential is an error, never a fallback.
- `file` and `env` sources belong to an external system. Never delete, rewrite, or detach them from the CLI.
- `agh-cli instance remove <instance>` deletes the password it kept in the credential store, and only that. A `file`, `env`, `plaintext`, or `none` instance leaves the store untouched, and a key another configured instance still reads is kept. The store delete happens before the configuration write, so a failed delete keeps the instance and a failed write converges on a retry.
- `agh-cli instance credentials` has no `get` subcommand on purpose. `agh-cli instance add` publishes no username or password flag, and none may be added back. Do not add a command that prints a secret or a flag that accepts one as an argument.
- Rotation is a repeated `agh-cli instance credentials password set <instance>`, not a separate command.
- The username and the password are managed independently, and each owns its own command subtree: `agh-cli instance credentials username set|status|clear` and `agh-cli instance credentials password set|status|clear`. A username is configuration and is written to the configuration file; a password is a secret and lives in the credential store. Never let one write touch the other.
- `agh-cli instance credentials migrate` stays at the group level, because it moves a whole instance from the legacy model, where a username was written at creation alongside a plaintext password, onto the current one. Do not move it into either subtree.

## Documentation and generated content

- `tools/docgen` introspects `cmd.NewRootCommand()`.
- Run `task docs` after command metadata or flag changes.
- Run `task docs-check` before submitting command changes.
- `README.md`, `www/content/_index.md`, `www/content/getting-started/_index.md`, and `example/config.yaml` are hand-maintained; `www/content/cli-reference/**` is generated.
- Hugo documentation lives under `www` and requires Hugo Extended.
- Never commit `www/public/`, root `public/`, `.hugo_build.lock`, `bin/`, or `dist/`.

## Validation

Use the configured autofix behavior for the normal lint pass:

```bash
golangci-lint run --fix --config build/golangci-lint/golangci-lint.yaml ./...
```

Use the CLI flag for non-mutating verification only:

```bash
golangci-lint run --fix=false --config build/golangci-lint/golangci-lint.yaml ./...
```

Before completion, run:

```bash
gofmt -w <changed Go files>
go test -race -covermode=atomic ./...
go vet ./...
staticcheck ./...
task docs-check
```

`task check` is a local subset of CI, not a full replacement for the GitHub Actions checks.
