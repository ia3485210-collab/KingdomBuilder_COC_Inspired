# Kingdom Builder — Godot Project

A third-person medieval kingdom-building prototype made with Godot 4.7.2.

## Current project features
- Third-person king controller with a follow camera
- Keyboard movement and mobile virtual joystick
- Starter village, buildable land and an expanding kingdom boundary
- Town Hall, resource buildings, storage, houses and village structures
- Gold and Elixir resource loop, building placement and upgrades
- Builder workers and timed construction jobs
- Save/load support for the kingdom

## Main character and animation
- The active player visual loads `res://assets/character_animations/character.fbx`.
- The original Tripo `assets/king.glb` and its texture files remain preserved in the project.
- Idle, Walking and Running clips are retargeted from the downloaded Mixamo FBX pack.
- The walking and running clips contain forward root movement on the Hips 3D-position track. That track is disabled during retargeting because the CharacterBody controller already moves the king; this avoids duplicated forward movement and the snap-back at each loop.
- Animation loops are enabled on the retargeted clips. Actual visual quality and foot synchronization still need an in-game check.

## Environment and imported models
The project contains imported models from Kenney Castle, Fantasy Town, Graveyard, Mini Forest, Modular Buildings, Retro Fantasy, Ultimate Fantasy RTS and Medieval Village packs.

Harvestable trees use a randomized selection of imported low-poly tree models. The world also includes a grassy valley, rolling hills, a pond, paths, village boundaries and decorative details.

The original source library remains on the development PC at `E:\\KingdomBuilder_AssetLibrary`. Keep original asset packs and their license files.

## Scenes
- `res://scenes/main.tscn` — main third-person kingdom scene
- `res://scenes/asset_showcase.tscn` — standalone model gallery

## Run the project
Open `project.godot` in Godot 4.7.2.

## Version control
- Use Git commits as restore points before and after major changes.
- Keep source assets and license files; do not commit generated `.godot/` cache data or temporary root diagnostic logs.
- Review large binary assets before pushing. GitHub blocks regular Git files larger than 100 MB; consider Git LFS for appropriate large assets.
- Keep a separate local backup. GitHub is not the only backup.

## Current status
This repository is being initialized for the local Godot project. The complete project files have not yet been uploaded. The development folder currently contains generated import/cache data and temporary diagnostic files that must be filtered before the first full upload.
