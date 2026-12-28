# Roadmap: evolving `assetpipe` for real datasets and OS-Climate (draft for discussion)

> Draft proposal for discussion with the maintainers — not yet agreed.

This proposal builds directly on the existing SQL-first prototype, its five
"What comes next" items in [`docs/how-it-works.md`](how-it-works.md) (real
vendor/public samples, a third source with grouping, Overture address checks,
initials/abbreviations, and running a `physrisk` hazard calculation), and the
proposed principles in [`docs/tenets.md`](tenets.md). It outlines a practical
path toward a reusable, open-source asset preparation pipeline that fits
alongside `os-climate/hazard` and `os-climate/physrisk`.

## Position in the OS-Climate ecosystem

OS-Climate already has:

- **`os-climate/hazard`**: per-source onboarders (`src/hazard/onboard/<source>.py` + `.md`) that prepare raw public climate data into standardised Zarr stores.
- **`os-climate/physrisk`**: the physical risk engine that consumes standardised OED-shaped asset lists and estimates hazard exposure, damage, and financial loss.

What is missing is the **asset-side equivalent of `hazard`**: a reusable way to onboard, link, deduplicate, and validate messy multi-source asset lists before they enter `physrisk`.

A **sibling repository** (rather than merging into `physrisk` or `hazard`) keeps boundaries clean:

- `physrisk` stays focused on risk modelling without taking on DuckDB, entity-resolution SQL, or OED schema files.
- `hazard` stays focused on raster/array processing.
- `assetpipe` keeps `ods-tools` and `physrisk-lib` as optional check/integration dependencies, avoiding circularity while preserving the SQL-first onboarding style (`sql/onboard/<source>.sql` + `.md`).

## Concrete technical upgrades

The prototype already gets the most important architectural decisions right: zero `spatial`/`h3` extension dependencies, decomposable component scores (`s_name`, `s_dist`, `s_occ`), thresholds kept as data in `sql/00_settings.sql`, and mutually-best fixed-point matching rounds in `sql/31_match_round.sql`. Six focused upgrades take it from a synthetic 2-vendor sample to real multi-source scale:

1. **Grid-cell equi-join blocking** (`sql/20_link.sql`, `sql/30_match_candidates.sql`)
   - *Today:* `BETWEEN ... ± box_dlat / box_dlon` over a cross-join (`FROM records v, records o, settings cfg`). On 486 × 3,033 rows this runs in ~0.2 s, but it scales poorly past tens of thousands of records, evaluates `name_similarity` before filtering `distance_m <= radius_m`, and misses pairs straddling the `±180°` antimeridian.
   - *Upgrade:* assign each record integer Web Mercator grid coordinates `(cell_x, cell_y)` at load time (with modular wrap on `cell_x` for the antimeridian), join on `B.cell_x = A.cell_x + dx AND B.cell_y = A.cell_y + dy` against a 9-row offset table, and filter `distance_m <= radius_m` *before* computing string similarity. For very dense urban cells, cap per-cell counts and run overflow cells at a finer zoom.

2. **Probabilistic scoring & SQL portability** (`sql/00_settings.sql`, `sql/01_macros.sql`)
   - *Today:* fixed hand-chosen weights (`0.5 / 0.3 / 0.2`) and thresholds (`0.80 / 0.55`), with `OccupancyCode = 1000` assigned an arbitrary `0.5`. Abbreviations/initials (`"EPB"` vs `"Euro Piping"`) cause most non-gross-error misses, and short subset names score `1.0` (`"Shell"` vs `"Shell Pernis Refinery"`).
   - *Upgrade:* keep evaluation in SQL, but replace hand-tuned linear weights with **Fellegi–Sunter log-odds comparison levels** (`exact / high / medium / disagree / missing`) stored in a table (calibrated offline using EM on an open benchmark; missing values contribute neutral log-odds `0`). Add an abbreviation/initials signal alongside edit distance, and clamp the `asin(sqrt(...))` input in `haversine_m` to `<= 1.0`.
   - *Portability note:* if teams plan to adapt these SQL patterns to Snowflake, Postgres, or BigQuery, document and isolate DuckDB-specific syntax currently in use: `CREATE MACRO` with embedded CTEs and `list_filter` lambdas (`sql/01_macros.sql`), `UNION ALL BY NAME` (`sql/10_records.sql`), `QUALIFY` (`sql/20_link.sql`), `UPDATE ... FROM` (`sql/20_link.sql`), `arg_min(...) FILTER (...)` (`sql/40_curate.sql`), and `UNPIVOT ... COLUMNS(* EXCLUDE ...)` (`sql/51_validate.sql`).

3. **Three-or-more source clustering & persistent decisions** (`sql/31_match_round.sql`, `sql/40_curate.sql`)
   - *Today:* `31_match_round.sql` keys its `NOT EXISTS` guard on `(port_a, port_b, loc_a)` and `40_curate.sql` stops on `curate_errors` if a record matches in more than one pair. There is also no table for human accept/reject choices across reruns.
   - *Upgrade:* move to iterative SQL **`CENTER` / `MERGE-CENTER`** graph clustering (see `docs/bibliography.md`, Hassanzadeh et al. 2009), avoiding transitive chaining from naive connected components while enforcing two constraints: conflicting linked GERS IDs send pairs to review, and two records from the same authoritative register cannot silently merge. Add a persistent `decisions(port_a, loc_a, port_b, loc_b, decision, reviewer, decided_at)` table applied before automated matching.

4. **Clean OED output + address checks + companion sidecar + richer `physrisk` hand-off** (`sql/50_oed.sql`, `sql/60_physrisk.sql`)
   - *Today:* `LocUserDef1`–`5` are all occupied by internal metadata (`gers_id`, full name, provenance, match score, flags), leaving no slots for a user's own OED fields. `sql/60_physrisk.sql` emits only `{id, latitude, longitude, occupancy_code}`, and vendor coordinates are not yet checked against Overture addresses.
   - *Upgrade:* keep the OED 4.0.0 CSV clean (only `LocName` truncation recovery if needed), add the planned check of vendor coordinates against Overture addresses/buildings to populate OED `GeocodeQuality` and `AddressMatch`, and place persistent IDs (`gers_id`, `lei`, `permid`), ownership/parent info, provenance, match probability, and quality flags in a **companion provenance/enrichment table**. Extend the `physrisk` hand-off view with optional `location` (continent from `CountryCode` so regional vulnerability curves apply), `wkt` footprints, `capacity` (MW), `number_of_storeys`, and `financial` fields when present.

5. **Hazard-aware review prioritization** (optional `physrisk` step)
   - *Today:* `position_disagree` flags pairs solely on geometric distance (`> 100 m`).
   - *Upgrade:* add an optional post-curation check that evaluates both endpoints of flagged `review` and `position_disagree` pairs against `physrisk` hazard data (e.g., river flood depth). On acute thresholded hazards such as flooding, a 250 m shift across a floodplain matters far more than a 2 km shift on dry ground (see `docs/bibliography.md`, ILN 2026). Ranking the review queue by hazard delta turns large queues into manageable analyst workloads.

6. **CSV config, SQL templating (`dbt`), storage paths & OS-Climate readiness** (`src/assetpipe/pipeline.py`, repo tooling)
   - Parameterize input/output paths to accept **user-supplied local directories or object storage (e.g., a team's own S3 bucket)**—keeping the tiny open sample saved in-repo for instant offline demo, without growing repo data size or expecting a central OS-Climate-hosted S3 bucket for bulk asset data.
   - Drive source registration and settings from plain **CSV** configuration files (`sources.csv`, `settings.csv`, `occupancy_map.csv`), replacing `os.chdir(root)`, hardcoded SQL paths, and 5-file edits to add a source.
   - **Evaluate `dbt` for SQL templates, seeds, and tests:** OS-Climate Data Commons pipelines already use `dbt` across Trino/Iceberg (`os-climate/os_c_data_commons`, `os-climate/datamesh`, `os-climate/itr-data-pipeline`, `os-climate/wri-gppd-ingestion-pipeline`). Adopting `dbt` (with DuckDB locally and Snowflake/Trino/Postgres adapters elsewhere) aligns naturally with CSV seeds, schema tests, and multi-engine SQL templating. *Caveat:* the iterative matching round (`sql/31_match_round.sql`) still needs a small macro/hook or thin Python loop outside standard DAG-only `dbt` models.
   - Package `sql/` and `data/oed/` via `importlib.resources` so the library works when installed outside a git checkout, widen `requires-python` to `>=3.10`, and add standard repo hygiene: `.github/workflows/` (pytest, ruff, mypy), `.pre-commit-config.yaml` (SPDX headers, large-file check), `CONTRIBUTING.md`, `OWNERS`, and DCO commit sign-offs (`Signed-off-by:`).

## Phased delivery plan

| Phase | Goal | Key deliverables | Verification |
|---|---|---|---|
| **1. Real open sample & CSV/storage config** | Replace or complement synthetic vendors with a small, licence-clean real sample and user-supplied storage paths | Tiny saved sample kept in-repo for instant demo; optional `prepare` / user-supplied local or S3 input/output paths; Wave 1 industrial sample (Oxford GeoAsset + E-PRTR + WRI GPPD + Climate TRACE + Overture + GLEIF, see `docs/data-sources.md`); CSV-driven source registration & settings; `importlib.resources` | Offline sample (<500 rows) runs in <1 s; Oasis validator passes; `physrisk` builds all curated assets |
| **2. Scale-safe SQL core** | Make blocking, scoring, and clustering ready for 3+ sources and real volumes | Integer grid-cell 9-offset blocking; Fellegi–Sunter log-odds table (offline EM calibration, SQL evaluation); `CENTER`/`MERGE-CENTER` 3+ source clustering; persistent `decisions` table; SQL portability notes | Benchmark on full EU / US open dataset (50k–1M+ rows); zero antimeridian misses; precision/recall vs hand-audited pairs |
| **3. Clean OED & `physrisk` integration** | Connect curated assets directly to hazard exposure and loss | Companion ID/provenance table freeing `LocUserDef1`–`5`; enriched `physrisk_assets` (`location`, `wkt`, `capacity`, `financial`); optional hazard-delta check for `position_disagree` / `review` pairs | End-to-end run against public OS-Climate ASDI river flood / wind Zarrs; ranked review queue output |
| **4. OS-Climate / FINOS alignment** | Prepare for community contribution | Align with `os-climate/physrisk` maintainers on `physrisk_assets` fields and whether OED `OccupancyCode` → asset-class/curve mapping can be published as a shared static table; CI, `pre-commit`, DCO, docs | Green GitHub Actions + agreed sibling-repo structure |

## Questions to agree with `os-climate/physrisk` maintainers

1. **Richer `physrisk` asset hand-off:** confirm the preferred optional fields from `assetpipe` (`location`, `wkt`, `number_of_storeys`, `capacity`, `financial` TIV/currency) so downstream users get regional and footprint-aware vulnerability curves out of the box.
2. **Shared OED occupancy mapping table:** `physrisk` currently defines `OED OccupancyCode → (asset_class, type, default_buffer)` in Python (`asset_factory.py`). Publishing that mapping as a versioned static CSV/table alongside `vulnerability_config.csv` would let SQL pipelines and external validators consume a single source of truth.
