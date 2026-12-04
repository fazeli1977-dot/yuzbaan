<div align="center">
  <img src="./assets/yuzbaan-emblem.svg" alt="YuzBaan Emblem" width="116" height="116" />

  # YuzBaan (`v1.0.0`)
  **Scientific Habitat, Telemetry, Genomics & Conservation Observatory for the Critically Endangered Asiatic Cheetah (*Acinonyx jubatus venaticus*)**

  [![Live Production Observatory](https://img.shields.io/badge/Live_Observatory-yuzbaan.pages.dev-F59E0B?style=for-the-badge&logo=cloudflare&logoColor=white)](https://yuzbaan.pages.dev/?lang=en)
  [![Release v1.0.0](https://img.shields.io/badge/Release-v1.0.0-10B981?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fazeli1977-dot/yuzbaan/releases/tag/v1.0.0)
  [![Download Android APK](https://img.shields.io/badge/Android_APK-v1.0.0_%284.5_MB%29-059669?style=for-the-badge&logo=android&logoColor=white)](https://yuzbaan.pages.dev/downloads/yuzbaan-v1.0.0-android.apk)
  [![IUCN Red List](https://img.shields.io/badge/IUCN_Red_List-CR_C2a%28i%29%3B_D-DC2626?style=for-the-badge)](https://doi.org/10.2305/IUCN.UK.2008.RLTS.T220A13035342.en)
  [![Zero Mock Charter](https://img.shields.io/badge/Charter-0%25_Mock_Data-0EA5E9?style=for-the-badge)](#2-the-six-clause-zero-mock-scientific-data-charter)
  <br />
  [![Geo-Privacy](https://img.shields.io/badge/Geo--Privacy-0.2%C2%B0_IUCN_Grid-14B8A6?style=flat-square)](./SECURITY.md)
  [![Bilingual](https://img.shields.io/badge/i18n-English_%7C_%D9%81%D8%A7%D8%B1%D8%B3%DB%8C_%28RTL%29-6366F1?style=flat-square)](https://yuzbaan.pages.dev/?lang=fa)
  [![Offline PWA](https://img.shields.io/badge/PWA-SHA--256_Offline_Ready-8B5CF6?style=flat-square)](#48-offline-first-field-pwa-console--zero-location-android-suite)
  [![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](./LICENSE)
  [![Citation CFF](https://img.shields.io/badge/Cite-CITATION.cff-EC4899?style=flat-square)](./CITATION.cff)
  [![Sponsor YuzBaan](https://img.shields.io/badge/Sponsor-Support_YuzBaan-DB2777?style=flat-square&logo=githubsponsors&logoColor=white)](./SUPPORT.md)

  **[Launch Live Observatory (English)](https://yuzbaan.pages.dev/?lang=en)** • **[Launch Live Observatory (Persian / فارسی)](https://yuzbaan.pages.dev/?lang=fa)** • **[Download Android APK](https://yuzbaan.pages.dev/downloads/yuzbaan-v1.0.0-android.apk)** • **[Architecture](#3-system-provenance--anti-poaching-architecture)** • **[Visual Tour](#4-visual-observatory-tour-v100)** • **[Geo-Privacy Policy](./SECURITY.md)** • **[Sponsor & Grants](./SUPPORT.md)** • **[Cite YuzBaan](./CITATION.cff)**
</div>

---

> **Repository Scope Notice:** This repository serves as the **official public scientific showcase, architectural reference, citation registry (`CITATION.cff`), and wildlife geo-privacy disclosure hub** for **YuzBaan (`v1.0.0`)**. To safeguard deployment infrastructure and enforce strict anti-poaching spatial governance, the production application source tree is maintained in a private core repository while the full interactive platform is openly accessible at **[yuzbaan.pages.dev](https://yuzbaan.pages.dev/?lang=en)**.

---

## 1. Scientific Mission & Ecological Context

**YuzBaan** (*"Guardian of the Cheetah"*) is a bilingual (English LTR / Persian RTL), offline-capable Progressive Web Application (**PWA**) and conservation informatics observatory dedicated to the **Asiatic cheetah (*Acinonyx jubatus venaticus*, Griffith 1821)**—a **Critically Endangered (`CR C2a(i); D`)** felid subspecies listed on **CITES Appendix I**, whose sole surviving wild breeding population persists across fragmented desert and steppe refuges on Iran's central and northeastern plateau.

Built for conservation biologists, wildlife managers, GIS analysts, and scientific educators, YuzBaan unifies **nine keyless authoritative scientific APIs**, **peer-reviewed camera-trap and genomic datasets**, **IUCN SSC anti-poaching spatial coarsening (`0.2° × 0.2°`)**, and **three-tier SHA-256 offline field caching** into a single auditable platform.

---

## 2. The Six-Clause Zero Mock Scientific Data Charter

Every metric, map geometry, bibliographic record, and chart in YuzBaan is bound by six non-negotiable engineering rules:

1. **`NO-MOCK-DATA` — Zero Synthetic Fallbacks:** No mock arrays, placeholder sightings, fabricated telemetry, or speculative reserve boundaries exist anywhere in the platform.
2. **`DIRECT-CITATION` — Verifiable Primary Provenance:** Every empirical figure, biological trait, and conservation status cites its authoritative source, publication year, and clickable `DOI` or permanent registry URI.
3. **`LIVE-SYNC-TRANSPARENCY` — Dual-Calendar Telemetry & Honest Failure States:** Every live HTTP response records round-trip latency and retrieval timestamps in both **UTC** and the **Solar Hijri (Jalali)** calendar. When upstream endpoints rate-limit or go offline, the Service Worker strictly avoids synthetic JSON spoofing and surfaces timestamped `cached_fallback` or explicit upstream error states.
4. **`HONEST-EMPTY-CHARTS` — Epistemic Integrity in Visualization:** Custom vector `SVG` visualizations never plot default or placeholder numbers; if an upstream feed is unreachable and uncached, charts explicitly render *"No verified data available"*.
5. **`RIGOROUS-DEMOGRAPHICS` — Peer-Reviewed Survey Windows Only:** Camera-trap baselines, anthropogenic mortality drivers, effective population size ($N_e$), and heterozygosity comparisons are extracted verbatim from peer-reviewed literature and formal `IUCN` / `CITES` assessments—never unverified press claims.
6. **`CONSERVATION-GEO-ETHICS` — Mandatory IUCN SSC Anti-Poaching Geo-Privacy:**
   - All external biological coordinates (`GBIF`, `iNaturalist`) are snapped client-side onto a coarse **`0.2° × 0.2°` (~22 km)** grid *prior* to local caching or Leaflet GIS rendering.
   - Open-licensed media retrieved from Wikimedia Commons undergoes automated `EXIF` inspection to strip embedded camera `GPSLatitude` / `GPSLongitude` coordinates.
   - Web edge headers enforce `Permissions-Policy: geolocation=(), camera=(), microphone=()`, and the Android package (`ir.yuzbaan.observatory`) requests **zero** device location permissions.

---

## 3. System Provenance & Anti-Poaching Architecture

![YuzBaan v1.0.0 — Scientific Data Provenance & Geo-Privacy Architecture](./assets/yuzbaan-architecture.svg)

---

## 4. Visual Observatory Tour (`v1.0.0`)

### 4.1. Taxonomic Reference & Six-Clause Scientific Charter
Authoritative subspecies identifiers (`GBIF: 6164720`, `IUCN: 220`, `NCBI: 2714992`, `Wikidata: Q278912`, `CoL: 5FDDK`, `iNaturalist: 147527`) paired with interactive module routing and real-time provenance status.

![Overview & Scientific Data Charter](./assets/screenshots/01-overview-charter.png)

### 4.2. Live 9-Endpoint Scientific API Verification Workbench
Real-time schema validation, HTTP status auditing, round-trip latency measurement, and transparent `localStorage` snapshot inspection across all nine upstream registries.

![Live Scientific API Verification Workbench](./assets/screenshots/02-live-api-workbench.png)

### 4.3. Scientific Leaflet GIS Observatory & `0.2°` Anti-Poaching Grid
Interactive multi-layer cartography combining documented OpenStreetMap `GeoJSON` reserve boundaries, Wikidata `P625` reference centroids, and `0.2° × 0.2°` coarsened occurrence cells—with zero speculative polygons drawn for reserves lacking public OSM boundary relations.

![Scientific GIS Map & 0.2-Degree Geo-Privacy Grid](./assets/screenshots/03-scientific-gis-map.png)

### 4.4. Peer-Reviewed Demographic, Mortality & Range Contraction Analytics
Bespoke vector `SVG` analytics synthesizing cumulative national camera-trap effort (`Farhadinia et al., 2017`), IUCN mature individual ceilings (`< 50`), northern core effective population size (`Ne = 12`, `CITES CoP19 Inf. 23`), and `-76.8%` historical range contraction.

![Demographic, Mortality & Range Contraction Analytics](./assets/screenshots/04-demographic-analytics.png)

### 4.5. Six Iranian Protected Habitat Dossiers & Live Open-Meteo Telemetry
Ecological profiles, wild ungulate prey guilds, anthropogenic threat matrices, and simultaneous gridded numerical weather telemetry (`2m` air temperature, relative humidity, `10m` wind, precipitation) across Touran, Miandasht, Kavir, Naybandan, Dar-e Anjir, and Abbasabad Naein.

![Protected Habitat Dossiers & Open-Meteo Telemetry](./assets/screenshots/05-habitat-dossiers.png)

### 4.6. Multi-Engine Scholarly Literature Explorer & Preprint Auditor
Parallel live bibliographic queries across **Crossref**, **Europe PMC**, and **OpenAlex** with automated `DOI` normalization, explicit separation of peer-reviewed journal articles from unrefereed preprints, curated landmark `DOI` dossiers, and one-click `BibTeX` / `APA` citation export.

![Scholarly Literature Explorer & Preprint Auditor](./assets/screenshots/06-scholarly-literature.png)

### 4.7. Evolutionary Genomics, Metabarcoding Diet & EXIF-Sanitized Media
Comparative autosomal heterozygosity (`Prost et al., 2022`), fecal DNA metabarcoding prey composition (`Khalatbari et al., 2022`), physiological adaptation dossiers, and live Creative Commons imagery from Wikimedia Commons (`Category:Acinonyx_jubatus_venaticus`).

![Genomics, Metabarcoding Diet & Verified Media Gallery](./assets/screenshots/07-genomics-diet-gallery.png)

### 4.8. Offline-First Field PWA Console & Zero-Location Android Suite
Deterministic SHA-256 Service Worker shell diagnostics, one-click field snapshot prefetching across all 9 APIs and 6 reserves for disconnected desert expeditions, and zero-permission Android packaging (`ir.yuzbaan.observatory`).

> **Direct Official Android APK (`v1.0.0`):** [**Download via Cloudflare Edge (4.5 MB)**](https://yuzbaan.pages.dev/downloads/yuzbaan-v1.0.0-android.apk) · [**GitHub Release Mirror**](https://github.com/fazeli1977-dot/yuzbaan/releases/download/v1.0.0/yuzbaan-v1.0.0-android.apk)  
> **Verified SHA-256:** `5cc2db36f0f04639117e92fc5aed1c621c14f6459881920aa8926023991e2606`

![Offline-First PWA Console & Field Prefetcher](./assets/screenshots/08-pwa-offline-console-light.png)

---

## 5. Verified Taxonomic & Conservation Identifiers

| Global Registry | Verified Identifier | Taxonomic / Conservation Scope | Direct Authority Link |
| :--- | :--- | :--- | :--- |
| **GBIF Backbone Taxonomy** | `6164720` | Accepted subspecies key (*Acinonyx jubatus venaticus*) | [gbif.org/species/6164720](https://www.gbif.org/species/6164720) |
| **IUCN Red List (Subspecies)** | `220` (`CR C2a(i); D`) | Critically Endangered subspecies assessment (`T220A13035342`) | [doi.org/10.2305/IUCN.UK.2008.RLTS.T220A13035342.en](https://doi.org/10.2305/IUCN.UK.2008.RLTS.T220A13035342.en) |
| **NCBI Taxonomy** | `2714992` | Genomic taxonomy identifier in GenBank | [ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=2714992](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=2714992) |
| **Wikidata Knowledge Graph** | `Q278912` | Structured entity & protected reserve graph | [wikidata.org/wiki/Q278912](https://www.wikidata.org/wiki/Q278912) |
| **Catalogue of Life (CoL)** | `5FDDK` | ChecklistBank trinomial taxon record | [catalogueoflife.org/data/taxon/5FDDK](https://www.catalogueoflife.org/data/taxon/5FDDK) |
| **iNaturalist Taxon Registry** | `147527` | Subspecies taxon with automatic `CR` coordinate obscuring | [inaturalist.org/taxa/147527](https://www.inaturalist.org/taxa/147527) |

---

## 6. Reference Protected Habitats & Geometric Honesty Matrix

Per Farhadinia et al. (`2017`, `DOI: 10.1007/s10531-017-1298-8`), Wikidata `P625` / `P402` claims, and OpenStreetMap boundary verification:

| Protected Reserve | Province (Iran) | Wikidata QID | WDPA ID | OSM Relation (`GeoJSON`) | Cartographic Rendering Policy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Touran Biosphere Reserve & National Park** | Semnan | `Q559054` | `313260` | `13070548` | Verified OSM polygon + `P625` centroid |
| **Miandasht Wildlife Refuge** | North Khorasan | `Q6827640` | `17126` | `9906699` | Verified OSM polygon + `P625` centroid |
| **Kavir National Park** | Semnan | `Q1518527` | `703` | `11497249` | Verified OSM polygon + `P625` centroid |
| **Naybandan Wildlife Sanctuary** | South Khorasan | `Q20109868` | — | `13034769` | Verified OSM polygon + `P625` centroid |
| **Dar-e Anjir & Neybaz Wildlife Refuge** | Yazd | `Q56361573` | — | *Unmapped in public OSM* | Documented `P625` centroid only (**0 speculative polygons**) |
| **Abbasabad Naein Wildlife Refuge** | Isfahan | `Q56361577` | — | *Unmapped in public OSM* | Documented `P625` centroid only (**0 speculative polygons**) |

---

## 7. Nine Keyless Authoritative Scientific Data Streams

1. **GBIF Occurrence & Species API v1** (`taxonKey=6164720`) — Preserved museum specimens and historical records with mandatory `0.2°` spatial coarsening.
2. **iNaturalist Observations API v1** (`taxon_id=147527`) — Research-grade and community observations with dual upstream + client-side `0.2°` geo-obscuring.
3. **Crossref Works REST API** — Peer-reviewed journal metadata, `DOI` resolution, and citation counts.
4. **Europe PMC RESTful Web Service** — Life-sciences, conservation genetics, and Open Access literature indexing.
5. **OpenAlex Works API** — Scholarly graph synthesis with normalized `DOI` deduplication and explicit preprint classification.
6. **Wikidata Action API (`wbgetentities`)** — Live verification of multilingual taxon labels, `P625` centroids, `WDPA` IDs, and OSM relation links (`P402`).
7. **Wikimedia Commons MediaWiki API** — Curated retrieval from `Category:Acinonyx_jubatus_venaticus` restricted to open licenses (`CC BY`, `CC BY-SA`, `CC0`, `Public Domain`) with author attribution and `EXIF GPS` stripping.
8. **OpenStreetMap Nominatim Lookup API** — Authentic `GeoJSON` reserve boundary polygons for the 4 reserves carrying verified OSM relations.
9. **Open-Meteo Numerical Weather API** — Live atmospheric telemetry across all 6 reference reserve centroids.

---

## 8. Primary Scholarly References

- **Jowkar, H., Hunter, L., Ziaie, H., Marker, L., Breitenmoser-Würsten, C., & Durant, S. (2008).** *Acinonyx jubatus* ssp. *venaticus*. *The IUCN Red List of Threatened Species*. `https://doi.org/10.2305/IUCN.UK.2008.RLTS.T220A13035342.en`
- **Farhadinia, M. S., Hunter, L. T. B., Jourabchian, A., et al. (2017).** The critically endangered Asiatic cheetah *Acinonyx jubatus venaticus* in Iran: a review of recent distribution, and conservation status. *Biodiversity and Conservation*, 26, 1027–1046. `https://doi.org/10.1007/s10531-017-1298-8`
- **Prost, S., Machado, A. P., Zumbroich, J., et al. (2022).** Genomic analyses show extremely perilous conservation status of African and Asiatic cheetahs (*Acinonyx jubatus*). *Molecular Ecology*, 31(16), 4208–4223. `https://doi.org/10.1111/mec.16577`
- **Khalatbari, L., Yusefi, G. H., Martínez-Freiría, F., Jowkar, H., & Brito, J. C. (2022).** Assessing Asiatic cheetah's individual diet using metabarcoding and its implication for conservation. *Scientific Reports*, 12, 10913. `https://doi.org/10.1038/s41598-022-15065-1`
- **Durant, S. M., Mitchell, N., Groom, R., et al. (2017).** The global decline of cheetah *Acinonyx jubatus* and what it means for conservation. *PNAS*, 114(3), 528–533. `https://doi.org/10.1073/pnas.1611122114`
- **Moqanaki, E. M., & Cushman, S. A. (2017).** All roads lead to Iran: Predicting landscape connectivity of the last stronghold for the critically endangered Asiatic cheetah. *Animal Conservation*, 20(1), 29–41. `https://doi.org/10.1111/acv.12281`

---

## 9. Sponsorship, Conservation Grants & Open-Source Backing

**YuzBaan** is maintained as a free, zero-paywall public observatory for conservation researchers, wildlife practitioners, students, and educators. Financial backing directly funds edge infrastructure uptime, continuous API schema verification across all nine scientific registries, verified protected-habitat cartography, and offline field PWA releases.

| Backing Channel | Scope & Mechanism | How to Proceed |
| :--- | :--- | :--- |
| **Institutional Grants & NGOs** | Conservation technology grants, academic fellowships, custom WebGIS/EO research collaborations, and formal invoicing | Email **[alirezafazeli@live.com](mailto:alirezafazeli@live.com?subject=%5BYuzBaan%20Sponsorship%20%2F%20Grant%5D%20Inquiry)** or connect on **[LinkedIn](https://www.linkedin.com/in/alireza-fazeli-sani-a7b41644/)** |
| **Direct Open-Source Backing (`USDC`)** | **`USDC`** (preferred) or `ETH` / `MATIC` on **Base · Arbitrum · Polygon · Ethereum Mainnet** | EVM Wallet (`MetaMask`):<br />`0xf3ddb743b4f1BD8b59Bf5Bf22905555Fe5c4B7C1` |

> **Full Prospectus & Scientific Independence Guarantee:** See [**`SUPPORT.md`**](./SUPPORT.md) for transfer details, sponsor recognition in this repository, and our strict guarantee that YuzBaan's **Six-Clause Zero Mock Charter** and **IUCN SSC `0.2°` Geo-Privacy** remain 100% independent of funding sources.

---

## 10. Designer, Architect & Citation

- **Designer, Software Architect & Creator:** **Alireza Fazeli Sani**
- **Live Production Platform:** [https://yuzbaan.pages.dev/?lang=en](https://yuzbaan.pages.dev/?lang=en)
- **Email:** `alirezafazeli@live.com`
- **GitHub:** [@fazeli1977-dot](https://github.com/fazeli1977-dot)
- **LinkedIn:** [alireza-fazeli-sani-a7b41644](https://www.linkedin.com/in/alireza-fazeli-sani-a7b41644/)
- **Sponsorship & Research Grants:** See [`SUPPORT.md`](./SUPPORT.md) or click the **Sponsor** button at the top of this repository.
- **Scholarly Citation:** Machine-readable Citation File Format (`1.2.0`) metadata is provided in [`CITATION.cff`](./CITATION.cff).
- **Security & Wildlife Geo-Privacy Policy:** See [`SECURITY.md`](./SECURITY.md) — **never** post un-obscured field coordinates, camera-trap locations, or denning sites in public issues or discussions.
- **Showcase Documentation & Media Notice:** Public documentation, architectural schematics, and emblem assets in this showcase repository are provided under [`LICENSE`](./LICENSE); upstream scientific datasets and Creative Commons media retain their respective source attributions and licenses ([`NOTICE.md`](./NOTICE.md) · [`CONTRIBUTING.md`](./CONTRIBUTING.md)).

<details>
<summary><strong>Quick-Copy BibTeX Citation (<code>v1.0.0</code>)</strong></summary>

```bibtex
@software{fazeli_sani_2026_yuzbaan,
  author       = {Fazeli Sani, Alireza},
  title        = {{YuzBaan: Scientific Habitat, Telemetry, Genomics \& Conservation Observatory for the Critically Endangered Asiatic Cheetah (Acinonyx jubatus venaticus)}},
  version      = {1.0.0},
  year         = {2026},
  month        = dec,
  url          = {https://yuzbaan.pages.dev/?lang=en},
  note         = {Public showcase and citation registry: https://github.com/fazeli1977-dot/yuzbaan}
}
```
</details>
