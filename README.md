# World in Miniature (Godot, OpenXR)

A virtual reality project based on the *World in Miniature* technique: you hold a small copy of the room in one hand and can move objects either in the room or in the copy. Both stay in sync.

![The room, running in desktop mode](docs/room.png)

I built this alone for the course *Virtual and Augmented Environments* (M.Sc. Applied Computer Science, Hochschule Schmalkalden, 2025).

## What it does

- **Miniature on the left controller:** the room is duplicated at runtime, scaled down and attached to the left hand. Walls and ceiling are left out so you can see inside.
- **Ray casting with the right controller:** point at the book, hold the trigger to grab it and release to drop it.
- **Two-way sync:** moving the book in the room moves it in the miniature, and the other way round.
- **Hover feedback:** the book turns yellow when you point at it in the room and cyan in the miniature.
- **Desktop mode:** without a headset, the camera follows the mouse and the left mouse button grabs, which made testing easier.

## How it works

| File | Role |
|---|---|
| `Project/xr_origin_3d.gd` | Starts OpenXR, turns on passthrough where the device supports it, falls back to desktop mode |
| `Project/xr_controller_3d_left.gd` | Creates the miniature and keeps both worlds in sync |
| `Project/xr_controller_3d_right.gd` | Ray casting, grab and release, hover colours |

**Sync.** When the book moves in one world, its transform is converted to that world's local space and applied in the other world.

**Separate physics.** At first, the miniature collided with the real room. Its rigid bodies are now frozen, and its objects have their own collision layer, so the ray can still hit them. The idea of using layers came from an AI assistant while I was debugging.

<img src="docs/scene_tree.png" alt="Scene tree in the Godot editor" width="240">

## Run it

1. Install [Godot 4.3](https://godotengine.org/download/archive/) or later.
2. Import `Project/project.godot` and press **F5**.
3. For VR, start your OpenXR runtime and connect the headset first.

## Known issues

- If you release the book outside the miniature, it falls and disappears.
- After a move in the miniature, the book sometimes jumps back to its old position.

## Next steps

Fix both issues, then grow it into a small building game with bricks.

More details are in the [project report (PDF)](docs/ProjectReport.pdf).

## Credits

- Supervisor: Prof. Hartmut Seichter, PhD
- Technique: Stoakley, Conway and Pausch, [*Virtual Reality on a WIM*](https://doi.org/10.1145/223904.223938), CHI 1995
- Textures: [Poly Haven](https://polyhaven.com)
