# Toolpath Inertia Analysis Branch Handoff

## Correction Notice (read this first)
An earlier version of this handoff incorrectly claimed the branch contained
**two** user-facing features (`Export Toolpaths as OBJ` and
`Export Toolpath Inertia Analysis`) and proposed splitting them into two PRs.

That was wrong. `Export Toolpaths as OBJ` is a **pre-existing upstream
OrcaSlicer feature**, not something authored on this branch:
- It was added by maintainer `jun.zhang <jun.zhang@bambulab.com>` in commit
  `9e990fc5c1` ("NEW: export toolpath to obj"), shipped in OrcaSlicer v2.3.2.
- That commit was already an ancestor of this branch's very first commit —
  confirmed via `git merge-base --is-ancestor 9e990fc5c1 <original-base>`.
- Every commit on this branch was grepped for changes to
  `export_toolpaths_to_obj` / the OBJ menu item; none exist.

The confusion arose because the OBJ export menu item sits directly above the
inertia export menu item in the `File -> Export` submenu, and the branch
owner was still running OrcaSlicer 2.3.1 locally (pre-dating 2.3.2), so
seeing OBJ export "for the first time" in a dev build looked like new work.
See https://github.com/OrcaSlicer/OrcaSlicer/discussions/4532 for the
original (unrelated) OBJ export feature request.

**There is exactly one feature on this branch: toolpath inertia analysis**
(plus the native preview-label plumbing it depends on). Do not reintroduce
a "split into two PRs" plan based on OBJ export — there is nothing to split.

## Branch State
- Repo: `C:\Users\aleks\Repositories\OrcaSlicer`
- Branch: `feature/toolpath-inertia-analysis`
- Remotes:
  - `origin` -> `https://github.com/aldabro/OrcaSlicer` (your fork; its `main` has not moved and is not a useful rebase target)
  - `upstream` -> `https://github.com/SoftFever/OrcaSlicer` (the real upstream project; added during the rebase described below)
- **This branch has been rebased onto current `upstream/main`** (`d5dbd96dd6` at time of writing). It is 8 commits ahead of `upstream/main` and 0 behind.
- `origin/feature/toolpath-inertia-analysis` still points at the **old, pre-rebase** history (1547 commits behind current local HEAD, since local history was rewritten by the rebase). It has **not** been force-pushed yet — do that deliberately, with the user's confirmation, when ready.
- A safety branch `backup/toolpath-inertia-analysis-pre-rebase-20260814` preserves the exact pre-rebase state locally.
- Worktree is clean.

Current branch commits, newest first (hashes changed from any older handoff notes because of the rebase):
- `71c0ad3db3` `Refresh toolpath inertia handoff notes`
- `7c56c064cf` `Refine inertia export reference frames`
- `2590e774a1` `Use native preview labels for inertia export`
- `587804eda1` `Improve inertia export JSON layout`
- `d5a5ef45a7` `Fix single-object inertia fallback`
- `c5172b90bd` `Fix unlabeled toolpath inertia export on Windows`
- `479d2cacd5` `wip: refactor inertia analysis toward per-object JSON export`
- `12cc1fb0e8` `feat: add prototype native toolpath inertia analysis`

## What Is In This Branch
One user-facing feature:
- `Export Toolpath Inertia Analysis`

(`Export Toolpaths as OBJ` also appears in the same menu but is pre-existing
upstream code — see the Correction Notice above.)

## Files Changed On This Branch
- [TOOLPATH_INERTIA_HANDOFF.md](C:/Users/aleks/Repositories/OrcaSlicer/TOOLPATH_INERTIA_HANDOFF.md)
- [src/libslic3r/CMakeLists.txt](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/CMakeLists.txt)
- [src/libslic3r/GCode.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode.cpp)
- [src/libslic3r/GCode.hpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode.hpp)
- [src/libslic3r/GCode/InertiaAnalyzer.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode/InertiaAnalyzer.cpp)
- [src/libslic3r/GCode/InertiaAnalyzer.hpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode/InertiaAnalyzer.hpp)
- [src/slic3r/GUI/GUI_Preview.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/GUI_Preview.cpp)
- [src/slic3r/GUI/GUI_Preview.hpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/GUI_Preview.hpp)
- [src/slic3r/GUI/MainFrame.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/MainFrame.cpp)
- [src/slic3r/GUI/Plater.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/Plater.cpp)
- [src/slic3r/GUI/Plater.hpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/Plater.hpp)

All of the above are genuinely touched by this branch's own commits (verified
by diffing each commit individually against its parent).

## Current User-Facing Status
The inertia export feature is working from the GUI on the current Windows
build, after the rebase onto current upstream and the dependency rebuild
described below.

Current menu entry:
- `File -> Export -> Export Toolpath Inertia Analysis`

Current output:
- JSON file per current plate
- per-object / per-instance mass properties
- named inertia tensor entries
- timestamped export metadata

A real export from this build was manually checked by the user:
[02_new_cabels.toolpath_inertia.json](C:/Users/aleks/Downloads/02_new_cabels.toolpath_inertia.json)
— a single asymmetric part, useful as a starting point for a CAD cross-check
(see Recommended Next Steps).

## Build / Environment Notes
This branch has been actively built on Windows, including a full rebuild
after rebasing onto current upstream `main`.

Known working binary:
- [orca-slicer.exe](C:/Users/aleks/Repositories/OrcaSlicer/build/src/Release/orca-slicer.exe)

Typical build command used on this machine:
```powershell
$env:CMAKE_POLICY_VERSION_MINIMUM='3.5'
cmake --build build --config Release --target OrcaSlicer -- /m:4
```
Use the PowerShell tool for build commands, not Git Bash — Git Bash (MSYS)
mangles leading-slash flags like `/m:4` into path-like garbage.

Common Windows gotcha:
- If build fails with `LNK1104` for `OrcaSlicer.dll`, Orca is still running. Close the app and rebuild.

### Dependency versions after the rebase
Rebasing onto current upstream picked up real dependency bumps that required
rebuilding `deps/build`, not just the app:
- **Eigen** is now a required CMake package pinned to **5.0.1** (previously
  implicit/bundled). Build via `deps/build`'s `deps` target if
  `Eigen3Config.cmake` isn't found.
- **wxWidgets** bumped **3.1 -> 3.3.2** (`GIT_TAG v3.3.2` in
  `deps/wxWidgets/wxWidgets.cmake`).

If you ever see a wxWidgets build fail with
`error C1189: "wxUSE_COMPILER_TLS must be defined..."`, it means the deps
install prefix (`deps/build/OrcaSlicer_dep/usr/local`) still has **stale 3.1
headers/libs** (named `wxbase31u*`, `wxmsw31u*`) left over from before a
wxWidgets version bump — the fresh 3.3.2 build picks them up via shared
include paths and gets a header/setup.h mismatch. Fix: delete
`usr/local/include/wx`, `usr/local/include/msvc/wx`,
`usr/local/lib/vc_x64_lib/wx*.lib`, and `usr/local/bin/wxrc.exe`, then
rebuild the `deps` target.

If wxWidgets fails on the WebView2 SDK (unknown `ICoreWebView2_*` types),
check `deps/build/dep_wxWidgets-prefix/src/dep_wxWidgets-build/CMakeCache.txt`
for a stale `WEBVIEW2_PACKAGE_DIR` pointing at an old SDK version — this
happens when the wxWidgets **build tree** (not just the install prefix) is
left over from an earlier partial/failed configure. Fix: delete
`dep_wxWidgets-prefix/src/dep_wxWidgets-build` and
`dep_wxWidgets-prefix/src/dep_wxWidgets-stamp` (keep the `dep_wxWidgets`
source checkout), then run a full `cmake ..` reconfigure in `deps/build`
(no explicit `-G`/`-A` — let it reuse the cached generator) before rebuilding
the `deps` target again.

## High-Level Inertia Architecture
The current implementation uses Orca's native preview data:
- `GCodeProcessorResult::moves`

This is the correct path. The feature does not reparse exported G-code text externally.

Core analyzer:
- [InertiaAnalyzer.hpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode/InertiaAnalyzer.hpp)
- [InertiaAnalyzer.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode/InertiaAnalyzer.cpp)

The core function `analyze_gcode_inertia_by_object()` takes a
`GCodeProcessorResult` + `Print` directly and doesn't touch the GUI — this
is the natural seam for a Catch2 unit test (see Recommended Next Steps).

GUI/export entry points:
- [GUI_Preview.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/GUI_Preview.cpp)
- [Plater.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/Plater.cpp)
- [MainFrame.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/MainFrame.cpp)

## Important Design Corrections Already Made

### 1. Native preview labels are now emitted and consumed
This was the main architectural fix.

Problem discovered:
- ordinary preview toolpaths did not reliably populate `MoveVertex.object_label_id`
- the earlier geometry fallback was only a temporary workaround

Current fix:
- preview G-code generation now emits native per-instance comments using the same label format already understood by `GCodeProcessor`
- see [GCode.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode.cpp) and [GCode.hpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode.hpp)

Important detail:
- the analyzer no longer depends on geometry-based object assignment
- the geometry fallback was removed again once native labels worked

Note from the rebase: upstream independently removed a `is_BBL_Printer()`
gate on `result->label_object_enabled` around the same code this feature
touches (label_object_enabled should reflect `exclude_object` for every
printer, not just BBL printers). The rebase conflict was resolved in favor
of upstream's fix, which already included the null-check this branch had
separately added.

### 2. Volume / mass overcounting bug was fixed
This was an important late-stage bug.

What was wrong:
- preview moves can be internally split for speed/time processing
- `travel_dist` on those split moves was not safe to use as if it were the true local segment length
- this caused material overcounting

Current fix:
- segment volume now uses the actual geometric segment length between `prev.position` and `curr.position`
- no correction or fudge factors were added
- the user explicitly asked about this and the answer should remain: no correction factors are in the implementation

### 3. JSON field order is now preserved
The analyzer now uses `nlohmann::ordered_json`.

Reason:
- plain `nlohmann::json` reordered object keys alphabetically
- the user wanted object blocks to read from general info to more complex info, with inertia last

### 4. Copyable error dialog was added
Export failure UI no longer uses an uncopyable message box.

Relevant file:
- [Plater.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/slic3r/GUI/Plater.cpp)

### 5. Source/CAD-like frame reconstruction was added
The original `origin_to_com_offset_mm` was misleading because Orca internally recenters models.

Current JSON now exposes:
- `center_of_mass_in_source_frame_mm`
- `origin_to_com_offset_mm` mapped to the reconstructed source/CAD-like frame
- `center_of_mass_in_slicer_object_frame_mm`
- inertia about:
  - source origin
  - slicer object origin
  - center of mass

This reconstruction currently uses:
- object centering info
- print centering info
- first model-part `source.mesh_offset`

## Current JSON Shape
At the top level:
- `schema_version`
- `exported_at_utc`
- `generator`
- `analysis_type`
- `plate_index`
- `ok`
- `reference_frames`
- `inertia_tensor_convention`
- `objects`

Each object block currently includes, in this order:
- `object_name`
- `ok`
- `instance_id`
- `model_object_id`
- `object_label_id`
- `plate_index`
- `mass_kg`
- `volume_mm3`
- `used_density_from_extruders`
- `center_of_mass_in_source_frame_mm`
- `origin_to_com_offset_mm`
- `center_of_mass_in_slicer_object_frame_mm`
- `materials`
- `inertia_tensors_kg_mm2`

Inside `inertia_tensors_kg_mm2`:
- `about_source_origin`
- `about_object_origin`
- `about_center_of_mass`

Named inertia components:
- `I_xx`
- `I_yy`
- `I_zz`
- `I_xy`
- `I_xz`
- `I_yz`
- `matrix_rows`

## What Has Been Verified With The User

### Verified working
- feature builds on Windows, including after the rebase onto current upstream and the deps rebuild
- menu wiring works
- export produces JSON successfully
- missing-label problem was solved by native preview labels
- geometry fallback was removed
- JSON ordering now matches what the user wanted
- mass/volume on the 35 mm cube are now plausible without correction factors
- reconstructed source frame now gives approximately the expected CAD Z-origin offset for the cube
- rotated cube instances still produce sensible source-frame COM values
- `instance_id` was adjusted to align better with GUI numbering by preferring `arrange_order`

### Verified examples
User manually checked:
- single cube
- multiple different objects
- three cubes
- rotated instances
- one real asymmetric part (`02_new_cabels.stl`), export saved to Downloads

## Known Remaining Caveats

### 1. Source/CAD-like frame is reconstructed, not guaranteed mathematically exact for every model topology
It is much better than the earlier misleading "object origin" wording, but it is still a reconstruction.

It has been sanity-checked on cubes and rotated cube instances.

It has not yet been deeply validated on:
- complex multi-volume models
- assemblies with unusual source transforms
- nontrivial imported coordinate conventions

### 2. Rotated-instance validation is still only partly complete
Cube tests were good, but cubes are symmetric.

A better future validation target is a clearly asymmetric model, for example:
- Stanford bunny
- off-center asymmetric mechanical part
- the `02_new_cabels.stl` part already exported once, cross-checked against a CAD tool's mass-properties report

### 3. `instance_id` is now user-friendlier, but still deserves one final sanity pass
The current export uses:
- `ModelInstance.arrange_order` if present
- otherwise `PrintInstance.id + 1`

This is intended to align better with what the GUI shows.

It worked better in the final local user check, but another quick spot-check on a few plate arrangements would still be wise before PR.

### 4. Reference-frame wording may still be polishable
Current strings are much better than before, but if someone wants to polish naming before PR, that is low-risk work.

## Recommended Next Steps

### Highest-value validation tasks
1. Validate source-frame reconstruction on a clearly asymmetric rotated part — cross-check `about_source_origin` / `center_of_mass_in_source_frame_mm` against a CAD tool's own mass-properties report for the same part (e.g. FreeCAD, SolidWorks)
2. Sanity-check `instance_id` on a few more plate layouts
3. Confirm multi-material density handling with a real multi-material test case
4. Add a Catch2 unit test hitting `analyze_gcode_inertia_by_object()` directly (it takes `GCodeProcessorResult` + `Print`, no GUI needed) against a small model with an analytically known mass/inertia tensor

### Potential cleanup / polish
1. Revisit wording in `reference_frames`
2. Decide whether `about_object_origin` should be renamed to `about_slicer_object_origin` in JSON for clarity
3. Decide whether to add explicit `mass_g` as a convenience field
4. Consider whether to expose both raw/internal and user-facing IDs if needed

### Before opening the PR
1. Sync `origin/feature/toolpath-inertia-analysis` with the rebased local history (force-push, with explicit user confirmation first, since it rewrites branch history that's already on the remote)
2. Open a single PR against `SoftFever/OrcaSlicer:main` — there is only one feature here, no split needed (see Correction Notice)
3. Fill in the repo's PR template (`.github/pull_request_template.md`): description, screenshots of the export flow, and a description of tests performed

## Important Non-Goals / Things Not To Reintroduce
- Do not reintroduce geometry-based object assignment as the primary solution
- Do not add hidden correction factors to make cube results match CAD
- Do not revert back to plain `nlohmann::json` if preserving field order matters
- Do not reintroduce the "split into two PRs" plan based on `Export Toolpaths as OBJ` — that feature predates this branch and isn't part of it (see Correction Notice)

## Recommended Starting Point For The Next Agent
1. Read this handoff, especially the Correction Notice
2. Read [InertiaAnalyzer.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode/InertiaAnalyzer.cpp)
3. Read [GCode.cpp](C:/Users/aleks/Repositories/OrcaSlicer/src/libslic3r/GCode.cpp) around the preview label emission
4. Re-export one asymmetric rotated test part before changing math again — `02_new_cabels.stl` is a good candidate and already has one export on file
5. Keep the current no-correction-factor principle intact
