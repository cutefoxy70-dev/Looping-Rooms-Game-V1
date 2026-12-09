# Looping Rooms — Prototype 0.2 — Mobile update

## Play
Open the separate standalone HTML preview in a browser, or serve this folder using a static web server. Use arrow keys/WASD or hold/slide across the touch D-pad. Portrait uses a scrolling close camera; use Overview to see the full room. Landscape shows the whole room with controls to the right. Approach a door or computer and press E or INTERACT. Level 000 is always normal; study its layout. Use the right exit if normal, left if anomalous. A mistake resets your level and rotates the normal layout. The five reference layouts cycle between runs. Level 005 is the initial test goal, not an ending. The prototype continues indefinitely. Sound is optional and off by default.

## Publish to GitHub Pages (free public repository)
1. Extract the ZIP. Create a new public repository, e.g. `looping-rooms`.
2. Upload the contents of the ZIP to the repository root (not a containing folder). Preserve the `assets` folder and its two PNG files. Commit the files. If mobile browser upload cannot preserve a folder, create `assets` using GitHub's Add file > Create new file with `assets/.gitkeep` then upload the two PNGs inside it, or upload the single standalone HTML renamed `index.html` instead.
3. In repository Settings > Pages, select Deploy from a branch, `main`, `/ (root)`, then Save. After deployment, use the published URL shown there.
4. Open the published URL and test movement, interactions and exits. Your best score is local to the browser and hosting origin.

## Embed in Carrd
Use an Embed element with Code type, then insert the following HTML, replacing USERNAME and REPOSITORY with your published site details:

```html
<iframe src="https://USERNAME.github.io/REPOSITORY/" title="Looping Rooms" style="width:100%;height:100dvh;min-height:420px;border:0;" allow="fullscreen" allowfullscreen></iframe>
```

If mobile embedding is cramped, use a Carrd button to open the same game URL directly. Carrd embedding and real-device mobile testing are not verified in this prototype.

## Files
- index.html — UI and controls
- style.css — responsive styling
- rooms.js — five reference layouts and anomaly definitions
- game.js — input, collisions, drawing, anomalies, progression and optional synthesized hum
- assets/cat.png — original generic placeholder cat sprite, 3 frames × 4 directions, 24×24 pixels
- assets/carpet.png — original placeholder tile

## Scope
Seven test anomalies: missing furniture, entity, gradual red tint, delayed light failure, monitor change, inverted colors, extra chair. No survival, memory, character unlocks, trading, story, or endings yet. No external assets or network calls. Best level saves locally when browser storage is available. No run resume yet.

## Roadmap (planned, not built yet)
- The original survivor stays the default playable character.
- Shady becomes playable in the arcade version.
- More survivors, each with their own story; finishing a survivor's story unlocks new anomaly rooms and encounters.
