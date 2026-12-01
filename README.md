# GeoRuler MCP — Geodesic Surveying, Deed Reconstruction & CAD

<p align="center">
  <img src="https://georuler.app/logo.png" width="96" height="96" alt="GeoRuler Logo" />
</p>

Official **Model Context Protocol (MCP)** plugin and extension for **[GeoRuler](https://georuler.app)** (published by **Connect Brands LLC**), compatible with **Google Gemini**, **OpenAI ChatGPT & Codex**, **Anthropic Claude**, and **Google Antigravity**.

- **Remote Streamable HTTP Endpoint:** `https://georuler.app/mcp`
- **Web Studio:** [https://georuler.app/studio](https://georuler.app/studio)
- **Android App (Google Play):** [GeoRuler: Medir Área, GPS, CAD](https://play.google.com/store/apps/details?id=com.georuler.app)
- **Privacy Policy:** [https://georuler.app/privacy](https://georuler.app/privacy) · **Terms:** [https://georuler.app/terms](https://georuler.app/terms)

---

## Features (9 Geodesic, Aerial Satellite & CAD MCP Tools)

| Tool | Safety Mode | Description |
| :--- | :--- | :--- |
| `georuler_aerial_satellite_snapshot` | Read-only (Free instant) | Renders a real high-resolution Esri World Imagery aerial satellite survey photo with parcel boundary, vertex pins (`P1..Pn`), North compass, and Acres/SqFt/Hectares HUD directly inside the chat. |
| `georuler_measure_lot` | Read-only (Free instant) | Exact PostGIS 3.4 WGS84 spheroid area (`acres`, `sq ft`, `ha`, `m²`, *alqueires*), segment azimuths, UTM coordinates, inline aerial satellite photo, 3D map (`https://georuler.app/q/...`), and KML/GeoJSON/DXF. |
| `georuler_reconstruct_deed_memorial` | Read-only (Free instant) | Reconstructs WGS84 polygons from legal property deeds (*Metes & Bounds*, *Bearings*, *Azimuths*, *Matrículas*) in feet, chains, rods, links, meters, or *braças*; audits `1:N` linear closure error + aerial photo. |
| `georuler_list_synced_lots` | Read-only (OAuth / Key) | Lists all field-measured GPS lots, cutouts, markers, and aerial satellite PNG links synced from the GeoRuler mobile app. |
| `georuler_push_lot_to_phone` | Write (OAuth / Key) | Sends a polygon or reconstructed deed directly to the user's GeoRuler phone app for offline GPS field stakeout. |
| `georuler_split_and_sync_to_phone` | Write (OAuth / Key) | Subdivides a parcel into exact geodesic *Parcel A* & *Parcel B* fractions preserving interior cutouts. |
| `georuler_add_cutout_to_lot` | Write (OAuth / Key) | Subtracts interior exclusion rings (ponds, easements, reserves, structures) and recalculates net area. |
| `georuler_add_stakeout_marker` | Write (OAuth / Key) | Adds named GPS stakeout pins (*Corner*, *Gate*, *Obstacle*, *Note*) for field compass navigation. |
| `georuler_update_or_delete_lot` | Destructive (OAuth / Key) | Renames, groups, annotates, or soft-deletes a synced parcel. |

---

## Quick Install

### 1. Google Gemini CLI & Antigravity
```bash
gemini extensions install https://github.com/davimaciel1/georuler-mcp
```

### 2. Google Gemini Web / ChatGPT / Claude (Remote MCP Connector)
Add the remote Streamable HTTP MCP URL directly in your AI client:
```text
https://georuler.app/mcp
```
*(No authentication is required for instant deed reconstruction, WGS84 area calculation, and 3D satellite maps. Optional OAuth 2.1 + PKCE or `gr_live_...` pairing key connects 2-way mobile GPS sync and AutoCAD `.DXF` export.)*

### 3. Claude Code
```bash
claude mcp add --transport http georuler https://georuler.app/mcp
```

---

## License
MIT © Connect Brands LLC
