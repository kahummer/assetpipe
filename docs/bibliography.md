# Reading list & bibliography (draft for discussion)

> Draft proposal for discussion with the maintainers — not yet agreed.

A prioritised guide to the research behind `assetpipe`'s matching, blocking, clustering, geocoding, open-data, and physical climate risk design. Machine-readable citations are in [`references.bib`](references.bib). PDFs are intentionally not stored in this repository.

---

## Priority 1 — Core SQL matching, blocking & multi-source clustering

Read these first when extending `sql/20_link.sql`, `sql/30_match_candidates.sql`, `sql/31_match_round.sql`, and `sql/40_curate.sql`.

1. **Linacre, Lindsay, Manassis, Slade & Hepworth (2022) — *Splink: Free software for probabilistic record linkage at scale***, *International Journal of Population Data Science* 7(3):23 (`doi:10.23889/ijpds.v7i3.1794`).
   - *Summary:* Presents an open-source implementation of Fellegi–Sunter probabilistic record linkage with unsupervised EM estimation, term-frequency adjustments, and blocking compiled straight into portable SQL across DuckDB, Spark, Athena, and Postgres. Demonstrates that scalable probabilistic linkage can run inside analytical database engines rather than custom row-by-row Python loops.
   - *How it applies to `assetpipe`:* The architectural blueprint for replacing hand-tuned `0.5 / 0.3 / 0.2` weights in `sql/00_settings.sql` with SQL-evaluated Fellegi–Sunter log-odds tables calibrated offline.

2. **Enamorado, Fifield & Imai (2019) — *Using a Probabilistic Model to Assist Merging of Large-Scale Administrative Records***, *American Political Science Review* 113(2):353–371 (`doi:10.1017/S0003055418000783`, `fastLink`).
   - *Summary:* Develops a scalable EM estimator for canonical Fellegi–Sunter record linkage capable of merging millions of records while explicitly modelling missing values, measurement error, and auxiliary information. Automatically estimates false discovery rate (FDR) and false negative rate (FNR), and notes that EM degrades when dataset overlap is small unless blocking is strong—and that uncertain matches can be carried forward as probabilities rather than forced hard merges.
   - *How it applies to `assetpipe`:* Justifies giving missing attributes (such as `OccupancyCode = 1000` or missing GERS) neutral probabilistic weight instead of arbitrary constants, and carrying borderline pairs as `review` rows with calibrated confidence.

3. **Hassanzadeh, Chiang, Lee & Miller (2009) — *Framework for Evaluating Clustering Algorithms in Duplicate Detection***, *PVLDB* 2(1):1282–1293 (`Stringer`).
   - *Summary:* Benchmarks 12 unconstrained graph-clustering algorithms over approximate-join similarity graphs, including transitive partitioning (connected components), `CENTER`, `MERGE-CENTER`, `Star`, `Correlation Clustering`, `Markov Clustering (MCL)`, and `Ricochet`. Shows empirically that naive connected components collapses under low/noisy thresholds due to transitive chaining (`F1 = 0.177` at `θ = 0.2` vs `0.897` at `θ = 0.6`), while single-pass `CENTER` and `MERGE-CENTER` remain accurate (`F1 ≈ 0.89–0.94`) and scalable across both uniform and Zipfian cluster distributions.
   - *How it applies to `assetpipe`:* Directly guides the move from 2-source matching (`sql/31_match_round.sql` + `curate_errors`) to 3+ sources using SQL-iterative `CENTER` / `MERGE-CENTER` clustering without accidental chain merges.

4. **Papadakis, Skoutas, Thanos & Palpanas (2020) — *Blocking and Filtering Techniques for Entity Resolution: A Survey***, *ACM Computing Surveys* 53(2), Art. 31 (`doi:10.1145/3377455`).
   - *Summary:* Comprehensive taxonomy of candidate-generation techniques (schema-based and schema-agnostic blocking, token blocking, sorted neighbourhood, Q-grams, LSH, meta-blocking, and similarity-join filtering) designed to avoid `O(N²)` pairwise comparisons. Details trade-offs between pair completeness (recall), reduction ratio, and memory/I/O cost.
   - *How it applies to `assetpipe`:* Frames replacing the `BETWEEN` cross-join in `sql/20_link.sql` and `sql/30_match_candidates.sql` with discrete integer grid-cell equi-joins (plus optional token/name fallback for gross coordinate errors).

5. **McKenzie, Janowicz & Adams (2014) — *A weighted multi-attribute method for matching user-generated Points of Interest***, *Cartography and Geographic Information Science* 41(2):125–137 (`doi:10.1080/15230406.2014.880327`).
   - *Summary:* Formalises POI conflation as a strict two-step workflow—*matching* (identity resolution) followed by *merging/conflation* (resolving conflicting attributes). Evaluates name (Levenshtein, Double Metaphone), spatial distance, category, and descriptive text individually, via manual weights, and via binomial logit regression (~97% Foursquare–Yelp accuracy), showing that name carries substantially more discriminative weight than distance alone.
   - *How it applies to `assetpipe`:* Validates keeping `pairs` separate from `curated`, justifies strong weight on normalised name plus phonetic/abbreviation signals, and reinforces learning weights from labelled pairs rather than guessing.

6. **Fellegi & Sunter (1969) — *A Theory for Record Linkage***, *JASA* 64(328):1183–1210; and **Winkler (1990) — *String Comparator Metrics and Enhanced Decision Rules in the Fellegi–Sunter Model of Record Linkage***, *ASA Survey Research Methods*, pp. 354–359.
   - *Summary:* Foundational Bayesian log-odds formulation (`m` and `u` agreement probabilities) and the Jaro–Winkler string comparator designed for short names and prefix matches.
   - *How it applies to `assetpipe`:* Theoretical basis for all SQL probabilistic scoring and an option alongside `levenshtein` for company/site names.

---

## Priority 2 — Physical climate risk dispersion & why asset accuracy matters

Read these to frame *why* asset reconciliation and hazard-aware review matter to financial users and `os-climate/physrisk`.

7. **Steinberg / Investor Leadership Network (ILN, June 2026) — *Why Vendors Disagree: A Practical Guide to Evaluating Physical Climate Risk Data Vendors***.
   - *Summary:* Evaluates 7 commercial physical climate risk vendors on dummy real estate, infrastructure (11 sites along the A4 toll road near Paris), and equities (5 listed companies) portfolios across 8 methodological areas and 3 quality dimensions (*rigor, completeness, transparency*). Finds that no two vendors agreed on the top-2 hazards for the real estate assets; flood exposure agreement on 10 of 11 Paris A4 sites was statistically indistinguishable from a coin flip; and equity risk dispersion was heavily driven by differences in vendor facility counts and unvalidated third-party location feeds.
   - *How it applies to `assetpipe`:* Strongest practical justification for multi-source asset reconciliation, coordinate validation, preserving full asset precision (avoiding premature rounding/coarsening), and prioritising human review on threshold-sensitive hazards like flooding.

8. **Bressan, Đuranović, Monasterolo & Battiston (2024) — *Asset-level assessment of climate physical risk matters for adaptation finance***, *Nature Communications* 15:5371 (`doi:10.1038/s41467-024-48820-1`, CC BY 4.0).
   - *Summary:* Models acute (hurricanes) and chronic climate hazards on geolocalised productive assets in Mexico across IPCC scenarios and translates asset shocks into investor equity/debt losses. Shows that approximating operating plants with corporate headquarters underestimates portfolio Value at Risk (VaR) by **58–70.8% (up to 70%)**—and **67.4–92.3%** for tail acute RP250 alone—while ignoring acute tail risks underestimates losses by up to **82%**.
   - *How it applies to `assetpipe`:* Quantifies why resolving individual operating facilities (not just HQ addresses) is essential for credible physical risk analytics.

9. **NGFS (July 2022) — *Final report on bridging data gaps***; and **NGFS Expert Network on Data (September 2025) — *Leveraging physical climate risk data***.
   - *Summary:* The 2022 report maps 1,262 raw climate data items across financial use cases (514 lacking linked open sources), highlighting missing plant/entity-level identifiers, company-vs-asset comparability problems, and fragmented taxonomies. The 2025 information note updates the focus on forward-looking physical risk data, granularity-vs-coverage trade-offs, and practical tooling for central banks and supervisors.
   - *How it applies to `assetpipe`:* Motivates anchoring interoperability on open, persistent identifiers (**GLEIF LEI + Overture GERS + OED occupancy codes**).

---

## Priority 3 — Spatial finance & open asset-level inventories

Read these when onboarding Wave 1 datasets (`docs/data-sources.md`) and designing the companion enrichment schema.

10. **Tkachenko, Tang, McCarten, Reece et al. (2023) — *Global database of cement production assets and upstream suppliers***, *Scientific Data* 10:696 (`doi:10.1038/s41597-023-02599-w`, CC BY 4.0; Dryad `10.5061/dryad.6t1g1jx4f`).
    - *Summary:* Describes Oxford SFI's open global cement asset and upstream-supplier database, combining web scraping, LLM entity extraction, Sentinel-2 computer-vision localisation (with off-centre random tile chipping to avoid deployment recall drops), authoritative financial identifiers (PermID, LEI, ticker/exchange for immediate owner and ultimate parent), and expert validation.
    - *How it applies to `assetpipe`:* Immediate Wave 1 test source and template for the corporate/financial metadata (owner, parent, LEI, PermID, capacity, start year, upstream supplier coordinates) that OED alone cannot hold.

11. **Kruitwagen, Story, Friedrich, Byers, Skillman & Hepburn (2021) — *A global inventory of photovoltaic solar energy generating units***, *Nature* 598:604–610 (`doi:10.1038/s41586-021-03957-7`; Zenodo `10.5281/zenodo.5005868`).
    - *Summary:* Builds a global satellite-derived inventory of non-residential solar PV (`>10 kW` to `>5 MW`) using Sentinel-2 and SPOT-6/7 imagery (98.6% precision, 90% recall, 90% IoU above 10,000 m²). Documents geographic gaps in existing inventories (GPPD, WEPP, proprietary datasets) and demonstrates the value of full polygon footprints over centroids for land-cover and siting analysis.
    - *How it applies to `assetpipe`:* Motivates carrying optional `wkt` footprints through to `physrisk` and illustrates why single-source coverage exhibits geographic bias.

12. **Patterson et al. (2020) — *Spatial Finance: Challenges and Opportunities in a Changing World***, World Bank and WWF (CC BY 3.0 IGO).
    - *Summary:* Establishes the five-tier spatial finance hierarchy (Tier 4 sub-asset → Tier 3 asset + hazard → Tier 2 parent/subsidiary/supplier trees → Tier 1 portfolio → Tier 0 country) and outlines six major gaps, arguing that no single institution can maintain global asset and ownership trees alone and advocating open, interoperable exchange schemas.
    - *How it applies to `assetpipe`:* Frames `assetpipe` as open infrastructure linking Tier 3 asset datasets to Tier 2 corporate ownership and risk models.

---

## Priority 4 — Later-stage / specialist references

Useful once Wave 1 and Phase 2 SQL upgrades are running:

- **End-to-end ER & blocking at big-data scale:** Christophides et al. (2020), *An Overview of End-to-End Entity Resolution for Big Data*, *ACM CSUR* 53(6) (`arXiv:1905.06397`); Christen (2012), *Data Matching*, Springer (standard textbook).
- **Spatial storage ordering & ANN blocking:** Kamel & Faloutsos (1994), *Hilbert R-tree*, VLDB '94 (basis for Hilbert-sorting GeoParquet files for row-group pruning); Strojny & Beręsewicz (2026), *BlockingPy*, `arXiv:2504.04266` (character n-gram ANN blocking for noisy names when coordinates are missing or wrong).
- **Neural & LLM matchers for grey-zone review pairs:** Balsebre et al. (2022), *Geospatial Entity Resolution (Geo-ER)*, WWW '22 (Transformer + distance + neighbourhood GAT); Li et al. (2020), *Ditto*, PVLDB 14(1) (`arXiv:2004.00584`); Narayan et al. (2022), *Can Foundation Models Wrangle Your Data?*, PVLDB 16(4) (`arXiv:2205.09911`); Peeters, Steiner & Bizer (2024), *Entity Matching using Large Language Models*, `arXiv:2310.11244v4`.
- **Address parsing & geocoding benchmarks:** Sarawagi & Cohen (2004), *Semi-Markov CRFs*, NeurIPS '04; Yassine et al. (2021), *DeepParse* (`arXiv:2006.16152`, `arXiv:2112.04008`); Barrentine (2016), *Inside libpostal*; Gaere & von Wangenheim (2026), *MESSY STREETS*, SIGSPATIAL '26 (`arXiv:2609.01612`).
- **Learning-to-rank reranking:** Burges (2010), *From RankNet to LambdaRank to LambdaMART*, MSR-TR-2010-82 (for Stage-2 reranking of candidate matches/geocodes).
- **Open identifier standards:** Overture Maps Foundation **GERS** specification (`https://docs.overturemaps.org/gers/`); GLEIF **LEI (ISO 17442)** and **ELF (ISO 20275)**.
