# LFR-R2A | Republic of Venice: Constitutional Operations, Archival Continuity, and Institutional Overhead

**Document ID:** `LFR-R2A`  
**Document Type:** `Source Research`  
**Research Programme:** Lisp Foundation Reserve (LFR)  
**Research Stage:** `R2`  
**Research Unit:** `R2A` — Republic of Venice  
**Research Mode:** Independent historical constitutional case study; source comparison and institution-overhead analysis  
**Research Date:** 2026-12-01  
**Content Revision:** `v0.1` — initial bounded research with dated documentary anchors and specialist mechanism ledger  
**Status:** `SOURCE_RESEARCH_ONLY / R2A_V0_1 / EVIDENCE_ACCESS_MIXED / HISTORICAL_COSTS_PARTIAL / NET_EFFICIENCY_UNIDENTIFIED / IMPLEMENTATION_UNQUALIFIED / NO_GERBIL_DESIGN / LOCAL_ONLY`  
**Research Scope:** Constitutional evolution of the Venetian Republic, especially thirteenth- to seventeenth-century institutions, political eligibility, election, agenda routing, bounded office, review, finance, professional administration, archives and costs borne by different stakeholders.  
**Research Boundary:** Venice is an independent case, **not** a restatement of Athens or Rome. Time-scoped historical claims and modern source-based interpretation must not become code specifications. No political rights, exclusionary norms, coercive institutions or elite privileges are transferred to agents or software.  
**Companions:** `LFR-R2A-VENICE-MECHANISM-LEDGER-2026-12-01.csv` (28 candidates); `LFR-R2A-VENICE-DOCUMENTARY-EVIDENCE-DOSSIER-2026-12-01.csv` (9 documentary anchors; mixed witness access).  
**Relationship to prior research:** Follows `LFR-R1A` Athens, `LFR-R1B` Roman Republic and `LFR-R1C` comparison, each retaining independent historical scope. No cross-case efficiency verdict in R2A.  

---

## 0. Executive findings and evidentiary verdict

Venice's durable political apparatus joined **a hereditary ruling constituency**, many time-limited and differentiated offices, a life-tenured but constrained doge, councils handling agenda/government/justice/security, an extensive professional chancery and differentiated revenue/finance mechanisms. Its long lifespan is not proof that the arrangement was democratic, efficient, optimal or causally responsible for every period of prosperity. The republic's end in 1797 confirms that persistence was finite. Sources: ASV; MUVE; Kohl (2014); Puga and Trefler (2014); Treccani *Storia di Venezia*.

**Seven conclusions to preserve:**

1. **Serrata was a process, not a one-day closure.** Reforms between 1282 and 1323, including the landmark 1297 decision, progressively transformed Great Council entry, with hereditary noble qualification by 1323; political access for outsiders narrowed even while council membership increased. [P2, S1]
2. **Electoral complexity needs chronology and bias analysis.** Multi-round alternating lot and nomination for the Doge was formalized in 1268 with later changes; details such as 25/41 approval are described in an archival index under 1328. Neither voting complexity nor lottery count proves anti-corruption efficiency. [S3, S8]
3. **Lifetime office could be bounded by a documented promise.** Surviving *promissioni ducali*, notably Iacopo Tiepolo's 1229 oath and predecessor Enrico Dandolo's late-twelfth-century oath, specify duties and limits. A rule's inscription does not prove compliance. [P1, S5]
4. **A security institution can outgrow its emergency origin.** The Council of Ten emerged in the aftermath of the 1310 revolt and subsequently acquired broad state-security powers, with serious implications for due process, secrecy, coercion and elite capture. [S1, S4]
5. **Continuity used professional clerical infrastructure.** The chancery, registers, paid clerks, chief chancellor, structured access and multiple archival series supported operations across changing officeholders; records themselves were selective and could be lost. [P3, S2, S6]
6. **Central ordinary-budget appropriations were not total governance costs.** A 1262 rule provided 3,000 lire per month (36,000 annually) for ordinary government expenditure; a 1349 measure doubled the *nominal appropriation*, but independently financed offices, fees and local obligations prevent equating these sums with total public or social cost. [S7]
7. **Public/private task allocation could distribute access and rents unequally.** The early-fourteenth-century galley system employed publicly owned vessels and privately auctioned operating rights, with noble access restrictions. Moving obligations does not eliminate aggregate use of resources. [S1]

**Verdict:** `HISTORICAL_MECHANISMS_DOCUMENTED / NO_TOTAL_COST_ESTIMATE / NO CAUSAL PERFORMANCE COMPARISON / NO IMPLEMENTATION QUALIFICATION`.

## 1. Source protocol and evidence classes

### 1.1 Hierarchy of witnesses

- `PRIMARY_ARCHIVAL_OBJECT_DESCRIBED`: State Archive's own curatorial identification of a specific surviving artifact, with shelfmark. This demonstrates documentary existence and summarized subject, **not** full reading/collation of its original text.
- `EDITED_PRIMARY_TRANSCRIPTION_TRANSLATION`: An identified contemporary act reproduced/translated in an academic primary-source collection. Editorial restoration and context remain limitations.
- `PRIMARY_TEXT_CRITICAL_EDITION_IDENTIFIED`: A scholarly edition of original acts is identified, but original Latin provisions have **not** all been independently consulted line-by-line in this pass.
- `SCHOLARLY_ARCHIVAL_SYNTHESIS`: Historian derives claims from archival material and administrative series; evidence is strong but **mediated** by scholarship, not a firsthand transcript check.
- `QUANTITATIVE_HISTORICAL_RECONSTRUCTION`: Computed membership, timing or trade measures built from archival records and identifying assumptions; distinguish measured inputs from inferred quantities.
- `CURATORIAL_DESCRIPTION`: Museum/archival institutional explanation; good for existence and broad functions, not an exhaustive constitutional law manual.
- `ANALOGY_ONLY`: Modern computational interpretation or question, never an ancient finding.

Primary object, edited text, analytical claim and computational analogy are four separate levels. The evidence dossier records which level is actually accessible in this edition. No physical inspection of parchment, bronze, or manuscript, and no full Latin philological collation, is claimed.

### 1.2 Principal references (stable titles and exact locators)

| ID | Corpus / scope | Basis and reliability | URL |
|---|---|---|---|
| P1 | Archivio di Stato di Venezia: Iacopo Tiepolo's *promissione* | Curatorial identification `Collegio, Promissioni, reg. 1, c. 4r`; original `Miscellanea atti diplomatici e privati, b. 2, n. 89` | https://1600anni.archiviodistatovenezia.it/mostra-documentaria/percorso-mostra/11-mostra/le-istituzioni-veneziane/15-il-doge-e-la-promissione-ducale.html |
| P2 | Benjamin G. Kohl, *The Serrata of the Greater Council of Venice, 1282–1323: the documents* (2014), ed. Mueller | Critical-edition corpus identified from scholarly repository (Latin + English); not all items independently read here | https://www.rmoa.unina.it/4995/ |
| P3 | State Archive Venice: history of record series, Chancery and Secreta | Institutional history of register practices and custody | https://www.archiviodistatovenezia.it/it/chisiamo/l-istituto.html?catid=13:storia&id=13:approfondimenti&view=article |
| P4 | 1474 industrial brevets decree | ASV `Senato Terra, reg. 7, c. 32r`; edited primary translation and critical commentary | https://ohoc.arts.gla.ac.uk/cam/tools/request/showRepresentation.php?id=representation_i_1474 |
| S1 | Diego Puga and Daniel Trefler, *International Trade and Institutional Change: Medieval Venice’s Response to Globalization*, QJE 129(2), 2014 | Quantitative archival study and interpretative model; do not identify its economic model as direct history | https://academic.oup.com/qje/article/129/2/753/1868053 |
| S2 | Treccani, *La cancelleria* (*Storia di Venezia*) | Detailed scholarly reading of medieval chancery and specific documentary dates | https://www.treccani.it/enciclopedia/la-cancelleria_(Storia-di-Venezia)/ |
| S3 | Archivio di Stato / Da Mosto historic index, English translation, *Doge* | Historical archival reference to evolving ducal powers and election rules; translation is not manuscript edition | https://historywalksvenice.com/translation/doge-asv-indice/ |
| S4 | Fondazione Musei Civici Venezia, institutional chambers, floors 1/2/loggia | Curatorial institutional structure and chronology | https://palazzoducale.visitmuve.it/en/layout-and-collections/institutional-chambers/ |
| S5 | Treccani, *Promissione ducale* | Scholarly secondary interpretation of constraints on dogal powers | https://www.treccani.it/enciclopedia/promissione-ducale_(Enciclopedia-Italiana)/ |
| S6 | Iordanou et al., *The origins of organisation* (2023) and study of secret service (2022) | Modern literature on chancery staffing, access, secrecy and organizational roles | https://www.tandfonline.com/doi/full/10.1080/00076791.2023.2181957 |
| S7 | Treccani, *La finanza pubblica* (*Storia di Venezia*) | Source-oriented synthesis distinguishing cash allocations from self-funded offices and expense shifting | https://www.treccani.it/enciclopedia/la-finanza-pubblica_res-696100fd-03f2-11e2-87e1-d5ce3506d72e_(Storia-di-Venezia)/ |
| S8 | Dalibor Rohac, *Mechanism Design in the Venetian Republic* (2013) | **Illustrative modern interpretation**, not historical proof of voting efficiency; contrast with archival index | https://www.cato.org/commentary/mechanism-design-venetian-republic |

### 1.3 What R2A cannot establish

No universal Venice operating manual; no direct all-centuries institutional organization chart; no direct per-election cost or latency series; no representative sample of bureaucratic salaries and activity; no globally aggregated audit/secretariat/meeting cost; no causal estimate that mixed voting prevented capture; no identification of the observed longevity's unique cause. No unqualified software implementation.

## 2. Chronology: multiple regimes inside one republic

| Date | Evidence and development | Warning |
|---|---|---|
| ~1172–1192 | Greater council/ducal power limitation develops; oldest surviving ducal promise attributed to Enrico Dandolo late 12th century | Earliest preserved is not necessarily earliest ever used. [P1, S5] |
| 1229 | Iacopo Tiepolo's preserved *promissione* and development of review/correction practice | Archival object named; precise original clauses need direct collation. [P1] |
| 1261 | Chief chancellorship organized under Corrado (scholarly reconstruction) | Scholarship explicitly challenges frequent 1268 misdating. [S2] |
| 1262 | Ordinary-budget nominal allocation of 3,000 lire/month and earmarked obligations | Authorization not comprehensive spending. [S7] |
| 1264–1269 | Writing proposals and registering council decisions develops systematically, with 1266 copy and 1268 principal original register | Final acts not unedited transcripts. [S2] |
| 1268 | Alternating lot/nomination doge selection system takes intricate form | Particular age and voting rules evolved later. [S3] |
| 1282–1323 | Serrata enactments; 28 Feb 1297 landmark; full hereditary closure around 1323 | Not one law, not a single moment of closed membership. [P2, S1] |
| 1310 | Revolt, formation of Council of Ten | Emergency origin not automatically legitimate or benign. [S1, S4] |
| 1321–1331 | Transformation of publicly owned galley convoys and auctions to private operators | Contract access restricted to nobles in noted system. [S1] |
| 1328 | Archived historical index associates 25/41 final doge support and eligibility detail with this year | Do not automatically backdate to 1268. [S3] |
| 1349 | Ordinary appropriation figure rises to 72,000 lire annually | Nominal appropriation, not a corrected total cost series. [S7] |
| 1474 | Senate's industrial brevets statute, 19 March | Commentators caution against claim this invented modern patent rights. [P4] |
| 1517 | Specialized Censors targeting electoral fraud | Different body from Council of Ten or Avogadori. [S4] |
| 1574–1577 | Fires affect Doge's Palace and physical record/meeting infrastructure | Surviving archive is selected and damaged. [P3, S4] |
| 1600–1624 | Specific archival copying/access restrictions reported in modern research | Should not be generalized back to medieval Venice. [S6] |
| 1797 | End of the Republic under Napoleonic pressure | Temporal longevity not infinite or proof of optimum. [S4] |

## 3. Institutional roles and authority: differentiated, not a modern separation-of-powers diagram

### 3.1 Maggior Consiglio / Great Council

A broad **patrician** constituency of eligible adult men governed appointment to offices and held supreme political standing, but the term *broad* is relative to the noble class rather than Venice's population. MUVE describes 1,200–2,000 members in the later institutional setting; Puga–Trefler estimate approximately 950 around 1323 and an earlier pre-Serrata mean of approximately 415. These numbers refer to **different periods** and cannot be directly combined into a universal session-size statistic. MUVE's description of members aged over 25 reflects the institutional presentation of the mature Republic, not a rule unchanging since 1172. [S4, S1]

**Failure mode:** legal membership control and hereditary admission can convert a large body into a closed political market. Larger council size alone is not broad representation.

### 3.2 Doge, Signoria and *promissione ducale*

The Doge was a life-tenured, highly visible political office constrained by councillors, councils and a written oath. The claim that the Doge had **zero influence** is too strong: a role may lack independent unilateral execution powers yet possess agenda-setting, signaling, ceremony, access and political prestige. The surviving 1229 Tiepolo oath and later promises specify a bounded office; the exact prohibitions changed over time. [P1, S3, S5]

Consequence: separate **formal jurisdiction**, **procedure**, **effective influence** and **enforcement**. A *promissione* is not a formal proof that constraints were observed.

### 3.3 Senate, Collegio, Savi

Senate handled economic, diplomatic and financial matters in a more restricted deliberative body, while Collegio and its Savi conducted preparatory, filtering and diplomatic work. The Collegio is not an ancient version of a universal scheduler, and specific composition shifts with periods. MUVE's account names Savi and Signoria as distinct organs meeting in the relevant chamber. [S4, S6]

**Two-edged mechanism:** agenda pre-processing can save deliberative effort but can also create a bottleneck, asymmetrical access to facts or opportunities to suppress alternatives. Without evidence of actual case volume, meeting time and outcomes, neither is quantified.

### 3.4 Council of Ten, State Inquisitors, security jurisdiction

In 1310, a political-security response to rebellion created a new body that later acquired permanence and broadened scope. Its intelligence and legal coercion must not be conflated with independent legal review; an instrument of state security can **protect an oligarchic regime against challengers** rather than establish public accountability. Bodies such as the State Inquisitors relate to later periods and should not be projected onto 1310 without chronological support. [S1, S4, S6]

### 3.5 Quarantie, Avogadori, Censori

- **Quarantie:** judicial councils, with distinct civil/criminal jurisdiction, including later fifteenth-century divisions; not necessarily modern judicial independence. [S4]
- **Avogadori di Comun:** legality supervision and verification of patrician registers, including family status, which reveals the entanglement of legal control and class-bound political privileges. [S4]
- **Censori:** a distinct magistracy from 1517 concerned with electoral fraud; source descriptions should not turn it into an omnipotent veto over all public decisions. [S4]

### 3.6 Chancery, state secretaries and the Archives

Documentation specialists held durable organizational authority over records without occupying the political sovereignty of the patriciate. The chief chancery role dates in Treccani's historical analysis to **1261**, although a different date sometimes appears in general histories. Notaries drafted and copied council decisions, used registers by date or topic, and staffed the Chancery and *Secreta*. A 1266 measure required an additional recorded copy, kept with the Quarantia, produced by two notaries. [S2, P3]

The surviving record is **not** an unbiased action log: many registers preserve adopted decisions, rarely rejected proposals, and generally do not provide complete debates. Physical loss, selective secrecy, retrospective reorganization and missing folios limit reconstruction. [S2, P3]

## 4. Five source-bound administrative workflows

### W1 — Election and installation of a Doge (mature ritual, chronology-qualified)

1. Eligible Great Council constituency starts the prescribed election procedure.
2. Alternating selection by lot and nomination yields stages commonly summarized as `30 → 9 → 40 → 12 → 25 → 9 → 45 → 11 → 41`.
3. Final 41 electors choose the Doge. The `25/41` threshold is attested in the historical index for a **1328 rule**; don't claim a single mathematically immutable procedure from 1268 onward.
4. Doge swears the applicable version of the *promissione* and operates under councils and rules.

**Overhead:** repeated ballots, restricted travel/contact, eligibility checks, handoffs, notarial recording, ceremony. **Not established:** average election time, staff-hours, corruption reduction or causal benefits. [S3, S8, P1]

### W2 — Proposal to government decision through Collegio and Senate

1. Issue originates from a magistracy, diplomatic communication or recognized institution.
2. A preparatory/agenda body assembles information and channels the question.
3. Senate or another competent council decides under procedures for the **period and issue**.
4. Officials, secretaries and registers record and disseminate authorized resolution.

This is a **schematic abstraction from institutional role descriptions**, **not a verified one-size-fits-all historical workflow**. It makes explicit potential filtering benefits and suppression risks. [S4, S6]

### W3 — Officeholder constraints and law supervision

1. Officeholder qualifies under status and election rules.
2. Doge accepts *promissione* where applicable; other offices have distinct oath/capitular obligations.
3. Avogadori, councillors and specialized magistracies may act within bounded domains.
4. Sanctions, revisions and recordkeeping depend on specific institution and period.

No direct evidence in this study supports treating all paths as one multi-layer appeal system. [P1, S4, S5]

### W4 — Budget authorization and fragmented office finance

1. Great Council or other competent authority allocates named streams to government, borrowing, war or debt interest.
2. Central chambers receive and assign funds, with exceptions and designated accounts.
3. Some magistracies cover staff and office costs through fees or portions of receipts outside the general allocation.
4. Local districts/frontage owners bear certain public-works duties and may advance the commune's share.
5. Reconciliation and monitoring are required to track obligations and cash, not merely a central budget figure.

**Observed line items are not a comprehensive ledger.** The `3,000 lire/month` in 1262 is a nominal appropriation for a defined class of expenditure. [S7]

### W5 — Publicly owned galley, privately operated convoy (early 14th century)

1. Government owns or controls vessels and determines convoy routes and departure times.
2. Operating rights are auctioned to private patrons with specified noble eligibility.
3. Operators carry commercial activity and risk; state retains some coordination and control roles.
4. Rents and commercial opportunities are influenced by political status.

Source: Puga–Trefler's analysis of reforms circa 1321–1329 and later extensions, based on a range of historical records. Not a single fully transcribed case contract here. Cannot infer economy-wide efficiency or fair competition. [S1]

## 5. Institutional overhead audit: measured figures versus accounting illusion

### 5.1 Available nominal quantities, without false denominators

| Datum | What it actually measures | What it cannot establish |
|---|---|---|
| **1262: 3,000 lire/month** or nominal **36,000 lire/year** | General rule's authorization toward ordinary government expenses | Total Venetian administration cost or actual disbursement |
| **1349: 72,000 lire/year** | Revised nominal budget amount for defined ordinary line | Inflation-adjusted doubling of real bureaucracy |
| **1229: Doge compensation 2,800 lire/year; 1289: 4,000** | Salary figures from historical analysis | Whole cost of Doge office or trend in real cost |
| **1295: 1 denaro per lira** handled by three *visdomini del mare* | Example of office self-financing via transaction-linked proceeds | Universal tax or general government's labor cost |
| **Some canal works: 2/3 frontage owners; 1/3 commune** | Allocation of liability in reported public-works arrangements | Universal cost formula, or reduced social expenditure |
| **1324: 24 public physicians** | Staffing datum for a named public service | Annual municipal payroll or pure constitutional governance overhead |

All figures in this table are reported by the scholarly historical article *La finanza pubblica* and are **time- and category-bound**; this edition has not independently collated the underlying municipal acts. [S7]

### 5.2 Analytic accounting identities (modern research methods; not Venetian law)

Keep three ledgers, not one misleading scalar:

- **F: Fiscal flows:** transfers, salaries, fees, earmarks, public debt, service payments, penalties, taxes, revenue assignments; include both paying and receiving parties.
- **R: Real-resource use:** personnel time, writing/materials, meeting hours, enforcement, convoy-related physical costs, archive storage/security. Avoid counting a salary transfer *and* the labor it purchases as two real-resource losses.
- **D: Distribution and risk:** whose resources/time are used, who bears security, access restrictions, service delays, defaults and contingent failure costs.

For each workflow require `fiscal_boundary`, `resource_boundary`, `beneficiaries`, `burden_bearers`, `time_period`, `source_confidence`, and `unobserved_items`. No annual total can be derived from the six figures in §5.1. Quantities for galley revenue, valuable cargo, fines or public debt principal are **not automatically administrative overhead**.

### 5.3 Four ways apparent efficiencies may mislead

1. **Office self-finance:** central appropriation stays small while user fees finance staffing.
2. **Local burdens:** roads, bridges, embankments and canal works are charged to residents or property owners rather than the central exchequer.
3. **Commercial outsourcing:** the state avoids some direct operation of galleys, while private operators assume costs and selected nobles receive rents.
4. **Archival scale:** maintaining a durable, searchable rulebook requires paid clerks, notaries, duplicate registers, restricted access and review. Adding checks may reduce manipulation risk, but its effectiveness and costs remain unmeasured.

### 5.4 Comparative caution with Athens and Rome

Athens' juror pay and financial accounts, Rome's taxes/contracts, and Venice's budget earmarks/fees are **not normalized** by population, currency, institutional workload, coverage or historical context. R2A does not rank them. This is a separate-case evidence base for a later R-series synthesis.

## 6. Continuity, accountability, and information asymmetry

Venice distinguishes several forms of continuity:

- **Constitutional continuity:** membership restrictions and offices survive individual officeholders.
- **Administrative continuity:** chief chancellor, clerks and archival registers transmit authorized precedents.
- **Policy continuity:** Senate, Collegio and council procedures route decisions.
- **Elite continuity:** hereditary access to office and lucrative trade, which can stabilize insiders while excluding outsiders.

These are not equivalent. Record custodians can maintain procedural order while regulating who may read or use precedent. Secrecy may protect diplomatic information but also obstruct contestability. The historical archive describes both persistence and access limits; the modern computational analogy is **a research question** about provenance and reviewability, not a preapproved design.

## 7. Exclusions, coercion, and structural stress

- **Gender and hereditary patriciate:** political access is radically limited. Non-noble citizens, women and subject communities lack the patrician's formal standing. `NORMATIVE_NONTRANSFERABLE`.
- **Serrata and post-closure violence:** the 1310 security response may secure the political order for insiders without protecting all residents' rights. [S1]
- **Council of Ten security/inquisitorial practices:** surveillance, intimidation, coerced proceedings or secret authority cannot simply be praised as good governance. [S1, S6]
- **Galley access exclusion:** state-designed auction with noble-only access may create rents and restrict competition even if state contracting is organized. [S1]
- **Archival incompleteness:** registers record decisions, not full debates; fires, removals and document selection can create false impressions of seamless control. [P3, S2]
- **1797 dissolution:** endurance is not proof of constitutional invulnerability. [S4]

## 8. Mechanism candidates and source-document anchors

The companion mechanism ledger records **28** candidates (`R2A-01` ... `R2A-28`), each `SOURCE_RESEARCH_ONLY / IMPLEMENTATION_UNQUALIFIED`. The companion documentary evidence dossier records **9** dated or period-qualified documentary anchors (`DOC-01` ... `DOC-09`).

The dossier deliberately mixes **curated primary surviving items, modern edited primary translations, critical editions identified but not fully collated, archival syntheses and quantitative reconstructions**. It is **not** called an epigraphic dossier: Venice's best operational witnesses here are largely **manuscript, register and institutional archive traditions**, unlike R1A/R1B's stone/bronze emphasis.

Use a stable `candidate_id` for each mechanism; connect only to documentary anchors that actually bear on the claim. Different candidates may cite the same documentary anchor, but that does not create multiple independent corroborations.

## 9. Research gates and disposition

| Gate | Question | v0.1 status |
|---|---|---|
| G1 | Date-anchor institutional competences; never apply mature-1700 form to 1200 | PARTIAL — multiple selected dates, not exhaustive |
| G2 | Identify original state acts, shelfmarks and editorial interventions | PARTIAL — P1/P4 and Kohl edition indexed; full collation open |
| G3 | Verify exact doge electoral rule versions and threshold transitions | PARTIAL — 1268 base and 1328 addition; full primary votes open |
| G4 | Map Senate/Collegio/Ten/Avogadori jurisdiction without flattened chart | PARTIAL — descriptions available; procedural conflicts open |
| G5 | Distinguish fiscal authorizations from actually paid and social burden | ADVANCED CONCEPTUALLY — selected amounts, no total |
| G6 | Record elite restriction, external subjects and coercion | PASS AS A RESEARCH BOUNDARY; not approval of institutions |
| G7 | Separate archive custodian, access-control and secretary staff roles | PARTIAL — several records, staffing counts absent |
| G8 | Reconstruct case-specific galley auction costs and monitoring | OPEN — secondary case data, no accounting reconciled |
| G9 | Identify counterfactual or causal evidence for institutional efficiency | NOT ESTABLISHED |
| G10 | Preserve all separation barriers before Gerbil Constitution/Policy/Protocol design | PASS — nothing promoted to implementation |

### Priority follow-up before an R2A research seal

1. **Primary-text collation:** obtain and inspect Kohl's edited Latin/English *Serrata* documents, the ASV *promissione* edition, the 1268 election clauses and 1474 Senate transcription. Record folios, editorial restorations and competing translations.
2. **Finance cross-check:** retrieve actual *Maggior Consiglio* fiscal resolutions (1262/1349) and magistracy account ledgers; identify whether authorizations were fully disbursed and what the autonomous office receipts covered.
3. **Workflow evidence:** one dated Senate–Collegio administrative decision, one Council of Ten case and one galley auction contract with paperwork and charges, not merely diagram-level accounts.
4. **Cost boundaries:** reconstruct one small cost case with currencies and accounting units time-scoped before any cross-regime ranking.
5. **Causal controls:** distinguish institutional longevity from wartime, geography, commercial structure, state coercion and who benefits from an exclusive system.

**Research disposition:** `LFR_R2A_V0_1 / NINE_MIXED_EVIDENCE_ANCHORS / TWENTY_EIGHT_UNQUALIFIED_CANDIDATES / DIRECT_ARCHIVAL_COLLATION_INCOMPLETE / NOMINAL_EXPENSE_LINES_EXIST / TOTAL_OVERHEAD_UNQUANTIFIED / NON_TRANSFERABLE_NORMS_FLAGGED / NO_GERBIL_ARCHITECTURE / LOCAL_ONLY`.

**The historical result is not a mandate to create multi-round agent elections, a secret council or a central security office in Gerbil Scheme.** At most it motivates testable questions concerning bounded authority, preserving context over turnover, constrained information access, risk-bearing and institutional overhead. Those would need independent design, operational evidence and explicit authorization in the software setting.

---

**End of R2A v0.1 research edition.** No original earlier R1/T0 documents edited, no repository commit, no Constitution/Policy/Protocol source code created.
