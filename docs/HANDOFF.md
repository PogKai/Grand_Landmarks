# Grand Landmarks: Handoff

Updated 2026-12-15.

The project restarts from an empty folder. The old repo (`Desktop\KSP_Canyon_Mod`, mod folder `SoysGrandLandmarks`) is gone. Nothing below points to files that still exist. This document keeps what the old work learned, so the restart does not repeat it.

## Working rules (from the user)

- One landmark at a time. Finish it, QA it, and send the best in-game shots before starting the next. No batch passes across sites.
- Research real examples of the landform before generating it. Avoid perfect circles and straight cuts; outlines should wander.
- Show offline renders for approval before the first export of a change. After approval, export, deploy and in-game capture may run without asking.
- Do the smallest rebuild that covers the change.
- On a failure, gather screenshots and mark where each problem is.
- Before/after images get big banners: red BEFORE and green AFTER.
- Check every water edge for artifacts: links, unnatural straight cuts, floating masses.
- While waiting on a long job, keep a progress bar that the user can view remotely, and post text progress. Refresh it at every wait, not only when a job starts.
- Comments in code only where needed. Put the reasoning in docs.
- Keep this handoff current. Commit only when asked.

## Landmark plan

Landmarks are added to Kerbin.

Main approach: the plateau around a landmark is stock terrain (PQS). Only the landform itself is our mesh, placed with Kerbal Konstructs (KK).

Goal: keep the real feature scale and spread the formations over more area, so a site cannot be taken in end to end from the air. Never scale features up. The target is 70-80 km lengthwise.

| Order | Site | Spread | Watch for |
| --- | --- | --- | --- |
| 1 | Canyon | Main canyon, 6 tributaries, 6 chain lakes, arches, greenery (88 km) | Pilot site |
| 2 | Ice Canyon | Longer main ravine plus tributaries and ice-cliff reaches | About 55 km from Caldera, so the two must not overlap |
| 3 | Mesa Field | Clusters of mesas, buttes and fins that thin outward | Keep open plains between clusters |
| 4 | Massif | A chain of massifs and foothills, not one cone | The peak came out cone-like before |
| 5 | Caldera | Secondary cones, fissures, lava fields; caldera keeps its size | Stock coast nearby |
| 6 | Crater | Ejecta, secondary crater chains, rays; crater keeps its size | Spreads less than the others |

Great Range (40 km) used decals only.

## Installs

The old notes used these installs. Confirm they still exist before building tools around them: some copies now sit in `Desktop\_sgl_uninstalled`.

- **Modded testing install:** `Desktop\ksp_testing`.
- **Stock-like install (baseline and FPS):** `KSP_Secondary`. It has Squad plus the CKAN-required set: Kopernicus, KSPTextureLoader, ModularFlightIntegrator, Harmony, ModuleManager, Kerbal Konstructs and CustomPreLaunchChecks. It also has Vessel Mover.
- **Configurable target:** tools took the install path from one setting (`SGL_KSP`).

## Pipeline that worked

The pipeline ran in this order: terrain → textures → models → deploy → in-game capture.

| Stage | What it did | Time (88 km canyon) |
| --- | --- | --- |
| Terrain | Python/numpy heightfield: sample stock heights over the site square, carve features, export per-site heightmaps and lake masks | ~12 min |
| Textures | Tiled colour textures from slope, strata and wetness | ~4 min |
| Models | Blender builds `.mu` meshes, water sheets and tree scatter, cut into 9 km KK chunks | ~3 min |
| Deploy | Copy into GameData | ~15 s |
| Capture | Boot KSP, fly a scripted camera to each pose, save PNGs | ~2.5 min boot, then ~1 min per location |

A quick offline-only build took about 7 minutes. Group camera poses by location: extra poses at a location cost seconds, while each new location costs about a minute.

A small C# plugin did the in-game work: it captured the camera poses, hid named objects or materials for diagnosis, and toggled flowing water.

## KSP and Kerbal Konstructs findings

These came from decompiled KSP 1.12.5 and KK 2.0:

- **Stock terrain (PQS)** is a distance quadtree. Map decals feed it, so decals get level of detail for free.
- **KK ignores `VisibilityRange` on instances.** Each group centre turns all its children on or off when the player is within pack range + 1.5 × `localGroupRange`, about 37.5 km plus pack range, checked once a second. Deactivated groups stay in memory.
- **One KK group per site fails on large sites.** The far ends of an 88 km site drop out and expose the recessed PQS, which floods at sea level. The fix that worked: split meshes into **9 km chunks, each its own group** with its own reference point.
- **A far colour decal repainted the whole square.** It was dropped.

## Traps hit before

- **Stopping a background chain did not stop its child `bash`, Blender or KSP processes.** A half export got deployed this way, leaving missing tiles and flooded PQS. Stop children by name and check. Build scripts must exit on a failed stage before deploy.
- **The capture tool copied every file back from PluginData.** A stale base heightmap overwrote fresh data. Copy back only what the job asked for.
- **Stock colour sampled from the game was unusable** (every site read the same green). Edge colour was matched from paired stock and landmark screenshots instead, as a gain by azimuth.
- **One-pixel creases in sampled stock heights** made thin arcs. Fill creases after sampling.
- **A wall-slope threshold close to gully slope** made per-quad teeth. Keep the threshold clear of common slopes.

## Canyon techniques that worked

- **Strata terraces** gave cliffs and benches. Turn them off near lakes; see open problem 1.
- **Chain lakes:** water level = highest floor within ±3.2 lake radii + 2 m, with the sill at the low end.
  - Give the dam line a curved, lobed shape with wavy crest height, not a straight bar.
  - Add a gradual, wavy delta shelf at the inflow end so the water edge does not end in a wall.
- **Water sheet:** a sub-cell shoreline. Dry corners slide toward the wettest neighbour by the interpolated zero-depth point. This removed square, blocky edges.
- **Rivers:**
  - Add a gentle extra weave along each river.
  - Restore the river channel after the lake shelf is built, or the shelf buries the river before it reaches the lake.
  - Let a river continue until the bed is 4 m below lake level.
- **Bank shrubs:** scatter scrub and broadleaf in a band beside each river, off steep slopes. The first pass was too sparse.

## Open canyon problems when the old repo was lost

Build v21 was in the game. A v22 change was edited but never built.

1. **South-west lake (chain lake 4) straight edge.**
   - Lake centre: site (-23500, 6800). Water level: 149.4 m.
   - The edge is a straight cliff about 2.1 km long and about 30 m high, cut by a strata ledge. It runs from (-25293, 6735) [6.887 N, -158.931 E] to (-23520, 7804) [6.990 N, -158.761 E].
   - A bench about 17 m above the water sits behind it, around (-23240, 8110) [7.019 N, -158.735 E]. This bench is the "missing rest of the lake" (the green disc).
   - Making the sill and crest wavier did not change it. The untested fix was to skip strata ledges within 4 lake radii of a lake, below lake level + 30 m.
2. **Similar straight lake edges** at tributaries trib_se_a (lake 1) and trib_sw_a.
3. **A seam across a lake.** It may be a water chunk boundary.
4. **A blocked point on the main river** (`main_4`, 8 m) at site (-1403, -1360).
5. **Offline QA failures:**
   - steep banks: main_2 14%, north 15%, south 17%;
   - spikes: 433 cells.
6. **Other:** bank shrubs too sparse, arch texture, cliff-top sawtooth seen in the stock-like install, border colour line visible from about 2.4 km.
7. **Never measured:** piloted flight, collisions and FPS.

## What survived (checked 2026-12-15)

The source code is gone. I searched all drives and the Recycle Bins, and the only surviving project files are build output.

- **In this repo, `recovered/2026-11-02_ksp_testing/` (small, text):**
  - `Configs/Landmarks.cfg` holds every site's MapDecal position, radius and order. It is the quickest way to get the exact site locations back.
  - `sky_profiles.cfg` and the ice-canyon sound config.
  - `Scaled/KerbinScaled.cfg`.
  - The two waterfall `.wav` files.
  - `Models_cfg/` holds 1086 KK instance and chunk configs.
  - Capture job `.json` files, and the perf and flight `.csv` files (including the 88 km canyon FPS runs, `c88_*_perf.json`).
- **`Desktop\_sgl_uninstalled\ksp_testing` (8.9 GB): the full deployed mod as of 2026-11-02.**
  - The game still has canyon v21.
  - 1.3 GB of built `.mu` meshes and textures for canyon01, icecanyon01, mesas01, massif01, crater01 and caldera01.
  - Heightmap decal PNGs in `PluginData`.
  - `SGLFlow.dll` and `SGLTools.dll`.
  - `PluginData/out` (7.4 GB): about 5,500 capture PNGs, plus sampled stock heights `*_base.f32` and `canyonwide_base.f32`. Reusing these skips the KSP sampling runs.
- **`Desktop\_sgl_uninstalled\KSP_Secondary` (1.5 GB):** the same mod build, with fewer captures.
- **Old session transcripts in `~/.claude/projects/` (about 1.1 GB).** They hold full reads and many edits of the old source. Most files were last changed by shell scripts after their last full read, so a rebuild from them would be partial and would need checking.

Backup: both build folders were copied to `D:\GrandLandmarks-archive\` on 2026-12-15, into `ksp_testing-build-2026-11-02` (8602 files, 8.8 GB) and `KSP_Secondary-build-2026-11-02` (2980 files, 1.5 GB). Robocopy reported 0 failures.

## Suggested restart order

1. Set up the repo, a Python environment and the configurable install path. Write a gated build script that stops on any failed stage before deploy.
2. Build the capture plugin and progress page early. Every later step depends on them.
3. Rebuild Canyon first. Use 9 km KK chunk groups from the start, and fold in the techniques above, including no strata ledges near lakes.
4. Check the lake edges and river mouths in game, then measure FPS against the stock-like install before moving to the next site.
