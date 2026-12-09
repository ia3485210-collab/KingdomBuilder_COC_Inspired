# Development Roadmap

This roadmap tracks the next practical steps for the Godot kingdom-building prototype.

## Project safety and GitHub
- [x] Create repository overview.
- [x] Add a Godot-focused gitignore.
- [ ] Install/locate Git on the development PC.
- [ ] Review source asset licenses and large binary files.
- [ ] Create a separate local backup before the first full upload.
- [ ] Commit and push the complete playable project (not just individual scripts).
- [ ] Verify a clean clone opens in Godot 4.7.2.

## World and village
- [x] Add starter village environment and landmark dressing.
- [x] Add Town Hall plaza and main village path.
- [x] Add short approach paths toward the four resource buildings (local change; not yet committed).
- [ ] Inspect road connections to the market, farms, windmill and creek bridge in-game.
- [ ] Refine path edges, ground blending and village scale after visual review.

## Gameplay and presentation
- [x] Third-person king controller and follow camera.
- [x] Gold/Elixir production, storage and building placement foundations.
- [x] Worker and construction timer foundations.
- [ ] Continue testing save/load and mobile controls.
- [ ] Review lighting, shadows, environment performance and UI on the target device.

## Working rules
- Keep original downloaded assets and their license files.
- Do not commit generated Godot cache or temporary root diagnostic logs.
- Review large files before upload; use Git LFS where appropriate.
- Make a restore point before risky edits and retain a separate local backup.
- Confirm visual changes in the running game before calling them complete.
