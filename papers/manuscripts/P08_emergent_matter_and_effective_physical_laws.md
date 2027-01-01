# P08 — Emergent Localized Matter, Effective Physical Laws, and Formal Conservation Obstructions on Saturating Hypergraph Substrates

> **Pillar:** Pillar VI — `GENESIS`
> **Owning Package:** `genesis` (`Genesis.*`, PyPI `genesis-dynamics`, `import genesis_dynamics as genesis`; Mathlib-only Layer-0 Lean 4 root sharing the canonical `ARCHĒ` equation with `arche-dynamics` and `theia-dynamics`)
> **Repository:** `github.com/OperatorPhoenix/genesis`
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Software and Lean 4 formalizations under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); explanatory prose and this research manuscript under `MITNC-1.1`.
> **Authorship & Verification Provenance:** Phoenix directed the scientific questions, physical contracts, and adversarial falsification standards; formal Lean 4 proofs and executable verification software were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[Classical.choice, Quot.sound, propext]`) and clean-environment rational/interval falsification suites.

---

## Abstract

We investigate which coherent physical phenomena—persistent localized configurations, autonomous propagation and selectable multi-speed drift, internal clocks, direct scattering, effective conservation laws, and observer-accessible predictive quotients—emerge inside a spatially homogeneous, autonomous ($u \equiv 0$), local saturating multilinear hypergraph substrate governed by the canonical `ARCHĒ` law (`P01`: $g = 11/32$, $g_L = 1/2$, $\tau = 2^{-20}$, $s_e \in \{-1, 0, +1\}$, $1 \le m_e \le 8$, arity $k \le 3$, $\deg_{\mathrm{in}} \le 64$) without hard-coding particles, velocities, forces, clocks, or conservation laws into the update rule. Equally, we prove seven families of sharp, machine-checked **formal obstructions** (`OBS-01`–`OBS-07`) locating the exact algebraic, spectral, combinatorial, and information-theoretic boundaries where local conservation laws, additive recoil corrections, passive scattering energy balance, reflection-odd collision charges, instantaneous power predictability, static two-rail nodes, universal emergent metrics, and permutation-symmetric dense graph geometry provably fail.

Across `82` compiled standalone Lean 4 modules (`Genesis.*`, `0` excluded modules, `1,025` primary theorems, `0 sorry`, standard axioms `[Classical.choice, Quot.sound, propext]`) paired with `10` portable Python experiment families, `20` Semantic `C14` v3 certificates, `12` standalone Lean-companion check suites, an offline interactive physics laboratory, and `521` scoped encounter-study boundaries (`genesis-dynamics`) and clearly tagged full-laboratory / campaign measurements, we establish: (i) an immobile 10-term stationary clock baseline (`Genesis.SquareLaws`) cleanly separated from the 52-term 2D $D_4 \times C_4$ cubic `ROLLER` rule (`W04`, `Genesis.MovingSquareLaws.coexistence`) where standing and traveling 4-tick wound clocks coexist on one fixed wiring; (ii) a four-species chiral traveling cell (`W03`) with exact $J^2 + I = 0$ backward cancellation, irrational equilibrium amplitude $A_* \in \mathbb{Q}(\sqrt{89{,}060{,}141{,}957{,}241})$, sharp $N \ge 3$ ring threshold, and $O(\tau)$ vacuum stabilization below $A_- \approx 2.119 \times 10^{-7}$; (iii) a four-layer formalization of the Trial 19424 1D signed cubic ring (`W05`, `Genesis.DriftLaws`), separating finite 136-mask sign dynamics (`checked`, `quotient`), the nonlinear isolated two-site real-amplitude bridge (`trapped`, `uniform_readout`), prepared 5-tick flank selection (`+54 / -342 / 0`, `swap_drift`), and exact 65-word 6-step blind displacement closure (`six_predict` vs. `five_fail`, `0/6,130` errors across `6` isolated traces), together with `48/48` crossed single-encounter dual-copy agreement and `W06` E14 direct scattering vs. `0/84` exterior steering; (iv) exact nonlinear wave-norm, energy, and signed-momentum conservation with energy continuity, momentum balance, and centroid advance on the 12-rail `Carry12` positive pedestal (`W08`, `E = 41/20000`, `P = 9/20000`, `v = 9/41`), alongside virial, dressed-turn, local-moment, stream, wing-escape, and profile-chart return/coasting laws; and (v) distinct-world witnesses for active-vacuum Yukawa attraction (`W02`), 16-tick negative-turn gap modes (`W10`), 1D/2D sign-fabric traveling defects (`W11`), and coordinate-free relational graph transport (`W14`).

Throughout, we enforce **Axis-10 Common-World Compatibility Discipline** and explicit **Verification-Tier & Prepared-vs.-Emergent Accounting**: every claim is tagged to its exact world recipe (`W01`–`W15`) and verification tier (`[Lean 4]`, `[Standalone genesis-dynamics pkg]`, or `[Full Research Lab / Campaign Archive]`), and mechanisms demonstrated in separate recipes are never conflated into an unwitnessed common universe.

---

## 1. Scientific Stakes & Methodological Discipline

Discrete dynamical systems, cellular automata, and coupled lattice models have long been studied for their ability to generate particle-like solitons, gliders, breathers, and effective macroscopic transport from simple local rules. Yet informal accounts of "emergent physics" routinely suffer from three methodological failures:

1. **Conflating visual regularity with conservation:** A localized packet that travels cleanly for a few hundred ticks is often described as carrying conserved energy or momentum, even when small off-background interactions generate secular drift or algebraically obstruct every local conserved density.
2. **Blurring observational grains and supplied preparation:** Observers who inspect only coarse site occupancy or local squared amplitude frequently miss hidden internal phases that govern future collisions; equally, analyses that fail to distinguish supplied wiring, tuned pedestals, and prepared seeds from genuinely emergent dynamics risk overstating spontaneous self-organization.
3. **Cross-world synthesis without a joint witness:** Demonstrating attraction in one wiring, exact conservation in a second wiring, and selectable multi-speed propagation in a third wiring does *not* prove that a single homogeneous rule supports all three simultaneously.

`GENESIS` (Pillar VI) addresses all three failure modes inside one transparent mathematical framework:

- **Zero hidden controllers:** After initial state preparation at $t = 0$, every autonomous world executes strictly $u(t) \equiv 0$ under identical spatially homogeneous local hyperedges.
- **Exact rational and interval verification:** Every quantitative claim is cross-checked in exact `Fraction` arithmetic (or verified outward rational intervals) against floating-point replay, paired with explicit falsifying controls (channel deletions, pedestal shifts, parameter perturbations, and mirror/phase inversions).
- **Machine-checked formal obstructions:** Whenever an expected physical law breaks—off-background local conservation, additive recoil across changing background gains, nonnegative outgoing radiation balance in passive scattering, reflection-odd additive collision charges, instantaneous power-and-field predictability, finite-norm static nodes, or permutation-symmetric dense wiring—we prove the exact mathematical obstruction in Lean 4 (`0 sorry`, standard axioms `[Classical.choice, Quot.sound, propext]`).
- **Strict world-recipe indexing (`W01`–`W15`) & verification-tier transparency:** Every claim distinguishes `[Lean 4]` compiled proofs, `[Standalone genesis-dynamics pkg]` reproducible Python computations, and `[Full Research Lab / Campaign Archive]` extended measurements (Section 7).

---

## 2. Formal Substrate Definition & Core Invariants

### 2.1 The Local Saturating Hypergraph Law (`OL1–OL2`, Companion Paper `P01`)

As established in companion manuscript **`P01`** (`arche-dynamics`, `Arche.*`), every autonomous world in `GENESIS` executes the canonical discrete-time saturating multilinear hypergraph law:

**Definition 2.1 (`Genesis.Core.Substrate`).** A finite static integer hypergraph $G = (N, \mathrm{in})$ assigns to each coordinate $i \in \mathrm{Fin}\,N$ a finite list of incoming hyperedge terms $e = (s_e, m_e, \mathrm{fac}(e))$ with sign $s_e \in \{-1, 0, +1\}$, integer multiplicity $m_e \in \{1, \dots, 8\}$, and factor tuple $\mathrm{fac}(e)$ of arity $1 \le |\mathrm{fac}(e)| \le 3$. Under the native `OL2` hardware/locality budget, every receiver satisfies total incoming degree $\deg_{\mathrm{in}}(i) \le 64$ and coalesced multiplicity $\sum_{\mathrm{sort}(\mathrm{fac}(e)) = \kappa} m_e \le 8$ per canonical sorted factor multiset $\kappa$.

Given state $z \in \mathbb{R}^N$, external drive $u \in \mathbb{R}^N$, hyperedge gain $g > 0$, leak conductance $g_L > 0$, and quiet-zone threshold $\tau \ge 0$, define the signed drive sum, absolute denominator load, divisive pre-threshold target, and synchronous update operator:
$$S_i(z) := \sum_{e \in \mathrm{in}(i)} s_e \, m_e \prod_{j \in \mathrm{fac}(e)} z_j, \qquad D_i(z) := \sum_{e \in \mathrm{in}(i)} m_e \left|\prod_{j \in \mathrm{fac}(e)} z_j\right|,$$
$$F_i(z, u) := \frac{u_i + g \, S_i(z)}{g_L + |u_i| + g \, D_i(z)}, \qquad \Phi_i(z, u) := \mathrm{shrink}_\tau\bigl(F_i(z, u)\bigr),$$
where $\mathrm{shrink}_\tau(y) := y - \tau$ if $y > \tau$, $y + \tau$ if $y < -\tau$, and $0$ if $|y| \le \tau$.

Canonical rational constants throughout `GENESIS` fix:
$$g = \frac{11}{32}, \qquad g_L = \frac{1}{2}, \qquad a := \frac{g_L}{g} = \frac{16}{11}, \qquad \tau = 2^{-20} = \frac{1}{1{,}048{,}576}.$$
Throughout this paper, $a$ denotes exclusively the leak-to-gain ratio $g_L / g = 16/11$ (distinct from equilibrium packet amplitudes such as $a_*$ in `W04` or $A_*$ in `W03`). Autonomous worlds set $u(t) \equiv 0$ for all $t \ge 0$ and iterate $z(t+1) = \Phi(z(t), 0)$ synchronously (or with convex relaxation $z_i(t+1) = (1 - r_i) z_i(t) + r_i \Phi_i(z(t), 0)$ for $r_i \in (0, 1]$). Pure-denominator shunts ($s_e = 0$) contribute strictly to $D_i(z)$ without adding signed numerator drive to $S_i(z)$.

### 2.2 Instantaneous Target Confinement, Relaxed Multi-Tick Confinement, and Exact Dark Rest

**Theorem 2.2 (Instantaneous Confinement vs. Multi-Tick Relaxed Confinement & Exact Dark Rest) `[Lean 4]`.**
- **Lean 4 Anchors:** `Genesis.Core.Substrate.signedSum_abs_le_denomSum`, `Genesis.Core.Substrate.denomSum_nonneg`, `Genesis.Core.Substrate.ol1Step_abs_lt_one`, `Arche.Core.ol1Step_abs_lt_one`, `Genesis.Core.Substrate.ol1Step_exactDarkRest_of_gatedTerms`.
1. **Instantaneous target confinement:** Because $|s_e| \le 1$ implies $|S_i(z)| \le D_i(z)$ (`signedSum_abs_le_denomSum`) and $D_i(z) \ge 0$ (`denomSum_nonneg`), strictly positive leak $g_L > 0$ forces $|F_i(z, u)| < 1$ and hence $|\Phi_i(z, u)| < 1$ unconditionally for *every* finite state $z \in \mathbb{R}^N$ and external drive $u \in \mathbb{R}^N$ (`ol1Step_abs_lt_one`).
2. **Relaxed multi-tick trajectory confinement:** For a relaxed update $z_i(t+1) = (1 - r_i) z_i(t) + r_i \Phi_i(z(t), u(t))$, multi-tick confinement $|z_i(t)| \le 1$ for all $t \ge 0$ does *not* follow from `ol1Step_abs_lt_one` alone; it holds by induction strictly under the explicit additional hypotheses that relaxation is a convex combination ($r_i \in (0, 1]$) and the initial state is bounded ($|z_i(0)| \le 1$). Over-relaxation ($r_i > 1$) exits $[-1, 1]$ in one step despite $|\Phi_i| < 1$.
3. **Exact dark rest (`ol1Step_exactDarkRest_of_gatedTerms`):** If $u_i = 0$ and every active ($s_e \ne 0$) term in $\mathrm{in}(i)$ contains at least one zero factor $z_j = 0$, then $S_i(z) = 0$ and $\Phi_i(z, 0) = 0$ identically, regardless of how many pure-denominator shunts ($s_e = 0$) are active.

Exact dark rest is the engine behind compactly supported localized structures in `GENESIS`: cubic ($k = 3$) and quadratic ($k = 2$) active terms guarantee that a quiet vacuum outside a compact packet stays *identically zero* without floating-point leakage, unless a linear ($k = 1$) transport or exterior field rail is explicitly present.

---

## 3. Emergent Localized Structures & Autonomous Clocks (`W01`, `W04`, `W10`, `W12`)

### 3.1 Immobile Baseline (`SquareLaws`) vs. Standing & Traveling Wound Clocks on One Rule (`W04_RollingSquare`)

Two distinct 2D $D_4 \times C_4$ constructions must be kept strictly separate: an **immobile 10-term stationary clock baseline** (`Genesis.SquareLaws`) and the **52-term `ROLLER` moving-clock rule** (`Genesis.MovingSquareLaws`):

**Theorem 3.1A — Immobile 10-Term Stationary Clock Baseline (`Genesis.SquareLaws`) `[Lean 4]`.**
- **Lean 4 Anchors:** `Genesis.SquareLaws.gated_silence_forever`, `Genesis.SquareLaws.no_recruitment`, `Genesis.SquareLaws.no_drift_of_symmetry`, `Genesis.SquareLaws.four_step_sign_cycle`.
- On a 2D periodic lattice with a 10-term signed rule containing a linear memory copy, every receiver requires an already-nonzero local coordinate to activate (`no_recruitment`: no zero site can ever be recruited into nonzero support). Initializing a symmetric $2 \times 2$ wound core surrounded by zeros guarantees `gated_silence_forever` (all exterior sites stay identically $0$ for all $t \ge 0$), `no_drift_of_symmetry` (centroid pinned to zero drift), and an exact 4-tick internal sign cycle (`four_step_sign_cycle`). Because `no_recruitment` forbids entering any zero site, this 10-term baseline is **provably immobile** and cannot host traveling packets.

**Theorem 3.1B — Standing & Traveling 4-Tick Wound Clocks on One Fixed 52-Term Rule (`ROLLER`, `W04`) `[Lean 4]` + `[Standalone genesis-dynamics pkg]`.**
- **Lean 4 Anchors:** `Genesis.MovingSquareLaws.amplitudes_exist`, `Genesis.MovingSquareLaws.coexistence`, `Genesis.MovingSquareLaws.buffered_orbit`, `Genesis.MovingSquareLaws.period_four`, `Genesis.MovingSquareLaws.certified`.

To enable motion without losing the stationary clock, `ROLLER` replaces the 10-term rule with a single fixed homogeneous 2-channel signed cubic wiring (`52` incoming cubic terms per receiver, $m = 8$, $\tau = 2^{-20}$) with spatial symmetry $D_4$ and internal $C_4$ symmetry $J(x, y) := (-y, x)$. Its self-consistent equilibrium amplitude $a_* \in (0, 1)$ solves
$$a_* = \frac{16 a_*^3}{\frac{16}{11} + 16 a_*^3} - 2^{-20} \qquad \Longrightarrow \qquad a_* \approx 0.88354651.$$
Reading the $2 \times 2$ active core clockwise from the top-left corner on any periodic grid of side $n \ge 7$:

1. **Standing 4-tick wound clock:** Initializing the $2 \times 2$ core to
   $$S := a_*\,\bigl[(1, 0),\; (0, 1),\; (-1, 0),\; (0, -1)\bigr]$$
   evolves in place as $S \mapsto J S \mapsto -S \mapsto -J S \mapsto S$ with exact zero exterior and zero drift (`coexistence`, Rest branch).
2. **Traveling 4-tick wound clocks on the identical wiring:** Initializing the $2 \times 2$ core to the asymmetric wound template
   $$M_{\mathrm{East}} := a_*\,\bigl[(1, 1),\; (-1, 0),\; (-1, 0),\; (1, -1)\bigr]$$
   explicitly recruits the adjacent zero site (`init n true a_* 0 2 = 0` evolves in one tick to `(0, -a_*)`), advancing rigidly as $M_{\mathrm{East}} \mapsto T_{\mathrm{East}}(J M_{\mathrm{East}})$ at unit speed $|\Delta x| = 1$ site/tick while rotating its internal phase by $90^\circ$ every tick (`coexistence` formalizes Rest + East on $n \ge 7$; West, North, South, and opposite chiral winding follow immediately by $D_4$ spatial and internal symmetry, verified to `0.0` error across all four cardinal headings in `genesis-dynamics`).

```text
  W04_RollingSquare (ONE fixed 52-term D4 x C4 cubic wiring ROLLER, n >= 7):
  +-----------------------------------+-----------------------------------+
  | Standing Clock (Rest)             | Traveling Clock (East, |v| = 1)   |
  | t=0: (1,0)  (0,1)   [2x2 core]    | t=0: (1,1)  (-1,0)                |
  |      (0,-1) (-1,0)                |      (1,-1) (-1,0)                |
  | t=1: J*S (0 drift, exact period 4)| t=1: T_East(J*M) (+1 site/tick)   |
  | Exterior: exact 0 forever         | Recruits leading zero site (0,-a*)|
  | (10-term SquareLaws is separate & | Falsifying control: delete 1 ch   |
  |  immobile via no_recruitment)     |   -> exact extinction by tick 12  |
  +-----------------------------------+-----------------------------------+
```

**Perturbation Basins, Buffered Relay & Interaction Separation:**
- **Direct 2-channel falsifying controls `[Standalone genesis-dynamics pkg]` / `[Full Research Lab]`:** Deleting either initial channel on the East seed causes exact extinction within `12` ticks (`run_rolling_square_clock`). Perturbing the direct East seed by $\pm 10^{-7}$ recovers cleanly (`24/24` trials), whereas $\pm 10^{-6}$ breaks the orbit (`0/24`).
- **4-channel buffered relay (`Genesis.MovingSquareLaws.buffered_orbit`) `[Lean 4]` / `[Full Research Lab]`:** Splitting cubic regeneration across an alternating two-bank relay $B' = F(A),\; A' = G(B)$ halves propagation speed to $1$ site per $2$ ticks while expanding empirical perturbation recovery for the **traveling East** orbit to $\pm 0.1$ (`24/24` trials)—whereas the **standing (Still)** buffered orbit fails at $\pm 0.1$ (`0/24` trials, independently confirmed).
- **5-channel exterior shunt & pooling diagnostic (`W04`) `[Full Research Lab]`:** Adding a 5th cubic exterior channel couples two passing travelers at transverse separations $\delta \in \{3, 4\}$ (`0.001` core threshold). Across four-history collision comparisons, `GENESIS` separates pure shared-denominator divisive pooling residuals (`-0.41446` at tick 5 in laboratory protocol `E04`) from mixed-monomial interaction terms.
- **Honest scope limits:** All `W04` clocks are prepared orbits; spontaneous nucleation from generic random starts, survival under continuous stochastic driving, and global charge conservation remain open.

### 3.2 Negative-Turn 16-Tick Gap Mode & Persistent Polarization Breathers (`W10`, `W12`, `W01`)

Three additional localized-structure regimes clarify how trapping, polarization retention, and substrate dimensionality interact:

- **16-tick negative-turn gap mode (`W10_Product8_TwoBank23`, `Genesis.GapTrialLaws.compact`, `Genesis.GapTrialLaws.trapped`) `[Lean 4]` + `[Full Research Lab]`:** On the 23-register two-bank line (`8` A-bank + `14` B-bank + `1` field $h$), reversing the B-to-A turn sign creates a localized spectral-gap breathing mode that escapes the static-node impossibility (`OBS-06`) by oscillating with period `16`. In full laboratory runs, it retains `99.956%` of its total power inside radius `8` through tick `208` (`4,096`-tick forecast error `2.34e-12`), `15/30` cold aligned launches self-trap into the gap mode, and blind held-phase exterior port forecasts match `56/56` trajectories to `< 8.89e-15` (nonlinear radius-8 port reconstruction `< 7.83e-15`).
- **21-channel persistent polarization breather & 6-channel analog carrier (`W12_Breather21_E02_Carrier6_T01`, `Genesis.RetentionLaws.affine_ratio`) `[Lean 4]` + `[Standalone genesis-dynamics pkg]`:** On a 21-channel four-cycle breather (`E02`), rapid 4-cycle shape recovery $(A = x + y, b)$ decouples cleanly from a persistent analog polarization ratio $I = (x - y)/(2b - A)$ on the positive active branch (`Genesis.RetentionLaws.affine_ratio`). Separately, a 6-channel symmetric line (`T01`) transports a writable analog polarization difference without steering (detuning destroys retention). By Axis-10 discipline, `E02` does not translate and `T01` does not demonstrate steering; coupling persistent polarization retention to autonomous steered propulsion remains open.
- **Single-species lattice wall (`W01_TrackA_SingleSpecies`) `[Full Research Lab / Campaign Archive]`:** On canonical 1-species lattices, persistent 1D/2D spots and period-2 breathers exist readily, yet `0/854` reflection- or $D_4$-symmetric positive-cone single-species candidates (`3,229` trials) achieve autonomous mobility (`O5` Peierls–Nabarro pinning wall). Multi-species unit cells are required for reflection-symmetric positive-cone mobility.

---

## 4. Chiral Propagation, Selectable Drift & Blind Observer Closure (`W03`, `W05`, `W06`)

### 4.1 Four-Species Chiral Traveling Cell (`W03`) `[Full Research Lab / Campaign Archive]` + `[Standalone genesis-dynamics pkg]`

In the linear-edge regime ($k = 1$), a 4-species chiral unit cell $(x, y, p, q)$ on a 1D periodic ring of length $N$ uses internal $90^\circ$ coupling $J$ obeying $J^2 + I = 0$ to cancel trailing wakes identically: forward paths add constructively while backward reflections interfere to exact zero.

- **Exact irrational equilibrium amplitude:** Balancing the linear divisive gain at canonical $a = 16/11$ and $\tau = 2^{-20}$ yields the exact quadratic-field equilibrium amplitude
  $$A_* = \frac{9{,}437{,}173 + \sqrt{89{,}060{,}141{,}957{,}241}}{23{,}068{,}672} \approx 0.81818065,$$
  advancing at exact unit speed $|v| = 1$ site/tick with internal period `4`.
- **Sharp ring-size threshold (`N >= 3`):** At $N = 2$, left and right neighbors wrap onto the same coordinate, coalescing multiplicities to $m = 16 > 8$ and violating `OL2`; every $N \ge 3$ is natively `OL2`-valid.
- **Constructive $O(\tau)$ deadzone vacuum basin vs. $\tau = 0$ blowup:** At $\tau = 0$, the zero vacuum suffers linear instability (`O2` wall, Section 6.7). Turning on canonical $\tau = 2^{-20}$ opens a finite absorbing basin around $z = 0$ bounded by the exact lower quadratic fixed-point root
  $$A_- \approx 2.119279 \times 10^{-7}$$
  (with single-edge deadzone zeroing below $\approx 1.734 \times 10^{-7}$). Empirical vacuum excitation occurs at $\approx 2.1193 \times 10^{-7}$ for a traveling seed (and $\approx 2.1129 \times 10^{-7}$ on a single coordinate); perturbations exceeding $A_-$ (for instance, $\varepsilon = 1.0 \times 10^{-6}$) blow up directly to the active $\approx 0.818$ traveling branch.

### 4.2 Trial 19424: Four-Layer Formalization of Selectable Drift, Blind Closure & Crossed Agreement (`W05_Trial19424_4ch`)

A central question in `GENESIS` is whether *one fixed 1D rule* can endow a single isolated core with multiple distinct long-range velocities selected purely by transient initial flanks—and precisely how the discrete sign dynamics connect to the full nonlinear real-valued evolution.

**Theorem 4.1 (Four-Layer Structure of `Genesis.DriftLaws`) `[Lean 4]` + `[Standalone genesis-dynamics pkg]`.**
On the bare 4-channel 1D reflection-symmetric signed cubic ring (`Trial 19424`), the formal theory divides cleanly into **four distinct layers** that must never be conflated:

1. **Layer 1 — Finite 136-Mask Integer Sign Quotient (`Genesis.DriftLaws.finite_certificate`, `checked`, `transitions`, `rows`, `quotient`):** Proves exact combinatorial closure of `136` two-site 8-bit sign masks strictly under the finite sign-transition table for **two isolated full sites with zero external inputs**.
2. **Layer 2 — Nonlinear Real-Amplitude Bridge (`Genesis.DriftLaws.trapped`, `uniform_readout`):** Bridges the finite sign table to the actual nonlinear real-valued `ARCHĒ` map strictly under **isolated two-site uniform amplitude $a_{\mathrm{site}} \in [49/100, 1]$**, proving that the divisive gain factor $\mathrm{gain}(16 a_{\mathrm{site}}^3)$ stays trapped inside $[49/100, 1]$ (`trapped`) and that real-valued evolution agrees identically with the discrete sign-table readout (`uniform_readout`).
3. **Layer 3 — Prepared 5-Tick Flank Selection (`Genesis.DriftLaws.swap_counts`, `swap_all`, `swap_amplitude`, `swap_drift`):** Starting from identical stationary rest core (mask `7`) flanked by opposite-ordered initial patterns (`pulse`, `negative`) at initial amplitude $\ge 88/100$ (or unflanked `none`), 5 ticks of nonlinear evolution land inside the Layer-2 trapping interval $[49/100, 1]$ on isolated recurrent masks `161` (mean drift $+3/57 \to +54$ over `1,026` ticks, period `19`) or `149` (mean drift $-19/57 \to -342$ over `1,026` ticks, period `3`), contrasted with `0` drift (period `2`) for `none`—all on the **exact same fixed wiring**:

| Initial Flank Configuration (`W05`, Rest Core Mask `7`) | Post-Tick-5 Isolated Mask | Net Displacement Over `1,026` Ticks (After Tick 5) | Internal Sign-Mask Period | Mean Velocity (Sites / Tick) |
| :--- | :---: | :---: | :---: | :---: |
| `pulse` (forward flank ordering) | `161` | **`+54`** | `19` | `+54 / 1026 = +1/19` |
| `negative` (reversed flank ordering) | `149` | **`-342`** | `3` | `-342 / 1026 = -1/3` |
| `none` (unflanked rest core) | `7` | **`0`** | `2` | `0` |

4. **Layer 4 — Exact 6-Step Blind Displacement Quotient (`Genesis.DriftLaws.word_sizes`, `five_fail`, `six_classes`, `six_predict`) & Conditional Extinction (`extinction_obstruction`):** Suppose a **blind local observer** records *only* single-tick support displacements $\Delta x(t) \in \{-1, 0, +1\}$ (no channel signs or amplitudes):
   - **5-step failure (`five_fail`):** Five consecutive past displacements admit conflicting next-step continuations.
   - **Exact 6-step deterministic closure (`word_sizes`, `six_classes`, `six_predict`):** Six consecutive displacements partition the isolated recurrent family into **`65` deterministic displacement classes** (`64` binary words of class size `2` plus `1` zero word of class size `8`), predicting **isolated next-step displacement only** (not internal sign-mask recovery; breaks immediately at contact).
   - **Exact `0 / 6,130` validation population (`quotients.py` `[Full Research Lab]`, reproduced in `geodesic` `0.1.2`):** Evaluates `6` isolated traces ($n \in \{33, 129\} \times \{\text{"pulse"}, \text{"negative"}, \text{"none"}\}$ over `1,031` ticks): $2 \times 1{,}025$ steps on `"none"` ($t = 6..1030$) plus $4 \times 1{,}020$ steps on `"pulse"`/`"negative"` ($t = 11..1030$) $= \mathbf{6{,}130}$ transitions traversing the 3 catalogued cycles with **`0 / 6,130` errors** (note: `geodesic` `0.1.1` scored the `n = 33` half-population of `3,060` transitions; `0.1.2` reproduces the full `6,130` population).
   - **Conditional extinction obstruction (`extinction_obstruction`):** Proves the abstract conditional implication from verified extinction witnesses; the concrete `20`-pair extinction counts are verified by exact rational interval replay outside Lean.

**Autonomous Write/Read & Crossed `48 / 48` Single-Encounter Dual-Copy Agreement (`Genesis.RecordLaws.phases`, `retained`, `later_read`) `[Lean 4]` + `[Full Research Lab]` (`geodesic` `0.1.2`):**
On the same bare 4-channel 19424 rule (with supplied receiver/reader packets—no measurement operator entering the update rule), **one central encounter** (`mask 38` at site `0` meeting source mask $k \in \{140, 115, 156\}$ at site `+3` on a `2,304`-site ring) emits outgoing fragments that autonomously write **two agreeing copies of one encounter bit** onto supplied stationary receivers at sites `-401` and `+454`. Across the crossed factorial design of **`3` encounter sources $\times$ `4` receiver subsets $\times$ `4` destructive-reader subsets $= 48$ runs**, both receivers record agreeing bits and the opposite half-ring exhibits exact binary64 history-digest invariance through tick `700` (strictly scoped before reader crossover).

### 4.3 General Predictive Closure & Breakdown Under Collisions (`Genesis.PredictionLaws`, `W05`, `W06`)

**Theorem 4.2 (Exact Iff Characterization of Predictive Closure) `[Lean 4]`.**
- **Lean 4 Anchors:** `Genesis.PredictionLaws.common`, `Genesis.PredictionLaws.obstruction`, `Genesis.PredictionLaws.forced_iff`, `Genesis.PredictionLaws.merged`, `Genesis.MergerLaws.same_contact`, `Genesis.MergerLaws.common_readout`, `Genesis.ChainLaws.finite_budget`, `Genesis.ChainLaws.ceiling`.

For an abstract history space $H$, observation readout $o : H \to V$, and probe family $P$, there exists a predictor $\hat{r}(o(h), p)$ matching $\mathrm{read}(h, p)$ across all permitted probes if and only if no two histories $h, k \in H$ satisfy $o(h) = o(k)$ while yielding different outcomes on a mutually permitted probe (`common` / `obstruction`). The induced version space classifies every future outcome cleanly as `Forced`, `Compatible`, or `Inconsistent` (`forced_iff`). If two distinct incoming histories merge to exact state equality (`merged`), then *no* subsequent physical probe can distinguish them.

Trial 19424 (`W05`) and its 7-channel extension (`W06_Trial19424_E14_7ch`) realize every regime of Theorem 4.2 concretely:

- **Hidden phase divergence at contact (`W05`) `[Standalone genesis-dynamics pkg]`:** Masks `17` and `238` both have zero 6-step displacement while isolated (indistinguishable to the 6-step displacement observer), yet upon encountering a partner they diverge drastically: mask `17` emits a rightward traveler (mask `78`) persisting through `+230` ticks, whereas mask `238` goes extinct at tick `+11`.
- **Precision threshold on partner `133` (`W05`) `[Full Research Lab]`:** Four initial states identical to `9` decimal places diverge by `1.2476e-8` at tick `+28`, proving `9`-decimal readout fails a `1e-9` prediction tolerance whereas `11`–`14` decimal places pass.
- **Exact tick-3 history erasure (`W05` & `W06`, `Genesis.MergerLaws.same_contact`, `common_readout`) `[Lean 4]` + `[Standalone genesis-dynamics pkg]`:** Under equal-amplitude `7/8` mergers, distinct incoming pairs `(3, 175)` and `(89, 108)` reach exact rational state equality at tick `3`—a concrete realization of `Genesis.PredictionLaws.merged` that holds identically in **both** bare 4-channel `W05` and 7-channel `W06` prior to exterior field return.
- **Direct gear-changing scattering vs. `0/84` exterior steering (`W06_Trial19424_E14_7ch`) `[Full Research Lab]`:** Extending Trial 19424 to 7 channels adds an exterior scalar field, relay, and radius-8 shunt that **coexist** with selectable `+18 / -114 / 0` drift on one fixed ring. Direct unequal-amplitude scattering (mask `89` at equilibrium meeting mask `108` at amplitude `0.56`) cleanly produces unit-speed outgoing masks `27` and `177` persisting through tick `208` (`45/45` sampled amplitudes in `[0.505, 0.725]`). Yet **exterior-only field steering fails across all `84` controlled exposure trials** (`34` unchanged drift, `50` lost core; `42` unresolved paths die in `6`–`31` ticks).

---

## 5. Exact Nonlinear Conservation on a Positive Pedestal & Transport Architecture (`W08`, `W09`, `W11`, `W13`, `W14`)

### 5.1 Carry12: Exact Wave Norm, Energy, Signed Momentum, and Centroid Velocity (`W08_Carry12`)

Can the nonlinear divisive `ARCHĒ` map conserve energy and signed momentum *exactly* (not merely approximately) over arbitrary times? On a prepared positive pedestal, the answer is yes—with exact rational precision.

**Theorem 5.1 (`Carry12` Exact Pedestal Intertwining, Energy Continuity & Centroid Laws) `[Lean 4]` + `[Standalone genesis-dynamics pkg]`.**
- **Lean 4 Anchors:** `Genesis.CarryLaws.fixed`, `Genesis.CarryLaws.old_fails`, `Genesis.CarryLaws.intertwine`, `Genesis.CarryLaws.conserved`, `Genesis.CarryLaws.forever`, `Genesis.CarryLaws.centered_energy`, `Genesis.CurrentLaws.balance`, `Genesis.CurrentLaws.current`, `Genesis.CurrentLaws.invariant`, `Genesis.CurrentLaws.advance`, `Genesis.CurrentLaws.centroid`, `Genesis.CurrentLaws.energy_pos`, `Genesis.CurrentLaws.split_energy`, `Genesis.VirialLaws.momentum_balance`.

Consider the 12-rail periodic line (`Carry12`), where each site $j$ carries duplicated positive-cone rail pairs written in sum/difference coordinates as $u_j \pm r_j$, $u_j \pm x_j$, and $u_j \pm y_j$. On the positive active branch, all rails at site $j$ share the common divisive denominator
$$D_j = \frac{16}{11} + 18 u_j + 4 r_j + 8 (u_{j-1} + u_{j+1}).$$
Setting the uniform background pedestal to the exact rational values
$$U := \frac{10 - \frac{16}{11} - 10\tau}{36} = \frac{94/11 - 10 \cdot 2^{-20}}{36}, \qquad R := \frac{U}{2} + \frac{5\tau}{2}$$
pins $D_j = 10$ identically at every site (`Genesis.CarryLaws.fixed`). By contrast, the naive $\tau = 0$ approximation $u_{\mathrm{old}} = (10 - 16/11)/34$ fails (`Genesis.CarryLaws.old_fails`: $D > 10$, breaking exact conservation immediately), while zero-centered states obey the dissipation bound `Genesis.CarryLaws.centered_energy`.

Whenever the initial wave satisfies total norm bound $N := \sum_j (x_j^2 + y_j^2) \le 1/100$, all 12 rails remain strictly on the positive active branch for all $t \in \mathbb{N}$ and the full nonlinear divisive update intertwines *exactly* (`intertwine`, `forever`) with the orthogonal two-rail linear transport
$$x'_j = \frac{3 x_{j-1} - 4 y_{j+1}}{5}, \qquad y'_j = \frac{4 x_{j-1} + 3 y_{j+1}}{5}.$$
Writing $z_j = (x_j, y_j) \in \mathbb{R}^2$, discrete velocity $V_j := z'_j - \frac{3}{5}\frac{z_{j-1}+z_{j+1}}{2}$, and centered spatial difference $W_j := \frac{3}{5}\frac{z_{j+1}-z_{j-1}}{2}$, define the local energy density and local signed momentum density:
$$\mathcal{E}_j := \frac{1}{2}\!\left(|V_j|^2 + |W_j|^2 + \frac{16}{25}|z_j|^2\right), \qquad \mathcal{P}_j := - V_j \cdot W_j.$$
Then for all $t \ge 0$:
1. **Exact global conservation & energy positivity:** Wave norm $N = \sum_j |z_j|^2$ (`CarryLaws.conserved`), total energy $E = \sum_j \mathcal{E}_j$, and total signed momentum $P = \sum_j \mathcal{P}_j$ (`CurrentLaws.invariant`) are exactly invariant, with $E \ge 0$ (`CurrentLaws.energy_pos`) and strict $E > 0$ on every nonzero split wave (`CurrentLaws.split_energy`).
2. **Exact local energy continuity, momentum balance & centroid advance:** Local energy density obeys exact discrete continuity (`CurrentLaws.balance`, `CurrentLaws.current`; note that local momentum balance is proved separately via `VirialLaws.momentum_balance`, since pointwise energy-flux differences $h_x - h_y$ do not equal $-V_j \cdot W_j$). Away from the periodic cut on an occupied-link chart, the energy first moment $M(t) := \sum_j j\,\mathcal{E}_j(t)$ advances by $M(t + 1) - M(t) = P$ (`CurrentLaws.advance`), and the normalized energy centroid advances by $M(t+1)/E - M(t)/E = P/E$ with exact speed ceiling $|P/E| \le 3/5$ (`CurrentLaws.centroid`).

**Worked Exact Rational Calculation (Single Impulse $x_0 = 1/20$, All Other $x_j, y_j = 0$) `[Standalone genesis-dynamics pkg]`:**
- Total wave norm: $N = (1/20)^2 = 1/400 \le 1/100$ (strictly inside the pedestal validity ball).
- One-tick evolved wave: $x'_1 = \frac{3}{5}\cdot\frac{1}{20} = \frac{3}{100}$ and $y'_1 = \frac{4}{5}\cdot\frac{1}{20} = \frac{4}{100}$; all other sites vanish. Notice $N' = (3/100)^2 + (4/100)^2 = 25/10000 = 1/400 = N$.
- Evaluating $V_j$ and $W_j$ across $j \in \{-1, 0, +1\}$ yields exact total energy, momentum, and centroid velocity:
  $$E = \frac{41}{20{,}000}, \qquad P = \frac{9}{20{,}000}, \qquad v_{\mathrm{centroid}} = \frac{P}{E} = \frac{9}{41} \le \frac{3}{5}.$$
- **Falsifying pedestal controls:** Shifting a single site's background mean $u_j$ by $+1/50$ breaks exact norm conservation immediately on **tick `1`** (`off_pedestal_conservation_broken = True` `[Standalone genesis-dynamics pkg]`), and over `768` ticks in full laboratory replay a local mean shift leaves `94.845%` of the initial signal sum `[Full Research Lab]`. Moreover, `0/64` random positive or signed initial states spontaneously relax into the all-positive pedestal by tick `513` `[Full Research Lab]`.

### 5.2 Extended Transport, Virial, Dressed-Turn, Stream, Wing-Escape & Profile Regimes

Around the `Carry12` and two-rail transport core, `GENESIS` formalizes six complementary analytical layers separating free transport from dressed, truncated, and escaping dynamics:

| Analytical Family | Compiled Lean 4 Anchors `[Lean 4]` | Exact Formal Content & Verification Tier |
| :--- | :--- | :--- |
| **Velocity & Virial Identities** | `Genesis.VelocityLaws.{velocity,drift}`, `Genesis.VirialLaws.{law,momentum_balance}` | `[Lean 4]` Inverse-kernel commutator identity for free power-centroid drift; exact second-moment virial and local momentum balance on unwrapped occupied links for `Carry12` packets. |
| **Dressed Turns & Local Moments** | `Genesis.DressedLaws.{balance,envelope}`, `Genesis.LocalMomentLaws.{center,transport}` | `[Lean 4]` Tracks power-centroid corrections through arbitrary sitewise power-preserving turns (without assuming driven velocity conservation) and recalibrates moments under finite truncation covering occupied sites and receiver supports. |
| **Extremal Streams & Binding Screen** | `Genesis.StreamLaws.{positive_rails,extremal,continuity}`, `Genesis.BindingLaws.{calibration,prediction}`, `Genesis.TurnFloorLaws.active` | `[Lean 4]` + `[Standalone genesis-dynamics pkg]` Positive-rail representatives of extremal energy-current combinations on `Carry12`, conditional bound-return screen from two conserved currents, and active turn-floor bounds. |
| **Outflow, Transfer Ports & Wing Escape** | `Genesis.OutflowLaws.{floor,extraction}`, `Genesis.TransferPortLaws.{transfer,speedratio}`, `Genesis.WingLaws.separate`, `Genesis.PhaseReadLaws.four` | `[Lean 4]` Right-exterior outflow extraction floor; complex amplitude flux and unitary transfer speed ratio across a cut; finite one-wing escape vs. persistence separation; staggered-window phase readout rank criterion. |
| **Profile-Chart Return & Coasting** | `Genesis.ReturnLaws.{trap,attracting}`, `Genesis.AdaptedLaws.adapt`, `Genesis.CoastLaws.{bounded,coasting}` | `[Lean 4]` Profile-chart trapping and adapted contraction for periodic returns under external derivative/power bounds; bounded coasting over 20-step (40-tick) blocks without pairwise derivative control. |
| **Multi-Body, 2D Sign Fabrics & Relational Graphs** | `Genesis.ReferenceLaws.{conserved,fixed_iff}`, `Genesis.SelectionLaws.{gram,orthogonal}`, `Genesis.PlaneLaws.{horizontal,diagonal}` | `[Lean 4]` + `[Standalone genesis-dynamics pkg]` + `[Full Research Lab]`: `Medium21` (`W09`) positive-branch reduced law ($D^2 = 36 + B^2$) with distant field response (`> 0.0002` at 3 sites within 16 ticks, `< 1e-12` under cuts) & `12/12` blind size-holdout growth signs ($N = 36..256$, `< 4.87e-12`) `[Full Research Lab]`; `W11` 1D/2D sign-fabric 4-flip traveling squares (`PlaneLaws`) & `24/24` frozen blind scattering challenges (`1,200` frames, `< 2.23e-16`) `[Full Research Lab]`; `W13` 24-register angle doubling (`1,903/2,048` positive, `2,022/2,048` signed) & Rule `3210` unit-ray traveler (`margin > 0.16` through tick `1,024`) `[Full Research Lab]`; `W02` active-vacuum Yukawa rigid attraction & bound molecule ($R^* = 4.859$, $\Phi$-knockout $\Delta R = 0$) `[Campaign Archive]`; `W14` coordinate-free $N = 60, d = 4$ localized states & reciprocal 2-matching linear diameter growth `[Full Research Lab]`. |

---

## 6. Formal Obstructions & Impossibility Theorems (`OBS-01`–`OBS-07`)

The defining scientific contribution of `GENESIS` is pairing every positive construction with **machine-checked impossibility theorems** proving exactly *why* naive continuations of continuum physics fail.

```text
  SEVEN FORMAL OBSTRUCTION WALLS (Lean 4 Verified, 0 sorry, 3 Standard Axioms)
  ---------------------------------------------------------------------------
  OBS-01  Off-Background Conservation   ResonanceLaws.{bracket,root,obstruction} + JetLaws.tower
  OBS-02  Two-Gain Additive Recoil      RecoilLaws.{two_gain,cross,continuous_obstruction}
  OBS-03  Flash & Passive Scattering    FlashLaws.{determinant,no_scalar} + PassiveLaws.point
  OBS-04  Signed Collision Charges      SurvivorLaws.{survivor_kernel,odd_kernel} (+ 2D Rank 2112)
  OBS-05  Source & Observer Blindness   SourceLaws.blind + PredictionLaws.{obstruction,merged}
  OBS-06  Static Nodes & Link Rigidity  NodeLaws.no_static + LinkLaws.rigid + ScatterBoundLaws
  OBS-07  Substrate & Symmetry Degree   SymmetryLaws.{pin,large,no_path,sharp} (+ O1-O5 Walls)
```

### 6.1 `OBS-01` — Off-Background Local Conservation Impossibility (`W08`, `W09`)

**Theorem 6.1 (Laurent Resonance, Compact-Strip Jet & Reciprocal Feedback Walls) `[Lean 4]` + `[Standalone genesis-dynamics pkg]` + `[Full Research Lab]`.**
- **Lean 4 Anchors:** `Genesis.ResonanceLaws.bracket`, `Genesis.ResonanceLaws.root`, `Genesis.ResonanceLaws.driven`, `Genesis.ResonanceLaws.mode`, `Genesis.ResonanceLaws.symbols`, `Genesis.ResonanceLaws.obstruction`, `Genesis.JetLaws.tower`, `Genesis.JetLaws.eliminate`, `Genesis.ReciprocalLaws.mixed`, `Genesis.ReciprocalLaws.decaying_hessian`.

Although `Carry12` conserves $N, E, P$ exactly on the uniform positive pedestal (Theorem 5.1), extending a translation-invariant local conserved total—combining a wave-quadratic form $Q$ with a background-wave mixed cubic density $L$—off the uniform background hits a provable algebraic resonance wall across all three uniform backgrounds $g \in \{0, 7, 8\}$ (`Carry12` and `Medium21` weights 7 and 8):

1. **Bracketed real Laurent root (`ResonanceLaws.bracket`, `root`) `[Lean 4]`:** Evaluating the linearized dispersion determinant at $r = 1$ and $r = 2$ gives strictly $\det(g, 1) > 0 > \det(g, 2)$, guaranteeing an exact real root $r = \mu^2 \in (1, 2)$ for every $g \in \{0, 7, 8\}$.
2. **Non-vanishing forced symbols (`driven`, `mode`, `symbols`, `obstruction`) `[Lean 4]`:** At this root, the background load satisfies $\mathrm{load}(g, r) < 0$, while the energy and momentum quadratic symbols satisfy strictly
   $$Q_E(\mu) = 1 - \frac{(\mu + \mu^{-1})^2}{4} < 0, \qquad Q_P(\mu, q) > 0,$$
   obstructing every translation-invariant local quadratic+mixed conserved density.
3. **Analytic jet / Fréchet obstructions vs. finite-diameter Python cross-checks:** In Lean 4, `JetLaws.tower` proves compact-strip 3-index tensor elimination analytically, and `ReciprocalLaws.mixed` proves the $C^3$ Fréchet third-derivative conservation obstruction under reciprocal power feedback `[Lean 4]`. Independently in Python `[Full Research Lab]`, across stencil diameters $R = 0, \dots, 6$, all `21` exact rational conservation matrices have full column rank modulo `1000003` (eliminating all `27` quadratic coefficients at $R = 6$ even with `534` free mixed cubic terms), and reciprocal feedback breaks normalized $k / v^2$ by tick `3` while every rail remains strictly positive.

*Honest scope boundary:* `OBS-01` rules out smooth translation-invariant local quadratic+mixed Taylor conserved totals (and all finite diameters $R \le 6$); it does not rule out nonlocal, memory-dependent, or higher-order non-Taylor invariants.

### 6.2 `OBS-02` — Two-Gain Additive Recoil Obstruction (`W09`) `[Lean 4]` + `[Standalone genesis-dynamics pkg]`

**Theorem 6.2 (Flatness & Zero Cross-Polar Form Across Distinct Gains).**
- **Lean 4 Anchors:** `Genesis.RecoilLaws.two_gain`, `Genesis.RecoilLaws.on_circle`, `Genesis.RecoilLaws.cross`, `Genesis.RecoilLaws.continuous_obstruction`.

Suppose a wave interacts with a varying medium that scales its local step by a gain factor $u$ in one background regime and $v$ in another, with $u^2 \ne v^2$. If an orientation-independent additive recoil correction $c$ (or $d$) preserves a quadratic energy/momentum form $Q$ on constant-norm shells—$Q(z) = Q(u W z) + c$ and $Q(z) = Q(v W z) + d$—then subtracting the two shell identities scales the non-constant quadratic variation by $(u^2 - v^2) \ne 0$, forcing $Q$ to be completely flat on every norm shell (`two_gain`, `on_circle`) and forcing its symmetric polar bilinear form to vanish identically between every pair of distinct sites (`cross`).

*Honest scope boundary:* Applies to additive orientation-independent recoil corrections to a quadratic form across two distinct common gains; non-quadratic or coupled medium-wave invariants lie outside its hypotheses.

### 6.3 `OBS-03` — Single-Turn Field Flash & Passive Point-Scattering Energy Obstruction (`W10`) `[Lean 4]` + `[Standalone genesis-dynamics pkg]`

**Theorem 6.3 (Rank-2 Flash Jump & Critical Spectator Energy Deficit).**
- **Lean 4 Anchors:** `Genesis.FlashLaws.determinant`, `Genesis.FlashLaws.rank_two`, `Genesis.FlashLaws.no_scalar`, `Genesis.PassiveLaws.point`, `Genesis.PassiveLaws.compare`, `Genesis.PassiveLaws.block`.

1. **Rank-2 single-turn flash (`FlashLaws`):** Under explicit premises $0 < h \le 1$ and $p \ne 0$, a single localized field flash generates post-flash energy and momentum jumps $(\Delta E, \Delta P) = (A(h)\,p\,q,\; D(h)\,p^2 + C(h)\,p\,q)$ at fixed incoming totals. Its Jacobian determinant equals $-2 A(h) D(h) p^2 \ne 0$ (`determinant`), spanning a full two-dimensional jump space (`rank_two`) and ruling out any rank-1 scalar differentiable intermediary (`no_scalar`, which in particular excludes every linear conserved combination of $(E, P)$).
2. **Passive point-scattering energy wall (`PassiveLaws.point`, `compare`):** Consider a free return center $x = (1/100, 0)$ flanked by spectators $w$ at lattice offsets $-2$ and $+2$. Under *any* single-site center response $d := y - x$, the exact change in free Carry energy is:
   $$\Delta E(d) = \frac{41}{50}|d|^2 + \left(\frac{41}{25}x - \frac{9}{50}w\right)\cdot d.$$
   **Worked exact cancellation:** Choose the critical spectator amplitude $w := \frac{82}{9} x$. Then
   $$\frac{41}{25} x - \frac{9}{50}\cdot\frac{82}{9} x = \frac{41}{25} x - \frac{41}{25} x = 0,$$
   leaving strictly
   $$\Delta E(d) = \frac{41}{50}|d|^2 = 0.82\,|d|^2 > 0 \qquad \forall\, d \ne 0.$$
   Because $\Delta E > 0$ for every nonzero response, **no nonnegative additive outgoing radiation term $E_{\mathrm{rad}} \ge 0$ can satisfy $E_{\mathrm{after}} + E_{\mathrm{rad}} = E_{\mathrm{before}}$**.

*Honest scope boundary:* Applies to single-site center responses with fixed spectators under the free Carry energy definition; simultaneous multi-site rearrangements, interference with an incoming reservoir, or modified energy densities fall outside this test.

### 6.4 `OBS-04` — Signed Collision Charge Impossibility & 2D Sign-Fabric Rank-2112 Wall (`W07`, `W11`)

**Theorem 6.4 (Trivial Kernel of Collision Balance & Zero Reflection-Odd Charges) `[Lean 4]` + `[Standalone genesis-dynamics pkg]` + `[Full Research Lab]`.**
- **Lean 4 Anchors:** `Genesis.SurvivorLaws.survivor_kernel`, `Genesis.SurvivorLaws.odd_kernel`, `Genesis.SurvivorLaws.reversal`.

In Trial 44176 (`W07_Trial44176_4ch`), `12` moving cycle labels participate in `20` witnessed two-in/two-out collisions. Assigning an arbitrary real additive charge $w_i \in \mathbb{R}$ ($i \in \mathrm{Fin}\,12$) to each moving label and imposing charge conservation across all `20` collisions yields an exact linear system whose kernel is one-dimensional (`survivor_kernel`):
$$\text{all } 20 \text{ collision balance equations hold} \;\Longleftrightarrow\; \forall i \in \mathrm{Fin}\,12,\; w_i = w_0.$$
Imposing spatial reflection oddness $w_8 = -w_1$ immediately forces $w_0 = -w_0 \implies w_i = 0$ for all $i$ (`odd_kernel`): **zero nontrivial reflection-odd additive conserved charges survive**.

Independently on the 2D sign fabric (`W11_SignFabric_1D_2D`) `[Full Research Lab]`, enumerating all `2,112` vacuum-subtracted period-8 rectangle totals (`33` monomial shapes $\times$ `64` spatial anchor classes across $1\times 1$ to $2\times 2$ stencils) yields an exact matrix of full column rank `2,112` modulo `1009`, ruling out any nonzero local conserved rectangle total of that form.

### 6.5 `OBS-05` — Source Blindness (Unmodulated Equivalence vs. `> 2,000x` Modulated Divergence) (`W05`, `W06`, `W09`, `W13`)

**Theorem 6.5 (Local Power-and-Field Blindness) `[Lean 4]` + `[Full Research Lab]`.**
- **Lean 4 Anchors:** `Genesis.SourceLaws.blind`, `Genesis.SourceLaws.stripe_history`, `Genesis.SourceLaws.reading`, `Genesis.PredictionLaws.obstruction`, `Genesis.PredictionLaws.merged`, `Genesis.ChainLaws.finite_budget`.

In `Medium21` (`W09`), two closely linked regimes must be distinguished sharply:
1. **Unmodulated pointwise-power blindness (`SourceLaws.blind`, `stripe_history`) `[Lean 4]` + `[Full Research Lab]`:** Pure unmodulated uniform and `++--` striped waves share **identical local squared wave power and local field forever** under pointwise-power coupling (verified `< 4e-14` through `1,024` ticks in float64 replay), even though their underlying energy-per-norm ratios differ markedly (`0.635356` [weight-7 minus] / `0.644572` [plus] vs. `1.0`; free `Carry12` `0.64` vs. `1.0`).
2. **Matched `1e-7` cosine-modulated instability (`> 2,000x` future divergence) `[Full Research Lab]`:** Adding an identical **`1e-7` longest-wavelength cosine modulation** ($N = 64$, weight-7 minus, $h = 0.04$, with signs applied *after* the cosine so initial local squared power and field remain identical) breaks the unmodulated degeneracy dynamically: by tick `2,048`, the two initially power-indistinguishable waves diverge by **`> 2,000x`** in field spread (`0.00055689` vs. `0.00000027534`).

Complementing `SourceLaws.blind`, `W13`'s 25th comparator exhibits an exact blind spot ($\pm 10^{-8}$ perturbations on coordinates `16..19` yield identically zero output despite nonzero internal difference) `[Full Research Lab]`, and `Genesis.ChainLaws.finite_budget` bounds the binary observation capacity of any chained observer sharing a finite past `[Lean 4]`.

### 6.6 `OBS-06` — Static-Node Impossibility, Link Rigidity & Operator Scattering Floor (`W08`, `W10`) `[Lean 4]`

**Theorem 6.6 (No Static Two-Rail Density, Parity-Chain Rigidity & Lossless Scattering Defect).**
- **Lean 4 Anchors:** `Genesis.NodeLaws.no_static`, `Genesis.LinkLaws.rigid`, `Genesis.LinkPropagationLaws.path`, `Genesis.ScatterBoundLaws.obstruction`.

1. **No static two-rail node (`NodeLaws.no_static`):** For the real two-rail walk with a common constant exterior, no finite-norm nonzero static density exists (explaining why the `W10` 16-tick gap mode must breathe periodically).
2. **Parity-chain link rigidity (`LinkLaws.rigid`, `LinkPropagationLaws.path`):** Preserving mixed contrasts and pair norms across connected parity-chain links leaves zero continuous deformation freedom—rigidity propagates along every unchanged link.
3. **Lossless localized linear scattering velocity-defect floor (`ScatterBoundLaws.obstruction`):** Under strict localization $p(U - 1) = U - 1$ (zero exterior leakage), any localized lossless linear scattering operator $U$ obeys the exact operator-norm lower bound
   $$a\,b^2\,\|U - 1\| \le 8 n^2\,\|L V U - V\|,$$
   proving nontrivial localized lossless scattering cannot occur without measurable velocity defect.

### 6.7 `OBS-07` — Permutation-Symmetry Causal Disconnection & Substrate Walls (`W01`, `W02`, `W14`)

**Theorem 6.7 (Arbitrary-Depth Equivariant Disconnection & Single-Species Walls) `[Lean 4]` + `[Standalone genesis-dynamics pkg]` + `[Campaign Archive]`.**
- **Lean 4 Anchors:** `Genesis.SymmetryLaws.pin`, `Genesis.SymmetryLaws.large`, `Genesis.SymmetryLaws.ancestral`, `Genesis.SymmetryLaws.no_path`, `Genesis.SymmetryLaws.no_effect`, `Genesis.SymmetryLaws.sharp`.

1. **Equivariant arbitrary-depth causal disconnection (`SymmetryLaws.pin`, `large`, `no_path`, `no_effect`, `sharp`) `[Lean 4]`:** Because $64! < |A_m|$ once the number of peers satisfies $m \ge 65$ (i.e., $N = 66$ total sites, sharp at $N = 65$ per `sharp`), any vertex-permutation-equivariant wiring obeying the `OL2` degree cap $\deg_{\mathrm{in}} \le 64$ cannot contain any proper outside support—forcing **arbitrary-depth causal disconnection** (`no_path`, `no_effect` across all ancestral depths `ancestral`)!
2. **Single-species & universal-metric campaign walls (`O1–O5`, `W01`, `W02`, `W14`) `[Campaign Archive]` + `[Standalone genesis-dynamics pkg]`:** Pure-excitatory ($s_e \equiv +1$) hypergraphs are Kamke-monotone and cannot sustain breathers, repulsion, or unidirectional pulses (`O1`); canonical $a = 16/11$ blocks subcritical linear Yukawa fields around $z \equiv 0$ because the zero-vacuum spectral radius satisfies $\rho \ge 11\sqrt{3}/16 \approx 1.1908 > 1$ (`O2`, rescued only on an active vacuum pedestal in `W02`); single-edge cubic self-latching requires $m \ge 108/11 > 8$ (`O3`); reflection-symmetric positive-cone single-species lattices yield `0/854` mobile packets (`O5`); and **universal metric refraction (`G6-universal`) is falsified** because diffusive probes (`P1`) bend inward while wave probes (`P2/P3`) bend outward, and dense 48-site graph fading loses all `141` non-source detections at diameter `1`.

---

## 7. Axis-10 Common-World Compatibility & Prepared-vs.-Emergent Accounting

Every mechanism in Sections 3–6 is indexed strictly by its world recipe (`W01`–`W15`) and verification tier. Note on registry counts: this manuscript catalogs `W01–W15` (`15` world recipes, including engineered lab instruments `W15`), the package README summarizes the `14` physical worlds (`W01–W14`), and `geodesic.worlds` exposes `13` programmatic world-compatibility descriptors for automated Axis-10 cross-world refusal. Combining results across distinct rows of Table 7.1 into a single-world claim is **formally refused** unless an explicit joint witness exists on one single rule.

### Table 7.1 — World Recipe Compatibility, Verification Tier & Obstruction Ledger

| World ID | Ch. | Verification Tier | Jointly Witnessed Mechanisms (One Fixed Rule) | Formal Obstructions & Unresolved Gaps |
| :--- | :---: | :--- | :--- | :--- |
| **`W01`** Single-Species Lattice | `1` | `[Campaign Archive]` | Persistent 1D/2D spots & period-2 breathers | `0/854` reflection-symmetric mobile packets (`O5`); `0` separated attraction; `O2` zero-vacuum instability |
| **`W02`** Positive-Cone (`G2_M1`) | `2..24` | `[Campaign Archive]` | Active-vacuum Yukawa attraction & bound molecule ($R^* = 4.859$, $\Phi$-knockout $\Delta R = 0$); excitable solitons (distinct species sets per level) | No single wiring combines solitons + attraction + clocks; universal metric falsified (diffusive inward vs. wave outward) |
| **`W03`** 4-Species Chiral Cell | `4` | `[Campaign Archive]` + `[Standalone pkg]` | Exact $\lvert v \rvert=1$, $J^2+I=0$ zero wake, irrational $A_* \approx 0.81818065$, $O(\tau)$ vacuum stabilization below $A_- \approx 2.119\times 10^{-7}$ | Fails `OL2` strictly at $N = 2$ ($m = 16 > 8$); perturbations above $A_-$ (e.g., `1.0e-6`) excite the `~0.818` branch |
| **`W04`** Rolling Square (`ROLLER`) | `2 / 4 / 5` | `[Lean 4]` + `[Standalone pkg]` + `[Full Lab]` | **Standing + 4-heading traveling 4-tick clocks on ONE 52-term wiring** (`coexistence`, $n \ge 7$, $a_* \approx 0.88354651$); 4-ch buffer widens East recovery to $\pm 0.1$ (`24/24`) | Separate from immobile 10-term `SquareLaws`; prepared orbits only; direct East fails at $\pm 10^{-6}$; buffered Still fails at $\pm 0.1$ (`0/24`); no conserved charge |
| **`W05`** Trial 19424 Bare 4-Ch | `4` | `[Lean 4]` + `[Standalone pkg]` + `[Full Lab]` | **4-layer `DriftLaws` (`+54 / -342 / 0` + 65-word 6-step displacement quotient, `0/6,130` errors)** + single-encounter dual-copy `48/48` agreement (`RecordLaws`) | `five_fail`; `17` vs `238` diverge at contact; tick-3 merger `(3,175)` vs `(89,108)` (`MergerLaws`); 9-decimal rounding fails `1e-9` on `133`; no exterior field |
| **`W06`** E14 7-Ch Ring | `7` | `[Lean 4]` + `[Full Lab]` | **Exterior scalar field + selectable `+18/-114/0` drift + direct scattering** (`89+108@0.56 -> 27+177`, `45/45` in `[0.505, 0.725]`) | **Exterior-only steering NEGATIVE (`0/84` trials: 34 unchanged, 50 lost core)**; equal-amplitude tick-3 merger (`MergerLaws`) prior to field return |
| **`W07`** Trial 44176 Ring | `4` | `[Lean 4]` + `[Standalone pkg]` | 20 two-in/two-out moving-label collisions | `OBS-04`: `survivor_kernel` forces constant weight; **`odd_kernel = 0`** (zero signed conserved charge) |
| **`W08`** `Carry12` 12-Rail Line | `12` | `[Lean 4]` + `[Standalone pkg]` + `[Full Lab]` | **Exact nonlinear $N, E, P$, energy continuity, momentum balance, $M'-M=P$** on pedestal ($x_0=1/20 \implies v = 9/41$); `10/10` blind phase interference `[Full Lab]` | `OBS-01`: Off-background local conservation obstructed (`ResonanceLaws`, `JetLaws`, mod-`1000003` $R = 0..6$); norm breaks at tick `1` off pedestal (`94.845%` at tick `768`); `0/64` random starts enter pedestal |
| **`W09`** `Medium21` 21-Reg Line | `21` | `[Lean 4]` + `[Standalone pkg]` + `[Full Lab]` | Distant field response 3 sites away (`> 0.0002`, `< 1e-12` under cuts); `12/12` blind size-holdout growth signs ($N=36..256$) `[Full Lab]` | `OBS-05` `SourceLaws.blind` (identical forever unmodulated; `> 2,000x` tick-2,048 spread under `1e-7` cosine modulation); `OBS-02` `RecoilLaws` |
| **`W10`** `Product8` / `TwoBank23` | `8 / 23` | `[Lean 4]` + `[Standalone pkg]` + `[Full Lab]` | Disjoint-cone field interaction at tick 9–11; 16-tick gap mode (`99.956%` power in $R=8$); `56/56` blind exterior forecasts `[Full Lab]` | `OBS-03` (`FlashLaws.no_scalar`, `PassiveLaws.point` at $w = \frac{82}{9}x$); `OBS-06` (`NodeLaws.no_static`, `LinkLaws.rigid`) |
| **`W11`** 1D & 2D Sign Fabric | `4` | `[Lean 4]` + `[Standalone pkg]` + `[Full Lab]` | 4-flip traveling squares (`PlaneLaws`); guided parity rails; `24/24` frozen blind scattering challenges (`1,200` frames) `[Full Lab]` | `OBS-04`: Full rank `2,112` mod `1009` kills all period-8 rectangle totals; `1e-6` defect breaks shell at gen 2; `0/26` guided shapes pass 2-world deletion |
| **`W12`** `E02` & `T01` | `21 / 6` | `[Lean 4]` + `[Standalone pkg]` | `E02` persistent polarization $I=(x-y)/(2b-A)$ (`RetentionLaws`); `T01` analog transport along 1D line | `E02` stationary; `T01` unsteered (no joint retention+propulsion+steering witness) |
| **`W13`** Capacity 6/24 & `3210` | `6 / 24 / 4` | `[Full Lab]` | 24-reg two-step angle doubling; Rule `3210` unit-ray traveler (`margin > 0.16` to tick `1,024`) | 25th comparator exact blind spot on coords `16..19`; Rule `3210` fails dense backgrounds (`0/64`) |
| **`W14`** Coordinate-Free Graphs | `1/v` or `1/e` | `[Lean 4]` + `[Full Lab]` | $N=60, d=4$ localized states; `10x–194x` attenuation; reciprocal 2-matching linear diameter growth | `OBS-07`: `SymmetryLaws.{pin,large,no_path}` disconnects at $N = 66$ ($m \ge 65$, sharp at $65$); no universal metric; dense 48-site fading loses `141` detections |
| **`W15`** Engineered Lab Instruments | `3..16` | `[Full Lab]` | Active/passive hypergraph tomography (`E07`); 6 observer access levels (`E08`); multirate clocks (`E10`); 8-frame parity FSM (`E13`) | Explicitly engineered instruments: zero claims of emergent agency, autonomous scientist, or temperature law |

### Table 7.2 — Prepared Structure vs. Emergent Dynamics Accounting

| World Family | Explicitly Supplied at $t = 0$ (Architecture / Preparation) | Genuinely Autonomous / Emergent Behavior ($u \equiv 0, t > 0$) | Explicitly Open / Not Claimed |
| :--- | :--- | :--- | :--- |
| **`W02` (`G2_M1`)** | Multi-species unit cell + active-vacuum pedestal + prepared separated cores | Field-mediated mutual attraction, $\Phi$-knockout freeze, bound equilibrium $R^* = 4.859$ | Spontaneous nucleation from noise; universal metric |
| **`W03` (Chiral-4)** | 4-species $J$-coupled linear ring ($N \ge 3$) + prepared chiral seed | Exact $\lvert v \rvert=1$ zero-wake propagation at irrational $A_*$; $O(\tau)$ basin below $A_- \approx 2.119\times 10^{-7}$ | Spontaneous formation; stability above $A_-$ |
| **`W04` (`ROLLER`)** | Fixed 52-term $D_4 \times C_4$ cubic wiring + prepared $2\times 2$ Rest or East template | Autonomous standing & traveling 4-tick clocks coexisting on one wiring; finite perturbation recovery | Spontaneous nucleation; buffered Still recovery at $\pm 0.1$; global conservation |
| **`W05` / `W06` (`19424`)** | Fixed 4-ch (or 7-ch) signed cubic ring + rest core `7` + transient flanks / supplied receivers | Autonomous flank-selected `+54 / -342 / 0` drift; 65-word 6-step displacement quotient; dual-copy `48/48` bit writing; direct unequal-amplitude scattering | Exterior-only drift steering (`0/84` negative); spontaneous receiver formation |
| **`W08` (`Carry12`)** | 12-rail wiring + exact tuned pedestal $(U, R)$ pinning $D_j = 10$ + wave $N \le 1/100$ | Exact all-time nonlinear conservation of $N, E, P$ and exact centroid velocity $P/E = 9/41$ | Spontaneous entry into pedestal (`0/64`); off-background conservation (`OBS-01`) |
| **`W10` (Gap Mode)** | 23-register negative-turn wiring + cold aligned launch | Self-trapping (`15/30`) into period-16 breathing gap mode (`99.956%` power in $R=8$) | Static density (`OBS-06` `no_static`); scalar flash conservation (`OBS-03`) |

---

## 8. Reproducibility, Prior-Art Positioning & Open Boundaries

### 8.1 Clean-Environment Verification Protocol

All `82` standalone Lean 4 modules compile cleanly with zero `sorry` and standard axioms only, and all `10` portable Python families, `20` premise-applicability certificates, `12` Lean-companion check suites, offline interactive browser laboratory, obstruction witnesses, and Axis-10 compatibility guards run offline in seconds with NumPy only (`0` PyTorch) under Python `3.10+` (use `-I -B -O` on Python `3.10`; `-I -P -B -O` is supported on Python `3.11+`):

```bash
# 1. Lean 4 kernel verification (82 modules, 0 sorry, [Classical.choice, Quot.sound, propext])
lake build Genesis --wfail

# 2. Clean zero-torch Python installation and full self-check
#    (Add -P on Python 3.11+; omit -P on Python 3.10)
pip install genesis-dynamics
python -I -B -O -c "import genesis_dynamics as genesis; print(genesis.__version__)"
python -I -B -O -m genesis_dynamics self-check
python -I -B -O -m genesis_dynamics experiments
python -I -B -O -m genesis_dynamics obstructions
python -I -B -O -m genesis_dynamics certificates
python -I -B -O -m genesis_dynamics agreement
python -I -B -O -m genesis_dynamics compatibility
# Optional non-Lean experimental frontier companion (explicitly separated from C14 certificates)
python -I -B -O -m genesis_dynamics lean-checks
python -I -B -O -m genesis_dynamics frontier-ledger
python -I -B -O -m genesis_dynamics lean-checks
python -I -B -O -m genesis_dynamics frontier-ledger
python -I -B -O -m genesis_dynamics lean-checks
python -I -B -O -m genesis_dynamics frontier-ledger
python -I -B -O -m genesis_dynamics lean-checks
python -I -B -O -m genesis_dynamics frontier-ledger
python -I -B -O -m genesis_dynamics lean-checks
python -I -B -O -m genesis_dynamics frontier-ledger
python -I -B -O -m genesis_dynamics frontier-companion
```

### 8.2 Verified Prior-Art Positioning

Every external citation below is drawn from the verified primary bibliography in the self-contained **References** section below (and `REFERENCES.md`):

- **Divisive normalization & coupled cell networks:** Carandini & Heeger (2012, DOI `10.1038/nrn3136`) established divisive normalization as a canonical neural gain-control motif, while Golubitsky & Stewart (2005, *In EQUADIFF 2003*, World Scientific, pp. 13–24, DOI `10.1142/9789812702067_0002`) formalized balanced/equitable partitions in coupled cell networks. `GENESIS` extends this paradigm to autonomous, zero-drive ($u \equiv 0$) spatially homogeneous saturating hypergraphs with explicit deadzone $\tau = 2^{-20}$, proving both exact constructive transport/clock sectors (`CarryLaws`, `MovingSquareLaws`) and formal off-background conservation walls (`ResonanceLaws`, `RecoilLaws`).
- **Coarse-graining, lumpability & causal emergence:** Kemeny & Snell (1960; 1976 Springer UTM reprint, `ISBN 978-0-387-90192-3`) characterized finite-chain lumpability and Hoel, Albantakis & Tononi (2013, DOI `10.1073/pnas.1314922110`) and Hoel (2025, `arXiv:2503.13395`) quantified macro-over-micro and multi-scale causal emergence. `GENESIS` supplies exact deterministic counterexamples and sharp grain thresholds: `DriftLaws.five_fail` vs. `six_predict` (exact 65-word closure at history length 6), `SourceLaws.blind` (unmodulated equivalence vs. `> 2,000x` future divergence under matched `1e-7` cosine modulation), and the exact iff predictive-closure theorem `PredictionLaws.common` / `obstruction`.
- **Discrete computation & universality:** Minsky (1961, DOI `10.2307/1970290`) and Cook (2004, DOI `10.25088/ComplexSystems.15.1.1`) established universality in counter machines and Rule 110 cellular automata. Whereas companion paper `P01` establishes uniform-family Minsky universality for `ARCHĒ`, `P08` asks the complementary *physical* question—not what arbitrary program can be compiled, but which conserved currents, localized clocks, scattering channels, and observer laws survive on homogeneous fixed wirings without external clocks or controllers.

### 8.3 Open Mathematical Boundaries & Active Exploratory Frontier

1. **Spontaneous nucleation & robust coexistence:** Constructing a single homogeneous rule where standing clocks, traveling clocks, and persistent polarization states nucleate spontaneously from generic noisy initial conditions without prepared seeds remains open.
2. **Exterior-only drift steering:** Resolving whether a clean exterior-field coupling can deterministically switch an isolated particle's drift class after natural separation (where `W06` E14 failed `0/84` trials) remains open.
3. **Nonlocal or non-Taylor invariants off background:** `OBS-01`–`OBS-04` obstruct local quadratic+mixed Taylor conserved totals, additive two-gain recoil repairs, nonnegative passive radiation balance, and additive collision charges; characterizing whether nonlocal or history-dependent conserved functionals exist off the `Carry12` pedestal remains open.
4. **Unified common-world synthesis:** Discovering a single homogeneous `OL2`-valid rule combining active-vacuum mutual attraction (`W02`), multi-heading clocks (`W04`), selectable drift (`W05`), and robust direct scattering (`W06`) with an explicit joint witness remains the central open challenge of Pillar VI.
5. **Active unformalized encounter-study frontier (explicitly excluded from proved claims):** Ongoing exploratory laboratory studies on strip bounds, nearby/wing-prefix/edge filters, ten-tick square triggers, detector arms, cold/warm `881`-species 3D-torus triad/contest/priced-flow/cube-start runs, modal turn weights, shifted-frequency port shells, and linear-scope/constraints negative-control ledgers (`137` SHA-256-pinned encounter-study families and `521` structured `(setting, assumptions, observable, established_claim, forbidden_extrapolation)` boundaries cataloged in `genesis-dynamics frontier-ledger`, including carrier slot recovery, single-launch three-plane charge reading, asynchronous rail crossings, circulation damping, wall shear ranks, and growing-cube weak-Gaussian drift controls) remain unformalized in Lean 4 (`lean_formalized: false`) and are explicitly preserved as scoped exploratory research rather than Tier-1 theorem claims. Two self-contained reduced witnesses (the canonical 4-node signed unary triangle `OL1` exact-rational latch & `no_self` ablation, and the 4-port shifted-frequency rank-16 3D velocity-moment invisibility obstruction) are exposed in `genesis-dynamics` `v0.1.4` solely through a clearly separated optional companion entrypoint (`run_pass4_frontier_companion`, `lean_formalized: false`, Axis-10 world IDs `W16`/`W17` refused against `W01–W15`).

---

## 9. References

1. Matteo Carandini, & David J. Heeger (2012). *Normalization as a canonical neural computation*. Nature Reviews Neuroscience, 13, 51-62 (published online Nov 2011; print issue Jan 2012). `DOI: 10.1038/nrn3136`.
2. Matthew Cook (2004). *Universality in Elementary Cellular Automata*. Complex Systems, 15(1), 1-40. `DOI: 10.25088/ComplexSystems.15.1.1`.
3. Martin Golubitsky, & Ian Stewart (2005). *Synchrony versus Symmetry in Coupled Cells*. In EQUADIFF 2003: Proceedings of the International Conference on Differential Equations, World Scientific, pp. 13-24. `DOI: 10.1142/9789812702067_0002`.
4. Erik P. Hoel, Larissa Albantakis, & Giulio Tononi (2013). *Quantifying causal emergence shows that macro can beat micro*. Proceedings of the National Academy of Sciences (PNAS), 110(49), 19790-19795. `DOI: 10.1073/pnas.1314922110`.
5. Erik Hoel (2025). *Causal Emergence 2.0: Quantifying emergent complexity*. arXiv preprint (DOI: 10.48550/arXiv.2503.13395). `arXiv:2503.13395`.
6. John G. Kemeny, & J. Laurie Snell (1960). *Finite Markov Chains*. D. Van Nostrand (1960); reprinted Springer-Verlag, Undergraduate Texts in Mathematics (1976), Ch. 6 Sec. 6.3. `ISBN: 978-0-387-90192-3 (ISBN-10: 0-387-90192-2)`.
7. Marvin L. Minsky (1961). *Recursive Unsolvability of Post's Problem of "Tag" and Other Topics in Theory of Turing Machines*. Annals of Mathematics, Second Series, 74(3), 437-455. `DOI: 10.2307/1970290`.
