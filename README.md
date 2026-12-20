# NROSRecomp
A full PC recompilation of my Roblox Naruto themed RPG


# NROS — Rise of Shinobi

An offline, single-player Godot port of the NROS Roblox RPG. The project keeps the exported world editable as Godot scenes and retains the original assets where they were available.

## Run the game

Open godot/project.godot with Godot 4.4.1 and press F5. For the portable Windows build, run build/NROS.exe with NROS.pck and Godot-LICENSE.txt beside it.

## Controls

| Keys | Action |
|---|---|
| ZQSD / WASD | Move |
| Right mouse | Hold to rotate camera; release for cursor |
| Wheel | Zoom |
| Space, Shift, Ctrl, R | Jump, run, dash, dodge |
| 1–0, left mouse | Equip and use abilities |
| T, M, P | Inventory, map, shop |
| B, E | Bijuu toggle and interaction |
| Esc | Menu and settings |
| Shift+C, E/Q | Free camera and vertical movement |

Saves are stored locally under Godot's user:// path. The game has no Roblox or network dependency.

## Edit the world

Open godot/scenes/main.tscn and edit the regional scene instances in godot/regions. Konoha's entrance is in Zone_-1_2.tscn. Open the Land or Objects source scene to edit its geometry and materials. Use Make Unique before changing a shared material. Keep collision shapes aligned when moving objects. Scene changes save with Ctrl+S and persist when the game runs.

## Rebuild the portable package

With Godot 4.4.1 installed, run from the repository root in PowerShell:

& C:\msys64\ucrt64\bin\python.exe converter/windows.py

This updates the Windows executable package from the Godot project. Use F5 for editor runs while working on scenes or scripts.

## Project notes

- godot/scripts contains hand-maintained gameplay code.
- godot/regions contains editable world areas.
- godot/assets contains imported models, textures, and interface assets.
- converter contains extraction, conversion, and packaging tools.
- PROGRESS.md, FEATURE_PARITY.md, and BLOCKERS.md track migration status and known gaps.

The Roblox source and Studio exports are kept as read-only inputs. Review asset permissions before distributing the game publicly.
