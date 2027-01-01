# Key Discoveries Across the Open Research Library

Here are fourteen of the most surprising and useful findings across the library, collected in one place so you do not have to read seventeen papers first. Each entry states the result, why it matters in practice, a concrete numerical example, and the exact conditions where the guarantee stops.

The collection spans independent mathematical programs alongside connected dynamical systems. Some findings below are unconditional algebraic theorems. Others are phase laws for bounded interacting networks, or diagnostic checks verified on controlled benchmarks and local model snapshots. Each section states which kind of evidence backs it.

### At a Glance: 14 Flagship Discoveries

| # | Discovery | Practical Takeaway | Jump |
| :-: | :--- | :--- | :--- |
| 1 | Hidden Internal Opposition Collapses Safety Margins | Compute exact flip radius $r^\star = M / \sum \lvert f_i \rvert$, spot `21×` tug-of-war memory fragility, and avoid adapter merge ghosts | [§1](#1-hidden-internal-opposition-collapses-decision-safety-margins) |
| 2 | Tiny Deadzones Shift Memory Collapse and Split Extinction Rates | Smooth stability formulas fail for every deadzone $\tau > 0$; fractional rates ($0 < r < 1$) never reach `0` in finite time | [§2](#2-tiny-deadzones-shift-memory-collapse-and-split-how-memories-die) |
| 3 | When Complex Networks Can and Cannot Be Compressed | Naive group averaging breaks mixed-order networks; arity-compensated scaling and verified bisimulation keep reductions lossless | [§3](#3-when-a-complex-interacting-network-can-and-cannot-be-compressed) |
| 4 | Six-Step Blind Motion Prediction of Emergent Structures | On a uniform local rule, 5 past steps leave `32/33` histories ambiguous while 6 steps predict `6,130` isolated moves with `0` errors | [§4](#4-six-step-blind-motion-prediction-from-a-uniform-local-rule) |
| 5 | Loudest-First Triage Kills Coupled Systems That Scheduling Saves | Optimal bottleneck-first repair saves `100%` of coupled organs where greedy triage collapses to `0`; structure flags risk without reading text | [§5](#5-loudest-first-triage-kills-coupled-systems-that-scheduling-saves) |
| 6 | Calm Monitored Edges Can Hide Multiplied Cyclic Strain | Unmonitored cycle seams absorb `3×` to `7×` amplified strain behind `0` observed error; low-rank dashboards miss cyclic conflict | [§6](#6-calm-monitored-edges-can-hide-multiplied-cyclic-strain) |
| 7 | Whole-Cent Rounding Collapses Clearing 10× and Splits Subsolutions From Fixed Points | Discrete-cent clearing drops `10¢` flow to `1¢`, and uncapped descending solvers halt at `(2, 2, 1)` when `(1, 1, 1)` is the true fixed point | [§7](#7-whole-cent-rounding-collapses-clearing-10-and-splits-subsolutions-from-fixed-points) |
| 8 | Cyclic Preferences Bound Every Scalar Reward and `1/L` Averaging Hides Early Choices | Rock-Paper-Scissors preferences impose a `1/18` excess-risk floor; prefix-filtration attribution recovers `100%` of early decisions | [§8](#8-cyclic-preferences-bound-every-scalar-reward-and-1l-averaging-hides-early-choices) |
| 9 | Hardware-Invariant Reduction Bounds and `bfloat16` Argmax Reversals | Zero-gap tree bounds certify addition order; a zero-sum shift flips `6 > 5` to `0 < 8` in `bfloat16`, and exponent scaling stops `2^-600` underflow | [§9](#9-hardware-invariant-reduction-bounds-and-bfloat16-argmax-reversals) |
| 10 | Why Equal-Strength Memories Need Two-Phase Sleep | No single uniform damping phase can keep a memory core while pruning an equal-strength echo; two non-overlapping phases resolve it | [§10](#10-why-equal-strength-memories-need-two-phase-sleep) |
| 11 | Where Continuous and Discrete Developmental Dynamics Match and Split | Continuous ODEs and discrete saturating steps match on nonnegative zero-deadzone rays and separate across 5 conditional obstructions | [§11](#11-where-continuous-and-discrete-developmental-dynamics-match-and-split) |
| 12 | Holding Information Differs From Reading or Acting, and Threat Memories Invert Choices | Three storage/access axes resist binary tests, rest unmasks permanent wear, and slower-decaying threat traces force future sign inversion | [§12](#12-holding-information-differs-from-reading-or-acting-and-threat-memories-invert-choices) |
| 13 | Unconditional Obstructions in Pure Algebra, Logic, and Complexity | Machine-checked parity degree walls, constraint-satisfaction pullback limits, non-abelian carry blindness, and discrete curvature walls | [§13](#13-unconditional-obstructions-in-pure-algebra-logic-and-complexity) |
| 14 | Clockless Computation, Passive Circuit Models, and Pre-Genetic Persistence | Bounded local rules compile passive dividers (`G_off = 0`), `2L - 1` quorum trees, 10 classic algorithms, and mass-action reaction switches | [§14](#14-clockless-computation-passive-circuit-models-and-pre-genetic-persistence) |

For full derivations and paper guides, see [Publications](PUBLICATIONS.md). For concrete engineering and scientific arenas, see [Applications](APPLICATIONS.md). For counterexamples and failure walls, see [Limitations](LIMITATIONS.md).

---

## 1. Hidden Internal Opposition Collapses Decision Safety Margins

Two decisions or memories can produce identical net scores while having very different stability. When a positive total comes from two large opposing pathways that nearly cancel, a small relative perturbation to each pathway flips the winner. In gated neural blocks (`SwiGLU`), adding two task adapters whose outputs are orthogonal still injects large nonlinear "ghost" cross-terms unless their hidden neuron slots stay disjoint.

Standard confidence scores, logit margins, and linear alignment checks see only the net total after internal opposition has canceled out. Fragile tug-of-war states look calm until noise, quantization, or fine-tuning tips them over.

For a normalized readout fed by summed upstream writes with signed contrasts $f_i$ and net margin $M = \sum_i f_i > 0$, the dimensionless relative perturbation radius that flips the winner is:

$$r^\star = \frac{M}{\sum_i |f_i|} \in (0, 1].$$

Take two upstream pathway contrasts `[7/4, -1/4]`. Their net margin is `3/2` and their gross magnitude is `2`, giving a flip radius of `3/4`. Perturbing each pathway by `-3/4` of its magnitude (`[-21/16, -3/16]`) brings the net margin to `0`. In signed memory channels, a calm channel of net strength `0.5` with zero opposing load has full baseline tolerance, while a locked channel of net `0.5` backed by opposing loads of `5.0` on both sides suffers a fragility multiplier of $\kappa = 1 + 2c/b = 21$ (a **21× collapse** in perturbation tolerance). In a rational `SwiGLU` merge witness, intended own-terms total `17/8` (`34/16`), while bilinear cross-terms between the two adapters inject `-23/16` (`40/16 - 63/16`) and cancel over two-thirds of the intended signal. Disjoint prune-and-graft drops those ghost cross-terms to `0`.

The equal-bias flip-radius formula holds when class biases are equal ($c_t = c_j$), dimension and normalization floor are positive, and $M > 0$. Unequal biases break radial sign-homogeneity and trigger a fail-closed refusal. Weight-native readout and 4-channel diff identities hold with `0` residual on raw weights, while dense pretrained cubic diagonalization remains partial (`0.44–0.55`) and regional enclosures widen with depth.

Links: [ATLAS Pillar Guide](research/atlas.md) · [RELIC Pillar Guide](research/relic.md) · [Publications](PUBLICATIONS.md) (`P03`, `P10`) · [`atlas-whitebox`](https://github.com/OperatorPhoenix/atlas-whitebox) · [`relic`](https://github.com/OperatorPhoenix/relic)

---

## 2. Tiny Deadzones Shift Memory Collapse and Split How Memories Die

In a local saturating hypergraph with relaxation rate $r \in (0, 1]$ and soft-threshold deadzone $\tau \ge 0$, smooth ($\tau = 0$) bifurcation formulas fail as soon as $\tau > 0$. The critical external load that destroys self-sustained memory drops below the smooth threshold $m_s / 4$ (where $m_s$ is self-feedback multiplicity). Once a memory crosses above that collapse rim with $\tau > 0$, unit-rate stepping ($r = 1$) drives it to exact `0` in finite ticks. Any fractional rate ($0 < r < 1$) never reaches exact `0` in finite time and instead decays along a positive geometric tail $(1 - r)^d z(t) > 0$.

Physical, biological, and hardware saturating systems almost always have a small activation threshold ($\tau > 0$) and finite integration lag ($r < 1$). Using smooth $\tau = 0$ formulas overestimates memory margin, and assuming deadzones guarantee finite-time silence at fractional rates mispredicts residual tails.

Instead of the smooth limit $m_s / 4$, you can compute the deadzone-shifted collapse rim $c^*(m_s, \tau)$ and tangency state $z^*(\tau) = \bigl(1 - 4\tau + \sqrt{1 + 8\tau}\bigr)/4$. For self-feedback multiplicity `8`, the smooth critical load is `2` (dimensionless external shunt `6/11 ≈ 0.5455`, physical conductance `3/16`). Any positive deadzone (such as `0.04`) lowers that critical load below `2`. Above the rim at external shunt `0.62` and deadzone `0.04`, a unit-rate latch ($r = 1$) hits `0.000` in finite ticks, while a fractional latch ($r = 0.25$) stays positive at every finite tick with decay factor $(3/4)^d$. On a 3-node positive-cone ring at deadzone `0.08`, an initial pulse of `0.012` (below the `0.0158` cutoff) drops to `(0, 0, 0)` in `1` tick, whereas a pulse of `0.82` launches a period-3 clock with zero negative weights.

Instantaneous target confinement ($|F_i(z)| < 1$) does not guarantee multi-tick trajectory confinement unless $r_i \in (0, 1]$ and initial states lie in $[-1, 1]$. Linear eigenvalue crossing ($|\lambda| > 1$ at $\tau = 0$) proves local instability of the origin, which is weaker than proving a global nonlinear Hopf limit cycle.

Links: [ARCHĒ Pillar Guide](research/arche.md) · [Publications](PUBLICATIONS.md) (`P01`) · [`arche-dynamics`](https://github.com/OperatorPhoenix/arche-dynamics)

---

## 3. When a Complex Interacting Network Can and Cannot Be Compressed

Naive group averaging breaks on networks that mix pairwise and higher-order interactions. If you split each macro-node into $M$ micro-clones without rescaling, an order-$k$ term grows by $M^k$. That warps the balance between unary, pairwise, and cubic drives and shifts phase boundaries. Preserving exact macro-behavior requires arity-compensated gain scaling ($g_{\text{micro}} = g / M^{d_{\max}}$, where $d_{\max}$ is the maximum interaction order). That lift fits inside a native multiplicity cap ($m \le 8$) if and only if $M^{d_{\max} - k_e} m_e \le 8$ for every edge of order $k_e$ and multiplicity $m_e$.

In discrete hardware compilation (`THEIA-Silicon`), symbolic forward-bisimulation quotienting strips out unobservable counters and redundant state mirrors while refusing to label a reduction exact whenever state exploration hits a budget wall. Counterexample-guided refinement (CEGAR) catches leaking merges where two micro-states match on 1-step outputs or coarse summary fingerprints yet diverge on a longer input sequence.

Two concrete witnesses show both walls. Lift a macro-system mixing a linear ($k = 1$) term and a cubic ($k = 3$) term by clone factor `M = 2` under gain `g / 8`: the linear multiplicity scales by `2^(3 - 1) = 4`, so original multiplicity `2` fits (`4 × 2 = 8`), while multiplicity `3` demands `12 > 8` and fails single-stage realization. On a 6-variable industrial valve controller with two unobservable timers and a redundant mirror, symbolic bisimulation cuts circuit size from **682 to 345 coordinates** with verified trace equivalence. On an 11-bit counter (`2,048` reachable states) under `1,024`-state exploration caps, the compiler refuses to claim exactness and reports an incomplete quotient.

Adding an asymmetric leader latch breaks exact fiber quotients at every relaxation rate $r \in (0, 1]$. Multi-stage lifts outside the direct $M^{d_{\max} - k_e} m_e \le 8$ budget remain an open construction problem.

Links: [ARCHĒ Pillar Guide](research/arche.md) · [THEIA Pillar Guide](research/theia.md) · [Publications](PUBLICATIONS.md) (`P01`, `P02`) · [`arche-dynamics`](https://github.com/OperatorPhoenix/arche-dynamics) · [`theia`](https://github.com/OperatorPhoenix/theia) · [`theia-silicon`](https://github.com/OperatorPhoenix/theia-silicon)

---

## 4. Six-Step Blind Motion Prediction From a Uniform Local Rule

On a uniform, memoryless 1D signed cubic update rule with zero built-in particle objects or controllers (`GENESIS`), localized structures emerge and travel across the ring. Watching **5 consecutive displacement steps leaves `32 / 33` movement histories ambiguous**. Watching **6 consecutive steps resolves `0 / 65` ambiguities** and predicts every next displacement with **`0 / 6,130` errors** across isolated traces.

On the same fixed wiring, flanking a single stationary core pattern with opposite initial pulses selects three long-run drifts over `1,026` ticks: `+54` (period 19) for a positive flank, `-342` (period 3) for a negative flank, and `0` (period 2) when unflanked. Across `136` recurrent isolated sign patterns (`20` cycles), distinct observed displacement histories of lengths 1 through 7 number `[3, 5, 9, 17, 33, 65, 65]`. In 2D, one 52-term fixed wiring supports both stationary and traveling 4-tick internal clocks at once.

This shows how an effective macroscopic motion law with a finite memory length (`6` ticks, not `5`) can arise from local updates without exposing hidden microscopic amplitudes. It also enforces discipline against stitching separate toy rules into one imaginary universe: `GENESIS` requires an explicit joint witness in a single world before claiming two phenomena coexist.

The 6-step blind law holds for isolated objects inside the certified trapping amplitude band (`[0.49, 1]`). When two objects collide, single-object closure breaks at contact and patterns merge by tick 3. Exterior field steering of localized drift remains unresolved (`0/84` tested trials), and 7+ proved obstructions block exact local conserved totals on dissipative saturating lattices.

Links: [GENESIS Pillar Guide](research/genesis.md) · [Publications](PUBLICATIONS.md) (`P08`) · [`genesis`](https://github.com/OperatorPhoenix/genesis)

---

## 5. Loudest-First Triage Kills Coupled Systems That Scheduling Saves

When interdependent parts of an organization or infrastructure network degrade under a tight repair budget (say, one repair per step), fixing the loudest problem first can let a quieter upstream bottleneck cross its point of no return. The entire coupled system then collapses even though a different repair order saves every component. Structural traps such as escalation shortcuts (an organizational Braess paradox) and hollowing bailouts also leave distinct timing and handoff signatures without inspecting any private message text.

Consider a 12-tick hospital triage benchmark with a budget of 1 repair per tick and four coupled units: a quiet diagnostic lab bridge (`0` ticks to point of no return), an upstream boarding bottleneck feeding two inpatient wards, and a loud front emergency intake. Loudest-first triage repairs front intake at `t = 0`, boarding at `t = 1`, and reaches the lab bridge at `t = 2`, which is too late. The lab bridge hits `0.000` and total coupled viability drops to **`0.000`**. Repairing the lab bridge at `t = 0`, the shared boarding bottleneck at `t = 1` (rescuing both wards at once), and front intake at `t = 2` keeps **100% of units alive** (minimum health `≈ 0.760`, macro output `≈ 0.761`).

Two further benchmarks expose structural mirages. Adding an unshunted escalation shortcut cuts steady-state throughput by **`50.39%`** in the formal community model. An unconditional subsidy holds headline macro output near `0.767` during ticks `1..12` while the underlying self-governance latch drops to `0.0`; once aid ends at tick 12, output falls permanently to `0.0`, whereas co-produced matching sustains `0.758`.

Subset dynamic programming certifies optimal repair schedules up to `10` actions and `32,768` states, and switches to a fail-closed heuristic status above those caps. All bundled trajectories and pre-data swarm calibrations (`47/47` adversarial archetypes detected, `0/45` benign twins flagged) are mathematical laws and controlled structural benchmarks. On live human organizational logs, they provide privacy-preserving observational screening, not proof of internal human causality.

Links: [THEIA Pillar Guide](research/theia.md) · [Publications](PUBLICATIONS.md) (`P06`) · [`theia-communities`](https://github.com/OperatorPhoenix/theia-communities) · [`theia-swarms`](https://github.com/OperatorPhoenix/theia-swarms)

---

## 6. Calm Monitored Edges Can Hide Multiplied Cyclic Strain

On a cyclic multi-agent or economic network with positive edge conductances, leaving a cutset of edges $S$ unmonitored lets local potentials fit every observed edge outside $S$ with `0` discrepancy. All of the network's irreducible cyclic conflict concentrates onto $S$, and shrinking $S$ pushes local dissipation higher. More broadly, any linear monitoring dashboard that funnels signals through an intermediate bottleneck of rank $k < \dim H^1$ (fewer independent channels than the cycle dimension) cannot detect cyclic contradictions of arbitrarily large irreducible distortion, no matter how many downstream metrics appear on screen.

Compliance audits, federated AI monitors, and distributed telemetry pipelines often compress cyclic networks into a handful of scalar KPIs or inspect only a tree of reporting lines. Cloning correlated sensors adds zero rank and leaves the blind spot untouched.

When observed residuals outside $S$ vanish, hidden dissipation obeys the lower bound:

$$\mathrm{EPR}_{\text{housekeeping}} \ge \frac{\|h_L\|_L^4}{\|(h_L)_S\|_L^2},$$

where $h_L$ is the conductance-weighted harmonic flow and $\mathrm{EPR}_{\text{housekeeping}}$ is the total housekeeping entropy production rate. On a uniform 3-cycle with conductances `(1, 1, 1)`, hiding 1 edge lets the two monitored edges show `0` residual while concentrating dissipation `9` onto the hidden edge versus `3` total natural harmonic energy (a **`3×` amplification**). On a heterogeneous 3-cycle with conductances `(1, 2, 4)`, natural harmonic energy is `28`; hiding the fast edge (`L = 4`) drives hidden dissipation to `28^2 / 4 = 196` (**`7×` amplification**), while hiding the slow edge (`L = 1`) yields `49` (`1.75×`).

That amplification floor requires positive conductances and exact zero observed residual outside the hidden cutset; if monitored edges carry nonzero residual, the certifier withholds the bound fail-closed. Rank-$k$ blindness applies to static linear monitors; interactive or nonlinear probes inspecting cycle edges can escape it.

Links: [RELIC Pillar Guide](research/relic.md) · [Connections](CONNECTIONS.md) · [Publications](PUBLICATIONS.md) (`P05B`, `P10`) · [`economic-networks`](https://github.com/OperatorPhoenix/economic-networks) · [`relic`](https://github.com/OperatorPhoenix/relic)

---

## 7. Whole-Cent Rounding Collapses Clearing 10× and Splits Subsolutions From Fixed Points

Moving interconnected financial payment networks (Eisenberg-Noe clearing) from real dollars to whole cents alters clearing outcomes at the root. Floor-cent quantization can drop total cleared volume by **10×** (`90%` loss) in a two-bank loop. Worse, when a search box upper bound sits below some bank's nominal obligation, descending iteration stops at the **greatest pre-fixed subsolution**, which can lie above a genuine discrete clearing fixed point inside the same box. Standard descending solvers can therefore return a non-clearing vector even though an exact clearing fixed point exists below it.

Both failures appear on tiny, hand-checkable ledgers. First, take two banks that each owe `$1.00`, hold external cash `($0.01, $0.00)`, and carry `90%` cross-liabilities. Continuous clearing pays `($0.0526, $0.0474)` (`10¢` total); whole-cent clearing collapses to **`(1¢, 0¢)`**. Second, take three banks owing `2¢` each, holding external cash `(0.5¢, 0.5¢, 0¢)` with symmetric `1/2` cross-liabilities on the 18-cell box `[0, 2] × [0, 2] × [0, 1]` cents (where Bank 2's cap `1¢` sits below its `2¢` obligation). Descending iteration halts at **`(2, 2, 1)`** (not a fixed point, since Bank 2's clearing map outputs `2¢ > 1¢`), while **`(1, 1, 1)`** is an exact discrete fixed point sitting below it inside the same box.

Executable certifiers separate greatest subsolution feasibility, exhaustive fixed-point existence, and obligation-capped fixed-point guarantees, backed by SHA-256 model-bound resumable checkpoints. These theorems certify declared discrete payment ledgers; they are exact mathematical checks, not forecasts of empirical asset prices or macroeconomic crises.

Links: [Publications](PUBLICATIONS.md) (`P05`, `P05B`) · [`economic-networks`](https://github.com/OperatorPhoenix/economic-networks)

---

## 8. Cyclic Preferences Bound Every Scalar Reward and `1/L` Averaging Hides Early Choices

Language-model post-training hits two hard algebraic walls. First, any scalar reward $r$ induces pairwise log-odds $r_i - r_j$ whose sum around every directed cycle is `0`. No Bradley-Terry reward model or Direct Preference Optimization (DPO) policy can fit cyclic human preferences without irreducible excess risk. On a unit-weighted 3-edge Rock-Paper-Scissors cycle at `p = 2/3`, the excess-risk sum obeys a proved one-sided Pinsker lower bound of **`1/18`** (tighter than the `8/225` two-sided bound; exact convex KL infimum is $\ln(32/27) \approx 0.1699$).

Second, projecting a single early turn's KL penalty uniformly across an $L$-token rollout attenuates its measured restoring force by **`1/L`** and leaks `(L - 1)/L` into within-class noise. Decomposing along a refining prefix filtration (Level-3 Doob martingale increments) recovers **100%** of the restoring force and concentrates 100% of variance onto the turn where the choice happened.

Exact dyadic rational auditing catches errors that standard `1e-12` floating-point tolerances miss. On a 4-outcome binary tree with probabilities `(1/8, 3/8, 1/4, 1/4)` and terminal values `(5, 1, -2, -6)`, exact conditional expectations give total variance `25/2` equal to the sum of step variances (`0` error). Perturbing a single intermediate entry by `2^-44` breaks the martingale property and produces an exact variance discrepancy of `3 / 2^91 ≈ 1.21 × 10^-27`. Floating-point auditors pass it; exact rational auditing flags and refuses it.

Level-3 variance localization requires a genuine probability distribution (nonnegative weights summing to 1) and zero conditional expectation on every prefix fiber. Level-1 algebraic second-moment sums never license probabilistic martingale claims, and these finite-distribution theorems do not claim empirical RLHF training convergence.

Links: [ATLAS Pillar Guide](research/atlas.md) · [Publications](PUBLICATIONS.md) (`P04`, `P04B`) · [`sequence-optim`](https://github.com/OperatorPhoenix/sequence-optim)

---

## 9. Hardware-Invariant Reduction Bounds and `bfloat16` Argmax Reversals

Changing how a computer parenthesizes a sum, toggles fused multiply-add (FMA), or adds a zero-sum shift to logits can reverse a decision in IEEE-754 arithmetic. Yet recursive outward interval bounds on binary reduction trees achieve **zero relaxation gap**: concrete admissible rounding perturbations attain the upper and lower endpoints. That gives a necessary-and-sufficient test for sign invariance across any finite list of hardware reduction schedules, free of the classical $d \cdot u < 1$ Higham restriction.

Two concrete witnesses show why floating-point checks fail without exact bounds. Take input `(1, 1, 1, 1)`, class weights `(0, 3, 3, 0)` and `(0, 0, 5, 0)`, and zero-sum shift `(1024, 0, 0, -1024)`. Exact arithmetic gives class 1 = `6 > 5` = class 2. Under sequential `bfloat16` accumulation (unit-in-last-place at `1024` is `8`, half-step `4`), `1024 + 3` rounds back to `1024` twice so class 1 ends at **`0`**, while `1024 + 5` rounds up to `1032` so class 2 ends at **`8`**. Exact `6 > 5` flips to **`0 < 8`**. Separately, a vector scaled by `2^-600` has Euclidean norm `~1.205e-180` (well inside normal `binary64`), yet naive `sqrt(sum(v * v))` squares entries below `10^-324` and underflows to **`0.0`**. Exponent-factored `frexp`/`ldexp` enclosures bound the norm within `1.0000000000000013×` across 627 orders of magnitude (`10^-320` to `10^307`), powering a three-tier compressed router ($E_8$ lattice plus local charts) that escalates uncertain queries to exact evaluation with zero silent errors.

Reduction-tree certificates hold at the declared IEEE-754 precision grain and rounding mode. In `algebraic-inference`, local directional affine tubes close 24–30 layers, while uniform whole-domain regional enclosures still expand on deep models and escalate to exact evaluation.

Links: [ATLAS Pillar Guide](research/atlas.md) · [Publications](PUBLICATIONS.md) (`P04A`, `P05`, `P05A`) · [`exact-numerics`](https://github.com/OperatorPhoenix/exact-numerics) · [`algebraic-inference`](https://github.com/OperatorPhoenix/algebraic-inference) · [`verification-kernel`](https://github.com/OperatorPhoenix/verification-kernel)

---

## 10. Why Equal-Strength Memories Need Two-Phase Sleep

Suppose a dynamical memory must keep a real prior-day core while pruning a noisy echo of the **same synaptic multiplicity** (`m = 7`). No static single-phase uniform sleep shunt can separate them. Any damping strong enough to erase the echo also kills the revisable core. A **two-phase orthogonal quadrature sleep cycle**, where replay consolidation and downscaling never overlap in time, resolves the contradiction.

In continuous two-timescale developmental weights (fast waking weights paired with slow consolidated weights), a parallel result proves that fast-only Oja plasticity suffers multi-sleep ratchet divergence, whereas gated sleep-twin distillation keeps total weights inside exact invariant boxes while waking slow weights stay frozen.

The boundary between single-phase and two-phase sleep is concrete. At unequal multiplicities (`6` vs. `8`), a single uniform dimensionless sleep shunt of `1/4` (physical conductance `11/128`) drops the `6`-strength echo below its collapse rim while leaving the `8`-strength core above its rim. At `7` vs. `7`, both share one critical rim, making single-phase separation impossible and requiring non-overlapping replay and downscaling phases.

These theorems govern the explicit saturating hypergraph and continuous two-timescale equations. They are mechanistic mathematical models, not claims about every molecular pathway in mammalian sleep.

Links: [ARCHĒ Pillar Guide](research/arche.md) · [PHYSIS Pillar Guide](research/physis.md) · [Publications](PUBLICATIONS.md) (`P01`, `P09`) · [`arche-dynamics`](https://github.com/OperatorPhoenix/arche-dynamics) · [`physis`](https://github.com/OperatorPhoenix/physis)

---

## 11. Where Continuous and Discrete Developmental Dynamics Match and Split

`PHYSIS` maintains two peer embodied-physics substrates: continuous differential-equation fields and discrete positive-cone hypergraph controllers. It maps both where they coincide and where naive identification fails. On the nonnegative ray ($x \ge 0$) with zero deadzone ($\tau = 0$) and matched relaxation rate ($r = \Delta t \cdot \lambda \in (0, 1]$), the continuous leaky-Weber step and the unshrunk discrete saturating update are the same one-step operator. That equality lifts to finite trajectories under forward-invariant nonnegative forcing. For contractive scalars ($0 \le L < 1$), deadzone error stays within $\tau / (1 - L)$ for all time. For non-contractive scalars ($L > 1$), error obeys finite-horizon discrete Grönwall plus $O(\Delta t^2)$ Euler half-grain bounds.

Outside that shared cone, **five conditional obstructions** separate fixed-coordinate, single-edge integer-multiplicity, unadjusted-parameter, and sequential-scheduling extensions. At $r = 1, \tau > 0$, the discrete map collapses $(0, \tau]$ to `0` non-invertibly while Euler steps stay positive. Inside the stiff Euler window $\Delta t \cdot \lambda \in (1, 2)$, the continuous update flips sign while the nonnegative discrete update cannot. On the experimental side, the blind zero-cheat developmental benchmark suite shows experience-driven gains along with an honest negative zero-shot transfer (`-0.1875`) on an adversarial semantic-inversion shift under frozen weights until re-adaptation occurs. Testing a single scale (`scales = [1]`) is refuted fail-closed instead of certifying a `400×` Weber sweep.

None of the five conditional obstructions proves universal nonconjugacy across arbitrary nonlinear coordinate transforms. Whether any general nonlinear homeomorphism conjugates the full coupled continuous and discrete `PHYSIS` architectures remains an open mathematical problem. All `PHYSIS` claims sit behind a five-tier epistemic firewall separating proved mechanisms and open-world demos from hypotheses and philosophy.

Links: [PHYSIS Pillar Guide](research/physis.md) · [Limitations](LIMITATIONS.md) · [Publications](PUBLICATIONS.md) (`P09`) · [`physis`](https://github.com/OperatorPhoenix/physis) · [`physis-worlds`](https://github.com/OperatorPhoenix/physis-worlds) · [`physis-lab`](https://github.com/OperatorPhoenix/physis-lab)

---

## 12. Holding Information Differs From Reading or Acting, and Threat Memories Invert Choices

Scalar agent scores hide four structural distinctions across coupled finite-budget systems (`RELIC`) and positive-cone readout circuits (`THEIA`). First, `RELIC` proves that whether a system has versus reads information spans three independent Boolean axes $(L, U, A) \in \{0, 1\}^3$: **substrate persistence**, **automatic live updating**, and **native forward access**. Those axes separate Pure Reading `(0, 0, 0)`, Functional Striation `(0, 1, 1)`, External Scratchpad `(1, 0, 0)`, and Pure Having `(1, 1, 1)`, and they cannot collapse to any binary test.

Second, in `THEIA` positive-cone circuits, a node can achieve lossless passive readout of an internal state while having zero causal ability to steer downstream behavior unless downstream shunt leverage exceeds its actionability threshold. Third, under active load, irreversible structural wear and decaying evaluative memory can look identical (static cost aliasing); a quiet rest period breaks the alias because evaluative memory fades while structural wear remains. Fourth, in a balanced repaired channel, whenever threat memory decays slower than reward memory ($r_{\text{threat}} < r_{\text{reward}}$), the channel undergoes mandatory future sign inversion toward avoidance even with zero new negative events.

Picture two agents entering a test with equal net preference `+0.5` and equal task performance. During quiet rest, the agent carrying temporary fatigue recovers toward baseline while the agent carrying structural wear holds a nonzero residual floor. And if a balanced repaired channel forgets rewards faster than threats, its net valence crosses from positive to negative on its own over time.

These are machine-checked theorems on finite-budget dynamical and graph-cohomological models. Under `RELIC`'s three-layer epistemic firewall, mathematical invariants of agency and repair never settle metaphysical consciousness or moral patienthood without an external normative premise.

Links: [RELIC Pillar Guide](research/relic.md) · [THEIA Pillar Guide](research/theia.md) · [Publications](PUBLICATIONS.md) (`P10`) · [`relic`](https://github.com/OperatorPhoenix/relic) · [`theia`](https://github.com/OperatorPhoenix/theia)

---

## 13. Unconditional Obstructions in Pure Algebra, Logic, and Complexity

Independent of dynamical hypergraphs or neural benchmarks, the pure-mathematics collection (`Formal Mathematics`, linked to `Algebraic Inference`) proves unconditional impossibility ceilings across universal algebra, Boolean complexity, discrete geometry, and arithmetic descent.

Any coordinatewise representation homomorphism pulls back polymorphism-closed decision regions (such as 2-SAT majority and 3-XOR Mal'tsev global sections) to polymorphism-closed upstream regions. An upstream 1-in-3-SAT Schaefer obstruction therefore blocks factoring through any polymorphism-closed downstream head. In Boolean complexity, Lean 4 proofs establish Minsky-Papert parity threshold-degree walls (even with unbounded weights) and Boolean Hadamard/Forster margin ceilings.

Three additional walls expose where local or abelian projections go blind. Every abelian quotient of the discrete Heisenberg carry extension splits trivially, proving abelian invariants cannot see the non-abelian carry obstruction. Tseitin coboundary sums vanish locally while global parity remains obstructed. And the 4-vertex Hamming square violates the `CAT(0)` four-point curvature inequality.

Universal algebraic theorems hold unconditionally inside their definitions. Conditional arithmetic-geometry premises (such as horizontal-shtuka admissibility) are isolated from unconditional identities, and lifting single-layer margin or carry walls through multi-layer nonlinear attention stacks remains open.

Links: [Connections](CONNECTIONS.md) · [Publications](PUBLICATIONS.md) (`P07`, `P07A`, `P07B`) · [`formal-mathematics`](https://github.com/OperatorPhoenix/formal-mathematics) · [`algebraic-inference`](https://github.com/OperatorPhoenix/algebraic-inference)

---

## 14. Clockless Computation, Passive Circuit Models, and Pre-Genetic Persistence

One bounded positive-cone saturating law (binary signs `{0, +1}`, integer multiplicity `m ≤ 8`, factor arity `k ≤ 3`) compiles into four constructive arenas with verified boundaries. Under idealized zero off-conductance (`G_off = 0`), a passive two-rail (`+1 V` / `0 V`) resistive divider matches the saturating hypergraph target with zero residual, while irreversible bit erasure and phase ratchets obey positive Joule heat lower bounds. On a `±50%` Pelgrom conductance-mismatch benchmark, a ratiometric shunt-trim bridge holds `0` common-mode residual even at extreme rational scales (`1 + 2^-600`, `10^200`).

For voting and algorithms, a gain-restored ternary quorum tree over $K = 3^L$ leaves has merge depth $L = \lceil \log_3 K \rceil$ and synchronous physical latency **`T = 2L - 1` ticks**. With `9` leaves, the output passes `0.60` at tick `3` and drops to `0.0000` if any single leaf fails. Ten algorithm and coding families compile inside the same positive-cone rules: max-flow, shortest paths, definite Horn-SAT, tropical Viterbi, Gale-Shapley matching, Pearl `do(X)` clamping, Hamming `[7,4,3]`, `C_5` zero-error capacity, `AG(2,3)` 2-sparse sensing, and distance-3/5 QEC syndrome decoding. Each is checked against exact rational or `GF(2)` oracles. In biophysics, positive-cone dynamics compile linearly into deterministic mass-action enzyme pools while separating unnormalized monomial, hard-clipped, and canonical divisive pre-genetic models.

Scope limits are tight across all four areas. Every `0.0 W` quiescent standby statement applies only to Level-1 idealized circuit equations (`G_off = 0`); physical CMOS leakage, active switching heat, and cryo-cooler power are never claimed to be zero, and zero silicon bench measurement is claimed. Reaction-network compilation is deterministic quasi-steady-state (not low-copy Gillespie kinetics), and the modular degree-8 conformer comparison (`154/165` vs. `165/165`) holds only at `N = 11` point extent. Definite Horn-SAT compiles (not NP-complete 3-SAT), Pearl `do(X)` refuses cyclic graphs, and Hamming `d_min = 3` aliases on 2-bit faults.

Links: [THEIA Pillar Guide](research/theia.md) · [Applications](APPLICATIONS.md) · [Publications](PUBLICATIONS.md) (`P02`, `P07C`) · [`theia`](https://github.com/OperatorPhoenix/theia) · [`theia-silicon`](https://github.com/OperatorPhoenix/theia-silicon) · [`theia-algorithms`](https://github.com/OperatorPhoenix/theia-algorithms) · [`theia-biophysics`](https://github.com/OperatorPhoenix/theia-biophysics)

---

## Where to Go Next

- Match findings to concrete domains: [Applications (All 18 Arenas)](APPLICATIONS.md)
- Check which cross-domain links are proved vs. parallel vs. open: [Cross-Domain Connections](CONNECTIONS.md)
- Inspect failure modes and counterexamples: [Limitations & Counterexamples](LIMITATIONS.md)
- Browse all 17 manuscripts and the 5-book RELIC guide: [Publications](PUBLICATIONS.md)
