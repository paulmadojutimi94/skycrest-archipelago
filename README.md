# Skycrest Archipelago

A small, playable low-poly 3D world that runs in the browser. Explore a chain of floating sky-islands, ride updrafts, glide between isles and gather all 12 sky-crystals to restore the Skycrest.

Everything is in one file, `index.html`. It has no dependencies, no build step and no assets: the renderer is hand-written WebGL, and every island, tree, house, bridge and cloud is generated in code.

## Play

- **Locally:** open `index.html` in any modern browser.
- **GitHub Pages:** go to Settings → Pages, set the source to the `main` branch root, and the game will be live at `https://<user>.github.io/skycrest-archipelago/`.

## Controls

| Action | Keyboard / mouse | Touch |
|---|---|---|
| Move | `W` `A` `S` `D` / arrow keys | Drag on the left side of the screen |
| Look | Mouse (click to lock the pointer) or drag | Drag on the right side of the screen |
| Jump / double-jump | `Space`, then `Space` again in the air | **JUMP**, then tap again |
| Glide | Hold `Space` while falling | Hold **JUMP** while falling |
| Run | `Shift` | **RUN** toggle |
| Zoom | Mouse wheel | — |
| Respawn | `R` | Falling off respawns you automatically |

## The world

| Island | What's there |
|---|---|
| Hearthmere | Starting village with cottages and a well |
| Breezeholm, Westwisp, Easthollow | Pine and oak forests |
| Gullspire, Cragnest | Rocky outcrops |
| Millstead | A working windmill |
| Elderfall Ruins | A ring of broken pillars |
| Thistledown | Wildflower meadow |
| Emberleaf | Autumn grove |
| Highroost | One giant tree |
| Lanternstep | Lantern post and the updraft up to the summit |
| Skycrest Summit | The shrine and the golden heart crystal |

Rope bridges link some islands. Every other route uses a glowing **updraft pad**, which launches you high enough to glide to the next isle. Light beams mark the crystals you haven't collected yet, and the HUD arrow points to the nearest one.

## How it's built

- **Rendering:** raw WebGL (WebGL 2 when available, WebGL 1 otherwise) with flat-shaded per-face normals, hemisphere and sun lighting, distance fog, and a procedural sky with a sun disc.
- **World:** islands are a seeded height function with irregular rims and layered rock undersides. Collision uses the same function, so the terrain you see is the terrain you stand on.
- **Gameplay:** a third-person character controller with coyote time, a double jump, gliding, updraft pads, bridge and platform collision, tree, house and pillar colliders, and a checkpoint respawn.
- **Audio:** small synthesised WebAudio sound effects, with no audio files.

Every pad route and every bridge has been checked end to end in headless Chrome.
