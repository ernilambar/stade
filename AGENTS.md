# AGENTS.md

## Overview

A macOS SwiftUI app that manages background scripts as launch agents: add, edit, remove, start,
stop, and read logs without an external process manager. Swift 5.9+, SwiftUI/AppKit, macOS 15+ on
Apple Silicon, no third-party dependencies.

## Setup

Requires macOS 15+ on Apple Silicon and Swift 5.9+ from the Command Line Tools; Xcode is not needed and there is no Xcode project.

```sh
xcode-select --install   # once, if `swift --version` fails
swift test
./scripts/dev.sh
```

No dependencies to install. `swift build` produces a bare binary; `scripts/bundle.sh` wraps it into
`build/<config>/<APP_NAME>.app`. The `Release` workflow publishes `Stade-macos-arm64.zip` from a `v*` tag.

## Commands

| Command                                           | Purpose                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------- |
| `swift build`                                     | Build the app binary (`-Xswiftc -warnings-as-errors` to typecheck)              |
| `swift test`                                      | Run tests (swift-testing; XCTest is unavailable without Xcode)                  |
| `bash -n scripts/*.sh && shellcheck scripts/*.sh` | Syntax-check and lint shell scripts                                             |
| `npx prettier@3 --write "**/*.md"`                | Format Markdown; match surrounding style for Swift and shell                    |
| `./scripts/bundle.sh`                             | Build the app bundle (`--release` for an optimized build)                       |
| `make build`                                      | Release package `build/Stade-<version>.zip` (`ZIP_NAME`, `OUTPUT_DIR` override) |
| `./scripts/dev.sh`                                | Install and relaunch the app (Debug; `--release` for Release)                   |
| `./scripts/install.sh`                            | Install the latest GitHub release                                               |
| `npx @nilambar/flatlog@3.4.0`                     | Changelog: `bullet "<Prefix: text>"`, `release <version>`, `next`, `validate`   |

## Release

- Version lives only in `Config/App.xcconfig` (`APP_VERSION`, `APP_BUILD`); `scripts/bundle.sh` writes them into the
  generated `Info.plist`. Set `APP_VERSION` (and `APP_BUILD` if needed); never add or hardcode a version in Swift
  sources or scripts.
- The user creates and pushes `v<APP_VERSION>` (for example `v0.2.0`). Agents never commit, push, or create,
  move, or delete tags. The `Release` workflow's `verify` job fails when the tag and `APP_VERSION` differ, then `build`
  publishes `Stade-macos-arm64.zip` to the GitHub release.
- Rebuild an existing release by re-running that tag's `Release` workflow run: it rebuilds the same tag and replaces
  the asset and the Homebrew cask checksum without retagging, using the workflow file from that run's commit.
- Local package: `make build` (or `./scripts/build.sh`) writes `build/Stade-<version>.zip`; the workflow runs
  `ZIP_NAME=Stade-macos-arm64 OUTPUT_DIR=dist ./scripts/build.sh`.
- Before tagging, cut the `CHANGELOG.md` section with flatlog `release <version>`, then run `validate` and fix every
  error; the `Release` workflow fails if the version has no notes. Afterwards, start the next block with `next`.

## Conventions

- App identity lives only in `Config/App.xcconfig` (`APP_NAME`, `APP_BUNDLE_ID`); the Swift module is always
  `AppCore`. Read the name and bundle ID from `Bundle` via `AppInfo`; never hardcode the product name or slug in
  sources. UI text uses `AppInfo.name`, plist and log paths come from `LaunchAgentStore`/`AppInfo`, and plist keys
  stay vendor-neutral (for example `AppCommand`), not app-named.
- The plists in `~/Library/LaunchAgents/` are the only source of truth (no database). Labels are
  `AppInfo.agentLabelPrefix + name`, logs live under `AppInfo.logDirectory`, and removing a script keeps its log.
- All launchd access goes through `Launchctl` and its injectable `Runner`; views never shell out. Run launchctl
  and file I/O off the main actor and publish results on it. Treat "already loaded" bootstrap and "not loaded"
  bootout as success.
- Commands run as `/bin/zsh -l -i -c <command>`. Prepend `exec ` only to simple commands (no `&&`, `||`, `;`, `|`,
  `&`, or newlines), and read the user's command back from `AppCommand`, never from `ProgramArguments`.
- Keep the app sandbox off, ad-hoc signing, deployment target 15.0, arm64-only builds (`--arch arm64`), and zero
  third-party dependencies. Never commit generated artifacts: `build/`, `.build/`, and `dist/` are ignored.

## Gotchas

- There is no asset catalog: `scripts/bundle.sh` writes `Info.plist` (there is no plist file) and builds the icon
  from `Resources/AppIcon.iconset` with `iconutil` (`actool` needs Xcode). Bundle resources are copied by
  `bundle.sh`, not by SwiftPM.
- Write `@StateBox`, never `@State`: in the macOS 27 SDK `@State` is a macro whose plugin ships only with Xcode, and
  the `StateBox` alias selects the property wrapper so the Command Line Tools build keeps working. Avoid other
  SwiftUI macros (`#Preview`, `@Entry`) for the same reason.
- `KeepAlive.SuccessfulExit` implies `RunAtLoad`, so "Start at login: off" is implemented by `launchctl disable`
  after `Launchctl.start`; a disabled job keeps its crash restarts but is not loaded at login.
- Under `swift test` there is no app bundle, so `AppInfo.bundleID` is empty; tests must not assume a real bundle ID.
- With Command Line Tools 6.4, `swift test` sometimes fails with `plugin for module 'TestingMacros' not found`;
  rerun it. That error is a toolchain bug, not a test failure. Never report tests as passing from a run that hit
  it; rely on CI.

## Quality gate

GitHub Actions is the gate. `CI` runs on pushes to `main` and non-draft pull requests (also
`workflow_dispatch`): `lint` (ubuntu) runs `bash -n scripts/*.sh` and `shellcheck scripts/*.sh`;
`build-and-test` (macos-26) runs `swift build -Xswiftc -warnings-as-errors`, `swift test`, and
`./scripts/bundle.sh --release`. `Release` runs `swift test` before packaging.

`CI` skips changes that touch none of the `paths` in `ci.yml`, such as Markdown-only edits; for those, the local
checks are the gate. Otherwise a task is done only when CI passes; ask the user to push and report the CI result.
Run before handing off, from the repository root; all must pass:

1. `npx prettier@3 --check "**/*.md"`
2. `bash -n scripts/*.sh && shellcheck scripts/*.sh`
3. `swift build -Xswiftc -warnings-as-errors`
4. `swift test` (rerun if it hits the `TestingMacros` toolchain bug)
5. `./scripts/bundle.sh`
