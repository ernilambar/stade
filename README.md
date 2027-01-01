# Stade

A native macOS app that runs background scripts as launch agents, with
add/edit/start/stop/remove controls and login-time startup.

[![Latest release](https://img.shields.io/github/v/release/ernilambar/stade?label=release&color=blue)](https://github.com/ernilambar/stade/releases/latest)
[![CI status](https://img.shields.io/github/actions/workflow/status/ernilambar/stade/ci.yml?branch=main&label=CI)](https://github.com/ernilambar/stade/actions/workflows/ci.yml)
[![Supported platforms](https://img.shields.io/badge/platform-macOS%2015%2B-blue?logo=apple)](#requirements)
[![License](https://img.shields.io/github/license/ernilambar/stade?label=license&color=blue)](LICENSE)

[Install](#install) · [Usage](#usage) · [Uninstall](#uninstall)

## Features

- Add, edit, remove, start, stop, and restart scripts from one window
- Runs each script as a launch agent, so it starts at login and survives
  quitting the app
- Optional restart-on-crash; a clean exit stays stopped
- Live status per script, with a built-in log viewer
- No third-party dependencies

## Requirements

macOS 15 or later on Apple Silicon (M1 or newer).

## Install

### Homebrew

```sh
brew install --cask ernilambar/tap/stade
```

The cask installs Stade into `/Applications` and removes the quarantine flag,
so the Gatekeeper step below only applies to a manual download.

### Install script

```sh
curl -fsSL https://raw.githubusercontent.com/ernilambar/stade/main/scripts/install.sh | sh
```

The script downloads the latest release and installs it into `/Applications`.

### Manual download

Download `Stade-macos-arm64.zip` from the
[latest release](https://github.com/ernilambar/stade/releases/latest), unzip
it, and move `Stade.app` to `/Applications`.

### First launch

Release builds are ad-hoc signed, not notarized. On macOS 15 and later,
right-click → Open no longer bypasses Gatekeeper for downloaded apps. Open the
app once, then go to System Settings → Privacy & Security and click
“Open Anyway”. Alternatively:

```sh
xattr -dr com.apple.quarantine /Applications/Stade.app
```

macOS may show a “Background item added” notice; this is normal. Keep Stade
allowed under System Settings → General → Login Items → Allow in the
Background.

## Usage

Stade runs each script as a launch agent. A script is a name, a command, and a
working directory; launchd starts the command in the background and keeps the
process alive according to the two toggles.

### How a script runs

| Field            | Meaning                                                    |
| ---------------- | ---------------------------------------------------------- |
| Name             | Agent name; lowercase letters, digits, `-`, `_`            |
| Command          | Shell command, run as `/bin/zsh -l -i -c <command>`        |
| Directory        | Absolute working directory; launchd does not expand `~`    |
| Start at login   | Load and run the agent when you log in                     |
| Restart on crash | Relaunch after a non-zero exit; a clean exit stays stopped |

The command must stay in the foreground. Do not add `&`, `nohup`, or a daemon
flag: the shell would exit, launchd would see a finished process, and
restart-on-crash would relaunch it in a loop. Stade adds `exec` to simple
commands automatically so launchd tracks the real process.

Output goes to `~/Library/Logs/Stade/<name>.log`; use **Logs** in the app to
read it. The viewer follows new output, can pause and search, and **Open in
Editor** opens the full file in your default text editor. **Stop** disables the
agent and unloads it, so it stays stopped across logins until you press
**Start**. Removing a script keeps its log.

### Serve a PHP app on one port

Use the PHP built-in server when you want a small app or API reachable at one
local address.

| Field            | Value                       |
| ---------------- | --------------------------- |
| Name             | `php-app`                   |
| Command          | `php -S 127.0.0.1:8080`     |
| Directory        | `/Users/you/Code/hello-php` |
| Start at login   | On                          |
| Restart on crash | On                          |

The server listens on port 8080 and stays in the foreground, which is exactly
what launchd supervises. Check it with `curl http://127.0.0.1:8080/`. Binding
`127.0.0.1` keeps it local to this Mac; use `0.0.0.0` only when you intend to
expose it to the network. The built-in server is single-threaded and meant for
development, not production traffic.

If `php` is not found, install PHP or put its absolute path in the command
(`/opt/homebrew/bin/php -S 127.0.0.1:8080`). If the port is already taken, the
log shows `Address already in use`; find the owner with
`lsof -nP -iTCP:8080 -sTCP:LISTEN`, then stop it or pick another port.

### Run a background worker

Long-running consumers — queue workers, pollers, WebSocket bridges — are a
better fit than cron jobs when they must stay connected between jobs.

| Field            | Value                    |
| ---------------- | ------------------------ |
| Name             | `queue-worker`           |
| Command          | `node worker.js`         |
| Directory        | `/Users/you/Code/my-app` |
| Start at login   | On                       |
| Restart on crash | On                       |

Restart-on-crash covers crashes and dropped connections; a clean exit stays
stopped, so a worker that finishes its work is not relaunched forever. Worker
frameworks that run in the foreground work unchanged; remove any daemon flag
from their commands.

## Update

With Homebrew:

```sh
brew upgrade --cask stade
```

Otherwise, run the install script again. It replaces
`/Applications/Stade.app` with the latest release and leaves your scripts and
logs in place.

## Uninstall

Remove each script in the app before deleting it.

Manual cleanup, for each script name:

```sh
launchctl bootout gui/$(id -u)/net.nilambar.stade.<name>
rm ~/Library/LaunchAgents/net.nilambar.stade.<name>.plist
```

Then remove the app. With Homebrew:

```sh
brew uninstall --cask stade
```

Otherwise:

```sh
rm -rf /Applications/Stade.app
```

Log files in `~/Library/Logs/Stade/` are kept. Deleting only the app leaves
the agents running at every login.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
to build it from source.

## License

[MIT](LICENSE) © Nilambar Sharma ([nilambar.net](https://nilambar.net/))
