# CLAUDE.md

Guidance for working in this repo. Read alongside `README.md` (user-facing) — this file is the build/architecture contract. Per-feature design detail lives in [`docs/design/`](docs/design/): read the matching file before changing that feature.

## What this is

A browser-based parametric builder for 3D-printable storage, with a live 3D preview and print-ready **STL** / **3MF** export. Five **object types** (see "Object types" below):

- **Bin** — a Gridfinity-style bin. Gridfinity-aware (42mm grid, chamfered foot, stacking lip) but not constrained by it: the grid pitch is adjustable and a custom-size mode frees the footprint entirely.
- **Box** — a closed box with a choice of **top type**: a **sliding lid** or a print-in-place **hinged lid**.
- **Skadis** — a container/holder that clips onto an IKEA SKÅDIS pegboard via print-in-place back hooks. Rectangular (adjustable corner radius; 0 = sharp) or round/elliptical cross-section, a full-height taper, an open-bottom rim shelf, and a degrees-based opening on the front or either side.
- **Litho** — a lithophane: an uploaded photo embossed as varying thickness in a panel that reveals the picture when backlit. Rectangular (corner radius) or round (with a bottom stand flat), optional hanging hole. STL/3MF only — no STEP.
- **Fan** — a lithophane hand fan: N blades pivoting on a common hub, with one uploaded photo spanning the whole **open** fan (each blade carries the slice that lands under it). Parametric blade silhouette, a flat untextured pivot zone, a rivet hole, a tail below the pivot, a **governor** that stops the fan opening past its modelled spread, and image zoom/offset to frame the picture on the fan. STL/3MF only — no STEP.

Runs 100% in-browser. No backend. Designs persist in localStorage (autosave + named saves) and can be shared via URL.

## Stack

React 18 + Vite 5 + TypeScript (strict) + Three.js. CSG via `manifold-3d` (WASM; guarantees watertight/manifold boolean output). Those four are the only runtime deps — keep it that way unless there's a strong reason.

## Commands

```bash
npm install
npm run dev      # vite dev server (http://localhost:5173 by default)
npm run build    # tsc-less vite production build to dist/
npm run preview  # serve the production build
```

There is **no test suite and no linter configured**. "Verify" means: `npm run build` compiles clean, then load the app and check the 3D preview + export in a browser. Don't claim something works without doing that.

`npm run build` (Vite/esbuild) does **not** full-type-check. Run `npx tsc --noEmit` for that — but note **two known pre-existing errors** it reports (the `manifold-3d/manifold.wasm?url` import has no type decl; a `Uint8Array`→`BlobPart` cast in the ZIP writer). Both are harmless and don't affect the Vite build; ignore them and only act on *new* errors.

Strong way to verify geometry/exports without a human: drive the running dev app via the Playwright MCP tools and `import()` the model/export modules in-page (init CSG first), then assert watertightness (0 open / 0 non-manifold edges), STL size (`84+tris*50`), and 3MF object counts. This is how every geometry change in this repo has been checked.

**Reload the page between cases in a long sweep.** `csg.ts` never `.delete()`s its Manifold WASM objects, so every boolean leaks. That's harmless in the app (a rebuild is ~10 booleans) but a sweep doing hundreds exhausts the WASM heap and **Manifold then wedges mid-boolean** — the run hangs with no error, which reads exactly like a geometry bug in whichever case was unlucky. A `page.reload()` + re-`initCSG()` per case costs ~1s and avoids it. (Also: a long harness is easier to run as a node script driving Chrome directly than through the MCP tools, which have their own idle timeout — and don't pipe its output through `tail`, which buffers everything until exit so you can't watch progress.)

## Architecture

| Path | Responsibility |
|------|----------------|
| `src/model/types.ts` | `BinModel` data model, `GRIDFINITY` constants, `defaultBin()`, `resolvedSize()`. |
| `src/model/box.ts` | `BoxModel` (incl. `topType: 'sliding' \| 'hinged'` and `hingeStyle: 'flat' \| 'top'`), `defaultBox()`, `boxOuterSize()`, `buildBox()` → `{ box, lid, size }` (two meshes). Sliding + both hinged geometries. |
| `src/model/skadis.ts` | `SkadisModel`, `SKADIS` constants, `defaultSkadis()`, `skadisOuterSize()`, `buildSkadis()` → `{ geometry, size }` (one mesh). Container + pegboard hooks. Self-contained. |
| `src/model/relief.ts` | **Shared primitives for the image-relief types** (litho + fan), a primitive layer like `csg.ts`: the async image decode cache (`prepareImage`/`getGray`/`sampleLum`), `imageFileToDataURL`, `thicknessForLuminance()` (the Beer–Lambert tone curve), `heightfieldMesh()` (closed manifold-by-construction heightmap slab), `ditherGrid()` (layer-step quantisation + error diffusion), `greyLevels()`. Knows nothing about panels or blades. |
| `src/model/litho.ts` | `LithoModel`, `defaultLitho()`, `lithoOuterSize()`, `buildLitho()` → `{ geometry, size }` (one mesh). The panel shape, border rim (`edgeInset`) + placement; the heightmap/dither/image machinery comes from `relief.ts`. `prepareLithoImage` wraps `prepareImage`. |
| `src/model/thread.ts` | **Printable screw threads**, a primitive like `csg.ts`: the `THREAD` FDM constants, `threadSpec()`, and `threadedRod()` — a helical thread as a manifold-by-construction radial heightfield on a cylinder. Male and female both come from it (the female is the same rod `grow`n by `THREAD.FIT` and subtracted). |
| `src/model/fan.ts` | `FanModel`, `defaultFan()`, `fanOuterSize()`, `buildFan()` → `{ blades, hardware, size }` (**one mesh per blade**, plus the 2 pivot parts). Blade silhouette (incl. the tail below the pivot), the image-across-the-open-fan mapping, `fanFrame()` (the picture's frame) vs `fanExtent()` (the object's footprint), `overlapRadius()`/`bladesMeetAtDeg()`/`reliefStartRadius()`/`hubDiameter()`/`hubPlateThickness()`/`fanPivot()`/`fanLayout()`, `governorPlan()` + `arcSweep()` (the open-stop ribs and grooves), the border rim (`edgeInset`), `fanTemplate()` (the open fan's footprint as polygons, for the composition template), and the two placements (`orientFanForPreview`, `placeFanForPrint`). Built on `relief.ts` + `thread.ts` + `fanstand.ts`. |
| `src/model/fanstand.ts` | **The fan's desk stand**, a primitive layer like `thread.ts`: `SoleSpec`, `buildSole()`, `soleSize()`, `soleFanToStand()`. A block with the fan's own blades subtracted out of it, leaving a slot per tail. Deliberately knows nothing about `FanModel` — hand it the tails and it returns a sole — so the dependency runs one way and there is no cycle. |
| `src/model/texture.ts` | Box surface textures: `TextureSpec`/`BoxTexture` (`BoxModel.texture`), the `TEXTURE` print-rule constants + `PATTERNS` table, `resolveTexture()` (what a face actually gets), `faceRegion()`/`applyTextures()` (pattern solids → one boolean per face group). Consumed by `box.ts`; the Sidebar reads the same `resolveTexture` for its hints. |
| `src/model/geometry.ts` | `buildBin(model)` — assembles the bin mesh via CSG. |
| `src/model/csg.ts` | Manifold (WASM) `csgAdd` / `csgSubtract` / `csgIntersect` wrappers, `initCSG()` async init, THREE↔Manifold mesh conversion, `weld()` (vertex merge). |
| `src/model/export.ts` | `exportFanTemplate()` (fan composition mask → PNG blob); bin `exportSTL`/`export3MF`/`exportSTEP`; box `exportBoxSTL`/`exportBox3MF`/`exportBoxSTEP`; skadis `exportSkadis*`; litho `exportLithoSTL`/`exportLitho3MF` and fan `exportFanSTL`/`exportFan3MF` (neither has STEP); multi-object 3MF writer + dependency-free ZIP/OPC writer with CRC32; faceted-STEP (AP214) writer. |
| `src/model/serialize.ts` | `Design` envelope `{ type, bin, box }`, versioned (de)serialization, `coerceModel`/`coerceBox`/`coerceDesign` validation, `.json` and share-URL (`?d=` base64url) encode/decode. |
| `src/model/storage.ts` | localStorage: named-design CRUD + the single autosave slot (both store a `Design`). All reads defensive (corrupt store → empty/null). |
| `src/Viewport.tsx` | Three.js scene, lights, OrbitControls, build plate. Renders 1 mesh (bin), 2 (box + lid) or one per fan blade in a group; rebuilds on design change (debounced). The CSG solids (bin/box/skadis) are displayed through `toCreasedNormals` (30°): CSG output shares vertices across sharp edges, so plain smooth normals turned every crease into a bump and made box textures look like bubbles. Preview only. The relief types keep smooth shading. |
| `src/Sidebar.tsx` | Object-type switch + per-type controls (`BinControls`/`BoxControls`/…/`FanControls`) + header (export buttons + `SaveMenu`). Shared presentational components at the bottom. |
| `src/SaveMenu.tsx` | Save/load/delete designs, import/export `.json`, copy share link. Dropdown from the header. |
| `src/App.tsx` | Top-level state (`Design`, name, build-plate toggle, fit signal) + layout. Resolves the initial design and autosaves. |
| `src/styles.css` | All styling. Dark theme; CSS variables at `:root`. |

State flows one way: `App` owns a single `Design` (`{ type, bin, box, skadis, litho, fan }`), passes it + per-type setters to `Sidebar`, and the whole `Design` to `Viewport`. There is no global store; don't add one for this size of app.

## Persistence

Anything that crosses the trust boundary (localStorage, `.json` import, `?d=` share URL) MUST go through `serialize.ts` — `coerceDesign()` (calling `coerceModel`/`coerceBox`/`coerceSkadis`) clamps every field to a safe range and drops bad enums, so untrusted input can never produce an invalid `Design`. Don't `JSON.parse` a design and feed it to `buildBin`/`buildBox`/`buildSkadis` directly.

The persisted unit is a `Design` envelope `{ type, bin, box, skadis, litho, fan }` — every model is always present so toggling object type preserves each one's settings. `coerceDesign` is back-compatible: a legacy bare-`BinModel` or `{ model }` shape coerces to `{ type: 'bin', … }`, and a save predating a model (e.g. no `skadis`/`litho`/`fan`) fills that model from its default. One asymmetry: `encodeShareParam` **strips `litho.image` and `fan.image`** (data URLs that would blow the share URL past practical limits) — share links carry the relief settings only, while localStorage/.json keep the image.

Initial design resolution order (`App.initialState`): share URL `?d=` → autosave slot → `defaultDesign()`. Autosave is debounced (300ms) on every change. Named designs are keyed by case-insensitive name (re-saving overwrites). Bump `SCHEMA_VERSION` in `serialize.ts` if the shape changes incompatibly, and handle the migration in the coerce functions.

## Object types: bin, box, skadis, litho, fan

`Design.type` (an `ObjectType`) selects which object is built/shown/exported. The five are independent code paths sharing only the CSG kernel, the exporters, and — for the two relief types — `relief.ts`:

- **bin** → `buildBin` (`geometry.ts`), one mesh. See the two axes + bin geometry below.
- **box** → `buildBox` (`box.ts`), returns **two** meshes (`box` body + `lid`). `box.ts` is self-contained; don't fold box logic into `geometry.ts`.
- **skadis** → `buildSkadis` (`skadis.ts`), **one** mesh (container + hooks fused), so it exports like the bin. Self-contained.
- **litho** → `buildLitho` (`litho.ts`), **one** mesh. Mostly *not* CSG (a direct heightmap mesh — see "Lithophanes" below).
- **fan** → `buildFan` (`fan.ts`), **N** meshes, one per blade, **plus 2 pivot parts** when `pivotStyle` is `'screw'` and **a desk stand** when `standStyle` is `'sole'`. Same heightmap-not-CSG approach as the panel (see "Lithophane fans" below).

`litho` and `fan` are the two types **without STEP export** (the button is hidden for both; their `doExportSTEP` cases are unreachable) — a faceted B-rep of a ~200k-triangle relief would be enormous and useless in CAD.

**Every dispatch on `ObjectType` is an exhaustive `switch` guarded by `assertNever`** (in `serialize.ts`, `App.tsx`, `Viewport.tsx`, and `Sidebar.tsx`'s `renderControls`/`doExportSTL`/`doExport3MF`), and the header tabs come from the `TYPE_TABS` array. `OBJECT_TYPES` in `serialize.ts` is the single source of the type set. So **adding another type is compiler-guided**: extend the `ObjectType` union + `OBJECT_TYPES`, and every site that needs a new branch fails to compile until handled. The rest of the recipe: a model + `default*()` + `*OuterSize()` + builder in its own module, a `coerce*` in `serialize.ts` (threaded into `Design`/`SavedDesign`/`defaultDesign`/`serializeDesign`/`coerceDesign` **and** the `StoredDesign` literal in `storage.ts` + the `onLoad` literal in `SaveMenu.tsx`), export functions in `export.ts`, a `TYPE_TABS` row + `*Controls` in `Sidebar.tsx`. Keep each object's geometry in its own module.

Two of those sites are **not** compiler-guarded, so check them by hand when adding a type: the `StoredDesign`/`onLoad` object literals above (a missing field is a type error, so those are safe), and `Viewport`'s image-decode `prep` chain — a new type needing an async decode must be added there or it will build from a cold cache and throw.

## Box top types (`box.ts`)

**Read [`docs/design/box.md`](docs/design/box.md) before changing `box.ts`.** `BoxModel.topType` is `'sliding' | 'hinged'`, and hinged boxes split again on `hingeStyle: 'flat' | 'top'`. Dimensions are the **inner cavity**. Every builder returns watertight `box` + `lid` meshes, Y-up on Y=0.

- **sliding**: the lid rides in grooves. Two separate parts.
- **hinged / flat**: a print-in-place pin hinge, modelled and printed open and flat, exported **interlocked in place**. The lid needs **two** articulations (the pin and a living hinge) to close; one pivot sweeps it into the back wall.
- **hinged / top**: a snap-on hinge, modelled closed, printed as two parts. The axis height (`axisLift`) is load-bearing.
- **Clearances:** pin-to-bore ≈ 0.25mm, knuckle gap ≈ 0.3mm. Too small fuses the hinge solid, so don't reduce them without reading the detail.
- After a hinge change, check that the knuckles still interleave and that `box ∩ lid` stays empty through the swing.

## Box textures (`texture.ts`)

**Read [`docs/design/textures.md`](docs/design/textures.md) before changing `texture.ts`.** The lid top and the outer walls each carry a `TextureSpec`, built as CSG solids and applied with **one boolean per face group**.

- `pitch` is the only size knob; feature width and depth derive from it.
- The print rules live in `TEXTURE` + `PATTERNS` and are enforced by `resolveTexture()`, never only in the UI. They differ by how the face prints (`'top-up'`, `'bed-face'`, `'wall'`). A bed face can only be recessed.
- Builders compute the regions and `faceRegion()` insets them by `BORDER`. The hinged back wall and the lip rails are never textured.
- Knurl is one solid, not two crossed bar sets (see the coplanar rule under "Hard-won rules").

## Skadis holders (`skadis.ts`)

**Read [`docs/design/skadis.md`](docs/design/skadis.md) before changing `skadis.ts`.** One fused mesh, Y-up, +Z = front, −Z = the pegboard side. Dimensions are the **outer** container. The `SKADIS` constants are the real pegboard spec.

- **The plate must seat flush.** Nothing may enter the board channel (between the plate face and the board back) except the peg through its slot. Check that `holder ∩ board` is empty.
- **An opening must never reach the back plate or hooks.** `maxOpeningDeg(side)` enforces that in `buildSkadis`, `coerceSkadis` and the Sidebar; keep all three.

## Lithophanes (`litho.ts`)

**Read [`docs/design/lithophanes.md`](docs/design/lithophanes.md) before changing `litho.ts` or `relief.ts`.** One heightmap mesh, modelled standing on Y=0 with a flat back on z=0. Dark = thick.

- **Async image contract:** `await prepareLithoImage(m)` before `buildLitho(m)`, which throws on a cold cache.
- `orientation` (`flat` / `standing`) changes which printer axis carries tone, so it is a design choice, not a slicer one. Dithering applies to `flat` only.
- **Luminance to thickness is not linear:** `thicknessForLuminance` inverts Beer–Lambert. `tone: 0` must keep reproducing the old linear formula exactly.
- A sharp rect with no hole never touches Manifold, so re-run the edge check on that path after any `heightfieldMesh` edit.
- `relief.ts` is shared with the fan and must stay ignorant of panels and blades.

## Lithophane fans (`fan.ts`)

**Read [`docs/design/fans.md`](docs/design/fans.md) before changing `fan.ts`, `fanstand.ts` or `thread.ts`.** It covers the image mapping, blade shape, governor, tail, desk stand and pivot screw, with the measurements behind each default. One mesh per blade, plus the pivot parts and stand. Blades differ only in which slice of the photo they sample.

- **The pivot zone is a flat plate.** Re-flatten it, and the border rim, after `ditherGrid`, or the blades bind.
- **Blade spacing must clear the relief:** `hubPlateThickness` ≥ `maxThickness + BLADE_SWING_GAP`, and the rim never exceeds `maxThickness`. Otherwise the fan won't fold.
- **`imageZoom` multiplies `mmPerPx`.** Dividing inverts the control; that bug shipped once.
- **Contrast is the thickness difference, not the ratio.**
- **Blade count, spread, length and width are one constraint** (`bladesMeetAtDeg()`). Err on the overlapping side: a gap is a visible hole. Keep the flare linear.
- **The governor follows the signed `bladeDeltaRad`**, never the unsigned `bladeStepRad`. A wrong sign looks fine in the preview.
- **`fanFrame` ignores the tail; `fanExtent` includes it.**
- **The pivot barrel is a shoulder**, so tightening the screw can't seize the fan. Keep `pivotDiameter` ≥ `MIN_SCREW_PIVOT` for a printed screw.
- **Nothing in the app warns about plate depth.** Check `fanLayout().h` by hand; the default fan does not fit a 256mm bed.
- **Verify by collision, never by eye.** Neighbouring blades must not intersect at full spread or closed, and must collide when pushed past either stop. The detail file has the tests for the governor, stand and thread.

## Two independent axes: Gridfinity vs sizing

These are separate and must stay separate — a common source of confusion:

- **`gridfinity: boolean`** — whether the bin has Gridfinity *features*: the
  chamfered stacking foot, baseplate clearance, the standard corner radius, and
  magnet/screw sockets. Off = a plain flat-bottomed tray.
- **`customSize: boolean`** — whether the bin is *sized* by unit counts
  (`unitsX/Y/Z` × `gridUnit`) or by freeform mm (`sizeX/Y/Z`).

All four combinations are valid and tested. In `buildBin` the locals are
`gf = m.gridfinity` and `gridded = !m.customSize`. Feet/sockets need `gf`; the
per-cell layout needs `gridded` too (a `gf && customSize` bin gets one foot
spanning the whole footprint instead of per-cell feet). Baseplate clearance is
only subtracted from the footprint when `gf` is on (see `resolvedSize`). The
Sidebar hides the magnet/screw controls when `gridfinity` is off.

## How geometry is built (`buildBin`)

Constructive solid geometry pipeline, in order:

1. Solid rounded-rectangle body (`roundedPrism`) + one chamfered Gridfinity foot per grid cell
2. Subtract the interior cavity → walls + floor
3. Add dividers; subtract finger-scoop cylinders; add label tabs
4. Subtract magnet / screw sockets from the underside
5. Add the stacking lip, then `weld()` the whole thing into one indexed mesh

**Coordinate convention:** Y is up in the viewport; the build plate is at `Y = 0`. Exporters bake a `+90° X` rotation (`toZUp` in `export.ts`) to convert to **Z-up** (slicer convention). (It's +90°, not −90° — −90° prints upside down; that was a real bug we fixed.)

### Hard-won rules for editing geometry — read before touching `buildBin`

- **Additive parts must overlap their neighbours, never touch coplanar.** Coplanar contact in CSG produces open edges. Use the `EPS` overlap constant. Dividers dip into the floor and span past the inner walls; feet overshoot up into the body; the lip overlaps the body top by `EPS`.
- **Tool shells must not share coplanar, overlapping faces** — neither inside one multi-shell tool mesh nor as separate inputs to one boolean. Manifold's coplanar handling then leaves coincident-but-distinct vertices where their side walls cross (exact edge check clean, quantized STL check pinched). Build such features as one solid (see the knurl in `texture.ts`).
- **`ExtrudeGeometry` is not a clean CSG input.** Its caps and walls aren't welded, and Manifold's `ofMesh` rejects non-manifold input. `roundedPrism` runs `weld()` on its output; `toManifold` in `csg.ts` also welds before conversion. Keep both — Manifold throws on bad input rather than silently producing garbage.
- **CSG is async to initialise.** `initCSG()` loads the WASM module once; `App` awaits it and gates rendering/export on a `ready` flag. `buildBin` itself is synchronous and throws if called before init. Don't call `buildBin`/`exportSTL`/`export3MF` before `ready`.
- **CSG is expensive.** The viewport debounces rebuilds (~80ms). Don't move `buildBin` into a render path that runs every frame.

## Watertightness

Output is **guaranteed watertight and manifold** — Manifold operates on manifold meshes and produces meshes where every edge is shared by exactly two triangles. This was switched from `three-bvh-csg` (which left hundreds of non-manifold edges that Bambu Studio rejected) specifically to fix that.

When verifying exports: check structural validity (STL header/size consistency `84 + tris*50`; 3MF is a valid ZIP with the model XML) **and** that the manifold edge check returns 0 open / 0 non-manifold edges. Quantize vertices (~1e-3mm) when checking exported STL because the STLExporter re-expands to non-indexed triangles.

**Exception — the relief types (litho panels and fan blades):** position-quantizing a relief mesh produces FALSE non-manifold edges. Trimming the relief grid leaves a handful of pinch points where two topologically distinct vertices share one position, so quantizing re-does the merge the builders deliberately avoid. Verify litho/fan output with the **exact index-based** edge test on the indexed `BufferGeometry` (which is 0/0), not on quantized STL vertices. Also: when testing any change to either, **use a real image** — `defaultLitho()`/`defaultFan()` have `image: null`, which builds a flat plate and exercises none of the relief/trim topology that actually breaks (this masked a bug once). A regression here means the WASM kernel got bypassed or an input primitive isn't manifold.

Relatedly, when checking that a **dithered** relief sits on the layer grid, "off-grid" is only meaningful for vertices away from *every* cut. The trim interpolates z along each cell it slices, and a fan blade is narrow, so most of it is within a sample of the **side** edges — filter on distance to the local silhouette half-width, not just radially, or a correct mesh looks like it has ~1500 violations. Measured correctly: 24k interior vertices, 0 off-grid, 7 distinct heights.

## Export format notes

**Read [`docs/design/export.md`](docs/design/export.md) before changing `export.ts`.**

- **STL:** size must equal `84 + triangles*50`. **Never add trailing bytes:** slicers then reject the file. Design metadata lives only in the 3MF.
- **3MF:** one `<object>` per part. The ZIP writer and CRC32 are dependency-free on purpose; don't pull in JSZip.
- **STEP:** a faceted B-rep, for bins, boxes and skadis holders only.
- `toZUp()` rotates **+90° about X** for export. −90° prints upside down.

## Conventions

- TypeScript strict mode is on (`noUnusedLocals`, `noUnusedParameters`). The build fails on unused symbols.
- Match the existing comment density — geometry code is heavily commented because the math isn't obvious; UI components are not.
- Keep `GRIDFINITY` constants in `types.ts` as the single source; don't scatter magic numbers into `geometry.ts`.
- Sidebar uses small inline presentational components (`Section`, `Field`, `NumberInput`, `Toggle`, `Seg*`). Reuse them rather than adding bespoke markup.

## Gotchas

- The `.playwright-mcp/` dir is gitignored scratch space from browser verification; safe to delete.
- `dist/` is build output; delete after verifying a build.
- Dev server: if a port is taken, vite picks the next one — check its startup log for the actual URL.
