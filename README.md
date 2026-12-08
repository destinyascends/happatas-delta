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

The mobile row has a **dbg** button beside the 1/2/3 modes. It toggles a live readout: build string,
character state and which camera path the zoom is using. Display only, nothing is written.

r8-r26 also had a **DIAGNOSTICS** box in Menu > Settings with a silent collector and a report export.
r27 removed that box; the dbg button is the diagnostics now.

## Controls

Touch-driven: `1` idle, `2` create, `3` test. In create mode the pad exposes pause, look-around,
frame stepping, return, delete and optimize.

## Revisions

- r30 - the tool is sealed off from the place it runs in. `pcall`, `rawget`, `type`, `task`, `os`
        and the rest are captured once at load, so nothing that runs later can rebind them under
        it. Every callback it connects and every thread it starts runs inside a guard: an error
        from a game object is counted, named once in the dbg panel, and the handler returns
        instead of taking the beat loop down with it. A frame loader takes its character once
        per frame, so a respawn mid-frame cannot half-apply a frame
- r29 - every camera probe is rawget/pcall-guarded. Games that ship HD Admin raise from `__index`
        on any member a Signal connection does not own, and the heap scan that finds the
        ZoomController touches every table, so one connection aborted the zoom lookup every two
        seconds and took frame loading (and the animation replay behind it) down with it. Camera
        work can no longer abort SetStats, UpdateCamera or LoadFrame
- r28 - dbg panel now reports the rig (R6/R15), whether the TAS animate engine took over, and the
        camera/zoom path, so a broken zoom or animation can be diagnosed from the panel
- r27 - Settings diagnostics box removed (the dbg button keeps the live panel); zoom no longer writes
        Player.CameraMaxZoomDistance, the clamp that kept zoom-out dead after create mode
- r8 - diagnostics mode with silent collection and an export button
- r7 - diagnostics moved to Menu > Settings
- r6 - on-screen diagnostics; mode switches can no longer lose the pad's buttons
- r5 - zoom routed to the ZoomController; r3 behaviour restored
- r4 - attempted zoom fix, broke replay/pause (superseded)
- r3 - tap-to-quit watcher teardown
- r2 - mobile create controls follow the mode
- r1 - Delta paths, startup report

Not affiliated with the original HappaTAS authors.
