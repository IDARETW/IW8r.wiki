# Live Techsets and Shader Graphs

This workspace is available on [`codex/live-techset-editor`](https://github.com/IDARETW/IW8r/tree/codex/live-techset-editor),
in [PR #1](https://github.com/IDARETW/IW8r/pull/1). It has not been merged into `main`.
This guide describes the UI revision in [`52bb06ff`](https://github.com/IDARETW/IW8r/commit/52bb06ff0eaeb0db701f46338e93a1f063d760d2).

Techsets combines technique-set documents, vertex/pixel HLSL, shader graphs, diagnostics, and a GPU asset preview.
It is an editor authoring workspace. Its preview assignments do not change map material assignments or become part
of a game build. The existing [Custom Shaders](Custom-Shaders) workflow remains available for map shaders used in builds.

## Open the workspace

Click **Techsets**, immediately after **Materials** in the upper left sidebar. The workspace stays docked in the
main window and fills the main content area. The authoring views occupy the left column and the asset preview the
right. Drag their divider to change the proportions; the editor remembers its position.

**Back to map** restores the camera, grid, and panel arrangement that was visible before entering Techsets. Clicking
another sidebar section also returns to the map layout. Old floating Techset workspace layouts are moved back into
the main window.

You can also choose **Open in Techset Editor** from the relevant material, model, prefab, effect, and image asset
actions. Material Info and supported asset preview windows provide entry points too.

## Documents and technique selection

- **Document** contains **New techset**, **Open techset**, and **Recover draft**.
- **Save**, or **Ctrl+S** while this workspace has focus, writes a versioned `.iw8techset.json` authoring document.
- The default location is a `techsets` folder beside the map. Standalone documents are supported too.
- The technique selector chooses the technique to edit. **Manage** adds, duplicates, or removes techniques.
- **Stage** selects Vertex, Pixel, Hull, or Domain. Hull/domain remain inspectable and preserved; they cannot be previewed.
- **Source** selects HLSL, Graph, or imported bytecode as applicable. **Stage actions > Replace with editable template**
  starts authoring a supported imported stage when original HLSL is unavailable.

Imported Replay layouts retain exact integers, masks, stage references, argument groups, pipeline data, and unknown
fields. Native addresses are provenance, not reusable GPU handles. Saves are atomic and recovery drafts live in
application data. Imported bytecode is inspectable; it is not automatically run with incompatible editor bindings.

## Choose a model

Click **Browse models…** above the preview. The selector opens with a search bar, filters, and a large thumbnail grid.

1. Type part of the model name into the search bar.
2. Narrow the results by category, kit, stock/project source, favourites, recently used items, or use in the current map.
3. Select a thumbnail and press **Use model**, or double-click the thumbnail.

The library includes stock catalog models and project OBJ, GLB, and glTF models. Pictures come from the model
thumbnail/cache providers. A loading or unavailable card is shown when an image is not ready. Selecting a model
changes only the preview target; it does not place an entity in the map. **Cancel** leaves the target unchanged.
The selector remembers its window geometry.

## Preview controls and Game Lighting

The dedicated preview uses the editor's **Game Lighting** path. The default pixel function preserves its lit result.
Material graphs supply their inputs before lighting is evaluated. This uses the renderer's game-lighting support;
it is not a running-game renderer or proof of exact in-game appearance.

Use the LOD selector to choose the model's detail level, the material dropdown to limit the affected slot, and
**Frame** to fit the target. Left drag orbits, middle drag pans, the wheel zooms, and **F** frames the preview.

**Preview target** also offers sphere, plane, cube, a prefab file, and **Selected map geometry**. Selection preview
copies drawable selected geometry into memory, including supported patches, terrain, prefab contents, or a picked
stock surface/model. It does not create a temporary stock asset.

| Apply in map | Effect |
|---|---|
| **Preview only** | Use the revision in the dedicated asset preview |
| **Selected targets** | Also apply it to the selected map targets and chosen material slot |
| **All uses of material** | Explicitly apply it to every use of the named material |

**Apply** updates the preview assignment; **Clear** restores the original rendering. Leaving the workspace clears
the overrides. Saving an authoring document does not rewrite stock assets or feed the new definitions into game builds.

## HLSL and compilation

The HLSL view includes highlighting, line numbers, interface completion with **Ctrl+Space**, and navigable diagnostics.
The supported entry points are:

```hlsl
void iw8rPreviewVertex(inout IW8RPreviewVertex v)
{
    // Edit vertex data in the preview interface.
}

float4 iw8rPreviewPixel(IW8RPreviewSurface s)
{
    return float4(s.litColor, s.alpha);
}
```

Press **Compile** or **Ctrl+Enter** to compile manually. **Auto compile** starts background compilation after a
350 ms pause in editing. Diagnostics retain warnings and errors. Failed or superseded results do not replace the
last successful preview. Exposed parameter values update without recompilation.

## Nodes

The **Nodes** view uses a graphics canvas with searchable node creation, typed connections, selection, clipboard,
undo/redo, comments, reroutes, reusable subgraphs, exposed parameters, and custom HLSL expressions.

- Press **Tab** to search for a node. Click an output dot and then an input dot to connect nodes.
- Middle drag pans; the wheel zooms. **Frame graph** fits the graph into the visible canvas.
- Select a node to edit common values in typed property fields. **Advanced properties** exposes the complete JSON.
- Double-click a subgraph to edit its contents. **Preview node** inspects an intermediate result; **Final output** restores the surface result.
- The toolbox includes parameters, textures/samplers, arithmetic and comparisons, interpolation/remapping, UV
  operations, triplanar mapping, normals, position/view/time/lighting inputs, Fresnel, noise, procedural patterns,
  vertex displacement, surface outputs, and custom HLSL.

Surface outputs can provide colour, normal, coverage/cutoff, roughness, metallic, emission, and lit/unlit behavior.
Graphs generate deterministic HLSL and validate types, cycles, stage restrictions, and recursive subgraphs.
Generated source is read-only. Choose **Edit a copy of generated HLSL** to make an independently editable HLSL stage;
arbitrary HLSL is not converted back into nodes.

## Preview support

| Asset family | Dedicated preview | Main viewport |
|---|---|---|
| Sphere, plane, cube; image/material shapes | Built-in targets and image entry points | Corresponding scene targets |
| Stock and custom models | Model selector, LOD and material slots | Object/instance and material-slot overrides |
| Prefabs, including nested contents | Prefab file/browser | Selected prefab geometry |
| Brushes, patches, terrain | Selected map geometry | Selected object/primitive/material |
| Stock world surfaces and model placements | Picked geometry or model selector | Preserved surface/placement identity |
| Effect sprites | Effect preview/browser | Effect-instance/material scope |

Vertex/pixel authoring supports the ordinary color, depth, and shadow preview adapters. Unsupported technique
variants, including tessellation, VRS, velocity, and hull/domain preview, remain preserved with explanations in the
workspace. Missing resources and incompatible inputs are reported. Game export and running-game shader replacement
are outside this workspace.

## Validation of this revision

The full Windows release run passed with 184,425 core checks, 168 shader GPU checks, and 1,376 GUI checks, all with
zero failures. The native D3D smoke check passed. The final UI rebuild then passed 44 focused Techsets checks,
including the 960×540 control layout, first-open textures, real model search/selection, and map-content preservation.

Four fixture-dependent core parts were skipped: the `mp_donetsk` world export and Umbra fixtures for `mp_aniyah_tac`,
`mp_backlot2`, and `mp_donetsk`. Native UI inspection confirmed the docked workspace, themed background, model chooser,
and textured model selection with Game Lighting. These checks do not replace owner acceptance of representative
assets or claim running-game validation. See [PR #1](https://github.com/IDARETW/IW8r/pull/1) for the review record.
