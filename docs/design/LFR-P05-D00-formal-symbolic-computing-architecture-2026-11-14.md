# LFR-P05-D00 | Symbolic Computation & Interactive Worlds / Formal & Symbolic Computing

**Document class:** Source-grounded specialist detailed-design proposal  
**Date:** 14 November 2026  
**Programme:** Lisp Foundation Reserve (LFR)  
**Edition:** P05 — Symbolic Computation & Interactive Worlds  
**Design slice:** D00 — Formal & Symbolic Computing  
**Design identity:** Previously planned as P11-D01; canonical identifier after the approved reindex is **P05-D00**  
**Primary design language:** Gerbil Scheme for typed symbolic IR, reference interpreters, finite search, rewriting, proof/claim envelopes and solver orchestration; specialized independently qualified SMT/proof engines for selected workloads  
**Repository context:** `vietcong73/alien-works`, branch `audit/lisp-foundation-reserve`; path `docs/design/LFR-P05-D00-formal-symbolic-computing-architecture-2026-11-14.md`  
**Status:** `SOURCE_GROUNDED_DESIGN_PROPOSED / 80_FUTURE_TESTS / 12_FUTURE_GATES / 30_INVARIANTS / UNIMPLEMENTED / RUNTIME_UNQUALIFIED / DOCUMENT_PUBLISHED_TO_GITHUB`  
**Publication:** Owner-approved publication of this design document to `docs/design/` on `audit/lisp-foundation-reserve` on 16 November 2026. Gerbil implementation, native solver execution and external application deployment require separate authorization.

> **Design decision:** P05-D00 is an independently usable **Gerbil formal/symbolic computing specialist**. It models typed terms, binder-safe substitution, semantics-preserving rewriting, unification/relational search, finite constraint checking, state-space exploration, synthesis and evidence-scoped verification. A small finite reference core establishes exact oracles; solver backends and proof checkers attach through explicit capability ports. The validity of a proof claim depends on its *logic, assumptions, domain, translation, checker and complete evidence*, not on a solver's marketing label.

## 0. Problem, practical product and boundaries

**Research question:** Can a Scheme-native symbolic system support everyday programming-language analysis, constraint solving, finite transition verification and bounded synthesis while clearly separating computation, satisfiability, validity, reachability, soundness, completeness and deployment authority? Can exact reference algorithms and independently checked evidence guide job-dependent backend selection?

**First useful product:** `SymbolicProofLab`, a local Gerbil research tool with four small executable reference targets, proposed here for later implementation:

1. **FiniteLogicLab:** type-check Boolean formulas; enumerate every finite valuation; return concrete satisfying models or an exhaustive unsatisfiability witness.
2. **RewriteAndUnifyLab:** normalize typed arithmetic terms with a terminating rule profile; compare independent evaluations; unify first-order terms with occurs-check and constrained budgets.
3. **TinyProtocolLab:** explore the complete reachable graph of a two-party claim protocol; prove a finite-state safety invariant or return the shortest counterexample trace.
4. **GrammarSynthLab:** enumerate a finite candidate grammar, test each candidate against a complete truth-table specification and return the qualified grammar-relative solution set.

**Capability families:** first-order symbolic terms, typed expression evaluation, algebraic/Boolean rewriting, normal forms, finite-domain constraints, relational programming, explicit-state model checking, bounded symbolic model checking, proof objects/counterexamples, query solving, proof checking, synthesis and explainable symbolic analysis. Later profiles may include e-graphs, Datalog, CHCs, richer arithmetic, inductive invariants, theorem-prover bridges and SMT proof formats.

**Ownership:** D00 owns the semantics and validity boundaries of its own formal languages, reference solvers, proof/checker interfaces, statement-to-model translation and evidence. D00 can *analyze* a consumer's model or certificate but does not own the consumer's real-world system, host decisions or actions. P03-D01 owns behavioral DSL compiler/runtime semantics; P03-D02 owns historical lineage/synthesis; P05-D01/D02/D03 own game-world rules, scenes and generation; P06-D03 owns control feasibility/admission; P07-D01 owns numerical simulation; P07-D02 owns experiment registration/qualification; P02-D02 owns tool authorization. K0 supplies common identity/version/result envelopes and K1 is opt-in.

**Standalone acceptance:** the finite Gerbil reference must compile and run fixture A–D with no game engine, graphics package, RL learner, control runtime, P03–P07 implementation, network daemon, solver binary, Guile runtime or K1 module import. A model consumer supplies a separately versioned adapter if it wants to reuse D00.

### 0.1 Five distinct scientific/engineering claims

| Claim | Meaning | Minimum evidence | Scope ceiling |
|---|---|---|---|
| `WELL_TYPED` | Source and IR satisfy the declared grammar, sorts and binding rules | Type derivation / complete checker trace | That syntax and logic profile only |
| `WITNESS_VALID` | A concrete assignment or trace satisfies the *original* statement and assumptions | Independent exact evaluator and statement-lock check | Named statement, domain, interpretation |
| `FINITE_EXHAUSTIVE` | Every assignment or reachable state of a declared finite model was covered | Complete enumeration bound, visited-state proof and counts | That exact finite universe / transition system |
| `PROOF_CHECKED` | A checker accepted a proof under a specified calculus and assumptions | Full proof artifact, supported rule coverage, checker version and trusted core | The translated theorem and checker trust boundary |
| `TASK_QUALIFIED` | An implementation is correct and efficient for a named workload | Exact oracle, tests, resource measurements and failure cases | Backend/version/hardware/budget/logic profile |

**Validity dual:** for a closed assumption set `A` and property `P`, checking validity may be reduced to checking unsatisfiability of `A ∧ ¬P`, under the *same* theory and semantics. A solver's `SAT`, `UNSAT` and `UNKNOWN` are reports; a verified witness/proof requires separate checking where claimed.

## 1. Research and implementation evidence ledger

Evidence grades: `STANDARD` normative specification; `OFFICIAL_DOC` maintainer documentation; `SOURCE_AVAILABLE` inspectable public implementation (not executed here); `LFR_DESIGN` earlier approved design documents; `RESEARCH` formal technique; `PROPOSED` a new D00 mechanism. This review studied official descriptions and interface semantics; it did not build or run the listed external projects.

| Source / evidence grade | Concrete mechanism | Design transfer | Qualification or limitation |
|---|---|---|---|
| [Gerbil Guide and pattern matching](https://gerbil.scheme.org/guide/intro.html), [macro reference](https://gerbil.scheme.org/reference/gerbil/prelude/macros.html) (`OFFICIAL_DOC`) | Pattern matching, syntax-case, hygienic macros, module abstractions | Scheme DSL over validated data IR and source-located errors | Macro expansion executes trusted code; exact Gerbil behavior needs toolchain-pinned tests |
| [Rosette guide](https://docs.racket-lang.org/rosette-guide/ch_getting-started.html), [solver interfaces](https://docs.racket-lang.org/rosette-guide/sec_solvers-and-solutions.html) (`OFFICIAL_DOC`, `SOURCE_AVAILABLE`) | Symbolic virtual machine, symbolic values, constraint stack, solver-aided verification/synthesis | Symbolic execution and solver query contracts as *separate* profiles | Racket/Rosette runtime and semantics do not transparently transfer to Gerbil |
| [PLT Redex](https://redex.racket-lang.org/main-forms.html) and [reduction relations](https://docs.racket-lang.org/redex/Reduction_Relations.html) (`OFFICIAL_DOC`) | Language grammars, judgments, reduction relations, test/stepper | Finite operational-semantics reference and counterexample-oriented tests | Testing a semantics model does not prove correspondence to compiled production code |
| [miniKanren](https://minikanren.org/) (`OFFICIAL_DOC`, `SOURCE_AVAILABLE`) | Minimal relational primitives, unification and interleaved search | First-order unifier plus bounded relational query reference | Fairness depends on scheduling; delayed goals, occurs-check and completeness require a named profile |
| [SMT-LIB 2.7](https://smt-lib.org/language.shtml) (`STANDARD`) | Common syntax, logics, sorts, assertions, push/pop, sat/model/proof options | Typed translation and versioned SMT query manifest | Theory-specific operations and solver option support must be checked individually |
| [Z3 guide: commands](https://microsoft.github.io/z3guide/docs/logic/basiccommands/) and [quantifiers](https://microsoft.github.io/z3guide/docs/logic/Quantifiers/) (`OFFICIAL_DOC`) | SAT/UNSAT/UNKNOWN, models, incremental queries; incomplete general quantifier reasoning | Broad SMT candidate with explicit unsupported/unknown cases | Solver claim cannot be silently upgraded to independently checked proof |
| [cvc5 proof documentation](https://cvc5.github.io/docs/latest/proofs/proofs.html) and [Alethe output](https://cvc5.github.io/docs/cvc5-1.4.2/proofs/output_alethe.html) (`OFFICIAL_DOC`) | Proof rules, external Alethe format and supported theory classes | Proof-generating SMT adapter, exact proof/assumption binding | Output coverage and exact external-checker compatibility vary by release/theory |
| [Carcara checker](https://ufmg-smite.github.io/carcara/) (`OFFICIAL_DOC`, `SOURCE_AVAILABLE`) | Independent Alethe proof checker and elaborator | Optional proof-checking adapter with explicit `VALID/INVALID/HOLEY/UNSUPPORTED` handling | A proof containing unverified holes cannot be claimed fully checked |
| [Soufflé Datalog](https://souffle-lang.org/docs/home/), [language](https://souffle-lang.org/datalog-language) (`OFFICIAL_DOC`, `SOURCE_AVAILABLE`) | Typed Horn clauses, stratified negation, semi-naive fixed-point compilation | Optional finite relational fixed-point engine and large-domain backend | Syntax/theory extensions alter the fixed-point guarantees |
| [`egg` e-graphs](https://docs.rs/egg/latest/egg/) (`OFFICIAL_DOC`, `SOURCE_AVAILABLE`) | Equality saturation and e-class congruence/rebuilding | Optional rewrite optimization; independent extraction cost and explanation | Cost-optimal extraction is relative to declared cost model and admitted rewrites |
| [Apalache](https://apalache-mc.org/docs/apalache/index.html) (`OFFICIAL_DOC`) | Bounded symbolic checking using SMT, compared with explicit TLC | Optional finite/bounded model-checking backend after translation qualification | Bounded safety result does not establish unbounded liveness |
| [SyGuS 2.1](https://sygus-org.github.io/language/) (`STANDARD`) | Grammar-constrained synthesis and semantic constraints | Versioned grammar and bounded synthesis profile | Grammar incompleteness and bounded search ceiling remain explicit |
| [Lean 4 language reference](https://lean-lang.org/doc/reference/latest/), [trusted kernel FAQ](https://lean-lang.org/faq/) (`OFFICIAL_DOC`) | Proof term checking under expressive type theory | Optional proof-term/checker interoperability profile | No Lean kernel is embedded in the baseline Gerbil reference |

**LFR grounding:** [K0](LFR-K0-D01-gerbil-meta-foundation-minimal-contract-kernel-2026-11-13.md), [K1](LFR-K1-D01-opt-in-generalized-mechanisms-detailed-design-2026-11-13.md), [P03-D01](LFR-P03-D01-semantic-state-dsl-detailed-design-2026-11-12.md), [P03-D02](LFR-P03-D02-branching-causal-reversibility-design-2026-11-13.md), [P05-D01](LFR-P05-D01-spacetime-decision-causal-consequence-design-2026-11-13.md), [P06-D03](LFR-P06-D03-control-autonomous-systems-architecture-2026-11-13.md), [P07-D01](LFR-P07-D01-scientific-physical-simulation-architecture-2026-11-14.md), [P07-D02](LFR-P07-D02-experimental-research-infrastructure-architecture-2026-11-14.md), and the [edition reindex record](LFR-specialist-edition-reindex-2026-11-14.md). These are **design context**, not installed dependencies or executed proofs.

**Source pinning before implementation:** record upstream repository commit/release, exact documentation edition, SMT-LIB version, solver language/logic, checker release, proof format, operating system and compiler/toolchain. For newly generated code, lock build flags, word size, numeric semantics and canonical AST grammar.

## 2. Architecture and ownership closure

```text
  Formal/Symbolic client: DSL | model | property | synthesis task
                |
        versioned public query contract
                v
 +-------------- P05-D00 GERBIL CORE -----------------+
 | typed AST / names / binder-safe substitution        |
 | exact evaluation / rewriting / unification          |
 | finite constraints / reachable-state enumeration     |
 | formula translator / local proof & witness checker  |
 | budgeted grammar search / trace + qualification     |
 +------------------------+----------------------------+
                          | declared capability ports
        +-----------------+-----------------+
        |                 |                 |
   SolverPort        ProofCheckPort    Persistence/TracePort
        |                 |                 |
 local finite /       local exhaustive /  local fixtures /
 Z3 / cvc5 /          Carcara /           optional P04-D01
 further solver       proof assistant      evidence store
        |
      optional application integrations:
      P03 / P05 interactive world / P06 control / P07 science

 K0: shared identity/result vocabulary; K1: selected mechanisms only
```

**Architecture rule:** the Gerbil core uses K0's *semantic contract vocabulary* plus its own data definitions and reference algorithms. A thin K0 compatibility shim may be used in implementation; design independence is tested without importing any other specialist package. K1 graph/rewrite/constraint mechanisms, if eventually qualified, are optional alternatives, never extra hidden owners of P05-D00 semantics.

### 2.1 Ownership matrix

| Concern | D00 owns | External owner / integration contract |
|---|---|---|
| Formal statement and logic | Sorts, interpreted functions, axioms, well-formedness and scope | Domain supplies faithful model and claims |
| Symbolic execution | Defined subset of expression IR and bounded semantics | P03-D01 supplies behavior artifacts through a checked translator |
| Finite verification | State encoding, transition relation, property oracle, exhaustive counterexamples | P05-D01 world and P06-D03 control retain domain truth and admission |
| Proof checking | Checker contract, supported calculus, proof-binding and verdict | Backend owns specific solver/prover execution and its validated proof output |
| Causal history | Proof reference only | P03-D02 retains ancestry, reconstruction and N-ary synthesis |
| Durable evidence | Evidence envelope and optional adapter | P04-D01 may provide authoritative durable storage on selection |
| Experiment campaigns | Per-query execution reports | P07-D02 owns study protocol, cross-run comparison and publication |
| External effect | Analysis results only | P02-D02 and domain host retain authorization and real effects |

### 2.2 Core capability ports

```text
SolverPort.check(query_lock, resource_profile)
  -> SAT(model_ref) | UNSAT(proof_ref_optional) | UNKNOWN(reason) | ERROR(details)
SolverPort.supports(logic, sorts, quantifier_profile, proof_format)
  -> QualifiedCapability | Unsupported
ProofCheckPort.check(statement_lock, artifact, calculus_lock)
  -> CHECKED | INVALID(counterexample_or_step) | HOLEY(steps) | UNSUPPORTED | UNKNOWN
TransitionPort.next(state_ref, action, model_revision)
  -> TransitionOutcome[] | Partial | Rejection
TracePort.write(anchor, step, source_ref) -> TraceRef | Error
ArtifactPort.commit(bytes, metadata, durability_profile)
  -> CommitReceipt | Unknown
```

**Port admissibility:** capabilities are closed lists, tested on positive/negative examples. `SolverPort` is not automatically permitted to invent functions, resolve unspecified interpretations, modify the statement, or execute a generated program. Separate serialization validation, process limits and host policy apply to external native/binary adapters.

**Logic/translation locks:** a query records exact source AST digest, normalized AST digest, translation rules and version, background theory, solver logic, axioms, assumptions, quantifier and domain interpretation, model-completion policy and proof checker. No numeric or logical conversion is implicit.

## 3. Typed symbolic IR, hygiene and canonicalization

### 3.1 Typed term language

```text
Sort = Bool | Int | Rat | BitVec(width>0) | FiniteEnum(values[]) |
       Product(sorts[]) | UninterpretedSort(name, revision)
Term = Literal(sort, value)
     | FreeVar(name, sort, scope_ref)
     | BoundVar(index, sort)                # de Bruijn bound reference
     | App(function_ref, typed_terms[])
     | Ite(condition, then_term, else_term)
     | Let(bindings[], body)
     | Quantifier(kind, binder_sorts[], body, domain_profile)
Formula = Term : Bool
TheoryProfile = signature + axioms + exact operator semantics + logic_version
```

**Operator table:** `and`, `or`, `not`, `=`, `ite`, exact integers/rationals and fixed-width bit-vectors receive different typing and evaluation rules. `BitVec(8)` addition wraps modulo 256. Integer arithmetic is unbounded in the mathematical IR even if backend integers are machine-limited; a port must reject unsupported width/range. Real/IEEE floating-point semantics require a separately named sort and theory profile, not a silent reinterpretation of `Rat`.

**Canonical value identity:** canonical S-expression/byte serialization includes sort, function identity, binder convention, variable scope, theory and normalization revision. Alpha-equivalent binders may share a normalized form, but free variable renaming changes identity unless an explicit mapping is provided. An AST digest is a pointer, not a semantic-equivalence proof.

**Scheme hygiene boundary:** trusted developer macros emit typed data AST; untrusted input is read as bounded data, parsed and validated without `eval`, dynamic module import or executable macro expansion. Generated Gerbil source is an independently authorized compiler output, not a default proof mechanism.

### 3.2 Substitution, instantiation and captures

For a binder with de Bruijn indices, substitution shifts free bound indices when crossing binders, and alpha normalization follows an exact capture-avoiding rule. Validate well-scopedness before rewriting. A nontrivial test replaces a free `x` with a term referencing a binder; naive textual substitution fails, capture-avoiding substitution preserves meaning.

**Term normalizer contracts:** parse -> type-check -> desugar -> canonicalize -> hash -> evaluate/translate. Every transformation carries input/output sorts and a named semantic preservation rule or a bounded differential oracle. Shared common-subexpression hash-consing is an optimization only if identity/evaluation semantics remain unchanged.

## 4. Rewriting and equational reasoning

**Baseline:** deterministic, terminating rewrite pass over a finite, declared rule subset, with exact arithmetic identities:

```text
(+ x 0) -> x             ; Int or Rat
(+ 0 x) -> x             ; Int or Rat
(* x 1) -> x             ; Int or Rat
(* x 0) -> 0             ; Int or Rat
(if true x y) -> x       ; any equal-branch sort
(if false x y) -> y
```

**Rule contract:** `RewriteRule {id, revision, lhs, rhs, preconditions, sort_proof, domain, orientation, measure_effect, evidence_ref}`. Conditions are explicit; e.g., `x/x = 1` requires `x != 0` and is not a baseline unconditional rule. Mathematical rational identities cannot be applied without qualification to IEEE floating point (NaN, signed zero and exceptional values change observable behavior).

**Termination witness:** for the baseline, each rewrite decreases a strictly positive syntactic size; if no measure is established, the runtime applies a finite step/fuel budget and returns `PARTIAL_NORMAL_FORM` rather than `NORMAL_FORM_CERTIFIED`.

**Confluence:** multiple applicable rules can produce different normal forms. Test critical pairs and/or qualify a specific deterministic strategy; termination alone does not prove confluence. A canonical-form claim requires a named confluent subset or a separately checked equivalence witness.

**Optional e-graph:** equality saturation grows equivalence classes and extracts a representative according to a versioned cost model, rule budget and congruence invariant. A cheaper expression under one cost model is not necessarily efficient under another; e-graph explanations require evidence checks. The initial finite Gerbil reference does not import `egg`.

## 5. Unification, relations and finite constraints

**First-order unification:** represent substitutions as typed, acyclic maps. The baseline uses occurs-check before binding a variable to a compound term, maintains idempotent normalized substitutions, and resolves compound symbols by arity/signature. Structural mismatch or occurs-check failure returns `NOT_UNIFIABLE`; running out of fuel returns `UNKNOWN_BUDGET`.

**Reference examples:**

```text
unify(X, Pair(Y, 2)), unify(Y, 3) => X = Pair(3, 2), Y = 3
unify(X, Cons(1, X))                 => NOT_UNIFIABLE (finite first-order terms)
```

**Relational search:** `==` (equality goal), conjunction, disjunction, fresh variables, bounded reification and fair/interleaved scheduling are a proposed miniKanren-inspired subset. A complete negative answer needs proof of closure of the relevant search space; a timeout or an infinite branch yields `UNKNOWN_BUDGET`, not `NO_SOLUTIONS`.

**Finite-domain CSP:** a validated variable-to-domain map, constraint list and search ordering define a complete exhaustive enumerator if all domains are finite and every assignment is visited. Distinguish `ALL_SOLUTIONS`, `FIRST_MODEL_ONLY`, `COUNT_ONLY`, and `BOUNDED_PREFIX` policies. Solver performance is measured for the actual job, not ranked by a single test graph.

**Optional Datalog:** monotone finite Horn-clause evaluation uses a least fixed point; stratified negation has an explicit dependency-strata check. The reference computes transitive reachability for finite graphs and compares a slow round-robin fixed point with a worklist/semi-naive candidate. No arbitrary function symbols/unbounded domain expansion in the finite-completeness profile.

## 6. SAT/SMT queries, validity and interpretation

### 6.1 Query lifecycle and status discipline

```text
Parse -> TypeCheck -> Normalize -> SealAssumptions -> SelectLogic
      -> SelectBackend -> Translate -> Submit -> Receive
      -> ParseModel/Proof -> IndependentlyValidate -> ScopedVerdict
```

A `QueryLock` contains `(statement_digest, theory_profile, axiom_set_digest, translation_revision, operator_profile, sort_profile, free_var_scope, solver_version, solver_flags, resource_budget, expected_evidence)`. Backend substitution creates a new execution identity while preserving the source statement. A new interpretation or axiom set creates a different theorem, not another run of the same theorem.

**Four outcome layers** are separate:

| Layer | Example statuses | What is established |
|---|---|---|
| Transport/execution | `SUBMITTED`, `TIMED_OUT`, `CRASHED`, `MALFORMED` | Process and protocol observations |
| Solver report | `SAT`, `UNSAT`, `UNKNOWN`, `UNSUPPORTED` | What the named engine reported |
| Independent checking | `WITNESS_VALID`, `PROOF_CHECKED`, `INCOMPLETE_PROOF`, `MISMATCH`, `NOT_CHECKED` | What the chosen validator independently established |
| Claim admission | `VALID_IN_FINITE_MODEL`, `COUNTEREXAMPLE_CONFIRMED`, `PROVED_IN_CALCULUS`, `UNRESOLVED` | Domain- and evidence-scoped conclusion |

A returned model can be *partial*: uninterpreted functions, arrays, arbitrary quantifiers and model completion need an exact interpretation policy. The local checker checks the **original source formula** with the reconstructed model whenever all functions/sorts are supported. It does not accept an assignment merely because the solver said `SAT`.

For `UNSAT`, the local Boolean/CSP engine may establish a complete finite proof by exact enumeration. A general SMT `UNSAT` needs a trusted proof reconstruction/checker (e.g. a supported, fully checked Alethe derivation) before D00 uses `PROOF_CHECKED`. An unsat core is an explanatory subset of assumptions, **not itself a proof of unsatisfiability**. A solver response of `unknown` remains unknown.

### 6.2 Typed SMT-LIB exchange

**Initial external bridge:** generate SMT-LIB 2.7 only for supported quantifier-free Boolean, integer, rational and bit-vector fragments. Assertions use unique stable names; `push/pop` establish assertion-stack scope. The emitter records exact escaping, serialization and theory-selection rules. Parsing handles structured `sat`, `unsat`, `unknown`, model/value responses and `(error ...)` as distinct messages.

**Example query**, expressed in the concrete SMT-LIB language for one finite Boolean formula:

```lisp
(set-logic QF_UF)
(declare-const a Bool)
(declare-const b Bool)
(declare-const c Bool)
(assert (or a b))
(assert (or (not a) c))
(assert (or (not b) c))
(check-sat)
(get-model)
```

The expected **mathematical** model set has exactly three assignments over `(a,b,c)`: `(false,true,true)`, `(true,false,true)`, `(true,true,true)`. A returned model must be checked against each original clause. This sample does not assert that a solver was actually executed during the design exercise.

**Theory hazards:** signed versus unsigned bit-vectors, overflow, division-by-zero semantics, integer versus real `div`, width-extension, quantified arrays and floating-point rounding require profile-specific checks. When the Gerbil evaluator does not model a theory completely, return `MODEL_CHECK_UNSUPPORTED` rather than pretending to verify it.

**Incrementality:** `push`, `assert`, `check-sat`, `pop` transitions are versioned; a result from a former assertion stack cannot satisfy a new stack. In the local finite reference the assertion-frame stack is persistent/immutable, so undoing a frame cannot accidentally mutate a prior query.

### 6.3 Proof evidence and trust boundaries

```text
StatementRef + AssumptionLock + LogicLock
       | query translation + provenance
       v
 SMT solver -> SAT model | UNSAT proof | UNKNOWN
       |             |
       |             +--> proof parser -> independent checker
       v                                    |
 original-AST evaluator                     v
       |                         calculus-scoped proof receipt
       +----------------------+-------------+
                              v
                   Evidence-scoped disposition
```

**Trust accounting:** a certificate contains its format, calculus, checker implementation/revision, rule coverage, input statement hash, assumptions, theory semantics and trusted/unchecked gaps. `CHECKED_ALL_STEPS` is distinct from `CHECKED_WITH_HOLES`. A failed checker, unsupported proof step, parse error or unchecked theory lemma blocks a proof-verified claim even if solver and checker agree on their final text string.

**Independent double-check:** running two SMT solvers can detect disagreement but does not make either result a formal proof. A separately implemented finite-model evaluator gives strong evidence within its finite scope; a proof-term checker gives a calculus-scoped proof claim. The two products serve different jobs and are not interchangeable.

## 7. Explicit-state and bounded symbolic model checking

### 7.1 Transition-model contract

```text
TransitionSystem {
  model_id, model_revision,
  StateSort, initial_states[],
  step_relation_ref, event_alphabet, fairness_assumptions[],
  invariants[], properties[], enabled_actions,
  canonical_state_encoding, finite_domain_witness_optional
}
ModelRun {
  model_lock, algorithm_ref, exploration_frontier,
  visited_count, edge_count, completeness_status,
  minimal_counterexample_optional, budgets, trace_digest
}
```

`EXPLICIT_FINITE` explores a canonical finite graph by BFS/worklist and records a predecessor path for counterexamples. `BOUNDED_SYMBOLIC` asks whether a counterexample exists within `k` transitions, using the exact unrolled transition relation. `INDUCTIVE_INVARIANT` checks base case and inductive step under a declared invariant strengthening. Each checks a different proposition.

**Finite safety completeness:** if a named finite-state space is closed under transitions and every reachable state is visited, an invariant true on all reachable states holds for the complete finite transition system. If only depth `k` is explored, the correct statement is `NO_COUNTEREXAMPLE_UP_TO_K`, never a global safety proof.

**Liveness:** eventual progress requires fairness and potentially cycle/acceptance analysis. The initial reference qualifies safety and reachability. Liveness checking is a separate profile with its own fairness vocabulary, graph acceptance condition and independent fixtures. A bounded prefix with no deadlock does not establish eventual completion.

### 7.2 Counterexample quality

- A counterexample stores the initial state, every action label, exact successor rule, model revision, property violation, state/revision hashes and minimality method.
- BFS produces a shortest trace **in number of edges** when all actions have unit edge cost; it does not promise shortest wall-clock time or lowest cost.
- Counterexample replay uses an independently coded transition evaluator, preferably different from the state enumerator.
- Spurious traces from abstraction, incorrect translation or overapproximation are marked `COUNTEREXAMPLE_UNCONFIRMED` until concretized and checked.

### 7.3 Logic for temporal specification

The reference recognizes `G P` as an invariant-interpretation *only within a complete state-transition profile*. `F P`, `P U Q` and fairness-sensitive statements require a temporal-logic module; no uncontrolled substitution of finite traces for infinite-time semantics. Optional adapters to TLC, Apalache or another model checker bind the exact input-language fragment and translation.

## 8. Exact reference fixtures and mathematical oracles

### 8.1 Fixture A — `FiniteLogicLab`

**Statement:** `F(a,b,c) = (a OR b) AND (NOT a OR c) AND (NOT b OR c)` over Boolean variables. Exhaustive reference has `2^3 = 8` valuations. Exactly three satisfy `F`:

| a | b | c | F |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

**Oracles:** model set equality with the table; a returned model must satisfy every clause; a deliberately false `SAT` model is rejected. `a AND (NOT a)` has zero satisfying valuations over the two possible assignments to `a`, hence `FINITE_EXHAUSTIVE_UNSAT` within the Boolean domain. A fake `UNSAT` for `a OR b` must be rejected by a concrete satisfying assignment.

**Metamorphic checks:** conjunct permutation must not change satisfying assignments; adding tautological `(or a (not a))` preserves models over the existing variables; a newly declared but unconstrained variable doubles raw valuations and does not change the original projected solution set.

### 8.2 Fixture B — `RewriteAndUnifyLab`

**Terms:** `t = (* (+ x 0) 1)` under `x:Int`; expected normal form `x` under the six baseline rewrite rules. Two rule applications reduce syntactic size, with a named trace for each. Validate on `x = -3, 0, 2` and with the symbolic exact rule-condition proof. A rewrite that changes `x` to `(+ x 1)` is detected immediately for `x=0`. A rule `x -> (+ x 0)` is rejected for baseline *decreasing-size* strategy because it increases the measure.

**Unification:** equations `X = Pair(Y,2)` and `Y=3` lead to a normalized substitution `{X -> Pair(3,2), Y -> 3}`; the equation `X = Cons(1,X)` is rejected by the finite-term occurs-check. A cyclic substitution must not leak into reification, printing or hashing. A deliberately repeated variable in two distinct scopes remains independent.

**Relational fairness case:** one branch produces an infinite recursive delay; a second branch immediately yields a ground answer. Interleaved scheduling should expose the finite answer under a declared step budget that permits its scheduled turn. A depth-first-only implementation is an explicit negative comparator.

### 8.3 Fixture C — `TinyProtocolLab`

**Finite state:** two Boolean flags `(hasA, hasB)`. Initial state `(false,false)`. `claimA` sets `hasA=true` only if `hasB=false`; `claimB` sets `hasB=true` only if `hasA=false`; `releaseA`/`releaseB` clear their own flag when set. The invariant is `NOT (hasA AND hasB)`.

**Correct reference graph:** reachable states are exactly `(0,0)`, `(1,0)` and `(0,1)`. The exhaustive BFS visited count is **3**, and no invariant counterexample exists. Because the full finite domain has only four states and the enumerator exhausts the reachable closure, this is a complete **finite-model** result.

**Mutant transition:** remove `hasA=false` from the `claimB` guard. The shortest counterexample has exactly two transitions:

```text
(false,false) --claimA--> (true,false) --claimB--> (true,true)
```

The violating state must not be counted as safe; a test that loses the action labels, state identity, or fails to replay the trace does not pass. This fixture proves nothing about a real distributed lock, lease, process scheduler or network partition: those systems require a faithful model from their respective owners.

**Bounded negative:** stop BFS at depth 1 under the mutant model. Report `NO_COUNTEREXAMPLE_UP_TO_1` and an incomplete frontier, **not** `FINITE_SAFE`.

### 8.4 Fixture D — `GrammarSynthLab`

**Grammar:** Boolean functions of `(a,b)` with candidates `{a, b, NOT a, NOT b, AND(a,b), OR(a,b)}`. The target specification is the full four-row Boolean OR truth table. All six named candidates are fully evaluated; `OR(a,b)` alone matches all four rows.

**Claim:** `GRAMMAR_COMPLETE_FOR_DECLARED_CANDIDATES` with one verified member. This is not a theorem that OR is the only program in every language. A partial training set missing `(a=0,b=1)` creates candidate ambiguity and must not be treated as complete synthesis. Add an out-of-grammar XOR request to demonstrate explicit `NO_SOLUTION_IN_GRAMMAR`, after checking all six candidates.

**Provenance:** enumerate grammar revision, candidate ordering, canonical AST, truth-table digest, evaluator revision, fuel, complete-coverage witness, solution set and cost function if optimization is selected. A shorter AST under one cost model is not a universal winner.

### 8.5 Optional cross-specialist examples

- **P03-D01 semantics:** an adapter exports a finite `BehaviorSpec` transition abstraction; D00 checks a formal property of that abstraction. The adapter must justify how the abstraction relates to the source behavior.
- **P05-D01 rules:** an authored finite-world rule set yields a state-space model; D00 checks a named world invariant. The world owner retains the decision/admission semantics and can reject an inapplicable proof.
- **P06-D03 control:** a finite invariant-region or controller switch abstraction is analyzed; symbolic safety of a discretized model does not establish continuous dynamics or device safety.
- **P07-D01 science:** symbolic identities over exact rationals can support solver or discretization tests; finite algebraic proof is not physical validation.

No optional example is required for the standalone four-fixture release.

## 9. Bounded synthesis and proof-producing transformations

**Synthesis contract:** `SynthesisTask` binds `GrammarRef`, input/output sorts, specification constraints, sample/proof selection, maximum expression depth, node budget, candidate generator version, evaluator and verification mode. Enumerative synthesis is reference strategy A. SMT/SyGuS and counterexample-guided inductive synthesis (CEGIS) are later candidate strategies B/C after exact source semantics and counterexample validation.

**Distinguish three cycles:**

1. **Example fit:** candidate agrees with currently observed samples.
2. **Counterexample-guided refinement:** a verifier finds and contributes a new counterexample to a revision-locked candidate search.
3. **Full verification:** candidate satisfies the complete finite specification or admits a checked proof in an appropriate logic.

CEGIS completeness is conditional on the grammar, decision procedure and budget. Under `TIMEOUT`, the task returns its explored prefix and best eligible candidates without claiming full grammar exhaustion. `NO_SOLUTION_IN_GRAMMAR` requires complete enumeration or a proof that the grammar admits no solution.

**Code generation:** symbolic source may be lowered to optimized data IR or compiled code only with a separately checked translation relation. A verified high-level identity does not certify generated machine code or floating-point behavior. Compare exact test vectors, differential execution and target-language semantics on qualified profiles.

## 10. Gerbil implementation profiles and namespace plan

| Profile | Runtime owner | First qualified workload | Required evidence |
|---|---|---|---|
| **A — Gerbil finite reference** | Gerbil typed AST, exact evaluator, rewrite/unify, finite enumerator and BFS | Four fixtures, small graphs and finite Boolean constraints | Exact oracle, complete enumeration, trace replay, bounded resources |
| **B — Gerbil with qualified SMT/proof backend** | Gerbil query and claim control; external solver and checker own their algorithms | Larger quantifier-free formulas, supported proofs, fixed-width bit-vectors | Translation parity, witness/proof verification, solver flags, failure and latency |
| **C — Gerbil with specialized formal engines** | Gerbil orchestration, version/claim envelope; selected Redex/Rosette, Datalog, SyGuS, model-checking or theorem-prover service | Domain-specific semantics and complex analyses | Exact interface fidelity, independent source/target oracles and job-specific qualification |

**Selection:** determine required logic and accepted evidence level first; then compare eligible backends for **job-dependent efficiency**, including time, peak memory, proof size, checking time, theory coverage, unknown rate and failure recovery. Native or external acceleration is admitted only if it preserves the required semantics and evidence at acceptable resource cost.

### 10.1 Proposed Gerbil packages

```text
lfr/p05/formal/
  contract/{identity,sorts,types,term,query,claim}.ss
  syntax/{reader,grammar,macros,source-location}.ss
  core/{scope,substitution,alpha,canonical,evaluator}.ss
  rewrite/{rules,measure,normalizer,critical-pairs}.ss
  logic/{unify,relations,finite-domain,datalog-ref}.ss
  verify/{state-graph,bfs,property,counterexample}.ss
  synthesis/{grammar,enumerator,evaluation,solution-set}.ss
  evidence/{witness,proof-ref,checker-result,trace,report}.ss
  ports/{solver,proof-checker,artifact,trace,process}.ss
  adapters/{smtlib-z3,smtlib-cvc5,alethe-carcara,redex,rosette,
            souffle,sygus,model-checker,proof-assistant}.ss
  fixtures/{finite-logic,rewrite-unify,tiny-protocol,grammar-synth}.ss
  tests/{types,rewrites,unify,finite,model,solver,proof,stress}.ss
```

All module paths are proposals, not assertions that compiled Gerbil source exists. A native Gerbil FFI adapter would follow P01-D01's ABI/resource qualification boundary; a subprocess adapter also requires timeout, signal, pipe, argument and cleanup tests. The preferred first external integration is a **restricted SMT-LIB subprocess** with escaped, generated input and zero implicit shell evaluation.

### 10.2 Reference API, behavioral pseudocode

```text
parse_formula(source_data, grammar_ref) -> TypedAST | ParseError
validate_term(ast, theory_ref) -> TypedAST + ValidationWitness | TypeError
normalize(term, rewrite_profile, fuel) -> RewriteTrace + Term | Partial
unify(equations, signature_ref, fuel) -> Substitution | NoUnifier | Unknown
solve_finite(query, domain_lock, budget) -> ModelSet | FiniteUnsat | Partial
check_finite_model(system, property, budget) -> FiniteSafe | Counterexample | Partial
check_external(query, adapter_ref, evidence_policy) -> ScopedSolverDisposition
check_proof(statement_ref, proof_ref, checker_ref) -> CheckReceipt
synthesize(grammar, target, bound, budget) -> CandidateSet + CoverageReceipt
render_report(query_ref, evidence_refs) -> QualificationReport
```

API input/output types and Gerbil syntax will be locked by implementation tests. A complete import graph and CI build must show **P05-D00-A** works without the P05-D01/02/03 world modules or any third-party formal solver installation.

## 11. Resource budgets, failure taxonomy and audit evidence

**Budget dimensions:** input size/depth, AST nodes, binder depth, bit-vector width, finite domain product, rewrite steps, unification trail length, relation answers, frontier/visited states, solver wall and CPU time, memory, proof length, checker steps, parallel workers, emitted artifacts and network/subprocess I/O. Each job declares a resource policy and emits observed consumption against that policy.

**Complexity admission:** enumeration can be exponential in variables, graph exploration exponential in state components, synthesis combinatorial in grammar depth. The system may reject an oversized task *before* allocating or spawning a solver. Partial frontiers and incomplete candidate sets are useful observations if represented honestly.

**Failures:** `PARSE_ERROR`, `SORT_MISMATCH`, `UNBOUND_VARIABLE`, `BINDER_CAPTURE_REJECTED`, `THEORY_UNSUPPORTED`, `REWRITE_NONTERMINATING`, `UNIFICATION_OCCURS_CHECK`, `SEARCH_BUDGET_EXHAUSTED`, `STATE_SPACE_PARTIAL`, `COUNTEREXAMPLE_INVALID`, `MODEL_CHECK_UNSUPPORTED`, `SOLVER_UNKNOWN`, `SOLVER_ERROR`, `PROOF_FORMAT_UNSUPPORTED`, `PROOF_HOLEY`, `PROOF_REJECTED`, `STALE_ASSERTION_STACK`, `TRANSLATION_MISMATCH`, `CHECKER_UNAVAILABLE`, `EVIDENCE_INCOMPLETE`, `ARTIFACT_COMMIT_UNKNOWN`.

**Trace/evidence manifest:** query identity, source and IR hashes, logic and theory, assumptions, declared domains, solver/checker/version/flags, generated query bytes digest, timing/resource profile, model/proof bytes digest, independent checker traces, result scope, timeout/partial frontier, run timestamp and external execution authority. Source/solver logs are diagnostic; immutable artifacts and checked witnesses establish claim lineage. P04-D01 can provide durable storage when selected; the local finite reference retains a self-contained fixture manifest.

**External data and safety:** never load or execute an arbitrary user Scheme program as a *formal specification*. SMT/query input is generated from validated IR, and external solver binaries execute only under authorized host controls. A solver model cannot autonomously authorize filesystem edits, robot actuation, trading, network calls or policy changes.

## 12. Core invariants I01–I30

1. **I01 — Typed construction:** Every admitted term has a derivable sort under an exact theory revision.
2. **I02 — Scope integrity:** Free variables and bound variables cannot be conflated; binder instantiation is capture-avoiding.
3. **I03 — Stable identity:** Serialized canonical nodes bind their sorts, operators, binder conventions and theory/normalizer revisions.
4. **I04 — No executable ingress:** External source data cannot execute Gerbil code or expand arbitrary macros during parsing.
5. **I05 — Arithmetic semantics:** Int, Rat, BitVec and future floating-point values never share an implicit operator interpretation.
6. **I06 — Rewrite preservation:** Each accepted rewrite either carries its checked semantic rule or a finite, named comparison ceiling.
7. **I07 — Rewrite termination:** Certified normal-form claims require a terminating profile; fuel exhaustion returns partial.
8. **I08 — Conditional rules:** Guarded identities are applied only after their side conditions are established.
9. **I09 — Unification acyclicity:** A finite-term substitution cannot contain a variable in its own transitive expansion.
10. **I10 — Fresh identity:** Distinct logic variables/scopes remain distinct under reification and search.
11. **I11 — Finite closure:** Exhaustive claims carry the product-domain and visited-enumeration witness.
12. **I12 — Search status:** Budget exhaustion and infinite/unknown search never become `NO_SOLUTION`.
13. **I13 — Assertion-stack isolation:** Queries bind the exact active stack; push/pop cannot reuse stale claims.
14. **I14 — Translation lock:** Original statement, assumptions, theory and emitted solver query have explicit versioned correspondence.
15. **I15 — Witness recheck:** A concrete model/trace is replayed against original semantics before a verified-witness claim.
16. **I16 — Unsat evidence:** General solver-reported `UNSAT` alone cannot become `PROOF_CHECKED`.
17. **I17 — Proof support:** A checker receipt names its supported calculus and reports unverified steps/holes.
18. **I18 — Checker independence:** The external solver's result is distinct from proof-checker acceptance and its trusted core.
19. **I19 — Counterexample validity:** The full trace begins in a valid initial state and follows each declared transition.
20. **I20 — Bounded completeness:** `UP_TO_K` safety cannot be silently widened to unbounded safety.
21. **I21 — Model revision:** Any change to transition rules, encoding, assumptions or fairness invalidates prior scoped results.
22. **I22 — Temporal conditions:** Liveness claims explicitly state fairness and infinite-behavior interpretation.
23. **I23 — Grammar scope:** Synthesis completeness is bound to a declared grammar and coverage witness.
24. **I24 — Cost relativity:** Candidate efficiency/optimality is relative to the named workload and cost model.
25. **I25 — Core isolation:** Pure Gerbil finite fixtures import no other specialist runtime or external solver.
26. **I26 — Host authority:** Formal analysis/proof results cannot themselves authorize effects in a domain host.
27. **I27 — Error truth:** `ERROR`, `UNKNOWN`, `UNSUPPORTED`, `PARTIAL` and `INVALID` remain distinct.
28. **I28 — Resource accounting:** Stopped/cancelled jobs preserve partial evidence, last verified anchor and measured budget.
29. **I29 — Artifact lineage:** A proof or counterexample is bound to exact query bytes and assumptions, not just a filename.
30. **I30 — Qualification ceiling:** Every published claim identifies exact task, model, logic, backend/checker and tested domain.

## 13. Qualification: 80 proposed tests and 12 gates

### 13.1 Qualification gates Q0–Q11

| Gate | Accept criterion | Required evidence |
|---|---|---|
| **Q0 — Source/implementation closure** | Pinned Gerbil/Gambit and direct dependencies; standalone finite core imports no specialist runtime | Build graph, source hashes, clean toolchain and negative import fixture |
| **Q1 — Grammar, sorts and binding** | Typed AST, canonical serialization and substitution satisfy syntax/semantics | Golden vectors, alpha-equivalence, capture counterexamples |
| **Q2 — Rewriting and exact evaluation** | Admitted laws preserve selected semantics and certified normalizers terminate | Independent evaluator, conditions, rewrite traces and measures |
| **Q3 — Unification/relational behavior** | Acyclic substitutions, scoped variables, fair bounded search | Occurs-check, reification and interleaving test traces |
| **Q4 — Finite SAT/CSP closure** | Exact finite complete model set or validated partial result | Domain cardinality, enumeration proof, independent truth tables |
| **Q5 — Finite model checking** | Correct transition closure, property evaluation, shortest replayable counterexamples | Visited/frontier hashes, mutant schedule and replay |
| **Q6 — SMT translation and backend** | Exact theory/logic mapping and reliable SAT/UNSAT/UNKNOWN status parsing | Golden SMT-LIB, session stack, backend/version/config locks |
| **Q7 — Witness/proof assurance** | Witnesses checked against original formulas; proof holes do not pass | Independent checker logs, calculus coverage, negative proof mutations |
| **Q8 — Synthesis/equivalence** | Grammar-relative solutions and coverage status correctly distinguished | Enumerative/reference parity, counterexample and out-of-grammar fixtures |
| **Q9 — Resource, security and failure** | Bounded memory/time, no executable input, partial evidence on shutdown | Timeout, malformed input, crash, oversized workload and cleanup |
| **Q10 — Selected integrations** | Any chosen external solver/domain adapter preserves authority, source truth and semantics | Adapter-specific oracles and incompatible-source rejection; N/A for core-only |
| **Q11 — Independent final audit** | Claim scope never exceeds applicable passed gates and observed evidence | Reproducible manifests, hashes, reviewer decision and gap register |

**Gate arithmetic:** Q0–Q5/Q8/Q9/Q11 characterize the standalone finite/reference release, each conditioned on relevant code. Q6/Q7 apply to external solver/proof claims; Q10 applies only to selected integration profiles. An unselected backend is `NOT_APPLICABLE`, not a failure of the standalone pure core. Passing the whole proposed test register on paper has no runtime status.

### 13.2 Test register

Each proposed test must have a fixture input, exact success/failure comparator, deterministic or bounded schedule, observed output, failure trace and version-locked source. A single test identifier never crosses into another specialist's ownership.

#### 13.2.1 Syntax, sorts and binding (T01–T10)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T01** | Bool/Int mixed application | reject mixed-sort arithmetic; identify operator and source span |
| **P05-D00-T02** | BitVec width mismatch | reject BV8 versus BV16 without a declared conversion |
| **P05-D00-T03** | Rational versus machine float | retain 1/3 as exact Rat; never round to host floating point |
| **P05-D00-T04** | Unbound identifier | reject missing free-variable scope and binder reference |
| **P05-D00-T05** | Alpha-equivalent lambdas | canonical binding representation matches under alpha renaming |
| **P05-D00-T06** | Capture-avoiding substitution | avoid accidental variable capture under nested binder |
| **P05-D00-T07** | Invalid de Bruijn index | reject an index beyond the available binder depth |
| **P05-D00-T08** | Malformed nested source | bounded parser returns structured error without execution |
| **P05-D00-T09** | Canonicalization revision | different semantic normalization revisions cannot share a proof lock |
| **P05-D00-T10** | Round-trip typed IR | encode/decode preserves sorts, scope, literals and operator identities |

#### 13.2.2 Rewriting and numeric semantics (T11–T20)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T11** | Additive identity | (+ x 0) normalizes to x with certified local rule |
| **P05-D00-T12** | Multiplicative identity | (* x 1) normalizes to x with correct sort |
| **P05-D00-T13** | Zero product | (* x 0) normalizes to 0 for Int/Rat; check every reference value |
| **P05-D00-T14** | Constant branch | (if true x y) selects x without evaluating an invalid y |
| **P05-D00-T15** | Rewrite trace exactness | all intermediate ASTs replay and obey rules |
| **P05-D00-T16** | Termination measure | reject x -> (+ x 0) in decreasing-size certified profile |
| **P05-D00-T17** | Unjustified x/x | reject rule absent verified x != 0 precondition |
| **P05-D00-T18** | Conflicting rules | report non-confluence/strategy choice rather than canonicality |
| **P05-D00-T19** | BitVector overflow | BV8 255+1 = 0, while Int 255+1 = 256 |
| **P05-D00-T20** | Float identity misuse | avoid promoting rational algebra into IEEE-754 proof profile |

#### 13.2.3 Unification, relations and Datalog (T21–T30)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T21** | Substitution chain | X=Pair(Y,2), Y=3 yields X=Pair(3,2) |
| **P05-D00-T22** | Occurs-check cycle | X=Cons(1,X) fails for finite first-order terms |
| **P05-D00-T23** | Constructor mismatch | different constructors/arity reject unification |
| **P05-D00-T24** | Typed unification | Bool variable never binds Int term |
| **P05-D00-T25** | Scoped variables | fresh X from two scopes reifies independently |
| **P05-D00-T26** | Interleaved infinite branch | finite disjunct answer appears within admitted fairness budget |
| **P05-D00-T27** | Relation time budget | timeout returns UNKNOWN_BUDGET with partial answers |
| **P05-D00-T28** | Finite answer deduplication | same ground answer has stable identity/count policy |
| **P05-D00-T29** | Datalog transitive closure | compute full finite path relation on a 4-node graph |
| **P05-D00-T30** | Negation stratification | reject recursive negative dependency without supported semantics |

#### 13.2.4 Finite SAT and model semantics (T31–T40)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T31** | Eight Boolean valuations | FiniteLogicLab enumerates exactly eight inputs |
| **P05-D00-T32** | Three satisfying assignments | exactly (0,1,1),(1,0,1),(1,1,1) satisfy |
| **P05-D00-T33** | Independent model check | reject solver-supplied (0,0,1) as false for original F |
| **P05-D00-T34** | One-variable contradiction | a AND NOT a is exhaustive UNSAT over {0,1} |
| **P05-D00-T35** | Fake unsat rejection | a OR b has a concrete satisfying counterexample |
| **P05-D00-T36** | Conjunct permutation | same models after assertion order permutation |
| **P05-D00-T37** | Tautology augmentation | same projected models after adding a tautology |
| **P05-D00-T38** | Unconstrained extra variable | double raw model count; same projected model set |
| **P05-D00-T39** | Incomplete finite iteration | budget partial is not UNSAT or exhaustive |
| **P05-D00-T40** | Empty finite domain policy | distinguish ill-formed domain from mathematically empty sort |

#### 13.2.5 Finite state and counterexamples (T41–T50)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T41** | Correct protocol closure | exactly three reachable states in TinyProtocolLab |
| **P05-D00-T42** | Mutant shortest trace | BFS counterexample length two with claimA,claimB labels |
| **P05-D00-T43** | Depth-one mutant bound | NO_COUNTEREXAMPLE_UP_TO_1 with incomplete frontier |
| **P05-D00-T44** | Invalid initial state | reject initial state outside StateSort encoding |
| **P05-D00-T45** | Transition replay | recompute every edge with independent step function |
| **P05-D00-T46** | Duplicate graph edges | dedup visited states without omitting alternative provenance |
| **P05-D00-T47** | Model revision swap | reject replay from a changed guard or transition revision |
| **P05-D00-T48** | Nonunit edge costs | avoid unsupported minimum-cost claim from BFS |
| **P05-D00-T49** | Unfair liveness inference | bounded finite prefix cannot assert eventual progress |
| **P05-D00-T50** | Finite state closure witness | visited/frontier accounting proves exhaustive reachability |

#### 13.2.6 SMT/backend protocol (T51–T60)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T51** | SMT-LIB parse parity | emitter/source Boolean formula match named gold vector |
| **P05-D00-T52** | Assertion stack push/pop | old result rejected for new assertion-frame state |
| **P05-D00-T53** | SAT model reconstruction | complete model passes exact original formula evaluator |
| **P05-D00-T54** | Partial function interpretation | unsupported completion returns MODEL_CHECK_UNSUPPORTED |
| **P05-D00-T55** | External UNKNOWN status | preserve reason/timeouts, never promote to UNSAT |
| **P05-D00-T56** | Unsupported quantified theory | capability preflight refuses unknown logic/theory |
| **P05-D00-T57** | Signed unsigned bitvector | wrong comparison interpretation detected |
| **P05-D00-T58** | Solver nonzero exit | distinguish crash, malformed response and logical UNKNOWN |
| **P05-D00-T59** | Query byte integrity | query digest binds emitted input and solver flags |
| **P05-D00-T60** | Cross-backend disagreement | report DISAGREEMENT and retain both source artifacts |

#### 13.2.7 Evidence/proof checking and synthesis (T61–T70)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T61** | Trusted finite UNSAT | exhaustive contradiction ledger with full domain coverage |
| **P05-D00-T62** | Solver UNSAT without proof | remain SOLVER_REPORTED_UNSAT for general formula |
| **P05-D00-T63** | Alethe checker acceptance | only full checker-supported derivation passes claim gate |
| **P05-D00-T64** | Alethe missing step | HOLEY/UNSUPPORTED blocks PROOF_CHECKED |
| **P05-D00-T65** | Proof assumption mutation | rejected after source assumption digest changes |
| **P05-D00-T66** | Fake SAT model | invalid assignment never becomes verified witness |
| **P05-D00-T67** | GrammarSynthLab OR solution | six candidate complete tour returns OR alone |
| **P05-D00-T68** | Partial synthesis samples | missing case leaves ambiguity and no full claim |
| **P05-D00-T69** | XOR outside grammar | complete search returns NO_SOLUTION_IN_GRAMMAR |
| **P05-D00-T70** | Synthesis timeout | report prefix and candidate count without grammar completeness |

#### 13.2.8 Integration, security and performance (T71–T80)

| Test ID | Fault/fixture | Required observation |
|---|---|---|
| **P05-D00-T71** | Clean Gerbil D00 isolation | no K1/P03/P05-game/P06/P07/solver runtime import in core build |
| **P05-D00-T72** | Untrusted Scheme input | reader accepts data AST but rejects eval/macro execution attempts |
| **P05-D00-T73** | Budget ceiling | oversized state/grammar product rejected before allocation |
| **P05-D00-T74** | External process timeout | kill/reap qualified solver tree and retain unknown outcome |
| **P05-D00-T75** | P03 behavioral adapter | finite-state translation does not smuggle execution authority |
| **P05-D00-T76** | P05 world rules adapter | world owner retains causal admission and immutable evidence |
| **P05-D00-T77** | P06 control certificate | plant and safety profile revision exact, real actuation separate |
| **P05-D00-T78** | P07 experiment integration | trial/attempt distinctions maintained, reproducibility lock retained |
| **P05-D00-T79** | Accuracy-cost Pareto | measure job-dependent efficiency after logical correctness gate |
| **P05-D00-T80** | Independent release audit | claim ceiling and unresolved tests remain visible in final report |

### 13.3 Task-relative claim and release matrix

| Release profile | Required gates | Permitted claim |
|---|---|---|
| Finite syntax/evaluator | Q0/Q1/Q9/Q11 | `TYPED_REFERENCE_QUALIFIED` for supported language |
| Rewrite/unify reference | Q0/Q1/Q2/Q3/Q9/Q11 | `FINITE_ALGEBRA_REFERENCE_QUALIFIED` under named rules |
| Complete finite SAT/CSP | Q0/Q1/Q4/Q9/Q11 | `FINITE_EXHAUSTIVE` for exact finite domain |
| Finite protocol checker | Q0/Q1/Q5/Q9/Q11 | `FINITE_MODEL_SAFETY_QUALIFIED` under declared transitions |
| External SMT solver | Q0/Q1/Q6/Q9/Q11 | `SMT_ADAPTER_CONFORMANT` plus solver-reported result |
| Independently proof-checked SMT | Above + Q7 + checker-specific gates | `PROOF_CHECKED` for supported calculus, theory and statement |
| Grammar-bounded synthesis | Q0/Q1/Q8/Q9/Q11 | `GRAMMAR_RELATIVE_SYNTHESIS_QUALIFIED` |
| Selected domain integration | Applicable prior gates + Q10 | `INTEGRATION_CONFORMANT` for tested adapter only |

**Evidence principle:** each qualification claim is *task-relative*. Boolean enumerator correctness does not qualify nonlinear real arithmetic; good symbolic simplification does not qualify SMT proofs; a good proof check does not validate the modeled physical plant; a certified abstract transition model does not give external actor authority. Test failures, unsupported dimensions and measured budgets are part of the published result.

## 14. Implementation sequencing if separately authorized

1. **D00-00 — Source/toolchain locks:** record Gerbil/Gambit revision, legal provenance, fixture grammar and SMT/proof specifications; pin reference sources.
2. **D00-01 — Symbolic IR kernel:** typed AST, canonical data serialization, binder-safe substitution, independent finite evaluator and immutable query lock.
3. **D00-02 — Rewrite/unify local core:** certified finite rule subset, occurs-check, fair bounded stream evaluator and reference traces.
4. **D00-03 — `FiniteLogicLab`:** enumerate all Boolean models, validate exact model set, contradiction and metamorphic transformations.
5. **D00-04 — `TinyProtocolLab`:** deterministic BFS closure, shortest mutant counterexample, independent replay and bounded-prefix reporting.
6. **D00-05 — `GrammarSynthLab`:** finite grammar, full truth table, enumeration coverage and resource accounting.
7. **D00-06 — First solver candidate tour:** compare compatible Z3/cvc5 SMT-LIB profiles by logic correctness, translation, timeout, model reconstruction, memory and evidence cost; select by job-dependent efficiency.
8. **D00-07 — Proof-checking tour:** choose a supported proof language/checker pair and test Alethe/Carcara negative and full-proof cases before issuing any `PROOF_CHECKED` receipt.
9. **D00-08 — Optional specialist adapters:** test selected P03, P05-world, P06-control or P07-science ports only when their concrete application requires them.
10. **D00-09 — Independent release audit:** reproduce traces and artifacts, test intentional mutants, publish applicable Q0–Q11 and explicit unsupported/unknown results.

**Implementation boundary:** No step is implementation authority implied by document publication. The earlier code and foreign-source specimens remain separate; any copied code requires its own attribution/license review, ABI build and tests. Native solver installation or system effects are separately authorized.

## 15. Open engineering decisions

| Decision | Proposed baseline | Evidence needed before closing |
|---|---|---|
| Exactness domain | Bool, Int, Rat, finite enums, BitVec(w) | Correct arbitrary-precision and overflow handling on pinned Gerbil |
| Binder representation | de Bruijn indices plus source annotations | Readable diagnostics, substitution equivalence and alpha tests |
| Rewrite strategy | Deterministic reduction, size-decreasing certified subset | Critical-pair and strategy-divergence coverage |
| Relational scheduling | Fair bounded interleaving | Trace fairness versus depth-first comparator |
| Finite domain/space limit | Explicit declared product and memory ceiling | Memory and time profile on measured host |
| First SMT interface | Restricted SMT-LIB subprocess with typed parser | Exact solver invocation, IO, process-tree and proof options |
| First solver | Z3 or cvc5 by task, neither a mandatory winner | Measured paired comparisons, correct logic and input semantics |
| Proof backend | cvc5/Alethe/Carcara only on supported intersection | Proof format version, hole handling, independent checker result |
| Equality saturation | Defer until rewrite/equivalence need | `egg` source/API qualification and checked explanations |
| Logic/Datalog engine | Small finite first-order subset first | Stratification and least-fixed-point parity |
| Model checker liveness | Defer until temporal property and fairness fixture | Nested DFS/accepting cycles or qualified independent prover |
| Production packaging | Scheme-first, optional external adapters | Clean build, safety profile, deterministic serialization, licenses |

## 16. Final design verdict

**Design maturity:** source-grounded, implementation-ready-in-principle formal/symbolic specialist architecture with an independent Gerbil finite reference, four exact reference fixtures, term/logic/proof separation, resource limits, 30 core invariants, 80 proposed tests and 12 qualification gates. No Gerbil implementation, solver run, proof-checking run, benchmark pass or domain safety proof has been performed by this design artifact.

```text
P05_D00_FORMAL_SYMBOLIC_COMPUTING_DESIGN_PROPOSED /
PREVIOUS_LABEL_P11_NOW_CANONICAL_P05_D00 /
GERBIL_TYPED_AST_AND_FINITE_REFERENCE_FIRST /
HYGIENIC_CODE_DATA_BOUNDARY / SORT_AND_THEORY_LOCKS /
EXACT_REWRITE_UNIFICATION_FINITE_CSP /
EXHAUSTIVE_SAT_AND_FINITE_MODEL_CLOSURE /
SOLVER_REPORT_WITNESS_CHECK_PROOF_CHECK_SEPARATE /
SMTLIB_2_7_OPTIONAL_SOLVER_PROOF_CHECK_ADAPTERS /
GRAMMAR_RELATIVE_SYNTHESIS_AND_BOUNDED_EVIDENCE /
P05_WORLD_PROFILES_OPTIONAL_NO_GAME_ENGINE_DEPENDENCY /
80_FUTURE_TESTS / Q0_TO_Q11 / 30_INVARIANTS /
JOB_DEPENDENT_EFFICIENCY / NO_RUNTIME_EVIDENCE /
UNIMPLEMENTED / RUNTIME_UNQUALIFIED / DOCUMENT_PUBLISHED
```

> **Closing principle:** A symbolic engine constructs possible meanings; a solver explores their consequences; a proof checker establishes a specific relation between premises and conclusions. Reliable formal computing keeps those acts distinct, bound to explicit semantics, and useful to any domain that needs to know what follows from what.