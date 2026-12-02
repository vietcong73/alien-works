# LFR-R3C | Germany: Overhead Measurement and Empirical-Effectiveness Evidence Addendum

**Document ID:** `LFR-R3C-ADD-OE-2026-12-02`  
**Document Type:** `Source Research` (independent supplemental review; not a superseding sealed release)  
**Research Programme:** Lisp Foundation Reserve (LFR)  
**Research Stage:** `R3`; **Unit:** `R3C`  
**Research Date:** `2026-12-02`  
**Content Revision:** `v0.1`  
**Status:** `SOURCE_RESEARCH_ONLY / SUPPLEMENT / G11_PARTIAL_QUANTIFIED / G12_PARTIAL_EMPIRICAL_EVIDENCE / NET_OVERHEAD_UNRESOLVED / GERMANY_SPECIFIC_CAUSAL_ESTIMAND_NOT_IDENTIFIED / UNSEALED / IMPLEMENTATION_UNQUALIFIED / LOCAL_ONLY`  
**Companion measurement register:** `LFR-R3C-GERMANY-MEASUREMENT-IDENTIFICATION-REGISTER-2026-12-02.csv`  
**Original R3C report (unchanged) SHA-256:** `741d4a4631c0938076ff36a1e1e008b5a217f6f2c37e6422b82e8509d8642216`  
**Original mechanism ledger (unchanged) SHA-256:** `ca47bf3130f9789e08ecd6b38f2417e650f4c2d945947b9ec3cb17118cd33465`  
**Original documentary dossier (unchanged) SHA-256:** `30d660d1eb8eb5ffae6727229984ab5819bd11035a39e01aab708e8aece2b8bb`  

## 0. Scope and correction to v0.1

The original R3C source research maps legal authorities and workflows but did not conduct a dedicated measurement and empirical-effectiveness evidence pass. Its `NET_OVERHEAD_NOT_ESTABLISHED` and `NO_CAUSAL_EFFICIENCY_CLAIM` remain warranted **for whole-system net efficiency**, but they should not imply no quantitative budget records or comparative research exists. This addendum supplies the missing preliminary measurement register and first directly relevant empirical literature. It does **not** modify v0.1 or claim a German constitutional mechanism has passed causal qualification.

## 1. Measurement taxonomy and observed figures

| Object | Period | Value | Evidence | What it is NOT |
|---|---|---:|---|---|
| Bundestag budget | FY2025 | about EUR 1.25 billion | Budget committee approved appropriation; Bundestag press service [S01] | Incremental cost of legislative checks |
| Bundesrat budget | FY2025 | EUR 38.5 million | Planned organ budget [S01] | Cost per federal–Land consent decision |
| Bundesverfassungsgericht budget | FY2025 | EUR 44.8 million | Planned organ budget [S01] | Cost of specific constitutional decisions |
| Bundesrechnungshof budget | FY2025 | EUR 196 million | Budgetary allocation [S02] | Actual spending or audit benefits |
| Bundesrechnungshof actual spending | FY2025 | EUR 201 million | Year-end account reported in 2026 [S02] | Net cost after recoveries and prevention |
| Change in recurring compliance burden | July 2025–June 2026 | approximately **−EUR 6.8 billion per year** | NKR 2026 report, summarized by Bundestag [S03] | Total stock of bureaucracy costs or government savings |
| Change in narrower bureaucracy/information-obligation costs | July 2025–June 2026 | approximately **+EUR 1.3 billion per year** | NKR 2026 [S03] and definition in NKRG §2 [S04] | Independent amount to sum onto preceding row |

**Methods:** `BUD` is appropriated spending authority, `EXE` is executed spending, `OVH-REG` is model-/estimate-based recurring compliance cost. The numerical magnitudes are not homogeneous in currency-time, scope, or accounting basis; even same-year `BUD` and `EXE` must not be treated as identical. No total constitutional-control cost is computed.

**Why a sum would be invalid:** these organizations perform broad public functions; one body's spending is not the marginal spending induced by a specific veto, judicial review or audit control. Länder/municipal costs and private compliance burdens are incompletely included, while transfers, shared personnel and infrastructure can double-count. The proper target is an **activity-level, incrementally attributable real-resource cost**, using observed time, salaries, materials, and outsourced costs with attribution and uncertainty.

### Proposed separable estimands

1. **Gross budget/execution by organ:** `Cost(body, year, budget_state)` with explicit state, calendar and accounting basis.
2. **Process-level overhead:** `E[real resource use | procedure, legal configuration, activity volume]`; requires cost accounting of observed cases; cannot be inferred from organ budgets alone.
3. **Incremental safeguard cost:** `E[Cost with control − Cost without control]` with a credible counterfactual; need matching and policy-era controls.
4. **Net risk-adjusted benefit:** `E[avoided damage] − E[incremental real resource cost] − E[delay/failure cost]`, with separate distributional and rights outcomes; no identified estimate available.

## 2. Empirical-effectiveness evidence

**[E01] Constructive no-confidence and government tenure.** Rubabshi-Shitrit & Hasson, *West European Politics* (online 2021; journal 2022), employ a two-stage approach including multivariate Cox proportional hazards. Their abstract reports longer tenure for governments under constructive no-confidence rules than under ordinary no-confidence rules, especially post-election cabinets. This is **comparative statistical evidence** relevant to government durability. The full covariate design, sample, identification assumptions and sensitivity should be audited before asserting a Germany-specific causal effect. It measures government tenure, not legislative quality, rights, or administrative productivity. [S05]

**[E02] Heterogeneous termination effects.** *Dying, surviving death, and reincarnating* (2023) finds constructive no-confidence associated with reduced risk of early elections, but not with other forms of discretionary government termination. Outcome and risk-type specificity matters: the sign cannot be exported to every political failure mode. [S06]

**[E03] Opposition dynamics.** *Government–Opposition Relations and the Vote of No-Confidence* analyzes behaviour of 59 opposition parties across 16 countries and finds greater no-confidence restrictions **correlate** with less conflictual opposition behaviour. This expands the behavioural mechanism hypothesis, but should not be treated as a randomized causal estimate or direct welfare gain. [S07]

### Identification matrix

| Design question | Preliminary support | Required to qualify |
|---|---|---|
| Does constructive no-confidence correlate with government durability? | YES, comparative survival-model literature [E01] | Replicate/inspect sample, dates and model diagnostics |
| Does it reduce early elections? | PARTIAL, termination-type-specific literature [E02] | Inspect event coding and competing risks |
| Does it improve opposition cooperation? | ASSOC_ONLY [E03] | Address selection, political context and outcome quality |
| Did Article 67 cause Germany's post-1949 stability? | UNIDENTIFIED here | Credible counterfactual; party-system and historical confounders |
| Does it lower net constitutional operating costs? | NOT ESTABLISHED | Cost traces, blocked-decision outcomes, counterfactual and distribution analysis |
| Does the Constitutional Court's intervention reduce net losses? | NOT ESTABLISHED | Case-level implementation plus damage/cost counterfactual, not EUR 60bn authorization face value |

## 3. Evidence gates and workflow correction

- **G11 (Resource accounting):** from `UNRESOLVED` to `PARTIAL_OBSERVED_BUDGET_AND_EXPENDITURE` (one actual 2025 federal audit execution observation and multiple gross organ-budget estimates). No net/whole-system total.
- **G12 (Net economic effectiveness):** remains `NOT_ESTABLISHED`; **subgate G12-A (empirical impact of CVNC on durability and early-election risk)** is `INITIAL_LITERATURE_SUPPORT / IDENTIFICATION_NOT_AUDITED`.
- **G13 (Independent executive/judicial performance evaluation):** `PARTIAL`, with additional external outcome research on executive tenure and opposition behaviour but no court cost-benefit identification.
- **Mandatory next step:** For any case review, add measurement and identification searches **before** the final research verdict; list observed gross cash costs, activity counts, modeled burdens, net causal estimates and non-measurable outcomes separately. Do not wait until cross-country comparative to ask whether direct empirical evidence exists.

## 4. Sources and access scope

- **[S01]** Bundestag budget committee, *Haushalt 2025: Budgets der Verfassungsorgane* (05 Sep 2025): https://www.bundestag.de/presse/hib/kurzmeldungen-1107308 (figures are rounded budget allocations).
- **[S02]** Bundestag, *Rechnung des Bundesrechnungshofes* (FY2025 accounts, reported in 2026): https://www.bundestag.de/presse/hib/kurzmeldungen-1184700 (EUR 196m appropriation, EUR 201m actual expenditure).
- **[S03]** Bundestag, *Normenkontrollrat sieht Fortschritte beim Bürokratieabbau* (2026 NKR report): https://www.bundestag.de/presse/hib/kurzmeldungen-1231602 (reported changes in annualized burden estimates).
- **[S04]** NKRG §2 (legal definitions of compliance effort, information obligations, standard-cost model): https://www.gesetze-im-internet.de/nkrg/__2.html.
- **[S05]** Rubabshi-Shitrit & Hasson, *The effect of the constructive vote of no-confidence on government termination and government durability*, doi:10.1080/01402382.2021.1914421, https://doi.org/10.1080/01402382.2021.1914421 (abstract-level results inspected; full statistical audit outstanding).
- **[S06]** *Dying, surviving death, and reincarnating: differences in government replacements and their explanation*, doi:10.1080/01402382.2023.2193492, https://doi.org/10.1080/01402382.2023.2193492 (study result on early elections and termination types).
- **[S07]** *Government–Opposition Relations and the Vote of No-Confidence*, doi:10.1177/00323217231168765, https://doi.org/10.1177/00323217231168765 (comparative opposition-party study).

**Provenance note:** external sources inspected at the level of public Bundestag/html summaries and discoverable research abstracts/excerpts. No underlying microdata or replication package inspected; no sensitivity analysis reproduced. Current work is an **evidence extension**, not a causal econometric result authored by LFR.

**Archive disposition:** `SOURCE_RESEARCH_ONLY / UNSEALED / NOT_PUSHED / IMPLEMENTATION_UNQUALIFIED`. Original R3C artifacts unchanged.
