# Open data source roadmap (draft for discussion)

> Draft proposal for discussion with the maintainers — not yet agreed.

Real-world open datasets for testing, benchmarking, and demonstrating `assetpipe` end-to-end without proprietary vendor data.

The sequence starts with **Oxford SFI / GeoAsset** datasets (strong industrial coverage, ownership metadata, and academic lineage), pairs them immediately with overlapping open public registers for real conflation tests, and expands into a broader longer-term catalog.

## Licensing policy for an Apache-2.0 repository

- **Bundled small CI fixtures (<500 rows):** only permissive or attribution-compatible sources — **CC BY 4.0**, **CC0**, **Public Domain**, **CDLA-Permissive-2.0**, **Apache-2.0**, or **OGL v3.0** — with full attribution in `NOTICE-DATA.md`.
- **Large regional/global benchmarks:** fetched on demand by a `prepare` step (never committed to git).
- **Share-alike sources (ODbL, CC BY-SA):** strictly **opt-in runtime `prepare` only**, never bundled in the repository or committed outputs.

---

## Wave 1 — Oxford SFI / GeoAsset-anchored industrial benchmark (start here)

This wave replaces the synthetic Rotterdam CSVs with real industrial assets, real coordinate drift, real abbreviation/name differences, and real corporate ownership trees.

| Source | Role | Sector / coverage | Licence | Key fields for `assetpipe` |
|---|---|---|---|---|
| **Oxford SFI GeoAsset — Cement** (Tkachenko et al. 2023, Dryad `10.5061/dryad.6t1g1jx4f`) | Asset source | Global integrated & grinding cement plants + upstream suppliers | CC BY 4.0 | Coordinates, plant/kiln type, capacity, start year, **PermID, LEI, immediate owner & ultimate parent** |
| **Oxford SFI GeoAsset — Iron & Steel** (McCarten et al., SFI / CGFI) | Asset source | Global primary & secondary steel plants | CC BY 4.0 | Coordinates, process type (integrated / EAF), capacity, parent/ownership shares |
| **Oxford SFI GeoAsset — Petrochemicals** (McCarten et al., SFI / CGFI) | Asset source | Global ethylene crackers & key petrochemical facilities | CC BY 4.0 | Coordinates, status, capacity, operator/parent shares |
| **Global Solar PV Inventory** (Kruitwagen et al. 2021, Zenodo `10.5281/zenodo.5005868`) | Asset source (footprint test) | Global non-residential solar PV (`>10 kW` to `>5 MW`) | Verify exact Zenodo licence before bundling | **Polygon footprints (`wkt`)**, installation date, capacity bin — exercises `physrisk` polygon inputs |
| **EEA European Industrial Emissions Portal / E-PRTR** | Overlapping register | ~60k+ EU industrial sites (strong Rotterdam/Benelux slice) | CC BY 4.0 | Facility name, parent company, street address, postcode, city, lat/lon, activity code → OED `1150`, `2000–2651` |
| **WRI Global Power Plant Database (GPPD v1.3.0)** | Overlapping register | ~35k global power plants | CC BY 4.0 | Name, fuel → OED `2500–2543`, capacity (MW), owner, lat/lon *(note: OS-Climate already maintains `os-climate/wri-gppd-ingestion-pipeline` with `dbt/wri_gppd_transform`)* |
| **Global Energy Monitor (GEM)** (Power / Steel / Cement Trackers) | Overlapping register | Global unit- and plant-level industrial & power trackers | CC BY 4.0 | Unit-vs-plant granularity, updated parent/owner, capacity, real 100 m–2 km coordinate offsets |
| **Climate TRACE** | Overlapping register | Global emitting assets (refineries, steel, cement, chemicals, power, ports) | CC BY 4.0 | Lat/lon, sector, estimated emissions, ownership where available |
| **Overture Maps — Places (+ Buildings)** | Spatial reference | Global | CDLA-Permissive-2.0 / Apache-2.0 / CC0 (places) | **GERS ID**, place name, category; Buildings add `wkt` footprints & height/storeys for `physrisk` |
| **GLEIF LEI** (Level 1 & Level 2) | Entity reference | Global legal entities & parent-child relationships | CC0 | **LEI (ISO 17442)**, legal name, entity legal form (ISO 20275), direct/ultimate parent links |

### Why start with Wave 1

- **Direct swap for the Rotterdam sample:** a small Benelux/Netherlands slice of **EEA E-PRTR + GeoAsset (Cement/Steel/Petrochemicals) + WRI GPPD + Climate TRACE + Overture Places + GLEIF** keeps the sample compact while exposing real abbreviations, unit-vs-site splits (motivating 3+ source clustering), and coordinate drift.
- **Clean `physrisk` showcase:** power plants (`WRI GPPD` + `GEM`) map cleanly onto `physrisk`'s `PowerGeneratingAsset` / `ThermalPowerGeneratingAsset` classes (`OED 2500–2543`) with `capacity` (MW).
- **Stronger industry relevance:** linking GeoAsset's **PermID/LEI + parent ownership** with GLEIF exposes the exact corporate-hierarchy gap that OED alone cannot carry.

---

## Wave 2 — Longer-term open dataset catalog

Add these once Wave 1's `prepare` pattern, grid blocking, and 3+ source clustering are in place.

| Source | Region | Type / purpose | Licence | Notes |
|---|---|---|---|---|
| **EU ETS Union Registry (EUTL)** | EU | Stationary emitting installations | CC BY 4.0 | Heavy overlap with E-PRTR; great stress test for permit-vs-site splits and legal-entity name mismatches |
| **JRC-PPDB-OPEN** | Europe | Open European power plant database | CC BY 4.0 | Third independent register to triangulate GPPD and GEM in Europe |
| **UK REPD & DUKES** | UK | Renewable & conventional power plants | OGL v3.0 | Strong national authority register with planning/status fields |
| **US EPA FRS (Facility Registry Service)** | US | Master regulated facility registry | Public Domain | Scales to **1M+ real sites** — primary scale/blocking benchmark |
| **US EPA GHGRP** | US | ~8k+ large industrial GHG emitters | Public Domain | Rich overlap with FRS, EIA-860, and GeoAsset |
| **US EIA-860 / EPA eGRID** | US | Authoritative US generator & plant records | Public Domain | Unit-level capacity, fuel, operator, coordinates |
| **HIFLD Open** | US | Critical infrastructure (refineries, terminals, substations, hospitals) | Public Domain | Diverse non-power OED occupancy codes; good companion to US Overture Buildings (`wkt` + storeys for Hazus curves) |
| **Oxford SFI GeoAsset — other sectors** (pulp & paper, beef/abattoirs, agriculture) | Global / UK | Additional sector inventories as published | CC BY 4.0 (verify per release) | Extends sector coverage beyond heavy industry and power |
| **OpenStreetMap** | Global | Power, industrial, warehouse, substation features | **ODbL** (share-alike) | **Opt-in runtime `prepare` only — never bundle in repo** |
| **Open Supply Hub** | Global | ~350k+ apparel & industrial facilities | **CC BY-SA** (verify terms) | **Opt-in runtime `prepare` only — never bundle in repo** |

---

## Recommended two-tier test & example layout

1. **Tiny saved sample in-repo (`data/sample/`, <500 rows, <1 s):**
   - Keeps the zero-download demo experience working offline. Can stay on the existing synthetic sample or be paired with a small, hand-audited Netherlands/Rotterdam slice drawn from **Wave 1** permissive/CC-BY-4.0/CC0 sources (`EEA E-PRTR`, `WRI GPPD`, `GeoAsset` where present, `Climate TRACE`, `Overture Places`, and matching `GLEIF` records).
   - Repository data size does **not** grow beyond this tiny sample.
2. **Larger runs via user-supplied paths or S3 (no central OS-Climate-hosted S3 bucket expected):**
   - Teams point the pipeline at their own local directory or private S3 bucket (optionally populated via helper `prepare` scripts) for regional/global scale testing:
     - `eu-industrial`: full `EEA E-PRTR` + `EU ETS` + `GeoAsset Cement/Steel/Petrochemicals` + `GEM` + `GPPD` + `Overture` + `GLEIF` (~50k–100k+ assets).
     - `us-scale`: `EPA FRS` + `GHGRP` + `EIA-860` + `HIFLD` + `Overture Places/Buildings` (1M+ assets for blocking and clustering benchmarks).
   - Optional `physrisk` demo script running curated outputs against OS-Climate's public ASDI hazard bucket (`riverine` flood / `wind`) to illustrate end-to-end physical risk calculation and hazard-delta review ranking.
