# Saved Runs and Title Screen Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A run survives closing the tab, and the game opens on a title screen with Continue / New run / How to play / Settings.

**Architecture:** One new layer, `save8.js`, concatenated by `build.py` after `fix8.js`. It wraps `setup` to save on each new room, and adds a title overlay (an HTML `<dialog id="title8">` injected at load) over the live canvas.

**Tech Stack:** Vanilla JS in the single-file game; Playwright tests using `p6/tests/lib.js`.

**Spec:** `docs/superpowers/specs/2026-12-25-save-title-design.md`

Paths below are relative to `/tmp/claude-0/s/596307164581/scratchpad/p7`.

## Global Constraints
- Saved-run key: `lr08-run`, one JSON object `{v:1,level,layoutIndex,coins,bag,trinkets,stats,bagCapacity,savedAt}`.
- Already-saved keys stay as they are (best, discoveries, keepsakes, pet, pack, Shady, quests `lr08-quests`).
- Test mode (`?test=1`) never reads or writes `lr08-run` and never shows the title, unless the test enables it through a hook.
- Continue always lands in a normal room and says "You wake up where you left off."
- New-run confirm text: "Start over? Your saved run at Level NNN will be lost."
- CONTINUE label: "CONTINUE  Level NNN · N●" (level padded to 3 digits).

## Review Focus
- A corrupt or old-format `lr08-run` value → ignored, with no Continue and no crash.
- Saving while inside a story place (circus/Pines/hospital/Void) → keeps the level from before entering; Continue gives a normal room at that level.
- The wrong door or a collapse → the save is updated to Level 000 with an empty bag, not deleted.
- The pause menu's existing "New run" button → the save also resets to Level 000.
- Closing the tab mid-room → `pagehide`/`visibilitychange` writes the current coins, bag and bars.

---

### Task 1: Save and continue a run

**Files:**
- Create: `save8.js`
- Modify: `build.py` (append `open(Q+'save8.js').read()` after `fix8.js`)
- Test: `save-test.js`

**Interfaces:**
- Produces: `saveRun8():void`, `loadRun8():object|null` (null if missing, unparsable or `v!==1`), `continueRun8():boolean`, `clearRun8():void`, `SV8={allow:false}` (true only outside test mode, or when a test enables it).
- Test hooks on `window.__lr`: `saveAllow8(bool)`, `saveNow8()`, `saveRaw8()` (string or null), `saveLoad8()`, `continue8()`, `setRun8(obj)` (writes the raw save), `runState8()` → `{level,coins,bag,trinkets,stats,anomaly,story}`.

- [ ] **Step 1: Write `save-test.js`** with these checks (test mode, `saveAllow8(true)` first):
  - `'nothing is saved in test mode by default'`: before allowing, `forceRoom(4,'normal',0)` leaves `saveRaw8()===null`.
  - `'entering a room saves the run'`: set coins to 12 and add a bag item, `forceRoom(14,'normal',0)` → `saveLoad8().level===14 && coins===12 && bag.length===1`.
  - `'continue restores level, coins, bag and bars'`: change all of them, then `continue8()` → values equal the save.
  - `'continue always gives a normal room'`: save at level 14, then call `continue8()` 10 times → `anomaly===null` and `story===null` each time.
  - `'a story place keeps the level from before'`: `forceRoom(9,'normal',0)`, start the Pines story through the existing dev hook, then `saveNow8()` → `saveLoad8().level===9`.
  - `'a wrong door saves Level 000 with an empty bag'`: take the wrong door with an existing hook → `saveLoad8().level===0 && bag.length===0`.
  - `'a broken save is ignored'`: `setRun8('{oops')` → `saveLoad8()===null`, and `continue8()` returns false with no page error.
  - `'hiding the page saves'`: change coins, dispatch `visibilitychange` with `document.hidden` faked true (or `pagehide`) → saved coins match.
- [ ] **Step 2: Run it.** `node save-test.js $PWD/out/game.html` → FAIL (hooks missing).
- [ ] **Step 3: Implement `save8.js`.**
  - Wrap `setup` so it calls `saveRun8()` after the room is built, when `SV8.allow && !story && !inDevVoid`.
  - `saveRun8` skips while `story` is set, so a story keeps the last pre-story save.
  - Listen to `pagehide` and `visibilitychange` (when hidden).
  - `continueRun8`: apply the fields, then `setup('normal')`, then `say('You wake up where you left off.')`. Return false on a null load.
- [ ] **Step 4: Run it.** `python3 build.py && node save-test.js $PWD/out/game.html` → `RESULT: all passed`.
- [ ] **Step 5: Run the regression.** Run `rules`, `smoke`, `coins`, `quest-test`, `pets-test` and `stories` → all pass.

### Task 2: Title screen

**Files:**
- Modify: `save8.js`
- Test: `title-test.js`

**Interfaces:**
- Consumes: `loadRun8`, `continueRun8`, `clearRun8` (Task 1).
- Produces:
  - `showTitle8()` and `closeTitle8()`.
  - `<dialog id="title8">` with buttons `#t8Continue`, `#t8New`, `#t8Help`, `#t8Settings`, and the best level in `#t8Best`.
  - Hook `titleForce8()` opens it in test mode, together with `saveAllow8(true)`.

- [ ] **Step 1: Write `title-test.js`** with these checks:
  - `'the title does not appear in test mode'`: on load, `#title8` is not open.
  - `'with no save, Continue is hidden'`: run `titleForce8()` with no save → `#t8Continue` hidden.
  - `'with a save, Continue shows level and coins'`: `setRun8` with level 14 and 12 coins, then `titleForce8()` → the text contains `Level 014` and `12●`.
  - `'Continue resumes the run'`: click it → level 14 and the title is closed.
  - `'New run asks first when a save exists'`: accept the dialog → level 0 and the saved level is 0. Dismiss it → the title stays open.
  - `'How to play opens the instructions'`: `#instructions` is open.
  - `'Settings opens the pause panel'`: `#pausePanel` is open.
- [ ] **Step 2: Run it** → FAIL.
- [ ] **Step 3: Implement.**
  - The dialog sits over the live canvas with a dim backdrop. It shows "LOOPING ROOMS" in the existing pixel font, styled like the existing dialogs (`#51472c` buttons).
  - On load outside test mode, the existing instructions dialog is replaced by the title. On a first-ever play (no best and no save), NEW RUN opens the instructions next.
  - Any click on the title also calls `initAudio()`, so the Backrooms music starts.
  - NEW RUN confirms with the Global Constraints text, then runs the existing `reset()`.
- [ ] **Step 4: Run it** → `RESULT: all passed`. Re-run `save-test.js` and the Task 1 regression.
- [ ] **Step 5: Screenshot** the title with and without a save at deviceScaleFactor 2 for the user.
