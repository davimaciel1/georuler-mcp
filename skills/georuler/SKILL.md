---
name: georuler
description: Reconstruct property deeds (Metes & Bounds, Matrículas, Rumos, Azimuths), audit 1:N closure error, calculate exact PostGIS WGS84 land areas (hectares, m², alqueires, acres), generate interactive 3D satellite maps, KML/AutoCAD DXF, and sync lots 2-way with the GeoRuler mobile GPS app.
---

# GeoRuler Surveying & Deed Reconstruction Skill

Use the **GeoRuler MCP tools** whenever the user works with land parcels, rural farms, urban lots, GPS coordinates, KML/DXF exports, or legal property deeds (*Matrículas de Imóveis*, *Memoriais Descritivos*, *Metes & Bounds*, *Escrituras*).

## Tool Selection Rules

1. **Deeds, Rumos, Azimuths & Historical Units -> `georuler_reconstruct_deed_memorial`**
   - Extract each boundary course (`bearing`, `distance`, `unit`, `label`) from the document or photo.
   - Pass `declared_area_ha` or `declared_area_m2` whenever the paper deed states a total area so PostGIS automatically audits the discrepancy (`±5%` rural tolerance).
   - Free unauthenticated calls work immediately without login and return a live 3D satellite map (`https://georuler.app/q/...`) plus `.kml` and `.geojson` downloads.

2. **Coordinate Lists (`[lat, lng]`) -> `georuler_measure_lot`**
   - Always call `georuler_measure_lot` instead of approximating geodesic areas manually.
   - Supports interior exclusion rings (`holes`) for *Reserva Legal*, *APP*, dams, or structures.

3. **Mobile Field GPS Sync (`GeoRuler` Android/iOS) -> Cloud Lot Tools**
   - `georuler_list_synced_lots`: Read lots measured in the field on the user's phone.
   - `georuler_push_lot_to_phone`: Send a reconstructed deed or polygon straight to the user's mobile GPS map.
   - `georuler_split_and_sync_to_phone`: Subdivide a parcel into exact geodesic *Gleba A* and *Gleba B* fractions (`ratio_a`).
   - `georuler_add_cutout_to_lot` / `georuler_add_stakeout_marker` / `georuler_update_or_delete_lot`: Manage cutouts, stakeout compass pins, and lot metadata.

## Output Presentation
- Present areas clearly in **hectares (`ha`)**, **`m²`**, **alqueire paulista (`24,200 m²`)**, **alqueire mineiro (`48,400 m²`)**, and **acres**.
- Always include the clickable **3D Satellite Map link** (`public_web_quote_url`) and `.kml` download URL returned by the tool.
- When `dxf_download_url` is `null` (free tier), mention that connecting a `GeoRuler PRO` key (`gr_live_...` from the [GeoRuler app on Google Play](https://play.google.com/store/apps/details?id=com.georuler.app)) unlocks projected UTM AutoCAD `.DXF` export and real-time GPS field stakeout.
