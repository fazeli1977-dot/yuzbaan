# Security & Wildlife Geo-Privacy Policy (`SECURITY.md`)

**YuzBaan — Asiatic Cheetah Scientific Observatory (`v1.0.0`)**  
*Acinonyx jubatus venaticus* (Griffith, 1821) — IUCN Red List: **Critically Endangered (`CR C2a(i); D`)**

---

## 1. Supported Versions

| Version | Release Channel | Live Production Deployment | Security & Geo-Privacy Support |
| :--- | :--- | :--- | :--- |
| **`1.0.x`** (`v1.0.0`) | Production Stable | [yuzbaan.pages.dev](https://yuzbaan.pages.dev/?lang=en) | Supported (Active security & conservation geo-privacy fixes) |
| `< 1.0.0` (`0.1.0`–`0.6.0`) | Pre-release Phases 1–6 | Superseded | Superseded by `v1.0.0` |

---

## 2. Reporting a Software or Geo-Privacy Vulnerability

If you discover a security vulnerability in the live YuzBaan observatory (including XSS, Content-Security-Policy or edge header bypasses, Service Worker cache poisoning, or wildlife geo-privacy sanitization bypasses), **do not open a public GitHub issue**.

Please report it privately to the Designer & Maintainer:

- **Maintainer:** Alireza Fazeli Sani
- **Email:** `alirezafazeli@live.com`
- **Subject Prefix:** `[YUZBAAN-SECURITY]`

Please include affected URLs or modules, reproduction steps, and impact assessment. Verified reports receive acknowledgement within **72 hours** and prioritized remediation prior to public disclosure.

---

## 3. IUCN SSC Anti-Poaching & Wildlife Geo-Privacy Protocol (Charter Clause 6)

Because the Asiatic cheetah (*Acinonyx jubatus venaticus*) survives in the wild solely across fragmented desert and steppe habitats in Iran as a **Critically Endangered (`CR`)** subspecies, YuzBaan enforces **spatial wildlife privacy as a hard security boundary**:

1. **Mandatory Coordinate Coarsening (`0.2° × 0.2°` Grid):**
   Every biological occurrence coordinate retrieved from external APIs (`GBIF taxonKey=6164720`, `iNaturalist taxon_id=147527`) is snapped onto a coarse **`0.2°` (~22 km)** grid cell *before* local caching or Leaflet GIS rendering.
2. **Mandatory EXIF GPS Stripping on Media:**
   Wikimedia Commons file metadata is inspected for embedded `GPSLatitude`, `GPSLongitude`, `GPSDestLatitude`, and `GPSDestLongitude` EXIF fields; embedded camera coordinates are never rendered or exposed in the UI.
3. **Zero Speculative Boundaries or Sensitive Pins:**
   Protected area polygons are rendered solely from empirically verified OpenStreetMap boundary relations linked via Wikidata (`P402`). Reserves lacking verified public boundary relations render regional reference centroids only—never guessed polygons, camera-trap stations, waterholes, or denning locations.
4. **Zero User Geolocation Harvesting:**
   - Web edge headers enforce `Permissions-Policy: geolocation=(), camera=(), microphone=()`.
   - Android packaging (`ir.yuzbaan.observatory`) requests **zero** `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION` permissions.
5. **Strict Prohibition in Public Issues & Discussions:**
   Never submit un-obscured field coordinates, camera-trap GPS logs, denning locations, or unpublished ranger patrol tracks in Issues, Pull Requests, or Discussions. Any accidental submission of sensitive wildlife coordinates will be immediately redacted and purged.
