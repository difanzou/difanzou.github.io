# Coordinate systems and identifiers

The detailed campus scene uses Hong Kong 1980 Grid System, EPSG:2326. Blender coordinates are in meters and are derived from projected eastings/northings and mPD elevations. The final delivery notes record the current transform:

```text
Blender: (832100 - E, 816015 - N, mPD - 80)
GLB:     (X, Z, -Y)
```

These offsets place the campus near the Blender origin. Elevations are referenced to Hong Kong Principal Datum; they are not measured clear building heights. Consult `anchors.json`, `campus-coordinates.json`, and `campus-site.json` for the delivered point sets. The lightweight overview model is a separate simplified scene; do not assume every object name or origin matches the detailed scene.

`buildings.csv` follows the 2025 Main Campus map numbering used in the source research. A map ID may refer to a building group, wing, plaza, garden, or passage, not necessarily one standalone building.
