# Mathematical Notation & Equation Reference

> **Scope:** Cross-library reference of canonical symbols, domains, units, operators, and exact Lean 4 theorem anchors spanning all **Six Peer Pillars**: `ARCHĒ` (I), `THEIA` (II), `ATLAS` (III), `PHYSIS` (IV), `RELIC` (V), and `GENESIS` (VI).
> **Repository Organization & Licensing:** `github.com/OperatorPhoenix` · Software & Lean 4 packages licensed under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); explanatory prose, books, field cards, and manuscripts licensed under `MITNC-1.1`.
> **Target Release:** `January 1, 2027` (`2027-01-01`).
> **Provenance:** Research questions, mathematical architecture, and falsification standards were directed by Phoenix; Lean 4 formalizations and executable code were co-developed with AI research agents and verified independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## 1. Pillar I (`ARCHĒ`) — Saturating Multilinear Hypergraph Dynamics

### 1.1 State Space, Parameters, and Core Update Operator
| Symbol | Domain / Type | Canonical Value (when specialized) | Meaning |
| :--- | :--- | :--- | :--- |
| $z_i(t)$ | $[-1, 1] \subset \mathbb{R}$ | — | Bounded node coordinate at discrete tick $t \in \mathbb{N}$ |
| $r_i$ | $(0, 1]$ | $r_i = 1$ (single-rate) or $0 < r_i < 1$ (fractional) | Convex leaky relaxation rate of node $i$ |
| $g, g_L$ | $\mathbb{R}_{>0}$ | $g = 11/32$, $g_L = 1/2$ | Hyperedge gain and leak conductance ($g_L / g = 16/11$) |
| $d_i^0$ | $\mathbb{R}_{\ge 0}$ | $0$ (unshunted), $1/4$ (sleep prune), $6/11$ (smooth rim at $m_s=8$) | Dimensionless $g$-normalized external shunt on node $i$ (physical conductance $D_i^0 := g\,d_i^0$: $11/128$ at sleep, $3/16$ at smooth rim) |
| $\tau$ | $\mathbb{R}_{\ge 0}$ | $0$ (smooth limit) or $2^{-20}$ (canonical deadzone) | Symmetric soft-thresholding quiet-zone parameter |
| $s_e \in \{-1, 0, +1\}$ | `TermSign` polarity of hyperedge $e$ | $+1$ in positive cone ($0$ = pure denominator shunt) | Cooperative ($+1$), pure shunt ($0$), or inhibitory ($-1$) hyperedge sign |
| $k_e, m_e$ | $\mathbb{N}_{\ge 1}$ | Native budget: $k_e \le 3$, $m_e \le 8$ | Hyperedge arity (fan-in size) and integer multiplicity |

**Soft-Thresholding (Deadzone Shrinkage) Operator:**
$$\mathrm{shrink}_\tau(u) := \begin{cases} u - \tau, & u > \tau, \\ 0, & |u| \le \tau, \\ u + \tau, & u < -\tau. \end{cases}$$

**Instantaneous Divisive Target $F_i(z)$ and Relaxed State Step:**
$$F_i(z) := \mathrm{shrink}_\tau\!\left(\frac{g \sum_{e \ni i} s_e m_e \prod_{j \in e} z_j}{g_L + g\,d_i^0 + g \sum_{e \ni i} m_e \prod_{j \in e} |z_j|}\right), \qquad z_i(t+1) = (1 - r_i)\,z_i(t) + r_i\,F_i(z(t)).$$

**Exact Confinement & Shunt-Unit Distinction (Mandatory Hypothesis Separation):**
- **Instantaneous Target Confinement:** `Arche.Core.ol1Step_abs_lt_one` proves $|F_i(z)| < 1$ strictly whenever $g_L > 0$, $d_i^0 \ge 0$ (absorbed into effective leak conductance $g_L' = g_L + g\,d_i^0$ in `Arche.Core.ol1Target`), and $\tau \ge 0$.
- **Relaxed Multi-Tick Trajectory Confinement:** $|z_i(t)| \le 1$ for all $t \ge 0$ requires the explicit additional hypotheses $r_i \in (0, 1]$ (convex combination) and $|z_i(0)| \le 1$.
- **Unit Discipline:** Lowercase $d_i^0$ always denotes the dimensionless $g$-normalized shunt ($c = g_L/g + d_i^0$); uppercase $D_i^0 := g\,d_i^0$ denotes physical conductance units (noting that Lean's `CausalEmergenceAndReadout.lean` names the dimensionless ratio `Dsleep := 1/4` inside `gL + g * Dsleep`).

### 1.2 Phase Diagrams, Deadzone Tails, Sleep Windows, and Quorum Trees
| Quantity | Exact Formula / Relation | Scope / Hypotheses | Primary Lean 4 Anchor |
| :--- | :--- | :--- | :--- |
| Effective dimensionless load | $c := g_L / g + d^0 = (g_L + D^0) / g$ | $g_L > 0, g > 0, d^0 \ge 0$ | `Arche.Phase.CTS01_05_PhaseAndQuorum.cCurve` |
| Smooth saddle-node rim | $c^*(m_s, 0) = m_s / 4$ ($d_{\text{crit}}^0 = 6/11$, $D_{\text{crit}}^0 = 3/16$ at $m_s = 8$) | Strictly $\tau = 0$ smooth limit | `Arche.Phase.CTS01_05_PhaseAndQuorum.cts01a_positive_tau_multirate_saddle_node_phase_diagram` |
| Positive-$\tau$ rim shift | $c^*(m_s, \tau) < m_s / 4$, rate-invariant in $r \in (0,1]$ | Every $\tau > 0$ | `Arche.Phase.CTS01_05_PhaseAndQuorum.cts01a_positive_tau_multirate_saddle_node_phase_diagram` |
| Fractional deadzone tail | $z(t+d) = (1 - r)^d z(t) > 0$ for all finite $d$ | $c > c^*$, $0 < r < 1$ (vs. finite-step $0$ at $r = 1$) | `Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts06_fractional_rate_positive_floor_and_finite_time_geometric_tail` |
| Chiral oscillation regimes | Linear $|\lambda| > 1$ crossing at $\tau = 0$ vs. excitable bistability at $\tau > 0$ | Distinguish linear instability from full nonlinear Hopf | `Arche.Phase.CTS01_05_PhaseAndQuorum.cts02_positive_tau_excitable_ring_bistability` |
| Unequal-multiplicity pruning | Single dimensionless shunt $d_{\text{sleep}}^0 = 1/4 \in (1/22, 6/11)$ ($D_{\text{sleep}}^0 = 11/128$) prunes $m=6$, preserves $m=8$ | Strictly unequal multiplicities ($m=6$ vs. $m=8$) | `Arche.Calculus.CausalEmergenceAndReadout.theia_canonicalConstants_cooperativeConsolidation_and_sleepPruning` |
| Equal-multiplicity impossibility | No single uniform shunt separates revisable $m=7$ deep vs. surface | Forces 2-phase orthogonal quadrature sleep | `Arche.Calculus.CausalEmergenceAndReadout.theia_singlePhaseSleep_consolidationPruning_impossibility` |
| Ternary quorum latency | Merge depth $L = \lceil \log_3 K \rceil$, physical synchronous latency $T = 2L - 1$ | Gain-restored ternary tree vs. un-restored cubic decay | `Arche.Phase.CTS10_12_CubicQuotientLatency.cts12_unrestored_cubic_decay_vs_all_depth_2L_minus_1_gain_restored_quorum_tree_margin` |

### 1.3 Four-Level Quotient Hierarchy & Arity-Compensated Prescribed-Macro Lift
Given a surjection $\pi: V_{\text{micro}} \to V_{\text{macro}}$ with uniform fiber size $M = |\pi^{-1}(v)|$:
- **Level 1 (Fiber-Synchronized Equitable Semiconjugacy):** Exact commutation on the diagonal subspace $z_0 \circ \pi$ (`Arche.Calculus.CausalEmergenceAndReadout.theia_equitableQuotient_stepSemiconjugacy`); off-diagonal decoupled fibers remain permanently split (`Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts08b_equitable_quotient_off_diagonal_permanent_split_and_mean_noncommutation`).
- **Level 2 (Shared-Wiring Transverse Contraction):** Off-diagonal fiber differences contract in 1 step (`Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts08a_shared_wiring_off_diagonal_fiber_contraction_and_macro_projection`), yet leader-latch bundles break arbitrary-state quotients (`Arche.Phase.CTS10_12_CubicQuotientLatency.cts11a_shared_wiring_leader_latch_breaks_behavioral_quotient_at_all_rates`).
- **Level 3–4 (Fixed-Gain Wall & Arity-Compensated Tensor Lift of Prescribed Macro $G_0$):** At fixed canonical gain $g = 11/32, g_L = 1/2$, no positive-cone micro-graph achieves an all-state fiber quotient for $M \ge 2$ (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts13a_canonical_fixed_gain_all_state_fiber_quotient_impossibility_vs_noncanonical_escape`). Preserving the unscaled macro-hypergraph $G_0$ across arbitrary nonnegative-cone micro-states ($z_{A0} \ge 0, u_0 \ge 0, s_e \ne -1$) requires **both** rescaled micro-gain $g_{\text{micro}} = g / M^{d_{\max}}$ (fixed $g_L$) **and** micro-edge multiplicity compensation $M^{d_{\max} - k_e} m_e$, fitting the native budget $m \le 8$ if and only if:
  $$M^{d_{\max} - k_e}\, m_e \le 8$$
  (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts13b_arity_compensated_tensor_lift_preserves_unscaled_macro_and_native_budget_iff`).

---

## 2. Pillar II (`THEIA`) — Hardware, Silicon, Biophysics, Algorithms & Governance

| Operator / Relation | Exact Definition | Scope / Qualification | Primary Lean 4 Anchor |
| :--- | :--- | :--- | :--- |
| Kirchhoff divisive node | $V_i = \frac{\sum_e G_e V_e}{G_L + G_i^0 + \sum_e G_e}$ | Exact isomorphism to positive-cone target; `0.0 W` standby strictly requires idealized $G_{\text{off}} = 0$ circuit equations | `Theia.Steering.Part09.r36_passive_kirchhoff_divider_exact_ol1Target_equivalence` |
| Mass-action CRN QSS | $k_{\text{on}} \prod_{j \in e} x_j - (k_L + \sum_e k_{\text{on}} \prod_{j \in e} x_j) x_i = 0$ | Deterministic quasi-steady-state concentration limit (not low-copy stochastic Gillespie kinetics) | `Theia.Steering.Part05.r23_positive_cone_ol1_exact_mass_action_qss_equivalence` |
| Divisive fan closure | Exact algebraic cohort-removal identity for finite divisive fan-in | Exact rational conservation identity under non-negative conductances | `Arche.Calculus.CausalEmergenceAndReadout.theia_divisiveFanClosure_and_exactCohortRemovalIdentity` |
| Sylvester / Jacobi tomography | Principal minor determinant identity recovering hidden conductances | Requires non-degenerate determinant & accessible boundary drives | `Theia.Bridges.Arche.TomographyAndImpedance.ftm03_sylvester_determinant_tomography_and_jacobi_complementary_minor` |
| Forward bisimulation quotient | $s_1 \sim s_2 \implies \mathrm{obs}(s_1) = \mathrm{obs}(s_2) \land \delta(s_1, a) \sim \delta(s_2, a)$ | Rejected immediately by any CEGAR leaking witness | `TheiaSilicon.ProgramCompilerLaws.PC_05_forward_bisimulation_quotient_preserves_observable_trace` |
| Monomial vs. clipped vs. divisive | Three distinct recurrence families in biophysics | Never conflated; finite $\mathbb{Z}/11\mathbb{Z}$ conformer coverage strictly at `point` extent ($N=11$) | `theia-biophysics` reconciliation ledger |

---

## 3. Pillar III (`ATLAS`) — White-Box Neural Algebra, Numerics, Hodge & Sequence Optimization

### 3.1 White-Box Transformer Forensics, RDT Pullbacks & Algebraic Inference
- **SwiGLU Cubic Form & Four-Channel Post-Training Diff:** For $\mathrm{SwiGLU}(x) = W_o (\mathrm{SiLU}(W_g x) \odot (W_u x))$, expanding the linear-plus-quadratic SiLU kernel yields a gauge-invariant symmetric cubic tensor (`AtlasWhitebox.SwiGLU.SwiGLUCubicTensorIdentifiability.swigluCubicForm_gauge_invariant`) and exact 4-channel weight-diff decomposition (`AtlasWhitebox.Editing.PostTrainingSwiGLUDiffDecomposition.swiglu_nonlinear_four_channel_diff`).
- **Resultant Decision Topology (RDT) Pullback:** Given a decision map $D: Y \to \mathcal{A}$ and upstream layer map $f: X \to Y$, the pullback decision partition $(f^* D)(x) := D(f(x))$ satisfies strict functorial composition $(g \circ f)^* D = f^*(g^* D)$ (`AlgebraicInference.Foundations.DecisionNerveCore.pullbackDecision_comp`).
- **Normalized Readout Sharp Flip Radius:** For a pre-normalization fan $\{w_i\}_{i \in S}$ summing to $x = \sum_i w_i$ with signed contrasts $f_i := \langle a_t - a_j, w_i \rangle$ and equal bias, the exact dimensionless componentwise relative fan-perturbation radius $r^\star = \sum_i f_i / \sum_i |f_i| \in (0, 1]$ (for $|\langle a_t - a_j, \delta_i \rangle| \le \varepsilon |f_i|$) is characterized tightly by `AtlasWhitebox.DecisionContracts.NormalizedReadoutFlipRadius.equal_bias_normalized_readout_sharp_flip_iff_any_radius`.
- **Scaling-Safe Norm Enclosures:** For vectors with extreme magnitudes (e.g. $2^{-600}$ or $10^{200}$), scale normalization via exact IEEE-754 `frexp`/`ldexp` avoids underflow/overflow before certifying chart transport (`AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.rounded_chart_transport_margin_certifies_both_real_and_float_host`).

### 3.2 Exact IEEE-754 `binary32` Galois Domains & Verification Kernel
- **Galois Connection for `binary32` DBMs:** $(\alpha, \gamma)$ forms a monotone Galois connection between concrete IEEE-754 `binary32` states and signed-rank Difference Bound Matrices (`ExactNumerics.DBM.Binary32MonotoneAbstractDomain.b32_galoisConnection`), with round-to-nearest-even (RNE) parity-flip transfer proved in `ExactNumerics.DBM.Binary32CompleteMonotoneSynthesis.rneParityFlipTransfer`.
- **Higham Cancellation Bound & Read Ball:** `VerificationKernel.Foundations.Numerics.FloatCancellationFlipLaw.higham_lemma_3_1` and `VerificationKernel.Mechanics.Recovered.NormalizedReadBall.sub_chart`.

### 3.3 Discrete Hodge, Cellular Sheaves, Clearing & Social Choice
- **Cellular-Sheaf Coboundary & Weighted Hodge Decomposition:** For a graph $G=(V,E)$ with edge conductance weights $W$, the coboundary $\delta: C^0 \to C^1$ and adjoint $\delta^*_W$ yield the exact orthogonal Pythagorean decomposition $f = \delta \phi \oplus f_{\text{harm}}$ (`EconomicNetworks.Hodge.ConductanceWeightedCRNHodge.weighted_hodge_pythagorean`).
- **Discrete-Cent Eisenberg–Noe Clearing:** For liability matrix $\Pi$, operating cash $e$, and lattice clearing map $\Phi_{\mathbb{Z}}$, real feasibility is equivalent to Galois lattice feasibility (`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.galois_nary_real_feasible_iff_lattice_feasible`).

### 3.4 Three-Level Doob Martingale RL Attribution & Condorcet DPO Floors
- **Doob Filtration Increments:** Given filtration $\mathcal{F}_0 \subseteq \mathcal{F}_1 \subseteq \dots \subseteq \mathcal{F}_T$ and square-integrable terminal score $X_T$, define $M_t := \mathbb{E}[X_T \mid \mathcal{F}_t]$ and martingale difference $\Delta_t := M_t - M_{t-1}$. Orthogonality gives exact variance additivity:
  $$\mathrm{Var}(X_T) = \mathrm{Var}(M_0) + \sum_{t=1}^T \mathbb{E}[\Delta_t^2]$$
  (`SequenceOptim.Training.CertifiedTraitSelectionDynamics.doob_filtration_martingale_variance_decomposition`), strictly distinguished from the finite-sample algebraic identity and centered probabilistic variance (`probabilistic_centered_variance_pythagorean`).
- **Condorcet RPS Holonomy Floors:** Under cyclic Rock–Paper–Scissors pairwise preferences ($p = 2/3$), any transitive scalar reward model incurs an irreducible lower bound on the **unaveraged unit-weighted 3-edge directed-cycle KL sum** $\sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}(2/3 \,\|\, \sigma(\beta\, d_0(r)(e)))$: $\ge 8/225$ via the two-sided uniform-cycle holonomy gap $2/15$ (`SequenceOptim.Training.KLSoftmaxDuality.rps_uniform_pinsker_floor_exact`) and $\ge 1/18$ ($25/16 = 1.5625\times$ tighter, though strictly below the exact KL infimum $3 D_{\text{KL}}(2/3 \| 1/2) \approx 0.1699$ at $d_0(r)=0$) via the one-sided non-positive coboundary edge gap $1/6$ (`SequenceOptim.Training.KLSoftmaxDuality.rps_directed_cycle_pinsker_floor_one_eighteenth`).

---

## 4. Pillar IV (`PHYSIS`), Pillar V (`RELIC`) & Pillar VI (`GENESIS`)

### 4.1 `PHYSIS` Developmental Physics Contracts & Continuous–Discrete Bridge (`D1–D6`, `physis-dynamics`)
- **Gain-Bounded Leaky Field & Synapse ODEs (`Physis.Developmental.*`):** $x^+ = (1 - \Delta t\,\lambda) x + \Delta t\,F(x,u)$ with strict stability pins $0 < \Delta t < 1$, $\lambda > 0$, $\Delta t\,\lambda \le 1$, constant gain cap $|c| \le 16$, composed linear sensitivity $\le 64$, and exact `Fraction` inductive box invariance $B_{\text{in}} \implies x^+ \in B_{\text{inv}}$.
- **Three-Proposition Naka–Rushton Weber Confinement & `PL1–PL7` Audit (`import physis_dynamics as physis`):** Rational gain normalization $\mathrm{weberNorm}(\varepsilon, \bar{s}, x) := \frac{x}{\varepsilon + \bar{s} + |x|} \in (-1, 1)$ ($\varepsilon > 0, \bar{s} \ge 0$) is audited via three distinct certificates—pointwise confinement, finite-sweep confinement requiring $\ge 2$ samples and explicit scale ratio, and simultaneous signal+background asymptotic scaling—alongside an explicit 7-obligation `PL1–PL7` structural contract audit.
- **Exact Symmetry Commutation:** Group actions $G \in \{S_M, S_A, S_B, S_k, D_4\}$ verified to exact `Fraction(0)` equivariance residual.
- **Exact Nonnegative-Ray One-Step Correspondence & Conditional Trajectory Equivalence (`Physis.Bridge.ContinuousDiscreteCorrespondence`):** On the nonnegative ray $x \ge 0$ at $\tau = 0$ and matched relaxation rate $r = \Delta t \cdot \lambda$ ($0 < \Delta t, \lambda$, $\Delta t \cdot \lambda \le 1$), the unshrunk positive-cone step $\mathrm{posConeWeberStep}(\Delta t, \lambda, \varepsilon, \bar{s}, 0, x)$ agrees identically with `leakyFieldStep` driven by $\lambda \cdot \mathrm{weberNorm}(\varepsilon, \bar{s}, x)$ (specializing to `motiveForce` at $\bar{s} = 0$), with $S_K$ permutation equivariance and multi-timescale octave Euler stability (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_exact_positive_cone_leaky_weber_conjugacy`). Iterated trajectory equivalence holds conditionally under forward-invariance in the nonnegative cone ($x_0 \ge 0$, $0 \le \Delta t \cdot \lambda \le 1$, nonnegative forcing schedule) and does not cover signed coordinates, $\tau > 0$, Gram-cubic orthogonalization, sleep/endocrine gating, or asynchronous scheduling.
- **Dual-Rail Co-Contraction & Scalar Contractive vs. Finite-Horizon Error Bounds:** Cross-shunted dual positive-cone rails $(x^+, x^-) \in [0, \infty)^2$ satisfy $F^+ - F^- = \frac{x^+ - x^-}{\varepsilon + \bar{s} + |x^+ - x^-| + 2 \min(x^+, x^-)}$, matching signed $\mathrm{weberNorm}(\varepsilon, \bar{s}, x^+ - x^-)$ iff $x^+ = x^- \lor \min(x^+, x^-) = 0$ and strictly damping gain under co-contraction (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_dual_rail_signed_weber_cocontraction_identity`). For scalar (1D) $L$-Lipschitz operators, deadzone perturbation error is bounded uniformly for all $t \in \mathbb{N}$ by $(1 - r(1 - L))^t |x_0 - z_0| + \tau / (1 - L)$ when $0 \le L < 1$ (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_contractive_deadzone_all_time_uniform_error_bound`), versus an explicitly **finite-horizon** discrete Grönwall bound $(1 + r(L - 1))^t |x_0 - z_0| + \tau ((1 + r(L - 1))^t - 1)/(L - 1)$ paired with the single-step $O(\Delta t^2)$ Euler half-grain bound when $L > 1$ (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_lipschitz_finite_horizon_gronwall_deadzone_bound`).
- **Five Conditional Obstructions & Peer Namespace Architecture:** Under stated fixed-coordinate representation, single-edge integer-multiplicity, unadjusted-parameter, and scheduling constraints, five theorems formalize sharp gaps between the two substrates: (1) $r = 1, \tau > 0$ deadzone non-invertibility on $(0, \tau]$ vs. strict Euler positivity/injectivity (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_obstruction_deadzone_noninvertible_vs_euler_positivity`), (2) $O(1)$ divergence in the saddle-node gap $c \in (c^*(m_s, \tau), m_s / 4)$ (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_obstruction_saddle_node_gap_infinite_horizon_divergence`), (3) bounded native integer multiplicity $m \in \{0, \dots, M_{\max}\}$ quantization gap against midpoint weight $1/2$ (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_obstruction_native_integer_multiplicity_quantization_gap`), and (4–5) single-rail negative-input/zero-sum collapse, stiff CFL $\Delta t \cdot \lambda \in (1, 2)$ sign flip vs. positive-cone $r \in (0, 1]$, and synchronous vs. sequential Gauss–Seidel $S_2$ symmetry breaking (`Physis.Bridge.ContinuousDiscreteCorrespondence.C1_single_rail_negative_input_obstruction`, `Physis.Bridge.ContinuousDiscreteCorrespondence.C1_obstruction_single_rail_zerosum_and_async_gauss_seidel_asymmetry`). General nonlinear topological conjugacy / nonconjugacy under arbitrary coordinate transformations across the full coupled architectures remains open; `Physis.Developmental.*`, `Physis.Discrete.*`, and `Physis.Bridge.*` are retained as three peer sub-namespaces.

### 4.2 `RELIC` Relational Calculus & Epistemic Tags
- **Three-Axis Having-vs-Reading State:** $(H, R, A) \in \{0, 1\}^3$ (persistent cross-episode topology write, live functional striation, actionability), proved non-collapsible to any binary classification (`Relic.HavingVsReadingModern.three_axis_noncollapsible_to_binary`).
- **Zero-Observed-Harmonic Cutset Precondition (`hobs0`):** On a 3-cycle cutset (`Relic.FederationModern.cycle3_cutset_zero_observed_nonzero_hidden`), pure cutset suppression amplification (`3x`) requires zero observed harmonic projection (`hobs0`); otherwise certified routines withhold the pure-cutset lower bound.
- **Three-Layer Epistemic Tags (Books 1–5):** `[Mathematical Theorem]`, `[Operational Model]`, `[Philosophical or Normative Interpretation]`.

### 4.3 Pillar VI (`GENESIS`, Configurable Working Identifier) — Emergent Matter & Local Observers
- **Microscopic Substrate vs. Local Observer Readout:** Across 1D rings, 2D planes, moving-square frames, multi-body encounter lattices, and guided rail/stream fabrics running local divisive hypergraph rules, localized packets $P(t)$ are tracked via conservative neighbor segmentation and finite sign-word alphabets (such as the 65 6-step words on the isolated trial-19424 recurrent set).
- **Formal Obstruction & Common-World Notation:** Let $\mathcal{W}_1, \mathcal{W}_2$ denote distinct world recipes. Demonstrating phenomenon $\Phi_1$ in $\mathcal{W}_1$ and $\Phi_2$ in $\mathcal{W}_2$ NEVER entails $\Phi_1 \land \Phi_2$ in a common world without an explicit joint witness $\mathcal{W}^* \models (\Phi_1 \land \Phi_2)$. Conservation obstructions prove that no local additive density $Q(z)$ satisfies $Q(z(t+1)) = Q(z(t))$ across stated dissipative/shunting transitions.
