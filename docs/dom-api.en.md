# pnpx Debug Handle API

> This document is generated from a static scan of the source; edits are rejected by the check.

## 0. Shape

```
window.__pnpx     Public: the four scopes plugins and docs rely on
  app     Page-level switches and panels (settings / tools / layers / about / PWA / device)
  session Reads and writes for this game (open / save / share / source / replay / progress / history)
  game    The board itself (`game.game` is the Game instance)
  plugin  Plugin-facing surface (manifest and the page handle `_self`)
```

Release builds expose only the public half; the internal debugging scope never ships.

Kind column: **read** = returns a value; **write** = changes a tier or switch; **action** = does something (side effects); **function** = plain function; **value** = non-function property.

## 1. Public `window.__pnpx`

### app

| Path | Kind | Purpose | Parameters |
| --- | --- | --- | --- |
| `__pnpx.app.settings` | object | Display settings: render toggles, fonts, theme, layers, background image |  |
| `__pnpx.app.settings.showGrid` | function | Whether grid lines are on |  |
| `__pnpx.app.settings.setShowGrid` | function | Toggle grid lines | on: boolean |
| `__pnpx.app.settings.dashedGrid` | function | Whether grid lines are dashed |  |
| `__pnpx.app.settings.setDashedGrid` | function | Toggle dashed grid lines | on: boolean |
| `__pnpx.app.settings.checker` | function | Checkered cell background (alternate shading for alignment) |  |
| `__pnpx.app.settings.setChecker` | function | Toggle the checkered background | on: boolean |
| `__pnpx.app.settings.outlinesOnDigits` | function | Whether digit outlines are on |  |
| `__pnpx.app.settings.setOutlinesOnDigits` | function | Toggle digit outlines | on: boolean |
| `__pnpx.app.settings.gridInGrids` | function | Draw an extra fine grid inside every subgrid |  |
| `__pnpx.app.settings.setGridInGrids` | function | Toggle the fine grid inside subgrids | on: boolean |
| `__pnpx.app.settings.emojiOutline` | function | Whether emoji outlines are on |  |
| `__pnpx.app.settings.setEmojiOutline` | function | Toggle emoji outlines | on: boolean |
| `__pnpx.app.settings.decoTextOutline` | function | Whether decorative-text outlines are on |  |
| `__pnpx.app.settings.setDecoTextOutline` | function | Toggle decorative-text outlines | on: boolean |
| `__pnpx.app.settings.highlightPeers` | function | Highlight cells in the same row / column / box |  |
| `__pnpx.app.settings.highlightConflictCands` | function | Highlight candidates that conflict with known digits |  |
| `__pnpx.app.settings.highlightSame` | function | Highlight cells holding the same digit as the selection |  |
| `__pnpx.app.settings.highlightPeerLine` | function | Highlight the same row / column (box excluded) |  |
| `__pnpx.app.settings.highlightPeerBox` | function | Highlight the same box (3x3 subgrid) |  |
| `__pnpx.app.settings.setHighlightPeers` | function | Toggle the peer highlight lines | on: boolean |
| `__pnpx.app.settings.setHighlightConflictCands` | function | Toggle red conflicting candidates | on: boolean |
| `__pnpx.app.settings.setHighlightSame` | function | Toggle same-digit highlighting | on: boolean |
| `__pnpx.app.settings.setHighlightPeerLine` | function | Toggle the row/column highlight lines | on: boolean |
| `__pnpx.app.settings.setHighlightPeerBox` | function | Toggle box highlighting | on: boolean |
| `__pnpx.app.settings.boardFont` | function | Font tier currently used for board digits |  |
| `__pnpx.app.settings.emojiFace` | function | Emoji glyph tier currently used on the board |  |
| `__pnpx.app.settings.setEmojiFace` | function | Switch the emoji glyph tier | name: glyph tier name |
| `__pnpx.app.settings.webFont` | function | Whether the web font is ready |  |
| `__pnpx.app.settings.setTextFont` | function | Change the font | font: font stack; weight: weight; fit: auto-fit; stripEmojiPresentation: strip emoji presentation |
| `__pnpx.app.settings.applySiteSettings` | function | Apply a batch of site-style settings at once (grid / highlights / fonts ...) | opts: settings object with the same fields as above |
| `__pnpx.app.settings.prefs` | function | Read-only snapshot of every interface preference |  |
| `__pnpx.app.settings.sound` | function | Sound state: muted / volume / play counts per event |  |
| `__pnpx.app.settings.setSoundMuted` | function | Mute or unmute | on: boolean; true mutes |
| `__pnpx.app.settings.setSoundOn` | function | Turn sound on or off (inverse of setSoundMuted) | on: boolean; true turns it on |
| `__pnpx.app.settings.toggleTheme` | function | Switch to the paired theme and return its name |  |
| `__pnpx.app.settings.glass` | function | Glass effect: preferred tier / effective tier / whether the machine supports it |  |
| `__pnpx.app.settings.setGlass` | function | Change the glass tier | level: off / normal / ultra |
| `__pnpx.app.settings.mode` | function | Render mode: preferred tier and effective tier |  |
| `__pnpx.app.settings.hideUserInput` | function | Hide user-entered digits |  |
| `__pnpx.app.settings.hideCandidates` | function | Hide candidates |  |
| `__pnpx.app.settings.hideDeco` | function | Hide drawing annotations (strokes / lines / shapes) |  |
| `__pnpx.app.settings.hideCellColors` | function | Hide background-cell colors |  |
| `__pnpx.app.settings.setHideUserInput` | function | Toggle user-entered digits | on: boolean |
| `__pnpx.app.settings.setHideCandidates` | function | Toggle candidate visibility | on: boolean |
| `__pnpx.app.settings.setHideDeco` | function | Toggle the decoration layer | on: boolean |
| `__pnpx.app.settings.setHideCellColors` | function | Toggle the cell-background layer | on: boolean |
| `__pnpx.app.settings.photo` | function | Custom background image state (set or not / URL / opacity) |  |
| `__pnpx.app.settings.setPhoto` | function | Use an image URL as the background | url: image URL |
| `__pnpx.app.settings.setPhotoAlpha` | function | Change background-image opacity | a: 0..1 |
| `__pnpx.app.settings.clearPhoto` | function | Remove the background image |  |
| `__pnpx.app.settings.backdrop` | function | Canvas backdrop: true = custom, false = plain color |  |
| `__pnpx.app.settings.setBackdrop` | function | Flip the backdrop setting | on: boolean |
| `__pnpx.app.settings.paperFrame` | function | Paper frame style: none / shadow / line |  |
| `__pnpx.app.settings.setPaperFrame` | function | Change the paper frame | mode: none / shadow / line |
| `__pnpx.app.tools` | object | Toolbar and panels: input pad, coloring, source editor, export, help |  |
| `__pnpx.app.tools.pane` | function | Which panel is open on the tools side |  |
| `__pnpx.app.tools.groups` | function | Open/closed state of both panel groups (tools / modes) |  |
| `__pnpx.app.tools.togglePanes` | function | Collapse both sides together, or restore them |  |
| `__pnpx.app.tools.noteScope` | function | One-click note range |  |
| `__pnpx.app.tools.setNoteScope` | function | Change the one-click note range | scope: grid / all |
| `__pnpx.app.tools.autoNote` | function | Whether notes are filled in automatically after placing a digit |  |
| `__pnpx.app.tools.setAutoNote` | function | Toggle automatic note filling | on: boolean |
| `__pnpx.app.tools.autoSingle` | function | Whether provable singles are filled in automatically after placing a digit |  |
| `__pnpx.app.tools.setAutoSingle` | function | Toggle automatic single filling (naked + hidden singles, stops when nothing is provable) | on: boolean |
| `__pnpx.app.tools.markCenter` | function | Whether one-click marking and auto-note write center notes |  |
| `__pnpx.app.tools.setMarkCenter` | function | Toggle "use center notes for one-click marking" | on: boolean |
| `__pnpx.app.tools.helpRowCount` | function | How many shortcuts the help card lists |  |
| `__pnpx.app.tools.keymapCount` | function | How many entries the keymap holds |  |
| `__pnpx.app.tools.exportInfo` | function | Diagnostics from the most recent export / print frame |  |
| `__pnpx.app.tools.exportFormats` | function | The three supported image export formats |  |
| `__pnpx.app.tools.exportFormat` | function | Currently selected export format |  |
| `__pnpx.app.tools.exportSheet` | function | Export one image | withSolution: boolean; format: format name (defaults to the current selection) |
| `__pnpx.app.tools.codeOpen` | function | Open or close the source dialog | on: boolean; omit to toggle |
| `__pnpx.app.tools.codeText` | function | Full text currently shown in the source tree |  |
| `__pnpx.app.tools.codeFold` | function | Collapse or expand one node of the source tree | path: path of that node |
| `__pnpx.app.tools.codeRows` | function | Row list of the source tree (line number / kind / path / foldable) |  |
| `__pnpx.app.tools.codeVisible` | function | Whether the source dialog is open |  |
| `__pnpx.app.tools.codeHidden` | function | Whether a given path is currently folded away | path: path |
| `__pnpx.app.tools.codeEdit` | function | Edit one line of the source | no: line number; value: new content |
| `__pnpx.app.tools.codePreviewNow` | function | Preview the current edit immediately |  |
| `__pnpx.app.tools.codeApply` | function | Apply every pending source edit |  |
| `__pnpx.app.tools.codeRevert` | function | Revert the source edits |  |
| `__pnpx.app.tools.codeResult` | function | Result text of the last apply / revert |  |
| `__pnpx.app.tools.codeHover` | function | Hover a source line (highlights the matching board elements) | no: line number |
| `__pnpx.app.tools.codeLocate` | function | Click a board cell and locate the matching source line | cell: cell index |
| `__pnpx.app.tools.codeFocus` | function | Which cells are currently marked |  |
| `__pnpx.app.tools.codeHits` | function | Index mapping source lines to board elements |  |
| `__pnpx.app.tools.codeMap` | function | Summary of the source-to-board mapping |  |
| `__pnpx.app.tools.codeMapAt` | function | Where a given cell lives in the source | cell: cell index |
| `__pnpx.app.tools.padMode` | function | Current input-pad mode: digit = place digits, candidate = mark candidates |  |
| `__pnpx.app.tools.colorTarget` | function | Current coloring target (which layer receives the color) |  |
| `__pnpx.app.tools.setColorTarget` | function | Change the coloring target (which layer receives the color) | target: target name |
| `__pnpx.app.tools.activeColor` | function | Currently selected color |  |
| `__pnpx.app.tools.isMarkerMode` | function | Whether the pad is in candidate-marking mode |  |
| `__pnpx.app.tools.markCycle` | function | Whether "cycle color on each stroke" is on |  |
| `__pnpx.app.tools.toggleDrawCycle` | function | Toggle "cycle color on each stroke" |  |
| `__pnpx.app.tools.cycleColor` | function | Advance to the next pen color |  |
| `__pnpx.app.tools.setPadMode` | function | Switch the input-pad mode | mode: digit / candidate |
| `__pnpx.app.chrome` | object | Startup fade-in and the interface strip (the "wait before showing" step) |  |
| `__pnpx.app.chrome.chrome` | function | Startup fade-in and the interface strip (the "wait before showing" step) |  |
| `__pnpx.app.chrome.chromeOpacity` | function | Computed opacity of an element right now | sel: CSS selector |
| `__pnpx.app.chrome.revealChrome` | function | Skip the "wait a moment before showing the UI" step | instant: boolean; true reveals immediately |
| `__pnpx.app.chrome.uiStrip` | function | State of the thin top strip after the UI is hidden |  |
| `__pnpx.app.chrome.sheetBox` | function | Geometry self-check of the mobile sheet (both edges / viewport / canvas) |  |
| `__pnpx.app.about` | object | The About dialog: open / close / the strings it shows |  |
| `__pnpx.app.about.open` | value | Open a game: by puzzle id / URL / payload / source id / built-in sample |  |
| `__pnpx.app.about.close` | value | Close the About dialog |  |
| `__pnpx.app.about.facts` | value | Strings the About card displays (brand / version / build id / license) |  |
| `__pnpx.app.pwa` | object | Service worker: live readings / check for a new version / unregister |  |
| `__pnpx.app.pwa.info` | value | Status summary for this game (text language may be given) | lang: zh / en; defaults to the current UI language |
| `__pnpx.app.pwa.update` | value | Ask once whether a new version should be applied |  |
| `__pnpx.app.pwa.unregister` | value | Unregister the service worker |  |
| `__pnpx.app.device` | object | Device tier and pointers: the mobile tier, pan mode, narrow test, multi-select |  |
| `__pnpx.app.device.panMode` | function | Whether pan mode is on |  |
| `__pnpx.app.device.setPanMode` | function | Toggle pan mode | on: boolean |
| `__pnpx.app.device.panDefault` | function | Pure predicate for the default pan-mode tier | coarse: coarse pointer; hover: hovering available |
| `__pnpx.app.device.mobileUi` | function | Whether the "mobile" tier is on |  |
| `__pnpx.app.device.mobileFor` | function | Pure predicate for the "mobile" tier | touch: touch device; narrow: narrow viewport |
| `__pnpx.app.device.setMobileUi` | function | Toggle the "mobile" tier (manual testing) | on: boolean |
| `__pnpx.app.device.deviceMode` | function | Device tier: mobile / desktop |  |
| `__pnpx.app.device.setDeviceMode` | function | Change the device tier | mode: 'mobile' / 'desktop' / 'auto' |
| `__pnpx.app.device.nextDeviceMode` | function | Cycle to the next device tier |  |
| `__pnpx.app.device.pointerHint` | function | Measured readings for the two primary-pointer probes (probes and tests only) |  |
| `__pnpx.app.device.narrow` | function | Whether the viewport counts as narrow right now |  |
| `__pnpx.app.device.narrowMaxPx` | function | Viewport width limit that defines "narrow" (pixels) |  |
| `__pnpx.app.device.multiSelect` | function | Whether multi-select mode is on |  |
| `__pnpx.app.device.setMultiSelect` | function | Toggle multi-select mode | on: boolean |
| `__pnpx.app.cursor` | object | Current pen-and-paper cursor state |  |
| `__pnpx.app.cursor.cursor` | function | Current pen-and-paper cursor state |  |

### session

| Path | Kind | Purpose | Parameters |
| --- | --- | --- | --- |
| `__pnpx.session.open` | object | Open a game: by puzzle id / URL / payload / source id / built-in sample |  |
| `__pnpx.session.open.openTarget` | function | Open a game from a puzzle id, URL or payload text | text: puzzle id, puzzle URL or payload text |
| `__pnpx.session.open.openById` | function | Open by source id | id: source id; opts: open options |
| `__pnpx.session.open.openPayload` | function | Open from text carrying a payload | text: payload text |
| `__pnpx.session.open.openDefaultPuzzle` | function | Lay out a known clean board (common in probes) |  |
| `__pnpx.session.open.openPicker` | function | Show the "open puzzle" panel |  |
| `__pnpx.session.open.pickerHeld` | function | Whether the "open puzzle" panel is force-held (the default-start gate) |  |
| `__pnpx.session.save` | object | Saves: status summary, write, read, trash |  |
| `__pnpx.session.save.info` | function | Status summary for this game (text language may be given) | lang: zh / en; defaults to the current UI language |
| `__pnpx.session.save.saveInfo` | function | Diagnostics of the last save write (bytes / steps / world size / slot key) |  |
| `__pnpx.session.save.storeBackend` | function | Which save backend is in use (localStorage / IndexedDB) |  |
| `__pnpx.session.save.saveSlot` | function | Slot key of the current save |  |
| `__pnpx.session.save.readSave` | function | Read one save as raw text | slug: puzzle slug |
| `__pnpx.session.save.saveDetail` | function | Read a save with details (which copy / whether either is corrupt / revisions) | slug: puzzle slug |
| `__pnpx.session.save.saveSource` | function | Restore the save's puzzle source into text with the payload | slug: puzzle slug |
| `__pnpx.session.save.saveStore` | function | Local save ledger (slots / trash / puzzle pool sizes) |  |
| `__pnpx.session.share` | object | Sharing: link and payload, apply payload |  |
| `__pnpx.session.share.shareLink` | function | Share link for this game | opts: { progress: false } omits progress |
| `__pnpx.session.share.sharePayload` | function | Share payload (readable text, equivalent to the saved .pnpx.txt) | opts: same as above |
| `__pnpx.session.share.applyShare` | function | Lay out the starting point of a game from share text | t: share text |
| `__pnpx.session.source` | object | Puzzle source: bind / unbind / refetch / rating |  |
| `__pnpx.session.source.source` | function | Puzzle source: bind / unbind / refetch / rating |  |
| `__pnpx.session.source.bindSource` | function | Bind a source by puzzle id or puzzle URL | t: puzzle id or puzzle URL |
| `__pnpx.session.source.unbindSource` | function | Unbind the source |  |
| `__pnpx.session.source.sourceRecall` | function | Recall a locally remembered binding by Sudokupad id without any request |  |
| `__pnpx.session.source.sourceRate` | function | Source-rating block (refreshed when details open) |  |
| `__pnpx.session.source.refreshSource` | function | Re-fetch the source page |  |
| `__pnpx.session.source.sourceFetches` | function | How many times the source page was fetched this session |  |
| `__pnpx.session.source.fitTitleNums` | function | Which chips survive in the title pill (and which were trimmed) |  |
| `__pnpx.session.replay` | object | Replay and timer: import / export / pause / restart |  |
| `__pnpx.session.replay.importReplay` | function | Apply a Sudokupad .replay onto the current board | t: .replay text |
| `__pnpx.session.replay.readReplay` | function | Parse a .replay without applying it | t: .replay text |
| `__pnpx.session.replay.exportReplayFile` | function | Encode this game's replay into a file and write it out | opts: { download: false } returns bytes only |
| `__pnpx.session.replay.exportSdpReplay` | function | Export a .replay that Sudokupad can read | opts: same as above |
| `__pnpx.session.replay.readReplayFile` | function | Parse a replay file without applying it (text or binary) | t: replay content |
| `__pnpx.session.replay.replayText` | function | Convert a binary replay container into the text form of the same container | bytes: binary content |
| `__pnpx.session.replay.isPaused` | function | Whether the timer is paused |  |
| `__pnpx.session.progress` | object | Progress text: export / import / panel toggle |  |
| `__pnpx.session.progress.progressText` | function | Exported progress text for this game (also a "can it encode" probe) |  |
| `__pnpx.session.progress.importProgress` | function | Paste progress text back in | t: progress text |
| `__pnpx.session.progress.progressPanel` | function | Open or close the progress dialog | on: boolean; omit to toggle |
| `__pnpx.session.history` | object | Undo and redo |  |
| `__pnpx.session.history.undo` | value | Undo the last step (blocked during replay) |  |
| `__pnpx.session.history.redo` | value | Redo the step just undone (blocked during replay) |  |

### game

| Path | Kind | Purpose | Parameters |
| --- | --- | --- | --- |
| `__pnpx.game.puzzle` | object | Puzzle-related keys (the puzzle itself lives at game.game.puzzle) |  |
| `__pnpx.game.puzzle.refreshSource` | function | Re-fetch the source page for this game |  |
| `__pnpx.game.solver` | object | Solver family (fill candidates / clear candidates / fill solution / difficulty) |  |
| `__pnpx.game.solver.solverReady` | function | Whether a solver is available |  |
| `__pnpx.game.solver.fillAllCandidates` | function | Fill candidates across the whole board | scope: grid (current subgrid) / all / box / auto (box first, then subgrid) |
| `__pnpx.game.solver.clearAllMarks` | function | Clear every candidate on the board | scope: grid (current subgrid) / all |
| `__pnpx.game.solver.trimConflictingMarks` | function | Remove candidates that conflict with known digits |  |
| `__pnpx.game.solver.fillSolution` | function | Fill the correct solution onto the board |  |
| `__pnpx.game.solver.difficulty` | function | Difficulty reading (null when not computed or not solvable; { error } on failure) |  |
| `__pnpx.game.solver.rate` | function | Recompute the difficulty now |  |
| `__pnpx.game.input` | object | Input and puzzle-fetch routes |  |
| `__pnpx.game.input.fetchMode` | function | Puzzle-fetch route: auto / proxy / client |  |
| `__pnpx.game.input.setFetchMode` | function | Change the fetch route | m: auto / proxy / client |
| `__pnpx.game.input.fetchRoutes` | function | Most recent conclusions per source in the ledger |  |
| `__pnpx.game.input.lastFetch` | function | Which fetch route was actually used last time |  |
| `__pnpx.game.input.clockMs` | function | Milliseconds elapsed in this game |  |
| `__pnpx.game.edit` | object | Clipboard and paste |  |
| `__pnpx.game.edit.clipboard` | function | What the internal clipboard currently holds |  |
| `__pnpx.game.edit.copySelection` | function | Copy the current selection (returns fragment text and TSV) |  |
| `__pnpx.game.edit.pasteText` | function | Paste text as clipboard content | t: text |
| `__pnpx.game.links` | object | Cell links and jumps |  |
| `__pnpx.game.links.jumpLink` | function | Link attached to a cell (null when none) | cell: cell index; defaults to the selection |
| `__pnpx.game.links.jumpFollow` | function | Go where that cell's link points | cell: cell index |
| `__pnpx.game.links.jumpInside` | function | In-puzzle return points (the anchor kind) |  |
| `__pnpx.game.links.jumpInsideBack` | function | Go back to the previous cell |  |
| `__pnpx.game.links.jumpBoss` | function | Whether this cell is an auto-recognized boss cell | cell: cell index; defaults to the selection |
| `__pnpx.game.links.jumpTip` | function | Text currently shown in the hover tip (empty = hidden) |  |
| `__pnpx.game.setFog` | value | Turn fog on or off (affects drawing only; no data is lost) | on: boolean |
| `__pnpx.game.fitBoard` | value | Scale the board to just fill the viewport |  |
| `__pnpx.game.fitAll` | value | Show the whole board including every subgrid |  |
| `__pnpx.game.noteScope` | function | One-click note range |  |
| `__pnpx.game.setNoteScope` | function | Change the one-click note range | scope: grid / all |
| `__pnpx.game.autoNote` | function | Whether notes are filled in automatically after placing a digit |  |
| `__pnpx.game.setAutoNote` | function | Toggle automatic note filling | on: boolean |
| `__pnpx.game.autoSingle` | function | Whether provable singles are filled in automatically after placing a digit |  |
| `__pnpx.game.setAutoSingle` | function | Toggle automatic single filling (naked + hidden singles, stops when nothing is provable) | on: boolean |
| `__pnpx.game.markCenter` | function | Whether one-click marking and auto-note write center notes |  |
| `__pnpx.game.setMarkCenter` | function | Toggle "use center notes for one-click marking" | on: boolean |
| `__pnpx.game.game` | instance | The board itself (`game.game` is the Game instance) | see the next section |

### plugin

| Path | Kind | Purpose | Parameters |
| --- | --- | --- | --- |
| `__pnpx.plugin._self` | value | Handle for this page — plugins take app / session / game from here |  |
| `__pnpx.plugin.list` | function | Installed plugins (always an empty array until the plugin registry lands) |  |
| `__pnpx.plugin.version` | value | Plugin interface version (follows the product version) |  |

#### `__pnpx.game.game` members (232)

| Member | Kind | Purpose | Parameters |
| --- | --- | --- | --- |
| `values` | getter | Givens plus user digits (one number per cell, 0 = empty) — read by rendering and conflict checks |  |
| `userValues` | getter | Only **user-entered** digits (all the fog reveals; givens do not count) |  |
| `given` | getter | Whether each cell is a given (1 = given, user cannot change it) |  |
| `marks` | getter | Low bit range of user candidates (Uint32Array, bits 0..31) |  |
| `marksHi` | getter | High bit range of user candidates (bits 32..63; letters V..Z and "0" live here) |  |
| `cmarks` | getter | Low bit range of center marks (drawn at the cell center, same mask convention) |  |
| `cmarksHi` | getter | High bit range of center marks |  |
| `colors` | getter | Background bitmask (bit i = color i+1; several colors may stack per cell) |  |
| `candColors` | getter | Candidate coloring (CAND_COLOR_STRIDE u32 per cell, four bits each) |  |
| `conflict` | getter | Value conflict flag (1 = this cell clashes with another; only visible conflicts are marked) |  |
| `conflictMarks` | getter | Low bit range of candidate conflicts (only the conflicting digit) |  |
| `conflictMarksHi` | getter | High bit range of candidate conflicts |  |
| `conflictCmarks` | getter | Low bit range of center-mark conflicts |  |
| `conflictCmarksHi` | getter | High bit range of center-mark conflicts |  |
| `conflictSubsetMarks` | getter |  |  |
| `conflictSubsetCmarks` | getter |  |  |
| `createTimeline` `()` | method | Create a timeline for this game (undo / redo rely on it) |  |
| `previewPuzzle` `(puzzle)` | method | Preview a puzzle (no save, no timeline) | puzzle: puzzle object |
| `load` `(input, opts = {})` | method | Load a game (puzzle plus source) | input: puzzle or payload; opts: open options |
| `allocate` `()` | method | Reallocate the five user-state arrays for the puzzle size (values / candidates / center marks / colors / ink) |  |
| `loadPayload` `(text, from = '', opts = {})` | method | Load from text carrying a payload | text: text; from: source marker; opts: open options |
| `loadInput` `(text, opts = {})` | method | Load from user input (puzzle id / URL / payload) | text: input; opts: open options |
| `fetchPayload` `(id, opts = {})` | method | Fetch a puzzle payload by source id | id: source id; opts: open options |
| `loadById` `(id, opts = {})` | method | Load a game by source id | id: source id; opts: open options |
| `resetBoard` `()` | method | Reset the board to the puzzle's given state (clearing user input) |  |
| `boardClean` `()` | method | Whether the board is clean (nothing placed, marked or painted) |  |
| `apply` `(kind, cell, arg)` | method | Apply one edit action to the board (an atomic timeline operation) | kind: action kind; cell: cell index; arg: action argument |
| `restoreInkRows` `(state)` | method | Restore ink rows | state: saved state |
| `restore` `(state)` | method | Restore the whole board from a snapshot | state: snapshot object |
| `resync` `(state)` | method | Re-align the renderer with the model (after data changes) | state: current state |
| `importLog` `(bytes, count, groups, origin, dropped = 0, times)` | method | Replay a log of operations | bytes: log bytes; count: steps; groups: grouping; origin: origin; dropped: dropped steps; times: timestamps |
| `applySelectionState` `(cells, liveCells)` | method | Restore the selection | cells: selected cells; liveCells: still-live cells |
| `syncSelectionFromLog` `()` | method | The log changed the selection (Select / Deselect steps): the live selection follows the log |  |
| `_masksFrom` (private) `(cells)` | method | Encode a value array into a mask array | cells: array of world cell indices |
| `_cellsFrom` (private) `(masks)` | method | Decode a mask array back into a value array | masks: mask array |
| `touch` `(cell)` | method | Mark a cell dirty (recomputed alone on the next pass) | cell: world cell index |
| `conflictVisible` `()` | method | Mask of "visible digits" for conflict checks: **outside fog plus cells the player filled inside fog** (user digits are drawn above the fog). Returns null when fog is off — everything visible, saving a mask allocation. |  |
| `refreshConflicts` `()` | method | Recompute conflict flags (value conflicts, candidate conflicts and **variant rule violations**). A full pass scans every unit of each populated subgrid but only dirties cells that really changed. Returns the number of changed cells. |  |
| `markViolationDirty` `(cell)` | method | Record a cell whose value changed (variant constraints re-derive from it) | cell: world cell index |
| `markViolationDirtyAll` `()` | method | Make the next conflict pass cover **the whole board** (puzzle switch, load, batch end — cases where "which cells are dirty" is unknowable). |  |
| `fullRefreshNow` `()` | method | After restoring from a keyframe or a batch of actions: re-read the whole board (otherwise the view stays stale) |  |
| `refresh` `()` | method | Ask the renderer to redraw once (after data changes) |  |
| `fogHidden` `()` | method | How many cells the fog hides (used by the status bar); 0 when fog is off. Recomputed on every placement, since revealing a region follows the values. |  |
| `buildValues` `()` | method | values = givens + user digits (rebuilt in place, array reference unchanged) |  |
| `boardFor` `(gridIndex)` | method | Subgrid object at an index | gridIndex: subgrid index |
| `boardsFrom` `(gridIndex, values, exact = false)` | method | Cells inside a subgrid (optionally only those with values) | gridIndex: subgrid index; values: only filled; exact: exact match |
| `viewValues` `()` | method | The **player-facing** copy of values: givens hidden under fog count as empty (0). Digits the player filled are counted normally — they are written above the fog. Returns null when nothing is hidden, so callers fall back to `values`. |  |
| `activeGrid` `()` | method | Which subgrid the selection sits in (with no selection, the first sudoku-rule subgrid). When a selection exists it wins, **including -1** (stray given cells that belong to no subgrid). |  |
| `candidateScope` `(grid)` | method | Which subgrid a cell's candidates belong to | grid: subgrid |
| `candidateMask` `(grid, entry, cell)` | method | Which candidates a cell holds (bitmask) | cell: world cell index |
| `updateCandidates` `()` | method | Recompute candidates (deferred to batch end while batching) |  |
| `maskOf` `(cell)` | method | Which candidates a cell holds (bitmask) | cell: world cell index |
| `countCandidates` `(cell)` | method | Number of candidates on a cell | cell: world cell index |
| `singleCandidate` `(cell)` | method | Whether this cell has exactly one candidate left | cell: world cell index |
| `engine` | getter | Engine instance for the current puzzle (solving and checking go through it) |  |
| `recordSelection` `(next)` | method | Record these cells as the current selection | next: array of world cell indices |
| `beginSelectionGesture` `()` | method | Start a selection gesture on pointer down |  |
| `endSelectionGesture` `()` | method | Finish the selection gesture on pointer up |  |
| `selectCell` `(cell, additive = false)` | method | Select a cell (replacing the selection) | cell: world cell index; additive: extend the selection |
| `setSelection` `(cells)` | method | Set the selection to these cells | cells: array of world cell indices |
| `select` `(index)` | method | Select a cell (negative or omitted clears the selection) | index: world cell index |
| `toggleSelect` `(index)` | method | Add or remove one cell from the selection | index: world cell index |
| `hover` `(index)` | method | Move the hover state to a cell | index: world cell index |
| `brushSelect` `(cell, mode = 'add')` | method | Brush-select (everything dragged over) | cell: world cell index; mode: add / remove |
| `marqueeSelect` `(anchor, row, col, base = null, mode = 'add')` | method | Marquee-select (everything inside the rectangle) | anchor: start cell; row/col: end row/col; base: starting selection; mode: add / remove |
| `grouped` `(fn)` | method | Run a callback per cell over the selection's groups (cages / regions) | fn: callback invoked per cell |
| `beginBatch` `()` | method | Begin a batch of edits that collapse into one undo step |  |
| `endBatch` `()` | method | End the batch (merge into the same step) |  |
| `fogMask` `()` | method | Fog visibility mask. Null when fog is off or no board is loaded (everything visible, saving a mask) |  |
| `givenBlocks` `(cell, mask)` | method | Whether a cell's given slot matches this mask | cell: world cell index; mask: bitmask |
| `coverSelection` `(has, opts = {})` | method | Cages / regions covered by the selection | has: which family; opts: options |
| `hasValueDomain` `()` | method | Whether this board has a **sudoku value domain** (digits that can be placed). Boards without subgrids (non-digit families such as witx) treat placing and marking as no-ops. |  |
| `place` `(digit)` | method | Place a digit (placing the same digit again clears it) | digit: 1..9 |
| `toggleMark` `(digit)` | method | Toggle one candidate on a cell | digit: 1..9 |
| `toggleCenterMark` `(digit)` | method | Toggle a center candidate (1..9) | digit: 1..9 |
| `clearCell` `()` | method | Clear (Backspace / Del): **tiered erasing**, one tier per step — ① user digit → ② notes (candidates and center marks) → ③ drawing annotations → ④ background color. Each cell erases its shallowest present tier, and every step in that tier belongs to one undo group, so one keypress is one undo. |  |
| `markTouches` `(cell)` | method | Whether an annotation on this cell falls under the touch point | cell: world cell index |
| `noteGrids` `(scope)` | method | Fill notes across a range in one click | scope: grid / all / box |
| `noteCells` `(scope)` | method | Fill notes across a range in one click | scope: grid / all / box |
| `noteBoxCells` `()` | method | Box that holds the active cell (world cell ids; empty when it cannot be resolved) | Same rule as the box highlight |
| `digitBitsOf` `(grid)` | method | **Digit bits** of one subgrid (mask bits 1..digits) — the ruler for "has this cell been marked yet". A separate mask because a candidate mask holds 1..62 plus the symbol bit for "0", while one-click marking writes **digits only**: the hi half (bit 32 onwards: W..Z and the "0" symbol) never counts. 9x9 uses bit 1..9, 16x16 uses bit 1..16. | grid: subgrid index |
| `gridForCell` `(cell)` | method | Which subgrid **one-click marking** should take candidates from when a cell belongs to several (world cell index to subgrid index; -1 = there is nothing to mark here). Picking the last claimant instead would hit a 1x1 annotation subgrid on overlapping cells and shrink the 9x9 board to {1,2,3}. The rule is **largest candidate set** (the engine is monotone, so a wider domain always contains the narrower one); ties break by ① the active subgrid ② more indices (the main board over an annotation board) ③ the smaller index. Two guards: a subgrid without a constraint table is never the main board, and a subgrid declaring only one cell is an annotation rather than a board the player solves. When that annotation is the only claimant the cell gets -1 and one-click marking does nothing. Only for one-click marking — the status bar, candidate view and solver follow the active subgrid instead. | cell: world cell index |
| `fillAllCandidates` `(scope = 'grid', center = false)` | method | Fill candidates across the whole board | scope: grid (current subgrid) / all / box / auto (box first, then subgrid) |
| `notePlan` `(cells, empty, gridIndex = -1, center = false)` | method | Work out which cells one pass writes (**without touching any data**): `{ masks, n }`, where `masks[k] = -1` leaves that cell alone. Kept in one place so "is there anything to do" and the actual write cannot drift apart. `empty` = true only fills empty cells, treating letters and symbols as unmarked; `empty` = false rewrites everything, writing 0 into filled cells but **only over digit bits**, so letter and symbol notes survive. | cells: world cell indices; empty: only fill empty cells; gridIndex: subgrid, -1 = all |
| `autoSingles` `(seed = [])` | method | Fill provable singles in a chain (naked + hidden singles; stops when nothing is provable) | seed: world cell indices the chain starts from |
| `clearAllMarks` `(scope = 'grid')` | method | Clear every candidate on the board | scope: grid (current subgrid) / all |
| `trimConflictingMarks` `()` | method | Remove candidates that conflict with known digits |  |
| `solvePlan` `()` | method | Cells to fill: copy the puzzle's own solution when present (most authoritative); **only without one** solve each subgrid with the engine. Returns a Map (world cell index to digit), or null when nothing can be solved (leaving the board untouched). |  |
| `solveInto` `()` | method | Fill this cell using the solver's answer |  |
| `fillSolution` `()` | method | Fill the correct solution onto the board |  |
| `revealSolution` `()` | method | Fill the whole board from the puzzle's solution (equivalent to fillSolution) |  |
| `selectionBox` `()` | method | Bounding box of the selection (`{ minR, minC, maxR, maxC }`); null when nothing is selected. Copy uses its size and paste lands on its top-left corner. |  |
| `selectionAnchor` `()` | method | Paste anchor: the top-left cell of the selection bounding box (-1 when nothing is selected) |  |
| `copyFragment` `()` | method | Copy: wrap the selection into a **fragment**. Null when nothing is selected. It takes the bounding box but only the selected cells (empty selected cells leave an empty record, so pasting clears them), values only from user input, and annotations / strokes only when their geometry falls inside the box. |  |
| `copyMarksIn` `(box, cols, rows)` | method | Copy candidates from a rectangle in | box: target rectangle; cols/rows: width/height |
| `pasteMask` `(kind, cell, cur, want)` | method | Paste content by mask | kind: content kind; cell: target cell; cur: current state; want: content to paste |
| `applyCellRecord` `(cell, rec, fogMask, valueMask, direct = false)` | method | Apply one cell record to the board | cell: target cell; rec: record; fogMask: fog mask; valueMask: value mask; direct: write directly |
| `pasteFragment` `(frag, anchor)` | method | Paste a fragment at a drop point | frag: fragment object; anchor: anchor cell index |
| `valueMask` `()` | method | Value-domain mask (filters corner and center notes) as `{ lo, hi }`: `lo` covers bits 0..31 and `hi` bits 32..63. The family's "0" symbol lives in `hi` and must not be filtered out on paste. |  |
| `progressSnapshot` `()` | method | Turn the whole board's **user content** into a snapshot model. Sparse per-cell records, values only from user input, annotations and strokes taken whole. Selection, timer, timeline and revealed fog cells are not included. |  |
| `applySnapshot` `(snap)` | method | Apply a snapshot (for replay) | snap: snapshot object |
| `seedSnapshot` `(snap)` | method | Lay out a starting snapshot | snap: snapshot object |
| `seedSteps` `(steps, opts = {})` | method | Lay out a series of starting steps | steps: array of steps |
| `hasTrace` `()` | method | Whether this game has a "walk the line" path (false for other families, or when no start cell exists) |  |
| `traceNodeAt` `(clientX, clientY)` | method | Pointer position to the nearest walkable node | clientX, clientY: viewport coordinates |
| `beginTrace` `()` | method | Start drawing the line: one whole drag is one undo (the group closes in endTrace, matching a pen stroke) |  |
| `traceToNode` `(x, y)` | method | Drag the line to a node | x, y: node coordinates |
| `endTrace` `()` | method | Finish: close the action group for this drag (a no-op when not dragging) |  |
| `traceResetLine` `()` | method | Erase the whole line and return to the start (one undoable action) |  |
| `traceSteps` `()` | method | Steps walked and whether the end has been reached (for the status line; 0 / false for other families) |  |
| `traceEnded` `()` | method | Whether the witx replay has finished |  |
| `syncTraceInk` `()` | method | Hand the line to the renderer's "user ink" layer: the engine only knows a polyline in world coordinates plus one ink color — it does not know which family the line belongs to. |  |
| `clearUserValues` `()` | method | Clear user-entered digits (gven digits stay) |  |
| `setColorTarget` `(target)` | method | Change the coloring target (which layer receives the color) | target: target name |
| `paintColors` `(cells, colorIndex, target)` | method | Fill these cells with a background color | cells: array of world cell indices; colorIndex: color id; target: which layer |
| `paint` `(cells, colorIndex)` | method | Fill these cells with a background color | cells: array of world cell indices; colorIndex: color id |
| `paintSelection` `(colorIndex, target)` | method | Fill the selection with a background color | colorIndex: color id; target: which layer |
| `markArg` `(shape, flip, opts)` | method | Argument to record for an annotation | shape: shape code; flip: whether to flip |
| `ensureMarks` `()` | method | Make sure this cell has an annotation container | cell: world cell index |
| `markIndexOf` `(shape, a, b)` | method | Shape index for an annotation | shape: shape code; a/b: size parameters |
| `markShapeAt` `(shape, a, b)` | method | Shape code with matching size | shape: shape code; a/b: size parameters |
| `upsertMark` `(shape, a, b, arg)` | method | Insert or update an annotation | shape, a, b: shape and size; arg: annotation argument |
| `eraseMarkAt` `(point)` | method | Erase annotations under the drop point | point: world coordinates |
| `removeMark` `(a, b)` | method | Delete one specific annotation | a/b: annotation key |
| `_dropMark` (private) `(k)` | method | Drop one annotation | k: annotation key |
| `syncDrawings` `()` | method | Annotation table to the renderer (the array is shared; only the count and array swaps need notifying) |  |
| `pointIsEdge` `(point)` | method | Whether a point falls on an edge line | point: world coordinates |
| `tapMark` `(point)` | method | Tap an annotation (selects it or triggers its action) | point: world coordinates |
| `tapMarkNear` `(wx, wy)` | method | Tap by **world coordinates** (the pointer position is known, the node is not): picks the nearest node within the cell / border tolerance and hands it to the tap handler. Returns false when no node is near enough — that is what makes tapping empty space a non-event. | wx: world x (cells, unsnapped); wy: world y |
| `hoverMarkDot` `(point)` | method | **Hover hint dot**: a half-transparent grey dot that suggests where a mark would start. The only difference from the preview dot is `faint: true` — it says "a stroke can start here", it is not "this stroke is placed here". Both pipelines draw it as the preview colour with **alpha halved**. | point: lattice point index on the half-cell lattice |
| `quickEraseAt` `(wx, wy)` | method | **Right-click quick erase** (drawing mode): erase shapes by the **tap range** first, then lines by the **exact hit test**. Two passes because a shape is "hit where it is drawn" while a line is "the pointer really crossed it"; shapes win so that, on a spot holding both, the visible shape goes. Both passes belong to one action group, so a single undo brings everything back. | wx: pointer world x (cells, unsnapped); wy: pointer world y |
| `commitMark` `(shape, a, b, next, flip, opts)` | method | Commit the annotation into the timeline (one undoable step) | shape, a, b: shape and size; next: new value; flip: whether to flip |
| `beginMark` `(tapPoint, centerPoint)` | method | Start an annotation stroke | tapPoint, centerPoint: touch point and cell center of the start |
| `markDragTo` `(point)` | method | Drag the stroke to here | point: world coordinates of the drop point |
| `endMark` `()` | method | Finish the annotation stroke |  |
| `beginFrame` `(anchorPoint, tapPoint, pointer)` | method | Start a marquee frame | anchorPoint: start; tapPoint: touch point |
| `frameDragTo` `(wx, wy)` | method | Drag the frame to here | wx, wy: world coordinates of the drop point |
| `markPreviewDot` `(point)` | method | **Grey start dot** (line preview): while the pointer has not left the start node, draw a grey dot there (`{ a, b: -1 }`). It deliberately skips the drag path, whose simplified anchor mode would snap the anchor half a cell along the pointer — at press time there is no drag direction to judge and that snap would be wrong. The grey line is still driven only by the drag path. | point: lattice point index on the half-cell lattice |
| `endFrame` `()` | method | Finish the frame |  |
| `dropFrameTap` `()` | method | Frame was only tapped (treated as selecting the cell) | at: world coordinates |
| `beginInkErase` `()` | method | Start an ink-erase gesture | tapPoint, centerPoint: touch point and cell center of the start |
| `endInkErase` `()` | method | Finish the ink-erase gesture |  |
| `dropInkGesture` `()` | method | Abort the current ink gesture (dropping the part that never landed) |  |
| `eraseInk` `(point)` | method | Erase the ink under this area | point: world coordinates |
| `eraseInkAt` `(wx, wy, pad)` | method | **Exact erase for the eraser**: `wx` / `wy` is the pointer in **world coordinates** (cells, unsnapped); erases every annotation the pointer really crossed and returns how many went. The hit test follows node geometry with a pad of one edge strip, not the old "pointer to whole cell / whole edge" rounding. It leaves the coarse tap hit test alone — that one serves click cycling and Backspace. | wx: pointer world x; wy: pointer world y; pad: hit padding (cells) |
| `restart` `(elapsedMs = 0)` | method | Restart this game (resetting the timer) | elapsedMs: milliseconds already elapsed |
| `flashCells` `(cells)` | method | Flash these cells (a hint; no data change) | cells: array of world cell indices |
| `cancelStep` `(gone)` | method | Cancel the step just taken (returns whether it really cancelled) | gone: the step to cancel |
| `valueSnapshot` `()` | method | Value snapshot (the pair compared before undo) |  |
| `undo` `()` | method | Undo the last step (blocked during replay) |  |
| `redo` `()` | method | Redo the step just undone (blocked during replay) |  |
| `splashRedone` `(before)` | method | Splash animation for redo | before: state before the redo |
| `undoToFirstMistake` `(isWrong)` | method | Undo back to just before the **first** mistake (not the latest) | isWrong: decides whether a cell is wrong |
| `canUndo` | getter | Whether anything can be undone |  |
| `canRedo` | getter | Whether anything can be redone |  |
| `revealRange` `(range, before)` | method | Reveal fog across a range | range: range; before: state before revealing |
| `afterTimeTravel` `()` | method | Cleanup after time travel (redraw everything, or just the selection and candidates) |  |
| `replaying` | getter | Whether a replay is playing |  |
| `enterReplay` `(log)` | method | Enter replay mode | log: operation log |
| `seekReplay` `(step)` | method | Jump to a step of the replay | step: step number |
| `replayChangedCell` `(step)` | method | Which cell a replay step changed | step: step number |
| `markCellOf` `(packed)` | method | Annotation id on a cell | packed: packed annotation coordinates |
| `exitReplay` `()` | method | Leave replay and return to your own step |  |
| `replayInfo` `()` | method | Replay position and grouping readings (null when not replaying) |  |
| `replayGroupStart` `(i)` | method | Starting step of replay group i | i: group number |
| `replayGroupMs` `(i)` | method | Millisecond offset of replay group i | i: group number |
| `resize` `(width, height)` | method | Resize the canvas and redraw | width: pixels; height: pixels |
| `surfaceOfNow` `()` | method | The view surface currently drawing (null when none is injected; callers then take the 2D path) |  |
| `resetView` `()` | method | Reset the view (1x = a 9x9 window, centered) in one frame. With the full-screen pipeline on, the nearest equivalent is fitBoard; judging by whether the surface has resetView is wrong, since the 2D surface lacks it too. |  |
| `fitAll` `()` | method | Show the whole board including every subgrid |  |
| `fitBoard` `()` | method | Scale the board to just fill the viewport |  |
| `revealCell` `(cell)` | method | Reveal a cell through fog | cell: world cell index |
| `cellScreenRect` `(cell)` | method | On-screen rectangle of a cell | cell: world cell index |
| `cellPxNow` `()` | method | **How wide one cell is on screen** (CSS pixels). Returns 0 when no view is available (callers treat that as "cannot measure"). |  |
| `zoomTo` `(zoom, cx, cy)` | method | Zoom to a given scale | zoom: scale; cx/cy: point to zoom around |
| `zoomBy` `(factor, cx, cy)` | method | Zoom by a factor | factor: factor; cx/cy: point to zoom around |
| `panBy` `(dx, dy)` | method | Pan by an offset | dx, dy: offset |
| `setFog` `(on)` | method | Turn fog on or off (affects drawing only; no data is lost) | on: boolean |
| `toggleFog` `()` | method | Toggle fog on or off |  |
| `setFogMotion` `(mode)` | method | Change the fog motion tier | mode: motion tier name |
| `withoutFogExit` `(fn)` | method | **Turn off the fog dispersal animation while a board is loading** (scatter / erode), then restore the user's setting afterwards; returns whatever the loading callback returns. A load lights up hundreds of cells at once, and the render side only knows the index of the last placement, so a dispersal tier would spawn thousands of dissolving blocks and the screen fills with flying fog. A load always starts in a settled state, so it fades in place instead. **The restore has to wait one frame**: the fog tween is built while the frame is drawn, so restoring synchronously (even in a `finally`) still lets that frame animate. This changes the **dispersal shape**, not the fade itself — the fog still fades over its usual duration. | fn: the loading step |
| `setFogStyle` `(style)` | method | Change the fog style tier | style: style tier name |
| `setShowGrid` `(on)` | method | Toggle grid lines | on: boolean |
| `setGridInGrids` `(on)` | method | Toggle the fine grid inside subgrids | on: boolean |
| `setDashedGrid` `(on)` | method | Toggle dashed grid lines | on: boolean |
| `setGridChecker` `(on)` | method | Toggle the checkered background | on: boolean |
| `setBoardBackdrop` `(on)` | method | Toggle the paper backdrop | on: boolean |
| `setHideUserInput` `(on)` | method | Toggle user-entered digits | on: boolean |
| `setHideCandidates` `(on)` | method | Toggle candidate visibility | on: boolean |
| `setHideDeco` `(on)` | method | Toggle the decoration layer | on: boolean |
| `setHideCellColors` `(on)` | method | Toggle the cell-background layer | on: boolean |
| `setHighlightPeers` `(on)` | method | Toggle the peer highlight lines | on: boolean |
| `setHighlightPeerLine` `(on)` | method | Toggle the row/column highlight lines | on: boolean |
| `setHighlightPeerBox` `(on)` | method | Toggle box highlighting | on: boolean |
| `setHighlightSame` `(on)` | method | Toggle same-digit highlighting | on: boolean |
| `setHighlightConflictCands` `(on)` | method | Toggle red conflicting candidates | on: boolean |
| `setHighlightSubsetCands` `(on)` | method | 数对/数组（裸子集）排除提示（土黄那一档）：独立开关，跟「冲突候选」同类"怎么看"。 |  |
| `setAnimations` `(on)` | method | Toggle animations | on: boolean |
| `setOutlinesOnDigits` `(on)` | method | Toggle digit outlines | on: boolean |
| `setDecoTextOutline` `(on)` | method | Toggle decorative-text outlines | on: boolean |
| `setEmojiOutline` `(on)` | method | Toggle emoji outlines | on: boolean |
| `setRenderMode` `(mode)` | method | Change the render mode tier | mode: mode name |
| `setPerfBoost` `(on)` | method | Toggle the performance-first tier | on: boolean |
| `setZoomEasing` `(on)` | method | Toggle zoom easing | on: boolean |
| `setDarkEnhance` `(on)` | method | Toggle dark enhancement | on: boolean |
| `setPixelGrain` `(css)` | method | Set grain strength | css: value in CSS pixels |
| `setTextFont` `(font, weight, fit, stripEmojiPresentation)` | method | Change the font | font: font stack; weight: weight; fit: auto-fit; stripEmojiPresentation: strip emoji presentation |
| `setTheme` `(theme)` | method | Change the theme | theme: theme name |
| `toggleTheme` `()` | method | Switch to the paired theme and return its name |  |
| `rebuildWitxModel` `()` | method | The witx board model bakes colors into its draw commands, so a theme change rebuilds it. The view is preserved across the rebuild. Returns false for other families. |  |
| `pos` `(index)` | method | World coordinates of a cell | index: world cell index |
| `digitQuota` `()` | method | What the digit-pad "remaining count" badge is based on: how often each digit should appear in the current subgrid. 0 means the region is not a box grid, so no count is shown. |  |
| `currentString` `()` | method | Board string of the subgrid containing the selection (handed to the worker for checking or solving) |  |
| `puzzleString` | getter | Encode the current board as a one-line puzzle string |  |
| `fogOn` | getter | Whether fog is on |  |
| `showGrid` | getter | Whether grid lines are on |  |
| `dashedGrid` | getter | Whether grid lines are dashed |  |
| `gridChecker` | getter | Whether the checkered background is on |  |
| `backdropOn` | getter | Whether the paper backdrop is on |  |
| `outlinesOnDigits` | getter | Whether digit outlines are on |  |
| `decoTextOutline` | getter | Whether decorative-text outlines are on |  |
| `emojiOutline` | getter | Whether emoji outlines are on |  |
| `selectedDigits` `()` | method | Candidates of the subgrid containing the selected cell (a digit array for the status bar) |  |
| `progress` `()` | method | Progress text: export / import / panel toggle |  |
| `isComplete` `()` | method | Whether the whole board is filled |  |
| `attachSolver` `(client, why = '')` | method | Attach a solver worker | client: worker client; why: reason (for the log) |
| `ensureSolver` `()` | method | Get the solver, creating one from the factory when needed |  |
| `gridRequest` `(gridIndex, opts = {})` | method | Send a solve request to the worker | opts: request parameters |
| `solveGrid` `(gridIndex)` | method | Ask the solver to solve one subgrid | gridIndex: subgrid index |
| `rateGrid` `(gridIndex, opts = {})` | method | Rate the difficulty of one subgrid | gridIndex: subgrid index; opts: options |
| `practice` `(opts = {})` | method | Generate a practice puzzle (carve and self-check on a worker) | opts: practice options (difficulty / size ...) |
| `info` `(lang)` | method | Status summary for this game (text language may be given) | lang: zh / en; defaults to the current UI language |

## 2. Regenerating / where to edit

- Generated from a static scan of the source; **edits are rejected by the check**.
- Missing or mismatched descriptions are fixed on the generator side, not here.

```stats
public 34 keys · 232 instance members
```
