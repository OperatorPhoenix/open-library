# P09 — Closed-Grammar Developmental Physics, Blind Physical Worlds, and Non-Invasive Observatories for Embodied Systems

> **Pillar:** Pillar IV — `PHYSIS` (Developmental Physics & Embodied Sensorimotor Systems)
> **Owning Packages:** `physis-dynamics` (`Physis.*`, `import physis_dynamics as physis`), `physis-worlds` (`import physis_worlds`), and `physis-lab` (`import physis_lab`), built atop `arche-dynamics` (`Arche.*`, `import arche_dynamics as arche`) and `theia-dynamics` (`Theia.*`, `import theia_dynamics as theia`)
> **Repositories:** `github.com/OperatorPhoenix/physis`, `github.com/OperatorPhoenix/physis-worlds`, `github.com/OperatorPhoenix/physis-lab`
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Software packages and Lean 4 formalizations under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); explanatory prose, books, field cards, and this research manuscript under `MITNC-1.1`.
> **Authorship & Verification Provenance:** Phoenix directed the scientific questions, physical contracts, and adversarial falsification standards; formal Lean 4 proofs and executable verification software were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[Classical.choice, Quot.sound, propext]`) and clean-environment rational falsification suites.

---

## Abstract

Can an embodied dynamical system learn to forage, maintain conserved metabolic and ecological stocks, escape nested modal traps, and regulate multi-timescale memory inside an unfamiliar environment **without** hand-coded behavioral scripts, privileged oracle coordinates, episodic resets, or post-birth weight surgery—and without importing proprietary environments or opaque deep-learning runtimes?

`PHYSIS` (Pillar IV) formalizes this question as a strict physical-contract architecture spanning three acyclic, zero-`torch` packages (`physis-dynamics`, `physis-worlds`, `physis-lab`) and `36` machine-checked Lean 4 modules (`28` continuous developmental modules under `Physis.Developmental.*`, including `WeberAndAssessorEquivariance`, `7` clean-room discrete embodied modules under `Physis.Discrete.*`, plus `1` correspondence-and-obstruction bridge module `Physis.Bridge.ContinuousDiscreteCorrespondence`; `1,037` compiled declarations = `746` primary declarations / `497` primary theorems [`486 law` + `11 point` via kernel `ConstantInfo.type` stratification] / `291` compiler auxiliaries; `0 sorry`, standard axioms `[Classical.choice, Quot.sound, propext]`). We establish six core technical contributions:

1. **Closed-grammar continuous developmental substrates (`D1–D6`):** Continuous organism models evolve within a closed 7-species Lipschitz-bounded grammar (`leakyFieldStep` with exact `Fraction` inductive invariant boxes, single-step half-grain quadratic discrepancy `dt^2 * |lam| / 4`, exact `Fraction(0)` equivariance under $S_M \times S_A \times S_B \times S_k \times D_4$, single-page zero-zombie reachability, and world-blind `MindSpec` cores decoupled from hot-swappable Naka–Rushton Weber adapters).
2. **Exact three-proposition Weber confinement decomposition & transparent `PL1–PL7` separation:** We rigorously separate three mathematically distinct Weber properties—pointwise confinement (`certify_weber_pointwise_confinement`), nontrivial multi-scale finite-sweep confinement returning a refuted receipt on single-scale vacuities (`certify_weber_finite_sweep_confinement`), and asymptotic simultaneous signal-and-background scaling for $x \ne 0$ (`certify_weber_asymptotic_simultaneous_scaling`)—while separating the 7-section Lean theorem suite (`PhysicalLawContract.lean`, `§1–§7`) from the 7 runtime `MindSpec`/`AdapterSpec` checks currently executed by `audit_pl1_pl7_contract_obligations`.
3. **Discrete positive-cone embodied control & clean-room bounded-table bridges:** As a second, mathematically distinct discrete substrate atop `arche-dynamics` and `theia-dynamics`, we formalize three-timescale memory insulation, winner-isolation separatrix bands, sub-critical working bridges ($m < 64/11$ at $\tau = 0$, finite-step extinction for $\tau > 0$), positive-cone De Morgan silence gating (`DLB_01`), $S_K$-symmetric `(K-1)`-of-`K` anti-coffin loop breaking with AC-coupled refractory flushing (`DLB_02`), Byrnes residual-assessor confinement and equivariance (`byrnesResidualAssessor_abs_lt_one`, `permVec_byrnesResidualAssessor_equivariant`), nested modal stack visual-flux reset (`MMS_01`–`MMS_06`), multi-phase dentate milestone isolation (`MPD_01`–`MPD_04`), emergent chart recruitment (`ECG_01`–`ECG_05`), and clean-room scrubbed bounded little-endian pointer-table dispatch (`VCD_01`–`VCD_06`, `DelayedMemoryVCMSBridge.guarded_dispatch`).
4. **Theorem-scoped continuous–discrete correspondence & five conditional obstructions (`Physis.Bridge.ContinuousDiscreteCorrespondence`):** We formalize the mathematical relationship between continuous `Physis.Developmental.*` and discrete `Physis.Discrete.*` via `8` flagship Lean 4 theorems (`10` primary `law`-extent declarations, `8` exact-`Fraction` Semantic `C14` v3 certificates with explicit `excluded_generalizations` in `physis_dynamics.bridge`). We establish exact one-step update-operator equality on the nonnegative ray $x \ge 0$ at $\tau = 0, r = \Delta t \cdot \lambda \le 1$, an exact cross-shunted dual-rail co-contraction identity on $[0, \infty)^2$, scalar contractive ($0 \le L < 1$) all-time uniform and scalar non-contractive ($L > 1$) finite-horizon Grönwall deadzone error bounds, and **five conditional obstructions** to extending these correspondences under the stated fixed-coordinate representation, single-edge integer-multiplicity, unadjusted-parameter, and scheduling constraints—while recording general nonlinear topological nonconjugacy across arbitrary coordinate transforms of the full coupled architectures as an explicit **open research question**.
5. **Blind unbroken-life physical worlds (`W1–W10`), standalone developmental benchmarks (`R1–R8`), & non-invasive observatories:** Lean 4 formalizes `W1–W10` anti-cheat invariants (quiescent stationarity, `in_play == 1` continuity, exact whole-number conservation books, conjugation bisimulation, and the $S_K$ anti-savant newborn orbit ceiling), paired with five lightweight open Python reference environments in `physis-worlds` and a one-way-glass observatory + pure-stdlib `8`-regime developmental benchmark suite (`physis_lab.benchmarks`, `R1–R8` + `7/7` planted-violation refusals) in `physis-lab` providing non-invasive readout (`0` weight mutation), blind functional channel decomposition, three exact rational intervention probes, and bit-exact SHA-256 causal replay.
6. **Mandatory Five-Tier Epistemic Firewall:** Every result across `PHYSIS` is classified into Tiers 1–5, strictly separating machine-checked mathematical theorems (Tier 1) and demonstrated standalone runs (Tier 2) from developmental hypotheses (Tier 3), operational engineering terminology (Tier 4), and philosophical questions about consciousness, sentience, or moral patienthood (Tier 5, explicitly out of formal scope).

---

## 1. Scientific Stakes & Architectural Separation

Embodied-agent benchmarks and artificial-life simulations frequently conflate genuine developmental adaptation with hidden engineering scaffolding: privileged world coordinates leaked into observations, action indices hard-wired to semantic meanings ("channel 0 always moves North"), episodic resets that erase irreversible wear, reward functions that pay for stationary healing loops, or post-hoc telemetry dashboards that subtly steer policy updates.

`PHYSIS` removes those shortcuts by enforcing three non-overlapping architectural seams that match the physical boundary between an organism, its environment, and an external scientist:

```text
Layer 0–1 Upstream (Core Open Library — 0 upward imports from PHYSIS)
  arche-dynamics (Arche.*)  ──▶  theia-dynamics (Theia.*, import theia_dynamics as theia)
                                        │
                                        ▼
Layer 2A: physis-dynamics (Lean: Physis.* [36 mods] | Python: import physis_dynamics as physis)
  • Substrate A (Continuous): D1–D6 ODEs on ℝ, PhysicalLawContract (§1–§7), 3-prop Weber + S_K
  • Substrate B (Discrete):   Positive-cone ARCHĒ modal control on [0, 1) (DLB, MMS, MPD, ECG, VCD_01..06)
  • Bridge (Physis.Bridge):   One-step τ = 0 equality (x ≥ 0), dual-rail co-contraction, error bounds & 5 conditional obstructions
                                        │
                                        ▼
Layer 2B: physis-worlds (Python: import physis_worlds)
  • W1–W5 & conservation runtime certificates (4 Semantic C14 v3 certificates)
  • 5 lightweight zero-proprietary reference environments (Foraging, Commons, Shidoku, EmbodiedTown, ModalEscape)
                                        │
                                        ▼
Layer 2C: physis-lab (Python: import physis_lab)
  • One-way-glass NonInvasiveObservatory (0 post-birth weight edits) + pure-stdlib R1–R8 benchmarks
  • Blind functional channel decomposition + bit-exact SHA-256 causal replay + 3 exact intervention probes
```

**Explicit Two-Substrate Architecture & Theorem-Scoped Bridge Boundary:** `PHYSIS` retains **two distinct peer namespaces** inside `physis-dynamics`—(i) continuous `D1–D6` real-valued ODEs (`Physis.Developmental.*` on $\mathbb{R}$) and (ii) discrete positive-cone `ARCHĒ` modal controllers (`Physis.Discrete.*` evolving via `Arche.Core.ol1Step` on $[0, 1)$)—joined explicitly by **`Physis.Bridge.ContinuousDiscreteCorrespondence`** (§4.4). We establish exact correspondence on specified positive-cone families, quantitative approximation bounds in additional scalar regimes, and five conditional obstructions to extending these correspondences under the stated representation, coefficient, and scheduling constraints; whether a general nonlinear topological conjugacy exists across arbitrary coordinate transformations of the full coupled architectures remains an open research question.

The package boundary mirrors `W10` one-way glass (`Physis.Developmental.oneWayGlass_run`): the observatory inspects both organism and world without altering either; the world observes only the organism's emitted effector signal; and a compliant organism observes only unlabeled, symmetry-permutable sensory scalars filtered through its peripheral Weber adapter.

---

## 2. Continuous Developmental Physics: The `D1–D6` Contract Family

### 2.1 Closed Seven-Species Grammar & Bounded Inductive Boxes (`D1`, `D2`)

**Definition 2.1 (`D1` Closed Dynamical Grammar).** Every continuous `PHYSIS` mind specification (`MindSpec`) is composed strictly from seven closed physical species, with zero arbitrary ad-hoc conditionals or discontinuous step switches:
1. **Leaky integrative fields (`SpeciesLaws.lean` & `developmental.py`):**
   $$\mathrm{leakyFieldStep}(\Delta t, \lambda, x, d) = (1 - \Delta t\,\lambda)\,x + \Delta t\,d$$
   on $[-B, B]$ under $|d| \le \lambda B$ (which specializes to the normalized target form $(1 - \Delta t\,\lambda)\,x + \Delta t\,\lambda\,u$ whenever $\lambda > 0$ and $d = \lambda u$ with $|u| \le B$).
2. **Hebbian and two-timescale sleep-distillation synapses:** fast waking weights $w_{\mathrm{fast}}$ and slow consolidated weights $w_{\mathrm{slow}}$ evolving under bounded gated updates.
3. **Homeostatic metabolic stocks:** non-negative internal reserves $s(t) \ge 0$ updated with bounded expenditure and intake.
4. **Comfort / thermodynamic valence potentials:** non-negative disequilibrium potentials vanishing at setpoint (`Physis.Developmental.comfortPotential_nonneg_and_setpoint`).
5. **Endogenous integrate-and-fire phase oscillators:** bounded half-open phase states in $[0, 1)$ (`integrateAndFireSubStep_mem_Ico`, `integrateAndFireResetStep_mem_Ico`).
6. **Simplex competition kernels:** strictly positive normalized probability weights summing to $1$ (`simplexScoreKernel_pos_and_sum_one`).
7. **Capacity counters & bounded motive forces:** strictly monotone bounded readouts (`capacityCountStep_bounds`, `motiveForce_mem_Ico`, `motiveForce_mono`).

In the `D1` contract specification, gain coefficients satisfy $|c| \le 16$ (enforced directly in `MindSpec.validate()` via `max_gain <= 16`), local Lipschitz constants satisfy the contract specification ceiling $L \le 64$, and every divisive denominator carries a strictly positive floor $\varepsilon > 0$.

**Theorem 2.2 (`D1–D2` Exact Inductive Box Invariance & Counterexample Boundaries).**
- **Lean 4 Anchors:** `Physis.Developmental.leakyFieldStep_mem_Icc`, `Physis.Developmental.leakyFieldStep_rate_exact`, `Physis.Developmental.leakyFieldStep_unstable_of_dt_lam_gt_two`, `Physis.Developmental.hebbianDecayStep_mem_Icc`, `Physis.Developmental.hebbianDecayStep_zero_modulator_contracts`, `Physis.Developmental.homeostaticStockStep_nonneg`, `Physis.Developmental.positiveFloorDiv_bounded`, `Physis.Developmental.clipVal_mem_Icc`, `Physis.Developmental.clipVal_lipschitz`, `Physis.Developmental.stepIndicator_not_lipschitz`, `Physis.Developmental.sleepDistillStep_mem_Icc`.

1. **Leaky field box preservation (`leakyFieldStep_mem_Icc`):** Whenever $|x| \le B$, $|d| \le \lambda B$, $\Delta t \ge 0$, $\lambda \ge 0$, and the CFL step-rate product satisfies $\Delta t \cdot \lambda \le 1$, the updated state $x' = (1 - \Delta t\,\lambda) x + \Delta t\,d$ satisfies $|x'| \le B$ (certified directly by `certify_d2_leaky_field_box`, `PHYSIS-C01A-D2-LEAKY-BOX`).
2. **Sharp explicit-Euler instability wall (`leakyFieldStep_unstable_of_dt_lam_gt_two`):** If $\Delta t \cdot \lambda > 2$, the amplification factor $|1 - \Delta t\,\lambda| > 1$ drives oscillatory blowup outside $[-B, B]$ (complemented by `Physis.Developmental.explicitEuler_shunting_blowup_refutation` for stiff shunting regimes).
3. **Discontinuous switch refusal (`stepIndicator_not_lipschitz`, `scaledClip_arbitrarily_steep`):** Hard step indicators fail every global Lipschitz constant $L$, and unregularized sharp clipping admits arbitrarily steep local slopes; `D1` therefore permits only smooth or bounded-Lipschitz transitions with explicit positive-floor denominators (`positiveFloorDiv_bounded`).
4. **Two-timescale sleep distillation (`sleepDistillStep_mem_Icc`):** Under waking quiescence ($\mathrm{gate}_{\mathrm{sleep}} = 0$), slow weights stay frozen (`Physis.Developmental.mandatorySleepTwin_awakeFrozen_and_totalBox`); during sleep distillation, whenever $0 \le \Delta t \cdot \lambda_s \cdot \mathrm{gate}_{\mathrm{sleep}} \le 1$ and $|w_{\mathrm{slow}}|, |w_{\mathrm{fast}}| \le B$, the distilled weight
   $$w'_{\mathrm{slow}} = (1 - \alpha)\,w_{\mathrm{slow}} + \alpha\,w_{\mathrm{fast}}, \qquad \alpha := \Delta t\,\lambda_s\,\mathrm{gate}_{\mathrm{sleep}} \in [0, 1]$$
   remains strictly inside $[-B, B]$. By contrast, fast-only Oja updates without sleep twins suffer multi-sleep ratchet divergence (`Physis.Developmental.fastOnlyOja_multiSleepRatchet_diverges`).

### 2.2 Single-Step Half-Grain Discrepancy & Asymptotic Grain Refinement (`D3`)

**Theorem 2.3 (Exact Single-Step Half-Grain Discrepancy vs. Multi-Grain Horizon-1 Diagnostic).**
- **Lean 4 Anchors:** `Physis.Developmental.leakyFieldStep_contraction`, `Physis.Developmental.leakyFieldStep_half_grain_bound`, `Physis.Developmental.leakyFieldStep_half_grain_cauchy`, `Physis.Developmental.geometricDecayRate_euler_stable`, `Physis.Developmental.geometricDecayRate_strict_decreasing`.

Replacing a single macro step $\Delta t$ with two half-steps of size $\Delta t / 2$ yields the **exact single-step identity and bound** (`leakyFieldStep_half_grain_bound`):
$$\left|\mathrm{leakyFieldStep}\!\left(\tfrac{\Delta t}{2}, \lambda, \mathrm{leakyFieldStep}\!\left(\tfrac{\Delta t}{2}, \lambda, x, d\right), d\right) - \mathrm{leakyFieldStep}(\Delta t, \lambda, x, d)\right| \le \frac{\Delta t^2\,|\lambda|}{4}\,|\lambda x - d|.$$
Notice the strict scope separation between the Lean theorem and multi-step horizon-1 sweeps:
1. **Unconditional single-step Lean identity (`leakyFieldStep_half_grain_bound`, `leakyFieldStep_half_grain_cauchy`):** Certified directly by `certify_d3_euler_cauchy_contraction` (`PHYSIS-C01B-D3-CAUCHY`) for *every* valid $\Delta t > 0$, $\lambda > 0$, $\Delta t\,\lambda \le 1$, including stiff CFL boundaries such as $(\lambda = 16, \Delta t = 1/16)$ and $(\lambda = 17, \Delta t = 1/32)$.
2. **Asymptotic small-$\Delta t\,\lambda$ multi-grain diagnostic (`euler_cauchy_contraction_check`):** Integrating over unit horizon $T = 1$ at fixed grains $G \in \{16, 32, 64\}$ contracts with ratio $|s_{64} - s_{32}| / |s_{32} - s_{16}| \le 3/5$ in the small-step regime ($\Delta t\,\lambda \ll 1$), but is **not** uniform across all $\Delta t\,\lambda \le 1$: at the deadbeat boundary $\lambda = 16, x_0 = 1, d = 0$ (where $\Delta t\,\lambda = 1$ at $G = 16$ gives $s_{16} = 0$, $s_{32} = 2^{-32}$, $s_{64} = (3/4)^{64}$), the horizon-1 ratio is $|s_{64} - s_{32}| / |s_{32} - s_{16}| \approx 42.34 \gg 3/5$. Accordingly, `certify_d3_euler_cauchy_contraction` ties its theorem verdict `holds` strictly to the Lean single-step bound and reports the fixed-$G$ horizon-1 ratio separately as an auxiliary diagnostic.

### 2.3 Exact `Fraction(0)` Group Equivariance & World-Blind Transplants (`D4`, `D5`, `D6`)

**Theorem 2.4 (Sensor/Effector Permutation & $D_4$ Spatial Equivariance).**
- **Lean 4 Anchors:** `Physis.Developmental.permVec_leakyFieldStep_equivariant`, `Physis.Developmental.permVec_weberNorm_equivariant`, `Physis.Developmental.permVec_byrnesResidualAssessor_equivariant`, `Physis.Developmental.permMat_hebbianDecayStep_equivariant`, `Physis.Developmental.permVec_simplexScoreKernel_equivariant`, `Physis.Developmental.permVec_symmetricRaceDraw_equivariant`, `Physis.Developmental.d4IsotropicStencil_mass_conserved`, `Physis.Developmental.d4IsotropicStencil_mem_Icc`, `Physis.Developmental.d4IsotropicStencil_flipH_equivariant`, `Physis.Developmental.d4IsotropicStencil_flipV_equivariant`, `Physis.Developmental.d4IsotropicStencil_transpose_equivariant`, `Physis.Developmental.adapter_core_decoupled_equivariance`, `Physis.Developmental.counterfactualSlot_perm_invariant`.
- **Planted Refutation Theorems:** `Physis.Developmental.asymmetricBias_refutes_perm_equivariance`, `Physis.Developmental.directedNorthShift_refutes_flipH_equivariance`.

Under `D4`, the organism core carries zero privileged indices: permuting sensory channels ($S_M$), motor channels ($S_A$), behavioral slots ($S_B$), internal pools ($S_k$), or spatial orientations ($D_4$) commutes with the exact state update—including `leakyFieldStep`, `weberNorm`, and `byrnesResidualAssessor` (`PHYSIS-C01C-D4-LEAKY-EQUIV`, `PHYSIS-C02-SK-WEBER-EQUIV`, `PHYSIS-C08-BYRNES-ASSESSOR`)—with **exact rational residual `Fraction(0)`** (`0/1`, never an approximate floating-point tolerance). Any asymmetric channel bias immediately breaks $S_K$ commutation (`asymmetricBias_refutes_perm_equivariance`), and any hard-coded cardinal shift breaks horizontal reflection (`directedNorthShift_refutes_flipH_equivariance`).

Under `D5`, the compiled parameter set is audited for causal reachability with zero dead or Q-bypassing "zombie" pathways. Under `D6`, the internal `MindSpec` contains zero world-specific constants, communicating solely through a hot-swappable peripheral `AdapterSpec` (`adapter_core_decoupled_equivariance`), enabling zero-reengineering transplant of one fixed mind across distinct blind environments.

---

## 3. Three-Proposition Weber Confinement & Transparent `PL1–PL7` Audit

A subtle but critical precision defect arises whenever a verification library conflates *boundedness on a finite sweep* with *asymptotic scale-invariance*. In `physis-dynamics`, we enforce a strict mathematical separation among three distinct propositions governing the Naka–Rushton Weber adapter
$$w(x; \varepsilon, \bar{s}) := \frac{x}{|x| + \bar{s} + \varepsilon}, \qquad \varepsilon > 0,\;\; \bar{s} \ge 0,$$
and explicitly separate the 7-section Lean theorem suite (`PhysicalLawContract.lean`, `§1–§7`) from the 7 runtime `MindSpec`/`AdapterSpec` checks executed in Python.

### 3.1 The Three Distinct Weber Propositions

**Proposition 3.1 — Pointwise Confinement (`certify_weber_pointwise_confinement`).**
- **Lean 4 Anchor:** `Physis.Developmental.weberNorm_abs_lt_one` (with `Physis.Developmental.weberNorm_odd`, `Physis.Developmental.weberNorm_lipschitz`).
- **Exact Premises:** $x \in \mathbb{Q}$, $\varepsilon > 0$, $\bar{s} \ge 0$.
- **Exact Conclusion:** Since $|x| + \bar{s} + \varepsilon > |x| \ge 0$, we have strictly $|w(x; \varepsilon, \bar{s})| < 1$ for *every* finite rational input $x$, odd symmetry $w(-x; \varepsilon, \bar{s}) = -w(x; \varepsilon, \bar{s})$, and global Lipschitz constant $1/(\bar{s} + \varepsilon)$.

**Proposition 3.2 — Nontrivial Finite-Sweep Confinement (`certify_weber_finite_sweep_confinement`).**
- **Lean 4 Anchor:** `Physis.Developmental.weberNorm_abs_lt_one`.
- **Exact Premises:** A valid `AdapterSpec`, a sequence of positive rational scale multipliers `scales`, **and** two explicit nontriviality guards: `len(scales) >= 2` and $\max(\mathrm{scales}) / \min(\mathrm{scales}) \ge R_{\min}$ (default `required_min_ratio = Fraction(400, 1)`, matching the `W3` $400\times$ external sensor sweep such as `scales = (Fraction(1, 20), Fraction(1, 1), Fraction(20, 1))`).
- **Vacuity refusal (refuted receipt, not silent pass):** Passing a degenerate single-point sweep `scales = [1]` or a narrow sweep `scales = [1, 10]` (ratio `10 < 400`) returns a sealed **refuted certificate receipt** (`holds = False`, `applicability_status = "refuted"`, `certificate_status = "bounded_incomplete"`) rather than raising an unhandled exception or silently certifying.

**Proposition 3.3 — Asymptotic Simultaneous Signal-and-Background Scaling (`certify_weber_asymptotic_simultaneous_scaling`).**
- **Lean 4 Anchors:** `Physis.Developmental.weberNorm_asymptotic_scale_free`, `Physis.Developmental.weberNorm_scale_invariant`.
- **Exact Lean 4 Statement (`x != 0` required):** Whenever $c > 0$, $\varepsilon > 0$, $\bar{s} \ge 0$, and **$x \ne 0$**, scaling **both** the instantaneous percept $c x$ **and** the adaptive running background scale $c \bar{s}$ simultaneously while holding the fixed numerical floor $\varepsilon > 0$ constant satisfies the proved Lean envelope:
  $$\left|w(c x;\, \varepsilon,\, c \bar{s}) - \frac{x}{\bar{s} + |x|}\right| \le \frac{\varepsilon}{c\,(\bar{s} + |x|)},$$
  and in fact obeys the tighter exact algebraic identity
  $$\left|\frac{x}{|x| + \bar{s}} - w(c x;\, \varepsilon,\, c \bar{s})\right| = \frac{|x|\,\varepsilon}{(|x| + \bar{s})(c(|x| + \bar{s}) + \varepsilon)} \le \frac{\varepsilon}{c\,(\bar{s} + |x|)} \xrightarrow[c \to \infty]{} 0.$$
  Passing $x = 0$ fails the explicit Lean premise `h_x_nonzero` and returns a refuted receipt (`holds = False`, `applicability_status = "refuted"`).
- **Worked exact `Fraction` contrast ($x = 1/2, \bar{s} = 1/2, \varepsilon = 1/16$):**
  - Target scale-free limit: $x / (|x| + \bar{s}) = (1/2) / (1/2 + 1/2) = 1/2$.
  - **Simultaneous scaling $(c x, c \bar{s})$:**
    - At $c = 1$: $w(1/2;\, 1/16,\, 1/2) = \frac{8}{17} \approx 0.47059$ (error $1/34 \le 1/16$).
    - At $c = 10$: $w(5;\, 1/16,\, 5) = \frac{80}{161} \approx 0.49689$ (error $1/322 \le 1/160$).
    - At $c = 100$: $w(50;\, 1/16,\, 50) = \frac{800}{1601} \approx 0.49969$ (error $1/3202 \le 1/1600$).
  - **Fixed-background counterexample ($c x$ with unscaled $\bar{s} = 1/2$):** At $c = 100$, $w(50;\, 1/16,\, 1/2) = \frac{800}{809} \approx 0.98888 \to 1$, **destroying** the interior contrast ratio $1/2$ and saturating onto the rail! That is why `Physis.Developmental.adaptiveBackgroundODE_tracksSignalScale_vs_constantTargetFakeODE` proves an adaptive background ODE tracking signal scale is strictly required for true scale-free perception.

### 3.2 Lean 4 `PhysicalLawContract` (`§1–§7`) vs. Python Runtime `audit_pl1_pl7_contract_obligations`

To eliminate any numbering ambiguity, we explicitly separate the **7-section Lean 4 theorem suite (`PhysicalLawContract.lean`)** from the **7 runtime `MindSpec`/`AdapterSpec` checks currently executed in Python**:

#### Table 3.2A — Compiled Lean 4 `PhysicalLawContract.lean` Sections (`§1–§7`, Verbatim Order)

| Lean Section | Physical-Law Requirement (`PhysicalLawContract.lean`) | Compiled Lean 4 Anchors (`Physis.Developmental.*`) | Formal Refutation / Anti-Shortcut Witness |
| :---: | :--- | :--- | :--- |
| **`§1 (PL1)`** | **Embryological Template Uniformity vs. Bespoke Widgets** | `stampedPatchGraph_patchPerm_and_colPerm_equivariant`, `stampedPatchMetabolicCost_nonneg_invariant_and_linear` | `bespokePatchWidget_refutes_template_interchangeability` |
| **`§2 (PL2)`** | **Thermodynamic Valence No-Arbitrage (Second Law of Motivation)** | `thermodynamicValence_awakeRest_nonpos`, `thermodynamicValence_closedCycle_noArbitrage` | `asymmetricClimb_mints_closedCycle_arbitrage`, `awakeHealingReward_mints_stationary_arbitrage` |
| **`§3 (PL3)`** | **Asymptotic Spectral & Sleep Conservation vs. Rank-1 Collapse** | `zeroMeanNoise_odd_and_midpoint_zero`, `centeredSlotCompetition_sum_zero_and_equivariant`, `offDiagGramEnergy_nonneg_and_zero_of_ortho`, `mandatorySleepTwin_awakeFrozen_and_totalBox` | `offDiagGramEnergy_collinear_rankOne_strict_pos`, `uncenteredCommonDrive_contracts_slotGap_to_rankOne` |
| **`§4 (PL4)`** | **Quotient-Exact Full-Scale Certification & Ontogenetic `H_mat: 0 -> 1` Authority** | `quotientExactDotBound_and_attainment`, `ontogeneticEffectorDrive_newborn_and_adultAuthority` | `deadzoneTransfer_catatonic_blackHole`, `uncompensatedWidthMean_starves_at_large_scale`, `unencephalizedSpinalCPG_inverts_adult_cortex` |
| **`§5 (PL5)`** | **Strict Humoral Body–Brain Firewall & Egocentric Frame Invariance** | `humoralCovarianceDocking_equivariant_and_valenceAlign`, `egocentricFrame_rotationInvariant_vs_allocentricCompassLeak` | Allocentric compass leak breaks rotation invariance. |
| **`§6 (PL6)`** | **Closed Re-Afference, Ideomotor Pullback, Activity-Gated Calibration & Contextual Agency** | `secondaryPredictorTD_closedLoop_noArbitrage_vs_rawLevel_wirehead`, `arborShutoff_below_ouCeiling_vs_immortalNoiseFloor`, `dualReafference_spindleAndCorollary_equivariant_and_bodyDimIndependent`, `ideomotorForwardPullback_equivariant_goalAligned_and_deadEffectorZero`, `activityGatedCalibration_boxInvariant_idleSleepFrozen_and_metamorphicReopen`, `contextualAgencyMismatch_painlessTaper_nonzeroFloor_and_genrePreselection` | Raw-level wireheading, immortal arbor noise floor, and dead-effector nonzero pullback refuted. |
| **`§7 (PL7)`** | **Scale Homogeneity, Adaptive Weber Invariance, Sleep-Frozen Valence Scale & $\sqrt{d}$ Arbor** | `adaptiveBackgroundODE_tracksSignalScale_vs_constantTargetFakeODE`, `dimensionlessPredictiveRatio_scaleHomogeneous_and_dutyMatchedAgencyEquilibrium`, `wakeFrozenValenceScale_preservesClosedCycleNoArbitrage_vs_wakingScalePump`, `sqrtDimArborScaling_invariantAcrossWidths_vs_fixedArborLargeScaleImmortal` | Constant-target fake ODE, waking valence scale pump, and fixed-arbor large-scale immortality refuted. |

#### Table 3.2B — Python Runtime Auditor (`audit_pl1_pl7_contract_obligations` in `physis_dynamics/certificates.py`)

Separately from Table 3.2A, the executable helper `audit_pl1_pl7_contract_obligations(mind, adapter, scales, required_min_ratio=Fraction(400, 1))` performs **7 runtime `MindSpec`/`AdapterSpec` checks** (never claiming all of `PL1–PL7` from Weber confinement alone, and explicitly separating `3` formally discharged rational checks from `4` structural `MindSpec` attribute declarations):
- **Formally discharged at runtime (`3`):** `PL2` positive-floor denominators & exact CFL pins (`0 < dt < 1, dt*lam <= 1, dt*lam_sleep <= 1, eps > 0, bar_s >= 0`), `PL3` finite-sweep Weber confinement meeting `required_min_ratio`, and `PL4` exact `Fraction(0)` $S_K$ equivariance for both `weberNorm` and `leakyFieldStep`.
- **Structural `MindSpec` declarations checked at runtime (`4`):** `PL1` closed 7-species grammar (`max_gain <= 16`, no fuzzy max/min), `PL5` endogenous continuous time (`has_step_counter == False`), `PL6` causal reachability (`all_states_causally_reachable == True`), and `PL7` world-blind core (`has_world_stencil == False`).
- **Explicit boundary:** Runtime Python certificates for Lean's valence no-arbitrage (`§2`), Gram energy (`§3`), egocentric rotation (`§5`), and $\sqrt{d}$ arbor (`§7`) live as machine-checked Lean 4 theorems in Table 3.2A and are **not** executed inside `audit_pl1_pl7_contract_obligations`.

---

## 4. Discrete Positive-Cone Embodied Control & Clean-Room Bridges (`Physis.Discrete.*`)

Complementing continuous `D1–D6` substrates, `PHYSIS` formalizes a second, discrete positive-cone embodied controller substrate built directly atop `arche-dynamics` (`Arche.*`) and `theia-dynamics` (`Theia.*`, `import theia_dynamics as theia`) with `7` clean-room Lean 4 modules (`29` primary theorems, `0` proprietary runtime/console tokens).

### 4.1 Three-Timescale Memory Insulation, Separatrix Band & Sub-Critical Working Bridge

Discrete embodied control requires reconciling three conflicting timescales without post-birth weight surgery:
1. **Working hypothesis slate (`rej` / active shortlist):** Rapidly tracks per-channel rejection within a single modal layer and clears once a transition succeeds. Consistent with `P01`, $m_{\mathrm{crit}} = 4 g_L / g = 64/11 \approx 5.818$ is the **`tau = 0`** smooth quadratic saddle-node threshold (where $m < 64/11$ decays *asymptotically* toward `0` without a non-zero latch). **Finite-step extinction to exact `0.0` requires positive deadzone $\tau > 0$**: at canonical $\tau = 2^{-20}$, sub-critical $m = 5$ reaches exact `0.0` in `17` ticks while $m = 6$ stays latched near `0.587`; at a larger deadzone $\tau = 1/64$, even $m = 6 > 64/11$ extinguishes to exact `0.0` at tick `33`.
2. **Waking episodic scratchpad (`is`):** Records transient same-day aversive encounters and flushes cleanly when escaping an over-constrained modal dead-end.
3. **NREM consolidated slow memory (`id`):** Distills verified waking habits across sleep while remaining completely insulated from awake drift (`Physis.Discrete.VCMSBoundedTableLaws.VCD_02_nrem_sleep_distillation_consolidates_waking_latch_with_zero_awake_slow_drift`, `VCD_03_two_phase_dawn_deficit_resets_episodic_milestone_chain_while_preserving_consolidated_slow_synapse`).

Within waking rejection, a **winner-isolation separatrix band** ($u_{\mathrm{loss}} \in [0.24, 0.34]$) separates the punished action channel from unpunished sibling channels so aversive feedback latches strictly onto the failing channel without causing mass-channel rejection spillover. Additionally, `WeberAndAssessorEquivariance.lean` proves strict $(-1, 1)$ confinement (`Physis.Developmental.byrnesResidualAssessor_abs_lt_one`) and exact $S_K$ permutation equivariance (`Physis.Developmental.permVec_byrnesResidualAssessor_equivariant`, certified in `PHYSIS-C08-BYRNES-ASSESSOR`) for the positive-cone Byrnes residual-assessor channel operator.

### 4.2 Positive-Cone De Morgan Loop Breakers & `(K-1)`-of-`K` Anti-Coffin (`DLB_01`–`DLB_03`)

In a strictly positive-cone ($s_e \ge 0$, no negative weights) embodied controller, two classic failure modes arise: (a) a punished transition producing large visual change $\Delta V$ can leak spurious "relief" if silence gating is naive, and (b) rejecting all $K$ available motor channels sequentially locks the organism into a permanent **all-blocked coffin** (catatonia).

**Theorem 4.1 (De Morgan Silence Gating, `(K-1)`-of-`K` Anti-Coffin & Overlay Duty Watchdog).**
- **Lean 4 Anchors:**
  - `Physis.Discrete.DemonLoopBreakersAndOverlayFlagger.DLB_01_de_morgan_numerator_silence_gate_eliminates_punished_transition_relief_leak`
  - `Physis.Discrete.DemonLoopBreakersAndOverlayFlagger.DLB_02_de_morgan_conjunctive_anticoffin_preserves_k_minus_1_latches_without_peer_erosion`
  - `Physis.Discrete.DemonLoopBreakersAndOverlayFlagger.DLB_03_rolling_window_overlay_duty_catches_pingpong_oscillator_missed_by_instantaneous_streak`

1. **Two-stage De Morgan silence gate (`DLB_01` — conditional on `hquench`, NOT universal for every `u_loss > 0`):**
   - **Lean 4 `DLB_01` formulation:** Evaluates the 3-factor cubic hyperedge `[lprev_c, lq_c, dv_c]` (`z_lp * z_lq * dv`) through `Arche.Core.ol1Step` with positive deadzone $\tau > 0$. Exact `0` relief (`dv_clean == 0`) holds whenever the aversive input $u_{\mathrm{loss}}$ is strong enough to satisfy `DLB_01`'s quenching threshold `hquench` (e.g., within the winner-isolation band $u_{\mathrm{loss}} \in [0.24, 0.34]$).
   - **Python helper vs. deadzone thresholding:** `demorgan_silence_gate_exact(7/25, 4/5)` computes the quadratic numerator `lq2^2 * dv` (where `loss_quiet2 ≈ 2.19e-4 > 0` before thresholding) and attains exact `0` on `dv_clean` via `shrinkTau(..., tau_gate = 1/1024)`; `certify_demorgan_silence_gate` (`PHYSIS-C06-DEMORGAN-SILENCE`) dynamically verifies both the Lean `hquench` inequality and the exact `0` post-threshold output.
   - **Weak-loss counterexample:** At weak aversive input $u_{\mathrm{loss}} = 1/1000 > 0$, `hquench` fails and `demorgan_silence_gate_exact(1/1000, 4/5)` returns `dv_clean ≈ 0.1987 > 0` (`silenced_exact_zero = False`). Exact zeroing therefore requires sufficient aversive magnitude satisfying `hquench`, not merely $u_{\mathrm{loss}} > 0$.
2. **$S_K$-symmetric `(K-1)`-of-`K` anti-coffin (`DLB_02`):** Consider $K \ge 2$ symmetric motor channels with rejection latches $r_0, \dots, r_{K-1} \in \{0, 1\}$. The conjunctive De Morgan detector triggers **if and only if** all $K$ channels become blocked simultaneously ($\prod_{j=0}^{K-1} r_j = 1$):
   - **Worked exact check for $K = 7$ channels (`certify_anti_coffin_loop_breaker`):** After rejecting channels $0, 1, 2, 3, 4, 5$ sequentially (`6 = K - 1` latches active), the conjunctive product equals $0$: all `6` latches remain intact with **zero peer erosion**, channeling exploration cleanly onto the sole surviving channel $6$. If channel $6$ also fails (`7 = K` latches active), the conjunctive detector fires an AC-coupled refractory monostable pulse that flushes transient `rej` latches and the waking episodic scratchpad `is` back to `0`—breaking the coffin deterministically—while sparing NREM-consolidated slow memory `id`. Note that in the Python reference helper `select_channel_symmetric`, exact numerical score ties are broken deterministically by lowest index (strictly $S_K$-equivariant on distinct scores).
3. **Rolling-window overlay duty watchdog (`DLB_03`):** Instantaneous consecutive-tick streak counters miss period-2 ping-pong oscillators that alternate into and out of a modal overlay every tick. A rolling-window duty monitor catches every ping-pong cycle alongside the full 6-class behavioral watchdog (`MENU`, `CATAT`, `NOOP`, `LOOP`, `LOCK/CHORD`, `ZERO_FORWARD_PROGRESS_VELOCITY`).

### 4.3 Nested Modal Stacks, Multi-Phase Dentate Isolation, Chart Growth & Scrubbed Pointer-Table Dispatch

Four additional discrete Lean 4 families formalize how embodied agents navigate nested modal interfaces, avoid cross-milestone memory bleed, recruit new spatial charts on demand, and verify bounded deterministic state tables:

| Discrete Module (`Physis.Discrete.*`) | Key Compiled Theorems | Exact Formal Mechanism |
| :--- | :--- | :--- |
| **`ModalMenuStackAndVisualReset`** | `MMS_01`–`MMS_06` | Proves a pay-only sticky slate deadlocks on zero-pay modal layer pops whereas retinal visual-flux $\Delta V$ clears the slate (`MMS_01`); nociceptive relief sustains stack unwind with zero entry farming (`MMS_02`); foreground modal frames gate off background overworld readout (`MMS_03`); local cursor differentials break macro collisions (`MMS_04`); awake motor-silence urgency breaks catatonia (`MMS_05`); monotone loop-quorum hysteresis (`MMS_06`). |
| **`MultiPhaseDentateAndMilestone`** | `MPD_01`–`MPD_04` | Proves zero-hop pay bleeds across milestone boundaries whereas vetoed delay stages achieve exact zero bleed (`MPD_01`); phase-gated dentate isolation prevents phase-0 bleed into phase-1 (`MPD_02`); mod-3 milestone ring vs. monotone shift retention (`MPD_03`); learned habit peer shunting suppresses innate babble while preserving novel exploration (`MPD_04`). |
| **`EmergentChartGrowthAndSubgoal`** & **`ChartGrowthAndStabilization`** | `ECG_01`–`ECG_05`, `chartAtlas_*` | Unrecruited virgin charts exert exact zero drag (`ECG_01`, `chartAtlas_dormantTerritory_exactZero_and_zeroDrag`); imprinted barcodes override aliased exceptions locally without parent erasure (`ECG_02`); appetitive arrival re-afference chains zero-pay subgoals with zero retreat farming (`ECG_03`); multi-sleep backward value propagation (`ECG_04`); NREM self-pruning recycles unconsolidated flukes while keeping myelinated charts (`ECG_05`). |
| **`VCMSBoundedTableLaws`** & **`DelayedMemoryVCMSBridge`** | `VCD_01`–`VCD_06`, `guarded_dispatch` | Clean-room scrubbed theorems for local off-center surround quenching (`VCD_01`), NREM sleep consolidation with zero awake slow drift (`VCD_02`), two-phase dawn reset (`VCD_03`), kill-before-read Mealy projection (`VCD_04`), sub-byte reachable constant-bit narrowing (`VCD_05`), and verified prefix-bounded little-endian pointer-table dispatch (`VCD_06` + `DelayedMemoryVCMSBridge.guarded_dispatch`). |

All discrete modules preserve 100% Lean 4 kernel `Expr` alpha-equivalence while maintaining **zero** proprietary hardware, console, emulator, or binary-image tokens across every byte of the public packages.

### 4.4 Continuous–Discrete Correspondence & Conditional Obstructions (`Physis.Bridge.ContinuousDiscreteCorrespondence`)

A natural mathematical question is how continuous `Physis.Developmental.*` (`D1–D6` signed explicit-Euler leaky fields on $\mathbb{R}$) and discrete `Physis.Discrete.*` (`OL1–OL2` positive-cone saturating hypergraphs with deadzone `shrinkTau` and integer edge multiplicities on $[0, 1)$) relate across shared dynamical regimes. The 36th Lean 4 module **`Physis.Bridge.ContinuousDiscreteCorrespondence`** (`10` `law`-extent declarations, `0 sorry`, `[Classical.choice, Quot.sound, propext]`, paired with `8` exact-`Fraction` Semantic `C14` v3 certificates `PHYSIS-C09`–`PHYSIS-C16` in `physis_dynamics.bridge` carrying explicit `excluded_generalizations`) establishes exact correspondence on specified positive-cone families, quantitative approximation bounds in additional scalar regimes, and five conditional obstructions to extending these correspondences under the stated representation, coefficient, and scheduling constraints.

**Theorem 4.2 (Theorem-Scoped Positive-Cone Equality, Dual-Rail Co-Contraction, Scalar Error Envelopes & Five Conditional Obstructions).**
- **Lean 4 Anchors (`Physis.Bridge.ContinuousDiscreteCorrespondence.*`):**
  1. **One-Step Positive-Cone Leaky–Weber Operator Equality (`C1_exact_positive_cone_leaky_weber_conjugacy`, companion `C1_single_rail_negative_input_obstruction`):** On the nonnegative ray $x \ge 0$ at zero deadzone $\tau = 0$ and matched relaxation rate $r = \Delta t \cdot \lambda \le 1$, the single-step update `posConeWeberStep dt lam eps bar_s 0 x` equals `leakyFieldStep dt lam x (lam * weberNorm eps bar_s x)` identically (specializing to `motiveForce x eps` at $\bar{s} = 0$), commutes synchronously with every $S_K$ channel permutation, and preserves multi-timescale octave Euler stability across all $k \in \mathbb{N}$ (`PHYSIS-C09`). *Scope boundary:* this is a **one-step** operator identity on $x \ge 0, \tau = 0$ (not an unconditional equivalence on signed states $x < 0$, positive deadzone $\tau > 0$, or coupled multi-organ architectures); on $x < 0$, `C1_single_rail_negative_input_obstruction` shows signed `weberNorm` is strictly negative while fixed-coordinate single-rail nonnegative clamping vanishes.
  2. **Fixed Cross-Shunted Dual-Rail Co-Contraction Identity (`C1_dual_rail_signed_weber_cocontraction_identity`):** Cross-shunted dual positive-cone rails $(x^+, x^-) \in [0, \infty)^2$ satisfy the exact identity
     $$F^+ - F^- = \frac{x^+ - x^-}{\varepsilon + \bar{s} + |x^+ - x^-| + 2 \min(x^+, x^-)},$$
     realizing signed `weberNorm eps bar_s (x^+ - x^-)` **if and only if** $x^+ = x^- \lor \min(x^+, x^-) = 0$, and strictly damping output magnitude whenever $x^+ \ne x^-$ and $\min(x^+, x^-) > 0$ (`PHYSIS-C10`). *Scope boundary:* decoupled dual-rail algebraic operator; does not assert full multi-organ equivalence.
  3. **Scalar Contractive All-Time Uniform vs. Non-Contractive Finite-Horizon Grönwall Error Bounds (`abs_shrinkTau_sub_le`, `C1_contractive_deadzone_all_time_uniform_error_bound`, `C1_lipschitz_finite_horizon_gronwall_deadzone_bound`):** Pointwise deadzone perturbation obeys $|\mathrm{shrinkTau}\,\tau\,y - y| \le \tau$. For any **scalar** $L$-Lipschitz operator $F : \mathbb{R} \to \mathbb{R}$ with $0 \le L < 1$, $r \in (0, 1]$, and $\tau \ge 0$, iterated `contLeakyIter` vs. `discLeakyIter` trajectories obey the **all-time uniform** bound $(1 - r(1 - L))^t |x_0 - z_0| + \tau / (1 - L)$ for all $t \in \mathbb{N}$—specializing at $\tau = 0, x_0 = z_0$ to exact iterated $t$-step trajectory equality along scalar trajectories (`PHYSIS-C11`). For general scalar $L > 1$ (e.g., bistable quadratic latches), only a **finite-horizon** discrete Grönwall bound $(1 + r(L - 1))^t |x_0 - z_0| + \tau ((1 + r(L - 1))^t - 1) / (L - 1)$ (growing exponentially in $t$, **not** uniform as $t \to \infty$) is proved, paired with the single-step quadratic $O(\Delta t^2)$ Euler half-grain bound `leakyFieldStep_half_grain_bound` (`PHYSIS-C12`).
  4. **Conditional Obstruction 1 — Fixed-Coordinate $r = 1$ Deadzone Collapse vs. Zero-Drive Euler Positivity (`C1_obstruction_deadzone_noninvertible_vs_euler_positivity`):** Under $0 < \Delta t \cdot \lambda < 1$, zero-drive explicit Euler stays strictly positive, strictly decaying, and strictly injective for all $n \in \mathbb{N}$, whereas $r = 1$ deadzone `shrinkTau` collapses every pair $0 < x_1 < x_2 \le \tau$ non-invertibly to `0` in one tick (`PHYSIS-C13`). *Excluded generalizations:* does not apply to fractional relaxation $0 < r < 1$ (which preserves geometric tails per `CTS_06`) and does not claim global topological nonconjugacy under arbitrary nonlinear homeomorphisms.
  5. **Conditional Obstruction 2 — Unadjusted Quadratic Latch Saddle-Node Gap Divergence (`C1_obstruction_saddle_node_gap_infinite_horizon_divergence`):** Built directly atop `Arche.Phase.CTS01_05_PhaseAndQuorum.{cts01a,cts01b}`: for every $m_s > 0$ and every $\tau \in (0, 1)$, there exists a load $c \in (c^*(m_s, \tau), m_s / 4)$ such that from $z_0 = 1/2$, the $\tau = 0$ trajectory persists at $\ge 1/2$ for all $t \in \mathbb{N}$ while the $\tau > 0, r = 1$ trajectory collapses to exact `0` at some finite tick $T$, yielding $\ge 1/2$ divergence at identical unadjusted $(m_s, c)$ (exact witness $m_s = 16, \tau = 1/5, c = 7/2$ collapses at $T = 3$, `PHYSIS-C14`). *Excluded generalizations:* refutes uniform infinite-horizon $\tau \to 0$ continuity under naive parameter reuse at fixed $c$; does not rule out parameter-remapped loads or arbitrary nonlinear coordinate transformations.
  6. **Conditional Obstruction 3 — Single-Edge Bounded Integer-Multiplicity Quantization Gap (`C1_obstruction_native_integer_multiplicity_quantization_gap`):** Against any bounded **single-edge** integer multiplicity alphabet $m \in \{0, \dots, M_{\max}\}$ ($M_{\max} \ge 1$) at fixed $(g, g_L, z)$, continuous midpoint weight $w = 1/2$ maintains a uniform positive response gap $\ge g z g_L / (2 (g_L + g M_{\max} z)^2)$ from every `monomialResponse g gL m z` (`PHYSIS-C15`). *Excluded generalizations:* does not preclude rescaling conductance ratios $g / g_L$ or multi-node rational circuit encodings.
  7. **Conditional Obstructions 4–5 — Fixed Single-Rail Zero-Sum, Stiff Euler Sign-Flip & Sequential Gauss–Seidel $S_2$ Asymmetry (`C1_obstruction_single_rail_zerosum_and_async_gauss_seidel_asymmetry`):** (a) Every nonnegative vector $z \in [0, \infty)^n$ with $\sum_i z_i = 0$ vanishes identically ($z = 0$); (b) stiff Euler CFL $1 < \Delta t \cdot \lambda < 2$ flips polarity ($-x_0 < x_1 < 0$) whereas convex positive-cone rates $r \in (0, 1]$ stay nonnegative; and (c) on a symmetric 2-node mutual shunt with $0 < g \le g_L$ and $z_0 > 0$, sequential Gauss–Seidel evaluation strictly increases node 2 over synchronous Jacobi ($f(z_0, z_0) < f(z_0, f(z_0, z_0))$), breaking $S_2$ channel symmetry in one sweep (`PHYSIS-C16`). *Excluded generalizations:* applies to single-rail nonnegative coordinates and sequential Gauss–Seidel scheduling; does not rule out dual-rail opponent circuits, synchronous updates, or arbitrary nonlinear coordinate changes.

| Axis | What Is Formally Proved (`Physis.Bridge.ContinuousDiscreteCorrespondence`) | Explicitly Excluded / Open Beyond the Compiled Theorems |
| :--- | :--- | :--- |
| **Domain (Positive vs. Signed)** | Exact one-step equality on $x \ge 0$ (`C1`); dual-rail co-contraction on $[0, \infty)^2$ (`C1_dual_rail_*`); single-rail collapse on $x < 0$. | Signed single-rail equivalence; multi-organ signed dynamics. |
| **Deadzone ($\tau = 0$ vs. $\tau > 0$)** | Exact equality at $\tau = 0$; $|\mathrm{shrinkTau}\,\tau\,y - y| \le \tau$; uniform $\tau/(1-L)$ for scalar $0 \le L < 1$; $r=1$ collapse & saddle-node gap divergence at $\tau > 0$. | Exact equality at $\tau > 0$; fractional $0 < r < 1$ finite-time collapse (`CTS_06` preserves tails). |
| **One-Step vs. Iterated Horizon** | `C1` proves one-step equality; `C1_contractive_*` / `C1_lipschitz_*` prove iterated `contLeakyIter` vs. `discLeakyIter` bounds (exact at $\tau = 0, x_0 = z_0$). | Unconditional iterated equivalence under signed, time-varying, or coupled multi-organ forcing; uniform $t \to \infty$ bounds for $L > 1$. |
| **Representation & Scheduling** | Conditional obstructions for fixed coordinates, single-edge integer $m \le M_{\max}$, unadjusted $(m_s, c)$, and sequential Gauss–Seidel on a 2-node shunt. | **Open research question:** existence or non-existence of general nonlinear topological conjugacy / homeomorphisms between full coupled architectures under arbitrary coordinate changes. |

**Architectural Decision & Open Research Question:** `Physis.Developmental.*`, `Physis.Discrete.*`, and `Physis.Bridge.*` are preserved as three explicit sub-namespaces because direct naive identification fails across the five conditional obstructions above. Whether a general nonlinear topological conjugacy exists across arbitrary coordinate changes of the full coupled continuous and discrete architectures remains an open research question.

---

## 5. Blind Physical Worlds (`W1–W10`) & Non-Invasive Observatory (`physis-lab`)

### 5.1 The `W1–W10` Blind Physical-World Contracts

An organism's adaptive performance is scientifically meaningless unless the environment itself satisfies formal anti-cheat invariants (proved in Lean `BlindWorldContract` and `WorldBooksAndMeasures`, with `W1`, `W4`, `W5`, and conservation runtime certificates in `physis-worlds`):

- **`W1` Quiescent stationarity (`quiescentFixedPoint_iter`, `alternatingFlicker_refutes_quiescent_stationarity`):** Under zero organism drive, an undisturbed quiescent world stays at its exact fixed point; alternating flicker worlds are formally refuted.
- **`W2` Continuous unbroken life (`in_play == 1`) & coupled box invariance (`coupledBox_iter_invariant`):** Zero hidden episode resets, zero teleportation, and coupled organism-world dynamics stay inside their exact certified invariant box at every tick.
- **`W3` $400\times$ external sensor scale invariance:** Rescaling world sensory outputs across a $400\times$ dynamic range (`[1/20, 20]`) must leave Weber-adapted organism dynamics invariant up to the $O(\varepsilon/c)$ floor (Proposition 3.3).
- **`W4` Conjugation bisimulation (`conjugatedWorld_coupled_iter_bisimulation`, `conjugatedWorld_scaled_payoff`):** Permuting sensory and effector channels of the world by $\pi \in S_K$ produces a bit-for-bit bisimilar trajectory under the correspondingly permuted organism state.
- **`W5` $S_K$ anti-savant newborn orbit ceiling (`blindNewborn_orbit_chance_ceiling`, `privilegedActionZeroWorld_refutes_perm_invariance`):** Averaged over the $S_K$ symmetry orbit of channel permutations, any blind newborn organism's expected first-step hit rate is bounded strictly by the exact symmetry chance ceiling $R/K$ (e.g., $1/7$ for one valid action among $K = 7$ channels). Worlds that secretly privilege index `0` violate `W5` (`privilegedActionZeroWorld_refutes_perm_invariance`). Genuine development requires **`Experienced >> Newborn`** strictly above the $R/K$ chance ceiling with zero supervised `(X, Y)` flashcards.
- **`W6–W10` Conservation books, light cones, universal switch, and one-way glass (`ledger_telescopes`, `localLaw_lightCone`, `reactionNetwork_conserves_totals`, `oneWayGlass_run`, `clippedDeposit_destroys_matter`, `firstComeGrant_refutes_body_blindness`, `recipeByName_refutes_name_blindness`):** World ledgers telescope exactly without silent mass clipping (`clippedDeposit_destroys_matter`), causal influence obeys discrete light-cone locality (`localLaw_lightCone`), multi-agent resource allocation is body-blind and name-blind (`floorGrant_body_blind`, `propertyRead_name_blind`), and observation obeys one-way glass (`oneWayGlass_run`).

### 5.2 Lean 4 World Models vs. Standalone Python Reference Classes (`physis-worlds`)

To keep mathematical formalizations strictly separated from lightweight standalone Python reference implementations, Table 5.2 lists both columns explicitly:

| Reference Class (`physis_worlds.environments`) | What the Lightweight Python Class Currently Executes | Related Lean 4 Formal Models (`Physis.Developmental.*`, Proved Separately) |
| :--- | :--- | :--- |
| **`DelayedCueForagingWorld`** | 3-phase working-memory corridor (`rest -> cue -> delay -> junction`) with `W1` quiescent rest, $S_K$ actuator permutation (`actuator_perm`), and positive rational scale multiplier (`scale`). | `BlindWorldContract`: `quiescentFixedPoint_iter`, `coupledBox_iter_invariant`, `conjugatedWorld_coupled_iter_bisimulation`, `blindNewborn_orbit_chance_ceiling`. |
| **`ConservedCommonsHabitat`** | Multi-patch exact `Fraction` proportional rationing (`conservation_residual == 0`), `W1` carrying-capacity rest stationarity, and **linear-deficit regrowth** `regen_rate * (r_max - p)` (no collapse at `p = 0`). | `WidthAndHabitatLaws`: `logisticPatchStep_mem_Icc`, `logisticPatchStep_rest_stationary`, `logisticPatchStep_overharvest_regen_collapse` (nonlinear logistic collapse proved in Lean, not in the linear-deficit Python reference class), `pantryTransferStep_mass_conserved`. |
| **`CrucibleShidokuWorld`** | 4×4 Latin-and-2×2-block placement validator (`place`, `is_solved`, default 2 empty cells); no internal solver or `W1–W8` runner. | `ReasoningParity`: `beliefPropStep_mem_Icc`, `arenaMaskedPoolSum_eq_exact_subset` (formalized in Lean independently of the Python validator). |
| **`EmbodiedTownWorld`** | Minimal 5×5 2D torus reference grid (`idle`, `forward`, `turn_left`, `turn_right`, `harvest`) returning `(pos, heading, pay, loss=0)`. | `EmbodiedChartLaws`: `forwardCone_bilateral_symm`, `binauralEar_pos_all_directions_and_bilateral_swap`, `integrityWearStep_sleep_restoration_strict`, `globalLinearPain_sandbox_impossibility`, `chartFiberedPain_separates_stakeholder_vs_sandbox` (formalized in Lean, not simulated in the lightweight Python grid). |
| **`ModalEscapeWorld`** | Clean-room finite-state nested modal stack (`depth >= 1`), neutral `0.0/0.0` + visual-flux `ΔV > 0` layer-pop transition, aversive overlay traps, and arbitrary $S_K$ channel permutation (`0` proprietary assets). | `Physis.Discrete.{DemonLoopBreakersAndOverlayFlagger,ModalMenuStackAndVisualReset}` (`DLB_01`–`DLB_03`, `MMS_01`–`MMS_06`). |

### 5.3 Non-Invasive Readout, Blind Functional Decomposition & Bit-Exact Causal Replay (`physis-lab`)

`physis-lab` implements the external observatory strictly outside the organism-world loop:

1. **One-way-glass recording (`NonInvasiveObservatory`):** Logs per-tick exact rational strings (`pay`, `loss`, `delta_v`), modal depth, overlay flag, anti-coffin flush triggers, blocked latch counts, and 6-class watchdog flags while performing **zero** weight or state mutations on the organism.
2. **Blind functional channel decomposition (`blind_channel_decomposition`):** Given *only* the recorded unlabeled trajectory (zero access to `channel_perm` or world internals), the observatory partitions all $K$ motor channels into discovered quiet-progress channels (`pay > 0, loss == 0`), discovered modal-exit channels (`modal_depth` drops with `loss == 0`), and discovered strictly aversive channels (`loss > 0` with zero progress or exit).
3. **Bit-exact SHA-256 causal replay (`verify_deterministic_causal_replay`):** Executes two independent episodes from identical initial state under a non-trivial channel permutation (default `steps = 24`; `run_all_fast_demos()` runs `channel_perm = (3, 1, 0, 2, 4, 5, 6), steps = 28`) and verifies byte-for-byte identical canonical JSON trace SHA-256 digests (`bit_exact_replay == True`), deterministic modal stack escape (`escaped_modal_stack == True`), and full fast demo suite completion in **`< 0.1 s`** (typically `< 10 ms` on reference hardware) using NumPy only.
4. **Exact rational intervention probes (`physis_lab.interventions`):** Currently implements three self-contained exact-rational probes—`probe_sk_channel_symmetry_intervention` (verifying `Fraction(0)` Weber equivariance under wire permutation), `probe_sleep_distillation_intervention` (comparing awake `gate_sleep = 0` frozen slow weights vs. NREM `gate_sleep = 1` distillation), and `probe_anti_coffin_escape_intervention` (injecting sequential `K`-of-`K` union blocking and verifying flush with `deep_id` preserved).

### 5.4 Standalone Developmental Benchmark Suite (`physis_lab.benchmarks`, `R1–R8`)

To provide reproducible empirical evidence cleanly separated from mathematical symmetry proofs, `physis-lab` (`v0.1.4`) re-exports the pure-stdlib `8`-regime continuous-life developmental benchmark suite (`physis_lab.benchmarks`, `0` `torch`, `0` `numpy`, bit-for-bit repeatable SHA-256 receipt bundle `70f61f701e97cc9c`). All organisms start from symmetric zero weights (`W_fast = W_slow = W_fwd = 0`) with zero external weight edits and run unbroken `in_play == 1` lives inside an unlabeled egocentric humoral firewall (`PL1–PL7`, `P1–P7`), reported across four strictly separated layers:

- **Layer I — Structural Contract Correctness (`R3` + `7/7` `--self-test`):** Exact `Fraction(0)` coupled 24-tick $S_4$ conjugation residual, exact `W5` newborn orbit mean `1/4 == R/K`, exact `0.0` 2D torus egocentric rotation residual (`0°/90°/180°/270°`), `0.0` awake `W_slow`/`sigma_val_slp` drift, `0` exact `Fraction` commons mass residual, and `7/7` fail-closed refusals on planted allocentric GPS leaks, valence arbitrage, awake healing, slot bias, awake slow-weight writes, waking valence-scale writes, and receipt tampering.
- **Layer II — Demonstrated Adaptation (`R1, R2, R4, R5, R6, R7`):** Mid-life contingency reversal without resets (`R1`: `0.8609 -> 0.2969 -> 0.9359` vs. Frozen Newborn `0.2516`); working-memory drought + `s_gate` sleep consolidation (`R2`: `0.9844` vs. No-Sleep Twins `0.3281`, `+0.6563`); nonlinear logistic commons with genuine irreversible extinction `regrowth(0) == 0` (`R4`: `100%` survival, `0.0` extinct patches, `25.069/30` biomass vs. Greedy `23` ticks, `3/3` extinct); closed-loop egocentric 2D torus foraging (`R5`: `+0.4129` late net intake across `10/10` seeds vs. Newborn `+0.0350`); mid-life cyclic effector permutation recovery (`R6`: `c_cal` melts `0.9961 -> 0.3094 -> 0.9996`, recovering to `+0.4340` vs. Frozen Policy `0.0000`); and paired counterfactual ablations (`R7a` `_slow` sleep twins `+0.6563`, `R7b` `400x` Weber lux shock `0.8563` vs. `0.2625`, and `R7c` exact `Fraction` `DLB_01` `G_num` vs. `G_denom` on `PunishedModalTransitionLoopWorld`: `G_num` silences punished relief to `Fraction(0)` and escapes in `4` ticks [loss `14/25`] whereas `G_denom` leaks `0.6620` relief, self-erases its `NO-GO` latch `20/20` ticks, and traps at depth `2/2` [loss `28/5`]).
- **Layer III — Held-Out Generalization & Honest Adversarial Failure Boundary (`R8`):** Branching independently from the `R5`-experienced adult snapshot with zero trainer signals yields positive zero-shot frozen (`lr = 0`) transfer on unseen `9x9` sparse torus (`H1`: `+0.2850` vs. Newborn `+0.0371`), `2x` hazard density (`H2`: `+0.1729` vs. `-0.0588`), and `10x` sensory scale (`H3`: `+0.3713` vs. `+0.0550`), alongside an explicit **honest zero-shot failure boundary** on inverted nutrient/hazard semantics (`H4`: `-0.1258`, `-0.1875` below Newborn), which only unbroken `in_play == 1` somatic plasticity overcomes (`+0.2325`).
- **Layer IV — Honest Scope Limits:** Low-dimensional reactive local-field benchmarks (`K = 3..8`, `7x7..9x9`, single-agent commons); zero claims regarding episodic mapping, multi-step planning, general intelligence, or biological parity.

---

## 6. Mandatory Five-Tier Epistemic Firewall & Scope Boundaries

Every claim, CLI output, certificate receipt, and manuscript statement across `physis-dynamics`, `physis-worlds`, and `physis-lab` carries an explicit epistemic tier tag (`classify_claim_tier`) preventing category drift between formal theorems and philosophical speculation:

| Tier | Epistemic Category | Exact Evidence Standard & Permitted Claims |
| :---: | :--- | :--- |
| **Tier 1** | **Proved Physical & Mathematical Mechanisms** | Machine-checked Lean 4 primary theorems (`36` modules, `497` primary theorems [`486 law` + `11 point`], `0 sorry`, `[Classical.choice, Quot.sound, propext]`) plus `25` exact `Fraction` Semantic `C14` v3 certificates (`21` in `physis-dynamics` + `4` in `physis-worlds`). |
| **Tier 2** | **Demonstrated Standalone Behaviors** | Reproducible standalone execution in `physis-worlds` + `physis-lab`: 28-tick deterministic blind modal stack escape (`ModalEscapeWorld`), blind channel decomposition, bit-exact SHA-256 causal replay, and the `8`-regime pure-stdlib developmental benchmark suite (`R1–R8` + `7/7` planted-violation refusals in `physis_lab.benchmarks`, `0` proprietary assets). |
| **Tier 3** | **Developmental Hypotheses** | Mechanistic scaling conjectures and long-arc developmental objectives—including multi-episode `Experienced > Newborn` learning curves above the $R/K$ ceiling, open-ended craft/culture emergence, compositional referential language growth, and multi-agent speciation—evaluated outside the fast `physis-lab` demo suite without formal completeness proofs. |
| **Tier 4** | **Operational Interpretations** | Functional engineering vocabulary (somatic deficit, neuromodulator broadcast, sleep distillation, working hypothesis slate, anti-coffin flush) anchored strictly to named equations—never metaphorically inflated or claimed as biological equivalence. |
| **Tier 5** | **Philosophical Conclusions** | **Explicitly out of scope for formal certification.** `PHYSIS` makes **zero** formal claims regarding phenomenal consciousness, subjective experience, sentience, autonomous agency, or moral patienthood. |

### Honest Mathematical & Empirical Limits

1. **No claim of general artificial intelligence, autonomous agency, or biological equivalence:** Tier-1 proofs certify safety boxes, symmetries, no-arbitrage constraints, conservation books, and loop-breaking guarantees; they do *not* prove universal task optimality across arbitrary environments.
2. **Two distinct peer substrates joined by `Physis.Bridge.ContinuousDiscreteCorrespondence` (open general conjugacy question):** `Physis.Developmental.*` (`28` modules on $\mathbb{R}$) and `Physis.Discrete.*` (`7` modules on $[0, 1)$ via `Arche.Core.ol1Step`) are preserved as distinct peer namespaces joined by `Physis.Bridge.ContinuousDiscreteCorrespondence` (§4.4), whose five conditional obstructions block direct identification under the stated fixed-coordinate, single-edge integer-multiplicity, unadjusted-parameter, and scheduling constraints. General nonlinear topological nonconjugacy across arbitrary coordinate transforms of the full coupled architectures is **not** claimed and remains an explicit open research question. Twelve additional cross-engine pure-anatomy modules requiring downstream `ATLAS` algebraic/Hodge/self-reference libraries are explicitly deferred to a future cross-pillar bridge so Pillar IV maintains a clean acyclic dependency DAG.
3. **Zero runtime-witness overclaim:** Not every individual Lean 4 declaration carries its own dedicated Python runtime witness and counterexample; the `25` executable Semantic `C14` v3 certificates cover the core contract families (`D2`/`D3`/`D4`/`D1–D6`, `S_K` Weber & Byrnes equivariance, sleep distillation, the three Weber propositions, `DLB_01`–`DLB_02`, `VCD_06`, all `8` `Physis.Bridge.ContinuousDiscreteCorrespondence` theorems, `W1`/`W4`/`W5`, and commons conservation) with SHA-256 tamper verification, while `audit_pl1_pl7_contract_obligations` runs the 7 `MindSpec`/`AdapterSpec` checks listed in Table 3.2B.

---

## 7. Reproducibility & Verified Prior-Art Positioning

### 7.1 Clean-Environment Zero-`torch` Verification Protocol (Python 3.10+)

All three `PHYSIS` packages depend strictly on `numpy` + Python stdlib atop `arche-dynamics` and `theia-dynamics`, contain `0` `torch` imports and `0` bare `assert` statements, parse cleanly under Python 3.10 grammar, and pass clean-environment verification (immune to third-party PyPI name collisions via `physis-dynamics` and `theia-dynamics`). Use `-I -B -O -X utf8` on Python 3.10 and `-I -P -B -O -X utf8` on Python 3.11+:

```bash
# 1. Lean 4 kernel verification (36 modules, 0 sorry, [Classical.choice, Quot.sound, propext])
lake build Physis --wfail

# 2. Clean zero-torch Python installation (collision-safe distribution names)
pip install arche-dynamics theia-dynamics physis-dynamics physis-worlds physis-lab

# 3. Verify imports, certificates, blind worlds, and <0.1s causal replay demo
#    (Python 3.10: use -I -B -O -X utf8; Python 3.11+: add -P for safe-path isolation)
python -I -B -O -X utf8 -c "import arche_dynamics as arche, theia_dynamics as theia, physis_dynamics as physis, physis_worlds, physis_lab; print(physis.__version__)"
python -I -B -O -X utf8 -m physis_dynamics self-check
python -I -B -O -X utf8 -m physis_worlds self-check
python -I -B -O -X utf8 -m physis_lab demo
```

### 7.2 Verified Prior-Art Positioning

Every external citation below is drawn strictly from the verified primary bibliography in the self-contained **References** section below (and `REFERENCES.md`):

- **Divisive normalization & Naka–Rushton gain control:** Carandini & Heeger (2012, DOI `10.1038/nrn3136`) synthesized divisive normalization as a canonical cortical gain-control computation. `PHYSIS` formalizes Naka–Rushton Weber normalization in Lean 4 and exact rational certificates by explicitly separating pointwise confinement (`weberNorm_abs_lt_one`), nontrivial $400\times$ finite-sweep confinement, and asymptotic simultaneous signal-and-background scaling for $x \ne 0$ (`weberNorm_asymptotic_scale_free`), proving that fixed-background scaling destroys interior contrast ratios.
- **Symmetry, equivariance & lumpability in coupled networks:** Golubitsky & Stewart (2005, DOI `10.1142/9789812702067_0002`) formalized coupled-cell network symmetry and synchrony, Kemeny & Snell (1960, original Van Nostrand; 1976 Springer UTM reprint, ISBN `978-0-387-90192-3`) established finite-chain lumpability, and Hoel, Albantakis & Tononi (2013, DOI `10.1073/pnas.1314922110`) and Hoel (2025, `arXiv:2503.13395`) examined macro-over-micro and multi-scale causal emergence. `PHYSIS` turns symmetry into an exact `Fraction(0)` anti-cheat contract (`D4`, `W4`, `W5`): channel permutations commute identically with both organism dynamics and blind worlds, pinning any blind newborn strictly to the $R/K$ orbit chance ceiling (`blindNewborn_orbit_chance_ceiling`).
- **Intervention semantics & conserved reaction systems:** Pearl (2009, DOI `10.1017/CBO9780511803161`) formalized interventional `do`-calculus, and Feinberg (2019, DOI `10.1007/978-3-030-03858-8`) established the mathematical theory of chemical reaction networks and stoichiometric conservation. `PHYSIS` brings both disciplines into embodied developmental environments via exact whole-number conservation books (`reactionNetwork_conserves_totals`, `ledger_telescopes`), one-way-glass non-invasive observatories (`oneWayGlass_run`), and exact rational intervention probes plus deterministic causal replay (`physis-lab`).
- **Innate steering subsystem vs. plastic learning subsystem:** Byrnes (2022; OSF Preprints v4, 2026, *Intro to Brain-Like-AGI Safety*, DOI `10.31219/osf.io/fe36n_v4`) articulated the architectural split between an innate subcortical steering/evaluation subsystem and a general-purpose plastic cortical learning subsystem. `PHYSIS` formalizes a strictly bounded, $S_K$-equivariant positive-cone realization of the residual-assessor steering operator (`byrnesResidualAssessor_abs_lt_one`, `permVec_byrnesResidualAssessor_equivariant`, certified in `PHYSIS-C08-BYRNES-ASSESSOR`) under the `D1–D6` humoral firewall without moral scripting or post-birth weight edits.

---

## 8. References

1. Steven J. Byrnes (2022). *Intro to Brain-Like-AGI Safety*. LessWrong and AI Alignment Forum sequence (2022); archived on OSF Preprints, v4 (2026). `DOI: 10.31219/osf.io/fe36n_v4`.
2. Matteo Carandini, & David J. Heeger (2012). *Normalization as a canonical neural computation*. Nature Reviews Neuroscience, 13, 51-62 (published online Nov 2011; print issue Jan 2012). `DOI: 10.1038/nrn3136`.
3. Martin Feinberg (2019). *Foundations of Chemical Reaction Network Theory*. Applied Mathematical Sciences, Vol. 202, Springer. `DOI: 10.1007/978-3-030-03858-8`.
4. Martin Golubitsky, & Ian Stewart (2005). *Synchrony versus Symmetry in Coupled Cells*. In EQUADIFF 2003: Proceedings of the International Conference on Differential Equations, World Scientific, pp. 13-24. `DOI: 10.1142/9789812702067_0002`.
5. Erik P. Hoel, Larissa Albantakis, & Giulio Tononi (2013). *Quantifying causal emergence shows that macro can beat micro*. Proceedings of the National Academy of Sciences (PNAS), 110(49), 19790-19795. `DOI: 10.1073/pnas.1314922110`.
6. Erik Hoel (2025). *Causal Emergence 2.0: Quantifying emergent complexity*. arXiv preprint (DOI: 10.48550/arXiv.2503.13395). `arXiv:2503.13395`.
7. John G. Kemeny, & J. Laurie Snell (1960). *Finite Markov Chains*. D. Van Nostrand (1960); reprinted Springer-Verlag, Undergraduate Texts in Mathematics (1976), Ch. 6 Sec. 6.3. `ISBN: 978-0-387-90192-3 (ISBN-10: 0-387-90192-2)`.
8. Judea Pearl (2009). *Causality: Models, Reasoning, and Inference (2nd ed.)*. Cambridge University Press. `DOI: 10.1017/CBO9780511803161`.
