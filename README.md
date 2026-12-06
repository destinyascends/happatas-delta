# HappaTAS Delta

Single-file HappaTAS 2.32 port for the **Delta** executor (iOS/Android). Client-side only: no server,
no DataStore. Saves go to Delta's workspace folder (`HappaTAS/...` inside the executor's writable root). On Android
that is `/storage/emulated/0/Delta/HappaTAS/`; on iOS it lives inside Delta's app container and is
reachable through the Files app.

## Run it

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/destinyascends/happatas-delta/main/HappaTAS.lua"))()
```

The URL always serves the current build. The first line printed in-game is the build string
(`HappaTAS 2.32-r8 (2026-12-06)`), so you can tell whether a saved entry is stale.

## Versioned copies

Every release is kept under `versions/`, e.g. `.../main/versions/HappaTAS-2.32-r8.lua`.

## Diagnostics

Menu > Settings has a **DIAGNOSTICS** box:

- **mode: ON/OFF** - while on, the script silently collects state samples, its own log lines and a
  GUI dump. Nothing is written until you press export.
- **export report** - writes a text file to `HappaTAS/Diagnostics/<PlaceId>-<timestamp>.txt` inside the
  same workspace
  next to your TAS saves. The panel shows the exact path it wrote.
- The report contains: build, place/job, executor capability table, every setting, a live state
  sample, the last error, a UI tree dump (name/class/visible/size) and the event log.

## Controls

Touch-driven: `1` idle, `2` create, `3` test. In create mode the pad exposes pause, look-around,
frame stepping, return, delete and optimize.

## Revisions

- r8 - diagnostics mode with silent collection and an export button
- r7 - diagnostics moved to Menu > Settings
- r6 - on-screen diagnostics; mode switches can no longer lose the pad's buttons
- r5 - zoom routed to the ZoomController; r3 behaviour restored
- r4 - attempted zoom fix, broke replay/pause (superseded)
- r3 - tap-to-quit watcher teardown
- r2 - mobile create controls follow the mode
- r1 - Delta paths, startup report

Not affiliated with the original HappaTAS authors.
