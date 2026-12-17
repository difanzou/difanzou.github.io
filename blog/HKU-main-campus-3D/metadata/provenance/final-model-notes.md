# Final model notes

These notes summarize the delivered Blender scenes and GLB assets from the final campus package, dated 2026-12-14.

## Modeling basis

The detailed model follows the University of Hong Kong Estates Office Main Campus map (25.2, April 2025) and Hong Kong Government Lands Department / CSDI 3D map, terrain, orthophoto, and pedestrian-network source data. The 54 map identifiers include building groups, wings, platforms, gardens, passages, plazas and landmarks; they do not represent 54 standalone buildings. Exterior photographs informed manual modeling, but were not used as video backgrounds or distributed with this repository.

## Spatial convention

- Projected system: Hong Kong 1980 Grid System, EPSG:2326.
- Blender coordinates: meters, `(832100 - E, 816015 - N, mPD - 80)`.
- GLB axes: `(X, Z, -Y)`.
- Vertical datum: Hong Kong Principal Datum. Recorded elevation is not the same as clear building height.

## Scene scope and limitations

The aerial scene is a continuous camera animation over the main campus. University Street is a separate scene with distinct upper and lower levels and animated escalator steps. The GLB export is for exchange and web use; Blender-only materials, modifiers, cameras, and animation behavior can be simplified or unsupported in other viewers. Exact appearance may vary by Blender version, render engine, graphics hardware, and GLB implementation.

This is a visual reconstruction, not a survey product. Detail outside the authored camera routes is incomplete. Some construction dimensions and façade divisions are estimated from public images and documents. The model is not endorsed by HKU or the Hong Kong Government.

## Source and rights boundary

Reference photographs are not redistributed. Their source metadata is in `references/sources.csv`. Government data, Poly Haven materials, and original project geometry retain their respective terms as described in `NOTICE.md` and `ASSET-LICENSES.csv`.
