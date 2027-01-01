# GENESIS: When Persistent Objects, Clocks, and Motion Laws Emerge from a Uniform Local Rule

## How can I use this?

Can persistent localized objects, internal periodic clocks, selectable multi-speed motion, and exact conservation laws emerge from a uniform, memoryless local update rule with zero built-in particles, velocities, forces, clocks, or hidden controllers? GENESIS gives you a disciplined laboratory and Lean 4 proof library for investigating that question and proving where effective macroscopic laws break.

In discrete physics and cellular automata, it is easy to mistake a tidy visual pattern for a conservation law, or to combine behaviors discovered under different rules as if they shared one universe. Every world in GENESIS runs with zero external drive after initial preparation at `t = 0` under one fixed, spatially uniform local saturating hypergraph rule. Each positive discovery comes with an explicit falsifying control, and seven machine-checked impossibility walls locate where continuum analogies fail.

---

## Concrete Discoveries Inside One Uniform Local Law

Every world evolves synchronously on a discrete lattice or graph under a saturating local update with a small quiet-zone deadzone (exact rational constants live in the `genesis` repository and manuscript `P08`). Because quadratic and cubic local interaction terms vanish whenever any participating neighbor is zero, empty space outside a compact pattern stays zero without numerical leakage.

### 1. Standing and traveling 4-tick clocks coexisting on one fixed 52-term rule

A simpler 10-term 2D rule shows why mobility is non-trivial. On that baseline, a `2 x 2` core ticks in place with period `4` and exact zero exterior forever, yet a proved no-recruitment theorem guarantees that no silent zero site can ever wake up. By theorem, that 10-term baseline cannot move.

To permit motion while keeping stationary clocks, GENESIS constructs one fixed 52-term 2D cubic rule with full square symmetry on any periodic grid of side `7` or larger (equilibrium amplitude `≈ 0.8835`). On that single fixed wiring, initializing a symmetric `2 x 2` wound core yields a **standing 4-tick clock** that rotates its internal phase by `90°` every tick with zero drift and zero exterior forever. Initializing an asymmetric `2 x 2` wound core recruits the silent site ahead of it and launches a **traveling 4-tick clock** advancing rigidly at `1` site per tick along any cardinal heading while rotating internally every tick.

Both orbits have testable limits. Deleting a single channel from the eastward traveler extinguishes it within `12` ticks. Direct perturbations recover at `±10^-7` (`24/24` trials) and break at `±10^-6` (`0/24`). Splitting regeneration across a 4-channel alternating two-bank relay halves speed to `1` site every `2` ticks and widens **traveling** recovery to `±0.1` (`24/24`), while the **standing** buffered clock still fails at `±0.1` (`0/24`).

### 2. Selectable drift and the 5-step vs. 6-step blind observer threshold

Can one fixed 1D rule let the same stationary core travel at different long-range velocities, selected solely by a brief initial nudge? And how much history must a blind local observer watch to predict its motion?

On a bare 4-channel reflection-symmetric 1D cubic ring (Trial 19424), an isolated core occupies two adjacent sites whose four channels carry `+1` or `-1` signs, forming an 8-bit **sign pattern** (encoded as an integer "mask"). Flanking the identical stationary rest pattern (`#7`) for `5` ticks with two opposite-ordered patterns, or leaving it unflanked, launches three persistent motions on the same fixed wiring:

| Initial 5-Tick Flank Around Rest Pattern `#7` | Isolated Pattern After Tick `5` | Net Displacement Over `1,026` Ticks | Internal Cycle Period | Mean Velocity (Sites / Tick) |
| :--- | :---: | :---: | :---: | :---: |
| Forward flank (`pulse`) | Pattern `#161` | **`+54`** | `19` | `+1/19` |
| Reversed flank (`negative`) | Pattern `#149` | **`-342`** | `3` | `-1/3` |
| Unflanked (`none`) | Pattern `#7` | **`0`** | `2` | `0` |

Now strip away microscopic visibility. Across all **`136`** recurrent isolated two-site sign patterns (organized into **`20`** closed cycles), suppose a blind observer sees only single-tick position shifts (`-1`, `0`, or `+1`) and never sees internal channel signs or amplitudes. Watching **5 successive steps** still leaves **`32 / 33`** observed movement histories ambiguous: every moving 5-step history admits conflicting next steps. Watching **6 successive steps** resolves **`0 / 65`** ambiguities. Those `65` valid 6-step histories (`64` moving words of class size `2`, plus `1` stationary zero word of class size `8`) determine the next displacement uniquely, achieving **`0 / 6,130`** blind prediction errors across `6` isolated traces (on `33`- and `129`-site rings over `1,031` ticks).

That effective law breaks at collisions because it predicts **isolated displacement only** and does not recover hidden internal phase. Two distinct patterns (`#17` and `#238`) sit motionless forever when isolated and yield matching zero 6-step histories. On meeting a partner, pattern `#17` emits a rightward traveler surviving past `+230` ticks while pattern `#238` dies at tick `+11`. Even stronger, equal-amplitude collisions of distinct incoming pairs `(3, 175)` and `(89, 108)` merge to **exact state equality at tick `3`**, erasing past history so no later physical probe can tell them apart.

On that same 4-channel rule, one central encounter can emit fragments that write **two agreeing copies of an encounter bit** onto supplied stationary receivers (`48/48` crossed runs before reader crossover). Extending the ring to 7 channels adds an exterior scalar field that coexists with selectable drift and supports direct unequal-amplitude scattering (`45/45` sampled amplitudes). Yet **exterior-only field steering fails `0 / 84` trials** (`34` unchanged drift, `50` lost core).

### 3. Exact nonlinear conservation on a background pedestal and seven impossibility walls

Can a nonlinear saturating rule conserve energy and signed momentum exactly for all time? On a 12-rail periodic line, setting every site to a uniform positive background baseline (a **pedestal** tuned for the quiet-zone deadzone) pins every site's divisive denominator to `10`. Whenever total wave norm satisfies `N <= 1/100`, the full nonlinear update intertwines for all `t >= 0` with an orthogonal linear wave transport. It conserves wave norm `N`, total energy `E`, and signed momentum `P` with zero drift, discrete energy continuity, local momentum balance, and exact energy-centroid advance `P` per tick (`|P/E| <= 3/5`). On a single impulse of amplitude `1/20`, exact rational arithmetic gives `N = 1/400`, `E = 41/20000`, `P = 9/20000`, and centroid velocity `v = 9/41`.

That exact conservation depends on the uniform pedestal. Using the naive zero-deadzone approximation fails at once. Shifting one site's background baseline by `+1/50` breaks exact norm conservation on **tick `1`**, and `0 / 64` random initial states enter the pedestal spontaneously.

Separate single-rule worlds witness four additional regimes: a 4-species chiral traveling cell whose internal `90°` coupling cancels backward wakes at irrational equilibrium amplitude `≈ 0.8182` (valid for ring sizes `N >= 3`, with a quiet-zone absorbing basin around zero below `≈ 2.119e-7`); active-vacuum mutual attraction forming a bound molecule at equilibrium separation `R* = 4.859`; a 16-tick breathing gap mode retaining `99.956%` of its power inside radius `8`; and a 21-channel breather separating fast 4-cycle shape recovery from a persistent analog polarization ratio.

Equally central to GENESIS are **seven machine-checked impossibility walls** showing where continuum physical analogies fail:

| Obstruction | What Breaks |
| :--- | :--- |
| 1. Off-background conservation wall | Moving off the uniform 12-rail (or 21-register) background hits a bracketed real resonance root in `(1, 2)` that obstructs every translation-invariant local quadratic-plus-mixed conserved total (verified to full column rank across stencil diameters `0` to `6`). |
| 2. Two-gain additive recoil wall | No orientation-independent additive recoil correction preserves a quadratic energy or momentum form across two distinct medium gains without flattening the form. |
| 3. Field flash & passive scattering deficit | A single-turn localized field flash spans a full two-dimensional `(Delta E, Delta P)` jump space, ruling out any scalar intermediary. In passive point scattering at critical spectator amplitude `w = (82/9) x`, every nonzero center response `d` gives `Delta E = 0.82 |d|^2 > 0`, so nonnegative outgoing radiation balance (`E_after + E_rad = E_before`) is impossible. |
| 4. Zero signed collision charges | Across `20` witnessed two-in/two-out collisions on a 4-channel ring, the only additive conserved weight is constant across all `12` moving species; no nontrivial reflection-odd charge exists. On the 2D sign fabric, full matrix rank `2,112` rules out all period-8 local rectangle totals. |
| 5. Local power-and-field blindness | Unmodulated uniform and alternating striped waves on a 21-register medium share equal local squared power and local field forever. Adding a matched `1e-7` cosine modulation drives **`> 2,000x`** field-spread divergence by tick `2,048`. |
| 6. Static node & scattering velocity floor | No finite-norm static density exists on the two-rail walk (which is why the 16-tick gap mode breathes), connected parity chains are rigid, and localized lossless linear scattering requires measurable velocity defect. |
| 7. Permutation-symmetry disconnection & substrate walls | Under the local incoming-degree cap of `64`, any vertex-permutation-equivariant wiring on `66` or more sites (`65` peers; exact threshold at `65` total sites) suffers arbitrary-depth causal disconnection. Separately, single-species positive-cone lattices hit a pinning wall (`0/854` mobile packets), and universal metric refraction is falsified because diffusive and wave probes bend in opposite directions. |

---

## Four-Tier Scientific Boundary and Common-World Discipline

GENESIS separates mathematical certainty, empirical surveys, and open frontiers into four tiers:

| Tier | Scope |
| :--- | :--- |
| Tier 1: Proved Finite/Discrete & Obstruction Theorems | Machine-checked in Lean 4 (`Genesis`, `82` compiled modules (`0` excluded modules), `1,025` primary theorems (`977` `law` + `48` `point`), `0 sorry`, standard axioms): instantaneous target confinement (`|Phi_i| < 1`; multi-tick relaxed confinement also requires convex relaxation `r_i in (0, 1]` and bounded starts `|z_i(0)| <= 1`), exact dark rest, stationary vs. moving 4-tick clocks, the 136-pattern / 65-word 6-step displacement quotient, pedestal conservation, and all seven formal obstruction walls. |
| Tier 2: Nonlinear Continuous-Amplitude Bridges | Lean 4 and exact rational checks proving when the nonlinear real-valued rule tracks the discrete or linear law: the two-site amplitude trapping interval `[0.49, 1]`, the 5-tick flank amplitude bound (`>= 0.88`), and the pedestal norm bound (`N <= 1/100`). |
| Tier 3: Empirical Surveys & Prepared-vs.-Emergent Accounting | Perturbation recovery basins (`±10^-7` vs. `±10^-6` and buffered `±0.1`), `0/854` single-species mobility, `0/84` exterior steering failure, `0/64` spontaneous pedestal entry, `> 2,000x` cosine-modulated divergence, and standalone-package vs. full-lab reproduction boundaries. All localized structures start from prepared seeds or pedestals; autonomous dynamics begin after `t = 0`. |
| Tier 4: Open Multi-Body & Exploratory Frontiers | Spontaneous nucleation from noise, exterior-only drift steering, nonlocal off-background invariants, unified single-rule synthesis combining attraction, clocks, selectable drift, and scattering, and unformalized encounter studies (documented across the `521`-case / `137`-study Frontier Scope Ledger (`genesis-dynamics frontier-ledger`, `lean_formalized: False`) and `frontier-companion` entrypoint). |

**Common-World Discipline:** Every theorem, experiment, and certificate is tagged by its exact world recipe. Mechanisms proved in separate worlds (active-vacuum attraction, moving 4-tick clocks, selectable drift, exact pedestal conservation) are never combined into a single-universe claim without a joint witness on one fixed rule.

---

## Where to Read Further or Verify

- Research Manuscript (`P08`): *Emergent Localized Matter, Effective Physical Laws, and Formal Conservation Obstructions on Saturating Hypergraph Substrates* (`P08_emergent_matter_and_effective_physical_laws.md`), indexed in [PUBLICATIONS.md](../PUBLICATIONS.md), with the full world-recipe ledger and Lean module crosswalk.
- Standalone Repository (`OperatorPhoenix/genesis`): Contains the self-contained Mathlib-only Lean 4 library (`Genesis`, `MITNC-1.1` (`LicenseRef-MITNC-1.1`)) and the NumPy-only Python package & offline interactive physics laboratory (`genesis-dynamics` `v0.1.4`, `pip install genesis-dynamics`, `import genesis_dynamics as genesis`, `genesis-dynamics lab --open`). See [the `genesis` repository README](https://github.com/OperatorPhoenix/genesis) and [REFERENCE.md](https://github.com/OperatorPhoenix/genesis/blob/main/REFERENCE.md).
- Cross-Library Guides: [DISCOVERIES.md](../DISCOVERIES.md) · [APPLICATIONS.md](../APPLICATIONS.md) · [CONNECTIONS.md](../CONNECTIONS.md) · [LIMITATIONS.md](../LIMITATIONS.md) · [REPRODUCING.md](../REPRODUCING.md).
