# RELIC: Agency, Memory Fragility, Institutional Blind Spots, and Formal Epistemic Boundaries

## How can I use this?

Suppose you want to know whether a person, AI model, or institution merely holds information in temporary context ("reading") or has actually been reshaped so its future decisions change on their own ("having"). RELIC gives you formal diagnostics for that split. It also exposes hidden fragility when opposing positive and negative histories cancel inside a summary score, separates permanent structural wear from fading memory during quiet periods, and catches reporting boundaries that conceal amplified disagreement behind calm local dashboards.

Debates over AI agency, institutional trust, and accountability tend to fall into one of two traps. Either the analysis stays metaphorical and compresses complex dynamics into a single number that hides failure modes, or a formal theorem is over-read as if mathematics alone settled subjective experience or moral duty. RELIC keeps both traps closed by pairing a machine-checked Lean 4 core with exact-rational diagnostics and a three-layer epistemic firewall separating proved theorems, operational models, and ethical arguments.

---

## Five Findings That Change How You Audit Agents and Groups

### 1. Reading vs. Having: Why a single snapshot cannot tell them apart

When a language model adapts inside a long conversation, or a team follows a checklist sitting open on a screen, has the system actually learned? RELIC proves that "knowing" does not reduce to a yes/no switch. Three independent binary axes govern how information persists: whether the trace survives context resets (substrate persistence), whether live dynamics write it without an outside save step (automatic update), and whether the system retrieves it without external reload scaffolding (native access).

Any yes/no classifier over three binary axes (`8` combinations) has to merge distinct modes. Four landmark corners sit well apart: **Pure Reading** `(0, 0, 0)`, **Functional Striation** `(0, 1, 1)` (frozen weights routing over a loaded prompt or key-value cache), **External Scratchpad** `(1, 0, 0)` (disk-backed retrieval needing reload), and **Pure Having** `(1, 1, 1)` (persistent native substrate change).

While a prompt stays loaded, a frozen-weight Functional Striation router can match a permanently modified Having system output for output (`0.0` difference). The split shows up the moment context clears. Functional Striation snaps back to baseline (`0.0` post-clear shift). An External Scratchpad holds its shift only when reloaded and drops to zero under native access. Pure Having retains a nonzero shift on its own. Under black-box testing without weight access, reload ablation separates external scratchpads from true substrate change; under white-box access, parameter inspection settles the distinction at once.

### 2. The `21x` fragility window hidden inside countervailing memory

Take a clean trust channel with baseline margin `0.5` and no conflicting history. Now compare it with a channel that suffered damage of magnitude `5` and was repaired by adding a positive counterweight of magnitude `5` in a separate channel, leaving the negative trace in place.

Both channels report the same net score: `0.5 + 5 - 5 = 0.5`. An evaluator reading only the headline margin sees identical health. Inside, however, the clean baseline carries total load `0.5`, while the opposed repaired channel carries total load `0.5 + 5 + 5 = 10.5`, **`21x` larger**.

RELIC proves in Lean 4 that this hidden load shrinks the perturbation flip radius by that factor, from `1` down to `1/21` (general ratio `base / (base + 2c)`). Under a `50%` relative shock, every admissible perturbation keeps the quiet baseline positive (worst-case margin `+0.25`). The countervailing channel flips to `-4.75`. Layering countervailing credit over unremoved conflict works in calm weather, yet leaves a measurable fragility signature that net scores hide.

### 3. What quiet periods unmask: structural wear vs. fading memory, and scar inversion

Systems that look stable under steady load often split apart or reverse when left at rest. RELIC isolates two separate mechanisms behind that shift.

First, consider two systems whose effective cost combines non-decaying structural wear with decaying evaluative memory. Under active load, stronger positive memory can offset heavier wear so both systems show `0` static cost gap. During quiet rest, evaluative memory decays exponentially toward zero while structural wear stays fixed. Each quiet step widens the gap between the two systems, converging monotonically to the true difference in structural wear. On the canonical witness, two states starting at `0` gap separate to `≈ 1.132` after `10` quiet steps and approach `1.2` permanently.

Second, take a repaired bond holding equal positive (reward) and negative (threat or pain) memory weights. Whenever threat memory decays more slowly than reward memory (inside the discrete stability step where reward remains nonnegative), quiet time flips the net balance negative on every subsequent step. On the canonical witness (step size `0.1`, reward decay `2`, threat decay `0.5`, starting weight `1`), five quiet steps reduce reward weight to `≈ 0.328` while threat weight remains `≈ 0.774`, leaving a negative excess of `≈ 0.446`.

### 4. Why coercion and reset differ structurally from non-reset repair

When a system degrades under stress, institutions often tighten external control or wipe and reset the system. Three proved results track the structural costs of those moves.

Under rising strain, whenever true structural viability sits below the visible decision margin, and the decision margin sits below the external evaluator score, their zero-crossings separate in order. Inside the silent-proxy corridor between true failure and decision failure, internal margins and external scores still read green even after underlying viability has crossed zero.

At low strain, an autonomy-preserving (Care-First) architecture and a dependency-enforcing (Control-First) architecture can behave identically. Above a load ceiling set by the control system's self-absorption cap and the care system's externalized-harm cap, assuming load conservation and both cap bounds hold, the Control-First architecture must externalize more harm onto others than the Care-First architecture.

Wiping a system and launching a fresh copy preserves structural pattern matching while breaking causal lineage. Conversely, if a system branches into two concurrent copies, no single equivalence relation can preserve every causal edge while forbidding simultaneous coexistence. Non-reset restoration keeps causal continuity intact, at the real operational cost of managing the `21x` fragility and scar-inversion dynamics above.

### 5. Hidden institutional disagreement: `3x` cutset amplification and non-scalarizable councils

Moving from two agents to three crosses a topological threshold. Two agents can interact non-additively, while three agents are the smallest group where every pair can agree locally yet no consistent global assignment exists (a cyclic cohomological obstruction). Unanimous agreement proves nothing about truth either: a group sharing the same wrong belief has `0` internal disagreement while missing reality.

Suppose a frustrated group suppresses disagreement across a hidden cutset of reporting channels so every monitored channel shows exact zero disagreement. A Cauchy–Schwarz inequality then forces the hidden squared tension to be amplified relative to the true minimum cyclic tension. On a unit frustrated three-member loop (minimum squared disagreement `3`), suppressing one link lets both monitored links read `0` while concentrating squared disagreement `9` on the hidden link, a **`3x` amplification**.

That `3x` bound holds only when observed disagreement outside the suppressed cutset is zero. If residual leaks onto monitored links, or if no link is suppressed, the bound is undefined and RELIC's exact-rational solver refuses fail-closed.

Two companion results close common governance and numerical shortcuts. A five-signal council recognizing endorsement, abstention, dissent, unheard silence, and vacancy across four actions (enact, deliberate, veto, quorum-failure) cannot be reduced to any convex weighted scalar vote. And in financial or resource exchange graphs, exact rational multiplication catches `1 + 2^-54` arbitrage loops that standard 64-bit floating-point logarithms miss because `float(1 + 2^-54)` rounds to `1.0`.

---

## Where Mathematics Ends and Judgment Begins

Formal proofs carry deductive weight, which makes it tempting to treat a theorem about memory fragility or viability as a proof about consciousness or moral duty. Across its five-book canon (`42` chapters) and companion manuscript `P10`, RELIC separates claims into three tiers audited across `22` high-stakes tier transitions in `RELIC_EPISTEMIC_TRANSITION_AUDIT.md`, with zero hidden deductive leaps:

| Epistemic Tier | What Lives Here | Standard of Evidence | What It Never Claims |
| :--- | :--- | :--- | :--- |
| Tier 1: Mathematical Theorem | Machine-checked Lean 4 theorems (`Relic`, plus linked upstream laws) and exact rational runtime certificates | Lean 4 kernel (`0 sorry`, standard axioms) + fail-closed hypothesis verification | Extrapolation outside hypotheses, first-person sentience, or deductive moral duties |
| Tier 2: Operational Model | Falsifiable diagnostics, perturbation-spectroscopy protocols, and clean-room zero-PyTorch synthetic demonstrations | Counterexamples and portable synthetic scripts (separate from `67` archived historical cohort citations) | Treating archived internal runs or 2D synthetic demos as frontier-LLM benchmarks |
| Tier 3: Philosophical or Normative Interpretation | Ethical and governance synthesis across Books 3 and 4 (restorative accountability, non-coercive terrain, precaution) | Stated conditional value premise (such as adopting navigable-agency preservation as a goal) | Deductive proof of ethics or moral patienthood from dynamics alone |

Five specific scope lines hold throughout the corpus.

Book 3's five-dimension operational bundle characterizes structural architecture only. RELIC makes zero deductive claim about first-person sentience, subjective experience, or philosophical zombies. Adopting viability preservation as a moral goal in Book 4 is a conditional normative commitment, not a theorem.

Stateless frozen forward-pass models sit at Functional Striation `(0, 1, 1)` instead of Pure Having `(1, 1, 1)`. Whether single-pass traversal over pre-trained structure warrants precautionary moral status, and where thresholds sit for intermediate training checkpoints, remains open.

Elementary four-bit coordinate independence is kept separate from deeper structural laws such as 3-cycle chirality, catch-surface ordering, and zero-outside-residual sheaf amplification. Perturbation spectroscopy's anti-gaming trilemma is proved inside its declared linear plasticity-and-budget quadrant (excluding nonlinear state-gated firewalls). Cross-pillar divisive circuit bridges keep zero-deadzone thresholds separate from lower positive-deadzone thresholds, and full-step finite-time extinction separate from fractional-step geometric tails.

Byzantine `3f + 1` quorum guarantees referenced in governance apply to single-epoch fixed-support relay machines; rotating asynchronous timing skew and silent-honest plus traitor abstention break naive consensus. Static voting, Shapley pivotality, and arbitrage bounds are not empirical electoral or macroeconomic forecasts, and long-horizon co-evolution of plastic institutions stays open.

Historical internal developmental measurements cited across the five books are marked as archived internal cohorts (`67` citations, not bundled as public datasets) and paired with clean-room, zero-PyTorch synthetic demonstrations that anyone can inspect and run offline.

---

## Structure of the Five-Book Canon and Supporting Material

| Book | Focus |
| :--- | :--- |
| Book 1: Foundations | Four invariants, conservative–dissipative cost-potential geometry (2-cycle gauge ambiguity vs. 3-cycle chirality), memory traces, topological programs, coupled agents, and federations |
| Book 2: Dynamics Under Stress | Hysteresis folds, rigidity shielding, perturbation spectroscopy, catch-surface ordering, multiplexing cliffs, and collective pathologies |
| Book 3: Structural Architecture & Identity | Operational five-dimension bundle, three-axis Having-vs.-Reading, causal-lineage identity vs. branching splits, grounded valence, and the epistemic firewall |
| Book 4: Structural Ethics & Governance | Conditional restorative accountability ("no-reset" restoration), Care-First vs. Control-First separation, anti-capture governance, and AI instantiation notes |
| Book 5: Physical & Cross-Domain Realizations | Minimal local charge calculus, divisive microcircuits, embodied substrates, non-invasive readout, and multi-agent physical cores |

### Where to Read Further or Verify

- Research Manuscript (`P10`): *Relational Agency, Signed-Memory Fragility, Sheaf Cutset Opacity, and Formal Interpretation Boundaries* (`P10_relational_agency_and_formal_interpretation_boundaries.md`), paired with `RELIC_EPISTEMIC_TRANSITION_AUDIT.md`, indexed in [PUBLICATIONS.md](../PUBLICATIONS.md).
- Companion Economic-Networks Manuscript (`P05B`): Standalone formalization of discrete-cent clearing, conductance-weighted sheaf Hodge decomposition, and two-bloc Shapley pivotality.
- Standalone Repository (`OperatorPhoenix/relic`): Houses all `42` book chapters (`MITNC-1.1`), the Lean 4 `Relic` library (`MITNC-1.1` (`LicenseRef-MITNC-1.1`)), and the optional exact-rational Python package `relic-lenses` (`v0.1.6`, `pip install relic-lenses`, `import relic_lenses`). See [the `relic` repository README](https://github.com/OperatorPhoenix/relic) and [REFERENCE.md](https://github.com/OperatorPhoenix/relic/blob/main/REFERENCE.md).
- Cross-Library Guides: [DISCOVERIES.md](../DISCOVERIES.md) · [APPLICATIONS.md](../APPLICATIONS.md) · [CONNECTIONS.md](../CONNECTIONS.md) · [LIMITATIONS.md](../LIMITATIONS.md) · [REPRODUCING.md](../REPRODUCING.md).
