# HappaTAS Delta

Single-file HappaTAS 2.32 port for the **Delta** executor (iOS/Android). Client-side only: no server,
no DataStore. Saves go to `/storage/emulated/0/Delta/HappaTAS/`.

## Run it

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/destinyascends/happatas-delta/main/HappaTAS.lua"))()
```

The URL always serves the current build. The first line printed in-game is the build string
(`HappaTAS 2.32-r7 (2026-12-06)`), so you can tell whether a saved entry is stale.

## Versioned copies

Every release is also kept under `versions/`, e.g.
`.../main/versions/HappaTAS-2.32-r7.lua`, so a known-good build can be pinned.

## Controls

Touch-driven: `1` idle, `2` create, `3` test. In create mode the pad exposes pause, look-around,
frame stepping, return, delete and optimize. Menu → Settings holds the live **DIAGNOSTICS** panel
(mode, frames, rig, HRP, zoom controller, last error).

## Revisions

- r7 - diagnostics moved to Menu > Settings
- r6 - on-screen diagnostics; mode switches can no longer lose the pad's buttons
- r5 - zoom routed to the ZoomController; r3 behaviour restored
- r4 - attempted zoom fix, broke replay/pause (superseded)
- r3 - tap-to-quit watcher teardown
- r2 - mobile create controls follow the mode
- r1 - Delta paths, startup report

Not affiliated with the original HappaTAS authors.
