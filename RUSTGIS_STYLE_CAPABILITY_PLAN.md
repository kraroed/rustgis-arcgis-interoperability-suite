# RustGIS Saved-Style Symbol-Layer Capability Plan

**Status:** Approved scope extension; six-commit current-upstream port submitted as a draft PR; validation pending  
**Approval date:** 2026-12-18  
**Target fork:** https://github.com/kraroed/RustGIS  
**Upstream:** https://github.com/opengeos/RustGIS

## 1. Why this work is necessary

The unified ArcGIS Import plugin converted the real `Watercolor.stylx` file successfully: 87 items were converted to `Watercolor.rgisstyle`. In RustGIS 0.11.0, the point symbols rendered correctly, but line symbols appeared as solid strokes and polygon symbols lost their picture-based fill/stroke elements and showed thick black outlines.

The v0.11.0 `StyleItem` model stores the renderer and labels but does not store a style's `fill_layers`, `line_strokes`, `stroke_levels`, or `fill_outline_level`. Consequently, the style-library round trip drops those symbol-layer properties.

## 2. Approved scope

The user explicitly approved a narrow exception to the plugin-only boundary: modify the existing RustGIS fork to add the missing saved-style capability and pursue upstream contribution. Do not create another fork. Do not expand into unrelated RustGIS features.

Required behavior:
- Save and serialize stacked polygon fill layers and line strokes in `.rgisstyle` items.
- Retain stroke-level and fill-outline-level behavior.
- Restore these fields when applying a saved style to a layer.
- Preserve picture marker/fill data in those stacks.
- Declare a capability (currently named `style-symbol-layers`) so older readers refuse files they cannot safely preserve rather than silently dropping fields.
- Include read/repair accounting and clear notices for picture elements or unsupported/lost content.
- Render stacked strokes on polygon boundaries, including marker placement on closed rings.
- Preserve backward compatibility for legacy style files without the new fields.

## 3. Existing work discovered

The fork already contains branch `feature/saved-style-symbol-layers` at commit `c7fc76eb243945aa98a56422db5e610eac7fbe29`.

The branch contains 28 commits and changes these areas:
- `crates/engine/src/project.rs`: extends `StyleItem` with `fill_layers`, `line_strokes`, `stroke_levels`, and `fill_outline_level`.
- `crates/engine/src/cmd/items.rs`: preserves those fields when creating, importing, and applying saved styles.
- `crates/engine/src/project_capabilities.rs`: declares the `style-symbol-layers` capability and picture-marker capability requirements.
- `crates/render/src/lib.rs` and `crates/render/src/stroke_paths.rs`: draws stacked strokes on polygon boundaries and closes polygon rings for stroke-marker placement.
- Tests cover style round trips, picture fill/stroke markers, capability declarations, and polygon boundary stroke paths.

This is promising existing work, not yet accepted as complete. The original branch was based on `507819d5c7eface0b07ef919a7d20544ba0e15d8`, 28 commits ahead and 65 behind current upstream. Its 13-file implementation has been ported to a clean branch based on current upstream `5fbd7d7ec2b456a68af888643369ce0bf116f7ef`: `feature/saved-style-symbol-layers-upstream`, head `15d754aabbf5c7254320e93cbf1bbb4136880c6f`, in six focused commits across 15 files. The port includes a project-schema update and a `style.apply` regression test. Draft upstream PR [#4910](https://github.com/opengeos/RustGIS/pull/4910) is open and mergeable. Its CI runs are currently `action_required`; no Rust test jobs have run.

## 4. Validation gates

1. Reconcile the feature branch with current upstream without discarding unrelated upstream work.
2. Run formatting, compile checks, focused unit tests, engine tests, rendering tests, schema checks, and relevant full CI.
3. Verify old `.rgisstyle` files without stacked fields still load as before.
4. Verify new style files declare the capability and older readers reject them safely.
5. Verify point, line, and polygon stacks, including picture elements, outlines, dashes, offsets, levels, holes/rings, and mixed symbol layers.
6. Build a RustGIS test release from the fork and install it on Windows.
7. Reopen and inspect the real Watercolor style in RustGIS. Confirm line and polygon picture elements, colors, widths, outlines, and placements against the source.
8. Rerun the unified ArcGIS Import conversion of the 87-item Watercolor library.
9. Only mark the style workflow accepted after the user confirms the rendered output is correct.

## 5. Ownership and release discipline

- Keep work in `kraroed/RustGIS`; do not modify `opengeos/RustGIS` directly.
- Prefer a focused upstream pull request once the branch is current and tests pass.
- Do not ship a RustGIS build or ArcGIS plugin claiming the capability until the full save/reopen/apply/render round trip is verified.
- Keep the standalone style importer installed until the unified workflow passes acceptance.

## 6. Companion converter correction

Source inspection of the pinned ArcGIS Style Converter found a second independent gap: it emitted picture strokes only for `Polyline` styles, explicitly omitted `CIMPictureStroke` layers from polygon styles, and did not put `style-symbol-layers` in the `.rgisstyle` header. The RustGIS core change alone would therefore not restore polygon picture outlines or protect old readers from silently dropping stack fields.

A companion fix is in draft [Style Importer PR #2](https://github.com/kraroed/rustgis-arcgis-style-importer/pull/2). It converts picture strokes for both line and polygon symbols, reports polygon stroke preservation, and declares `style-symbol-layers` and `picture-markers` (plus SVG requirements where applicable). The PR adds polygon picture-fill/stroke tests and updates the README. The same code passed Linux, macOS, and Windows CI in run [50220081385](https://github.com/kraroed/rustgis-arcgis-style-importer/actions/runs/50220081385); clean-base PR #2 also passed all platforms in [run 50220467183](https://github.com/kraroed/rustgis-arcgis-style-importer/actions/runs/50220467183). The PR remains draft until the RustGIS capability is available and the Watercolor UI round trip is verified.

Do not update the unified plugin's pinned source revision or publish a converter release until the RustGIS capability and converter PRs pass their required checks and the Watercolor UI round trip is verified.
