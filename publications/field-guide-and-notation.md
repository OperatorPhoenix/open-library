# Field Guide & Mathematical Notation Reference

## How can I use this?

Keep this page open whenever an unfamiliar symbol, shorthand, or scope qualifier pops up in a manuscript or repository README (`d_i^0` vs. `D_i^0`, `shrink_τ`, `r*`, `hobs0`, `H¹`, `PL8`, `Semantic C14 v3`, or `τ = 0` vs. `τ > 0`). Each entry explains the idea in plain English first, then gives the GitHub-native equation, its required hypotheses, and its Lean 4 anchor so you do not have to open a 32-page print layout to decode a formula.

---

## 1. Six Easy-to-Confuse Pairs (Read This First)

Most misreadings across this library come from mixing up two closely related terms. Keeping these six pairs separate protects you from almost every overclaim:

| Pair | Plain-English Distinction | Why Mixing Them Fails |
| :--- | :--- | :--- |
| **`d_i^0` vs. `D_i^0`** | Lowercase $d_i^0$ is the dimensionless external shunt (normalized by gain $g$); uppercase $D_i^0 := g\,d_i^0$ is physical conductance. | At canonical $g = 11/32$, the sleep shunt is $d_{\text{sleep}}^0 = 1/4$ dimensionless but $D_{\text{sleep}}^0 = 11/128$ in conductance units; smooth critical rim at $m_s = 8$ is $d_{\text{crit}}^0 = 6/11$ vs. $D_{\text{crit}}^0 = 3/16$. |
| **`\|F_i(z)\| < 1` vs. `\|z_i(t)\| <= 1`** | Single-step target confinement holds unconditionally ($g_L > 0, d_i^0 \ge 0, \tau \ge 0$); multi-tick trajectory confinement requires extra hypotheses. | Over-relaxing with $r_i > 1$ breaks convexity and exits $[-1, 1]$ in one tick even though the instantaneous target stays inside $(-1, 1)$. |
| **`τ = 0` vs. `τ > 0`** | Zero deadzone ($\tau = 0$) is a smooth mathematical limit; any positive deadzone ($\tau > 0$, e.g. $2^{-20}$) adds a quiet zone around zero. | For every $\tau > 0$, the memory-retention rim sits below the smooth limit ($c^*(m_s, \tau) < m_s / 4$), and linear Hopf instability from zero vanishes because the origin Jacobian is zero. |
| **`r = 1` vs. `0 < r < 1`** | Full-step updates ($r = 1$) jump to the target; fractional rates ($0 < r < 1$) blend the old state with the new target. | Above the collapse rim, $r = 1$ hits exact `0` in finite steps, while every fractional rate $0 < r < 1$ decays geometrically as $(1 - r)^d z(t) > 0$ and never hits exact `0` in finite time. |
| **`Level-1 0.0 W` vs. Physical Silicon** | Level 1 means idealized circuit equations with zero off-conductance ($G_{\text{off}} = 0$); Level 4 means physical bench measurements (unclaimed). | Real CMOS transistors leak current and cryogenic coolers draw wall power; Level-1 `"0.0 W"` standby is an algebraic circuit identity, never a bench claim. |
| **`law` vs. `point` extent & `C14` v3 verdicts** | `law` theorems quantify over general parameter families; `point` theorems certify concrete finite witnesses (like `N = 11` conformers). | A finite witness proves an example or counterexample at one size, never an arbitrary-$N$ universal law. Runtime **Semantic `C14` v3** receipts label each check `unconditionally_applicable`, `conditionally_applicable`, `unresolved`, or `refuted`. |

---

## 2. Saturating Hypergraph Dynamics (`ARCHĒ`, Pillar I)

### Self-Normalizing Interactions With a Quiet Zone

Each node $i$ combines incoming products of neighboring nodes (single signals, pairs, or triples), divides the total drive by a denominator that grows with total incoming activity so outputs cannot explode, and applies a small quiet zone around zero that snaps tiny noise to exact zero. The node then blends that instantaneous target with its previous state at relaxation rate $r_i \in (0, 1]$.

### Core Equations

Soft-thresholding (deadzone shrinkage) snaps signals smaller than $\tau$ in magnitude to zero and pulls larger signals inward by $\tau$:

$$\mathrm{shrink}_\tau(u) := \begin{cases} u - \tau, & u > \tau, \\ 0, & |u| \le \tau, \\ u + \tau, & u < -\tau. \end{cases}$$

The instantaneous divisive target $F_i(z)$ and relaxed state step are:

$$F_i(z) := \mathrm{shrink}_\tau\!\left(\frac{g \sum_{e \ni i} s_e m_e \prod_{j \in e} z_j}{g_L + g\,d_i^0 + g \sum_{e \ni i} m_e \prod_{j \in e} |z_j|}\right), \qquad z_i(t+1) = (1 - r_i)\,z_i(t) + r_i\,F_i(z(t)).$$

Node states live in $z_i(t) \in [-1, 1]$ with relaxation rates $r_i \in (0, 1]$, canonical gain $g = 11/32$, leak $g_L = 1/2$ ($g_L / g = 16/11$), dimensionless shunt $d_i^0 \ge 0$, deadzone $\tau = 0$ (smooth) or $\tau = 2^{-20}$ (canonical), polarity $s_e \in \{-1, 0, +1\}$ ($s_e = 0$ is a pure-denominator shunt), native arity $1 \le k_e \le 3$, and integer multiplicity $1 \le m_e \le 8$. `Arche.Core.ol1Step_abs_lt_one` proves $|F_i(z)| < 1$; multi-tick $|z_i(t)| \le 1$ requires $r_i \in (0, 1]$ and $|z_i(0)| \le 1$.

### Key Thresholds, Latency, and Simplification Rules

Combine leak and external shunt into the dimensionless load $c := g_L / g + d^0$. In the smooth limit ($\tau = 0$), a self-latch of multiplicity $m_s$ holds memory up to $c^*(m_s, 0) = m_s / 4$ (giving $d_{\text{crit}}^0 = 6/11$ at $m_s = 8$). For every $\tau > 0$, the rim shifts below $m_s / 4$, independent of $r \in (0, 1]$ (`cts01a_positive_tau_multirate_saddle_node_phase_diagram`). Above the rim ($c > c^*$), $r = 1$ hits exact `0` in finite steps (`cts01b`), while $0 < r < 1$ obeys $z(t+d) = (1 - r)^d z(t) > 0$ for every finite $d$ (`cts06`).

For $K$ voters merged in a gain-restored ternary tree of depth $L = \lceil \log_3 K \rceil$, synchronous physical commit latency is $T = 2L - 1$ (`cts12`).

Grouping micro-nodes into fibers of size $M$ at fixed canonical gain fails for all $M \ge 2$ (`cts13a`), because unary edges scale by $M$ while cubic edges scale by $M^3$. To preserve an unscaled macro-hypergraph $G_0$ across arbitrary nonnegative micro-states, you must rescale micro-gain to $g_{\text{micro}} = g / M^{d_{\max}}$ and compensate each edge's multiplicity by $M^{d_{\max} - k_e} m_e$. That lift fits the native budget $m \le 8$ if and only if:

$$M^{d_{\max} - k_e}\, m_e \le 8$$

(`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts13b_arity_compensated_tensor_lift_preserves_unscaled_macro_and_native_budget_iff`).

---

## 3. Hardware, Silicon, Biophysics, and Governance (`THEIA`, Pillar II)

### Divisive Normalization as Circuits, Enzymes, and State Compression

Inside a nonnegative (`positive-cone`, $s_e \in \{0, +1\}$) network, one rational fraction describes three physical systems:

1. In an idealized passive resistive voltage divider with zero off-conductance ($G_{\text{off}} = 0$, Level 1), the node voltage equals the positive-cone divisive target (`Theia.Steering.Part09.r36_passive_kirchhoff_divider_exact_ol1Target_equivalence`):

$$V_i = \frac{\sum_e G_e V_e}{G_L + G_i^0 + \sum_e G_e}.$$

2. In deterministic mass-action enzyme kinetics (CRN quasi-steady state), equilibrium matches the divisive target with zero QSS residual (`Theia.Steering.Part05.r23_positive_cone_ol1_exact_mass_action_qss_equivalence`). Negative edges ($s_e = -1$) cannot be built from nonnegative catalysis without dual-rail encoding:

$$k_{\text{on}} \prod_{j \in e} x_j - \left(k_L + \sum_e k_{\text{on}} \prod_{j \in e} x_j\right) x_i = 0.$$

3. In clockless state-machine compression (forward bisimulation quotient), two internal states $s_1, s_2$ may be merged only if they produce identical outputs now and transition to equivalent states under every input (`TheiaSilicon.ProgramCompilerLaws.PC_05_forward_bisimulation_quotient_preserves_observable_trace`). Any counterexample-guided refinement (CEGAR) leaking witness blocks the merge, and exceeding a symbolic binary decision diagram (ROBDD) node budget (`max_nodes = 200,000`) flags `bounded_incomplete` fail-closed:

$$s_1 \sim s_2 \implies \mathrm{obs}(s_1) = \mathrm{obs}(s_2) \;\land\; \delta(s_1, a) \sim \delta(s_2, a).$$

---

## 4. White-Box Neural Forensics, Alignment, and Exact Numerics (ATLAS and Companions)

*Pillar III (`ATLAS`) and the verification, numerical, economic, and pure-mathematics packages rest on independent algebra, probability, and IEEE-754 arithmetic, not on the `ARCHĒ` hypergraph equation.*

### Neural Inspection & Flip Radius (`atlas-whitebox`, `algebraic-inference`)

When an upstream layer $f: X \to Y$ feeds a downstream decision rule $D: Y \to \mathcal{A}$, pulling the decision partition back to input space obeys exact composition $(g \circ f)^* D = f^*(g^* D)$ (`AlgebraicInference.Foundations.DecisionNerveCore.pullbackDecision_comp`). Expanding $\mathrm{SwiGLU}(x) = W_o (\mathrm{SiLU}(W_g x) \odot (W_u x))$ gives a 1-parameter gauge-invariant cubic form (`swigluCubicForm_gauge_invariant`) and decomposes any weight fine-tune into four exact nonlinear channels (`swiglu_nonlinear_four_channel_diff`), which explains why linear concept erasure still leaks quadratic and cubic residuals.

Suppose a pre-normalization readout sums contributions $x = \sum_{i \in S} w_i$ with signed winner-versus-runner-up contrasts $f_i := \langle a_t - a_j, w_i \rangle$. When opposing terms nearly cancel ($\sum |f_i| \gg \sum f_i$), a small relative perturbation flips the winner. Under equal class biases, the exact componentwise relative flip radius is:

$$r^\star = \frac{\sum_i f_i}{\sum_i |f_i|} \in (0, 1]$$

(`AtlasWhitebox.DecisionContracts.NormalizedReadoutFlipRadius.equal_bias_normalized_readout_sharp_flip_iff_any_radius`). Whenever class biases are unequal or margins are inconsistent, the certifier fails closed. For extreme coordinate magnitudes, factoring out exponents with `frexp`/`ldexp` before squaring prevents float64 underflow at $2^{-600}$ and overflow at $10^{200}$, driving three-tier `OUT_OF_ATLAS` exact fallback (`rounded_chart_transport_margin_certifies_both_real_and_float_host`).

### Token Credit Attribution & Cyclic Preferences (`sequence-optim`)

Given a growing prefix history (filtration) $\mathcal{F}_0 \subseteq \dots \subseteq \mathcal{F}_T$, define conditional expectations $M_t := \mathbb{E}[X_T \mid \mathcal{F}_t]$ and step increments $\Delta_t := M_t - M_{t-1}$. True martingale increments are orthogonal, so total variance splits across steps with zero $1/L$ horizon dilution (`doob_filtration_martingale_variance_decomposition`):

$$\mathrm{Var}(X_T) = \mathrm{Var}(M_0) + \sum_{t=1}^T \mathbb{E}[\Delta_t^2].$$

Exact dyadic auditing separates this filtrated theorem from finite-sample weighted second moments ($\sum_y \pi(y) X(y)^2 = \mathrm{probVar}_\pi(X) + (\mathrm{probMean}_\pi(X))^2$) and catches correlated non-martingales or $2^{-44}$ drift hidden below `1e-12` float tolerances.

Any scalar reward $r$ induces differences $d_0(r)(i, j) = r_i - r_j$ summing to zero around a 3-cycle, so it cannot fit cyclic $2/3$ Rock–Paper–Scissors pairwise preferences. On the unaveraged 3-edge directed-cycle KL sum $\sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}(2/3 \,\|\, \sigma(\beta\, d_0(r)(e)))$, two proved Pinsker floors hold: $\ge 8/225$ (two-sided gap `2/15`) and $\ge 1/18$ (`1.5625×` tighter via one-sided non-positive edge gap `1/6`). Both sit below the exact convex infimum $\ln(32/27) \approx 0.1699$. Fitting two edges to zero error reverses the held-out third edge from $2/3$ to $1/5$ (excess KL risk $\ge 98/225$, exact $\ln(5/3) \approx 0.5108$).

### Exact IEEE-754 Verification & Economic Networks (`verification-kernel`, `exact-numerics`, `economic-networks`)

Coarsening an observation grain never raises its verification floor ($\mathrm{floor}_{\text{coarse}} \le \mathrm{floor}_{\text{fine}}$, `Grain.coarsen_le`). When an analytical IEEE-754 summation bound's $d u < 1$ premise fails, `certify_rounded_tree_with_vk` preserves `None` rather than reporting `0`. Concrete IEEE-754 `binary32` states and signed-rank Difference Bound Matrices form an exact monotone Galois connection (`b32_galoisConnection`) with round-to-nearest-even parity-flip transfer (`rneParityFlipTransfer`).

On a weighted network, any edge flow $f$ splits orthogonally into a consistent potential gradient $\delta \phi$ plus a cyclic harmonic residual $f_{\text{harm}}$ (`weighted_hodge_pythagorean`):

$$f = \delta \phi \oplus f_{\text{harm}}, \qquad \|f\|_W^2 = \|\delta \phi\|_W^2 + \|f_{\text{harm}}\|_W^2.$$

Exact rational Gauss–Jordan elimination recovers `1/3` harmonic energy on `[2^54, 1, -2^54]` where `binary64` `lstsq` inflates error `99×` to `33.0`. For discrete-cent Eisenberg–Noe clearing, real feasibility matches Galois lattice feasibility (`galois_nary_real_feasible_iff_lattice_feasible`), while separating unconstrained greatest pre-fixed subsolutions (`(2, 2, 1)`) from obligation-capped (`hcap`) clearing fixed points (`(1, 1, 1)`).

---

## 5. Developmental Physics & The Continuous–Discrete Bridge (`PHYSIS`, Pillar IV)

### Bounded Continuous Experience vs. Discrete Positive-Cone Control

Continuous developmental models (`Physis.Developmental.*`) evolve over real numbers via gain-bounded leaky fields and Naka–Rushton Weber normalization. Discrete embodied models (`Physis.Discrete.*`) evolve on $[0, 1)$ under the saturating hypergraph rule. Tracking where the two match and where they diverge prevents invalid leaps between ODEs and discrete positive-cone circuits.

### Core Equations & Bridge Boundaries

The gain-bounded leaky field and Naka–Rushton Weber normalizer are:

$$x^+ = (1 - \Delta t\,\lambda)\, x + \Delta t\, F(x, u), \qquad \mathrm{weberNorm}(\varepsilon, \bar{s}, x) := \frac{x}{\varepsilon + \bar{s} + |x|} \in (-1, 1)$$

with stability pins $0 < \Delta t < 1$, $\lambda > 0$, $\Delta t\,\lambda \le 1$, $\varepsilon > 0$, and $\bar{s} \ge 0$.

On the nonnegative ray $x \ge 0$ with $\tau = 0$ and matched step rate $r = \Delta t \cdot \lambda \le 1$, the unshrunk positive-cone step equals `leakyFieldStep` driven by $\lambda \cdot \mathrm{weberNorm}(\varepsilon, \bar{s}, x)$ (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_exact_positive_cone_leaky_weber_conjugacy`). Iterated trajectory equivalence holds conditionally whenever initial state and nonnegative forcing keep the orbit in the nonnegative cone. For cross-shunted nonnegative rails $(x^+, x^-) \in [0, \infty)^2$, the dual-rail co-contraction identity is:

$$F^+ - F^- = \frac{x^+ - x^-}{\varepsilon + \bar{s} + |x^+ - x^-| + 2 \min(x^+, x^-)}.$$

This equals signed $\mathrm{weberNorm}(\varepsilon, \bar{s}, x^+ - x^-)$ if and only if $x^+ = x^-$ or $\min(x^+, x^-) = 0$, and damps gain under co-contraction. For 1D $L$-Lipschitz operators, deadzone perturbation error obeys an all-time uniform bound $(1 - r(1 - L))^t |x_0 - z_0| + \tau / (1 - L)$ when $0 \le L < 1$, versus a finite-horizon discrete Grönwall bound $(1 + r(L - 1))^t |x_0 - z_0| + \tau ((1 + r(L - 1))^t - 1)/(L - 1)$ when $L > 1$.

Under stated fixed-coordinate, single-edge integer-multiplicity, unadjusted-parameter, and scheduling constraints, five conditional obstructions prove concrete gaps: (1) $r = 1, \tau > 0$ deadzone non-invertibility on $(0, \tau]$ vs. Euler positivity, (2) $O(1)$ divergence in the saddle-node gap $c \in (c^*(m_s, \tau), m_s/4)$, (3) bounded native integer multiplicity quantization against midpoint weight $1/2$, (4) single-rail negative-input/zero-sum collapse and stiff CFL $\Delta t \cdot \lambda \in (1, 2)$ sign flips, and (5) synchronous vs. sequential Gauss–Seidel $S_2$ symmetry breaking. Whether any general nonlinear topological conjugacy exists under arbitrary coordinate transformations across the full coupled architectures remains an open mathematical question.

Standalone `physis-dynamics` audits a seven-obligation structural contract (`PL1–PL7`) covering conservation, gain bounds, symmetry, and blind interfaces. **`PL8`** (`PHYSIS` Physical Law #8: functional loop separation / neurobiological evaluation-topology parity) is an active Tier-3 research frontier outside standalone `physis-lab` `R1–R8` benchmarks. *(Earlier RELIC Book 1–2 chapters separately used the shorthand `PL8` for backward threshold preimage tubes; in the public Open Library, `PL8` refers to `PHYSIS` Physical Law #8, while threshold-preimage invariance tubes are cited via `thresholdPullback` / `r26` below.)*

---

## 6. Relational Agency & Emergent Matter (`RELIC`, Pillar V & `GENESIS`, Pillar VI)

### `RELIC` Core Shorthands

The three-axis Having-vs.-Reading state $(L, U, A) \in \{0, 1\}^3$ tracks **substrate persistence** ($L$, `location_substrate`), **automatic live updating** ($U$, `update_automatic`), and **native forward access** ($A$, `access_native`). Those three axes separate Pure Reading `(0, 0, 0)`, External Scratchpad `(1, 0, 0)`, Functional Striation `(0, 1, 1)`, and Pure Having `(1, 1, 1)`, and cannot collapse to a binary label (`Relic.HavingVsReadingModern.three_axis_noncollapsible_to_binary`).

Separately from $(L, U, A)$ and distinct from `PHYSIS` `PL8`, tracing a downstream decision threshold backward to upstream inputs partitions coordinates into conjunctive floors, divisive veto ceilings, and **invariance tubes** (full `[0, 1]` intervals that cannot alter the downstream choice). A full `[0, 1]` threshold-preimage invariance tube is equivalent (`iff`) to sub-leverage decision blindness (`Sub-Leverage Ω_trans`): an internal hazard signal can be 100% linearly readable to an outside probe yet carry zero downstream causal power when its shunt coupling satisfies $d_H \le E / (\theta + \tau) - a$ (`Relic.RelicOneLawBridgeModern.thresholdPullback_invarianceTube_iff_zeroShuntActionability` and `Theia.Steering.Part06.r26_perfect_readout_zero_actionability_separation`).

A channel whose net baseline $b$ is masked by equal opposing signed traces $(c, c)$ widens its perturbation fragility window by:

$$\kappa = 1 + \frac{2c}{b}.$$

At $b = 1/2, c = 5$, that gives an exact `21×` flip-radius collapse (`Relic.CausalProvenanceTrustQuotient.balanced_opposition_fragility_window`).

On a 3-cycle cutset (`Relic.FederationModern.cycle3_cutset_zero_observed_nonzero_hidden`), the `3×` suppression amplification bound (and `7×` in weighted `P05B`) requires exact zero outside-cutset harmonic residual (`hobs0`); otherwise certified routines withhold the pure-cutset bound. Across Books 1 through 5, three epistemic tags mark where proof stops: `[Mathematical Theorem]`, `[Operational Model]`, and `[Philosophical or Normative Interpretation]` (see [RELIC Books 1–5 Guide](relic-books.md)).

### `GENESIS` (Pillar VI) Core Shorthands

On the 1D Trial 19424 ring, local sign-word observers on an isolated recurrent pattern cannot predict the next displacement from 5-step histories (`32/33` ambiguous). Six-step histories (`65` words) achieve `0/65` ambiguity and `0/6,130` blind errors across isolated trajectories, and break when two localized structures collide.

The Common-World Compatibility Rule states that demonstrating phenomenon $\Phi_1$ in one world recipe $\mathcal{W}_1$ and $\Phi_2$ in a different recipe $\mathcal{W}_2$ never implies coexistence in one universe without an explicit joint witness:

$$\mathcal{W}_1 \models \Phi_1 \;\land\; \mathcal{W}_2 \models \Phi_2 \;\not\Rightarrow\; \exists\, \mathcal{W}^* \models (\Phi_1 \land \Phi_2).$$

---

## 7. Preserved Full-Length Print & Reference Editions

Open the preserved full-length print and HTML reference editions whenever you need a printable layout, every Lean 4 anchor in one table, or the full eighteen-arena cards:

- [Canonical Mathematical Notation & Equation Reference (Markdown)](../papers/technical-guides/mathematical_notation_and_equation_reference.md): Complete cross-pillar symbol tables and primary Lean 4 FQNs.
- [Limitations, Counterexamples, Impossibility Walls & Open Research (Markdown)](../papers/technical-guides/limitations_counterexamples_and_open_research.md): Master table of proved impossibility walls, qualifications, and eight open research frontiers.
- [8-Page Executive Survey (HTML)](../papers/technical-guides/executive_survey_8page.html): Concise print-formatted overview of all six pillars and eighteen arenas.
- [32-Page A5 Technical Reference (HTML)](../papers/technical-guides/technical_reference_a5_full_32p.html): Pocket-style technical manual covering every major theorem family and certifier.
- [Complete Field Cards Deck (HTML)](../papers/technical-guides/field_cards_complete_deck.html): Printable six-pillar and eighteen-arena quick-reference cards.

*Back to:* [Publications Reading Room](../PUBLICATIONS.md) · [All 17 Manuscript Guides](manuscripts.md) · [RELIC Books 1–5 Guide](relic-books.md)
