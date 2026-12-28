# Proposed design tenets (draft for discussion)

> Draft proposal for discussion with the maintainers — not yet agreed.

These tenets suggest principles for how `assetpipe` can evolve as new sources,
matching recipes, and checks are added. They are intended to hold whether the
pipeline runs locally on open datasets or is adapted inside a firm's own data
platform.

1. **Share pipelines and configuration, not data.**
   The repository holds SQL, thin orchestration, schemas, and metadata
   definitions—not commercial or bulk asset files. Source onboarding,
   taxonomy mappings, weights, and thresholds are managed as versioned
   configuration under standard Git SDLC (code review, automated tests, and
   tagged releases). A tiny, open sample stays saved in the repository so
   anyone can run and demo immediately with zero downloads, but data size in
   the repo does not grow beyond that. For larger datasets, the pipeline
   reads from and writes to user-supplied local paths or object storage (such
   as a team's own S3 bucket), with no expectation of a central
   OS-Climate-hosted S3 bucket for bulk asset data.

2. **Build on open, interoperable data standards.**
   Standardise inputs and outputs around open tabular and identifier
   standards rather than bespoke schemas: **OED** (Open Exposure Data) for
   asset exposure, **Overture GERS** for persistent spatial place/building
   references, and **GLEIF LEI** for legal entities. Where a standard lacks a
   field (such as internal match lineage or corporate ownership), keep it in
   a clean companion table rather than overloading user-defined OED slots.

3. **Preserve source lineage and licences end to end.**
   Every onboarded source records its licence, attribution, version/release,
   and redistribution constraints as metadata. Curated assets preserve
   lineage back to every contributing source record so teams can safely
   combine open and licensed/closed datasets, audit attribution obligations,
   and enforce licence boundaries (for example, keeping share-alike sources
   strictly opt-in and never bundled).

4. **Write portable SQL and thin Python, tested on DuckDB.**
   The database executes the data transformations, blocking, scoring, and
   validation; Python only orchestrates steps and I/O. DuckDB is the local
   reference engine for fast, zero-infrastructure testing, while SQL patterns
   stay as portable as practical (avoiding heavy spatial extensions where
   standard SQL suffices, and clearly isolating any dialect-specific syntax)
   so teams can adapt recipes into Snowflake, Postgres, Trino, BigQuery, or
   Spark. As the pipeline grows, a SQL templating and testing framework such
   as **dbt** (already used in OS-Climate Data Commons pipelines) is worth
   evaluating for portability, seeds, and automated SQL tests.

5. **Design for benchmarking matching recipes on hard cases.**
   Matching algorithms, blocking keys, and clustering rules are pluggable
   configurations evaluated against shared, versioned benchmark suites and
   real-world edge cases (abbreviations/initials, multi-km coordinate drift,
   unit-vs-site splits, dense industrial clusters, missing occupancies).
   Every score is decomposed into inspectable parts so teams can compare
   precision, recall, clustering purity, and runtime objectively rather than
   tuning blind.

6. **Preserve disagreement; never silently overwrite or average.**
   Raw onboarded records remain intact. Curation selects lead values by
   explicit source priority without averaging coordinates or fabricating
   missing attributes. Borderline pairs are sent to review rather than
   auto-merged, disagreements are emitted as structured quality flags, and
   human accept/reject decisions are stored as auditable rows that persist
   across reruns.

7. **Indexes find candidates; exact geometry and evidence decide.**
   Grid cells and reference IDs exist to narrow candidate pairs cheaply at
   scale—never to decide identity or risk on their own. Exact coordinates
   (or polygon footprints) and multi-attribute evidence decide matches, and
   missing/unknown values remain explicitly unknown rather than silently
   becoming zero or a default score.

8. **Treat parameters, weights, and mappings as data in CSV configuration.**
   Store thresholds, probabilistic match weights, source priorities, and
   taxonomy translations in plain **CSV** configuration files (e.g.,
   `settings.csv`, `sources.csv`, `occupancy_map.csv`—native to SQL
   `read_csv` and `dbt seed`, matching the existing `sql/00_settings.sql`
   table mindset) so choices are explicitly tracked in the repository yet
   easy to inspect, override, and compare across runs at runtime without
   editing query logic.

9. **Keep downstream risk engines and validators optional.**
   Core onboarding, matching, and OED validation run with minimal
   dependencies. External tools—such as Oasis `ods-tools`,
   `os-climate/physrisk`, or proprietary checks—are wired as optional
   verification or hand-off layers, avoiding tight runtime coupling while
   proving end-to-end compatibility.

10. **Prioritise human review by downstream risk materiality.**
    Not every location discrepancy matters equally: a 250 m shift across a
    floodplain changes risk far more than a 2 km shift on dry land. Where
    hazard data is available, review queues should rank asset disagreements
    by material hazard or loss delta rather than geometric distance alone.
