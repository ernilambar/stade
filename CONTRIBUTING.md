# Contributing

See [AGENTS.md](AGENTS.md) for setup, commands, conventions, release rules and
the quality gate.

1. Create a branch (fork first if you lack write access).
2. Make your changes and pass the quality gate.
3. Open a pull request; CI must pass before merging.

Report bugs through the [issue tracker](https://github.com/ernilambar/stade/issues).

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

## Manual test checklist

- Add, start, stop, restart, edit, and remove a script.
- Quit the app; running services keep running.
- Log out and back in; started services run, stopped services stay stopped.
- `kill -9 <pid>` restarts when “Restart on crash” is on.
- A clean exit (code 0) is not restarted.
- Login Items shows scripts under Stade, not several “zsh” entries.
- The log view shows output; a bad command shows “command not found”.
