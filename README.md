# Tidegrid

Turn a small, flat GLB road surface into an offshore driving test for ViceMenu. The included synthetic scene has two avenues, three cross streets and a 77 m straight. Each of the 165 tiles places an existing container with its own collision.

This is an experimental offline story-mode mod. The road will look like container roofs. It cannot load arbitrary render meshes, materials, collision triangles or a city. No game files, loaders, or third-party map assets are included.

## Try the scene

**Use one build per game launch.** Larp crashed during an additional object spawn in a development session that had already built two full decks and part of another. The cause is unconfirmed. Restart before trying another plan or version. Do not test during a mission, near other traffic or with unsaved progress.

1. On an existing installation with [ViceHook and ViceMenu 0.13.0](https://github.com/0x000NULL/vicehook/releases/tag/v0.13.0), exit the game. Place the `tidegrid` folder under `mods/scripts/`. The expected path ends in `mods/scripts/tidegrid/main.lua`. No Python setup is needed to try the supplied scene.
2. Enter offline story mode. Use **F4 → Lua mods → Tidegrid**. The mod does nothing to the world until you choose an action.
3. Pick **Build only** for a manual drive, or **Build and test with empty car** to run the instrumented experiment. Stay still at a safe outdoor location. Construction may take a few minutes. During the empty-car test the game temporarily streams the test site, and the area around you may disappear. Wait for the result and restoration of the scene.
4. Select **Visit from outdoors** on foot or behind the wheel of a stationary Banshee. Stay on the deck and slow down before the end. There are open gaps, no barriers and possibly a parked test car. Use **Page Down** with the menu closed or select **Return**. There is also an automatic return below Z = 9.
5. Return before saving or changing characters. Avoid changing vehicles, starting missions, editing the Lua files or reloading mods during a trial. A failed build requires a game restart. Exit the game to clear the temporary objects. To uninstall, move the tidegrid folder outside mods/scripts while the game is closed.

## What counts as a completed run

The script checks object positions and model keys. It drops an empty Banshee, checks that it descends by at least half a metre and settles at deck height, then sets an initial speed once. The empty car receives small heading corrections while grounded. It gets no position updates in transit. The test checks wheel contact, airborne state, height, lateral drift and jumps between samples. A pass requires reaching the finish, at least eight samples, contact at every sample and a second verification of the props. The log reports observed samples only. A pass covers the measured straight and gives no guarantee about corners, lane changes or repeat visits.

In the initial fixed-heading trial, the game retained 165 props. The vehicle travelled 54.4 m with all four wheels down on 31 of 31 samples before crossing the lateral limit. This was an incomplete run. Version 0.1.1 adds heading corrections. The offline tests cannot establish whether a specific game build will complete the drive.

## Convert an original scene

Use a Y-up GLB with coordinates in metres. Name one flat mesh node `road`, or supply `--node NAME`. Centre it near the origin. The optional `--top` switch selects only the highest horizontal faces for a solid slab. The converter samples the centre and four inset corners of a 2.30 × 5.50 m grid cell. Thin holes can disappear. Heights and materials are discarded. Inputs are limited to 5,000 faces, 180 connected cells, and a straight landing strip at least three cells wide and five long.

From a checkout, in a Python environment with numpy and trimesh, use a new output filename. Lupa is needed only for the tests.

```powershell
python -m pip install -r requirements.txt
python tools/streets.py test-scenes/basins.glb --output example.json
python tools/streets.py test-scenes/road.glb --top --output slab.json
python tools/test_streets.py
```

With the game closed, back up the installed plan.json and replace it with your generated plan. No executable or archive edits are involved. To filter test events from a local log and check the result, use the following command with the matching plan in this checkout.

```powershell
python tools/trial_report.py path/to/ViceHook.log --output result.txt
```

A nonzero status indicates insufficient evidence or an error. The log checker compares dimensions, retention, drop and travel results. It does not authenticate logs or independently measure game physics. The Python tests use a mock of the Lua environment.
