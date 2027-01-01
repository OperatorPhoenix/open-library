# PHYSIS: Developmental Physics and Embodied Systems

**How can you test whether an artificial system learns from continuous experience without exploiting hidden shortcuts in its environment?**

`PHYSIS` provides mathematical contracts, cheat-proof test worlds, and non-invasive diagnostics for systems that start from symmetric zero weights and learn through unbroken sensorimotor interaction. Candidate controllers receive no pre-loaded lookup tables, external reward scripts, global `(x, y)` coordinates, or hidden episode resets. Every controller operates inside an unlabeled egocentric sensory–motor loop whose stability, symmetry, and resource conservation can be audited in exact rational arithmetic.

---

## Why Testing Developmental Learning Is Hard

Embodied benchmarks often reward shortcuts that have nothing to do with learning. Five recurring flaws undermine standard experiments.

First, simulated worlds can leak an idle clock. If an environment ticks forward or flickers when the agent does nothing, a controller can synchronize to that background rhythm and fake temporal coordination.

Second, coordinate and wire-index leaks hide poor learning. Passing global `(x, y)` coordinates, compass headings, or fixed channel meanings (such as "action 0 always moves North") allows a hardcoded policy or lucky initialization to score well without ever discovering how its body interacts with the world.

Third, long timescales expose numerical blowups and sensor saturation. Explicit update steps oscillate and diverge once step size times decay rate crosses $\Delta t \cdot \lambda > 2$. Even inside the stable band, a $400\times$ jump in sensor brightness saturates a fixed-gain normalizer onto its ceiling unless the background reference scales alongside the signal.

Fourth, fast plasticity washes out unless memory splits across timescales, while careless valence rules invite reward hacking. Fast waking weights adapt quickly to new contingencies, yet droughts or distractors erase them unless they consolidate into a slow store during physiological sleep. On the flip side, rewarding rest (waking passive healing) or letting an agent adjust its own valence scale while awake creates closed-cycle reward arbitrage.

Fifth, nonnegative circuits without negative weights face two classic failure modes. A punished action that causes a sudden visual jump can leak false relief and erase the agent's own rejection memory. Worse, rejecting every available motor channel one by one can lock the agent in an all-blocked deadlock ("coffin") where no action can fire again.

`PHYSIS` encodes each of these failure modes as a formal mathematical contract and an automated experimental refusal test.

---

## What PHYSIS Provides

The program splits the organism's dynamical equations, the physical environment, and the external measurement apparatus into three packages: `physis-dynamics`, `physis-worlds`, and `physis-lab`. Inside `physis-dynamics`, the continuous differential-equation substrate stands on its own, while the discrete nonnegative control substrate and the continuous–discrete bridge build on the saturating-hypergraph foundations of `arche-dynamics` and `theia-dynamics`.

### 1. Bounded Seven-Species Dynamical Contracts Across $400\times$ Scale Sweeps

Continuous developmental controllers use a closed seven-species grammar: leaky integrative fields, two-timescale Hebbian and sleep-distillation synapses, non-negative homeostatic reserves, thermodynamic valence potentials, bounded phase oscillators, simplex competition kernels, and bounded capacity and motive readouts. Discontinuous switches and hard step indicators are excluded because they fail global Lipschitz bounds.

Every leaky field moves state $x$ toward drive $d$ with time step $\Delta t > 0$ and relaxation rate $\lambda > 0$:

$$x' = (1 - \Delta t\,\lambda)\,x + \Delta t\,d.$$

When $|x| \le B$, $|d| \le \lambda B$, and $0 \le \Delta t \cdot \lambda \le 1$, the updated state $x'$ remains inside $[-B, B]$. Permuting sensory channels, motor channels, internal pools, or 2D spatial orientations commutes with this update with exact zero rational residual (`0/1`, never a floating-point tolerance).

To handle $400\times$ changes in external signal intensity without losing contrast, peripheral inputs pass through divisive Naka–Rushton Weber normalization:

$$w(x; \varepsilon, \bar{s}) = \frac{x}{|x| + \bar{s} + \varepsilon},$$

where $\varepsilon > 0$ is a small numerical floor and $\bar{s} \ge 0$ is the running background scale. `PHYSIS` separates three properties that are often blurred together:
- Pointwise confinement guarantees $|w(x; \varepsilon, \bar{s})| < 1$ for every finite rational input $x$.
- Nontrivial finite-sweep confinement checks boundedness across a multi-scale sweep spanning at least a $400\times$ ratio; a degenerate single-scale sweep returns a refuted receipt.
- Asymptotic simultaneous scaling (for $x \ne 0$) scales both the signal $c x$ and the adaptive background $c \bar{s}$ by $c > 0$. The output stays within $\varepsilon / (c (\bar{s} + |x|))$ of the scale-free contrast ratio $x / (|x| + \bar{s})$.

One arithmetic check shows why adaptive background tracking matters. Set $x = 1/2$, $\bar{s} = 1/2$, and $\varepsilon = 1/16$, giving a true contrast ratio of $1/2$. Scaling both signal and background by $c = 100$ produces $w(50; 1/16, 50) = 800/1601 \approx 0.4997$. Scaling only the signal while holding $\bar{s} = 1/2$ fixed produces $w(50; 1/16, 1/2) = 800/809 \approx 0.9889$, smashing interior contrast onto the rail.

### 2. Sleep Consolidation Pairs and Nonnegative Loop Breakers

Each plastic pathway pairs a fast waking weight with a slow consolidated twin gated by a binary physiological sleep signal. While awake, both the slow synaptic weights and the slow valence scale stay frozen (`0.0` measured drift). During physiological sleep, slow weights distill convexly toward the fast waking weights inside $[-B, B]$ so waking droughts and distractors cannot erase consolidated skills.

Alongside continuous differential equations, `PHYSIS` includes a discrete nonnegative ("positive-cone") embodied control substrate built on `arche-dynamics`. Two loop-breaking mechanisms stand out.

First, a two-stage feed-forward silence gate quenches spurious visual-flux relief on punished transitions to exact `0` whenever aversive input exceeds the gate's quenching threshold (for instance, inside the winner-isolation band $[0.24, 0.34]$). Weak aversive inputs below that threshold do not zero the gate, because exact silencing depends on sufficient aversive magnitude.

Second, a $(K-1)$-of-$K$ anti-deadlock ("anti-coffin") loop breaker manages $K$ symmetric motor channels. Blocking up to $K - 1$ channels leaves every active rejection latch intact with zero peer erosion and channels exploration onto the sole remaining wire. Only when all $K$ channels block at once does a conjunctive detector fire a flush pulse. That pulse clears transient rejection latches and the waking episodic scratchpad while sparing sleep-consolidated slow memory.

### 3. Blind Egocentric Worlds and Non-Invasive Observation

An agent's learning curve is only as trustworthy as its test environment. `PHYSIS` formalizes ten blind-world anti-cheat contracts checked in Lean 4 and exact rational Python verifiers.

Under zero organism drive, an undisturbed world must stay at its exact fixed point (`0/1` state and observation drift); flickering worlds fail on the first check. Multi-phase tests run as a single unbroken lifetime with zero hidden episode resets, exposing only unlabeled sensory scalars, a scalar humoral valence change, the binary sleep gate, and unlabeled proprioception.

Permuting the world's sensory and motor wires produces a bit-for-bit equivalent trajectory under the permuted organism. Averaged over all wire permutations, any blind newborn's first-step hit rate equals the exact symmetry chance ceiling $R/K$ (such as $1/4$ for one rewarded choice out of four). Demonstrating real learning requires experienced performance well above that chance ceiling with zero supervised `(X, Y)` flashcards. Ecological stocks conserve exact rational mass without unlogged clipping, and the external observatory (`physis-lab`) logs trajectories, discovers functional channel roles from unlabeled traces, and verifies bit-exact SHA-256 replay with zero post-birth weight edits.

### 4. The Eight-Regime Standalone Developmental Benchmark

To keep mathematical symmetry checks separate from empirical adaptation and out-of-distribution generalization, `physis-lab` ships a pure-stdlib eight-regime continuous-life benchmark suite. Every developmental organism starts at birth with all fast, slow, and forward weights set to zero and lives an unbroken life with zero external weight edits.

| Epistemic Layer | What Is Tested | Key Verified Results |
| :--- | :--- | :--- |
| I. Structural Contract Correctness | Symmetry, rotation, drift, and planted-cheat refusal | Exact `0/1` 24-tick four-channel permutation discrepancy; exact `1/4` newborn orbit mean; `0.0` 2D torus egocentric rotation residual; `0.0` awake drift on slow weights and slow valence scale; `7/7` fail-closed refusals on planted global-coordinate leaks, valence arbitrage, awake passive healing, channel bias, illegal awake slow-weight writes, and receipt tampering. |
| II. Demonstrated Unbroken-Life Adaptation | Six continuous-life regimes and paired ablations | Mid-life reversal climbs to `0.8609`, drops to `0.2969` right after unannounced reversal (confirming prior commitment), and recovers to `0.9359` (frozen newborn `0.2516`). Working-memory drought + sleep retains `0.9844` vs. `0.3281` without sleep twins (`+0.6563`). Nonlinear logistic commons achieves `100%` survival (`25.069/30` biomass, `0` extinct patches) under irreversible extinction dynamics vs. greedy collapse at tick `23` (`3/3` extinct). 2D egocentric torus foraging reaches `+0.4129` late net intake across `10/10` seeds vs. newborn `+0.0350`. Mid-life effector permutation melts motor calibration confidence (`0.9961` $\to$ `0.3094` $\to$ `0.9996`) as intake recovers to `+0.4340` (`121.8%` of pre-shift) vs. frozen policy `0.0000`. Paired ablations confirm causal necessity of sleep twins (`+0.6563`), Weber adaptation under $400\times$ lux shock (`0.8563` vs. `0.2625`), and feed-forward silence gating (escapes a punished loop in `4` ticks vs. a denominator-shunted gate trapped at depth `2/2`). |
| III. Held-Out Generalization and Honest Failure Boundary | Four unseen 2D torus worlds (zero trainer signals) | With learning frozen (zero-shot), experienced adults transfer positively to an unseen `9x9` sparse torus (`+0.2479` over newborn), `2x` hazard density (`+0.2317`), and `10x` sensory intensity (`+0.3163`). On adversarial semantic inversion (nutrient and hazard channels swapped), frozen prior habits steer toward hazards and produce genuine negative zero-shot transfer (`-0.1875` below newborn). Unbroken live plasticity then re-adapts to `+0.2325` (`+0.1708` above newborn). |

---

## Continuous vs. Discrete Substrates: Correspondence, Bounds, and Conditional Obstructions

Because `PHYSIS` maintains both continuous real-valued differential-equation models (on $\mathbb{R}$) and discrete nonnegative saturating models (on $[0, 1)$), a natural mathematical question is how the two formalisms relate. The Lean 4 bridge module and its eight exact-rational certificates in `physis-dynamics` establish exact scopes without overclaiming.

### Where They Coincide and Where They Stay Close

On the nonnegative ray ($x \ge 0$), at zero deadzone ($\tau = 0$), and with matched relaxation rate ($r = \Delta t \cdot \lambda \le 1$), the single-step discrete nonnegative Weber update equals the continuous leaky-field Weber update. It commutes synchronously under channel permutations and preserves multi-timescale octave Euler stability. Along scalar trajectories with nonnegative forcing, matching initial states ($x_0 = z_0$), and $\tau = 0$, the iterated trajectories match step-for-step.

Pairing two nonnegative rails $(x^+, x^-) \in [0, \infty)^2$ with mutual denominator shunting satisfies the exact cross-shunted dual-rail identity:

$$F^+ - F^- = \frac{x^+ - x^-}{\varepsilon + \bar{s} + |x^+ - x^-| + 2 \min(x^+, x^-)}.$$

This difference reproduces signed Weber normalization of $x^+ - x^-$ if and only if $x^+ = x^-$ or $\min(x^+, x^-) = 0$, and damps output magnitude whenever both rails are active at once.

For scalar contractive operators ($0 \le L < 1$, $r \in (0, 1]$, $\tau \ge 0$), the discrepancy between iterated continuous and discrete updates stays uniformly bounded for all $t \in \mathbb{N}$ by $(1 - r(1 - L))^t |x_0 - z_0| + \tau / (1 - L)$. When $L > 1$ (as in bistable quadratic memory latches), only an exponentially growing finite-horizon discrete Grönwall bound holds, paired with the single-step $O(\Delta t^2)$ Euler half-grain discrepancy bound $\frac{\Delta t^2 |\lambda|}{4} |\lambda x - d|$ when splitting a step $\Delta t$ into two half-steps.

### Five Conditional Obstructions

Naive direct identification beyond those nonnegative, zero-deadzone, synchronous regimes hits five proved conditional obstructions. Each depends on its fixed-coordinate, single-edge, unadjusted-parameter, or scheduling premise:

| # | Regime and Premise | Proved Conditional Obstruction | Excluded Generalization |
| :---: | :--- | :--- | :--- |
| 1 | Fixed single-rail nonnegative coordinates and stiff step rates | On negative inputs $x < 0$, signed Weber normalization is negative while fixed single-rail nonnegative clamping collapses to `0`. A nonnegative vector summing to zero must vanish. Stiff Euler steps ($1 < \Delta t \cdot \lambda < 2$) flip polarity ($-x_0 < x_1 < 0$) whereas convex nonnegative steps ($r \in (0, 1]$) stay nonnegative. | Does not rule out dual-rail opponent encodings or arbitrary nonlinear coordinate maps. |
| 2 | Positive deadzone ($\tau > 0$) at single-step rate $r = 1$ | Under $0 < \Delta t \cdot \lambda < 1$, zero-drive explicit Euler stays positive and injective for all finite steps. Full-rate ($r = 1$) deadzone truncation collapses every pair $0 < x_1 < x_2 \le \tau$ non-invertibly to `0` in one tick. | Does not apply to fractional relaxation $0 < r < 1$, which retains positive geometric tails. |
| 3 | Unadjusted quadratic latch in the saddle-node load gap | For any self-reinforcement $m_s > 0$ and deadzone $\tau \in (0, 1)$, there is a load $c$ below $m_s / 4$ where, from $z_0 = 1/2$ at identical unadjusted $(m_s, c)$, the $\tau = 0$ trajectory stays $\ge 1/2$ forever while $\tau > 0, r = 1$ collapses to `0` in finite time (for example, $m_s = 16, \tau = 1/5, c = 7/2$ collapses at tick `3`, creating $\ge 1/2$ divergence). | Refutes naive unadjusted parameter reuse at fixed load $c$, not parameter-remapped loads. |
| 4 | Single-edge bounded integer multiplicities | Against any bounded single-edge integer multiplicity alphabet $m \in \{0, \dots, M_{\max}\}$ at fixed gain $g$, leak $g_L$, and state $z$, a continuous midpoint weight $w = 1/2$ keeps a uniform positive response gap $\ge g z g_L / (2 (g_L + g M_{\max} z)^2)$ from every single-edge monomial response. | Does not preclude rescaling conductance ratios $g / g_L$ or multi-node rational circuit encodings. |
| 5 | Sequential vs. synchronous update order | On a symmetric two-node mutual shunt ($0 < g \le g_L$, $z_0 > 0$), sequential Gauss–Seidel evaluation elevates the second node above synchronous parallel evaluation ($f(z_0, z_0) < f(z_0, f(z_0, z_0))$). That breaks two-channel symmetry in one sweep. | Applies to sequential scheduling; synchronous parallel updates preserve symmetry. |

Whether a general nonlinear topological conjugacy or homeomorphism exists between the full coupled continuous and discrete architectures under arbitrary coordinate transformations remains an open mathematical question. For that reason, the continuous substrate, the discrete substrate, and their bridge remain three peer namespaces inside `physis-dynamics`.

---

## Five-Tier Epistemic Firewall and Honest Scope Limits

Every claim across the `PHYSIS` packages and papers belongs to one of five non-overlapping tiers:

1. Tier 1 (Proved Physical and Mathematical Mechanisms): machine-checked Lean 4 primary theorems (`0 sorry`, standard axioms only) paired with exact rational certificates.
2. Tier 2 (Demonstrated Standalone Behaviors): reproducible closed-loop runs in open, zero-proprietary environments (`physis-worlds` and `physis-lab`), including the eight-regime developmental benchmark suite and bit-exact SHA-256 causal replay.
3. Tier 3 (Developmental Hypotheses): scaling conjectures and long-arc objectives (such as multi-agent ecological speciation, episodic spatial mapping, and compositional language) evaluated outside the standalone benchmarks without completeness proofs.
4. Tier 4 (Operational Interpretations): engineering terms (such as *somatic deficit*, *sleep distillation*, or *anti-coffin flush*) anchored to named equations and never claimed as biological equivalence.
5. Tier 5 (Philosophical Conclusions, Out of Formal Scope): `PHYSIS` makes zero formal claims regarding phenomenal consciousness, subjective experience, sentience, general intelligence, or moral patienthood.

The standalone eight-regime benchmarks test compact reactive local-field tasks ($K = 3\text{–}8$ unlabeled channels, $7\times 7$ to $9\times 9$ discrete tori, short `2`-tick working-memory delays, single-agent rotational commons). They establish contract compliance and controlled continuous-life adaptation, not multi-step planning, episodic mapping, or multi-agent strategic cooperation.

---

## Technical Reference Map and Where to Go Next

Exact Lean 4 theorem identifiers, certificate IDs (`PHYSIS-C01A`–`PHYSIS-C16`, `PHYSIS-W01`–`PHYSIS-W06`), and benchmark regime receipts (`R1–R8`) live in the three standalone repositories:

- Core contracts, bridge certificates (`Physis.Bridge`), and `36` Lean 4 modules: [physis (`physis-dynamics`) README](https://github.com/OperatorPhoenix/physis)
- Blind physical environments and `W1–W10` anti-cheat audits: [physis-worlds README](https://github.com/OperatorPhoenix/physis-worlds)
- Non-invasive observatory, ablations, and `R1–R8` benchmarks: [physis-lab README](https://github.com/OperatorPhoenix/physis-lab)
- Upstream saturating hypergraph dynamics: [ARCHĒ Pillar Overview](./arche.md)
- Across the Open Library: [Discoveries](../DISCOVERIES.md) · [Applications](../APPLICATIONS.md) · [Connections](../CONNECTIONS.md) · [Limitations and Counterexamples](../LIMITATIONS.md) · [Publications and P09 Guide](../PUBLICATIONS.md) · [Manuscript Introductions](../publications/manuscripts.md)
