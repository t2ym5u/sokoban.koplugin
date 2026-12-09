# Changelog

All notable changes to this project will be documented in this file.

Reconstructed from this repository's git history: each release lists the
feature and fix commits it carried. Version bumps, screenshot additions
and CI syncs are left out.

## [1.5.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.5.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) now reach the gaps between the floor cells and the box outlines.
  Thin grid lines draw exactly as before.

## [1.5.0] - 2026-12-09

### Added
- Records (menu → Records): levels solved, best time per difficulty and
  the streak of days with a level solved, without a hint or the solution.
- The Dashboard marks the Daily Challenge done once today's level is
  solved, rather than as soon as it is opened.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.4.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.4.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.4.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.4.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.4.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.4.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.4.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.4.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.4.0] - 2026-11-04

### Added
- Levels solved in the fewest pushes now get a star: the *Level* list shows ★
  for a level solved in the fewest pushes without a hint, ✓ for any other solve,
  and the *Difficulty* menu shows "Solved: x/y · minimum: z". A later
  solve in the fewest pushes turns a ✓ into a ★; a slower one never takes a
  ★ away. Levels solved before this version keep their ✓.
- A win that used a hint (even one only shown, not played) now says so
  instead of claiming the fewest pushes: a level solved with
  help doesn't earn the star.

## [1.3.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.3.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.
- Uses less memory: the level bank loads when the game opens and is freed
  when it closes.

## [1.3.0] - 2026-11-03

### Added
- 372 new levels in four difficulties (Beginner, Intermediate, Advanced,
  Expert), each proven solvable and shown with the fewest pushes it takes.
  They replace the 20 old levels, six of which could not be solved.
- Your progress is kept: solved levels get a check mark in the new *Level*
  menu, the *Difficulty* menu shows how many you have solved, and "New game"
  opens the next level you haven't solved yet.
- Hint: the first tap marks the box to push next and the square it goes to,
  the second does it. It works from any position, and says so when a box is
  stuck for good.
- Show solution: steps through an optimal solution, forwards and back.
- Daily Challenge: the same level for everyone today.

### Changed
- The position is saved with its moves, so Undo still works after you close
  and reopen the game. A game in progress from 1.2 starts on a new level.
- ◀ and ▶ move through the levels of the current difficulty.
- The arrows grey out once the level is solved, and the bar under them turns
  into "New game".

## [1.2.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.2.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.2.0] - 2026-10-30

### Added
- "Restart level" in the title-bar menu.

### Changed
- Redesigned play screen: the level is larger, filling the room the controls
  leave. The arrows form a proper cross around Undo, and ◀ Restart ▶ sit in a
  full-width bar below it.
- The status line reads "Level 3/50 · Boxes: 2/4 · Moves: 31 · Pushes: 9"
  (the level number used to be a dead button between ◀ and ▶) and wraps in
  landscape instead of being cut off.
- The rules describe the actual controls: tap a cell to step towards it or
  use the arrows, Restart to start the level over, ◀ / ▶ to change level.

### Fixed
- The blank area around a level was painted as floor, so the level looked
  surrounded by a field of playable squares. Only the inside of the walls is
  drawn as floor now.

## [1.1.19] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.


## [1.1.18] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.1.17] - 2026-08-05

### Added
- Add ES and DE translations

### Changed
- Add issue/PR templates and CONTRIBUTING.md

## [1.1.16] - 2026-08-04

### Changed
- Symlink common/ to shared game-common

## [1.1.14] - 2026-07-29

### Fixed
- Require("PLUGIN_MODULE") collision -- switch to path-scoped lrequire

## [1.1.13] - 2026-07-29

### Fixed
- Drop deprecated name field from _meta.lua

## [1.1.10] - 2026-07-28

### Changed
- Add GPL-3.0 LICENSE

## [1.1.7] - 2026-07-21

### Added
- Own translations locally instead of via game-common

## [1.1.5] - 2026-07-15

### Added
- Adopt TitleBar header, sync common/ with game-common

## [1.1.4] - 2026-07-13

### Fixed
- OnCellTap gesture arg was nil + LuaJIT // compat + simplify countBoxes status (v1.1.4)

## [1.1.3] - 2026-07-10

### Fixed
- Wire cellTapCallback/cellHoldCallback in screen (broke after rename)

## [1.1.2] - 2026-07-10

### Changed
- Remove ../game-common/ fallback from package.path

### Fixed
- Gesture tap detection (GestureRange range function)

## [1.1.1] - 2026-07-10

### Changed
- Rename onCellTap/onCellHold → cellTapCallback/cellHoldCallback + v1.1.1

## [1.1.0] - 2026-07-08

### Added
- I18n FR/EN translation + bump to 1.1.0

## [1.0.1] - 2026-07-07

### Fixed
- Correct text vertical centering in board widget
