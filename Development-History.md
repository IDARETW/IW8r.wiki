# Development History

Each source commit receives a corresponding wiki update. User-facing changes update the relevant guide pages;
internal changes record their impact and validation here. Branch-only work is labelled until it is merged.

## main

| Source commit | Change covered |
|---|---|
| [6837a0eb](https://github.com/IDARETW/IW8r/commit/6837a0ebc5535856819d4b9a70d12dd18e8dbe6c) | Merged `feat/full-map-capability-pass` into `main`: full IW8 Replay 1.20 map capability pass across ZoneTool, compiler, gameplay/prefabs, and viewport (see below). |
| [89715cae](https://github.com/IDARETW/IW8r/commit/89715caee9a30106c3bcd16b7deb7c15e33abd08) | Merged [PR #2](https://github.com/IDARETW/IW8r/pull/2) (`fixup/stock-map-look`) into `main`: stock map look, foliage, decals, spline models, name matching and placement fixes (see below). |
| [7e70147d](https://github.com/IDARETW/IW8r/commit/7e70147d65a92bd163aab196917fbf5116c909bd) | Merged [PR #1](https://github.com/IDARETW/IW8r/pull/1) (`codex/live-techset-editor`) into `main`: the [Live Techsets and Shader Graphs](Live-Techsets-and-Shader-Graphs) workspace (see below). |
| [2d91e189](https://github.com/IDARETW/IW8r/commit/2d91e18972ac9d7cb6e5498828627451c9126948) | Stock maps in the editor: model surfaces the game never draws (such as the hidden surface on Shipment's small dumpsters) are no longer shown as white patches, and stock surfaces whose names only contain a tool word (sky-blue fences and window bars, clipboards) now show their textures. Brushes of your own maps that use such stock materials are now built instead of being left out as tool faces. Validated with editor renders of the Shipment dumpsters, core tests (184,593 checks), the interface tests (1,396 checks) and the start-up check. |
| [1ad4b3bb](https://github.com/IDARETW/IW8r/commit/1ad4b3bbc1aad6f1e478fecb1a9e18685c45e525) | The build and Check Map warn when the haze hides most of the sky, which turns the sky grey in the game. Covered by [Sky, Fog and Atmosphere](Sky-Fog-and-Atmosphere) and [Troubleshooting](Troubleshooting). Validated with core tests (184,592 checks), the interface tests (1,397 checks) and the start-up check. |

## Full map capability pass branch

The following commit belongs to `feat/full-map-capability-pass`, merged into `main` on 2026-11-27 (merge commit [6837a0eb](https://github.com/IDARETW/IW8r/commit/6837a0ebc5535856819d4b9a70d12dd18e8dbe6c)). Matching ZoneTool changes were also pushed to `IDARETW/x64-zt` branch `iw8radiant/build-extraction` at [d6b2560](https://github.com/IDARETW/x64-zt/commit/d6b25603d7c6c7c694436d93184c3928dcbc4388).

| Source commit | Change covered |
|---|---|
| [d1d1c90d](https://github.com/IDARETW/IW8r/commit/d1d1c90d641a826ab257587837a4ec93c5782664) | Full IW8 Replay 1.20 map capability pass: aligned `GfxWorld`, `MapEnts`, `AIAnimsetState`, `Camo`, `SndMusicState` and `ScriptableEventHideShowBoneDef` structs and synchronized `clipMap_t`/`GfxWorld` checksums; verified `physicscontents_*` clip bitmasks (`clip_missile`, `clip_weapon`, `clip_vehicle`, `clip_ai`, `clip_nav`, etc.) and all 38 Replay 1.20 Havok `PM_*` physics materials; emitted Bezier patch/terrain collision meshes, per-face brush collision materials and nav blockers; populated `G_GlassData` damage/name tables; fixed looping sound emitter precache bit 19, stock ambient aliases, non-axial audio zones, audio blend nodes, PA speakers and multi-variant custom sound pools; added roof-geometry `$outdoor` heightfield rasterization, per-object Umbra bounds, `MapEdgeList.dynamicQueryTypes` fix, tube/shadow-tuned local lights (`iw8r_bulb_length`, `iw8r_dynamic_shadows`, `iw8r_shadow_softness`, `iw8r_shadow_area`, `iw8r_shadow_near_bias`, `iw8r_up`), local lights in light-grid baking, extended custom materials (`detail`, `mask`, `uvAnim`, `transmission`, `emissiveColor`, animated `water`), FX sprite atlases, prefab behaviour-key transforms, Hardpoint (`koth`) detection/templates, glass-safe Auto Caulk, `script_origin` + `linkto` rotating-door snippet, Play mode parity, and viewport glass/additive/decal/VFX/scriptable/link-line/`ShowExploderPieces`/multi-zone `SoundPreview` parity. Covered by [Brushes](Brushes), [Entity Keys](Entity-Keys), [Lighting](Lighting), [Sound](Sound), [Custom Materials](Custom-Materials), [Spawns and Game Modes](Spawns-and-Game-Modes), [Effects](Effects), [Prefabs](Prefabs), [Decals](Decals) and [Previewing Your Map](Previewing-Your-Map). Validated with core tests (184,210 checks across 1,484 tests including `zone_real_showcase_build` and `full_map_capability_tests`), shader GPU tests (168 checks, 0 failures) and headless GUI tests (exit 0). |

## Stock map fixup branch

The following commits belong to `fixup/stock-map-look`. [PR #2](https://github.com/IDARETW/IW8r/pull/2) merged
them into `main` on 2026-11-25 (merge commit [89715cae](https://github.com/IDARETW/IW8r/commit/89715caee9a30106c3bcd16b7deb7c15e33abd08)).

| Source commit | Change covered |
|---|---|
| [5c293c4f](https://github.com/IDARETW/IW8r/commit/5c293c4f) | A general pass over how stock maps look and behave in the editor. Plants that bend around the player (Speedball's arena grass, Rust's palms) no longer draw red. Trees and grass keep their soft edges in Game Lighting, which makes them lighter and closer to the game. Grime and stencil decals on models are blended, not cut off. Spline-shaped pieces such as fences, railings and beams show all their material layers and vertex colours. Surfaces whose names only contain a tool word (skylines, sky-blue fences, clipboards, water tanks) are treated as ordinary surfaces in the camera, the lightmap bake, the decal tool and Play. Lawns are solid in Play on a stock map. A stock prop turned into a model keeps the distance up to which the game draws it. Stock prefab pictures show tilted props tilted. Covered by [Editing Stock Maps](Editing-Stock-Maps) and [Known Limitations](Known-Limitations). Validated with editor renders of Speedball, Shipment and Rust, a comparison with an in-game Speedball screenshot (tree foliage within 0.1 stops, the frame's quartiles and median within 0.2 stops), core tests (184,617 checks), shader GPU tests (168 checks), the interface tests (1,397 checks) and the start-up check. |
| [e013c853](https://github.com/IDARETW/IW8r/commit/e013c853) | Restores the Windows line endings of the user guide and one source file, which the commit above had rewritten; no change to their content and no executable change |

## Live Techsets branch

The following commits belong to `codex/live-techset-editor`. [PR #1](https://github.com/IDARETW/IW8r/pull/1) merged
them into `main` on 2026-11-25 (merge commit [7e70147d](https://github.com/IDARETW/IW8r/commit/7e70147d)). They are covered by [Live Techsets and Shader Graphs](Live-Techsets-and-Shader-Graphs).
These entries backfill the wiki coverage of the initial implementation and UI revision.

| Source commit | Change covered |
|---|---|
| [461215d0](https://github.com/IDARETW/IW8r/commit/461215d0) | Exact techset documents and typed shader graph generation |
| [98f009d0](https://github.com/IDARETW/IW8r/commit/98f009d0) | Game Lighting previews and isolated GPU overrides |
| [2dfa90ec](https://github.com/IDARETW/IW8r/commit/2dfa90ec) | Preview-interface validation and consistent depth coverage |
| [b5f1c24d](https://github.com/IDARETW/IW8r/commit/b5f1c24d) | Qt graph authoring and reusable subgraphs |
| [57851a52](https://github.com/IDARETW/IW8r/commit/57851a52) | Workspace, HLSL editing, and stock import integration |
| [24e5301e](https://github.com/IDARETW/IW8r/commit/24e5301e) | Selected map geometry and stock surface previews |
| [52bb06ff](https://github.com/IDARETW/IW8r/commit/52bb06ff) | Large docked workspace, searchable model selector, typed node properties, and UI fixes |
| [953b73fd](https://github.com/IDARETW/IW8r/commit/953b73fd8628fd9a2ccd77a3cfe9d3d1371dd3d0) | Repository instructions require wiki synchronization for every source commit; documentation-only, no executable change |
| [c1060286](https://github.com/IDARETW/IW8r/commit/c1060286) | Merge of `main` into the branch: it now includes the grey-sky warning and the hidden stock model surfaces fix, with no conflicts. Validated on the merged code: core tests (184,599 checks), shader GPU tests (168 checks), the interface tests (1,397 checks) and the start-up check, all without failures |
| [09e85678](https://github.com/IDARETW/IW8r/commit/09e85678) | The third-party list records that the editor uses JSON for Modern C++ for technique set documents; documentation-only, no executable change |

The branch was merged at `09e85678`, where it passed every test suite. The feature guide and PR record the latest validation results and fixture skips. Documentation-only commits do
not require recompilation; check the changed pages, links, and published wiki revision instead.
