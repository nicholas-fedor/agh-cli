# Contributing to agh-cli

Thank you for your interest in improving agh-cli. This document describes the repository's current architecture, development workflow, and contribution requirements.

## Project overview

agh-cli is a Go CLI for managing multiple AdGuard Home instances. It also publishes `pkg/adguard`, a reusable Go client for the complete AdGuard Home v1 HTTP API.

The project is licensed under the GNU Affero General Public License v3.0 or later.

## Prerequisites

Install the following tools:

- [Go](https://go.dev/)
- [Task](https://taskfile.dev/)
- [golangci-lint v2](https://golangci-lint.run/)
- [betteralign](https://github.com/dkorunic/betteralign)
- [Mockery v3](https://vektra.github.io/mockery/)
- [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)
- [Hugo Extended](https://gohugo.io/installation/) for documentation development
- GoReleaser v2 and Cosign for release work

Run the project tool installer:

```bash
task setup
```

`task setup` downloads Go modules and installs Go-based development tools.

To inspect optional tools:

```bash
task check-tools
```

The tool installer intentionally tracks the current upstream tool releases. Reproducibility for released binaries comes from the pinned CI actions and GoReleaser configuration, not from local `@latest` tool installs.

## Repository architecture

The dependency direction is:

```text
main.go
  -> cmd/*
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

- `main.go` is the process entry point.
- `cmd/**` defines Cobra commands and nothing else.
- `internal/flags` holds every command's flag values and bindings, and builds requests from them.
- `internal/output` renders tables, reports, and result lines to an `io.Writer`.
- `internal/prompt` reads secrets and confirmations from the operator.
- `internal/app` coordinates application use cases and multi-instance execution. Commands reach every use case through it, the credential use cases included.
- `internal/client`, `internal/filtering`, and `internal/rewrite` contain domain behavior.
- `internal/config`, `internal/instance`, and `internal/execution` own configuration, catalog selection, and ordered execution. `internal/config` also resolves which configuration file a run uses.
- `internal/connection` builds the `pkg/adguard` client for a configured instance, with one request timeout for every feature.
- `internal/credentials` owns the credential store adapter, the mounted-file and environment readers, credential resolution, and the credential use cases in `Manager`, which commands reach only through `internal/app`. It reaches the configuration through an interface it defines and never imports `internal/config`.
- `pkg/adguard` is the public, generated-code-independent AdGuard Home client.
- `tools/docgen` generates the Hugo CLI reference from the Cobra tree.
- `www` is the Hugo documentation module.

Do not import `pkg/adguard` from `internal` implementation details that should be exposed as domain types, and never make `pkg/adguard` depend on `internal/**` or `cmd/**`.

## Command package rules

Command packages are thin adapters. They may:

- define Cobra commands, including Cobra's own argument checks such as `cobra.ExactArgs`;
- bind an `internal/flags` container to the command being constructed;
- pass the command context and the flag values to the application layer;
- hand the results to an `internal/output` writer with the stream it should use.

They may name the value types of the domain packages `internal/client`, `internal/filtering`, `internal/rewrite`, and `internal/credentials`, such as a request, a result, or a sentinel error. Every behavior goes through `internal/app`, so `internal/app` never copies or re-exports a domain type the commands can name directly.

They must not:

- call into a domain package, including its constructors and type conversions;
- import `pkg/adguard`, `internal/config`, `internal/instance`, `internal/execution`, or `internal/connection`;
- read the configuration file directly for feature operations;
- construct `pkg/adguard` clients directly;
- implement domain algorithms;
- perform multi-instance orchestration;
- format output themselves;
- read operator input themselves;
- validate flag values themselves;
- declare an interface or another seam for tests;
- own shared package-level command or flag state.

Every command tree must be constructed fresh:

- each leaf command has an unexported constructor;
- each package exports `NewCommand()`;
- flags bind to an `internal/flags` container owned by the constructed command;
- no `init()` function registers commands or flags;
- `cmd.NewRootCommand()` returns a fresh root tree for execution and documentation.

Place wiring shared by several subcommands, such as one constructor for a family of mutation commands, in that package's `cmd.go`. Logic never goes in `cmd`. It belongs to the package that owns it:

- rendering to `internal/output`;
- operator input to `internal/prompt`;
- flag validation and request shaping to `internal/flags`;
- composition to `internal/app`;
- domain rules to their domain package.

Do not create `wiring.go` or `output.go` aggregation files under `cmd`.

## Code style

### Headers and package documentation

Every Go file starts with:

```go
// Copyright (c) 2026 - Nicholas Fedor <nick@nickfedor.com>
// SPDX-License-Identifier: AGPL-3.0-or-later
```

Each package must have package documentation, preferably in `doc.go`.

### Comments

- Every exported and unexported declaration must be documented.
- Declaration comments begin with the declared identifier.
- Function comments include `Parameters:` and `Returns:` sections when applicable.
- Omit empty sections; never write `None`.
- Test function comments contain a behavioral summary only.
- Test utility functions document meaningful non-`t` parameters and actual return values.
- Comments use natural English sentences ending in periods.

### Go conventions

- The `go` directive in `go.mod` sets the language and standard library baseline. It names a language version, such as `1.27`, with no patch number. Raise it only to adopt a newer language version or standard library API.
- The `toolchain` directive names the exact Go release that every CI job and release build uses. A standard library security fix is a `toolchain` bump, which Renovate proposes.
- Use modern standard-library APIs such as `errors.AsType`, `errors.Join`, `slices`, `maps`, and iterator helpers where applicable.
- Use short, consistent receiver names: `c` for `Client`, `i` for `Instance`, `m` for `Manager`, `t` for `TableWriter`.
- Do not mix pointer and value receivers on one type.
- Do not use named returns.
- Wrap errors with concise lowercase context and `%w`.
- Use sentinel errors instead of dynamic inline errors where callers may match them.
- Keep imports grouped as standard library, third-party, then `github.com/nicholas-fedor/agh-cli`.

### Lint suppressions

`nolint` directives are item-scoped only. A file-wide `//nolint` is not acceptable.

Use scoped golangci-lint configuration for recurring policy. The repository currently documents these exceptions in `build/golangci-lint/golangci-lint.yaml`:

- `tagliatelle` is excluded for `pkg/adguard`, whose JSON tags mirror AdGuard's snake-case API;
- `max-public-structs` is excluded for `pkg/adguard`, whose public types mirror the OpenAPI surface;
- `goconst` ignores tests;
- revive function length is excluded for table-driven tests.

Never modify lint configuration merely to hide a new finding.

The security workflow also runs gosec on its own and ignores `nolint` directives. Suppress a verified gosec false positive with `// #nosec <rule> -- <justification>` on the flagged line.

## Development commands

The Taskfile is the canonical cross-platform interface. Run `task --list` to see every task.

| Action | Task |
| --- | --- |
| Build | `task build` |
| Test with race detection and the coverage gate | `task test` |
| Fuzz | `task fuzz` |
| Benchmark | `task bench` |
| Format | `task fmt` |
| Lint and autofix | `task lint` |
| Vet | `task vet` |
| Tidy modules | `task tidy` |
| Update dependencies | `task update` |
| Check for go fix modernizations | `task modernize` |
| Scan for vulnerabilities | `task vuln` |
| Generate mocks | `task mocks` |
| Generate CLI docs | `task docs` |
| Verify docs drift | `task docs-check` |
| Serve docs | `task docs-serve` |
| Local checks | `task check` |
| Install and uninstall | `task install`, `task uninstall` |
| Local images | `task release:snapshot` |
| Tag a release | `task tag:bump-patch`, `tag:bump-minor`, or `tag:bump-major` |

### Lint autofix

`build/golangci-lint/golangci-lint.yaml` intentionally sets `issues.fix: true`, and `task lint` applies fixes. Run it when you want autofixes.

For a read-only verification run, use the CLI override:

```bash
golangci-lint run --fix=false --config build/golangci-lint/golangci-lint.yaml ./...
```

Do not copy or modify the lint configuration for a one-off non-mutating check.

### Tests

The CI test command enables the race detector. `task test` runs the tests the same way and writes `coverage.out`. It fails when total coverage drops below 80%, with the generated mocks left out of the total.

`task fuzz` runs each fuzz target for 30 seconds. Set `FUZZTIME` to change that, for example `task fuzz FUZZTIME=2m`.

`task check` is a fast local subset, not a complete replacement for CI.

## Testing conventions

### Package selection

- Regular unit tests are white-box tests in the package under test.
- Black-box contract and integration tests use the external `_test` package.
- Fuzz tests are white-box unless external visibility is specifically required.
- Use `t.Context()` rather than `context.Background()` in tests.
- Use `t.Parallel()` unless the test mutates process-global state, such as with `t.Setenv` or `t.Chdir`.
- Execute a command under test with a context from `internal/app/apptest`, which carries a loaded configuration and a credential store. The default store fails the test on any call, so a test never reaches the host credential store. Use `apptest.StoreContext` to supply a store with expectations, and drive a hidden prompt through `cmd.SetIn` with an input that implements `prompt.TerminalInput`.

### `pkg/adguard` test tiers

Each library domain has three files:

```text
<domain>_test.go               package adguard
<domain>_integration_test.go  package adguard_test
<domain>_fuzz_test.go          package adguard
```

Integration tests use the concrete `adguard.Client` and `httptest.NewTestServer`. Public library contract tests must not mock the library's own interfaces.

A new domain's integration suite must cover:

- exact request contracts;
- JSON response decoding;
- optional-field preservation;
- malformed input;
- structured status errors;
- structured response errors;
- response-size limits;
- cancellation.

Fuzz targets must be bounded, offline, deterministic, and assert structured error kinds. Keep regression corpora under `pkg/**/testdata/fuzz/`; they are intentionally unignored by the repository `.gitignore`.

## Mockery

Service interfaces belong in their domain files and must remain small and feature-scoped. The concrete `*adguard.Client` satisfies each interface, and compile-time assertions must remain next to the interface.

Generate mocks with:

```bash
task mocks
```

Generated files live under:

- `pkg/adguard/mocks/`
- `internal/execution/mocks/`

Never edit generated mocks manually. Regenerate them and review the diff.

Use generated mocks in consumer/application tests. Do not use them to test `pkg/adguard`'s own HTTP behavior.

## Configuration and credentials

Configuration lookup order is:

1. an explicit `--config` path;
2. the per-user configuration file;
3. `./config.yaml`.

The per-user file is `agh-cli/config.yaml` under the platform configuration root:

| Platform | Path |
| ---------- | ------ |
| Linux and other Unix | `$XDG_CONFIG_HOME/agh-cli/config.yaml`, defaulting to `~/.config/agh-cli/config.yaml` |
| macOS | `~/Library/Application Support/agh-cli/config.yaml` |
| Windows | `%AppData%\agh-cli\config.yaml` |

The first command that writes a configuration creates the per-user file in step 2, including its directory, so a fresh install never drops a configuration into whatever directory it was run from. Step 3 exists so a project can pin its own configuration.

The root command resolves and loads the file once, through `internal/app`, and attaches the loaded configuration to the command context. Every read and every write of the run uses that one configuration, and nothing keeps it in process-global state. An explicit `--config` path therefore behaves exactly like the default: a missing file is created on first write, and a path that is a directory is refused by name. A file with no content is not an error, so a stray tab or a trailing space cannot block every command.

The file is YAML only. A path with an extension other than `.yaml`, `.yml`, or none is refused, because every write is YAML. Keys and instance names are case-sensitive, and an instance name that differs from another only by letter case is refused.

The configuration file is treated as owned by the operator. A write preserves top-level keys agh-cli does not own, follows a symlink to the file it names rather than replacing the link, and refuses to overwrite a file that changed after it was read. An instance that fails validation is reported as a warning at load rather than failing the load, so a broken instance can still be removed. An instance stanza that cannot be decoded is reported the same way and is written back unchanged. A key agh-cli does not read is reported too and kept on every write, so a misspelled key is never silently ignored or dropped.

Start from `example/config.yaml`, which documents every credential source. Never commit a real `config.yaml`, credentials, tokens, or private instance endpoints. Configuration files containing credentials must be readable only by their owner:

```bash
chmod 600 config.yaml
```

If a credential is ever committed or exposed, remove it and rotate it immediately with `agh-cli instance credentials password set <instance>`.

### Credential model

- The operating system credential store is the default store: the macOS Keychain, the Linux and BSD Secret Service, or the Windows Credential Manager. It is reached through `internal/credentials` behind the project-owned `Store` interface, so no `pkg/adguard`, `internal/app`, or `cmd` code may name a go-keyring error or its platform behavior.
- `credentials.service` in the configuration file is the store namespace, defaulting to `agh-cli`. A credential key is the `--key` value of `set`, then the configured `credential.key`, then the instance name. Keys never embed a host.
- Supported `credential.source` values are `keyring`, `file`, `env`, `plaintext`, and `none`. A configured source is the only source that is read, so an unreadable credential is an error rather than a fallback.
- `file` and `env` sources are owned by Docker, Kubernetes, systemd, Vault, or the operator. `clear` refuses them, and no change to those instances may be made from the CLI.
- A secret must never reach an error, a status value, a log line, a test fixture, or documentation. Errors may carry the service, the key, the file path, or the variable name.
- `agh-cli instance credentials` deliberately has no `get` subcommand, and `agh-cli instance add` publishes no username or password flag. Do not reintroduce a command that prints a secret or a flag that takes one as an argument.
- A username is configuration rather than a secret. It is stored in the configuration file and changed with `agh-cli instance credentials username set <instance> <username>`; a password is a secret and lives only in the credential store. The two are managed independently, so a change to one must never rewrite the other.
- The command tree mirrors that split. `username set`, `username status`, and `username clear` live under `agh-cli instance credentials username`, and the password equivalents under `agh-cli instance credentials password`, with one command package per subtree. `migrate` stays at the group level because it moves a whole instance from the legacy model, where a username was written at creation alongside a plaintext password, onto the current one.

### Documentation duties for a credential change

A user-visible credential change must update, in the same change:

- `README.md`, including the credential workflow and the source table;
- `www/content/_index.md` and `www/content/getting-started/_index.md`;
- `example/config.yaml`, when a field or source changes;
- the generated `www/content/cli-reference/` output via `task docs`.

## Documentation

The CLI reference is generated from the Cobra tree:

```bash
task docs
task docs-check
task docs-serve
```

- `task docs` regenerates `www/content/cli-reference/`.
- `task docs-check` fails when committed output is stale.
- `task docs-serve` requires Hugo Extended and may download the hextra module on first use.
- Do not commit Hugo's `public/` output or `.hugo_build.lock`.

When a command's `Use`, `Short`, `Long`, `Example`, flags, or subcommands change, regenerate and commit the CLI reference.

## Commit messages and changelog

Commit messages follow Conventional Commits:

```text
feat(clients): add client search
fix(config): tighten config permissions
docs(readme): clarify install flow
```

The changelog is generated from commit history by git-cliff. Do not edit `CHANGELOG.md` manually.

Use imperative, present-tense subjects and keep scopes focused.

## Pull request expectations

Before opening a pull request:

1. Keep the diff focused on one logical concern.
2. Add or update tests for behavior changes.
3. Run autofix lint, tests with the race detector, vet, and static analysis.
4. Regenerate mocks when interfaces change.
5. Run `task docs-check` when commands change.
6. Update README and documentation site content when user-facing behavior changes.
7. Do not include generated build output, local configuration, or credentials.

## Release overview

Stable releases are triggered by tags matching `vX.Y.Z`. Nightly image builds run from `main`.

Tag a release with `task tag:bump-patch`, `tag:bump-minor`, or `tag:bump-major`. The task fetches origin first. It refuses unless HEAD is a clean `main` that matches `origin/main` and has no release tag. It also refuses `--force`, because `--force` skips those checks. It asks for confirmation and then pushes an annotated `vX.Y.Z` tag, which starts `release-stable.yaml`.

Maintainers must use GoReleaser through CI rather than publishing locally. Release automation requires:

- GitHub Actions environment `CI` with the required secrets;
- GoReleaser v2;
- Cosign keyless signing;
- Docker Hub and GHCR credentials for image publication.

Use the stable workflow's `dry_run` input to produce a snapshot without publishing.

## License

By contributing, you agree that your contributions are licensed under the GNU Affero General Public License v3.0 or later.
