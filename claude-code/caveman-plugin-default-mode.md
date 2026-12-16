# Caveman plugin: default mode and headless sessions

Observed with the `caveman` Claude Code plugin 4.2.0 on Windows 11, read from its SessionStart hook (`src/hooks/caveman-activate.js`) and its config module (`src/hooks/caveman-config.js`).

## Which mode a session starts in

Default-mode resolution, first match wins:

1. Environment variable `CAVEMAN_DEFAULT_MODE`.
2. Repo-local `.caveman/config.json` or `.caveman.json` (`defaultMode`), searched up to the filesystem root.
3. User config `defaultMode`: `$XDG_CONFIG_HOME/caveman/config.json`, otherwise `%APPDATA%\caveman\config.json` then `~/.config/caveman/config.json` on Windows.
4. The built-in default, `caveman`.

Valid values include `off`, `caveman`, `ultracave`, `megacave` and the startup policy `manual` (starts inactive; explicit activation still works).

## Headless sessions start inactive

A session whose `CLAUDE_CODE_ENTRYPOINT` starts with `sdk-` (every `claude -p` / stream-json process, see [headless-stream-json-sessions.md](headless-stream-json-sessions.md)) starts under the `manual` policy unless `CAVEMAN_DEFAULT_MODE` is set in its environment. A user config file does not override this, because the check only looks at the environment variable. Symptom: every file under `~/.claude/.caveman-sessions/` reads `off` even though the plugin is enabled.

Fix: put `CAVEMAN_DEFAULT_MODE=caveman` in the environment of the process that spawns the headless session (a user-level variable is not enough for a service started before it was set).

## Per-session state

The active mode is stored per session in `~/.claude/.caveman-sessions/<session id>.mode`; the literal text `off` means off. Loading the `caveman` skill switches the current session on; the file then reads the new mode.
