# P05B — Exact Economic Networks: Discrete-Cent Lattice Clearing Dichotomies, Exact Rational Cellular-Sheaf Hodge Decomposition, Conditional Provenance Auditing, and Cooperative Power Obstructions

> **Owning Package:** Layer 1 `economic-networks` (`github.com/OperatorPhoenix/economic-networks`, Lean 4 root `EconomicNetworks.*`, PyPI `economic-networks`, `import economic_networks`) atop Layer 0 `verification-kernel` (`VerificationKernel.*`)
> **Companion & Integrated Reports:** Specialized quantitative-economics, optimization, and social-choice manuscript paired with companion computer-arithmetic manuscript `P05A_exact_numerical_verification.md` (and cross-linked to Pillar V `P10_relational_agency_and_formal_interpretation_boundaries.md` for governance applications); both refine and specialize the unified Layer-0/Layer-1 architectural survey retained intact as `P05_exact_numerics_hodge_and_clearing.md`.
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Explanatory prose and this manuscript are licensed under `MITNC-1.1`. All accompanying software packages, Python distributions, and Lean 4 formalizations are licensed under `MITNC-1.1` (`LicenseRef-MITNC-1.1`).
> **Provenance:** Research questions, mathematical architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 formalizations and zero-`torch` exact-rational certifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, three standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Continuous financial clearing models, combinatorial Hodge rankings, and cooperative voting analyses break silently when deployed on discrete integer-cent settlement rails or evaluated through IEEE-754 floating-point linear algebra. Real-number Tarski fixed points can suffer an order-of-magnitude volume collapse under floor-cent rounding; truncated box iteration without an explicit obligation cap can return a greatest pre-fixed subsolution that strictly exceeds a genuinely existing discrete fixed point inside the very same box; `binary64` least-squares solvers (`np.linalg.lstsq`) both inflate small harmonic cycles by nearly two orders of magnitude under cancellation and mask genuinely frustrated cycles beneath heuristic $10^{-4}$ tolerances; and runtime audit certificates routinely conflate externally assumed premises with machine-verified theorems. We present **`economic-networks`** (`100` compiled Lean 4 modules, `1,576` primary declarations, `1,097` explicit primary theorems, `471` compiler auxiliaries, zero `sorry`), a standalone formal-and-executable verification package layered atop `verification-kernel`.

First, we formalize **discrete-cent Eisenberg–Noe clearing lattices** (`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks`), proving the exact Galois adjunction between real and cent-rounded operators (`cent_galoisConnection`, `galois_nary_zero_imprecision_iff`), cleanly separating the **arbitrary-box greatest pre-fixed subsolution dichotomy** (`eisenbergNoe_discrete_clearing_dichotomy`) from the **obligation-capped (`hcap`) discrete fixed-point dichotomy** (`eisenbergNoe_obligation_cap_clearing_dichotomy`), exhibiting both the compiled **$10\times$ `twoBankRoundingNet` collapse** (`(1/19, 9/190)` vs. `(1¢, 0¢)`) and a sharp 3-bank **`[0, 2] × [0, 2] × [0, 1]` `hcap`-violated separation** where synchronous iteration halts at the greatest pre-fixed subsolution `(2, 2, 1)` while the strictly smaller exact fixed point `(1, 1, 1)` coexists in the same box, alongside exact `threeBankNet` convergence (`(280¢, 210¢, 140¢)`) and SHA-256 model-bound resumable checkpointing (`[25, 25]`). Second, we formalize **exact rational cellular-sheaf and conductance-weighted Onsager Hodge decomposition** (`sheaf_hodge_decomposition`, `weighted_hodge_pythagorean`, `conductance_weighted_cutset_entropy_amplification`), defeating both catastrophic cancellation (`1/3` exact vs. `33.0` `lstsq` `99×` blowup on $[2^{54}, 1, -2^{54}]$) and heuristic $10^{-4}$ tolerance masking (`3/400000000` exact vs. $\|\omega_{\text{harm}}\|_2 \approx 8.66 \times 10^{-5} < 10^{-4}$), proving uniform **`3×`** (`9/1` vs. `3/1`) and heterogeneous **`7×`** (`cutset = [2]`, $h_L = (4, 2, 1)$, `196/1` vs. `28/1`) cutset amplification strictly guarded by zero outside-cutset residual (`hobs0`). Third, we establish **conditional Semantic `C14` v3 assumed-premise provenance** (`economic_networks.certificates`) distinguishing five provenance classes (`verified`, `inherited`, `assumed`, `unresolved`, `refuted`) with mandatory `assumption_tag` and `assumption_description`, emitting `certificate_status = "conditional"` and enforcing fail-closed refusal against promoting `"assumed"` premises into `"exact"` or `"verified"` receipts. Fourth, we close **cost-holonomy FX arbitrage duality** (`cbb_iff_dissipative_decomp`), **exact $(m, n)$ two-bloc Shapley pivotality maxima** (`exact_shuffle_grid_maximum`: `3/5` at `(3, 3)`, `5/7` at `(3, 4)`/`(4, 4)`, `5/6` at `(5, 5)`), **four-way non-scalarizability of five-signal council governance**, and the **Birkhoff 2D integrality versus 3D matching `8 < 9` Cruse half-vertex wall**.

---

## 1. Introduction and Research Question

### 1.1 Four Structural Breakdowns in Quantitative Economic Networks

Quantitative systemic-risk engines, network-flow arbiters, and collective-decision audits depend on mathematical theorems originally formulated over exact real numbers and idealized complete observations. Four recurring breakdowns undermine those guarantees in operational software:

1. **Continuous-to-Discrete Lattice Collapse and Subsolution Aliasing:** Eisenberg and Noe's (2001) classical clearing theorem guarantees a greatest clearing fixed point $p^* \in [0, \bar{p}]$ via Tarski's theorem over $\mathbb{R}_{\ge 0}^n$. Actual interbank ledgers settle in discrete integer cents $\frac{1}{100}\mathbb{Z}_{\ge 0}^n$ under conservative floor rounding (a bank cannot pay fractional cents it lacks). Floor rounding can collapse positive continuous liquidity by an order of magnitude—and when descending iteration runs inside a truncated box $[\ell, u]$ violating the obligation cap $\bar{p} \le \mathrm{centVal}(u)$, the greatest pre-fixed subsolution can strictly exceed a genuinely existing fixed point inside the very same box.
2. **Floating-Point Cancellation and Tolerance Masking in Hodge Decompositions:** Computing discrete Hodge projections or Kirchhoff / Onsager cycle residuals via standard `binary64` least-squares (`np.linalg.lstsq`) fails from *both* directions: large conservative potentials beside a small cycle produce massive cancellation blowup (`99×` inflation on $[2^{54}, 1, -2^{54}]$), while modest harmonic cycles with $\|\omega_{\text{harm}}\|_2 \approx 8.66 \times 10^{-5}$ vanish silently beneath a $10^{-4}$ floating-point tolerance—certifying a genuinely non-equilibrium, $3\times$-amplifying frustrated cycle as conservative.
3. **Unchecked Cutset Preconditions and Silent Assumption Promotion:** Cutset entropy amplification bounds ($\|h\|_W^4 / \|h_S\|_W^2$) are valid strictly under zero outside-cutset residual (`hobs0`), and clearing fixed-point guarantees require obligation capping (`hcap`). Audit pipelines that lack an explicit provenance distinction between *machine-verified*, *externally assumed*, *unresolved*, and *refuted* premises either crash unnecessarily on conditional analyses or dangerously promote assumed premises into unconditional `"exact"` certificates.
4. **Scalarization Blindness and Combinatorial Power Surprises:** Compressing multi-signal voting or bilateral coalitions into scalar indices hides five-signal governance non-scalarizability, underestimates how much Shapley pivotality a zero-solo-payoff losing bloc can command (`3/5` at `3v3`, `5/7` at `3v4`/`4v4`, `5/6` at `5v5`), and overlooks the sharp `8 < 9` integrality break separating 2D Birkhoff matching from 3D triply-stochastic matching.

### 1.2 Research Question and Relationship to `P05` / `P05A`

> **Research Question:** *How can we formalize and execute exact-rational verification for discrete-cent clearing networks, conductance-weighted cellular-sheaf Hodge decompositions, cost-holonomy arbitrage duality, and cooperative/social-choice obstructions—so that continuous-vs-discrete gaps, `hcap`/`hobs0` preconditions, cancellation/tolerance traps, and externally assumed premises are tracked fail-closed in Lean 4 and canonical SHA-256 receipts?*

**Relationship to Integrated Report `P05` and Companion Manuscript `P05A`:** The unified architectural report `P05_exact_numerics_hodge_and_clearing.md` remains intact as a first-class public reference demonstrating how Layer-0 `verification-kernel` and Layer-1 `exact-numerics` + `economic-networks` share a single order-theoretic spine (`galois_nary_box_dichotomy_complete`). For specialist external peer review (Management Science, Mathematical Programming, EC, SODA), the present manuscript **`P05B`** delivers the complete, self-contained economic-networks paper—incorporating the 3-bank `[0, 2] × [0, 2] × [0, 1]` `(2, 2, 1)` vs. `(1, 1, 1)` clearing counterexample, the $10^{-4}$ Hodge float-tolerance counterexample, and conditional Semantic `C14` v3 assumed-premise provenance—paired with companion computer-arithmetic manuscript **`P05A_exact_numerical_verification.md`**.

---

## 2. Discrete-Cent Eisenberg–Noe Lattice Clearing Dichotomies

### 2.1 Galois Rounding Adjunction and Pre-Fixed Subsolutions vs. Obligation-Capped Fixed Points

Consider a clearing network of $n$ institutions specified by nominal obligations $\bar{p} \in \mathbb{R}_{\ge 0}^n$, non-negative external operating cash $e \in \mathbb{R}_{\ge 0}^n$, and a column-substochastic relative liability matrix $\Pi \in \mathbb{R}_{\ge 0}^{n \times n}$ ($\sum_i \Pi_{ij} \le 1$, zero diagonal). The continuous Eisenberg–Noe operator $\Phi : [0, \bar{p}] \to [0, \bar{p}]$ is:
$$\Phi_i(p) := \min\!\left(\bar{p}_i,\; e_i + \sum_{j=1}^n \Pi_{ij}\, p_j\right).$$

On discrete integer-cent rails $k \in \mathbb{Z}_{\ge 0}^n$, define exact valuation $\mathrm{centVal}(k_i) := k_i / 100$, conservative floor rounding $\mathrm{centFloor}(x) := \lfloor 100 x \rfloor$, and the discrete clearing operator:
$$\Phi_{\text{cent}}(k) := \mathrm{centFloor}\!\left(\Phi(\mathrm{centVal}(k))\right).$$

`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks` proves four structural theorems governing $\Phi_{\text{cent}}$:

1. **Exact Galois Rounding Adjunction (`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.cent_galoisConnection`, `EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.eisenbergNoeOp_monotone`):** For all $k \in \mathbb{Z}$ and $x \in \mathbb{R}$, $k \le \mathrm{centFloor}(x) \iff \mathrm{centVal}(k) \le x$. Consequently, $\Phi_{\text{cent}}$ is monotone on the integer-cent lattice.
2. **Zero Transfer Imprecision on Grid Subsolutions (`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.galois_nary_real_feasible_iff_lattice_feasible`, `EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.galois_nary_greatest_real_iff_greatest_lattice`, `EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.galois_nary_zero_imprecision_iff`):** For any integer-cent grid point $r \in \mathbb{Z}_{\ge 0}^n$,
   $$\bigl(\forall i,\; \mathrm{centVal}(r_i) \le \Phi(\mathrm{centVal}(r))_i\bigr) \;\Longleftrightarrow\; \bigl(\forall i,\; r_i \le \Phi_{\text{cent}}(r)_i\bigr),$$
   and greatest feasible real-grid subsolutions coincide identically with greatest feasible lattice subsolutions. *(Scope Guard: zero transfer imprecision equates the real and rounded **grid subsolution predicates** on discrete cent vectors $r$; it does **not** equate the continuous real clearing fixed point $p^* \in \mathbb{R}^n$ with the discrete-cent clearing vector!)*
3. **Arbitrary-Box Pre-Fixed Subsolution Dichotomy (`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.eisenbergNoe_discrete_clearing_dichotomy`, `EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.galois_nary_prefixed_clearing_dichotomy`):** Over any finite integer-cent box $[\ell, u]$, reusing the shared `EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.galois_nary_box_dichotomy_complete` engine (`P05A` §5), synchronous descending iteration $\mathrm{stepSync}(k) := \min(u, \Phi_{\text{cent}}(k))$ initialized at $u$ decides exhaustively between:
   - existence of a **greatest feasible pre-fixed subsolution** $r^* \in [\ell, u]$ satisfying $r^* \le \Phi_{\text{cent}}(r^*)$ (attained at the box horizon, `EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.stepSync_fixed_at_box_horizon`), or
   - a finite counterexample replay dropping strictly below $\ell$.
4. **Obligation-Capped (`hcap`) Exact Fixed-Point Dichotomy (`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.eisenbergNoe_obligation_cap_clearing_dichotomy`):** Whenever the upper box wall dominates nominal obligations—
   $$\mathtt{hcap}: \qquad \forall i,\quad \bar{p}_i \le \mathrm{centVal}(u_i),$$
   —every output satisfies $\Phi_{\text{cent}}(k) \le \mathrm{centFloor}(\bar{p}) \le u$, so $\mathrm{stepSync}$ coincides identically with pure iteration $\Phi_{\text{cent}}^{[t]}(u)$ and the feasible branch certifies an **exact discrete clearing fixed point** $\Phi_{\text{cent}}(r^*) = r^*$.

Executable `economic_networks.certificates.certify_clearing_with_vk` exposes all three propositions explicitly: `greatest_subsolution_feasibility`, `fixed_point_existence` (exhaustive subbox search up to `max_exhaustive_box_cells`), and `obligation_capped_fixed_point` (requiring `hcap`).

### 2.2 Three Sharp Clearing Counterexamples and Resumable Checkpointing

#### Counterexample 1 — Compiled Lean `twoBankRoundingNet` $10\times$ Volume Collapse (`EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.twoBank_continuous_vs_discrete_separation_witness`)
Set $n = 2$, nominal obligations $\bar{p} = (\$1.00, \$1.00)$, external cash $e = (\$0.01, \$0.00)$, and symmetric liabilities $\Pi_{01} = \Pi_{10} = 9/10$:
- **Continuous Clearing Vector ($\mathbb{R}$):** Solving $p_0 = 1/100 + (9/10)p_1$ and $p_1 = (9/10)p_0$ yields
  $$p_0^* = \frac{1}{19} \approx 5.263\text{¢}, \qquad p_1^* = \frac{9}{190} \approx 4.737\text{¢}, \qquad p_0^* + p_1^* = \frac{1}{10} = 10\text{¢}.$$
- **Tight-Box Infeasibility:** On $[(5\text{¢}, 4\text{¢}), (100\text{¢}, 100\text{¢})]$ bracketing $p^*$, **zero discrete-cent clearing vectors exist**: descending from $(6\text{¢}, 5\text{¢})$ yields $(5, 5) \to (5, 4) \to (4, 4)$ in 3 steps, breaching the lower wall $(5\text{¢}, 4\text{¢})$ (`INFEASIBLE`).
- **Full-Box $10\times$ Collapse:** On $[(0\text{¢}, 0\text{¢}), (100\text{¢}, 100\text{¢})]$ (`hcap` holds), iteration terminates at **`(1¢, 0¢)`**—a **$10\times$ total clearing collapse** ($90\%$ systemic volume loss solely from floor-cent quantization), verified verbatim by `certify_clearing_with_vk` (`greatest_cents = [1, 0]`).

#### Counterexample 2 — `hcap`-Violated Box Splitting Subsolution from Fixed Point (`[0, 1]^2` vs. `[0, 2] × [0, 2] × [0, 1]`)
Relaxing `hcap` separates `eisenbergNoe_discrete_clearing_dichotomy` from `eisenbergNoe_obligation_cap_clearing_dichotomy` in two progressively sharper ways:

1. **Zero Fixed Points Inside Box (`[0, 1]^2`):** With $\bar{p} = (\$2, \$2)$, $e = (\$0.01, \$0.01)$, $\Pi = [[0, 1], [1, 0]]$ on $[0, 1]^2$ cents (`hcap` fails: $\$2.00 > \$0.01$), `greatest_subsolution_feasibility` holds at `[1, 1]` ($\Phi_{\text{cent}}(1, 1) = (2, 2) \ge (1, 1)$), `fixed_point_existence` returns `holds = False` (`infeasible_proven_by_exhaustive_subbox_search`), and `obligation_capped_fixed_point` fails closed as `bounded_incomplete` (`hcap`).
2. **Coexisting Strictly Smaller Fixed Point Inside the Same Box (`[0, 2] × [0, 2] × [0, 1]`, `(2, 2, 1)` vs. `(1, 1, 1)`):** Even when a genuine discrete fixed point *does* exist inside the box, violating `hcap` still decouples descending iteration from fixed-point attainment. Take $n = 3$ banks with $\bar{p} = (\$0.02, \$0.02, \$0.02)$, $e = (\$0.005, \$0.005, \$0.00)$, and symmetric column-stochastic liabilities
   $$\Pi = \begin{pmatrix} 0 & 1/2 & 1/2 \\ 1/2 & 0 & 1/2 \\ 1/2 & 1/2 & 0 \end{pmatrix}$$
   on the `18`-cell box $[\ell, u] = [0, 2] \times [0, 2] \times [0, 1]$ cents (`hcap` fails strictly on Bank 2 because $\bar{p}_2 = 2\text{¢} > 1\text{¢} = u_2$):
   - At $u = (2, 2, 1)$: $\Phi_0 = \min(2, 0.5 + 1 + 0.5) = 2$, $\Phi_1 = 2$, and $\Phi_2 = \min(2, 0 + 1 + 1) = 2 > 1$. Hence $\Phi_{\text{cent}}(2, 2, 1) = (2, 2, 2) \ge (2, 2, 1)$, so $\mathrm{stepSync}(2, 2, 1) = \min((2, 2, 1), (2, 2, 2)) = (2, 2, 1)$ halts immediately at the **greatest pre-fixed subsolution `(2, 2, 1)`** (NOT a fixed point!).
   - Checking $(2, 1, 1)$ and $(1, 2, 1)$ gives $\Phi_{\text{cent}, 0}(2, 1, 1) = \lfloor 1.5 \rfloor = 1 \neq 2$ and $\Phi_{\text{cent}, 1}(1, 2, 1) = 1 \neq 2$.
   - At **`(1, 1, 1)`**: $\Phi_{\text{cent}, 0} = \lfloor 0.5 + 0.5 + 0.5 \rfloor = 1$, $\Phi_{\text{cent}, 1} = 1$, $\Phi_{\text{cent}, 2} = \lfloor 0 + 0.5 + 0.5 \rfloor = 1$, so **`(1, 1, 1)` is the greatest exact discrete fixed point inside $[0, 2] \times [0, 2] \times [0, 1]$**—strictly below `(2, 2, 1)`!
   - Live execution of `certify_clearing_with_vk` across all three propositions certifies `greatest_subsolution_cents = [2, 2, 1]` (`exact_discrete_fixed_point = False`), `fixed_point_witness_cents = [1, 1, 1]` (`verified_witness_via_finite_subbox_search`, `subbox_cell_count = 18`), and withholds `obligation_capped_fixed_point` fail-closed as `bounded_incomplete`.

#### Witness 3 — `threeBankNet` `(280¢, 210¢, 140¢)` and Model-Digest Resumable Checkpointing
In compiled Lean, `EconomicNetworks.SelfReference.DiscreteLatticeClearingNetworks.threeBank_exact_discrete_clearing_witness` certifies exact convergence of `threeBankNet` to `(280¢, 210¢, 140¢)`. For long descending cascades, `economic_networks.distant_field_bridges.certify_discrete_cent_clearing_resumable` binds every checkpoint to a canonical SHA-256 `model_sha256`: on `p_bar = [1, 1]`, `ext = [1/10, 1/10]`, `liab = [[0, 3/5], [3/5, 0]]`, full execution converges from `[100, 100]` to **`[25, 25]` cents**; pausing via `stop_after_steps = 1` emits `status = "CHECKPOINT"`, `certificate_status = "bounded_incomplete"`, resuming to bit-identical `[25, 25]` cents while rejecting any checkpoint whose `model_sha256` has been mutated.

---

## 3. Exact Rational Cellular-Sheaf and Conductance-Weighted Onsager Hodge Decomposition

### 3.1 Formal Cellular-Sheaf Hodge and Onsager Cutset Amplification Theorems

Let $\mathcal{F}$ be a finite cellular sheaf over an oriented graph $G = (V, E)$ with coboundary operator $\delta_0 : C^0(G; \mathcal{F}) \to C^1(G; \mathcal{F})$ and positive diagonal edge conductances $L = \mathrm{diag}(L_e)$ ($L_e > 0$), inducing the Onsager inner product $\langle f, g \rangle_L := \sum_{e \in E} L_e \langle f_e, g_e \rangle$.

- **Cellular-Sheaf Hodge Decomposition (`EconomicNetworks.Foundations.CellularSheafObstruction.sheaf_hodge_decomposition`, `EconomicNetworks.Foundations.CellularSheafObstruction.sheaf_hodge_min_l2`, `EconomicNetworks.Foundations.CellularSheafObstruction.finrank_H1_eq_finrank_harmonic1`):** Every 1-cochain $\omega \in C^1(G; \mathcal{F})$ splits uniquely and orthogonally as $\omega = \delta_0 \phi^* \oplus \omega_{\text{harm}}$ with $\delta_0^* \omega_{\text{harm}} = 0$, $\dim H^1(G; \mathcal{F}) = \dim \ker(\delta_0^*)$, and $\phi^*$ globally minimizing $\|\omega - \delta_0 \phi\|_2^2$.
- **Conductance-Weighted Onsager Pythagorean Identity (`EconomicNetworks.Hodge.ConductanceWeightedCRNHodge.weighted_hodge_pythagorean`):** Under conductances $L > 0$, letting $h_L \in \ker(\delta_0^\top L)$ be the $L$-orthogonal harmonic component:
  $$\|\omega\|_L^2 = \|\delta_0 \phi^*\|_L^2 + \|h_L\|_L^2.$$
- **Conductance-Weighted Cutset Entropy Amplification (`EconomicNetworks.Hodge.ConductanceWeightedCRNHodge.conductance_weighted_cutset_entropy_amplification`, `EconomicNetworks.Hodge.ConductanceWeightedCRNHodge.witness3_uniform_crn_exact_3x`, `EconomicNetworks.Hodge.ConductanceWeightedCRNHodge.witness3_heterogeneous_crn_cutset_and_cycle`):** Suppose a monitoring boundary suppresses a cutset $S \subset E$ and fits a potential $\phi_{\text{supp}}$ achieving **exact zero observed residual outside $S$**:
  $$\mathtt{hobs0}: \qquad \forall e \notin S,\quad (\delta_0 \phi_{\text{supp}})_e = \omega_e.$$
  Let $r := \omega - \delta_0 \phi_{\text{supp}}$. Because $\langle h_L, \delta_0 \phi_{\text{supp}} \rangle_L = 0$ and $r_e = 0$ for $e \notin S$, we have $\|h_L\|_L^2 = \langle h_L, r \rangle_L = \langle (h_L)_S, r_S \rangle_L$. By weighted Cauchy–Schwarz on $S$:
  $$\|h_L\|_L^4 \le \|(h_L)_S\|_L^2 \cdot \|r\|_L^2 \implies \mathrm{EPR}_{\text{housekeeping}} := \|r\|_L^2 \ge \frac{\|h_L\|_L^4}{\|(h_L)_S\|_L^2}.$$
  - **Uniform 3-Cycle Witness (`witness3_uniform_crn_exact_3x`):** With $L = \omega = (1, 1, 1)$ and `cutset = [0]`, $h_L = (1, 1, 1)$, $\|h_L\|_L^2 = 3/1$, $\|(h_L)_S\|_L^2 = 1/1$, and global housekeeping EPR $= 9/1$—exact **`3×`** amplification.
  - **Heterogeneous 3-Cycle Witness (`witness3_heterogeneous_crn_cutset_and_cycle`):** With $L = (1, 2, 4)$ and $\omega = (1, 2, 4)$, the Kirchhoff-weighted harmonic vector is $h_L = (4, 2, 1)$ (since $L_0 h_0 = L_1 h_1 = L_2 h_2 = 4$, satisfying $\delta_0^\top L h_L = 0$ and cycle sum $4 + 2 + 1 = 7 = 1 + 2 + 4$). Total harmonic energy is $\|h_L\|_L^2 = 1 \cdot 4^2 + 2 \cdot 2^2 + 4 \cdot 1^2 = 28/1$. Suppressing the fast edge **`cutset = [2]`** ($L_2 = 4$, $\|(h_L)_{\{2\}}\|_L^2 = 4 \cdot 1^2 = 4/1$) concentrates housekeeping EPR $= 28^2 / 4 = \mathbf{196/1}$, an exact **`7×`** amplification! By contrast, suppressing the slow edge `cutset = [0]` ($L_0 = 1$, $\|(h_L)_{\{0\}}\|_L^2 = 16/1$) yields only `49/1` $= (7/4)\times$.
  - **Fail-Closed `hobs0` Withholding:** Whenever `hobs0` fails (for instance, `cutset = []` on a frustrated cycle), `certify_crn_cutset_with_vk` withholds the amplification bound fail-closed as `certificate_status = "bounded_incomplete"` (`crn_hypothesis_failed:hobs0`).

### 3.2 Defeating Two Opposite Floating-Point Failure Modes: `99×` Cancellation Blowup and $10^{-4}$ Tolerance Masking

Replacing `binary64` least-squares (`np.linalg.lstsq`) with exact `Fraction` Gauss–Jordan elimination eliminates **both** catastrophic false positives and silent false negatives:

1. **False Positive via Catastrophic Cancellation (`[2^54, 1, -2^54]`):** On the oriented 3-cycle with $\omega = (2^{54}, 1, -2^{54})^\top$, $\ker(B^\top) = \mathrm{span}\{(1, 1, 1)^\top\}$, so the exact harmonic vector is $\omega_{\text{harm}} = (1/3, 1/3, 1/3)^\top$ with exact harmonic energy $\|\omega_{\text{harm}}\|_2^2 = \mathbf{1/3}$ and exact gauge-fixed potential $\phi^* = (-2^{54}, -2/3, 0)^\top$ (`pythagorean_err = 0`). Standard `binary64` `np.linalg.lstsq` loses the trailing $1$ beneath $2^{54}$ (`ulp(2^54) = 4.0`), returning `[4.0, 1.0, -4.0]` and harmonic energy **`33.0`**—a **`99×` (`+9800%`) inflation**.
2. **False Negative via Heuristic $10^{-4}$ Tolerance Masking (`[1/20000, 1/20000, 1/20000]`):** Consider the same unit-conductance 3-cycle with modest cyclic affinity $\omega = (1/20000,\, 1/20000,\, 1/20000)^\top$ and `cutset = [0]`:
   - Any floating-point Hodge pipeline applying an `L2` tolerance of $10^{-4}$ measures $\|\omega_{\text{harm}}\|_2 = \sqrt{3}/20000 \approx \mathbf{8.660 \times 10^{-5} < 10^{-4}}$ (and squared norm $\|\omega_{\text{harm}}\|_2^2 = 7.5 \times 10^{-9} \ll 10^{-4}$), **silently misclassifying a genuinely frustrated non-equilibrium cycle ($H^1 \neq 0$) as detailed-balanced ($\omega_{\text{harm}} = 0$)**.
   - Exact `Fraction` Gauss–Jordan (`certify_crn_cutset_with_vk`) certifies `harmonic_norm_sq = 3/400000000`, `cutset_weighted_energy = 1/400000000`, `housekeeping_epr = 9/400000000` (exact **`3×`** amplification preserved identically at arbitrarily small rational scales!), `pythagorean_err = 0/1`, `kcl_residual_sq = 0/1`, `holds = True`.
3. **API Float-Summary Boundary Disclosure:** Inside `economic_networks.council_sheaf`, `certify_sheaf_hodge` solves the normal equations in exact `Fraction` arithmetic but projects its `SheafHodgeCert` dataclass summaries to Python `float` (so extreme scales such as $[2^{-600}, 2^{-600}, 2^{-600}]$ or $[10^{200}, 10^{200}, 10^{200}]$ underflow to `0.0` or saturate near `1.80e308` if inspected only via float fields), whereas `certify_crn_cutset_with_vk` serializes and SHA-256-hashes exact rational `"p/q"` strings directly.

---

## 4. Cost-Holonomy FX Duality, $(m, n)$ Two-Bloc Shapley Pivotality, Non-Scalar Governance, and 3D Matching Walls

### 4.1 Cost-Holonomy Arbitrage Duality and Downstream Exact Multiplicative FTAP
In `EconomicNetworks.Hodge.CostHolonomyAndArbitrage`, `EconomicNetworks.Hodge.CostHolonomyAndArbitrage.cbb_iff_dissipative_decomp` and `EconomicNetworks.Hodge.CostHolonomyAndArbitrage.cbb_zero_dissipation_iff_exact` prove that a directed cost or exchange-rate network satisfies the cyclic budget bound (zero arbitrage) **if and only if** it admits a nonnegative dissipative decomposition (respectively, an exact conservative vertex potential when cycle holonomy vanishes identically). In floating-point foreign-exchange auditing, converting rates $R_{ij} > 0$ into log-weights $-\log(R_{ij})$ fails silently on $R_{01} = 1 + 2^{-54},\; R_{12} = R_{20} = 1$, because `float64(1 + 2^-54) == 1.0` and `math.log(1.0) == 0.0`. The executable exact-`Fraction` multiplicative Bellman–Ford certifier eliminating logarithmic cancellation (`certify_fx_log_ftap`) ships downstream in Layer-2 `relic-lenses` (`relic_lenses.relic_cross_field_cert.certify_fx_log_ftap`, documented in companion `P10`), cleanly separating Layer-1 formal holonomy duality from Layer-2 cross-field runtime lenses.

### 4.2 Exact $(m, n)$ Two-Bloc Shapley Pivotality and Bounded-Synergy Conditional Intervals
Partition players into a zero-solo-payoff underdog bloc $A$ ($|A| = m > 0$, $v(S) = 0$ for all $S \subseteq A$) and a united majority bloc $B$ ($|B| = n > 0$, $v(B) = 1$). Across all `[0, 1]`-valued monotone cooperative games on $A \cup B$, `EconomicNetworks.Hodge.TwoBlocPivotality.exact_shuffle_grid_maximum` (via `EconomicNetworks.Hodge.TwoBlocPivotality.centralCount_eq_interiorMass` and `EconomicNetworks.Hodge.TwoBlocPivotality.exact_grid_increment_endpoint`) proves the exact closed-form discrete shuffle-grid maximum share attainable by $A$:
$$\max_{v} \sum_{i \in A} \phi_i(v) \;=\; \frac{\mathrm{centralCount}(m, n)}{\binom{m + n}{m}} \;=\; 1 - \frac{\binom{n + \lfloor (m-1)/2 \rfloor}{n} + \binom{n + m - 1 - \lfloor (m-1)/2 \rfloor}{n}}{\binom{m + n}{m}}.$$

Evaluating this exact binomial formula exposes why bloc sizes $(m, n)$ must always be stated explicitly:
- At **$(m, n) = (3, 3)$**: $\frac{12}{20} = \mathbf{3/5}$ (`60.0%`);
- At **$(m, n) = (3, 4)$**: $\frac{25}{35} = \mathbf{5/7}$ (`71.43%`);
- At **$(m, n) = (4, 4)$**: $\frac{50}{70} = \mathbf{5/7}$ (`71.43%`);
- At **$(m, n) = (5, 5)$**: $\frac{210}{252} = \mathbf{5/6}$ (`83.33%`).

For partially observed cooperative games with bounded synergy widths, `EconomicNetworks.Hodge.BoundedShapleyQueryDesign.conditional_error_bound` (certified at runtime via `certify_shapley_interval_with_vk`) encloses exact Shapley differences in rational intervals without enumerating all $2^N$ coalitions.

### 4.3 Five-Signal Governance Non-Scalarizability and the Birkhoff vs. 3D Matching `8 < 9` Wall
1. **Four-Way Non-Scalarizability of Five-Signal Council Governance (`EconomicNetworks.SelfReference.FederationSheafEpistemics.governance_no_convex_fiber_weighted_scalarization`):** Any council recognizing five epistemic signals (`endorse`, `abstention`, `dissent`, `unheardSilence`, `vacancy`) cannot represent its four-way decision partition (`enact`, `deliberate`, `veto`, `quorum_failure`) by any convex fiber-weighted scalar threshold; `certify_governance_obstruction_with_vk` certifies concrete convex-hull intrusion witnesses over exact rationals.
2. **Birkhoff 2D Integrality vs. 3D Matching `8 < 9` Cruse Half-Vertex Wall (`EconomicNetworks.Hodge.BirkhoffIntegralityAnd3DMatchingWall`):** While every extreme point of the 2D doubly-stochastic Birkhoff polytope is integral (`EconomicNetworks.Hodge.BirkhoffIntegralityAnd3DMatchingWall.birkhoff_extreme_point_zero_one`), 3D triply-stochastic arrays admit fractional half-vertices (`EconomicNetworks.Hodge.BirkhoffIntegralityAnd3DMatchingWall.cruseHalfVertex_isTriplyStochastic`) producing an exact **`8 < 9`** integrality gap (`EconomicNetworks.Hodge.BirkhoffIntegralityAnd3DMatchingWall.cruseHalfVertex_integrality_gap_eight_lt_nine`), paired with the exact Hall-type characterization of strict-plurality ballot attainability (`EconomicNetworks.Hodge.BirkhoffIntegralityAnd3DMatchingWall.attainable_strict_plurality_iff`, certified via `certify_ballot_plurality_with_vk`).

---

## 5. Conditional Semantic `C14` v3 Assumed-Premise Provenance

In practical systemic-risk and thermodynamic audits, analysts frequently must evaluate a theorem conditionally—for example, computing the exact `3×` CRN cutset bound *assuming* unmonitored outside-cutset edges carry zero residual (`hobs0`), while forbidding that conditional analysis from ever masquerading as an unconditionally verified `"exact"` certificate.

`economic_networks.certificates` implements full **five-class Semantic `C14` v3 provenance auditing** inside `_make_theorem_applicability`, `_validate_theorem_applicability_struct`, `_check_algebraic_tier_guard`, `certify_crn_cutset_with_vk(..., assumed_premises=...)`, and `certify_conditional_bundle_with_vk`:

1. **Five Disjoint Provenance Classes (`VALID_PROVENANCE_CLASSES`):** Every hypothesis entry carries an explicit `provenance_class` $\in \{\mathtt{verified}, \mathtt{inherited}, \mathtt{assumed}, \mathtt{unresolved}, \mathtt{refuted}\}$. Classes `verified`, `inherited`, and `assumed` require strict Boolean `satisfied = True`, whereas `unresolved` and `refuted` require `satisfied = False` (`TA-PROV-SAT-CONFLICT`).
2. **Mandatory Assumption Metadata & Ledger:** Any `"assumed"` premise *must* supply non-empty `assumption_tag` and `assumption_description` (`TA-ASSUMPTION-META`), automatically populating `assumptions_ledger` and appending a human-readable discharge obligation to `required_interpretation_obligations`.
3. **Strict Conditional Status Isolation (`CONDITIONAL-EXACT-FORBIDDEN`):** Whenever `assumed_hypotheses` is non-empty (and no premise is `refuted` or `unresolved`), the certifier emits:
   - `certificate_status = "conditional"` (strictly separated from `"exact"` and `"bounded_incomplete"`),
   - `theorem_applicability["applicability_status"] = "conditionally_applicable"`,
   - `theorem_applicability["all_hypotheses_satisfied"] = True` alongside **`all_hypotheses_verified = False`**.
   Attempting to mutate `certificate_status` to `"exact"` or promote an `"assumed"` premise into `"verified"` is refused fail-closed by `verify_econ_receipt_integrity` (`EconRefusal: ECON[RECEIPT-OUTER-DRIFT]` / `ECON[CONDITIONAL-EXACT-FORBIDDEN]`). Multi-receipt composition via `compose_econ_receipts` (`ECON_COMPOSED_RECEIPT_SCHEMA`) carries the union of `assumptions_ledger` forward with zero silent promotion (`ECON[ASSUMPTION-PROMOTION-FORBIDDEN]`).
4. **Recursive Case-Folded Algebraic-Tier Overclaim Guard (`_check_algebraic_tier_guard`):** On `algebraic_identity` receipts (such as `conductance_weighted_cutset_entropy_amplification`), both emission and verification walk the entire nested summary tree recursively in case-folded form, raising `ECON[SEMANTIC-OVERCLAIM]` if any forbidden probabilistic-variance or empirical-generalization key or prose pattern is injected.

---

## 6. Live Computational Validation and Clean-Environment Reproducibility

Table 1 records exact live outputs verified directly from `economic-networks` (`0` PyTorch dependency, `0` floating-point least-squares tolerances, canonical SHA-256 verification passing on every receipt).

| Verification Case | Entrypoint / Lean Anchor | Input Witness | Status / Applicability | Exact Certified Output / Witness |
| :--- | :--- | :--- | :--- | :--- |
| **`twoBankRoundingNet` $10\times$ collapse** | `twoBank_continuous_vs_discrete_separation_witness`, `certify_clearing_with_vk` | $\bar{p}=(\$1,\$1), e=(\$0.01,\$0), \Pi=9/10$ | `exact` / `unconditionally_applicable` | Continuous $(1/19, 9/190)$ ($10\text{¢}$) $\to$ discrete **`[1, 0]`** (`1¢`, $10\times$ loss); tight box `[(5,4),(100,100)]` `INFEASIBLE` in 3 steps |
| **`[0, 1]^2` `hcap` split (0 fixed points)** | `certify_clearing_with_vk` (3 modes) | $\bar{p}=[2,2], e=[1/100,1/100], \Pi=[[0,1],[1,0]]$ on $[0,1]^2$ | `exact` (`True`) / `exact` (`False`) / `bounded_incomplete` | Subsolution `[1, 1]` exists; `0` fixed points in box; `obligation_capped_fixed_point` withheld (`hcap`) |
| **`[0,2]×[0,2]×[0,1]` `hcap` split (`(2,2,1)` vs `(1,1,1)`)** | `certify_clearing_with_vk` (3 modes) | $\bar{p}=(2\text{¢},2\text{¢},2\text{¢}), e=(0.5\text{¢},0.5\text{¢},0), \Pi=\frac{1}{2}(J-I)$ on $[0,2]\times[0,2]\times[0,1]$ | `exact` (`True`) / `exact` (`True`) / `bounded_incomplete` | Greatest subsolution **`[2, 2, 1]`** (not fixed point) strictly exceeds coexisting exact fixed point **`[1, 1, 1]`** (`18` cells); `hcap` withheld |
| **`threeBankNet` & `[25, 25]` checkpointing** | `threeBank_exact_discrete_clearing_witness`, `certify_discrete_cent_clearing_resumable` | `threeBankNet` (Lean); `p_bar=[1,1], ext=[1/10,1/10], liab=3/5` | Lean `0 sorry`; `CHECKPOINT` $\to$ `exact` | Lean `(280¢, 210¢, 140¢)`; resumable pause/resume yields bit-identical **`[25, 25]`**; tampered `model_sha256` rejected |
| **Cancellation blowup (`[2^54, 1, -2^54]`)** | `certify_sheaf_hodge` vs. `np.linalg.lstsq` | Oriented 3-cycle, $\omega = [2^{54}, 1, -2^{54}]$ | Exact `Fraction` vs. `binary64` | Exact **`1/3`** (`[1/3,1/3,1/3]`, `pyth=0`) vs. `lstsq` **`33.0`** (`99×` inflation) |
| **Heuristic $10^{-4}$ tolerance counterexample** | `certify_crn_cutset_with_vk` | Unit 3-cycle, $\omega = [1/20000]^3$, `cutset=[0]` | `exact` / `unconditionally_applicable` | Exact `harmonic_norm_sq = 3/400000000`, `housekeeping_epr = 9/400000000` (`3×`), where float $\|\omega_{\text{harm}}\|_2 \approx 8.66 \times 10^{-5} < 10^{-4}$ |
| **Uniform `3×` & heterogeneous `7×` CRN** | `witness3_uniform_crn_exact_3x`, `witness3_heterogeneous_crn_cutset_and_cycle` | $L=\omega=(1,1,1)$ `[0]`; $L=\omega=(1,2,4)$ `[2]` ($h_L=(4,2,1)$) | `exact` / `unconditionally_applicable` | Uniform `9/1` vs `3/1` (`3×`); heterogeneous **`196/1` vs `28/1` (`7×`)**; empty `cutset=[]` withheld (`hobs0`) |
| **Conditional `C14` assumed-premise provenance** | `certify_crn_cutset_with_vk(..., assumed_premises=...)` | Unit 3-cycle, `hobs0` assumed with tag + description | `conditional` / `conditionally_applicable` | `all_hypotheses_verified = False`, `assumed = ['hobs0']`; tamper to `certificate_status = 'exact'` rejected (`EconRefusal`) |
| **Two-bloc Shapley & 3D matching wall** | `exact_shuffle_grid_maximum`, `cruseHalfVertex_integrality_gap_eight_lt_nine` | $(m,n) \in \{(3,3),(3,4),(4,4),(5,5)\}$; Cruse 3D vertex | Lean `0 sorry` | Exact Shapley maxima **`3/5`**, **`5/7`**, **`5/7`**, **`5/6`**; exact **`8 < 9`** integrality gap |

*Table 1: Live verified Lean 4 and exact-rational Python validation matrix for `economic-networks`.*

### 6.1 Clean-Environment Reproducibility Commands (Python 3.10+)

All checks execute offline without PyTorch under Python 3.10-safe isolated flags (`-I -B -O -X utf8`; on Python 3.11+, `-I -P -B -O -X utf8` may additionally be used):

```bash
# 1. Compile standalone Lean 4 packages (0 sorry, 3 standard axioms)
lake build VerificationKernel --wfail
lake build EconomicNetworks --wfail

# 2. Install clean zero-torch Python packages (MITNC-1.1 (LicenseRef-MITNC-1.1), target release 2027-01-01)
pip install verification-kernel economic-networks

# 3. Run unit tests and reproduce clearing, Hodge, and conditional C14 witnesses
python -I -B -O -X utf8 -m unittest discover -s tests
python -I -B -O -X utf8 -c "
from fractions import Fraction
from economic_networks.certificates import (
    certify_clearing_with_vk,
    certify_crn_cutset_with_vk,
    verify_econ_receipt_integrity,
)
# [0,2]x[0,2]x[0,1] (2,2,1) vs (1,1,1) hcap-violated clearing witness
p_bar = [Fraction(2, 100), Fraction(2, 100), Fraction(2, 100)]
ext = [Fraction(1, 200), Fraction(1, 200), Fraction(0, 1)]
liab = [[0, Fraction(1,2), Fraction(1,2)], [Fraction(1,2), 0, Fraction(1,2)], [Fraction(1,2), Fraction(1,2), 0]]
c_sub = certify_clearing_with_vk(p_bar, ext, liab, [0,0,0], [2,2,1], proposition='greatest_subsolution_feasibility')
c_fp  = certify_clearing_with_vk(p_bar, ext, liab, [0,0,0], [2,2,1], proposition='fixed_point_existence')
# 10^-4 float-tolerance Hodge witness & conditional assumed-premise CRN witness
c_tol = certify_crn_cutset_with_vk(3, [(0,1),(1,2),(2,0)], [1,1,1], [Fraction(1,20000)]*3, [0])
c_cnd = certify_crn_cutset_with_vk(
    3, [(0,1),(1,2),(2,0)], [1,1,1], [1,1,1], [0],
    assumed_premises={'hobs0': {'assumption_tag': 'sensor_zero', 'assumption_description': 'External zero-residual assumption'}}
)
for c in (c_sub, c_fp, c_tol, c_cnd):
    verify_econ_receipt_integrity(c)
print('P05B_ALL_VERIFIED', c_sub['summary']['greatest_subsolution_cents'], c_fp['summary']['fixed_point_witness_cents'], c_tol['summary']['housekeeping_epr'], c_cnd['certificate_status'])
"
```

---

## 7. Prior-Art Positioning, Explicit Limitations, and Conclusion

### 7.1 Verified External Literature Positioning

Every external citation below is verified against primary bibliographic records (see the self-contained **References** section below and `REFERENCES.md`):

- **Financial Clearing Networks:** Eisenberg, L., & Noe, T. H. (2001), *Systemic Risk in Financial Systems* (*Management Science*, 47(2), 236–249, DOI: `10.1287/mnsc.47.2.236.9835`), establish continuous clearing-vector existence on monotone lattices via Tarski's fixed-point theorem. We formalize the exact discrete-cent Galois adjunction (`cent_galoisConnection`, `galois_nary_zero_imprecision_iff`), separate arbitrary-box pre-fixed subsolutions from `hcap` obligation-capped discrete fixed points (including the `[0, 2] × [0, 2] × [0, 1]` `(2, 2, 1)` vs. `(1, 1, 1)` separation and `10×` `twoBankRoundingNet` collapse), and certify resumable descending cascades bound to `model_sha256`.
- **Combinatorial Hodge Theory, Cellular Sheaves & Chemical Reaction Networks:** Jiang, X., Lim, L.-H., Yao, Y., & Ye, Y. (2011), *Statistical ranking and combinatorial Hodge theory* (*Mathematical Programming*, Series B, 127(1), 203–244, DOI: `10.1007/s10107-010-0419-x`); Hansen, J., & Ghrist, R. (2019), *Toward a spectral theory of cellular sheaves* (*Journal of Applied and Computational Topology*, 3(4), 315–358, DOI: `10.1007/s41468-019-00038-7`); Feinberg, M. (2019), *Foundations of Chemical Reaction Network Theory* (Springer, DOI: `10.1007/978-3-030-03858-8`). We contribute Lean 4 conductance-weighted Onsager CRN Hodge Pythagorean and `3×`/`7×` cutset-amplification laws strictly conditioned on `hobs0`, exact `Fraction` Gauss–Jordan solvers defeating both `99×` `[2^54, 1, -2^54]` cancellation blowup and $10^{-4}$ tolerance masking, and conditional Semantic `C14` v3 assumed-premise receipts.
- **Cooperative Game Theory:** Shapley, L. S. (1953), *A Value for n-Person Games* (*Contributions to the Theory of Games II*, Princeton University Press, pp. 307–317, DOI: `10.1515/9781400881970-018`), defines the Shapley value. We establish the exact $(m, n)$-parameterized losing-bloc shuffle-grid maximum $\mathrm{centralCount}(m, n)/\binom{m+n}{m}$ (`3/5` at `(3, 3)`, `5/7` at `(3, 4)`/`(4, 4)`, `5/6` at `(5, 5)`), bounded-synergy conditional intervals, and the Birkhoff-vs-3D-matching `8 < 9` Cruse half-vertex obstruction.

### 7.2 Explicit Limitations and Scope Boundaries

1. **Static Declared Ledgers vs. Empirical Market Forecasting:** Every clearing, Hodge, cost-holonomy, Shapley, and social-choice theorem in `economic-networks` certifies exact mathematical invariants on *declared static network ledgers and game structures*. Zero claims are made regarding empirical asset-price dynamics, macroeconomic equilibrium, or real-world electoral behavior.
2. **Mandatory Preconditions (`hcap`, `hobs0`) and Conditional Status Discipline:** Omitting `hcap` allows greatest pre-fixed subsolutions to exceed existing discrete fixed points (`[2, 2, 1]` vs. `[1, 1, 1]`), and omitting `hobs0` voids pure-cutset `3×`/`7×` amplification. Supplying `assumed_premises` produces a strictly isolated `certificate_status = "conditional"` receipt (`all_hypotheses_verified = False`) that requires external premise discharge and can never be promoted to `"exact"`.
3. **Exact-Rational Bit-Length Growth vs. Large Sparse Graphs:** Replacing `binary64` `np.linalg.lstsq` with exact `Fraction` Gauss–Jordan completely eliminates rounding and tolerance error, at the cost of rational bit-length growth on very large dense graphs; exact-certificate sparse iterative acceleration remains open engineering work.
4. **Cross-Package Runtime Placement (`certify_fx_log_ftap`) & Float Summary Fields:** Executable multiplicative FX arbitrage certification (`certify_fx_log_ftap`) lives downstream in Layer-2 `relic-lenses` (`P10`), not inside `economic-networks/src/`. Within `economic_networks.council_sheaf`, `certify_sheaf_hodge` projects extreme rational scales ($2^{-600}, 10^{200}$) to Python `float` summaries, whereas `certify_crn_cutset_with_vk` preserves exact `"p/q"` rational strings inside signed receipts.
5. **No Universal Runtime-Witness Overclaim:** Across `economic-networks` (`1,576` primary declarations, `1,097` explicit primary theorems, `471` compiler auxiliaries), algebraic helper lemmas do not each carry an individual Python test script; executable certifiers cover the core clearing, CRN/sheaf Hodge, Shapley interval, governance non-scalarizability, held-out oversight, and ballot-plurality decision theorems.

### 7.3 Conclusion

`economic-networks` closes four critical gaps separating real-number economic theory from exact, fail-closed computational verification: discrete-cent clearing collapse and `hcap` fixed-point separation (`[2, 2, 1]` vs. `[1, 1, 1]`, `10×` `twoBankRoundingNet`), zero-tolerance exact-rational cellular-sheaf and Onsager CRN Hodge decomposition (`3×` uniform, `7×` heterogeneous, immune to both `99×` cancellation blowup and $10^{-4}$ tolerance masking), five-class conditional Semantic `C14` v3 provenance auditing forbidding silent assumption promotion, and exact combinatorial walls across two-bloc Shapley pivotality, five-signal governance, and 3D matching. Together with `P05A_exact_numerical_verification.md` and integrated survey `P05_exact_numerics_hodge_and_clearing.md`, it completes an auditable, zero-`torch` Layer-0/Layer-1 mathematical verification foundation.

---

## 8. References

1. Patrick Cousot, & Radhia Cousot (1977). *Abstract interpretation: a unified lattice model for static analysis of programs by construction or approximation of fixpoints*. Conference Record of the Fourth Annual ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages (POPL '77), 238-252. `DOI: 10.1145/512950.512973`.
2. Larry Eisenberg, & Thomas H. Noe (2001). *Systemic Risk in Financial Systems*. Management Science, 47(2), 236-249. `DOI: 10.1287/mnsc.47.2.236.9835`.
3. Mahmood Ettehad, & Simon Foucart (2021). *Instances of Computational Optimal Recovery: Dealing with Observation Errors*. SIAM/ASA Journal on Uncertainty Quantification, 9, 1438-1456. `DOI: 10.1137/20M1328476`.
4. Martin Feinberg (2019). *Foundations of Chemical Reaction Network Theory*. Applied Mathematical Sciences, Vol. 202, Springer. `DOI: 10.1007/978-3-030-03858-8`.
5. Jakob Hansen, & Robert Ghrist (2019). *Toward a spectral theory of cellular sheaves*. Journal of Applied and Computational Topology, 3(4), 315-358. `DOI: 10.1007/s41468-019-00038-7`.
6. Xiaoye Jiang, Lek-Heng Lim, Yuan Yao, & Yinyu Ye (2011). *Statistical ranking and combinatorial Hodge theory*. Mathematical Programming, Series B, 127(1), 203-244. `DOI: 10.1007/s10107-010-0419-x`.
7. Lloyd S. Shapley (1953). *A Value for n-Person Games*. In H. W. Kuhn & A. W. Tucker (Eds.), Contributions to the Theory of Games II, Princeton University Press, pp. 307-317. `DOI: 10.1515/9781400881970-018`.
