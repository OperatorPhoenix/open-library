# P01 — Phase Diagrams, Quorum Latency, Prescribed-Macro Quotients, and Composed Byzantine Consensus in Saturating Multilinear Hypergraphs

> **Owning Packages:** `arche-dynamics` (`Arche.*`, `github.com/OperatorPhoenix/arche-dynamics`), `theia-dynamics` (`Theia.*`, `import theia_dynamics as theia`, `github.com/OperatorPhoenix/theia`)
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Software and Lean 4 formalizations under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); explanatory prose and this manuscript under `MITNC-1.1`.
> **Provenance:** Research questions, mathematical architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 formalizations and executable verifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

We analyze a local, discrete-time, bounded dynamical law on finite signed multilinear hypergraphs governed by divisive normalization, convex relaxation rates $r_i \in (0, 1]$, and symmetric deadzone soft-thresholding $\tau \ge 0$ (the `ARCHĒ` operator, formalized in `Arche.*`). Because divisive feedback simultaneously enforces amplitude confinement, algebraic gain control, and multilinear coincidence gating, the same compact recurrence reappears across neural microcircuits, biochemical reaction networks, passive resistor fabrics, and distributed fault-tolerant state machines. Yet informal analyses routinely blur sharp regime boundaries: conflating single-step target confinement with multi-tick trajectory invariance, treating the smooth $\tau = 0$ bifurcation point as valid under finite deadzone $\tau > 0$, equating linear eigenvalue crossings with global nonlinear Hopf limit cycles, assuming equitable graph partitions yield exact off-diagonal quotients, or overlooking asynchronous temporal-skew stitching in quorum relays.

We close each of these boundaries with machine-checked Lean 4 theorems (`Arche.*`, `423` primary theorems across `21` modules) paired with exact rational `Fraction` computations. First, we separate instantaneous target confinement (`Arche.Core.ol1Step_abs_lt_one`, $|F_i(z)| < 1$) from relaxed multi-tick trajectory invariance ($|z_i(t)| \le 1$, requiring convex $r_i \in (0, 1]$ and $|z_i(0)| \le 1$), and prove the exact rate-invariant shift of the quadratic self-latch saddle-node rim from the smooth boundary $c^*(m_s, 0) = m_s / 4$ to $c^*(m_s, \tau) < m_s / 4$ for every $\tau > 0$ (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts01a_positive_tau_multirate_saddle_node_phase_diagram`). Second, we establish the sharp dichotomy above the rim between finite-step exact zero extinction at $r = 1$ (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts01b_positive_tau_subcritical_finite_time_zero_extinction`) and strictly positive geometric deadzone tails $z(t+d) = (1-r)^d z(t)$ for every fractional rate $0 < r < 1$ (`Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts06_fractional_rate_positive_floor_and_finite_time_geometric_tail`). Third, we separate linear instability ($|\lambda| > 1$ at $\tau = 0$) from positive-$\tau$ excitable ring bistability (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts02_positive_tau_excitable_ring_bistability`), prove TDMA symmetry obstruction versus 1-tick broken-symmetry convergence (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts04a_tdma_symmetry_obstruction_vs_broken_symmetry_convergence`), and contrast single-shunt unequal-multiplicity sleep pruning ($m = 6$ vs. $m = 8$ at dimensionless shunt $d_{\text{sleep}} = 1/4$, i.e. conductance $D_{\text{sleep}} = g/4 = 11/128$) against the impossibility of equal-multiplicity ($m = 7$) single-phase revisable sleep consolidation. Fourth, we prove the ternary quorum-tree latency law $T = 2L - 1$ for merge depth $L = \lceil \log_3 K \rceil$ (`Arche.Phase.CTS10_12_CubicQuotientLatency.cts12_unrestored_cubic_decay_vs_all_depth_2L_minus_1_gain_restored_quorum_tree_margin`), construct an end-to-end physical positive-cone arity-2 Minsky compiler (`Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts09_end_to_end_physical_positive_cone_arity2_minsky_hypergraph_compiler`) explicitly distinguishing fixed-$N$ finite-capacity automata from uniform-family Turing universality, classify a four-level quotient hierarchy separating canonical fixed-gain fiber impossibility (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts13a_canonical_fixed_gain_all_state_fiber_quotient_impossibility_vs_noncanonical_escape`) from nonnegative-cone arity-compensated prescribed-macro lifts at rescaled micro-gain $g_{\text{micro}} = g / M^{d_{\max}}$ that fit native multiplicity budget $m \le 8$ if and only if $M^{d_{\max} - k_e} m_e \le 8$ (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts13b_arity_compensated_tensor_lift_preserves_unscaled_macro_and_native_budget_iff`), and separate synchronous simultaneous-quorum safety from asynchronous relay temporal-skew forgery while constructing composed arbitrary-$f$ single-epoch native $k \le 3, m \le 8$ Byzantine commit machines (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts14a_synchronous_balanced_tree_simultaneous_quorum_vs_async_relay_temporal_skew_forgery`, `Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts14b_composed_arbitrary_f_native_arity3_mult8_async_bft_relay_commit_machine`).

---

## 1. Scientific Stakes and Problem Statement

Locally coupled nonlinear networks with saturating gain control appear throughout computational neuroscience (divisive cortical normalization), chemical kinetics (Michaelis–Menten and competitive enzyme quasi-steady states), analog VLSI (Kirchhoff conductance dividers), and distributed agreement protocols (thresholded quorum relays). Despite decades of study in each separate discipline, five recurring analytical errors arise whenever researchers carry heuristics across regimes:

1. **Confinement vs. trajectory invariance:** Proving that an update target $F_i(z)$ lies inside $(-1, 1)$ does not guarantee that a relaxed trajectory $z_i(t+1) = (1 - r_i) z_i(t) + r_i F_i(z(t))$ remains inside $[-1, 1]$. Over-relaxation ($r_i > 1$) or out-of-box initialization ($|z_i(0)| > 1$) can break confinement even when the divisive denominator strictly dominates the numerator.
2. **Smooth-limit thresholds applied to thresholded dynamics:** A deadzone soft-threshold $\tau > 0$ (even as small as $\tau = 2^{-20} \approx 9.54 \times 10^{-7}$) fundamentally changes qualitative dynamics. It shifts the saddle-node rim strictly below the smooth $\tau = 0$ threshold $c^*(m_s, 0) = m_s / 4$, turns linear origin instability into an excitable bistable basin surrounded by a deadzone-absorbing origin, and separates instantaneous finite-time extinction ($r = 1$) from non-vanishing exponential tails ($0 < r < 1$).
3. **Graph-equitable partitions mistaken for behavioral quotients:** In coupled cell networks, equitable partitions (balanced colorings) preserve the synchronized diagonal subspace $z = z_0 \circ \pi$. Outside the diagonal, however, multilinear products do not commute with fiber averaging: $\frac{1}{M}\sum_{a} z_{a}^2 \ne (\frac{1}{M}\sum_a z_a)^2$. Treating an equitable quotient as an exact macro-model for arbitrary microstates produces permanent off-diagonal splits and unmodeled leader-latch drift.
4. **Fixed-size Turing claims and unrestored depth attenuation:** A finite-size hypergraph with fixed node count $N$ and strictly positive noise margin has finite effective state capacity; universality belongs only to the uniform extensible family as register capacity grows. Likewise, cascading raw cubic hyperedges without intermediate gain restoration decays exponentially in hop depth, whereas gain-restored ternary trees pay an explicit synchronous physical latency of $T = 2L - 1$ ticks rather than $L$ ticks.
5. **Asynchronous temporal-skew stitching in quorum consensus:** Standard $N \ge 3f + 1$ counting bounds guarantee intersection of simultaneous quorums. When honest voters rotate across asynchronous ticks and un-gated relays hold prior pulses, a Byzantine adversary with $f$ faults can stitch non-simultaneous honest fragments into a forged commit unless epoch gating fixes support.

This paper develops the complete, self-contained mathematical theory of the `ARCHĒ` saturating multilinear hypergraph law, resolving all five failure modes through exact algebraic derivations, worked rational examples, quantitative phase tables, and Lean 4 formal proofs compiled inside `arche-dynamics` (`Arche.*`) and `theia-dynamics` (`Theia.*`).

---

## 2. Governing Equations, Structural Symmetries, and Confinement

### 2.1 The `ARCHĒ` Hypergraph Operator

Let $V = \{0, \dots, N-1\}$ be a finite set of $N$ undifferentiated nodes with real state vector $z \in \mathbb{R}^N$ and external drive $u \in \mathbb{R}^N$. A static signed multilinear hypergraph $G = (\text{incoming})$ assigns to each node $i \in V$ a finite list of incoming hyperedge terms $e = (s_e, m_e, \text{factors}_e)$, where:
- $s_e \in \{-1, 0, +1\}$ is the edge polarity (`Arche.Core.TermSign`: $+1$ excitatory, $-1$ inhibitory, and $0$ pure denominator shunt `TermSign.zero`, which contributes $0$ to $S_i$ and $m_e |p_e(z)|$ to $D_i$; positive-cone subgraphs forbid negative signs $s_e \ne -1$, i.e. $s_e \in \{0, +1\}$),
- $m_e \in \mathbb{N}$ is an integer multiplicity (native hardware budgets restrict to $m_e \le 8$ and arity $k_e = |\text{factors}_e| \le 3$),
- $\text{factors}_e = (j_1, \dots, j_{k_e}) \in V^{k_e}$ is a tuple of presynaptic indices with multilinear monomial evaluation $p_e(z) := \prod_{\ell=1}^{k_e} z_{j_\ell}$.

For each node $i$, define the signed numerator sum and divisive denominator sum (`Arche.Core.OneLawHypergraph`):
$$S_i(z) := \sum_{e \in \text{in}(i)} s_e \, m_e \, p_e(z), \qquad D_i(z) := \sum_{e \in \text{in}(i)} m_e \, |p_e(z)|.$$
Given hyperedge gain $g > 0$, intrinsic leak conductance $g_L > 0$, optional nonnegative dimensionless tonic shunt $d_i^0 \ge 0$ (corresponding to physical shunt conductance $D_i^0 = g \, d_i^0$, so total leak-plus-shunt conductance is $g_L + g \, d_i^0$ and dimensionless load is $c_i := g_L / g + d_i^0$), and deadzone threshold $\tau \ge 0$, define the symmetric soft-threshold shrinkage operator:
$$\mathrm{shrink}_\tau(y) := \begin{cases} y - \tau & \text{if } y > \tau, \\ y + \tau & \text{if } y < -\tau, \\ 0 & \text{if } |y| \le \tau. \end{cases}$$
The pre-shrinkage divisive target $T_i(u, z)$ and instantaneous synchronous target $F_i(u, z)$ are formalized in `Arche.Core.ol1Target` and `Arche.Core.ol1Step` with no separate shunt argument (tonic shunting shifts the effective leak conductance to $g_{L,\text{eff}} = g_L + D_i^0 = g_L + g \, d_i^0$, and appears explicitly in the shunted-latch and sleep modules `Arche.Calculus.CausalEmergenceAndReadout` and `Arche.Phase.*`):
$$T_i(u, z) := \frac{u_i + g \, S_i(z)}{g_L + |u_i| + g \, d_i^0 + g \, D_i(z)}, \qquad F_i(u, z) := \mathrm{shrink}_\tau\bigl(T_i(u, z)\bigr), \qquad (d_i^0 = 0 \text{ in bare } \mathtt{ol1Target}).$$
Under heterogeneous per-node convex relaxation rates $r_i \in (0, 1]$, the discrete-time trajectory evolves by:
$$z_i(t + 1) = (1 - r_i)\, z_i(t) + r_i\, F_i\bigl(u(t), z(t)\bigr).$$
When $r_i = 1$ for all $i$, this reduces to the synchronous single-rate iteration `Arche.Core.ol1Iter`. Canonical rational parameters used across concrete constructions are:
$$g = \frac{11}{32}, \qquad g_L = \frac{1}{2}, \qquad \frac{g_L}{g} = \frac{16}{11}, \qquad \tau = 2^{-20} = \frac{1}{1{,}048{,}576}.$$
Notice the explicit unit convention maintained throughout this paper: lowercase $d_i^0$ denotes a **dimensionless $g$-normalized tonic shunt** (corresponding to the local Lean identifier `Dsleep := 1 / 4` inside `gL + g * Dsleep` in `Arche.Calculus.CausalEmergenceAndReadout`), while uppercase $D_i^0 := g \, d_i^0$ denotes **physical shunt conductance**. Thus a dimensionless sleep shunt $d_{\text{sleep}} = 1/4$ adds physical conductance $D_{\text{sleep}} = g \cdot (1/4) = 11/128$ to the denominator and raises the dimensionless load $c = g_L / g + d_{\text{sleep}}$ from $16/11$ to $16/11 + 1/4 = 75/44$. Keeping conductance units ($D_i^0 = g \, d_i^0$) strictly separated from dimensionless $g$-normalized shunt units ($d_i^0$) prevents factor-of-$g$ ambiguity across all latch and sleep theorems.

### 2.2 Foundational Structural Invariants (`OL1`–`OL3` and Charge Parity)

Four structural theorems anchor the entire dynamical hierarchy:

1. **Instantaneous Target Confinement vs. Relaxed Multi-Tick Invariance.**
   - *Formal Anchor:* `Arche.Core.ol1Step_abs_lt_one` (paired with `Arche.Core.denomSum_nonneg` and `Arche.Core.TermSign.abs_toReal_le_one`).
   - *Proof Structure:* By the triangle inequality, $|u_i + g S_i(z)| \le |u_i| + g \sum_{e \in \text{in}(i)} |s_e| m_e |p_e(z)| = |u_i| + g D_i(z)$. Because $g_L > 0$ and $g d_i^0 \ge 0$, the denominator strictly exceeds the numerator magnitude: $|u_i| + g D_i(z) < g_L + |u_i| + g d_i^0 + g D_i(z)$, yielding $|T_i(u, z)| < 1$. Because $|\mathrm{shrink}_\tau(y)| \le |y|$ for all $\tau \ge 0$, the instantaneous target strictly satisfies $|F_i(u, z)| < 1$ for *every* state $z \in \mathbb{R}^N$.
   - *Explicit Multi-Tick Hypothesis Separation:* Instantaneous confinement $|F_i(z)| < 1$ alone does **not** imply $|z_i(t)| \le 1$ for relaxed dynamics. Multi-tick invariance $|z_i(t)| \le 1$ for all $t \ge 0$ holds by induction under the two explicit additional hypotheses $r_i \in (0, 1]$ (convex combination) and $|z_i(0)| \le 1$:
     $$|z_i(t+1)| \le (1 - r_i)|z_i(t)| + r_i |F_i(z(t))| < (1 - r_i) \cdot 1 + r_i \cdot 1 = 1 \quad (\text{for } r_i > 0).$$
   - *Exact Dark Rest & Zero-Factor Firewall:* If $u_i = 0$ and every incoming hyperedge contains at least one zero factor, then $S_i(z) = 0$ and $F_i(0, z) = 0$ (`Arche.Core.ol1Step_exactDarkRest_of_gatedTerms`, `Arche.Seeds.MasterSeedLaws.msl1_zero_factor_step_firewall`). Moreover, gating any single factor of a conjunctive hyperedge to zero forces both its numerator and denominator contribution to vanish simultaneously (`Arche.Calculus.CausalEmergenceAndReadout.theia_conjunctiveDarkSupport_stepZero`).

2. **Unrestricted Fan-Out Without Sender Backloading (`OL2`).**
   - *Formal Anchors:* `Arche.Core.ol2_unrestrictedFanOut_zeroSenderBackloading`, `Arche.Core.ol2_unrestrictedFanOut_trajectoryInvariance`, `Arche.Core.addBroadcastEdges_incoming_eq`.
   - Adding arbitrarily many outgoing broadcast edges from node $j$ to other nodes does not alter `G.incoming j` and therefore leaves node $j$'s trajectory identically invariant. This separates signal broadcast from physical impedance loading unless reciprocal feedback edges are explicitly wired (`Arche.Calculus.PositiveConeAndPreimage.plinko_reciprocalBackload_loadShedding_gainBoost`).

3. **Graph Automorphism Equivariance (`OL3`) and Charge-Parity Duality.**
   - *Formal Anchors:* `Arche.Core.ol3_graphAutomorphism_stepEquivariance`, `Arche.Foundations.ChargeCalculus.chargeParity_equivariance_iff`, `Arche.Foundations.ChargeCalculus.oneLaw_deadBySymmetry_zeroBirth`.
   - Every graph automorphism $\varphi$ commutes with `ol1Step`. Furthermore, under coordinate sign inversion $z \mapsto -z$, the divisive denominator $D_i(-z) = D_i(z)$ is strictly even, so $F_i(-z) = -F_i(z)$ holds if and only if all incoming hyperedges have odd arity (`chargeParity_equivariance_iff`). Conversely, any flow initialized on an invariant symmetric subspace cannot spontaneously break symmetry into odd coordinates (`Arche.Foundations.ChargeCalculus.equivariantFlow_invariantBirth_oddCoordinates_vanish`).

4. **Positive-Cone All-Time Invariance and Minimum Thermodynamic Work.**
   - *Formal Anchors:* `Arche.Calculus.PositiveConeAndPreimage.plinko_positiveCone_allTime_invariance`, `Arche.Calculus.PositiveConeAndPreimage.plinko_changeOfMind_minimumThermodynamicWork_bound`, `Arche.Foundations.DivisiveLatch.positiveDivFull_unitBox_preserves_nonneg`.
   - When all hyperedge signs satisfy $s_e = +1$ and inputs satisfy $u_i \ge 0$, the nonnegative orthant $[0, 1]^N$ is forward-invariant for all $t \ge 0$. Any state transition shifting a coordinate by $\Delta z$ requires cumulative internal signed flux at least proportional to $|\Delta z|$ (`Arche.Calculus.PositiveConeAndPreimage.coordShift_le_cumulativeInternalWork`).

---

## 3. Phase Diagrams, Deadzone Tails, Excitable Rings, and Sleep Pruning

### 3.1 The Quadratic Self-Latch: Smooth ($\tau = 0$) vs. Positive-$\tau$ Saddle-Node Rim

Consider a single self-sustaining quadratic latch of multiplicity $m_s > 0$ with zero external drive ($u = 0$) and dimensionless load $c = g_L / g + d^0 > 0$. On $z \ge 0$, its fixed-point equation under any relaxation rate $r \in (0, 1]$ is identical to the $r = 1$ fixed-point equation because $(1 - r)z + r F(z) = z \iff F(z) = z$ (`Arche.Seeds.MasterSeedLaws.msl7_convex_relaxation_fixed_point_and_separatrix_invariance`):
$$z = \mathrm{shrink}_\tau\!\left(\frac{m_s z^2}{c + m_s z^2}\right).$$

**Smooth Limit ($\tau = 0$).** For $z > 0$, $z = \frac{m_s z^2}{c + m_s z^2}$ simplifies to the quadratic equation:
$$z^2 - z + \frac{c}{m_s} = 0, \qquad z_{\pm}(c, 0) = \frac{1 \pm \sqrt{1 - 4c / m_s}}{2}.$$
Real positive fixed points exist if and only if the discriminant $\Delta = 1 - 4c / m_s \ge 0$, giving the exact smooth saddle-node threshold:
$$c^*(m_s, 0) = \frac{m_s}{4}, \qquad z_{\text{sn}}(0) = \frac{1}{2}.$$
At the canonical parameters $g = 11/32, g_L = 1/2$ ($g_L / g = 16/11$), the critical dimensionless shunt $d_{\text{crit}}(m_s, 0) = m_s / 4 - 16/11$ yields:
- $m_s = 4$: $c^*(4, 0) = 1$, $d_{\text{crit}}(4, 0) = -5/11 < 0$ (subcritical even at zero shunt — cannot self-sustain alone!).
- $m_s = 6$: $c^*(6, 0) = 3/2$, $d_{\text{crit}}(6, 0) = 1/22 \approx 0.045455$ (barely supercritical at zero shunt, fragile).
- $m_s = 7$: $c^*(7, 0) = 7/4$, $d_{\text{crit}}(7, 0) = 13/44 \approx 0.295455$.
- $m_s = 8$: $c^*(8, 0) = 2$, $d_{\text{crit}}(8, 0) = 6/11 \approx 0.545455$ (the canonical $6/11$ rim, `Arche.Seeds.MasterSeedLaws.msl2_canonical_six_elevenths_rim`).

**Positive Deadzone ($\tau > 0$) Exact Rim Shift (`CTS_01a`).** When $\tau > 0$, any positive fixed point $z > 0$ must satisfy $z + \tau = \frac{m_s z^2}{c + m_s z^2}$, so solving explicitly for $c$ as a function of $z \in (0, 1 - \tau)$ yields:
$$c(z; m_s, \tau) = \frac{m_s z^2 (1 - \tau - z)}{z + \tau}.$$
Differentiating with respect to $z$ gives numerator $-z[2 z^2 + (4\tau - 1) z - 2\tau(1 - \tau)] = 0$, whose discriminant simplifies identically to $(1 - 4\tau)^2 + 16\tau(1 - \tau) = 1 + 8\tau$, setting the exact saddle-node coordinate $z_{\text{sn}}(\tau)$ as:
$$2 z^2 + (4\tau - 1) z - 2\tau(1 - \tau) = 0, \qquad z_{\text{sn}}(\tau) = \frac{1 - 4\tau + \sqrt{1 + 8\tau}}{4} = \frac{1}{2} - 2\tau^2 + O(\tau^3) < \frac{1}{2}.$$
Notice that $z_{\text{sn}}(\tau)$ is **independent of $m_s$ and $r$** (at $\tau = 2^{-20}$, $z_{\text{sn}}(2^{-20}) \approx 0.4999999999981810 < 1/2$), and for every $\tau \in (0, 1)$ we have $c^*(m_s, \tau) = c(z_{\text{sn}}(\tau); m_s, \tau) < m_s / 4 = c^*(m_s, 0)$ strictly, because $\frac{z^2(1 - \tau - z)}{z + \tau} < z(1 - z) \le \frac{1}{4}$. This rate-invariant strict downward shift is formalized in `Arche.Phase.CTS01_05_PhaseAndQuorum.cts01a_positive_tau_multirate_saddle_node_phase_diagram`.

| Multiplicity $m_s$ | Smooth Rim $c^*(m_s, 0)$ | Smooth Shunt $d_{\text{crit}}(0)$ | Saddle Coord $z_{\text{sn}}(2^{-20})$ | Exact Rim $c^*(m_s, 2^{-20})$ | Strict Shift $c^*(0) - c^*(2^{-20})$ | Regime at $d^0 = 0$ ($c = 16/11$) | Regime at $d^0 = 1/4$ ($c = 75/44$) |
|---:|---:|---:|---:|---:|---:|---|---|
| $4$ | $1$ (`1.000000`) | $-5/11$ (`-0.454545`) | `0.50000000` ($< 1/2$) | `0.99999619` | `3.814690e-06` | Subcritical (collapses) | Subcritical (collapses) |
| $6$ | $3/2$ (`1.500000`) | $1/22$ (`0.045455`) | `0.50000000` ($< 1/2$) | `1.49999428` | `5.722035e-06` | Supercritical (fragile) | **Subcritical (pruned)** |
| $7$ | $7/4$ (`1.750000`) | $13/44$ (`0.295455`) | `0.50000000` ($< 1/2$) | `1.74999332` | `6.675707e-06` | Supercritical | Supercritical |
| $8$ | $2$ (`2.000000`) | $6/11$ (`0.545455`) | `0.50000000` ($< 1/2$) | `1.99999237` | `7.629380e-06` | Supercritical | **Supercritical ($z^* \approx 0.6922$)** |

### 3.2 Worked Exact Example: Single-Rate Extinction ($r = 1$) vs. Fractional-Rate Geometric Tail ($0 < r < 1$)

Above the saddle-node rim ($c > c^*(m_s, \tau)$), every trajectory decays toward $0$, yet single-rate and fractional-rate trajectories obey qualitatively distinct laws:
- **Single-rate ($r = 1$, `CTS_01b`):** Formalized in `Arche.Phase.CTS01_05_PhaseAndQuorum.cts01b_positive_tau_subcritical_finite_time_zero_extinction`. Because $F(z) \le \max(0, z - \tau)$ below the rim, $z(t)$ enters the deadzone region $T(z) \le \tau$ in finite time, at which point $z(t+1) = F(z(t)) = 0$ **identically**.
- **Fractional-rate ($0 < r < 1$, `CTS_06`):** Formalized in `Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts06_fractional_rate_positive_floor_and_finite_time_geometric_tail`. Because $F(z) \ge 0$ and $(1 - r) > 0$, any trajectory initialized at $z(0) > 0$ satisfies $z(t) \ge (1 - r)^t z(0) > 0$ for **all** finite $t \in \mathbb{N}$! Once $T(z(t_0)) \le \tau$, $F(z(t)) = 0$ for all $t \ge t_0$, so the trajectory locks onto an exact geometric tail:
  $$z(t_0 + d) = (1 - r)^d \, z(t_0) > 0 \qquad \forall d \in \mathbb{N}.$$

**Concrete Rational Computation ($m_s = 6$, $d^0 = 1/4$, $g = 11/32$, $g_L = 1/2$, $\tau = 2^{-20}$, $z(0) = 1/2$):**

| Tick $t$ | Synchronous $r = 1$ State $z(t)$ | Fractional $r = 1/2$ State $z(t)$ | Deadzone Status (`F(z) = 0`) |
|---:|---:|---:|---|
| $0$ | `5.0000e-01` | `5.0000e-01` | Active ($T > \tau$) |
| $1$ | `4.6808e-01` | `4.8404e-01` | Active |
| $2$ | `4.3542e-01` | `4.6801e-01` | Active |
| $4$ | `3.6058e-01` | `4.3482e-01` | Active |
| $6$ | `2.5760e-01` | `3.9856e-01` | Active |
| $8$ | `1.1206e-01` | `3.5696e-01` | Active |
| $10$ | `6.2661e-03` | `3.0721e-01` | Active |
| $11$ | `1.3724e-04` | `2.7829e-01` | $r=1$ enters deadzone on next step |
| $12$ | **`0` (exact zero!)** | `2.4625e-01` | **$r=1$ extinct; $r=1/2$ active** |
| $16$ | `0` | `9.7157e-02` | $r=1/2$ active |
| $20$ | `0` | `1.2157e-02` | $r=1/2$ active |
| $25$ | `0` | `4.1224e-04` | $r=1/2$ active |
| $30$ | `0` | **`1.2882e-05` ($> 0$, exact $(1/2)^d$ tail)** | **$r=1/2$ inside deadzone yet strictly $> 0$** |

For a hand-checkable single-tick witness at $\tau = 1/16$ and $z(0) = 1/16$, the pre-shrinkage target is:
$$T\!\left(\frac{1}{16}\right) = \frac{\frac{11}{32} \cdot 6 \cdot \frac{1}{256}}{\frac{1}{2} + \frac{11}{32}\left(6 \cdot \frac{1}{256} + \frac{1}{4}\right)} = \frac{11}{811} \approx 0.013564 < \frac{1}{16} = \tau.$$
Thus $F(1/16) = 0$: the $r = 1$ system hits exact $0$ at $t = 1$, while the $r = 1/2$ system obeys $z(t) = 2^{-(t+4)} > 0$ for every finite $t \ge 0$.

### 3.3 Linear Eigenvalue Crossing ($\tau = 0$) vs. Excitable Bistability ($\tau > 0$) and TDMA Symmetry Breaking

In a chiral 3-phase excitatory-inhibitory ring (or 2-node chiral quadrature pair, `Arche.Foundations.DivisiveLatch.chiralQuadrature_normSq_and_fourTick_period`), linearizing around $z = 0$ at $\tau = 0$ yields a complex-conjugate Jacobian eigenvalue pair whose modulus crosses $|\lambda| = 1$ as loop gain increases. Crucially, **this $|\lambda| > 1$ crossing certifies linear instability of the origin at $\tau = 0$, NOT a global nonlinear Hopf bifurcation proof**.

As soon as any deadzone $\tau > 0$ is turned on, the Jacobian around $z = 0$ collapses identically to the zero matrix because every sufficiently small perturbation lies inside the deadzone $|T_i(z)| \le \tau$ and is mapped to $0$ (or contracts at rate $(1 - r_i)$). Consequently, no linear supercritical Hopf bifurcation from the origin exists for $\tau > 0$! Instead, `Arche.Phase.CTS01_05_PhaseAndQuorum.cts02_positive_tau_excitable_ring_bistability` proves that the positive-$\tau$ chiral ring enters an **excitable bistable regime**:
- The origin $z = 0$ is locally asymptotically absorbing (small noise below the excitable threshold dies to $0$);
- Simultaneously, a finite-amplitude rotating oscillatory orbit remains strictly self-sustaining above threshold!

A parallel symmetry wall governs time-division multiple access (TDMA) arbitration (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts04a_tdma_symmetry_obstruction_vs_broken_symmetry_convergence`): by `Arche.Core.ol3_graphAutomorphism_stepEquivariance`, identical clone nodes initialized symmetrically ($z_1(0) = z_2(0)$) remain permanently locked in phase ($z_1(t) = z_2(t)$ for all $t \ge 0$) and can never break symmetry on their own. Introducing an explicit asymmetry breaks the automorphism orbit and achieves 1-tick TDMA convergence.

### 3.4 Sleep Consolidation: Unequal Multiplicity ($m = 6$ vs. $m = 8$) vs. Equal-Multiplicity Impossibility ($m = 7$)

Divisive shunting provides a sharp mechanism for selective memory consolidation—and an equally sharp impossibility boundary:

1. **Unequal-Multiplicity Single-Shunt Pruning (`Arche.Calculus.CausalEmergenceAndReadout.theia_canonicalConstants_cooperativeConsolidation_and_sleepPruning`).**
   - Suppose fragile surface traces are wired with quadratic self-latch multiplicity $m = 6$ while consolidated deep cores carry $m = 8$ (at $g = 11/32, g_L = 1/2, \tau = 2^{-20}$).
   - Applying a single uniform dimensionless sleep shunt $d_{\text{sleep}} = 1/4 \in (1/22, 6/11)$ (physical conductance $D_{\text{sleep}} = g / 4 = 11/128$; written `Dsleep := 1 / 4` inside `gL + g * Dsleep` in Lean) shifts the effective load to $c_{\text{sleep}} = 16/11 + 1/4 = 75/44 \approx 1.7045$:
     * For $m = 6$: $c_{\text{sleep}} = 75/44 > 3/2 = c^*(6, 0)$, so the discriminant is negative and every $m = 6$ latch decays strictly to $0$ (in $12$ steps at $r = 1$ from $z_0 = 1/2$).
     * For $m = 8$: $c_{\text{sleep}} = 75/44 < 2 = c^*(8, 0)$, with exact positive smooth-limit discriminant $\Delta = 1 - \frac{4(75/44)}{8} = 1 - \frac{75}{88} = \frac{13}{88} > 0$, preserving every consolidated core in $[1/2, 1)$ around the smooth ($\tau = 0$) attracting fixed point $z^*(\tau = 0) = \frac{1 + \sqrt{13/88}}{2} \approx 0.692177$ (and shifted slightly to $z^*(\tau = 2^{-20}) \approx 0.692174$ under canonical deadzone $\tau = 2^{-20}$).
2. **Equal-Multiplicity Single-Phase Sleep Impossibility (`Arche.Calculus.CausalEmergenceAndReadout.theia_singlePhaseSleep_consolidationPruning_impossibility`).**
   - Suppose instead that surface traces and deep cores share **equal multiplicity** (e.g., $m_{\text{surf}} = m_{\text{deep}} = 7$) AND deep cores must remain *revisable* during sleep ($g m_{\text{deep}} < 4(g_L + g \, d_{\text{deep}})$).
   - Then over any full surface-pruning horizon $n \ge 1/\tau$, the single-phase uniform shunt mathematically **erases every unrehearsed prior-day deep core** ($z_{\text{prior}} \in [1/2, 1)$ cannot remain $\ge 1/2$).
   - **Resolution (`Arche.Calculus.CausalEmergenceAndReadout.theia_canonicalSleepQuadrature_f4a`):** Separating sleep into **two orthogonal quadrature phases** ($\text{swr\_win} \cdot \text{trn\_down} = 0$) shuts off deep neuromodulatory shunting ($d_{\text{deep}} = 0$) during the global surface-pruning phase ($d_{\text{surf}} > 0$), simultaneously pruning surface noise while protecting unrehearsed equal-multiplicity deep cores.

---

## 4. Quorum Latency ($T = 2L - 1$), Uniform-Family Minsky Compilation, and the Four-Level Quotient Hierarchy

### 4.1 Unrestored Cubic Attenuation vs. Gain-Restored Ternary Quorum Latency ($T = 2L - 1$)

Can a single hypergraph hop implement an arbitrary-fan-in majority quorum? No: `Arche.Phase.CTS01_05_PhaseAndQuorum.cts03a_universal_one_hop_quorum_margin_ceiling` proves a universal ceiling on one-hop quorum margins, and `Arche.Seeds.MasterSeedLaws.msl5_degree_k_polynomial_quorum_obstruction` establishes the degree-$k$ polynomial quorum wall. Furthermore, `Arche.Phase.CTS10_12_CubicQuotientLatency.cts10a_canonical_single_tuple_cubic_quorum_impossibility_vs_dyadic_and_multicopy_feasibility` proves that a single un-replicated cubic tuple at canonical constants cannot sustain a self-contained quorum, whereas distinct-tuple multi-copy wiring within native $m \le 8$ succeeds (`Arche.Phase.CTS10_12_CubicQuotientLatency.cts10b_properly_scoped_distinct_tuple_native_m_le_8_bft_realization`).

When cubically aggregated voters are cascaded directly across $L$ hops without intermediate gain restoration, the signal amplitude erodes hop-by-hop even from a saturated initial state $z_0 = 1$ ($g = 11/32, g_L = 1/2, m = 8$; smooth $\tau = 0$ limit values shown below, with $\tau = 2^{-20}$ shifting hop 7 slightly from `0.501682` to `0.501674`):
$$z_1 = 0.846154 \;\to\; z_2 = 0.769162 \;\to\; z_3 = 0.714509 \;\to\; z_4 = 0.667360 \;\to\; z_5 = 0.620453 \;\to\; z_6 = 0.567789 \;\to\; z_7 = 0.501682 \quad (\tau = 0).$$
Formally, `Arche.Phase.CTS10_12_CubicQuotientLatency.cts12_unrestored_cubic_decay_vs_all_depth_2L_minus_1_gain_restored_quorum_tree_margin` proves two exact quantitative bounds across deadzone range $0 \le \tau \le 1/64$: (i) un-restored cubic cascades decay exponentially at rate $\le (19/20)^d x_0$, whereas (ii) inserting a 1-tick quadratic restoration stage between consecutive ternary merge stages maintains uniform root margin $> 3/5$ for all active leaf inputs $z_0 \ge 2/3$ across arbitrary depth. Using 0-indexed Lean depth $L_0 \in \mathbb{N}$ ($3^{L_0 + 1}$ leaves, latency $2 L_0 + 1$), for $K$ voters organized into a balanced ternary merge tree of 1-indexed logical merge depth $L = L_0 + 1 = \lceil \log_3 K \rceil$:
- There are $L$ ternary merge ticks interleaved with $L - 1$ intermediate gain-restoration ticks,
- Producing the exact synchronous physical latency law:
  $$T_{\text{phys}}(K) = 2 L_0 + 1 = 2L - 1 = 2\lceil \log_3 K \rceil - 1.$$

```
Gain-Restored Ternary Quorum Tree (K = 9 voters -> L = 2 merge stages -> T = 2L - 1 = 3 ticks)

  [v1, v2, v3] --(t=1: ternary merge)--> M1 --(t=2: quad restore)--> R1 --+
  [v4, v5, v6] --(t=1: ternary merge)--> M2 --(t=2: quad restore)--> R2 --+--(t=3: root merge)--> OUT
  [v7, v8, v9] --(t=1: ternary merge)--> M3 --(t=2: quad restore)--> R3 --+
```

| Voter Count $K$ | Logical Merge Depth $L = \lceil \log_3 K \rceil$ | Restoration Stages $L - 1$ | Exact Synchronous Latency $T = 2L - 1$ | Unrestored Cubic Chain at Depth $L$ ($\tau = 0$) |
|---:|---:|---:|---:|---:|
| $3$ | $1$ | $0$ | **$1$ tick** | `0.846154` |
| $9$ | $2$ | $1$ | **$3$ ticks** | `0.769162` |
| $27$ | $3$ | $2$ | **$5$ ticks** | `0.714509` |
| $81$ | $4$ | $3$ | **$7$ ticks** | `0.667360` |
| $243$ | $5$ | $4$ | **$9$ ticks** | `0.620453` |

### 4.2 Uniform-Family Physical Minsky Compiler (`CTS_09`) vs. Fixed-$N$ Capacity Ceiling

`Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts09_end_to_end_physical_positive_cone_arity2_minsky_hypergraph_compiler` constructs an end-to-end compiler translating any $P$-instruction, $D$-capacity bounded-register 2-counter Minsky machine into a physical, positive-cone ($s_e = +1$), exact arity-2 ($k_e = 2$) `ARCHĒ` hypergraph on exactly $N = P + 2(D + 1)$ nodes. Under the explicit fixed-point encoding hypothesis `hfp` (latch fixed point $z_{\text{fp}}$) and capacity bound `hcap`, noiseless synchronous ($r = 1$) execution reproduces the encoded Minsky configuration on $\{0, z_{\text{fp}}\}$ with exact step-by-step equality.

**Mandatory Fixed-$N$ vs. Uniform-Family Scope Boundary:**
- Every *fixed-$N$* hypergraph ($N = P + 2(D + 1)$) has finite register capacity $D$ (a bounded-capacity finite automaton): it cannot store arbitrarily large unbounded integers without exceeding capacity `hcap`. Note also that `cts09` establishes exact noiseless $\{0, z_{\text{fp}}\}$ simulation at $r = 1$, not noisy perturbation resilience.
- **Turing universality** holds strictly for the **uniform extensible family** $\{G(P, D)\}_{D \in \mathbb{N}}$ generated by the compiler as register bound $D$ scales with program execution demand—matching the classical Minsky (1961) and Rule 110 (Cook 2004) notion of uniform construction without claiming infinite memory inside a fixed finite graph.

### 4.3 The Four-Level Quotient Hierarchy and Native Arity Compensation (`CTS_08`, `CTS_11`, `CTS_13`)

A central question for multiscale physics and coarse-grained control is: *When does a surjective micro-to-macro map $\pi : V_{\text{micro}} \to V_{\text{macro}}$ with uniform fiber size $M$ induce an exact macro-dynamics?* The `ARCHĒ` formalization uncovers a strict four-level hierarchy—together with a canonical fixed-gain impossibility wall—showing where classical graph lumpability breaks down and exactly how to repair it:

```
Four-Level Quotient Hierarchy (Micro map π : V_micro -> V_macro, uniform fiber size M)
======================================================================================
Level 1: Equitable wiring (balanced partition)
  + Exact semiconjugacy ON synchronized diagonal z = z_0 ∘ π  [theia_equitableQuotient_stepSemiconjugacy]
  - FAILS off-diagonal: fiber mean does not commute with square/cubic products; permanent split [cts08b]

Level 2: Shared wiring (all micro-nodes in a fiber share identical incoming edges)
  + Contracts transverse off-diagonal fiber differences in 1 step [cts08a]
  - FAILS if a leader latch breaks permutation symmetry across rates [cts11a]

Level 3: Arity-scaled tensor lift (nonnegative cone, canonical fixed-gain wall [cts13a])
  + Exact all-state behavioral quotient on a rescaled macro-hypergraph (requires rescaled micro-gain for M >= 2)

Level 4: Arity-compensated prescribed-macro lift (positive cone, preserves UNALTERED macro G_0)
  + Requires e.sign != neg, u0 >= 0, zA0 >= 0, and rescaled micro-gain g_micro = g / M^(d_max) with fixed g_L
  + Compensates each macro-edge of arity k_e by M^(d_max - k_e) so micro fiber averages match G_0 identically
  + Fits native hardware budget (m <= 8) IFF  M^(d_max - k_e) * m_e <= 8  [cts13b]
```

**Formal Anchors and Worked Example of the $M^{d_{\max} - k_e} m_e \le 8$ Wall:**
- *Level 1 positive & negative walls:* `Arche.Calculus.CausalEmergenceAndReadout.theia_equitableQuotient_stepSemiconjugacy` proves exact step-semiconjugacy on the diagonal $z_0 \circ \pi$, while `Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts08b_equitable_quotient_off_diagonal_permanent_split_and_mean_noncommutation` constructs an explicit off-diagonal microstate where the two fiber coordinates split permanently and fiber-mean projection fails to commute with the macro update.
- *Level 2 positive & negative walls:* `Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts08a_shared_wiring_off_diagonal_fiber_contraction_and_macro_projection` proves transverse fiber contraction under shared wiring, while `Arche.Phase.CTS10_12_CubicQuotientLatency.cts11a_shared_wiring_leader_latch_breaks_behavioral_quotient_at_all_rates` proves that adding an asymmetric leader latch breaks the behavioral quotient at *every* relaxation rate $r \in (0, 1]$. Moreover, `Arche.Phase.CTS01_05_PhaseAndQuorum.cts05b_summary_fingerprint_collision_vs_cegar_separation` and `Arche.Core.CEGAR.cegar_stable_iff_congruence` show how counterexample-guided abstraction refinement (CEGAR) detects and splits leaking partitions that collide under coarse summary fingerprints.
- *Canonical fixed-gain impossibility wall (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts13a_canonical_fixed_gain_all_state_fiber_quotient_impossibility_vs_noncanonical_escape`):* For uniform fiber size $M \ge 2$, holding both micro and macro systems at the **same canonical fixed gain** ($g = 11/32, g_L = 1/2$) makes an exact all-state fiber quotient mathematically impossible, forcing a non-canonical micro-gain rescaling ($g_{\text{micro}} = g / M^{d_{\max}}$ with fixed $g_L$) to escape the obstruction.
- *Level 4 exact native feasibility band (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts13b_arity_compensated_tensor_lift_preserves_unscaled_macro_and_native_budget_iff`):*
  Suppose a prescribed positive-cone macro-hypergraph $G_0$ (`e.sign ≠ neg`) with nonnegative drive ($u_0 \ge 0$) and nonnegative microstates ($\forall i,\; z_{A0}(i) \ge 0$ — required so fiber averaging commutes with $|z|$ in the denominator!) contains edges of mixed arities $k_e \le d_{\max}$ and multiplicities $m_e$, and we lift each macro-node to a micro-fiber of size $M$. Running the lifted micro-system at **rescaled micro-gain $g_{\text{micro}} = g / M^{d_{\max}}$ with fixed leak $g_L$**, expanding an arity-$k_e$ macro-monomial over fiber averages generates $M^{k_e}$ micro-terms. Compensating each arity-$k_e$ edge by $M^{d_{\max} - k_e}$ yields micro-multiplicity $m_e^{\text{micro}} = M^{d_{\max} - k_e} m_e$ so that $g_{\text{micro}} \cdot M^{d_{\max} - k_e} \cdot M^{k_e} = g$ reproduces $G_0$ identically without altering $G_0$'s macro-parameters!
  - *Worked Case 1 (Feasible):* $d_{\max} = 3$, fiber size $M = 2$, macro-edge $(k_e = 2, m_e = 4)$ -> $m_e^{\text{micro}} = 2^{3-2} \cdot 4 = 8 \le 8$ (**native budget satisfied!**).
  - *Worked Case 2 (Infeasible directly):* $d_{\max} = 3$, fiber size $M = 2$, macro-edge $(k_e = 1, m_e = 3)$ -> $m_e^{\text{micro}} = 2^{3-1} \cdot 3 = 12 > 8$ (**violates native $m \le 8$ directly; requires multi-stage decomposition**).
  - *Worked Case 3 (Homogeneous arity):* When all edges share $k_e = d_{\max}$, $M^0 = 1$, so any $m_e \le 8$ lifts directly at arbitrary $M$ without multiplicity inflation (still at $g_{\text{micro}} = g / M^{d_{\max}}$)!

---

## 5. Synchronous Simultaneous Quorums vs. Asynchronous Temporal-Skew BFT (`CTS_07`, `CTS_14a/b`)

In distributed Byzantine consensus over $N$ nodes with at most $f$ Byzantine faults, the `ARCHĒ` hypergraph law exposes three distinct fault regimes:

1. **Single-Graph $3f + 1$ Abstention Dichotomy (`Arche.Phase.CTS06_09_DeadzoneAndMinsky.cts07_single_graph_bft_quorum_convergence_forgery_wall_and_3f1_abstention_dichotomy`).**
   - Under pure-excitatory monotone consensus (`Arche.Core.Async.r37_bft_pure_excitatory_hypergraph_global_state_monotonicity`, `Arche.Core.Async.r37_bft_quorum_all_time_async_one_consensus_under_arbitrary_byzantine_churn`), unanimous honest support converges cleanly despite arbitrary Byzantine churn.
   - However, at the classical threshold $N = 3f + 1$, if $f$ Byzantine nodes abstain alongside even a modest silent honest minority so active support falls below threshold, a single-graph un-latched quorum collapses to $0$ in a single step—and conflicting honest proposals create a split-forgery wall (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts04b_bft_conflicting_honest_async_convergence_and_split_forgery_wall`).

2. **Synchronous Simultaneous Quorum Safety vs. Asynchronous Relay Temporal-Skew Forgery (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts14a_synchronous_balanced_tree_simultaneous_quorum_vs_async_relay_temporal_skew_forgery`).**
   - *Synchronous balanced tree:* Every leaf-to-root path has equal depth $T = 2L - 1$, so the root combines voter pulses sampled from the **exact same synchronous snapshot tick $t_0$**. No two conflicting values can simultaneously hold a quorum in the same snapshot.
   - *Explicit concrete separation witness (`cts14a`):* At 0-indexed depth $L_0 = 1$ (`9` leaves = `6` honest + `3` Byzantine), when at most `2` honest leaves are active per tick (`≤ 2` honest active/tick, rotating across ticks), the synchronous balanced tree rejects the forged proposal identically (`root = 0`), whereas an un-epoch-gated asynchronous relay that holds earlier sub-quorum pulses stitches rotating honest fragments together and reaches forged root output `> 3/5` by tick `5` without any simultaneous quorum ever having existed!

3. **Composed Arbitrary-$f$ Native $k \le 3, m \le 8$ Single-Epoch BFT Commit Machine (`Arche.Phase.CTS13_14_ArityAndAsyncBFT.cts14b_composed_arbitrary_f_native_arity3_mult8_async_bft_relay_commit_machine`).**
   - Fixing the epoch support so honest participation does not rotate across uncommitted sub-epochs closes the temporal-skew attack while remaining strictly inside native hardware bounds ($k_e \le 3, m_e \le 8$) for **arbitrary** fault parameter $f \ge 1$. Under the explicit Lean hypotheses $2f + 1 \le N$, $2f + 1 \le 3^{L_0 + 1}$, and deadzone $0 \le \tau \le 1/64$, the stage-scheduled synchronous ($r = 1$) composition of gain-restored ternary commit trees with monotone latch seals achieves both **liveness** (committed honest value reaches $\ge 2/3 > 3/5$) and **safety** (conflicting proposal `commitC = 0` identically).

---

## 6. Counterexamples, Failure Boundaries, and Honest Scope Limits

Every positive theorem in Sections 2–5 is bounded by an explicit, machine-checked or executable counterexample:

| Claim Domain | Verified Positive Theorem | Sharp Counterexample / Failure Boundary |
|---|---|---|
| Trajectory confinement | $\lvert F_i(z) \rvert < 1$ (`Arche.Core.ol1Step_abs_lt_one`); $\lvert z_i(t) \rvert \le 1$ when $r_i \in (0, 1]$ and $\lvert z_i(0) \rvert \le 1$ | Over-relaxation $r_i > 1$ breaks convexity and exits $[-1, 1]$ in 1 tick despite $\lvert F_i(z) \rvert < 1$ |
| Saddle-node rim | $c^*(m_s, 0) = m_s / 4$ in smooth limit | For every $\tau > 0$, $c^*(m_s, \tau) < m_s / 4$ strictly (`cts01a`); at $m_s = 8, \tau = 2^{-20}$, $c^* \approx 1.99999237$ |
| Subcritical extinction | $r = 1$ hits exact $0$ in finite ticks (`cts01b`: $12$ ticks from $z_0 = 1/2$ at $m=6, d^0=1/4$) | Every fractional rate $0 < r < 1$ stays strictly positive forever via $(1-r)^d$ tail (`cts06`) |
| Ring oscillations | Linear eigenvalue $|\lambda| > 1$ crossing at $\tau = 0$; excitable bistability at $\tau > 0$ (`cts02`) | No linear supercritical Hopf bifurcation from $z = 0$ when $\tau > 0$ (origin Jacobian is identically $0$) |
| Sleep pruning | Single dimensionless shunt $d_{\text{sleep}} = 1/4$ ($D_{\text{sleep}} = 11/128$) separates $m = 6$ vs. $m = 8$ (`theia_canonicalConstants_cooperativeConsolidation_and_sleepPruning`) | Single-phase uniform shunt is **impossible** for equal-multiplicity ($m = 7$) revisable cores (`theia_singlePhaseSleep_consolidationPruning_impossibility`) |
| Turing universality | Uniform extensible positive-cone arity-2 Minsky family on $N = P + 2(D+1)$ nodes (`cts09`, noiseless $r=1$ equality) | Any fixed-$N$ network has finite capacity $D$, NOT unbounded Turing-universal |
| Macro quotients | Positive-cone arity-compensated lift at $g_{\text{micro}} = g/M^{d_{\max}}$ fits native budget iff $M^{d_{\max} - k_e} m_e \le 8$ (`cts13b`) | Canonical fixed gain impossible for $M \ge 2$ (`cts13a`); equitable wiring fails off-diagonal mean (`cts08b`); leader latch breaks shared-wiring quotient (`cts11a`) |
| Asynchronous BFT | Composed arbitrary-$f$ single-epoch fixed-support native $k \le 3, m \le 8$ commit (`cts14b`, $2f+1 \le N$, $2f+1 \le 3^{L_0+1}$, $\tau \le 1/64$) | Un-gated rotating-active async relays (`L_0=1`, `6` Hon + `3` Byz, `≤2` active/tick) forge `> 3/5` at tick `5` (`cts14a`); $3f+1$ abstention collapses un-latched single-graph quorums (`cts07`) |

**Open Research Questions (Explicitly Unclaimed):**
1. Exact analytic parameterization of high-dimensional coupled non-equitable bifurcation manifolds at $\tau > 0$.
2. Tight general un-restored multi-hop $\tau > 0$ DAG margin bounds beyond `cts03a`, `cts03b`, and `cts12`.
3. Optimal multi-stage native $m \le 8$ decomposition when $M^{d_{\max} - k_e} m_e > 8$ outside `cts13b`'s direct band.
4. Multi-epoch rotating-active asynchronous BFT view-change reset and optimal $3f + 1$ King-phase abstention recovery in pure positive-cone hypergraphs.

---

## 7. Prior Art Positioning

This work builds on classical foundations while making distinct, formally verified contributions (complete bibliographic records appear in the self-contained **References** section below and in the library-wide `REFERENCES.md`):
- **Divisive normalization & coupled cell synchrony:** Carandini & Heeger (2012, DOI: `10.1038/nrn3136`) established divisive normalization as a canonical cortical gain-control computation; Kemeny & Snell (1960; 1976 Springer UTM reprint, ISBN: `978-0-387-90192-3`) formalized Markov lumpability; Golubitsky & Stewart (2005, DOI: `10.1142/9789812702067_0002`) developed coupled-cell balanced partitions; Hoel, Albantakis & Tononi (2013, DOI: `10.1073/pnas.1314922110`) and Hoel (2025, `arXiv:2503.13395`) quantified macro-over-micro causal emergence and multi-scale emergence decomposition. *Our contribution:* machine-checked $\tau > 0$ saddle-node shifts (`cts01a`), finite-step vs. $(1-r)^d$ fractional deadzone tail dichotomy (`cts06`), off-diagonal equitable failure (`cts08b`) and leader-latch breakdown (`cts11a`), and the exact native arity-compensation band $M^{d_{\max} - k_e} m_e \le 8$ (`cts13b`).
- **Universality & Byzantine consensus:** Minsky (1961, DOI: `10.2307/1970290`) and Cook (2004, DOI: `10.25088/ComplexSystems.15.1.1`) established two-counter and Rule 110 universality; Lamport, Shostak & Pease (1982, DOI: `10.1145/357172.357176`) and Castro & Liskov (1999, DOI: `10.5555/296806.296824`; 2002, DOI: `10.1145/571637.571640`) established $3f + 1$ Byzantine consensus and PBFT. *Our contribution:* end-to-end positive-cone arity-2 Minsky compilation (`cts09`), exact gain-restored ternary latency $T = 2L - 1$ (`cts12`), synchronous vs. asynchronous temporal-skew forgery separation (`cts14a`), and composed arbitrary-$f$ single-epoch native $k \le 3, m \le 8$ commit machines (`cts14b`).

---

## 8. Reproducibility and Verification Protocols

All results in this paper reproduce offline with zero `torch` dependency under Lean 4 `v4.32.1` and strict Python (`-I -B -O -X utf8` on Python 3.10; `-I -P -B -O -X utf8` on Python 3.11+):

```bash
# 1. Lean 4 kernel verification (0 sorry, standard axioms [propext, Classical.choice, Quot.sound])
# Clone the arche-dynamics repository from github.com/OperatorPhoenix/arche-dynamics
cd arche-dynamics && lake build Arche --wfail

# 2. Clean zero-torch Python package installation and verification (Python 3.10+ safe)
pip install arche-dynamics theia-dynamics
# Or from a local checkout: pip install .  (note: -I ignores PYTHONPATH/cwd, so install first)
python -I -B -O -X utf8 -c "import arche_dynamics as arche, theia_dynamics as theia; print(arche.__version__, theia.__version__)"
python -I -B -O -X utf8 -m unittest discover -s tests
```

The standalone `arche_dynamics` Python library exposes five verified executable modules (`physics`, `quotient`, `phase_and_semiconjugacy`, `enclosures`, `verify`; `30 / 30` unit tests PASS in zero-`torch` environments). All `697` compiled declarations in `arche-dynamics` (`423` primary theorems across `21` modules, strictly separating primary declarations from compiler auxiliaries) are indexed in `public_theorem_index.json` with SHA-256 provenance.

---

## 9. References

1. Matteo Carandini, & David J. Heeger (2012). *Normalization as a canonical neural computation*. Nature Reviews Neuroscience, 13, 51-62 (published online Nov 2011; print issue Jan 2012). `DOI: 10.1038/nrn3136`.
2. Miguel Castro, & Barbara Liskov (1999). *Practical Byzantine Fault Tolerance*. Proceedings of the 3rd USENIX Symposium on Operating Systems Design and Implementation (OSDI '99), pp. 173-186. `DOI: 10.5555/296806.296824`.
3. Miguel Castro, & Barbara Liskov (2002). *Practical Byzantine Fault Tolerance and Proactive Recovery*. ACM Transactions on Computer Systems (TOCS), 20(4), 398-461. `DOI: 10.1145/571637.571640`.
4. Matthew Cook (2004). *Universality in Elementary Cellular Automata*. Complex Systems, 15(1), 1-40. `DOI: 10.25088/ComplexSystems.15.1.1`.
5. Martin Golubitsky, & Ian Stewart (2005). *Synchrony versus Symmetry in Coupled Cells*. In EQUADIFF 2003: Proceedings of the International Conference on Differential Equations, World Scientific, pp. 13-24. `DOI: 10.1142/9789812702067_0002`.
6. Erik P. Hoel, Larissa Albantakis, & Giulio Tononi (2013). *Quantifying causal emergence shows that macro can beat micro*. Proceedings of the National Academy of Sciences (PNAS), 110(49), 19790-19795. `DOI: 10.1073/pnas.1314922110`.
7. Erik Hoel (2025). *Causal Emergence 2.0: Quantifying emergent complexity*. arXiv preprint (DOI: 10.48550/arXiv.2503.13395). `arXiv:2503.13395`.
8. John G. Kemeny, & J. Laurie Snell (1960). *Finite Markov Chains*. D. Van Nostrand (1960); reprinted Springer-Verlag, Undergraduate Texts in Mathematics (1976), Ch. 6 Sec. 6.3. `ISBN: 978-0-387-90192-3 (ISBN-10: 0-387-90192-2)`.
9. Leslie Lamport, Robert Shostak, & Marshall Pease (1982). *The Byzantine Generals Problem*. ACM Transactions on Programming Languages and Systems (TOPLAS), 4(3), 382-401. `DOI: 10.1145/357172.357176`.
10. Marvin L. Minsky (1961). *Recursive Unsolvability of Post's Problem of "Tag" and Other Topics in Theory of Turing Machines*. Annals of Mathematics, Second Series, 74(3), 437-455. `DOI: 10.2307/1970290`.
