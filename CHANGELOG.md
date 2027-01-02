<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Switch to install-cosign-action by @nicholas-fedor in [#233](https://github.com/nicholas-fedor/agh-cli/pull/233)

### Chores

- Update peter-evans/create-pull-request action to v8.1.7 by @renovate[bot] in [#235](https://github.com/nicholas-fedor/agh-cli/pull/235)
- Update golangci/golangci-lint-action action to v10 by @renovate[bot] in [#211](https://github.com/nicholas-fedor/agh-cli/pull/211)

## [0.2.2] - 2027-01-02

### Chores

- Update copyright year to 2027 by @nicholas-fedor in [#230](https://github.com/nicholas-fedor/agh-cli/pull/230)
- Update peter-evans/create-pull-request action to v8.1.6 by @renovate[bot] in [#228](https://github.com/nicholas-fedor/agh-cli/pull/228)
- Update peter-evans/create-pull-request action to v8.1.5 by @renovate[bot] in [#226](https://github.com/nicholas-fedor/agh-cli/pull/226)
- Update nicholas-fedor/actionlint-action action to v1.0.21 by @renovate[bot] in [#224](https://github.com/nicholas-fedor/agh-cli/pull/224)
- Update nicholas-fedor/govulncheck-action action to v1.1.4 by @renovate[bot] in [#222](https://github.com/nicholas-fedor/agh-cli/pull/222)
- Update codecov/codecov-action action to v7.2.0 by @renovate[bot] in [#219](https://github.com/nicholas-fedor/agh-cli/pull/219)
- Update nicholas-fedor/go-proxy-pull-action action to v1.1.53 by @renovate[bot] in [#217](https://github.com/nicholas-fedor/agh-cli/pull/217)
- Update nicholas-fedor/actionlint-action action to v1.0.20 by @renovate[bot] in [#216](https://github.com/nicholas-fedor/agh-cli/pull/216)
- Update securego/gosec action to v2.31.0 by @renovate[bot] in [#214](https://github.com/nicholas-fedor/agh-cli/pull/214)
- Update module golang.org/x/term to v0.49.0 by @renovate[bot] in [#210](https://github.com/nicholas-fedor/agh-cli/pull/210)
- Update step-security/harden-runner action to v2.24.1 by @renovate[bot] in [#209](https://github.com/nicholas-fedor/agh-cli/pull/209)
- Update module golang.org/x/sys to v0.51.0 by @renovate[bot] in [#208](https://github.com/nicholas-fedor/agh-cli/pull/208)

## [0.2.1] - 2026-12-20

### Chores

- Update module github.com/stretchr/objx to v0.9.0 by @renovate[bot] in [#205](https://github.com/nicholas-fedor/agh-cli/pull/205)
- Update alpine docker tag to v3.25.1 by @renovate[bot] in [#204](https://github.com/nicholas-fedor/agh-cli/pull/204)
- Update module github.com/zalando/go-keyring to v0.2.9 by @renovate[bot] in [#200](https://github.com/nicholas-fedor/agh-cli/pull/200)
- Update peter-evans/create-pull-request action to v8.1.4 by @renovate[bot] in [#199](https://github.com/nicholas-fedor/agh-cli/pull/199)
- Add a security policy by @nicholas-fedor in [#197](https://github.com/nicholas-fedor/agh-cli/pull/197)
- Build with the go 1.27.5 toolchain by @nicholas-fedor in [#195](https://github.com/nicholas-fedor/agh-cli/pull/195)
- Update nicholas-fedor/govulncheck-action action to v1.1.3 by @renovate[bot] in [#193](https://github.com/nicholas-fedor/agh-cli/pull/193)
- Update github/codeql-action digest to 536ab0c by @renovate[bot] in [#192](https://github.com/nicholas-fedor/agh-cli/pull/192)
- Update sigstore/cosign-installer action to v4.1.4 by @renovate[bot] in [#189](https://github.com/nicholas-fedor/agh-cli/pull/189)
- Update github/codeql-action digest to 915412f by @renovate[bot] in [#188](https://github.com/nicholas-fedor/agh-cli/pull/188)
- Update anchore/sbom-action action to v0.24.4 by @renovate[bot] in [#186](https://github.com/nicholas-fedor/agh-cli/pull/186)

### Fixed

- Resolve gosec findings by @nicholas-fedor in [#201](https://github.com/nicholas-fedor/agh-cli/pull/201)

## [0.2.0] - 2026-11-21

### Changed

- Drop the ignored method parameter from postJSON by @nicholas-fedor in [#184](https://github.com/nicholas-fedor/agh-cli/pull/184)
- Stop pinning the go version outside go.mod by @nicholas-fedor in [#178](https://github.com/nicholas-fedor/agh-cli/pull/178)

### Chores

- Update github/codeql-action digest to 1bd86f2 by @renovate[bot] in [#176](https://github.com/nicholas-fedor/agh-cli/pull/176)
- Update ossf/scorecard-action action to v2.6.0 by @renovate[bot] in [#174](https://github.com/nicholas-fedor/agh-cli/pull/174)
- Update step-security/harden-runner action to v2.23.0 by @renovate[bot] in [#172](https://github.com/nicholas-fedor/agh-cli/pull/172)

### Fixed

- Align wire fields with the AdGuard Home server by @nicholas-fedor in [#180](https://github.com/nicholas-fedor/agh-cli/pull/180)

### Removed

- Remove APIs that AdGuard Home v1 dropped by @nicholas-fedor in [#182](https://github.com/nicholas-fedor/agh-cli/pull/182)

## [0.1.3] - 2026-11-17

### Changed

- Order struct fields with betteralign by @nicholas-fedor in [#170](https://github.com/nicholas-fedor/agh-cli/pull/170)

### Chores

- Add the house-style tasks to the Taskfile by @nicholas-fedor in [#168](https://github.com/nicholas-fedor/agh-cli/pull/168)
- Update module golang.org/x/term to v0.48.0 by @renovate[bot] in [#164](https://github.com/nicholas-fedor/agh-cli/pull/164)
- Update module golang.org/x/sys to v0.50.0 by @renovate[bot] in [#162](https://github.com/nicholas-fedor/agh-cli/pull/162)
- Update module github.com/spf13/pflag to v1.1.0 by @renovate[bot] in [#163](https://github.com/nicholas-fedor/agh-cli/pull/163)
- Update module go.yaml.in/yaml/v4 to v4.0.0 by @renovate[bot] in [#161](https://github.com/nicholas-fedor/agh-cli/pull/161)
- Update step-security/harden-runner action to v2.22.4 by @renovate[bot] in [#160](https://github.com/nicholas-fedor/agh-cli/pull/160)
- Update alpine docker tag to v3.24.4 by @renovate[bot] in [#157](https://github.com/nicholas-fedor/agh-cli/pull/157)
- Update peter-evans/create-pull-request action to v8.1.3 by @renovate[bot] in [#158](https://github.com/nicholas-fedor/agh-cli/pull/158)
- Update github/codeql-action digest to 33d7b85 by @renovate[bot] in [#156](https://github.com/nicholas-fedor/agh-cli/pull/156)
- Update sigstore/cosign-installer action to v4.1.3 by @renovate[bot] in [#159](https://github.com/nicholas-fedor/agh-cli/pull/159)
- Add release and check taskfile tasks and remove makefile by @nicholas-fedor in [#153](https://github.com/nicholas-fedor/agh-cli/pull/153)
- Update actions/setup-go digest to d8cbb80 by @renovate[bot] in [#150](https://github.com/nicholas-fedor/agh-cli/pull/150)
- Update docker/login-action digest to 8aa5831 by @renovate[bot] in [#151](https://github.com/nicholas-fedor/agh-cli/pull/151)
- Update module go.yaml.in/yaml/v4 to v4.0.0-rc.7 by @renovate[bot] in [#147](https://github.com/nicholas-fedor/agh-cli/pull/147)
- Update module go.yaml.in/yaml/v3 to v3.0.6 by @renovate[bot] in [#146](https://github.com/nicholas-fedor/agh-cli/pull/146)
- Update step-security/harden-runner action to v2.22.3 by @renovate[bot] in [#144](https://github.com/nicholas-fedor/agh-cli/pull/144)

### Fixed

- Report the version injected at build time by @nicholas-fedor in [#155](https://github.com/nicholas-fedor/agh-cli/pull/155)

## [0.1.2] - 2026-10-24

### Changed

- Keep only command definitions in the command layer by @nicholas-fedor in [#134](https://github.com/nicholas-fedor/agh-cli/pull/134)
- Embed the credential removal in the instance remove result by @nicholas-fedor in [#130](https://github.com/nicholas-fedor/agh-cli/pull/130)
- Let commands place the instance separator by @nicholas-fedor in [#129](https://github.com/nicholas-fedor/agh-cli/pull/129)
- Share feature management wiring by @nicholas-fedor in [#123](https://github.com/nicholas-fedor/agh-cli/pull/123)
- Use domain value types instead of app copies by @nicholas-fedor in [#121](https://github.com/nicholas-fedor/agh-cli/pull/121)
- Move config path resolution into the config package by @nicholas-fedor in [#117](https://github.com/nicholas-fedor/agh-cli/pull/117)
- Move credential use cases into a manager by @nicholas-fedor in [#115](https://github.com/nicholas-fedor/agh-cli/pull/115)
- Share instance execution across features by @nicholas-fedor in [#113](https://github.com/nicholas-fedor/agh-cli/pull/113)
- Load the configuration once without viper by @nicholas-fedor in [#111](https://github.com/nicholas-fedor/agh-cli/pull/111)
- Adopt current exhaustive option names by @nicholas-fedor in [#101](https://github.com/nicholas-fedor/agh-cli/pull/101)
- Exempt structured adguard errors from wrapcheck by @nicholas-fedor in [#99](https://github.com/nicholas-fedor/agh-cli/pull/99)
- Skip git validation on nightly builds by @nicholas-fedor in [#43](https://github.com/nicholas-fedor/agh-cli/pull/43)

### Chores

- Update securego/gosec action to v2.30.0 by @renovate[bot] in [#126](https://github.com/nicholas-fedor/agh-cli/pull/126)
- Update docker/login-action digest to 81c6f93 by @renovate[bot] in [#125](https://github.com/nicholas-fedor/agh-cli/pull/125)
- Update alpine:3.24.3 docker digest to be26560 by @renovate[bot] in [#119](https://github.com/nicholas-fedor/agh-cli/pull/119)
- Update alpine:3.24.3 docker digest to b341357 by @renovate[bot] in [#109](https://github.com/nicholas-fedor/agh-cli/pull/109)
- Remove unused codacy configuration by @nicholas-fedor in [#105](https://github.com/nicholas-fedor/agh-cli/pull/105)
- Lock file maintenance by @renovate[bot] in [#69](https://github.com/nicholas-fedor/agh-cli/pull/69)
- Update alpine docker tag to v3.24.3 by @renovate[bot] in [#96](https://github.com/nicholas-fedor/agh-cli/pull/96)
- Update nicholas-fedor/govulncheck-action action to v1.1.2 by @renovate[bot] in [#95](https://github.com/nicholas-fedor/agh-cli/pull/95)
- Update github/codeql-action digest to 9b32540 by @renovate[bot] in [#92](https://github.com/nicholas-fedor/agh-cli/pull/92)
- Update cimg/go:1.27.3 docker digest to 68e5086 by @renovate[bot] in [#91](https://github.com/nicholas-fedor/agh-cli/pull/91)
- Update commitlint monorepo to v21.2.4 by @renovate[bot] in [#89](https://github.com/nicholas-fedor/agh-cli/pull/89)
- Update cimg/go docker tag to v1.27.3 by @renovate[bot] in [#87](https://github.com/nicholas-fedor/agh-cli/pull/87)
- Update step-security/harden-runner action to v2.22.2 by @renovate[bot] in [#86](https://github.com/nicholas-fedor/agh-cli/pull/86)
- Update dependency @types/bun to v1.4.3 by @renovate[bot] in [#83](https://github.com/nicholas-fedor/agh-cli/pull/83)
- Update github/codeql-action digest to 6f2ac81 by @renovate[bot] in [#82](https://github.com/nicholas-fedor/agh-cli/pull/82)
- Update module github.com/stretchr/objx to v0.8.0 by @renovate[bot] in [#80](https://github.com/nicholas-fedor/agh-cli/pull/80)
- Update module github.com/godbus/dbus/v5 to v5.2.4 by @renovate[bot] in [#78](https://github.com/nicholas-fedor/agh-cli/pull/78)
- Update module github.com/stretchr/objx to v0.7.0 by @renovate[bot] in [#76](https://github.com/nicholas-fedor/agh-cli/pull/76)
- Update nicholas-fedor/govulncheck-action action to v1.1.1 by @renovate[bot] in [#74](https://github.com/nicholas-fedor/agh-cli/pull/74)
- Update goreleaser/goreleaser-action digest to a4f02ab by @renovate[bot] in [#72](https://github.com/nicholas-fedor/agh-cli/pull/72)
- Update ossf/scorecard-action action to v2.5.0 by @renovate[bot] in [#70](https://github.com/nicholas-fedor/agh-cli/pull/70)
- Update module github.com/godbus/dbus/v5 to v5.2.3 by @renovate[bot] in [#67](https://github.com/nicholas-fedor/agh-cli/pull/67)
- Update module golang.org/x/term to v0.47.0 by @renovate[bot] in [#66](https://github.com/nicholas-fedor/agh-cli/pull/66)
- Update cimg/go docker tag to v1.27.2 by @renovate[bot] in [#62](https://github.com/nicholas-fedor/agh-cli/pull/62)
- Update module golang.org/x/text to v0.43.0 by @renovate[bot] in [#63](https://github.com/nicholas-fedor/agh-cli/pull/63)
- Update module golang.org/x/sys to v0.49.0 by @renovate[bot] in [#61](https://github.com/nicholas-fedor/agh-cli/pull/61)
- Update nicholas-fedor/actionlint-action action to v1.0.19 by @renovate[bot] in [#57](https://github.com/nicholas-fedor/agh-cli/pull/57)
- Update nicholas-fedor/govulncheck-action action to v1.1.0 by @renovate[bot] in [#58](https://github.com/nicholas-fedor/agh-cli/pull/58)
- Lock file maintenance by @renovate[bot] in [#47](https://github.com/nicholas-fedor/agh-cli/pull/47)
- Update github/codeql-action digest to 24c5418 by @renovate[bot] in [#54](https://github.com/nicholas-fedor/agh-cli/pull/54)
- Update step-security/harden-runner action to v2.22.1 by @renovate[bot] in [#52](https://github.com/nicholas-fedor/agh-cli/pull/52)
- Update actions/upload-artifact action to v7.0.2 by @renovate[bot] in [#50](https://github.com/nicholas-fedor/agh-cli/pull/50)
- Update step-security/harden-runner action to v2.22.0 by @renovate[bot] in [#48](https://github.com/nicholas-fedor/agh-cli/pull/48)
- Update anchore/sbom-action action to v0.24.3 by @renovate[bot] in [#45](https://github.com/nicholas-fedor/agh-cli/pull/45)
- Update module github.com/imfing/hextra to v0.13.0 by @renovate[bot] in [#41](https://github.com/nicholas-fedor/agh-cli/pull/41)

### Fixed

- Print a run failure once without usage by @nicholas-fedor in [#142](https://github.com/nicholas-fedor/agh-cli/pull/142)
- Cover the filtering and version command runs by @nicholas-fedor in [#140](https://github.com/nicholas-fedor/agh-cli/pull/140)
- Write instance and credential results to stdout by @nicholas-fedor in [#136](https://github.com/nicholas-fedor/agh-cli/pull/136)
- Sort rewrite answers in one consistent order by @nicholas-fedor in [#132](https://github.com/nicholas-fedor/agh-cli/pull/132)

### Removed

- Remove unused output helpers and the command import tests by @nicholas-fedor in [#138](https://github.com/nicholas-fedor/agh-cli/pull/138)
- Remove unused circleci configuration by @nicholas-fedor in [#107](https://github.com/nicholas-fedor/agh-cli/pull/107)
- Remove commit lint workflow by @nicholas-fedor in [#103](https://github.com/nicholas-fedor/agh-cli/pull/103)

## [0.1.1] - 2026-09-29

### Added

- Add Docker Hub repository overview by @nicholas-fedor in [#29](https://github.com/nicholas-fedor/agh-cli/pull/29)

### Changed

- Split username and password into command groups by @nicholas-fedor in [#33](https://github.com/nicholas-fedor/agh-cli/pull/33)
- Skip workflow linting for release tags by @nicholas-fedor in [#27](https://github.com/nicholas-fedor/agh-cli/pull/27)

### Chores

- Update nicholas-fedor/go-proxy-pull-action action to v1.1.52 by @renovate[bot] in [#37](https://github.com/nicholas-fedor/agh-cli/pull/37)

### Fixed

- Delete the stored password when removing an instance by @nicholas-fedor in [#39](https://github.com/nicholas-fedor/agh-cli/pull/39)
- Stop the configuration from losing data or blocking a command by @nicholas-fedor in [#35](https://github.com/nicholas-fedor/agh-cli/pull/35)
- Create the first config in the per-user configuration directory by @nicholas-fedor in [#31](https://github.com/nicholas-fedor/agh-cli/pull/31)

## [0.1.0] - 2026-09-27

### Changed

- Pass GoReleaser arguments without empty newlines by @nicholas-fedor in [#25](https://github.com/nicholas-fedor/agh-cli/pull/25)
- Handle clean changelog pull requests by @nicholas-fedor in [#24](https://github.com/nicholas-fedor/agh-cli/pull/24)
- Skip commit lint for changelog-only pull requests by @nicholas-fedor in [#22](https://github.com/nicholas-fedor/agh-cli/pull/22)
- Update pkg.go.dev after stable releases by @nicholas-fedor in [#18](https://github.com/nicholas-fedor/agh-cli/pull/18)
- Upload coverage to Codecov by @nicholas-fedor in [#8](https://github.com/nicholas-fedor/agh-cli/pull/8)
- Initialize agh-cli CLI and library by @nicholas-fedor

### Chores

- Lock file maintenance by @renovate[bot] in [#14](https://github.com/nicholas-fedor/agh-cli/pull/14)
- Pin dependencies by @renovate[bot] in [#1](https://github.com/nicholas-fedor/agh-cli/pull/1)
- Update dependency typescript to v7 by @renovate[bot] in [#11](https://github.com/nicholas-fedor/agh-cli/pull/11)
- Update actions/setup-go action to v7 by @renovate[bot] in [#10](https://github.com/nicholas-fedor/agh-cli/pull/10)
- Update commitlint monorepo to v21.2.3 by @renovate[bot] in [#9](https://github.com/nicholas-fedor/agh-cli/pull/9)
- Update alpine docker tag to v3.24.2 by @renovate[bot] in [#6](https://github.com/nicholas-fedor/agh-cli/pull/6)
- Update github/codeql-action digest to 2892aa5 by @renovate[bot] in [#5](https://github.com/nicholas-fedor/agh-cli/pull/5)
- Update actions/setup-go digest to 924ae3a by @renovate[bot] in [#2](https://github.com/nicholas-fedor/agh-cli/pull/2)

### Fixed

- Support absolute paths on Windows by @nicholas-fedor in [#20](https://github.com/nicholas-fedor/agh-cli/pull/20)

### New Contributors

- @github-actions[bot] made their first contribution in [#26](https://github.com/nicholas-fedor/agh-cli/pull/26)
- @nicholas-fedor made their first contribution in [#25](https://github.com/nicholas-fedor/agh-cli/pull/25)
- @renovate[bot] made their first contribution in [#14](https://github.com/nicholas-fedor/agh-cli/pull/14)

## Compare Releases

- [unreleased](https://github.com/nicholas-fedor/agh-cli/compare/v0.2.2...HEAD)
- [0.2.2](https://github.com/nicholas-fedor/agh-cli/compare/v0.2.1...v0.2.2)
- [0.2.1](https://github.com/nicholas-fedor/agh-cli/compare/v0.2.0...v0.2.1)
- [0.2.0](https://github.com/nicholas-fedor/agh-cli/compare/v0.1.3...v0.2.0)
- [0.1.3](https://github.com/nicholas-fedor/agh-cli/compare/v0.1.2...v0.1.3)
- [0.1.2](https://github.com/nicholas-fedor/agh-cli/compare/v0.1.1...v0.1.2)
- [0.1.1](https://github.com/nicholas-fedor/agh-cli/compare/v0.1.0...v0.1.1)

<!-- generated by git-cliff -->
