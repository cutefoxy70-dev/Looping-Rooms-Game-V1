# Looping Rooms: saved runs and a title screen

## Why
Closing the tab throws the whole run away: level, coins, bag, bars and quests. The user wants to leave and come back. A title screen is where "Continue" lives, and its first click also unlocks sound.

## Goals
- A run survives closing the tab.
- A title screen with Continue, New run, How to play and Settings.

## Non-goals
- Saving the exact room you left (which furniture was searched, where monsters stood).
- Several save slots.
- Changing the game's rules: a wrong door or a collapse still sends you to Level 000.

## Anti-goals
- Quitting must not become a way to escape a hard choice. Continuing never lands you in an odd room.

## Approaches
1. **Save at each new room and resume in a fresh, always-normal room at that level** (chosen). It's simple and robust, and it blocks the quit-and-reroll exploit.
2. Save the exact room state and resume mid-room. Rejected: a lot of fragile work for every anomaly, NPC and searched piece of furniture.
3. Resume in a freshly rolled random room. Rejected: quitting would reroll an uncertain room.

The user picked 1 and agreed it prevents the exploit.

## Design
- **Title screen** over the dim, live Level 000 room with Grey in it, with the Backrooms music playing. It shows the game's name "LOOPING ROOMS" and a menu:
  - **CONTINUE** shows "Level NNN · N●". It appears only when a saved run exists.
  - **NEW RUN.** If a saved run exists, it confirms first: "Start over? Your saved run at Level NNN will be lost."
  - **HOW TO PLAY** opens the existing instructions box.
  - **SETTINGS** opens the existing sound, graphics and flash options.
  - The best level is shown in a corner.
- **What is saved:** level, coins, bag, trinkets, the four bars, and quest progress (quest notes and keepsake state). Things saved today keep their current keys: best level, discoveries, keepsakes, pet, pack size, Shady's debt.
- **When it saves:** on entering each new room, and when the page is hidden or closed.
- **Continue:** you arrive at the saved level in a guaranteed-normal room with the line "You wake up where you left off." If you saved inside a story place (circus, Pines, hospital, Void) or a safe room, you continue at that level in a normal room.
- **When the saved run is cleared:** on New run. A wrong door or a collapse updates the save to Level 000 with the usual losses; it doesn't delete the save.
- **Test mode** (`?test=1` / dev mode) never reads or writes the saved run, the same way it already skips best scores.

## Left to the builder
How the save is stored (one JSON entry in localStorage), the title screen's styling within the existing pixel look, and how the title screen hands off to the instructions box on a first-ever play.
