# Diagnosing, Simplifying, and Compiling Interacting Systems (THEIA)

Interacting systems often look calm right up to failure. A hardware interlock, a biochemical pathway, a hospital workflow, or a software swarm can hide two quiet hazards behind healthy surface metrics: a feedback loop drifting toward collapse, or a state variable that looks idle today yet guards a critical failure mode three steps later.

**THEIA** investigates four practical questions for systems whose parts compete for bounded local capacity:

1. How can you separate competing internal forces and infer hidden couplings from external perturbations without opening the system or mutating its state?
2. Which internal variables are cosmetic clutter that can be deleted safely, which are load-bearing memory, and how do you tell when a symbolic reduction stopped early?
3. Before applying a repair, shortcut, or policy change, how can you check whether it restores headroom or triggers a backfire?
4. How can discrete logic, enzyme kinetics, and classical algorithms be compiled into clockless saturating dynamics without negative subtraction rails, and where do physical fan-in and energy limits stop you?

THEIA builds one-way on Pillar I ([ARCHĒ](arche.md)). Simulations, formal proofs, and domain diagnostics share one canonical saturating hypergraph law so results never drift across separate codebases.

## 1. How the Shared Local Law Works

In a saturating divisive system, each component $i$ updates from the ratio of its net incoming drive to its total local load:

$$F_i(z) = \frac{u_i + g \, S_i(z)}{g_L + |u_i| + g \, D_i(z)}, \qquad z_i^+ = \mathrm{shrink}_\tau\!\bigl(F_i(z)\bigr)$$

Here $u_i$ is an external input, $g > 0$ is the coupling gain, and $g_L > 0$ is a basal leak conductance. The numerator term $S_i(z)$ sums signed interaction products of up to three factors ($k \le 3$, integer multiplicity $1 \le m \le 8$), and $D_i(z)$ sums their nonnegative magnitudes. A **pure shunt** ($s = 0$) enters only the denominator $D_i(z)$. It scales responsiveness down without negative subtraction, much like a grounding conductance on a resistive divider or an enzyme sequestered into an inhibitory complex. The soft-threshold deadzone $\tau \ge 0$ clips tiny sub-threshold signals to zero.

Two boundary facts govern every analysis built on this rule. First, the ratio bound $|F_i(z)| < 1$ holds on every single step. Keeping the state confined ($|z_i(t)| \le 1$) across all future ticks also requires bounded initial states ($|z_i(0)| \le 1$) and convex relaxation rates $r_i \in (0, 1]$. Second, restricting interactions to activating drives ($s = +1$) and pure shunts ($s = 0$) keeps every target in $[0, 1)$. That positive-cone restriction matches passive two-rail electrical dividers and nonnegative enzyme occupancy.

## 2. Four Concrete Diagnostic and Design Insights

### Inferring Hidden Structure from Outside and Where Scalar Probes Stop

THEIA avoids live hooks and black-box probes. It recomputes each coordinate's incoming excitatory drive ($N^+$), opposing drive ($N^-$), and denominator load ($D^0$) from the circuit weights and state. The check confirms exact zero balance residual without mutating the caller's state.

When internal wiring is unknown, perturbing one node at a time and reading scalar determinant (volume) shifts recovers every coupling weight on an acyclic tree or forest with no layout knowledge. That blind recovery hits a geometric boundary the instant three nodes close into a feedback triangle ($K_3$). The determinant jumps above the acyclic matching polynomial by an oriented loop term $+2\,\gamma_{01}\gamma_{12}\gamma_{20}$ that stays invariant under every single-node shift. Scalar single-node probes therefore signal that a closed loop has formed, yet cannot separate the loop's internal weights without a loop-breaking probe.

Observation and control also separate. Reading an internal state with 100% passive accuracy never guarantees steerability unless a downstream shunt path gives the intervention nonzero causal leverage.

### Pruning Redundant State Safely and Catching Unfinished Searches

State-heavy controllers accumulate dead counters, telemetry registers, and mirrored flags. Deleting variables by eye or by checking one-step outputs is risky: a flag that stays invisible during normal startup can guard a safety interlock three transitions later.

On an industrial valve safety controller with `14` state bits (`682` compiled positive-cone coordinates), exact symbolic bisimulation removes a 4-bit cosmetic LED timer, a 4-bit unused telemetry counter, and a redundant shadow clone. That shrinks the circuit to `5` state bits and `345` coordinates (`49.4%` smaller) with proved trace preservation. When asked to drop the hidden `purge_armed` bit, which has zero visible effect in Stages 1 and 2, the counterexample-guided verifier (CEGAR, for *counterexample-guided abstraction refinement*) refuses and outputs a 3-step witness showing Stage 3 safety fails without it.

Knowing when a reduction did *not* finish matters just as much. On an `11`-bit counter (`2,048` reachable states), default search limits (`1,024` steps and `1,024` equivalence classes) stop before closing the state space. THEIA does not undercount classes or label the partial reduction optimal. It marks the result `bounded_incomplete`, records the exhausted limits, and carries that status into serialized symbol maps. Any attempt to edit the file and relabel it `"exact"` fails closed. Raising the caps on the same `11`-bit counter hits the decision-diagram (ROBDD, for *Reduced Ordered Binary Decision Diagram*) node limit (`max_nodes = 200,000`) and halts fail-closed with no unverified quotient emitted.

### Testing Interventions Before Applying Them: Headroom Cliffs, Wrong Medicine, and Repair Deadlines

Small shifts in ambient load or wiring topology can push a stable system across a sudden cliff.

Under canonical constants ($g = 11/32, g_L = 1/2$), an $m = 8$ quadratic self-sustaining latch survives external dimensionless shunt loads up to an exact smooth ($\tau = 0$) saddle-node rim of $d_{\text{crit}}^0 = 6/11$ (physical conductance $3/16$). Load $5/11$ holds, whereas $7/11$ collapses. Adding any positive deadzone $\tau > 0$ pulls the true collapse rim below $6/11$ (governed by $\Delta(\tau) = 1 + 8\tau$). A system seated right on the smooth $6/11$ rim collapses in finite ticks under $\tau = 2^{-20}$ (`tick 3,217`). Subcritical decay also splits by update rate: full steps ($r = 1$) reach exact zero in finite ticks, while fractional relaxation ($0 < r < 1$) leaves a positive $(1 - r)^t$ geometric tail.

Two systems from different fields that share an isomorphic interaction graph evolve with exact zero drift under matched initial conditions. Borrowing an intervention from the wrong structural regime backfires predictably. Imposing a coercive audit shunt built for a locked institution onto an open-exit volunteer commons pushes retention below collapse (`< 4/11`), whereas splitting load keeps capacity above `0.5`. In a tiered support organization, adding an unshunted direct escalation shortcut to specialists saturates their denominator load and cuts macro resolution throughput by `50.39%`. Deleting that shortcut restores performance: an organizational Braess paradox.

Repair order also decides survival under scarce budgets. In a coupled four-unit crisis model with a budget of `1` repair per tick, fixing the highest-volume front-door unit first lets a quieter essential diagnostic bridge cross its point of no return. The coupled system drops to `0.0`. Scheduling by earliest deadline and shared upstream root saves every unit (`min z ≈ 0.760`).

### Compiling Logic, Chemistry, and Algorithms into Clockless Physical Dynamics

The positive-cone divisive law maps onto three physical and algorithmic domains, each with measurable resource costs and failure walls.

**Clockless ratiometric circuits (`theia-silicon`).** Positive-cone nodes match passive two-rail (`+1 V` / `0 V`) resistive dividers under idealized zero off-conductance ($G_{\text{off}} = 0$). Scaling all conductances together cancels out of the ratio. That yields common-mode invariance where fixed-threshold comparators fail under mismatch. Active shunt erasure still dissipates positive Joule heat (`4059/4208` normalized at tick 1 on a 2-node latch eraser). Idealized quiescent zero-current standby and thermodynamic erasure cost remain separate.

**Pre-genetic autocatalysis and mass-action enzymes (`theia-biophysics`).** Moving qualitative claims from hard-clipped or unnormalized monomial models into canonical divisive normalization can reverse the answer. At $g = 3/4, g_L = 1/2, m = 2$, a hard-clipped 2-wing polymer diamond locks at $1$, while canonical divisive kinetics contract ($F(1/2) = 3/7 < 1/2 \to 0$). Conversely, every positive-cone hypergraph compiles with zero quasi-steady-state residual into a conserved nonnegative enzyme pool ($E_{\text{free}} + E_{\text{cat}} + E_{\text{inh}} = 1$). Negative-sign edges cannot be realized by nonnegative enzyme catalysis without dual-rail encoding.

**Classical algorithms and control barriers (`theia-algorithms`).** Definite Horn-SAT, stratified Datalog, zero-`log(0)` Viterbi trellises, Pearl `do(X)` clamping, closed-form QP-free control safety barriers, TDMA turn-taking, gain-restored quorum trees, and idealized error-correcting decoders all instantiate inside the bounded substrate. Exact native costs appear whenever aggregate shunts exceed $m = 8$ (splitting into $\lceil d/8 \rceil$ parallel edges), clauses exceed arity $k = 3$ (requiring linear Tseitin splitting), or depth-$L$ quorum trees require physical latency $T = 2L - 1$.

## 3. How the THEIA Packages Are Organized

Each repository below stands on its own with independent exact-rational checks and Lean 4 formal proofs:

| Repository | Primary Questions Answered | Standalone Guide |
| :--- | :--- | :--- |
| **`theia`** (`theia-dynamics`) | Non-invasive readout, headroom cliffs, blind forest tomography, behavioral quotients, and counterfactual testing | [theia README](https://github.com/OperatorPhoenix/theia) |
| **`theia-silicon`** | Compiling bounded Python interlocks to clockless ratiometric circuits, ROBDD/CEGAR pruning, and behavioral Verilog parity | [theia-silicon README](https://github.com/OperatorPhoenix/theia-silicon) |
| **`theia-biophysics`** | Reconciling monomial, hard-clipped, and divisive pre-genetic kinetics; mass-action CRN compilation; ecology, contagion, homeostasis | [theia-biophysics README](https://github.com/OperatorPhoenix/theia-biophysics) |
| **`theia-algorithms`** | Ten certified algorithm, coding, control-barrier, and idealized analog/QEC families with independent exact oracles | [theia-algorithms README](https://github.com/OperatorPhoenix/theia-algorithms) |
| **`theia-communities`** | Zero-text organizational fragility diagnostics, Braess bottlenecks, and exact vs. heuristic multi-organ repair scheduling | [theia-communities README](https://github.com/OperatorPhoenix/theia-communities) |
| **`theia-swarms`** | Multi-channel discrepancy detection, anti-monoculture quorums, and blast-radius-proportional timelock swarm governance | [theia-swarms README](https://github.com/OperatorPhoenix/theia-swarms) |

## 4. Honest Boundaries and Scope Limits

All quiescent `"0.0 W"` standby theorems hold only at Level 1 (idealized zero off-conductance $G_{\text{off}} = 0$ and zero quiescent input $G_{\text{pos}} = 0$). Behavioral Verilog parity in `theia-silicon` is Level 3 behavioral verification alone; post-layout SPICE parasitics, CMOS subthreshold leakage, and physical cryogenic cooling budgets (Level 4) are not claimed.

Exact ROBDD bisimulation minimization is bounded by state-space and node budgets (`max_nodes = 200,000`). Larger controllers halt fail-closed as `bounded_incomplete`.

`theia-biophysics` proves deterministic discrete-time and quasi-steady-state (QSS) mass-action theorems. It does not claim equivalence to finite-copy stochastic master equations or wet-lab experimental proof. Finite ring-polymer folding counts (showing on an `11`-site ring that one folding shape covers `154` of `165` three-site combinations while two shapes cover all `165`) are proved only for `N = 11` and never generalized to other ring sizes.

Zero-text monitoring in `theia-communities` and `theia-swarms` is certified on controlled structural benchmarks and exact rational decision boundaries. On real-world human or agent logs, those diagnostics provide observational screening, not proven internal causal attribution.

## 5. Further Reading and Optional Software

- Cross-library guides: [Discoveries](../DISCOVERIES.md) · [Applications](../APPLICATIONS.md) · [Connections](../CONNECTIONS.md) · [Limitations & Counterexamples](../LIMITATIONS.md) · [Publications](../PUBLICATIONS.md) · [Reproducing Results](../REPRODUCING.md)
- Primary manuscripts: `P02` (Clockless Silicon Hardware & Algorithms), `P06` (Community Behavioral Veils & Swarm Governance), and `P07C` (Pre-Genetic Autocatalysis & Divisive Biophysics), introduced in [Publications](../PUBLICATIONS.md).
- Optional Python and Lean software: run every diagnostic offline without `torch` via `pip install arche-dynamics theia-dynamics` (`import theia_dynamics as theia`) and verify Lean proofs via `lake build Theia`. The core package also includes an optional offline visual walkthrough (`theia-dynamics start-here`) and interactive workbench (`theia-dynamics studio --workbench`).
