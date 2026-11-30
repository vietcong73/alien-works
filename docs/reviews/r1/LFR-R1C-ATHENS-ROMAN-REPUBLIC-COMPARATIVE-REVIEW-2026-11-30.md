# LFR-R1C | Athens × Roman Republic: Comparative Constitutional Operations and Institutional Overhead

**Document ID:** `LFR-R1C`  
**Document Type:** `Source Research`  
**Research Programme:** Lisp Foundation Reserve (LFR)  
**Research Stage:** `R1`  
**Research Unit:** `R1C` — Comparative (Athens × Roman Republic)  
**Research Mode:** Source-bound cross-case institutional analysis; mechanism analogies and overhead evidence assessment  
**Research Date:** 2026-11-30  
**Content Revision:** `v0.1`  
**Status:** `SOURCE_RESEARCH_ONLY / R1C_PRELIMINARY / R1A_UNSEALED / R1B_UNSEALED / COST_RANKING_NOT_ESTABLISHED / NO_IMPLEMENTATION_QUALIFICATION`  
**Research Scope:** Functional comparison of institution types, authority routing, selection and scrutiny, records, fiscal and social overhead, legal procedures, and constitutional stress, with separate attention to chronology and non-transferable ancient political norms.  
**Research Boundary:** Source preservation and comparison for LFR; **not** a Gerbil Scheme Constitution/Policy/Protocol design, no Codex-specific dependency, no optimization claim.  
**Companion Ledger:** `LFR-R1C-ATHENS-ROMAN-REPUBLIC-COMPARATIVE-LEDGER-2026-11-30.csv` (19 comparisons, all unqualified for implementation).  
**Source Editions:** R1A Athens `v0.2` and R1B Roman Republic `v0.1`, both researched 2026-11-25, neither archive-sealed.  
**Publication State:** Local research artifact; no repository write or archival seal performed by this review.  

---

## 0. Executive verdict

**There is no established winner on efficiency, economy, inclusivity, accountability, or durability.** These two republics solved related governance problems with materially different political and territorial arrangements. The evidence allows *qualified comparison of institutional functions and cost channels*, but not one common numerical performance metric.

Five findings survive the comparative evidence gate:

1. **Authority was distributed differently, not necessarily more or less.** The later classical Athenian snapshot has a highly proceduralized Council–Assembly–court nexus and annually selected boards. Polybius's middle-Republic Roman narrative focuses on the interdependence of consuls, Senate, and popular bodies, with extra layers of tribunician intervention and fiscal steering. They are not equivalent to modern separated branches or sovereign software agents.
2. **Both systems needed continuity across rotating decision-makers.** Athens relied on secretaries, accounts, inscriptions and specialist offices; Rome on quaestorian records, paid `scribae`/`apparitores`, contract documents and provincial communication. The difference is in organization, scope and visibility, not the existence of a 'state memory'.
3. **Checks were procedure-specific.** Athenian `dokimasia`, `euthynai` and case routing; Roman `intercessio`, collegiality and a statute-based exaction recovery court do not form one interchangeable set of 'veto' or 'audit' mechanisms. The trigger, authority, jurisdiction and remedy must be preserved for each.
4. **Overhead can be shifted, hidden or redistributed.** Athenian attendance payments and liturgies and Roman contractors, salaries, and tax-farming obligations expose distinct beneficiaries and burden-bearers. An expenditure *avoided by one treasury* may reappear as private cost, coerced labor, administrative cost elsewhere or risk.
5. **Source observability is unequal.** Five selected Athenian inscription records and four Roman legal/decretal inscriptions support specific dated pathways and some quantities, but not a representative activity sample. Athens supplies a 20-drachma stone-publication allocation; Roman samples supply quorum, notice, deadlines and a contingent juror fine. Comparing those numbers as unit costs would be a category error.

**Disposition:** R1C should be preserved as **provisional source research** pending the independent research-gate closures of R1A and R1B. No pair of mechanisms is promoted as a common reusable Gerbil implementation requirement.

## 1. Inputs, provenance and source method

### 1.1 Exact input editions (read as entire documents)

| Key | Source file | Version | Research status | SHA-256 |
|---|---|---|---|---|
| `A-REPORT` | `LFR-R1A-ATHENS-SOURCE-RESEARCH-2026-11-25.md` | v0.2 | Unsealed | `3e16375e7ef4a255dd833a4b03b2186df1152674680f0e4476617f75aa0809f8` |
| `B-REPORT` | `LFR-R1B-ROMAN-REPUBLIC-SOURCE-RESEARCH-2026-11-25.md` | v0.1 | Unsealed | `9a764d98900e568c714d495c4799caffdc97a761973981cafc0bf0e15bfc01bd` |
| `A-MECH` | `LFR-R1A-ATHENS-MECHANISM-LEDGER-2026-11-25.csv` | 21 candidate rows | Unqualified | `cb16dbd3d5dd4ca8ddf7991a097f1157846e05dd8561faa4267379580f8f68aa` |
| `B-MECH` | `LFR-R1B-ROMAN-REPUBLIC-MECHANISM-LEDGER-2026-11-25.csv` | 23 candidate rows | Unqualified | `ae676f0451deebe663a6a74590d17d18bf40a255494b2f20045fd6b36459c6ab` |
| `A-EPI` | `LFR-R1A-ATHENS-EPIGRAPHIC-DOSSIER-2026-11-25.csv` | 5 selected records | Nonrepresentative | `a4a25f443105498b35fd7cc429c929a3c3a57e37b3cc2fbfacd52fb31b12cf2d` |
| `B-EPI` | `LFR-R1B-ROMAN-REPUBLIC-EPIGRAPHIC-DOSSIER-2026-11-25.csv` | 4 selected records | Nonrepresentative | `0b89f1d36a7800b29c1250b71f1b14ebb908376e135d330bb3e7f0335c5ce037` |

**ID rule:** `R1C-01`–`R1C-19` denote cross-case *comparisons*, not newly qualified historical mechanisms. The original `R1A-XX`, `R1B-XX`, `EPI-0X`, and `R1B-EPI-0X` identities are retained, never renumbered. Individual R1A/R1B study statuses are not silently upgraded by this comparison.

### 1.2 Evidence hierarchy

- **E1, dated epigraphic:** a named and dated stone/bronze document, read through a scholarly edition/translation; any restorations remain explicit.
- **E2, ancient literary description:** named text and sections, constrained by composition date, genre and author perspective.
- **E3, scholarly interpretation:** secondary discussion of chronology, institutional purpose, vote procedures and finances.
- **E4, cross-case inference:** a researcher-constructed functional mapping, *not* a historical actor's own theory.
- **X, non-transferable:** coercion, slavery, disenfranchisement, expropriation, imperial domination and violent religious punishment cannot be imported as software design norms.

**Rule for comparisons:** Every asserted analogy records two source anchors, relevant dates, operational function, burden-bearer, and a non-equivalence caveat. An absent Roman counterpart in these selected texts is **not** evidence that Rome had no corresponding practice elsewhere, and vice versa.

### 1.3 Independent external cross-checks (not replacement sources)

- [Aristotelian *Athenaion Politeia* §§43–44, MIT translation](https://classics.mit.edu/Aristotle/athenian_const.2.2.html) for Council, prytany and meeting schedule; the extant account primarily documents fourth-century practice.
- [Polybius, *Histories* VI.11–18, Paton translation](https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Polybius/6%2A.html) for Rome's mid-Republican mixed-constitution analysis, fiscal dependencies and censor contracts.
- [P. J. Rhodes, “The Organization of Athenian Public Finance,” 2013](https://www.cambridge.org/core/journals/greece-and-rome/article/abs/organization-of-athenian-public-finance/88F2A8870BB176C0A871B5D6008621CC) for fiscal/accounting practices and caution that rotating office and accounts were not unique to Athenian democracy.
- [Oxford Classical Dictionary, “apparitores”](https://academic.oup.com/edited-volume/61673/chapter-abstract/548092568) on paid Roman assistants.
- [Oxford Classical Dictionary, “publicani”](https://academic.oup.com/edited-volume/61673/chapter-abstract/550492958) on contract revenue collection and weak direct civil service.
- [Oxford Classical Dictionary, “lex Acilia on repetundae”](https://academic.oup.com/edited-volume/61673/chapter-abstract/550530962) for a dated, court-specific recovery statute.
- [Attic Inscriptions Online, *Nikophon's coin-approvers law* 375/4 BCE](https://www.atticinscriptions.com/inscription/RO/25) for a case-value-based referral threshold.
- [Attic Inscriptions Online, *Eukrates' anti-tyranny law* 337/6 BCE](https://atticinscriptions.com/inscription/IALDII/33-150-51-23) for an explicit 20-drachma stone-publication appropriation.
- [Tiriolo Bacchanalian edict, 186 BCE, edited English translation](https://droitromain.univ-grenoble-alpes.fr/Anglica/Bacchanal_Weston.htm) for specified quorum, dissemination and deadline wording.

These are focused corroborations, not a fresh complete Greek/Latin critical-edition collation or an updated quantitative historical database. An additional recent academic discussion of Rome as a democratic polity (Matsusaka 2026) underscores that **categorizing and ranking the democracies is contested**; this report does not convert a scholarly thesis into a settled comparative score ([published discussion](https://link.springer.com/article/10.1007/s10602-026-09503-9)).

---

## 2. Historical periods and units of comparison

| Case | Preferred witness window | Earlier/later stress cases | Risk of temporal collapse |
|---|---|---|---|
| Athens | Fourth-century snapshot from *Athenaion Politeia* §§43–69; epigraphic sample ranges 437/6–337/6 BCE | Solon and Cleisthenes; 411 and 404/3 coups; 403 restoration | Assuming a fourth-century proedroi system was present during 508/7 or before 403 |
| Rome | Mid-second-century BCE constitutional description in Polybius VI.11–18; dated legal sample 186–78 BCE | Traditional 509 foundation; late-Republic extraordinary commands, conflicts and 27 BCE constitutional change | Treating Polybius or an 78 BCE decree as a universal, timeless rule |

**No same-year paired observation exists in these six input files.** Athens and Rome are compared through explicitly stated *institutional functions*, not matched historical experiments or synchronized regimes. Their population, enfranchisement, territory, transport, warfare and tax structures differ, and the retrieved source selection does not fix those variables.

### 2.1 Constituent exclusion and territorial reach

In both cases, the politically recognized citizen body was smaller than the affected population. In Athens the recorded `dēmos` excluded women, enslaved people, metics and important dependent/allied populations from full political participation. Rome combined citizen votes with unequal access driven by wealth, voting groups, political position and geography; women, enslaved persons and many provincial subjects lacked the vote. The burdens of tribute, tax, transport and coercive labor are not reliably captured by voting-right summaries.

**Not inferable:** “Rome was more democratic” or “Athens was fairer” in a universal sense. Those claims need a definition of democracy, comparable population denominators, accepted participation measures, and chronology. Claims in scholarship must be labeled by whose definition they implement.

---

## 3. Institutional functional matrix (source-bound)

| Function | Athens, relevant R1A IDs | Roman Republic, relevant R1B IDs | Comparative status |
|---|---|---|---|
| Agenda formation and approval | Council / prytaneis / Assembly (`R1A-07`, `20`) | Convening magistrates / Senate / comitia (`R1B-04`, `05`) | Partial functional analogy; not equivalent legal instruments |
| Office recruitment | Sortition and elections, `dokimasia` (`R1A-03`, `09`) | Elective senior magistracies, legal status constraints (`R1B-02`, `04`) | Contrast, not identical selection mechanisms |
| Office control | Bounded custody, specialized boards (`R1A-05`, `08`) | Collegiality and tribunician `intercessio` (`R1B-02`, `03`) | Different trigger and effect |
| Court/jury composition | Jury allocation and ballots (`R1A-12`) | Specific *repetundae* panel/records (`R1B-16`, `17`) | Similar integrity question, different systems |
| Prior screening | `dokimasia` (`R1A-09`) | Status and eligibility restrictions in selected R1B material | Asymmetrically attested; no Roman universal twin inferred |
| Ex-post control | `euthynai`, accounts, potential courts (`R1A-10`, `20`) | Law-specific recovery and provincial exaction claims (`R1B-15`–`18`) | Partial analogy; differing claimants/jurisdiction |
| Fiscal authorization | Boards, treasury/financial records (`R1A-08`, `17`, `18`) | Senate financial steering, quaestors (`R1B-05`, `06`, `12`) | Separate initiation, disbursement and accounting tasks |
| Administrative continuity | Clerks, records, inscriptions (`R1A-14`, `17`, `18`) | Paid `scribae`, `apparitores`, aerarium records (`R1B-11`, `12`) | Similar continuity problem; differing staffing model |
| External execution | Liturgies/project supervisors (`R1A-15`, `17`) | Censor contracts, `publicani`, provincial delegation (`R1B-08`–`10`, `14`) | Private burden transfer, different legal economy |
| Public transmission | Inscribed laws/decrees (`R1A-14`, `21`) | Bronze edict, local notices, bilingual decree (`R1B-21`, `22`) | Similar communication question; costs not comparable |
| Regime failure | 411/404 oligarchic coups; 403 return (`R1A-16`) | Extraordinary powers, elite capture and civil war (`R1B-07`, `23`) | Both experienced breakdown; causal rank unresolved |

The companion CSV contains 19 individually traceable comparisons, including non-matches, not merely the 11 displayed headline functions.

---

## 4. Workflow comparison: five paths without fictitious equivalence

### CW1 — Proposal to authorized action

**Athens:** Council and rotating presiding arrangements schedule or prepare agenda items; the Assembly decides within its competence. The Council's filtering role is a workflow boundary, not an independent supremacy clause. *Ath. Pol.* 43–45 and R1A §5 W1.

**Rome:** Appropriate magistrate or tribune initiates/convenes and may use Senate consultation; a citizen voting assembly or another designated office acts where its jurisdiction requires. Polybius VI.14–16 and R1B §5 W1. Voting by classes/tribes and agenda rights limit the analogy to an Athenian mass Assembly.

**Shared question (E4):** Which actor can introduce, authorize, stop and execute a proposal? **Non-equivalence:** Athenian *probouleusis* is not identical to a Roman *senatus consultum*, and Senate advice must not automatically be labeled a modern binding law.

### CW2 — Recruitment, custody, substitution, and continuity

**Athens:** Selecting or scrutinizing a new councillor/official is separate from performing the role. Prytany rotation and one-day custody distribute sensitive control; recurring replacement creates continuity demand met by documents and clerks. *Ath. Pol.* 43–44, 55; R1A `03`–`06`, `09`, `14`.

**Rome:** Consular annuality/collegiality limits some political tenure; quaestorian `scribae` and other paid assistants can maintain administrative work across political turnover. R1B `02`, `11`, `12`; Oxford OCD *apparitores*.

**Shared question (E4):** How does an institution preserve records and authority boundaries when officers change? **Non-equivalence:** one-day Athenian custody is not a Roman consul's annual `imperium`, and documentary continuity is not a guarantee that all records survive.

### CW3 — Funding, execution, and auditability

**Athens:** Specific supervisors/secretaries track Parthenon construction transfers and expense items; a separate Delos sacred account tracks receipts and liabilities through multiple years; these are unlike a comprehensive city budget. R1A `17`, `18`.

**Rome:** Polybius describes Senate finance constraints on commanders and public contracts tendered through censors, while quaestorian personnel record public funds. R1B `05`, `06`, `08`–`12`.

**Shared question (E4):** Who approves spending, who controls funds, who supplies, who maintains evidence, who benefits? **Non-equivalence:** a Roman revenue lease is not a Greek `leitourgia`, and a bronze law is not a fiscal ledger.

### CW4 — Grievance, jury, remedies, and escalation

**Athens:** `dokimasia` before office, `euthynai` and financial account checks afterwards, some case referrals to popular courts. Nikophon's law (375/4) assigns **under-ten-drachma** matters to officials and **over-ten-drachma** matters to court; exact boundary treatment at ten and offense-specific details remain dependent on translation/reading. R1A `09`–`12`, `19`.

**Rome:** *Lex (Acilia?) repetundarum* (123–122) defines specific processes for alleged improper exactions, selection/publication of jurors, testimony and restitution. The text is fragmentary. R1B `15`–`18`.

**Shared question (E4):** How are claims routed to competent decision makers, and how are records and remedies maintained? **Non-equivalence:** `euthynai`, `graphe paranomon`, `intercessio` and *repetundae* must not be collapsed into one generalized appeal or veto primitive.

### CW5 — Central order to local actors and constitutional stress

**Athens:** The Eukrates law (337/6 BCE) prescribes two posted stone copies for a law responding to tyranny and an appropriation for their inscription; the 411 and 404/3 coups illustrate the limits of procedure under coercion. R1A `16`, `21`.

**Rome:** The 186 BCE local copy of the Bacchanalian edict orders publication and sets specific notice and completion time conditions; the 78 BCE Asclepiades decree involves translated/bilingual record and proposed provincial correspondence. R1B `20`–`22`. The coercive substance of Bacchanalian repression is **not** a transferable governance norm.

**Shared question (E4):** How does a decision remain intelligible and enforceable at a distance and under political stress? **Non-equivalence:** the two laws have very different substantive and moral character; the Athenian publication allocation and Roman deadlines are not comparable numerical costs.

---

## 5. Dated documentary comparison: nine witnesses, no numeric league table

| Dossier ID | Date BCE | Evidence of actual process | Explicit quantity or value | Invalid comparison to prevent |
|---|---|---|---|---|
| `A EPI-01`: Parthenon `EM 5223 / IG I³ 446` | 437/6 object; 447/6–433/2 account series | Project supervisors, clerks, expense/receipt records | No full administration cost | Construction spending != council overhead |
| `A EPI-02`: Delos `AIUK 3 no.3 / I Délos 98` | 377/6–374/3 | Multi-period sacred account, interest, rent, arrears | First account *receipts* 8 talents + 4,644 drachmas + 2½ obols | Sacred receipts != Athens state operating budget |
| `A EPI-03`: Nikophon `AIO 819 / RO 25` | 375/4 | Coin inspection and specific small-case routing | 10 drachmas as jurisdictional threshold | Threshold != processing expense |
| `A EPI-04`: `IG II³ 1 306` | 343/2 | Council to Assembly notice; award after accounts | Inscription appropriation **20 or 30 drachmas**, editorially uncertain | Neither award amount nor uncertain appropriation is a stable unit cost |
| `A EPI-05`: Eukrates `IG II³ 1 320` | 337/6 | Anti-tyranny enactment and prescribed public display | **20 drachmas** earmarked for two stone inscriptions | Publication line item != legislative cost |
| `B R1B-EPI-01`: Tiriolo bronze `CIL I² 581` | 186 | Senate-permission process and local notice | **100 senators** for specified matter; **3 market days** notice; **10 days** compliance | Procedural quantities != cost; coercion non-transferable |
| `B R1B-EPI-02`: *Lex repetundarum* | 123–122 | Juror selection, testimony, recovery records | **50 jurors** in one context; **10,000 sesterces** contingent fine | Sanction and juror count != court budget |
| `B R1B-EPI-03`: *Lex agraria* | 111 | Tax/lease/tenure duties | Revenue and liability terms | Tax owed != collection cost |
| `B R1B-EPI-04`: Asclepiades bilingual decree | 78 | Restored documentary transmission and provincial instructions | No measured processing cost | Financial privilege != administrative expense |

**Caveat:** EPI identifiers identify the earlier study dossiers, not a combined archaeological catalog of objects. Restorations and selective survival are in the two source reports. The ancient texts' violent/exclusionary provisions are documented as history only.

---

## 6. Institutional overhead: accounting without numerical invention

### 6.1 Six non-interchangeable quantities

| Dimension | Athens evidence | Rome evidence | Comparative interpretation |
|---|---|---|---|
| Treasury cash outlay | Attendance pay, public contracts and an earmarked publication line | Clerks and appropriations, where attested, without full cost schedule | A public outlay is not necessarily a net social resource loss; do not compare cash flows across currencies |
| Private financed obligations | Liturgies and particular public obligations | Contractors, guarantees, local collection tasks | Transfer of fiscal burden may expand private resources used |
| Real labor and materials | Jurors, clerks, stone cutters, selection equipment | Clerks, messengers, contractors, archive work | Cost requires labor/price/time data, not merely number of institutions |
| Participation/opportunity cost | Travel and lost work for meetings, jury or office service | Citizen voting travel, campaign/political office duties, provincial distances | Unmeasured and unevenly distributed; not captured by salary data |
| Coordination/control cost | Agenda, selection, audits, trial procedure | Senate–magistrate dependencies, veto, contracts, jurisdictional disputes | Controls can raise observed expense while reducing unobserved losses |
| Failure and extraction | 411/404 coups, slavery, tribute burdens | Civil wars, colonial extraction, provincial abuse | Welfare, coercion and contingent losses cannot be assigned from surviving procedure alone |

**Important correction to a tempting cost identity:** R1A and R1B present broad *research-category* accounting equations. However, direct addition of `treasury payments + private payments + opportunity costs + coordination/control costs + expected failure` could **double count** wages and transfer payments. Thus R1C uses a **three-ledger frame** instead of producing one aggregate figure:

1. **Cash-flow ledger (`F`):** record payer, recipient, direction, date and currency, distinguish transfers, tax liabilities, sanctions and procurement expenses.
2. **Real-resource ledger (`R`):** record labor/time, materials, transport and scarce capital; price or shadow-price only where evidence exists; eliminate overlap where components are embedded in others.
3. **Risk/distribution ledger (`D`):** separately describe who faces coercion, expropriation, procedural exclusion or unobserved losses; do not turn injustice into an arbitrary optimization scalar.

For a **defined** institution and observation period, real resource consumption could in principle be expressed as:

\[C_{\mathrm{real}}(p,t) = \sum_{k \in K(p,t)} q_k(p,t) \cdot \pi_k(p,t)\]

where quantities `q_k`, nonoverlapping resource categories `K`, and valuation `π_k` would require historical data not currently collected. **This is an analytic proposal, not a known Athenian or Roman cost equation.** Fiscal outlay `F` is **not** simply added to `C_real`; it is a separate view over some of the same underlying flows. Neither case has enough observations to populate it here.

### 6.2 Specific quantitative comparisons rejected

- `20 drachmas` for two Eukrates law inscriptions is a **dated appropriation**, not the cost of getting a law approved, and there is **no paired Roman inscription cost** in these dossiers.
- `10 drachmas` under/over procedural case routing at Athens measures **claim value**, not budget; `100 senators` Rome measures a **quorum in one permission process**, not equivalent caseload throughput.
- `3/5/6/9 obols` in a particular fourth-century Athenian pay snapshot are **nominal rates for different activities**; none supplies attendance totals or Roman matched salary costs.
- `10,000 sesterces` in a Roman juror-sanction provision is a **contingent penalty**, not an expense or average case outcome.
- A Roman tax-farm contract price or an Athenian sacred-treasury receipt measures **fiscal obligation/revenue**, not administrative overhead.
- The costs of suppression, civic exclusion, compelled labor and imperial extraction **must not be treated as accounting savings**.

### 6.3 Why neither 'fewer officeholders' nor 'more procedures' proves efficiency

Large Athenian juries and numerous annually chosen bodies could look bureaucratically heavy. But sparse Athenian permanent officeholders do not imply low total cost once citizen labor, meetings, recordkeeping and private obligations are counted. Conversely, Roman reliance on a narrower magistrate class, staff and contractors could look administratively lean in Rome proper while hiding contracts, provincial execution, communication, extraction, corruption and monitoring costs. No source here defines a comparable output unit such as an error-free adjudication, a verified public work delivered, or a law effectively implemented.

**No observed counterfactual:** Both historical records describe realized practices, not experimental comparisons against an equally situated alternative institutional constitution. A causal claim such as 'sortition lowers administrative expense' or 'Senate centralization reduces decision latency' is **unqualified**.

---

## 7. Five critical non-equivalences that block premature abstraction

1. **`dokimasia` ≠ Roman electoral eligibility ≠ competence certification.** Qualification in a social status system is not a general proof of professional ability.
2. **`euthynai` ≠ Roman `intercessio` ≠ extortion prosecution.** Review after office, intervention during action, and statute-based recovery are temporally/jurisdictionally distinct.
3. **`probouleusis` ≠ `senatus consultum`.** The Athenian Council and Roman Senate differ in composition, source of legitimacy, agenda powers and relation to assemblies.
4. **Greek `leitourgia` ≠ Roman `publicani`.** The first can be a compulsory affluent-person service obligation, the second a fiscal/contractual business arrangement; neither is a proof of cost-saving outsourcing.
5. **Athenian citizen rotation ≠ Roman annual `imperium`.** Term limitations and collegial limits address different offices and risks; Athens also elected some offices, while Rome had non-elective personnel.

These are *non-isomorphism findings*, not claims that no generalizable design question could ever be formulated.

## 8. Failure, legitimacy and excluded stakeholders

**Athens:** The oligarchic takeovers of 411 and 404/3 BCE and democratic recovery after 403 show procedures do not self-enforce against intimidation or military coercion. A 337/6 law sought to protect the democracy but its punitive language and presumed deterrent effect are not software transfer evidence.

**Rome:** Elite capture, violence, extraordinary authority, extended commands, provincial exactions and the fall of Republican government demonstrate how conditions can overwhelm nominal coordination checks. Polybius's constitution is in part an explanatory/idealizing argument, not a warranty against later breakdown.

**Both:** Formal membership did not cover all who paid the political and economic costs. Cost incidence, civic standing and human rights must remain analytically visible without suggesting ancient exclusionary norms as modern design features. Claims about which case had higher political quality cannot be defended from these source bundles alone.

## 9. Implications for LFR preservation, not Gerbil implementation

The evidence supports **preserving questions and relationships** without committing to a software architecture:

- `authority`: which organ may initiate, authorize, inspect, interrupt, and enforce under a dated law and specified jurisdiction?
- `documentation`: which statement is primary witness, later edited translation, author interpretation or modern analysis?
- `continuity`: what records and assigned staff survive turnover, and with what documented limits?
- `burden_incidence`: who pays, who contributes labor, who benefits, who is excluded, and what is the reference population?
- `escalation`: what event, value threshold or jurisdiction triggers transfer to another decision maker?
- `failure`: what external coercion, institutional capture or record loss can defeat apparently sound procedures?

These are **research ontology prompts**, not approved Gerbil types, API schemas, proofs, policy rules, constitution clauses, or performance guarantees. There is no requirement for multiple consuls, Senate, Comitia, an agent voting system, token budgets or a specific LLM product. A future Gerbil specialist would require separate formal semantics, versioned evidence, permission boundaries, testing and implementation approval.

---

## 10. Comparative research gates and disposition

| Gate | Requirement | Current status |
|---|---|---|
| `R1C-G1` | Read both complete original reports and companion ledgers | **PASS**: 2 reports, 2 candidate ledgers, 2 inscription dossiers, hashes recorded |
| `R1C-G2` | Explicitly preserve historical chronology and document type | **PASS for this revision**, source case chronologies remain partially unresolved |
| `R1C-G3` | Pair mechanisms only at defensible function scope; record non-matches | **PASS at source-bound level**, 19 ledger rows with relationship/caveats |
| `R1C-G4` | Verify dated direct inscriptions and edited-restoration limits | **PARTIAL**, nine selected/edited records; no full physical/critical-edition collation |
| `R1C-G5` | Comparable fiscal/social overhead with matched denominators and cash-flow de-duplication | **BLOCKED**, no common cost denominator or totals |
| `R1C-G6` | Causal inference of relative effectiveness, speed, corruption avoidance or net saving | **NOT ESTABLISHED** |
| `R1C-G7` | Audit non-transferable ancient violence and political exclusion | **PASS at screen level**, more historiographic analysis possible |
| `R1C-G8` | Independently close R1A/R1B gates before archive seal | **BLOCKED**, R1A v0.2 and R1B v0.1 both unsealed |
| `R1C-G9` | Reject any automatic promotion to common Gerbil foundation | **PASS**, research-only and implementation unqualified |

### Qualified judgments and next bounded actions

1. **Preserve** R1C v0.1 and its exact comparison ledger as a preliminary review; no claim of completed archival seal.
2. **Reconcile** the unfinished R1A chronology/epigraphy/overhead gates and archive its three artifacts in the repo if separately authorized.
3. **Revisit** the R1B epigraphic restorations, contract/tax-farming evidence, staff cost and provincial accounts; include independent adverse scholarly interpretations rather than extending Polybius into later crises by default.
4. **Perform a source-critical cross-witness review**, separating individual clauses documented by an inscription from period-general institutional structures reconstructed through historians.
5. **Only then** consider whether a stable cross-case *mechanism candidate registry* is warranted. These 19 rows are comparisons, not promotion votes.

**Research status:** `LFR_R1C_V0_1_SOURCE_BOUND_COMPARATIVE / 19_COMPARISONS / 21_ATHENS_CANDIDATES / 23_ROME_CANDIDATES / 9_SELECTED_DOCUMENTARY_WITNESSES / OVERHEAD_UNQUANTIFIED / CAUSAL_CLAIMS_NOT_ESTABLISHED / R1A_R1B_UNSEALED / NO_GERBIL_IMPLEMENTATION`.

---

**End of R1C v0.1 source research edition.** Neither source document was edited, no software was generated, and no repository writes were requested or performed.
