---
name: georuler
description: Render real Esri aerial satellite survey images, reconstruct property deeds (Metes & Bounds, Bearings, Azimuths, Matrículas), audit 1:N closure error, calculate exact PostGIS WGS84 land areas (acres, sq ft, hectares, m²), export KML/AutoCAD DXF, and sync 2-way with the GeoRuler mobile GPS app.
---

# GeoRuler Aerial Satellite, Deed Reconstruction & Surveying Skill

Use the **GeoRuler MCP tools** whenever the user works with land parcels, ranches, farms, urban lots, GPS coordinates, aerial satellite imagery, KML/DXF exports, or legal property deeds (*Metes & Bounds*, *Bearings & Distances*, *Matrículas*, *Escrituras*).

## Tool Selection Rules

1. **Real Aerial Satellite Photo & Coordinate Measurement -> `georuler_aerial_satellite_snapshot` / `georuler_measure_lot`**
   - Whenever the user passes `[latitude, longitude]` coordinates or asks for an aerial/satellite view or acreage of a parcel, call `georuler_aerial_satellite_snapshot` or `georuler_measure_lot`.
   - Always embed the returned `markdown_aerial_image` (`![...](https://georuler.app/q/.../satellite.png)`) verbatim in your reply so the user sees the real aerial satellite survey photo inline!

2. **Deeds, Bearings, Azimuths & Historical Units -> `georuler_reconstruct_deed_memorial`**
   - Extract each boundary course (`bearing`, `distance`, `unit`, `label`) from the document or photo.
   - Pass `declared_area_ha` or `declared_area_m2` whenever the paper deed states a total area so PostGIS automatically audits the discrepancy.
   - Embed `markdown_aerial_image` and `public_web_quote_url` in your reply.

3. **Mobile Field GPS Sync (`GeoRuler` Android/iOS) -> Cloud Lot Tools**
   - `georuler_list_synced_lots`: Read lots measured in the field on the user's phone.
   - `georuler_push_lot_to_phone`: Send a reconstructed deed or polygon straight to the user's mobile GPS map.
   - `georuler_split_and_sync_to_phone`: Subdivide a parcel into exact geodesic *Parcel A* and *Parcel B* fractions (`ratio_a`).
   - `georuler_add_cutout_to_lot` / `georuler_add_stakeout_marker` / `georuler_update_or_delete_lot`: Manage cutouts, stakeout compass pins, and lot metadata.

## Output Presentation
- Present areas clearly in **acres (`ac`)**, **square feet (`sq ft`)**, **hectares (`ha`)**, and **square meters (`m²`)**.
- Always embed `markdown_aerial_image` verbatim and include the clickable **3D Satellite Map link** (`public_web_quote_url`) plus `.kml` / `.dxf` links.
