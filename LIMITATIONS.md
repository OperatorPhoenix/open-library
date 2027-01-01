# Limitations, Counterexamples, and Open Boundaries

## How can I use this?

Treat this page as a field manual of failure modes. Every theorem, certifier, and diagnostic in the collection holds only inside its stated hypotheses. Seeing the exact case where dropping one premise breaks a result is the fastest way to learn what each tool proves.

These counterexamples guard against four common mistakes:

1. Applying a theorem outside its regime, such as using a smooth $\tau = 0$ stability formula on a system with a positive deadzone or assuming a discrete clearing solver reached a fixed point when it stopped at a subsolution.
2. Trusting a quiet floating-point or heuristic pass, such as a `1e-12` tolerance certifying a non-martingale, a `1e-4` Hodge threshold hiding cyclic strain, or a naive Euclidean norm returning `0.0` at `2^-600`.
3. Treating an unavailable bound or budgeted search as an exact proof, such as confusing `None` with `0` error or reading a cap-truncated state reduction as complete.
4. Mixing mathematical theorems with empirical measurements or philosophical conclusions, such as taking idealized zero-leakage circuit equations as bench silicon power or reading structural agency models as proofs of consciousness.

---

## 1. Continuous vs. Discrete Developmental Models (`PHYSIS`)

### 1.1 Exact One-Step Match and Five Conditional Obstructions

Continuous developmental differential equations and discrete positive-cone hypergraph updates are not interchangeable across arbitrary states, deadzones, integer weights, or update schedules.

They agree on a specific regime. On the nonnegative ray ($x \ge 0$) with zero deadzone ($\tau = 0$) and matched relaxation rate ($r = \Delta t \cdot \lambda \in (0, 1]$), `PHYSIS` proves exact one-step update-operator equality. Under forward-invariant nonnegative forcing, that match lifts to finite $T$-step trajectories. Nearby regimes obey uniform all-time $\tau/(1 - L)$ deadzone error bounds for contractive scalars ($0 \le L < 1$), and finite-horizon discrete Grönwall plus $O(\Delta t^2)$ Euler half-grain bounds for $L > 1$.

Outside that matched regime, five conditional obstructions separate naive extensions under fixed coordinates, single-edge integer multiplicities, unadjusted parameters, and fixed schedules:

1. At unit rate ($r = 1$) with positive deadzone ($\tau > 0$), the discrete update collapses the entire positive interval $(0, \tau]$ non-invertibly to `0`. Explicit Euler stepping from positive inputs remains positive for every finite step.
2. Inside the saddle-node gap $c \in (c^*(m_s, \tau),\, m_s/4)$ between the deadzone-shifted rim and the smooth rim, the continuous $\tau = 0$ model holds a high fixed point while the $\tau > 0$ discrete model collapses. The two trajectories diverge by $O(1)$ (`>= 1/2`) in finite time.
3. Under native single-edge integer multiplicities, continuous midpoint weights such as `w = 1/2` cannot be represented without quantization error.
4. On a single nonnegative rail, negative inputs and zero-sum pairs clamp away. Meanwhile, explicit Euler stepping at stiff step-rate $\Delta t \cdot \lambda \in (1, 2)$ flips sign, and blows up for $\Delta t \cdot \lambda > 2$.
5. On a coupled 2-node shunt, synchronous parallel updating preserves permutation symmetry while sequential Gauss–Seidel updating breaks it on the first pass.

None of these five obstructions proves universal impossibility across arbitrary nonlinear coordinate changes. Whether any nonlinear homeomorphism conjugates (or cannot conjugate) the full coupled continuous developmental and discrete positive-cone `PHYSIS` architectures remains an open research problem.

### 1.2 Why One Scale Sample Cannot Certify a Multi-Scale Weber Sweep

Pointwise boundedness ($|w(x)| < 1$) is weaker than multi-scale Weber invariance across orders of magnitude. Testing only `scales = [1]` cannot certify scale invariance.

`physis-dynamics` splits Weber behavior into three separate propositions: pointwise confinement, nontrivial finite-sweep confinement, and asymptotic simultaneous signal-and-background scaling for $x \ne 0$. Passing `scales = [1]` returns a refuted `bounded_incomplete` receipt (`sample_count = 1, scale_ratio = 1, holds = False`). In addition, fixed-grain horizon-1 Cauchy checks fail at the deadbeat CFL boundary ($\lambda = 16, \Delta t = 1/16$), where the multi-grain ratio jumps to `42.34 >> 3/5`. Theorem verdicts therefore bind to the unconditional single-step $O(\Delta t^2)$ bound.

*Go deeper:* [PHYSIS Pillar Guide](research/physis.md) · [`physis`](https://github.com/OperatorPhoenix/physis) · [Publications](PUBLICATIONS.md) (`P09`)

---

## 2. Saturating Hypergraph Thresholds, Decay, Compression, and Repair (`ARCHĒ` & `THEIA`)

### 2.1 Smooth $\tau = 0$ Thresholds Overestimate Survival for Every $\tau > 0$

Using the smooth self-latch saddle-node threshold $c^*(m_s, 0) = m_s / 4$ (dimensionless external shunt `6/11` at self-feedback multiplicity `8`, physical conductance `3/16`) fails whenever a system carries even a tiny positive deadzone $\tau > 0$.

For every $\tau > 0$, the exact critical load shifts below $m_s / 4$ ($c^*(m_s, \tau) < m_s / 4$). A system engineered inside the gap between $c^*(m_s, \tau)$ and $m_s / 4$ looks stable under smooth math but collapses in reality. Separately, instantaneous target confinement ($|F_i(z)| < 1$) does not imply multi-tick trajectory confinement ($|z_i(t)| \le 1$) unless convex relaxation $r_i \in (0, 1]$ and initial confinement $|z_i(0)| \le 1$ also hold.

### 2.2 Finite-Time Extinction Requires Unit Rate ($r = 1$)

Entering a deadzone ($\tau > 0$) above the collapse rim does not guarantee hitting `0` in finite steps. At unit rate $r = 1$, a subcritical trajectory reaches exact `0` in finite ticks. At every fractional rate $0 < r < 1$, exact real arithmetic stays positive along the geometric tail $z(t + d) = (1 - r)^d z(t) > 0$ for every finite step $d$. Conflating the two predicts finite-time silence in leaky circuits that still hold a nonzero geometric tail.

### 2.3 Naive Fiber Averaging Distorts Mixed-Order Networks

Splitting macro-nodes into $M$ clones at fixed canonical gain, or averaging node groups across mixed linear, pairwise, and cubic terms, breaks behavioral equivalence. For $M \ge 2$ under fixed canonical gain, no all-state fiber quotient exists because an order-$k$ interaction scales by $M^k$ relative to lower-order terms and shifts phase boundaries.

Preserving the unscaled macro-law requires arity-compensated micro-gain $g_{\text{micro}} = g / M^{d_{\max}}$. That lift fits native multiplicity budget $m \le 8$ if and only if $M^{d_{\max} - k_e} m_e \le 8$. Adding an asymmetric leader latch breaks exact behavioral quotients at every relaxation rate $r \in (0, 1]$.

### 2.4 Symbolic State-Reduction Budget Walls Report `bounded_incomplete`

A symbolic state-reduction compiler (ROBDD forward bisimulation) does not emit a complete minimal quotient once it hits a search or node cap.

`theia-silicon` compresses a 6-variable industrial valve controller from `682` to `345` coordinates with verified trace equivalence. Compiling an 11-bit register counter (`2,048` reachable states) under default caps (`1,024` reachability steps and `1,024` macro-class peels) halts with `peel_complete = False`, `quotient_certificate_status = "bounded_incomplete"`, and explicit budget reasons. It never labels a partial partition `"exact"`. Any single counterexample-guided (CEGAR) leaking witness word forbids merging two micro-states even when their 1-step outputs or coarse fingerprints match.

### 2.5 Greedy Repair Loses Coupled Systems That Optimal Scheduling Saves

Triaging multi-organ degradation by repairing the loudest symptom first fails under a tight per-step repair budget. Similarly, heuristic schedules beyond exact dynamic-programming caps cannot claim global optimality.

On the 4-organ hospital triage benchmark (budget `1` repair per tick), repairing the loud front emergency intake at `t = 0` and the shared boarding bottleneck at `t = 1` reaches the quieter diagnostic lab bridge (`0` ticks to point of no return) at `t = 2`, one step too late. The lab bridge hits `0.000`, and coupled macro viability collapses to `0.000`. Optimal bottleneck-leverage ordering (`lab bridge -> shared boarding bottleneck -> front intake`) saves 100% of units with minimum unit health `≈ 0.760`. Patching leaf symptoms individually in place of their shared upstream root exhausts the budget and collapses as well.

On a 7-organ instance (`budget = 1` per tick), full subset dynamic programming explores `127` states and certifies an exact global optimum. Capping that same 7-organ run at `10` DP states (or scaling past the `10`-action exact cap to 11 organs) triggers fail-closed `bounded_incomplete`, separating a feasible survival witness from uncertified global optimality.

### 2.6 Additional Hard Walls in `ARCHĒ` and `THEIA`

- Single-phase sleep cannot separate revisable equal-multiplicity cores (`m = 7`). Non-overlapping two-phase orthogonal quadrature sleep is required.
- Starting TDMA contenders from exact clone symmetry `(0.65, 0.65, 0.65)` locks all nodes in step forever. Broken symmetry is required for 1-tick turn-taking crystallization.
- Without epoch gating, asynchronous relay holding lets a rotating minority stitch a forged root quorum above `3/5`. Multi-epoch rotating-active reset remains open.
- Every `0.0 W` standby or cryo-QEC figure applies only to Level-1 idealized circuit equations (`G_off = 0`). No zero-leakage physical CMOS, zero switching Joule heat, or fabricated silicon bench power is claimed.
- Biophysics reaction-network compilation uses deterministic quasi-steady-state models (not low-copy stochastic Gillespie kinetics). The modular degree-8 conformer comparison (`154/165` vs. `165/165`) holds at `N = 11` point extent only.

*Go deeper:* [ARCHĒ Pillar Guide](research/arche.md) · [THEIA Pillar Guide](research/theia.md) · [Publications](PUBLICATIONS.md) (`P01`, `P02`, `P06`, `P07C`)

---

## 3. Neural Forensics, Compressed Inference, and Training Attribution (`ATLAS`)

### 3.1 Binary64 Cancellation (`2^-53`) and Deep-Normal Underflow (`2^-600`)

Standard `float64` sums and naive `sqrt(sum(v * v))` checks break inside decision-margin and norm-enclosure certifiers.

Adding `[2^54, 1, -2^54]` left-to-right in `binary64` rounds `2^54 + 1` back to `2^54` because the unit-in-last-place is `4.0`, erasing the `+1` signal to `0.0`. At the opposite scale, a vector scaled by `2^-600` has exact Euclidean norm `~1.205e-180`, well inside normal `binary64`. Yet naive `sqrt(sum(v * v))` squares entries to `2^-1200 < 10^-324` and underflows to `0.0`, making a router treat a nonzero perturbation as zero. Factoring out the maximum binary exponent with exact `frexp`/`ldexp` before squaring maintains sound upper bounds (`1.0000000000000013×`) across 627 orders of magnitude (`10^-320` to `10^307`).

### 3.2 Correlated Non-Martingales and `2^-44` Drifts Defeat `1e-12` Float Auditors

Checking token-level attribution variance sums with `float64` and a `1e-12` tolerance hides filtration failures. Treating algebraic Level-1 second-moment identities as probabilistic martingales does the same.

On a 4-outcome prefix tree with terminal $M_2 = (1, 0, 0, -1)$, choosing adapted $M_1 = (1/4, 1/4, -1/4, -1/4)$ gives zero global mean for every increment but violates fiberwise martingale expectation ($\mathbb{E}[\Delta M_1 \mid \{0, 1\}] = 1/4 \neq 0$). Cross-step covariance reduces `sum_step_var` to `3/8` while `var_total` is `1/2`.

Even smaller drifts slip past float checks. Perturbing one single entry $M_1(0) \mapsto 1/2 + 2^{-44}$ breaks adaptedness and orthogonality with an exact variance discrepancy of `3 / 2^91 ≈ 1.21 × 10^-27`. That gap sits fifteen orders of magnitude below a `1e-12` float tolerance and eleven orders below `binary64` machine epsilon. Float auditors pass it without warning, whereas `sequence-optim`'s exact dyadic `Fraction` auditor refuses it as `bounded_incomplete`.

On a 3-cycle Rock–Paper–Scissors preference graph at `p = 2/3`, no scalar Bradley–Terry or DPO reward can reduce 3-edge excess KL risk below the proved `1/18` one-sided Pinsker floor (`8/225` two-sided; unique global convex infimum $\ln(32/27) \approx 0.1699$).

### 3.3 Readout Bias, Dense Checkpoints, and Deep-Model Enclosures

- Adding even a small class bias difference (`1/4`) breaks radial sign-homogeneity on the normalized sphere. `atlas-whitebox` refuses fail-closed (`unequal_bias`, returning a `null` radius) and withholds an uncertified number.
- On an antipodal `SwiGLU` neuron pair, odd terms cancel while pure quadratic energy $z^2$ passes straight through linear concept erasure (LEACE).
- Planted synthetic witnesses achieve exact `1.000` recovery, whereas dense pretrained `SwiGLU` cubic diagonal shares remain partial (`0.44–0.55`). Local directional tubes close across 24–30 layers, while whole-domain regional enclosures still expand with depth. Current offline neural checks cover `13/13` local verification checks across `6` locally cached model families (`9` checkpoint snapshots: `pythia-70m` [3 revisions], `gpt2`, `Qwen2.5-1.5B`, `gemma-2-2b`, `Llama-3.1-8B` + `-Instruct`, `Qwen3.6-35B-A3B`) plus planted ground truth; large-scale GPU campaigns remain pending.

*Go deeper:* [ATLAS Pillar Guide](research/atlas.md) · [`atlas-whitebox`](https://github.com/OperatorPhoenix/atlas-whitebox) · [`algebraic-inference`](https://github.com/OperatorPhoenix/algebraic-inference) · [`sequence-optim`](https://github.com/OperatorPhoenix/sequence-optim) · [Publications](PUBLICATIONS.md) (`P03`, `P04A`, `P04B`)

---

## 4. Machine Arithmetic and Verification Kernels (`Exact Numerics`)

### 4.1 Unavailable Analytical Bounds Emit `None`, Never `0`

Coercing an undefined analytical error bound to `0` turns a premise failure into a false pass. Higham's summation-tree bound $\gamma_d = d u / (1 - d u)$ requires $d \cdot u < 1$. On a depth-5 summation tree at 1 mantissa bit ($u = 1/5$, so $d \cdot u = 1 \not< 1$), the denominator vanishes and $\gamma_5$ does not exist, while actual rounding error reaches 5 ticks. `exact-numerics` forbids substituting `0`: it emits `analytical_error_bound_ticks = None`, `bounded_incomplete`, and `holds = False`. Where singularity-free certification is needed, it provides the separate recursive leaf-depth interval bound with zero relaxation gap.

### 4.2 Model-Bound Tree Checkpoints and Honest Compiler Binding

Reusing a compiled regression-tree enclosure after changing a split threshold or leaf value breaks soundness. The regression-tree box certifier hashes the serialized tree ensemble with SHA-256 and binds that digest into the signed receipt. Any single threshold or leaf edit changes the digest, and restoring a mismatched checkpoint raises `ValueError`. In `v0.1.x`, the regression-tree receipt binds Lean's coarse grid-monotonicity lemma in place of a dedicated Lean formalization of the full JSON partition compiler, which remains an open formalization target.

### 4.3 `bfloat16` Argmax Reversal and `-0.0` Sign-Bit Erasure

Adding the zero-sum shift `(1024, 0, 0, -1024)` leaves exact dot products unchanged (`6 > 5`). Under sequential `bfloat16` accumulation (where ULP at `1024` is `8`), adding `3` twice rounds back to `1024` and gives `0`, while adding `5` jumps to `1032` and gives `8`, reversing the winner to `0 < 8`. Shifting `(3/20, -3/20)` by `-100` collapses both logits to `-100.0` (`margin = 0.0`).

Passing Python `-0.0` into `Fraction(-0.0)` erases the negative sign bit (`0x8000` -> `0x0000`). `exact-numerics` inspects raw 64-bit IEEE-754 words before rational conversion and tracks six distinct equivalence flags: mathematical rational equality, IEEE-754 numerical equality, bit-for-bit word equality, signed-zero preservation, NaN semantic equivalence, and NaN payload preservation.

*Go deeper:* [`exact-numerics`](https://github.com/OperatorPhoenix/exact-numerics) · [`verification-kernel`](https://github.com/OperatorPhoenix/verification-kernel) · [Publications](PUBLICATIONS.md) (`P05`, `P05A`)

---

## 5. Financial Clearing and Network Hodge Audits (`Economic Networks`)

### 5.1 Greatest Pre-Fixed Subsolution `(2, 2, 1)` vs. Genuine Fixed Point `(1, 1, 1)`

Running descending discrete-cent clearing iteration on a box $[\ell, u]$ whose upper bound $u$ sits below some bank's nominal obligation $\bar{p}$ can halt at a subsolution that is not a clearing fixed point.

Consider 3 banks with nominal obligations `(2¢, 2¢, 2¢)`, external cash `(0.5¢, 0.5¢, 0¢)`, and symmetric `1/2` cross-liabilities on the 18-cell box `[0, 2] × [0, 2] × [0, 1]` cents. The obligation cap fails on Bank 2 because `2¢ > 1¢`. At `u = (2, 2, 1)`, the clearing map outputs `(2, 2, 2) >= (2, 2, 1)`, so descending step `min(u, Φ(u))` halts at `(2, 2, 1)`. That point is the greatest pre-fixed subsolution, not a fixed point. Yet `(1, 1, 1)` satisfies $\Phi_{\text{cent}}(1, 1, 1) = (1, 1, 1)$ and is the greatest genuine discrete fixed point inside the same box, below `(2, 2, 1)`.

Separately, on a two-bank rounding loop (`$1.00` nominal obligations, `($0.01, $0.00)` external cash, `90%` cross-liabilities), whole-cent flooring collapses continuous `10¢` clearing volume down to `(1¢, 0¢)`, a `10×` (`90%`) quantization collapse.

### 5.2 Floating-Point Hodge Audits Fail in Both Directions

Computing cellular-sheaf Hodge decompositions with `float64` least-squares and heuristic tolerances produces both false negatives and false positives on the oriented 3-cycle:

1. With edge affinities `[1/20000, 1/20000, 1/20000]`, the true harmonic norm is $\sqrt{3}/20000 \approx 8.66 \times 10^{-5} < 10^{-4}$ (squared norm `7.5e-9`). A float pipeline with a `1e-4` tolerance calls this frustrated cycle detailed-balanced (`0`), whereas exact `Fraction` Gauss–Jordan certifies `harmonic_norm_sq = 3/400000000` and exact `3×` cutset amplification.
2. With `[2^54, 1, -2^54]`, `binary64` least-squares drops the `+1` beneath `ulp(2^54) = 4.0` and reports harmonic energy `33.0` where the true value is `1/3`, a `99×` (`+9,800%`) blowup.
3. If observed edges outside a hidden cutset carry nonzero residual, the certifier withholds the pure-cutset `3×`/`7×` amplification claim as `bounded_incomplete`.

*Go deeper:* [`economic-networks`](https://github.com/OperatorPhoenix/economic-networks) · [Publications](PUBLICATIONS.md) (`P05`, `P05B`)

---

## 6. Emergent Physics and Local Observers (`GENESIS`)

### 6.1 Five-Step Ambiguity (`32/33`), Six-Step Closure, and Collision Breakdown

Short local observation windows can remain ambiguous even in deterministic rules, and isolated single-object laws fail at collisions.

Across `136` recurrent isolated sign patterns (`20` cycles) on the 1D signed cubic ring benchmark, watching 5 consecutive displacements yields `33` distinct 5-step histories, and `32 / 33` remain ambiguous (admitting conflicting next steps). At 6 consecutive steps, all `65` histories determine the next displacement uniquely (`0 / 65` ambiguous, `0 / 6,130` blind errors across isolated traces).

That 6-step blind law holds only for isolated objects inside the trapping amplitude band `[0.49, 1]`. Once two localized structures collide, single-object closure breaks and distinct patterns diverge at contact into tick-3 mergers.

### 6.2 Common-World Rules, Source Blindness, and Conservation Obstructions

- Showing phenomenon $\Phi_1$ in rule $\mathcal{W}_1$ and $\Phi_2$ in rule $\mathcal{W}_2$ never proves they coexist in one world without a joint witness $\mathcal{W}^* \models (\Phi_1 \land \Phi_2)$. The `genesis-dynamics` verifier refuses unwitnessed cross-world combinations.
- On a 21-register wave-field line, uniform and alternating striped waves produce matching local power and field (`< 4e-14` through `1,024` steps) when unmodulated, yet diverge by `> 2,000×` in future spread under a `1e-7` cosine modulation.
- Seven obstruction families block exact local conserved totals and additive recoil on dissipative saturating lattices. Exterior field steering remains unresolved (`0/84` trials), and recent 3D torus frontier runs are marked unformalized (`lean_formalized = False`).

*Go deeper:* [GENESIS Pillar Guide](research/genesis.md) · [`genesis`](https://github.com/OperatorPhoenix/genesis) · [Publications](PUBLICATIONS.md) (`P08`)

---

## 7. Observational vs. Causal Limits on Human Logs and Epistemic Firewalls (`THEIA-Communities` & `RELIC`)

### 7.1 Structural Diagnostics on Real Human Logs Are Observational Screening

A zero-text timing or handoff diagnostic verified on controlled mathematical benchmarks (`theia-communities` / `theia-swarms`) does not by itself prove internal human intent or causal mechanisms inside messy organizational logs.

The bundled trajectories (healthy mentored projects, onboarding overload, post-crisis rule calcification) and pre-data swarm calibration (`47/47` adversarial, `0/45` benign twins) verify structural separation inside known generative models. In real human organizations, unobserved external shocks, off-channel coordination, or seasonal turnover can confound timing geometry. On wild logs, zero-text behavioral monitors act as privacy-preserving observational screening tools and hypothesis generators, not standalone causal proof.

### 7.2 `RELIC`'s Three-Layer Epistemic Firewall and Frozen-Prompt Aliasing

Mathematical theorems about finite-budget agency, cutset strain, or repair do not deductively settle questions about consciousness, sentience, or moral obligation. Nor can a single behavioral snapshot distinguish a loaded prompt from a permanent weight change.

A frozen stateless model traversing a loaded prompt can produce outputs numerically equal to a permanently altered substrate until the context window clears, defeating any one-shot behavioral test. Every `RELIC` document therefore separates `[Mathematical Theorem]` (Layer 1: machine-checked proofs and exact `Fraction` certifiers), `[Operational Model]` (Layer 2: falsifiable dynamical predictions), and `[Philosophical or Normative Interpretation]` (Layer 3: ethical and consciousness discourse). Dynamical proofs never settle moral patienthood or phenomenal consciousness without an external normative premise.

*Go deeper:* [RELIC Pillar Guide](research/relic.md) · [`theia-communities`](https://github.com/OperatorPhoenix/theia-communities) · [`relic`](https://github.com/OperatorPhoenix/relic) · [Publications](PUBLICATIONS.md) (`P06`, `P10`, [RELIC Books Guide](publications/relic-books.md))

---

<a id="8-genuinely-open-research-problems"></a>
## 8. Open Research Problems

Eight concrete problems remain open for future work:

1. General nonlinear conjugacy in `PHYSIS`: whether any nonlinear homeomorphism or coordinate transformation conjugates (or cannot conjugate) the full coupled continuous developmental and discrete positive-cone `PHYSIS` architectures.
2. Multi-epoch rotating-active async BFT and optimal `3f + 1` recovery: extending fixed-support single-epoch asynchronous Byzantine commit machines to multi-epoch rotating active sets and multi-round traitor-abstention recovery.
3. Higher-dimensional non-equitable $\tau > 0$ bifurcations and multi-stage native-budget macro lifts: characterizing asymmetric coupled $\tau > 0$ bifurcation manifolds and multi-stage lifts outside the single-stage $M^{d_{\max} - k_e} m_e \le 8$ budget.
4. Multi-layer attention depth walls: lifting single-layer Forster discrepancy, Heisenberg carry cohomology, and `RoPE` lag-distortion walls through multi-layer nonlinear `SwiGLU` residual stacks.
5. Deep-LLM whole-domain enclosures and dense `SwiGLU` unmixing: tightening regional enclosures past early layers on deep production transformers without losing exactness, and raising dense pretrained cubic diagonal recovery beyond `0.44–0.55`.
6. End-to-end JSON tree-atlas Lean formalization: replacing the coarse grid-monotonicity binding in `exact-numerics`'s regression-tree checkpoint certifier with a dedicated Lean 4 formalization of the partition compiler.
7. `GENESIS` exterior steering and common-world unification: determining whether any autonomous local divisive-hypergraph architecture supports exterior-field steering of localized drift and a single common-world witness uniting packets, moving-square clocks, encounters, and local observers.
8. Large-scale empirical and physical-bench closures: running large-scale GPU model evaluations (`ATLAS`), longitudinal real-world observational cohorts (`THEIA-Communities`), and physical silicon bench measurements (`THEIA-Silicon`, Level-4 hardware). None of these are claimed in the current mathematical and offline-software release.
