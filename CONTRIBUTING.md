# Contributing

## Requirements

- macOS 15+, Apple Silicon, Swift 5.9+ via Command Line Tools
  (`xcode-select --install`) or Xcode
- No third-party dependencies

## Setup

There is no Xcode project; build from the terminal:

```sh
swift build            # compile
./scripts/bundle.sh    # build/debug/Stade.app (--release for Release)
./scripts/dev.sh       # install Debug in /Applications and relaunch
```

Use `@StateBox`, not `@State`: the macOS 27 SDK's `@State` macro needs an
Xcode-only plugin.

## Tests

```sh
swift test
```

Tests use swift-testing (`@Test`, `#expect`). With Command Line Tools 6.4 a
run can fail with `plugin for module 'TestingMacros' not found`; that is a
toolchain bug, so rerun it. CI is the source of truth.

## Checks before a pull request

```sh
swift build -Xswiftc -warnings-as-errors
./scripts/bundle.sh
bash -n scripts/*.sh && shellcheck scripts/*.sh
```

`CI` adds `swift test` and runs these on every push to `main` and every
non-draft pull request; it must pass before merging.

## Code layout

| Path                                                                          | Purpose                                                 |
| ----------------------------------------------------------------------------- | ------------------------------------------------------- |
| `Sources/Script.swift`                                                        | Script model, plist encode/decode, command wrapping     |
| `Sources/LaunchAgentStore.swift`                                              | Plist read, write, delete                               |
| `Sources/Launchctl.swift`                                                     | launchctl calls, actions, status parsing                |
| `Sources/ScriptListModel.swift`                                               | Main-actor view model                                   |
| `Sources/ContentView.swift`                                                   | Main window, list, actions                              |
| `Sources/EditScriptView.swift`                                                | Add and edit sheet                                      |
| `Sources/LogView.swift`, `Sources/LogTextView.swift`, `Sources/LogFile.swift` | Log sheet, read-only text view, tail, merge, compaction |
| `Tests/`                                                                      | Unit tests                                              |
| `Resources/AppIcon.iconset`                                                   | App icon                                                |
| `Package.swift`                                                               | SwiftPM targets                                         |
| `scripts/bundle.sh`                                                           | Builds the `.app` and its `Info.plist`                  |
| `Config/App.xcconfig`                                                         | App name, bundle ID, version                            |

App identity lives only in `Config/App.xcconfig`; Swift code reads it via
`AppInfo`. See [AGENTS.md](AGENTS.md) for the full conventions.

## Release

```sh
./scripts/build.sh   # Release app, verified signature, build/Stade-<version>.zip
```

Set `ZIP_NAME` and `OUTPUT_DIR` to override the defaults; the workflow uses
`ZIP_NAME=Stade-macos-arm64 OUTPUT_DIR=dist ./scripts/build.sh`.

1. Bump `APP_VERSION` in `Config/App.xcconfig`.
2. Tag `v<version>` matching it and push the tag.
3. The `Release` workflow verifies the tag and publishes
   `Stade-macos-arm64.zip`.
4. To rebuild an existing release, re-run its `Release` workflow run from the
   Actions tab; it rebuilds that tag and replaces the asset and cask checksum.
   Never commit `build/` or `dist/`.

## Manual test checklist

- Add, start, stop, restart, edit, and remove a script.
- Quit the app; running services keep running.
- Log out and back in; started services run, stopped services stay stopped.
- `kill -9 <pid>` restarts when “Restart on crash” is on.
- A clean exit (code 0) is not restarted.
- Login Items shows scripts under Stade, not several “zsh” entries.
- The log view shows output; a bad command shows “command not found”.
