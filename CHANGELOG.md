# Changelog

## [0.3.0] - 2026-12-21

### Changed
- The route, the hover point, the walking points and the editor points are shown with 3D texts instead of GTA markers. Flight rings and the parking bay stay.
- The marker style setting is removed.
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.
- Requires bxnde-bridge 0.29.0 or newer.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/modules/editor.lua`
- `client/modules/exam.lua`
- `client/modules/marker.lua`
- `locales/en.json`, `locales/hu.json`
- `web/*`

## [0.2.0] - 2026-12-20

### Added
- Player tutorial in the driving school window.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `locales/en.json`, `locales/hu.json`
- `web/*`

## [0.1.1] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.1.0] - 2026-12-19
- First version: driving school (A, B, C) and flight school (helicopter, plane).
- Theory exams with pictures, practical exams from 22 kinds of tasks.
- Schools, questions, routes and props are made in game on `/dmvconfig`.
- The examiner can talk with ElevenLabs voices, with subtitles.
- Licences work through bxnde-bridge.
- The speech models come from your own ElevenLabs account, like in bxnde-cinematic.
- The key hints are on the left side of the screen.
- The road part has turns with signals, speed zones, an emergency stop, a roadside stop, a lane change, traffic lights and a motorway.
- Higher speed limits on the road part, and time to slow down when the limit gets lower.
- Pedestrians only cross where the way is free (no guard rail or wall), and a stuck one never blocks the exam.
- The HUD shows the kilometres driven and left.
- A parked vehicle counts at once, without a key.
- A passed exam is added to the licence list of the framework (police tablets).
- The licence card can be collected at an office after the exam, instead of getting it at once.
- All markers are blue, and the parking places are drawn on the ground.
- The exam vehicle can keep its factory paint.
- The exam vehicle is made by the server, and the fee goes back when it is lost before the first task.
- Languages: Hungarian and English.

### Files
- `fxmanifest.lua`
- `client/*`
- `server/*`
- `shared/*`
- `locales/*.json`
- `web/*`
