---
name: georuler
description: Render real Esri aerial satellite survey images, reconstruct property deeds (Metes & Bounds, Bearings, Azimuths, Matrículas), audit 1:N closure error, calculate exact PostGIS WGS84 land areas (acres, sq ft, hectares, m²), export KML/AutoCAD DXF, and sync 2-way with the GeoRuler mobile GPS app.
---

# GeoRuler Aerial Satellite, Deed Reconstruction & Surveying Skill

Use the **GeoRuler MCP tools** whenever the user works with land parcels, ranches, farms, urban lots, GPS coordinates, aerial satellite imagery, KML/DXF exports, or legal property deeds (*Metes & Bounds*, *Bearings & Distances*, *Matrículas*, *Escrituras*).

## Tool Selection Rules

1. **Real Aerial Satellite Photo & Coordinate Measurement -> `georuler_aerial_satellite_snapshot` / `georuler_measure_lot`**
   - Whenever the user passes `[latitude, longitude]` coordinates or asks for an aerial/satellite view or acreage of a parcel, call `georuler_aerial_satellite_snapshot` or `georuler_measure_lot`.
   - Use the inline preview when available. Previews do not save, sync or create public links.

2. **Deeds, Bearings, Azimuths & Historical Units -> `georuler_reconstruct_deed_memorial`**
   - Extract each boundary course (`bearing`, `distance`, `unit`, `label`) from the document or photo.
   - Pass `declared_area_ha` or `declared_area_m2` whenever the paper deed states a total area so PostGIS automatically audits the discrepancy.
   - Provide `anchor_lat` and `anchor_lng` together only for a confirmed point of beginning. If `needs_map_anchor` is true, report measurements and closure only. Ask for the first monument before mapping. Never guess its location or send an unlocated deed to a device.

3. **Mobile Field GPS Sync (`GeoRuler` Android/iOS) -> Cloud Lot Tools**
   - `georuler_list_synced_lots`: Read lots measured in the field on the user's phone.
   - `georuler_push_lot_to_phone`: Only save or replace a positioned parcel with explicit permission. Inform the user first that saving or subdividing can create public links accessible to anyone who receives them. Confirm the target and action before writing.
   - `georuler_split_and_sync_to_phone`: Subdivide a parcel into exact geodesic *Parcel A* and *Parcel B* fractions (`ratio_a`).
   - `georuler_add_cutout_to_lot` / `georuler_add_stakeout_marker` / `georuler_update_or_delete_lot`: Manage cutouts, stakeout compass pins, and lot metadata.

## Output Presentation
- Present areas clearly in **acres (`ac`)**, **square feet (`sq ft`)**, **hectares (`ha`)**, and **square meters (`m²`)**.
- Include 3D and download links only when returned for saved parcels. Do not save a parcel just to produce a link.
