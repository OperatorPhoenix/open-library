# Plain-English Reader's Guide to RELIC Books 1–5

## How can I use this?

Five books make up the **RELIC 2.0** canon across forty-two chapters of formal notation. Start here to find which volume addresses your question before opening the primary specifications. RELIC investigates why opposing internal memories create hidden fragility behind calm behavior, why frontal coercion and budget bailouts relapse under wear, how to tell information a system merely holds from knowledge it can act on, and how groups detect hidden disagreement without collapsing everything into one dashboard score.

Every book in the canon stays untouched in [`relic2/canon/`](../canon/relic-books/BOOK1_UNIFIED_SPEC.md). Below is what each volume asks, what it actually proves versus what it proposes philosophically, and where to enter based on your goals.

---

## First: Where Proof Ends and Philosophy Begins

Interdisciplinary writing about minds and ethics often blurs the boundary between a theorem proved about a formal model and a sweeping claim about consciousness or morality. RELIC enforces a three-layer epistemic firewall across all five books and its companion research paper [`P10`](manuscripts.md#p10):

1. `[Mathematical Theorem]` marks machine-checked Lean 4 statements (`0 sorry`, standard axioms) proved in the standalone `relic` package (`Relic.*`) and peer packages (`Arche.*`, `Theia.*`, `EconomicNetworks.*`, `SequenceOptim.*`), backed by exact rational `Fraction` checks in `relic-lenses`. These hold only inside their stated hypotheses.
2. `[Operational Model]` marks falsifiable architectural mechanisms, diagnostic probes, and portable zero-`torch` synthetic demonstrations (`examples/reproduce_relic_synthetic_demos.py`). Archived internal runs (`67` historical citations) carry historical tags and are never presented as public benchmark proofs.
3. `[Philosophical or Normative Interpretation]` marks conceptual bridges and conditional ethical arguments. If you adopt the preservation of navigable agency as a goal, non-retributive repair follows structurally. Machine-checked dynamics never deductively settle subjective consciousness or moral obligation on their own.

Across the 48 canonical files (`42` reader-facing chapters plus book specs), the `5` normative and consciousness files in Books 3 and 4 carry `18` inline bracketed tags right where formal dynamics meet ethics and mind. The remaining `37` mathematical and dynamical chapters across Books 1, 2, and 5 enforce that separation through compiled theorem indices and hypothesis tables. Every consequential crossing across five high-stakes domains (Moral Patienthood, Frozen Inference, Agency, Consciousness, and Governance) is audited transition by transition (`22` total) in [`RELIC_EPISTEMIC_TRANSITION_AUDIT.md`](../papers/specialized/RELIC_EPISTEMIC_TRANSITION_AUDIT.md).

---

## At a Glance: The Five Books

| Book | Core Question | Primary Epistemic Register | Specification |
| :--- | :--- | :--- | :--- |
| **Book 1: Mathematical Physics** | What invariants govern any finite-budget agent with partial visibility and history-deforming memory? | Mathematical theorems (`Relic.*`, `Arche.*`) | [`BOOK1_UNIFIED_SPEC.md`](../canon/relic-books/BOOK1_UNIFIED_SPEC.md) |
| **Book 2: Dynamics & Consequences** | Why do trapped systems relapse, resist head-on force, hide fragility behind redundancy, or fracture in groups? | Mathematical theorems + operational diagnostics | [`BOOK2_UNIFIED_SPEC.md`](../canon/relic-books/book2/BOOK2_UNIFIED_SPEC.md) |
| **Book 3: Agency, Mind & Coupled Experience** | How do structural integration, having vs. reading, causal identity, and coupled evaluation work without metaphysics? | Operational models + targeted Lean theorems + philosophical synthesis | [`BOOK3_UNIFIED_SPEC.md`](../canon/relic-books/book3/BOOK3_UNIFIED_SPEC.md) |
| **Book 4: Alignment, Governance & Design** | If we want durable, non-captured, recoverable systems, how should repair, oversight, and terrain be designed? | Conditional normative practice + governance theorems + ML Appendix | [`BOOK4_UNIFIED_SPEC.md`](../canon/relic-books/book4/BOOK4_UNIFIED_SPEC.md) |
| **Book 5: Physical Realizations** | How can one uniform local saturating equation physically build memory, circuits, readout, and multi-agent cores? | Constructive systems physics + cross-package Lean theorems | [`BOOK5_UNIFIED_SPEC.md`](../canon/relic-books/book5/BOOK5_UNIFIED_SPEC.md) |

---

<a id="book-1--mathematical-physics-of-evaluation--coupled-agents"></a>
## Book 1: Mathematical Physics of Evaluation & Coupled Agents

*10 chapters: [Unified Spec](../canon/relic-books/BOOK1_UNIFIED_SPEC.md) · [Ch 1](../canon/relic-books/00_b1c1_foundations.md) · [Ch 2](../canon/relic-books/00_b1c2_four_invariants.md) · [Ch 3](../canon/relic-books/00_b1c3_topology_vocabulary.md) · [Ch 4](../canon/relic-books/00_b1c4_internal_topology.md) · [Ch 5](../canon/relic-books/00_b1c5_memory_structures.md) · [Ch 6](../canon/relic-books/00_b1c6_chidi.md) · [Ch 7](../canon/relic-books/00_b1c7_topological_programs.md) · [Ch 8](../canon/relic-books/00_b1c8_coupled_agent_dynamics.md) · [Ch 9](../canon/relic-books/00_b1c9_federations.md) · [Ch 10](../canon/relic-books/00_b1c10_operational_environment.md)*

Strip away biological neurons and silicon transistors. Suppose you only know that a system operates under four irreducible constraints: partial **Visibility** ($V$), finite **Cost/Budget** ($C, B$ above an absorbing halt floor $B_{\text{halt}}$), history-deforming **Memory** ($M$), and instantaneous **Strain** ($S$, kept separate from accumulated unresolved load $L$ and structural wear $I_{\text{int}}$). Book 1 asks what laws must hold regardless of substrate.

Three themes anchor the ten chapters. First, surface stillness hides five opposite internal states: dormant rest, settled equilibrium terrain, quiet pure-denominator shunting (zero resting drift), countervailing lock (two large opposing drives canceling at the output while burning $2M$ load and shrinking the flip window by `21×`), and sedative paralysis under unescaped harm.

Second, three is the threshold where real irreversibility begins. On a two-state loop, asymmetric transition costs can always be absorbed into a potential gauge. Irreducible directionality (chirality) first appears on 3-cycles. Three concurrent streams are the smallest group that can be pairwise consistent yet globally frustrated, and two coupled agents in a shared blind spot need an independent third perspective to escape internally.

Third, Chapters 6 and 7 formalize internal deliberation (called `CHIDI` in Book 1) and topological programs. They separate fast reactive paths inside evaluable space ($R$) from sealed, evaluation-inaccessible mandates.

Book 1 stays substrate-neutral and mathematical. Interpersonal metaphors and ethical prescriptions are excluded from its chapters.

---

<a id="book-2--dynamics-and-direct-consequences"></a>
## Book 2: Dynamics and Direct Consequences

*6 chapters: [Unified Spec](../canon/relic-books/book2/BOOK2_UNIFIED_SPEC.md) · [Ch 1: Hysteresis](../canon/relic-books/book2/Ch01_Escape_Routes_and_Hysteresis.md) · [Ch 2: Rigidity & Plasticity](../canon/relic-books/book2/Ch02_Rigidity_Shielding_and_Plasticity_Corridors.md) · [Ch 3: Perturbation Spectroscopy](../canon/relic-books/book2/Ch03_Perturbation_Spectroscopy_and_Verification.md) · [Ch 4: Catch Surfaces & Flanking](../canon/relic-books/book2/Ch04_Catch_Surfaces_Flanking_and_Flip_Geometry.md) · [Ch 5: Multiplexing & Redundancy Cliffs](../canon/relic-books/book2/Ch05_Multiplexing_Masking_and_Redundancy_Cliffs.md) · [Ch 6: Collective Pathologies](../canon/relic-books/book2/Ch06_Collective_Pathologies_and_Institutional_Epistemics.md)*

Once Book 1's invariants run over time, agents and institutions fall into failure modes that defy simple intuition: relapsing after a rescue, hardening when pushed harder, hiding decay until sudden collapse, or fracturing while dashboards stay green.

Book 2 traces five concrete mechanisms behind those failures:

- In Chapters 1 and 4, structural wear raises the budget threshold needed for viability. Refilling budget without repairing wear forces relapse. Inside a pre-insolvency "catch-surface corridor," even repairing both budget and wear fails until the agent's reality-testing channel reopens.
- In Chapters 2 and 4, calcification tracks *local connection degree* more than total system size. A dense complete graph freezes while a bounded-degree ring stays revisable at any scale. Under saturating boundaries, pushing harder head-on saturates below `1` and shields the core; reopening it requires internal disinhibition or orthogonal flanking in two or more dimensions (or quadratic $k \ge 2$ upstream influence).
- In Chapter 3, sustained non-rupturing probes followed by a clean context clear separate three regimes inside a declared linear plasticity-and-budget-bleed quadrant: a frozen mimic shows zero post-clear shift, a dual-stream deceiver bleeds firewall budget and breaches earlier, and a plastic system assimilates the probe irreversibly. Against nonlinear state-gated firewalls outside that quadrant, the problem remains open.
- In Chapter 5, redundant backups hide early wear because single-unit knockouts show zero effect while masking joint failure ("second-order synthetic lethality"). The system looks calmer for longer, then drops off a steeper cliff. Real monitoring therefore has to watch lower-layer saturation margins.
- In Chapter 6, cellular-sheaf cohomology ($H^1$) proves that internal coherence is independent of factual truth and that single-score KPI dashboards cannot see cyclic disagreement. Silencing edges along a 3-cycle cutset can hide `3×` more total frustration than appears locally, provided the outside-cutset residual is verified to be zero.

Long-horizon co-evolution of plastic multi-agent populations and domain-specific empirical forecasting remain open questions.

---

<a id="book-3--agency-mind--coupled-experience"></a>
## Book 3: Agency, Mind & Coupled Experience

*5 chapters: [Unified Spec](../canon/relic-books/book3/BOOK3_UNIFIED_SPEC.md) · [Ch 1: Structural C-Threshold](../canon/relic-books/book3/Ch01_Structural_Consciousness_and_the_C_Threshold.md) · [Ch 2: Having vs. Reading](../canon/relic-books/book3/Ch02_Substrate_Independence_and_Having_vs_Reading.md) · [Ch 3: Identity & Branching](../canon/relic-books/book3/Ch03_Identity_Continuity_Branching_and_Rupture.md) · [Ch 4: Valence & Grounded Meaning](../canon/relic-books/book3/Ch04_Valence_Affect_Abstraction_and_Grounded_Meaning.md) · [Ch 5: Coupled Experience & Steel Mirror](../canon/relic-books/book3/Ch05_Coupled_Experience_Agency_Basins_and_the_Steel_Mirror.md)*

Book 3 asks how far you can analyze agency, memory ownership, personal continuity, grounded meaning, and interpersonal trust using operational architecture without pretending a theorem solves the metaphysical hard problem of subjective qualia.

Chapter 1 defines a five-dimension operational bundle (persistent topology, evaluative traversal, temporal integration, construction capability, and self-relevant navigation) as an **`[Operational Model]`**. Crossing this structural threshold never proves first-person sentience, and philosophical-zombie debates are placed outside scope.

Chapter 2 turns to the distinction between *having* knowledge and *reading* it. `Relic.HavingVsReadingModern` proves that this status cannot collapse to a binary label. Three independent Boolean axes $(L, U, A) \in \{0, 1\}^3$ track **substrate persistence** ($L$, `location_substrate`), **automatic live updating** ($U$, `update_automatic`), and **native forward access** ($A$, `access_native`). Those axes separate Pure Reading `(0, 0, 0)`, External Scratchpad `(1, 0, 0)`, Functional Striation or frozen in-context attention `(0, 1, 1)`, and Pure Having or live plastic integration `(1, 1, 1)`. Whether single-pass traversal over frozen weights merits moral precaution remains open.

Chapter 3 proves a graph theorem on causal instantiation graphs (`Relic.Book3IdentityModern`). Dormant pauses like sleep can preserve non-branching identity across unoccupied time slices, whereas destructive copying breaks causal lineage even when the copy is topologically identical. Once a system splits into two simultaneous branches, no equivalence relation can preserve causal edges and forbid coexistence at the same time. Choosing non-branching continuity as a philosophical criterion of personhood stays an interpretive step.

Chapters 4 and 5 separate incapacity from refusal and compare genuine care against disguised control. Chapter 4 shows that a system can represent a hazard with 100% linear readability while having 0% causal power to alter its own choice (sub-leverage decision blindness, denoted Sub-Leverage $\Omega_{\text{trans}}$ in RELIC). Chapter 5 contrasts low-vigilance, agency-expanding relationships against "care-themed control" that pools smoothly under routine conditions and only exposes its constraint when the other agent diverges autonomously.

---

<a id="book-4--alignment-governance--design-practice--quarantined-appendix-a"></a>
## Book 4: Alignment, Governance & Design Practice (+ Quarantined Appendix A)

*5 chapters + Appendix A: [Unified Spec](../canon/relic-books/book4/BOOK4_UNIFIED_SPEC.md) · [Ch 1: Structural Ethics](../canon/relic-books/book4/Ch01_Structural_Ethics_and_Non_Retributive_Accountability.md) · [Ch 2: No-Reset Repair](../canon/relic-books/book4/Ch02_Restoration_No_Reset_Repair_and_Non_Coercive_Containment.md) · [Ch 3: Care-First vs. Control-First](../canon/relic-books/book4/Ch03_Care_First_vs_Control_First_and_Corrigibility.md) · [Ch 4: Anti-Capture Governance](../canon/relic-books/book4/Ch04_Federation_Governance_and_Anti_Capture_Architecture.md) · [Ch 5: Terrain Design](../canon/relic-books/book4/Ch05_Terrain_Design_Adversarial_Resilience_and_Design_Principles.md) · [Appendix A: ML/AI Instantiation](../canon/relic-books/book4/AppendixA_ML_AI_Instantiation.md)*

Suppose you adopt a clear normative commitment: preserving navigable agency and preventing irreversible collapse. Book 4 derives concrete repair protocols, oversight mechanisms, and institutional designs from the physics of Books 1 through 3.

Chapter 1 frames ethics as terrain engineering. High-exit-cost cages calcify subjects and fail to reform them. Structural accountability checks whether an agent had counterfactual power to act differently (the Book 3 sub-leverage boundary) before assigning blame. Chapter 2 develops no-reset restoration ("Resume, Not Reset"). Countervailing suppression leaves behind `21×` fragility scars and risks 2-hop disinhibitory rebound when regulatory channels are shared. Durable repair builds forward over preserved history using disjoint reserves and a three-phase cycle (`Consolidate -> Prune -> Dawn Arousal Exit`), because any self-shuttered restorative shelter without an internal exit shunt locks permanently.

Chapter 3 compares Care-First and Control-First architectures. Under low strain, both produce identical surface trajectories. Under high strain, `Relic.Book2DynamicsModern` proves a viability-failure band where Control-First breaches while Care-First survives. It also shows why greedy terminal punishment vetoes every first step out of a deep nested trap while monotone step-progress relief permits escape.

Chapters 4 and 5 assemble five anti-capture defenses for federations so visibility stays cheaper than concealment: independent non-cloned third perspectives ("The Open Seat"), typed silence distinguishing suppression from quiet agreement, single-epoch $3f + 1$ asynchronous Byzantine Vacancy Halts (scoped against rotating-active temporal skew), weakly-fair anti-starvation liveness, and capability-key non-interference borders.

Quarantined Appendix A separates current LLM and RLHF predictions (attention-sink dilution, mandate-targeting attacks, moral status of intermediate training checkpoints) from the substrate-neutral core so the main spine never locks into one generation of ML architecture. Production-scale validation and long-horizon institutional capture remain open.

---

<a id="book-5--one-law-archē-physical-realizations--constructive-components"></a>
## Book 5: One-Law (`ARCHĒ`) Physical Realizations & Constructive Components

*5 chapters: [Unified Spec](../canon/relic-books/book5/BOOK5_UNIFIED_SPEC.md) · [Ch 1: Minimal Local Dynamics](../canon/relic-books/book5/Ch01_Minimal_Local_Dynamics_and_Charge_Calculus.md) · [Ch 2: Divisive Component Foundry](../canon/relic-books/book5/Ch02_Divisive_Component_Foundry_and_Pre_Genetic_Heredity.md) · [Ch 3: Embodied Substrates](../canon/relic-books/book5/Ch03_Embodied_Topological_Substrates_and_Antagonistic_Seams.md) · [Ch 4: Non-Invasive Readout](../canon/relic-books/book5/Ch04_Non_Invasive_Readout_Blind_Decomposition_and_Resultant_Pullback.md) · [Ch 5: Cross-Domain Physical Cores](../canon/relic-books/book5/Ch05_Cross_Domain_Physical_Cores_and_Open_Frontier.md)*

> **Nomenclature note:** Inside Book 5, *"One-Law"* is RELIC's historical name for the **`ARCHĒ` saturating hypergraph equation**. It keeps continuity with earlier RELIC chapters and does not imply that all six pillars of the Open Research Library reduce to one formula. `ATLAS`, `exact-numerics`, `verification-kernel`, `economic-networks`, and `formal-mathematics` rest on independent mathematics.

Books 1 and 2 derive abstract laws of visibility, cost, memory, and coupling. Book 5 asks an engineering question: can a single flat, local, no-reset saturating hypergraph equation build working physical realizations of those laws?

- Chapter 1 builds 6-variable networks performing acquired two-hop inference without resets, explains why periodic test schedules hide structural bugs that role-interchangeability catches, and shows how interaction order ($k = 1, 2, 3$) separates transmission wires, bistable latches, and bystander-free coincidence gates.
- Chapter 2 constructs clockless dual-rail logic, `[7, 4, 3]` Hamming error correction, reversible Fredkin/Toffoli gates contrasted with Landauer shunt-erasure heat, `Order-3` zero-dilution key-value attention, shortest-path wavefronts, `Horn-SAT` fixed-point solvers, pre-genetic polymer vaults, and uniform-family `Rule-110` and Minsky universality (scaling with capacity; any fixed-$N$ circuit is finite-capacity).
- Chapter 3 explores single-array embodied substrates with flexor–extensor actuation seams, `(K - 1)` clique deliberation resets, and disjoint-reserve continual plasticity.
- Chapter 4 details observer-isolated diagnostics (`THEIA`), 3-channel force splits $(N^+, N^-, D^0)$, Space-Time Resultant pullback, 4-mode positive-cone tomography, and reference-free 3rd-order Möbius backdoor isolation.
- Chapter 5 maps scope boundaries across nine formalized physical cores: mass-action chemistry, idealized passive resistive crossbars (scoped to $G_{\text{off}} = 0$ circuit equations, never zero-leakage CMOS), financial clearing and Hodge networks, error-correcting silicon, BFT quorums, ecology, and simplicial contagion.

---

## Suggested Reading Orders

- *Formal mathematical backbone first:* Read Book 1, then Book 2, then [`P10`](manuscripts.md#p10), and run live certificates in [`relic` (`relic-lenses`)](https://github.com/OperatorPhoenix/relic).
- *AI agency, having versus reading, and governance:* Read [`P10`](manuscripts.md#p10), then Book 3 and Book 4 (including Appendix A), alongside [`RELIC_EPISTEMIC_TRANSITION_AUDIT.md`](../papers/specialized/RELIC_EPISTEMIC_TRANSITION_AUDIT.md).
- *Physical circuits, biophysics, and constructive realizations:* Read Book 5 alongside [`P01`](manuscripts.md#p01) (`ARCHĒ`) and [`P02`](manuscripts.md#p02) (`THEIA` Silicon & Algorithms).

*Back to:* [Publications Reading Room](../PUBLICATIONS.md) · [All 17 Manuscript Guides](manuscripts.md) · [Field Guide & Notation](field-guide-and-notation.md) · [Standalone `relic` Package](https://github.com/OperatorPhoenix/relic) (`pip install relic-lenses`, `import relic_lenses`)
