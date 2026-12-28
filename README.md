# assetpipe

An asset pipeline written in DuckDB SQL. It takes company asset lists from
several sources, puts each into the [Open Exposure Data](https://github.com/OasisLMF/ODS_OpenExposureData)
(OED) layout, works out which records are the same asset, and writes one
curated OED file that [physrisk](https://github.com/os-climate/physrisk) can
read.

> The two vendor files are generated, with errors we chose. Results on them show the method works; they do not predict accuracy on real vendor files.

## What it does

| Step | Question | SQL |
|---|---|---|
| Onboard | What does each source look like in OED fields? | `sql/onboard/<source>.sql`, one per source |
| Link | Which [Overture Maps](https://overturemaps.org) place is this record? That gives it a GERS ID. | `sql/20_link.sql` |
| Match | Which records in two vendor files are the same asset? | `sql/30_*.sql` |
| Curate | What is the one merged list, and where do the sources disagree? | `sql/40_curate.sql` |
| Write | Is the result valid OED 4.0.0? | `sql/50_oed.sql`, `sql/51_validate.sql` |
| Hand off | What does physrisk need? | `sql/60_physrisk.sql` |

All of the logic is SQL. Python only runs the files in order
(`src/assetpipe/pipeline.py`, about 90 lines) and writes the results out.
Every threshold is in one table, `sql/00_settings.sql`.

## Quick start

Requires [uv](https://docs.astral.sh/uv/). The sample data is in the repo and
nothing is downloaded.

```
uv sync
uv run assetpipe run
```

This prints the report and writes to `data/out/`:

| File | Contents |
|---|---|
| `oed/curated_location.csv` | the merged asset list, as an OED location file |
| `oed/<source>_location.csv` | each source by itself, as an OED location file |
| `links.csv` | each vendor record's Overture link, with the score and its three parts |
| `pairs.csv` | matched and review pairs, with the score and its three parts |
| `quality.csv` | one row per asset per thing worth a look |
| `physrisk_assets.json` | the asset list in physrisk's input form |
| `report.md` | the summary below |
| `assets.duckdb` | every table, to open and query yourself |

To check the output with other people's software:

```
uv sync --group check        # installs the Oasis validator and physrisk
uv run assetpipe check
```

## Results on the sample

Two generated vendor files of 241 and 245 records, built from 300 assets in
the Port of Rotterdam, scored against their answer key:

| | Result |
|---|---|
| Links to an Overture place carrying the correct GERS ID | 405 of 405 |
| Matched pairs that are truly the same asset (precision) | 167 of 167 |
| Truly-same pairs found (recall) | 167 of 200 (84%) |
| The same, leaving out planted kilometre-scale coordinate errors | 167 of 183 (91%) |
| Pairs handed to a person | 9, of which 2 are truly the same asset |
| Curated assets | 319: 167 merged from both vendors, 152 from one only |
| Problems found by the Oasis validator (ods-tools 5.0.11) | none, in all four files |
| Assets physrisk 1.11.3 built from the hand-off file | 319 of 319 |

Read these as "the machinery works", not as expected accuracy:

- The sample's errors are our guesses at what vendors get wrong.
- The sample assets were drawn from Overture in the first place, and none
  shares a name with a neighbour, so they are easier to link than real assets.
- The 33 missed pairs are of two kinds: one vendor gives only initials
  ("EPB" for "Euro Piping"), or a planted coordinate error puts the two
  records more than 1 km apart.
- physrisk building the assets shows it accepts the file. No hazard or loss
  calculation has been run.

## Where the data did not fit OED

- **`LocName` holds 20 characters.** Company names are longer. The name is
  cut for `LocName` and kept whole in `LocUserDef2`.
- **`BuildingID` holds 20 characters and a GERS ID is 36.** The GERS ID goes
  in `LocUserDef1`.
- **OED has no field for "which source records were merged".** For curated
  rows this is in `LocUserDef3`, how they were matched in `LocUserDef4`, and
  the data-quality flags in `LocUserDef5`.
- **Occupancy codes are coarse for industry.** Each source's own type word is
  kept in `OrgOccupancyCode` and translated by `data/mappings/occupancy_map.csv`.
  The translations are judgement, and "industrial services" has no close OED
  code (it is mapped to 1100, general commercial).

## Limits

- It merges two vendor sources. Three or more needs a grouping step that is
  not written; the run stops with a message if it would be needed.
- The name comparison does not recognise initials or abbreviations.
- Merged rows take name, address and coordinates from the higher-priority
  source. Nothing is averaged or corrected; disagreements are flagged.
- Only Overture places are used, not building outlines or addresses, so a
  vendor's coordinates are not checked against its address.
- All thresholds are starting values chosen by judgement.
- It has been run on hundreds of records, not millions.

## Adding a source

1. Put the file in `data/sources/`.
2. Write `sql/onboard/<source>.sql` that selects its columns under OED field
   names, and a short `<source>.md` beside it. Copy `vendor_a`.
3. Add its type words to `data/mappings/occupancy_map.csv`.
4. Add a line to the `sources` table in `sql/02_reference_tables.sql`, a line
   to `sql/10_records.sql`, and the file name to `STEPS` in `pipeline.py`.

## More

- [`docs/how-it-works.md`](docs/how-it-works.md): each step, what can go
  wrong, and which setting controls it
- [`docs/tenets.md`](docs/tenets.md): proposed design tenets (draft for
  discussion)
- [`docs/roadmap.md`](docs/roadmap.md): draft proposal for SQL upgrades,
  CSV/`dbt` alignment, and OS-Climate fit (for discussion)
- [`docs/data-sources.md`](docs/data-sources.md): draft open data source
  roadmap, starting with Oxford SFI / GeoAsset (for discussion)
- [`docs/bibliography.md`](docs/bibliography.md): draft prioritised reading
  list with practical summaries ([`references.bib`](docs/references.bib))
- [`NOTICE-DATA.md`](NOTICE-DATA.md): where the data comes from and its terms
- Tests: `uv run pytest`

## Licence

Code: Apache-2.0. Data: see [`NOTICE-DATA.md`](NOTICE-DATA.md).
