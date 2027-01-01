# P04 — Sequence Optimization and Algebraic Inference: Three-Level Doob Martingale Attribution, `8/225` vs. `1/18` Directed-Cycle Preference Floors, Hybrid Memory Geometry, and `2^{-600}` Scaling-Safe Multi-Chart Routing

> **Owning Packages:** `sequence-optim` (`SequenceOptim.*`), `algebraic-inference` (`AlgebraicInference.*`), `exact-numerics` (`ExactNumerics.*`), `verification-kernel` (`VerificationKernel.*`)
> **Repository Organization:** `github.com/OperatorPhoenix/{verification-kernel,exact-numerics,economic-networks,algebraic-inference,relic,sequence-optim}`
> **Licensing:** Software and Lean 4 formalizations under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); manuscript prose under `MITNC-1.1`
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Specialized Companion Editions:** This integrated manuscript remains the canonical cross-domain Open Research Library synthesis. For specialized external venue submission, its architectural/optimization/inference geometry and its statistical alignment/social-choice results are also published as two self-contained standalone manuscripts: `P04A_sequence_architecture_and_optimization.md` (DeltaNet, RoPE/MLA commutants, aligned-SVD Muon/LoRA, Newton–Schulz `(0, √3)` basin, `E₈` quantization, and scaling-safe `frexp`/`ldexp` `OUT_OF_ATLAS` routing) and `P04B_martingale_attribution_and_preference_obstructions.md` (three-level Doob martingale attribution, exact dyadic `2^{-44}` auditing, GRPO TSD, and Condorcet RPS preference obstructions).
> **Provenance:** Research questions, mathematical architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 formalizations and executable verifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Post-training alignment, long-context sequence modeling, and certified neural inference each suffer from subtle mathematical conflations that standard floating-point toolchains hide behind heuristic tolerances. First, token-level credit assignment and KL attribution routines routinely conflate deterministic finite-sample weighted sums with centered probabilistic variance or filtrated Doob martingale orthogonality, while sequence-uniform projection dilutes a single-turn trait decision across an $L$-token rollout by $1/L$ and masks $2^{-44}$ non-martingale drift under `1e-12` tolerances. Second, scalar preference optimization methods (Bradley–Terry / Direct Preference Optimization) project pairwise preferences onto transitive coboundaries, leaving an irreducible harmonic holonomy floor whenever human or institutional preferences contain Condorcet cycles. Third, long-context sequence architectures mix associative DeltaNet memory, RoPE frequency warping, and Muon orthogonalized matrix updates without unified spectral bounds, while runtime neural-inference enclosures that square unscaled float64 coordinates silently underflow to `0.0` at $2^{-600}$ and overflow to `inf` at $10^{200}$.

We present a unified Lean 4 formalization (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`) and zero-torch exact-rational / scaling-safe runtime suite spanning `sequence-optim` and `algebraic-inference`. We prove and execute: (1) a strict **Three-Level Doob Martingale Attribution Hierarchy** separating Level-1 algebraic weighted second-moment identities, Level-2 centered probabilistic variance decompositions, and Level-3 refining prefix-filtration Doob martingale variance decompositions—recovering `100%` of restoring KL force across arbitrary horizon $L$ with zero `1/L` dilution and refusing both an adapted correlated non-martingale (`var_total = 1/2` vs. `sum_step_var = 3/8`) and a $2^{-44}$ single-outcome filtration violation (an exact discrepancy of $3 / 2^{91} \approx 1.21 \times 10^{-27}$) in exact dyadic `Fraction` arithmetic; (2) **Dual Condorcet Rock–Paper–Scissors (RPS) Holonomy Floors** bounding the unit-weighted 3-edge directed-cycle excess KL risk $\sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}(2/3 \,\|\, \sigma(\beta d_0(r)(e)))$ from below by `8/225` via the general two-sided holonomy gap (`2/15`) and tightening the **same** 3-edge sum to `1/18` (`25/16 = 1.5625×` tighter) via the one-sided non-positive coboundary edge (`1/6`), while noting explicitly that neither Pinsker bound is attained on the 3-edge sum (whose exact convex infimum is $\ln(32/27) \approx 0.1699$); (3) exact bounded-write associative-memory, spectrally non-degenerate RoPE/MLA commutant, aligned-SVD Muon polar steepest-descent, and `(0, √3)`-basin Newton–Schulz laws verified in exact $\mathbb{Q}$; and (4) **`2^{-600}` to `10^{200}` scaling-safe `frexp`/`ldexp` multi-chart certified routing** paired with `E₈` root-lattice covering-radius bounds (`1` vs. $\mathbb{Z}^8$ `2`), rational Padé(3,3) activations, and conditional three-tier `OUT_OF_ATLAS` exact fallback guaranteeing zero silent misclassification across both real and rounded floating-point hosts.

---

## 1. Scientific Stakes: Three Hidden Failure Modes in Post-Training and Inference

Modern language-model alignment and deployment pipelines depend on mathematical identities that are frequently invoked beyond their hypotheses:

1. **Attribution conflation and horizon dilution:** Suppose a model commits to a behavioral trait $z$ at token $t = 0$ of an $L$-token rollout while tokens $t = 1, \dots, L - 1$ follow the reference policy $\pi_{\text{ref}}$. Projecting tokenwise KL penalties onto rollout-uniform deviations $(z - p)$ dilutes the restoring slope by $1/L$, leaking $(L - 1)/L$ of a purely restoring force into within-class noise. Worse, treating an arbitrary batch-weighted sum $\sum_y \pi(y) (M_L(y) - M_0(y))^2$ as a "Doob martingale variance decomposition" without checking that $\pi$ is a probability simplex vector (`IsProbVec`), that increments are centered (`probMean = 0`), and that fiberwise conditional expectations vanish on a refining prefix filtration (`hmart`) allows arbitrary non-martingale drift to pass as certified stochastic credit assignment.
2. **Transitive projection onto cyclic preferences:** Direct Preference Optimization (DPO, Rafailov et al. 2023) parameterizes pairwise win probabilities via a single scalar reward $r(y)$ through $\sigma(\beta(r(y_w) - r(y_l)))$. Because every difference $d_0(r)(i, j) = r(i) - r(j)$ is an exact 1-coboundary, its sum around any directed 3-cycle vanishes identically: $(r_0 - r_1) + (r_1 - r_2) + (r_2 - r_0) = 0$. Whenever empirical preferences exhibit a Condorcet cycle ($R \succ S \succ P \succ R$ with probability $2/3$), no choice of scalar reward or temperature $\beta$ can eliminate the resulting KL error—a hard topological floor governs every transitive optimizer.
3. **Silent scale collapse in certified inference:** A multi-chart runtime router certifying that a fast algebraic chart preserves the exact argmax winner over a full vocabulary $V$ must evaluate upper bounds on vector $\ell_2$ norms and matrix–vector inner products. If a runtime computes $\sqrt{\sum_i v_i^2}$ directly in IEEE-754 `binary64`, any vector scaled by $2^{-600}$ squares to `0.0` (underflow, falsely reporting zero transport error!), while any vector scaled by $10^{200}$ overflows to `inf` (collapsing chart coverage).

The libraries `sequence-optim` and `algebraic-inference` address all three failure modes by coupling machine-checked Lean 4 theorems with exact `Fraction` auditors and exponent-factored `frexp`/`ldexp` arithmetic.

```
Rollout / Query Stream
   │
   ├──► [Track 1: Sequence Attribution] Three-Level Doob Hierarchy (Exact Fraction Auditor)
   │      • Level 1: Algebraic weighted second moment (no probability/filtration claim)
   │      • Level 2: Centered probVar under IsProbVec + zero-mean increments
   │      • Level 3: Refining prefix filtration (hrefine, hadapted, hmart) -> 0 slack (catches 2^-44)
   │
   ├──► [Track 2: Preference & Optimizer Geometry]
   │      • Condorcet RPS coboundary obstruction (3-edge unit-weighted sum): 8/225 two-sided vs. 1/18 one-sided floor
   │      • DeltaNet bounded writes, RoPE/MLA commutant walls, Muon polar steepest descent
   │
   └──► [Track 3: Scaling-Safe Multi-Chart Certified Routing]
          • frexp/ldexp norm & dot-product enclosures (tight 1.0000000000000013 across 2^-600..1e200)
          • E8 lattice (R_cov^2 <= 1 < 2 for Z^8) + Padé(3,3) charts
          • Margin > rounded transport bound -> Certified Winner | else -> OUT_OF_ATLAS (0 Silent Errors)
```

---

## 2. Three-Level Doob Martingale Attribution and Zero-Slack Exact Dyadic Auditing

### 2.1 The `1/L` Uniform Dilution Pathology vs. Prefix-Increment Exactness

Let $\Omega$ be a finite rollout space with policy weights $\pi : \Omega \to \mathbb{R}$, rollout horizon $L \ge 1$, and prefix process $M : \mathrm{Fin}(L + 1) \to \Omega \to \mathbb{R}$ with step increments

$$\Delta M_t(y) := M_{t+1}(y) - M_t(y) \qquad (t \in \mathrm{Fin} L).$$

Telescoping gives $\sum_{t=0}^{L-1} \Delta M_t(y) = M_L(y) - M_0(y)$ identically (`SequenceOptim.Training.CertifiedTraitSelectionDynamics.doobInc_sum_eq_total`).

When a binary or scalar trait $z(y)$ is decided at token $0$ with restoring KL penalty $\kappa_0(y) = c_0 + \gamma_1 (z(y) - p)$ and zero KL on subsequent tokens $\kappa_t(y) = 0$ ($t > 0$), projecting $\kappa_t$ onto rollout-uniform $(z - p)$ yields slope $\gamma_{\text{unif}} = \gamma_1 / L$ (`apollo_uniform_kl_first_token_slope`), misattributing the strictly positive fraction $(L - 1)/L$ into within-class residual $W^{\text{KL}}$ (`apollo_uniform_kl_within_class_leak`, `apollo_uniform_kl_leak_fraction_pos`). By contrast, projecting tokenwise forces $\kappa_t(y) = b_t(y) + \gamma_1 \Delta M_t(y)$ onto orthogonal prefix increments $\Delta M_t$ recovers **100% of the true restoring slope $\gamma_1$ with zero leak across all horizons $L$** (`doob_kl_selection_recovers_full_restoring_force`), while preserving the rollout score transfer matrix (`doob_martingale_score_decomposition`).

Furthermore, under strictly positive probability distributions (`IsStrictProbVec π`, `IsStrictProbVec π_ref`), `SequenceOptim.Training.CertifiedTraitSelectionDynamics.k3_expectation_eq_forward_klDiv` proves $\mathbb{E}_\pi[k_3(r)] = D_{\text{KL}}(\pi \,\|\, \pi_{\text{ref}})$ for the Bregman estimator $k_3(r) = e^r - r - 1$, while `SequenceOptim.Training.CertifiedTraitSelectionDynamics.k3_grad_excess_nonneg` records the scalar convexity inequality $0 \le (e^r - 1) - r$ separating reverse-KL gradient weights from forward-KL expectations. Alongside these exact identities, `certify_grpo_tsd_sum_rule_exact` verifies exact GRPO Trait Selection Decomposition on finite rollouts, where live exact-rational evaluation gives `S_hat = 11/16`, `W_hat = -5/16`, `direct_proj = 11/16 - 5/16 = 3/8`, `measured_error = 0`, and `within_orth_err = 0`. Note explicitly that these Lean theorems establish exact finite-distribution algebraic and probabilistic identities; they do not by themselves assert empirical RLHF/GRPO training convergence or reward-hacking immunity on real LLM runs.

### 2.2 Formal Separation of Attribution Levels 1, 2, and 3

A central epistemic requirement of `sequence-optim` is refusing to call a Level-1 algebraic identity a "Doob martingale variance theorem." The library formalizes three strictly nested levels:

| Attribution Level | Formal Hypotheses Discharged | Exact Conclusion | Compiled Primary Lean 4 Anchor |
| :--- | :--- | :--- | :--- |
| **Level 1 (Algebraic Weighted Second Moment)** | Arbitrary real weights $\pi : \Omega \to \mathbb{R}$; pairwise orthogonality $\sum_y \pi(y)\Delta M_u(y)\Delta M_t(y) = 0$ ($u \neq t$) | $\sum_y \pi(y) \sum_t (\Delta M_t(y))^2 = \sum_y \pi(y)(M_L(y) - M_0(y))^2$ | `SequenceOptim.Training.CertifiedTraitSelectionDynamics.doob_martingale_variance_pythagorean` |
| **Level 2 (Centered Probabilistic Variance)** | Genuine probability simplex `IsProbVec π` ($\pi \ge 0, \sum \pi = 1$); zero-mean increments `probMean π (doobInc M t) = 0`; pairwise orthogonality | $\sum_t \mathrm{probVar}_\pi(\Delta M_t) = \mathrm{probVar}_\pi(M_L - M_0)$ | `SequenceOptim.Training.CertifiedTraitSelectionDynamics.probabilistic_centered_variance_pythagorean` |
| **Level 3 (Refining Prefix-Filtration Doob Martingale)** | `IsProbVec π`; refining prefix partition `hrefine`; adaptedness `hadapted`; fiberwise zero conditional expectation `hmart`: $\sum_{y : \text{pref}_t(y)=c} \pi(y)\Delta M_t(y) = 0$ | $\sum_t \mathrm{probVar}_\pi(\Delta M_t) = \mathrm{probVar}_\pi(M_L - M_0)$ deduced automatically from the filtration | `SequenceOptim.Training.CertifiedTraitSelectionDynamics.doob_filtration_martingale_variance_decomposition` |

The mathematical separation between Level 1 and Level 2 is quantified identically by the second-moment bias identity $\sum_y \pi(y) X(y)^2 = \mathrm{probVar}_\pi(X) + (\mathrm{probMean}_\pi(X))^2$ (`probSecondMoment_eq_probVar_add_sq_mean`). Whenever $\pi$ fails to sum to $1$ or increments carry nonzero mean, Level 1 can still hold algebraically while centered probabilistic variance fails—so `sequence-optim`'s Semantic `C14` v3 runtime verifier actively forbids `algebraic_identity` receipts from reporting `var_total` or claiming probabilistic variance.

Moreover, in the companion synthesis formalization, when all increments vanish outside a temporal cutset $T \subseteq \mathrm{Fin} L$ (such as a single sleeper-fork turn), 100% of Level-3 centered variance $\mathrm{probVar}_\pi(M_L - M_0)$ localizes identically onto $\sum_{t \in T} \mathrm{probVar}_\pi(\Delta M_t)$ with zero $1/L$ horizon dilution, cleanly separated from the Level-1 weighted second-moment sum.

### 2.3 Worked Exact-Rational Example and Live `2^{-44}` Non-Martingale Refusal

Consider a 4-outcome equiprobable binary rollout tree ($\pi = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$) over $L = 2$ steps with refining prefix filtration $\mathcal{F}_0 = \{\{0,1,2,3\}\}$, $\mathcal{F}_1 = \{\{0,1\}, \{2,3\}\}$, $\mathcal{F}_2 = \{\{0\}, \{1\}, \{2\}, \{3\}\}$ and terminal trait $M_2 = (1, 0, 0, -1)$:

- Exact conditional expectations yield $M_0 = (0, 0, 0, 0)$ and $M_1 = (\frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2})$.
- Step increments are $\Delta M_0 = (\frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2})$ (variance $\frac{1}{4}$) and $\Delta M_1 = (\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2})$ (variance $\frac{1}{4}$).
- Total centered variance is $\mathrm{probVar}_\pi(M_2 - M_0) = \frac{1}{4}(1^2 + 0^2 + 0^2 + (-1)^2) = \frac{1}{2} = \frac{1}{4} + \frac{1}{4}$.

Now compare **two distinct non-martingale failure modes** on the exact same filtration and terminal trait $M_2 = (1, 0, 0, -1)$:
1. **Adapted, Zero-Mean-Increment Correlated Non-Martingale (`M_1 = (1/4, 1/4, -1/4, -1/4)`):** Here $M_1$ is strictly $\mathcal{F}_1$-adapted and both step increments $\Delta M_0 = (\frac{1}{4}, \frac{1}{4}, -\frac{1}{4}, -\frac{1}{4})$ and $\Delta M_1 = (\frac{3}{4}, -\frac{1}{4}, \frac{1}{4}, -\frac{3}{4})$ have exact zero global mean ($\mathrm{probMean}_\pi(\Delta M_t) = 0$), yet the fiberwise conditional expectation `hmart` fails on atom $\{0, 1\}$ (where $\mathbb{E}[\Delta M_1 \mid \{0, 1\}] = \frac{1}{4} \neq 0$). Consequently, the increments are positively correlated ($\sum_y \pi(y)\Delta M_0(y)\Delta M_1(y) = \frac{1}{16} \neq 0$), so $\mathrm{probVar}_\pi(\Delta M_0) + \mathrm{probVar}_\pi(\Delta M_1) = \frac{1}{16} + \frac{5}{16} = \frac{3}{8} \neq \frac{1}{2} = \mathrm{probVar}_\pi(M_2 - M_0)$, and `certify_doob_martingale_variance_exact` refuses it (`holds = False`, `certificate_status = "bounded_incomplete"`).
2. **Sub-Machine-Epsilon Single-Entry Drift (`2^-44`):** Perturb **only one entry** of the exact Doob process—$M_1(0) \mapsto \frac{1}{2} + \varepsilon$ with $\varepsilon = 2^{-44} \approx 5.684 \times 10^{-14}$—while keeping $M_0$ and $M_2$ unchanged. This breaks both adaptedness on atom $\{0, 1\}$ and fiberwise conditional expectation `hmart` by $2^{-46}$. Running `sequence_optim.certify_doob_martingale_variance_exact` live in exact `Fraction` arithmetic yields:

| Audit Run | Process $M_1$ | `var_total` | `sum_step_var` (Exact Rational) | Exact Variance Gap | Float64 `1e-12` Check | Exact `sequence-optim` Verdict |
| :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| **Exact Doob Martingale** | `(1/2, 1/2, -1/2, -1/2)` | `1/2` | `1/2` | `0` | PASS | **`holds = True` (`exact`, Level 3)** |
| **Adapted Correlated Non-Martingale** | `(1/4, 1/4, -1/4, -1/4)` | `1/2` | `3/8` | `1/8` (`0.125`) | FAIL | **`holds = False` (`bounded_incomplete`)** |
| **Single-Entry `2^-44` Drift** | `(1/2 + 2^-44, 1/2, -1/2, -1/2)` | `1/2` | `1237940039285380274899124227 / 2475880078570760549798248448` | `3 / 2^91` ($\approx 1.21 \times 10^{-27}$) | **SILENTLY PASSES!** | **`holds = False` (`bounded_incomplete`)** |

Because $2475880078570760549798248448 = 2^{91}$, the variance discrepancy is $3 / 2^{91} \approx 1.21 \times 10^{-27}$—fifteen orders of magnitude below standard IEEE-754 `1e-12` tolerances and below `binary64` machine epsilon ($2^{-52} \approx 2.22 \times 10^{-16}$). Any float64 auditor silently certifies the broken martingale, whereas exact dyadic `Fraction` verification catches the filtration defect with zero slack.

---

## 3. Dual Condorcet RPS Holonomy Floors for Scalar Preference Optimization

### 3.1 Coboundary Impossibility on Cyclic Preferences

In Bradley–Terry reward modeling and Direct Preference Optimization (Rafailov et al. 2023), a scalar score function $r : \{0, 1, 2\} \to \mathbb{R}$ induces pairwise win probabilities

$$q_r(i \succ j) = \sigma\!\bigl(\beta (r_i - r_j)\bigr) = \frac{1}{1 + e^{-\beta(r_i - r_j)}}$$

for inverse temperature $\beta > 0$. Define the log-odds coboundary $d_0(r)(i, j) := r_i - r_j$. Because the 3-cycle sum telescopes identically,

$$d_0(r)(0, 1) + d_0(r)(1, 2) + d_0(r)(2, 0) = (r_0 - r_1) + (r_1 - r_2) + (r_2 - r_0) = 0,$$

at least one of the three directed cycle edges $(0 \to 1), (1 \to 2), (2 \to 0)$ must satisfy $d_0(r)(e) \le 0$, forcing $q_r(e) \le \frac{1}{2}$ on that edge!

Now suppose the true preference distribution on the 3-edge directed cycle graph `cycleGraph 3` ($E_{\text{cyc}} = \{(0, 1), (1, 2), (2, 0)\}$) is a symmetric Rock–Paper–Scissors Condorcet cycle $P_{\text{RPS}}(e) = \frac{2}{3}$ along every directed edge $e \in \mathrm{Fin} 3$ (constant log-odds $\omega_P(e) = \ln 2$, total cycle holonomy $H = \sum_{e \in \mathrm{Fin} 3} \omega_P(e) = 3 \ln 2$, multiplicative cycle odds product $2^3 = 8$). Define the **unaveraged, unit-weighted 3-edge directed-cycle excess KL risk**:

$$\mathrm{dpoExcessRisk}(C_3, \mathbf{1}, P_{\text{RPS}}, \beta, r) := \sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}\!\bigl(P_{\text{RPS}}(e) \,\|\, \sigma(\beta \, d_0(r)(e))\bigr).$$

**Theorem 3.1 (Dual Condorcet RPS Pinsker Floors — `8/225` Two-Sided vs. `1/18` Tighter One-Sided Bound on the Same 3-Edge Sum).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.KLSoftmaxDuality.gibbs_variational_identity`
- `SequenceOptim.Training.KLSoftmaxDuality.binaryKL_eq_zero_iff`
- `SequenceOptim.Training.KLSoftmaxDuality.condorcetPinskerFloor`
- `SequenceOptim.Training.KLSoftmaxDuality.condorcetPinskerFloor_pos`
- `SequenceOptim.Training.KLSoftmaxDuality.rps_uniform_pinsker_floor_exact`
- `SequenceOptim.Training.KLSoftmaxDuality.rps_directed_cycle_pinsker_floor_one_eighteenth`

Both theorems lower-bound the **exact same unaveraged unit-weighted 3-edge sum** $\mathrm{dpoExcessRisk}(C_3, \mathbf{1}, P_{\text{RPS}}, \beta, r)$ uniformly for **every** scalar reward vector $r : \mathrm{Fin} 3 \to \mathbb{R}$ and **every** $\beta \in \mathbb{R}$:

1. **General Two-Sided Uniform-Cycle Holonomy Floor (`8/225`, `rps_uniform_pinsker_floor_exact`):** Because $H = 3 \ln 2$ and $\sum_{e=0}^2 \beta \, d_0(r)(e) = 0$, the cycle-residue $L^\infty$ lower bound forces at least one hotspot edge $e^\star \in \mathrm{Fin} 3$ to suffer logit error $|\omega_P(e^\star) - \beta \, d_0(r)(e^\star)| \ge |H|/3 = \ln 2$. Without knowing the sign of the logit error on $e^\star$, the worst-case two-sided probability gap at $p = \frac{2}{3}$ is

$$\mathrm{sigmoidProbGap}\!\left(\frac{2}{3}, \ln 2\right) = \min\!\left(\sigma(2 \ln 2) - \frac{2}{3},\; \frac{2}{3} - \sigma(0)\right) = \min\!\left(\frac{4}{5} - \frac{2}{3},\; \frac{2}{3} - \frac{1}{2}\right) = \min\!\left(\frac{2}{15},\; \frac{1}{6}\right) = \frac{2}{15}.$$

Applying Pinsker's inequality $D_{\text{KL}}(p \| q) \ge 2(p - q)^2$ to the hotspot edge $e^\star$ and dropping the nonnegative binary-KL terms on the other two edges yields the general two-sided floor

$$\sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}\!\bigl(P_{\text{RPS}}(e) \,\|\, \sigma(\beta \, d_0(r)(e))\bigr) \ge 2 \left(\frac{2}{15}\right)^2 = \frac{8}{225} \approx 0.035556.$$

2. **Tighter One-Sided Non-Positive-Edge Floor (`1/18`, `rps_directed_cycle_pinsker_floor_one_eighteenth`):** Exploiting the directed sign of the zero-sum coboundary $\sum_{e=0}^2 \beta \, d_0(r)(e) = 0$ directly guarantees an edge $e^\star \in \mathrm{Fin} 3$ with $\beta \, d_0(r)(e^\star) \le 0$ (not merely large $|\omega_P - \beta d_0(r)|$), forcing $\sigma(\beta \, d_0(r)(e^\star)) \le \frac{1}{2}$ and eliminating the weaker upward branch $\frac{4}{5} - \frac{2}{3} = \frac{2}{15}$. The one-sided probability gap on $e^\star$ is therefore at least $\frac{2}{3} - \frac{1}{2} = \frac{1}{6}$. By Pinsker's inequality on $e^\star$ plus nonnegativity of the remaining two binary-KL summands, the **same** unit-weighted 3-edge sum obeys the strictly tighter exact rational bound

$$\sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}\!\bigl(P_{\text{RPS}}(e) \,\|\, \sigma(\beta \, d_0(r)(e))\bigr) \ge D_{\text{KL}}\!\left(\frac{2}{3} \,\Big\|\, \sigma(\beta \, d_0(r)(e^\star))\right) \ge 2 \left(\frac{1}{6}\right)^2 = \frac{1}{18} \approx 0.055556,$$

which is strictly $\frac{25}{16} = 1.5625\times$ tighter than $\frac{8}{225}$! **Non-Attainment / Exact Infimum Scope:** Neither `8/225` nor `1/18` is attained on the 3-edge sum (hence neither is a sharp infimum): by strict convexity of $t \mapsto D_{\text{KL}}(\frac{2}{3} \,\|\, \sigma(t))$ and $\sum_{e=0}^2 \beta d_0(r)(e) = 0$, the unique global infimum over all $(\beta, r)$ is attained at $\beta d_0(r) = 0$ with exact value $3\,D_{\text{KL}}(\frac{2}{3} \,\|\, \frac{1}{2}) = \ln(32/27) \approx 0.169899$ (`3.058×` larger than `1/18`). The value of `8/225` and `1/18` is that they are elementary closed-form rational Pinsker floors verifiable purely in $\mathbb{Q}$. Moreover, under $\beta \neq 0$, deleting one edge $e^\star$ during training lets DPO fit the remaining two edges with `0` training KL risk while reversing the held-out preference prediction from `2/3` down to `1/5`, incurring `3×` all-pair $L^2$ logit energy and held-out excess KL risk $\ge \frac{98}{225}$ (`SequenceOptim.Training.KLSoftmaxDuality.rps_heldOut_excess_risk_ge_98_over_225`).

### Live Exact-Rational Verification (`sequence_optim.run_all_certificates()`)

Evaluating both certificates on a concrete transitive scalar reward with coboundary $d_0(r) = [1, 1, -2]$ (`beta = 1`, `rpsPrefs = 2/3`) on the unit-weighted 3-edge cycle confirms every exact fraction:

| Certificate | Bounded Objective | Coboundary `d0(r)` | Gap Mechanism | Exact Pinsker Floor | Tightening Factor |
| :--- | :--- | :--- | :--- | ---: | ---: |
| `certify_condorcet_dpo_rps_floor_exact` | Unit-weighted 3-edge sum $\sum_{e \in \text{Fin } 3} D_{\text{KL}}$ | `[1, 1, -2]` | General two-sided gap `2/15` | **`8/225`** (`0.035556`) | `1.0000×` |
| `certify_condorcet_dpo_rps_sharp_floor_exact` | Same unit-weighted 3-edge sum $\sum_{e \in \text{Fin } 3} D_{\text{KL}}$ | `[1, 1, -2]` | One-sided `nonpos_edge_index = 2`, gap `1/6` | **`1/18`** (`0.055556`) | **`1.5625×`** |

**Epistemic Implication for Alignment:** No hyperparameter sweep, learning-rate schedule, or longer DPO training run can drive the unit-weighted 3-edge cycle excess KL risk below `8/225` (general two-sided holonomy bound), `1/18` (tighter one-sided non-positive-edge bound), or the true convex infimum $\ln(32/27) \approx 0.1699$ when preferences carry $p = 2/3$ RPS holonomy. Closing the gap requires non-transitive preference parameterizations (such as $\Psi$PO / pairwise skew-symmetric preference matrices, Azar et al. 2024; HodgeRank curl decomposition, Jiang et al. 2011) rather than scalar reward fitting.

---

## 4. Hybrid Sequence Memory Geometry and Spectral Optimizer Gauges

Beyond RL attribution and preference holonomy, `sequence-optim` formalizes the exact algebraic laws governing four core mechanisms of modern sequence architectures and matrix optimizers:

### 4.1 DeltaNet Bounded-Write Associative Memory

In parallelized DeltaNet recurrences (Yang et al. 2024), the recurrent memory matrix updates by a householder/delta rule $S_t = S_{t-1}(I - \beta_t k_t k_t^\top) + \beta_t v_t k_t^\top$. `SequenceOptim.Emergence.DeltaNetActionSuffix.BoundedWrite` formalizes the general four-inequality bounded-write contract (`BoundedWrite ρ B a`): (i) $|\text{decay}| \le \rho$, (ii) $0 \le \text{strength}$, (iii) $\text{strength} \cdot \|k\|_2^2 \le 2$ (non-expansive Householder reflection), and (iv) $|\text{strength}| \cdot \|k\|_2 \|v\|_2 \le (1 - \rho) B$, backing `contraction_at_tie`, `exists_action_iff_short_action`, and `fresh_bound`. The executable Python certificate `certify_deltanet_unit_write_exact` instantiates the unit-key special case ($\|k_t\|_2^2 = 1$, verified live with `k_norm_sq = "1"`, `measured_error = "0"`), where overwriting an existing key annihilates its stale value cleanly while orthogonal keys remain strictly preserved.

### 4.2 RoPE Frequency Warping, MLA Commutant Obstructions and Primacy-Sink Dichotomy

Four compiled Lean modules in `SequenceOptim.Attention` resolve long-context attention geometry:

1. **RoPE Context-Scaling Distortion vs. YaRN High-Frequency Invariance:**
   - `SequenceOptim.Attention.RoPEContextScalingDistortionAndSpectralG1.rope_frequency_warp_lag_logit_distortion_bound` bounds lag-logit distortion under frequency scaling.
   - `pi_destroys_lag1_induction_plane_witness` exhibits an explicit witness showing that uniform Position Interpolation (PI) destroys lag-1 induction planes, whereas `yarn_high_freq_planes_exact_lag_invariance` proves that preserving high-frequency planes (YaRN) keeps lag-1 induction logits strictly invariant.
   - `SequenceOptim.Attention.InContextInductionHeadCircuit.depth1_vs_depth2_induction_separation` formally separates depth-1 and depth-2 in-context induction circuits.
2. **Primacy Sink vs. RoPE Lag Dichotomy & Long-Context Dilution:**
   - `SequenceOptim.Attention.PrimacySinkVsRoPELagDichotomy.postSoftmaxPoEBudget_strictAnti_ropeLag` and `primacy_sink_needle_mass_eq_sinkRopeCascadedBudget` prove that needle retrieval mass cascades multiplicatively through the primacy-sink factor and the RoPE lag penalty (`certify_rope_lag_penalty_exact` live witness: `penalty = 7/2`, `total_norm_sq = 3`, exact upper bound `6`).
   - `SequenceOptim.Attention.LongContextAttentionDilution.fano_entropy_le` and `fano_entropy_tendsto_zero` quantify long-context Fano dilution bounds.
3. **MLA Latent Attention Gauge & Coupled-RoPE Obstruction:**
   - Under spectral non-degeneracy across frequency planes ($\sin(\omega_a) \neq 0$ and distinct $\cos(\omega_a)$), `SequenceOptim.Attention.MLALatentAttentionGauge.coupled_rope_commutant_obstruction_iff` characterizes the exact commutant of multi-plane RoPE as block-diagonal $2 \times 2$ conformal rotations (`blockConformal`), and `coupled_rope_frequency_mixing_impossible` proves that absorbing a static matrix across distinct RoPE frequency planes is algebraically impossible unless positional RoPE channels are decoupled from compressed content latents.

### 4.3 Muon Spectral-Norm Polar Gauge and Newton–Schulz `(0, √3)` Basin

Matrix orthogonalization optimizers (Muon) replace Euclidean steepest descent with spectral-norm steepest descent via the cubic Newton–Schulz polynomial iteration $p(x) = \frac{3}{2} x - \frac{1}{2} x^3$. Three primary Lean theorems govern its spectral geometry under explicit preconditions:
- **Aligned-SVD Polar Steepest Descent & Gram Balance:** `SequenceOptim.Training.MuonSpectralNormGauge.aligned_factorGradA_polar_attains_steepest_descent`, `SequenceOptim.Training.MuonSpectralNormGauge.aligned_factorGradB_unique_polar_maximizer`, and `SequenceOptim.Training.MuonSpectralNormGauge.aligned_svd_muon_balanced_invariant` establish that polar updates attain exact spectral-norm steepest descent and preserve singular-value Gram balance specifically for **already-aligned SVD LoRA factors sharing orthonormal frames $(U_B, R, V_A)$** (with equal initial singular values $\sigma$ for exact Gram balance)—they do not claim unconditional balance for arbitrary unaligned LoRA matrices.
- **Exact `(0, √3)` Convergence Basin & `x = 2` Divergence Counterexample:** The cubic Newton–Schulz map $p(x) = \frac{3}{2} x - \frac{1}{2} x^3$ maps $(0, \sqrt{3})$ into $(0, 1]$ (`nsStep_maps_Ioo_sqrt3_into_Ioc_one`), e.g., $x = \frac{17}{10} < \sqrt{3} \mapsto \frac{187}{2000} \in (0, 1]$. Outside the basin at $x = 2 > \sqrt{3}$, $p(2) = -1 < 0$ exits $(0, 1]$ and diverges, and `certify_newton_schulz_basin_exact(2)` fails closed as `bounded_incomplete`.

Verified live in `sequence_optim.run_all_certificates()`:

| Exact Certificate (`sequence-optim`) | Live Exact Inputs | Exact Rational Output | Residual / Bound | Status |
| :--- | :--- | :--- | :--- | :--- |
| `certify_deltanet_unit_write_exact` | Unit key $\|k\|_2^2 = 1$ | Exact overwrite identity | `measured_error = 0` | `exact` |
| `certify_rope_lag_penalty_exact` | `total_norm_sq = 3` | `penalty = 7/2` | `7/2 <= 6` | `exact` |
| `certify_newton_schulz_basin_exact` | $x = 3/2 \in (0, \sqrt{3})$ | `ns_step = 9/16` $\in (0, 1]$ | `in_Ioc_one = True` ($x=2 \mapsto -1$ refused) | `exact` |
| `certify_newton_schulz_contraction_exact` | $x = 3/4$ | `ns_step = 117/128` | `11/128 <= 3/32` (`12/128`) | `exact` |
| `certify_muon_lora_second_order_cancel_exact` | Aligned balanced LoRA pair | Second-order cross cancel | `measured_error = 0` | `exact` |
| `certify_chinchilla_inference_feasibility_exact` | Lifecycle compute budget | `inference_tokens = 30` | `feasible = True` | `exact` |

Similarly, continuous-time score-matching and flow-matching geometries (`SequenceOptim.Emergence.DiffusionScoreSDEGeometry.dsm_pythagorean_identity`, `cfm_pythagorean_and_unique_minimizer`, `ou_gaussKL_exponential_contraction`, `eulerFlow_uniform_Kstep_zero_collision`) establish exact Pythagorean projection identities and bi-Lipschitz zero-collision Euler discretizations within the same package.

---

## 5. `2^{-600}` to `10^{200}` Scaling-Safe Multi-Chart Certified Routing and Zero-Silent-Error `E₈` Inference

### 5.1 Zero-Codebook `E₈` Root-Lattice Quantization and Conditional Error-Budget Lemmas

To accelerate neural inference without introducing uncertified approximation errors, `algebraic-inference` pairs a non-trivial lattice-geometry theorem with explicit conditional error-budget composition lemmas:

1. **Non-Trivial `E₈` Root-Lattice Covering Theorem:** Every point in the 8-dimensional Gosset lattice $E_8 = D_8 \cup (D_8 + \frac{1}{2}\mathbf{1})$ admits fast nearest-point quantization with zero learned codebook (`nearest_e8`, `verify_in_e8`). `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.e8_covering_radius_sq_le_one_beats_z8` proves that $E_8$ achieves squared covering radius $R_{\text{cov}}^2(E_8) \le 1$, strictly halving the squared covering radius $R_{\text{cov}}^2(\mathbb{Z}^8) = 2$ of the integer cubic lattice at the same lattice volume, while `e8_self_similar_nested_sublattice_closure` guarantees nested multi-scale refinement and `e8_bit_exact_dyadic_split` records the exact algebraic dyadic splitting identity (live witness: `lhs = 531/16`, `rhs = 531/16`, `measured_error = 0`).
2. **Conditional Activation & Winner Composition Lemmas vs. Python Padé(3,3) Implementation:** In Python, `build_rational_pade3_gelu` and `eval_rational_pade3_gelu` implement rational Padé(3,3) GELU approximants; in Lean 4, `algebraic_activation_uniform_envelope_bound` takes the pointwise approximation bound `hact : ∀ t, |phi_true t - phi_alg t| <= eps_act` as an **explicit premise** (Lean does not formalize the transcendental Padé(3,3) error curve itself), and `algebraic_gpt2_end_to_end_winner_certification` is an abstract score-margin triangle-inequality composition lemma over generic $Y \to \mathbb{R}$ (containing no concrete GPT-2 architecture or checkpoint weights). Keeping the non-trivial lattice proof (`e8_covering_radius_sq_le_one_beats_z8`) clearly distinct from these conditional error-budget composition lemmas prevents overclaiming formal transcendental verification.

### 5.2 Exponent-Factored `frexp`/`ldexp` Enclosures Across `2^{-600}` to `10^{200}`

Certifying that a fast local linear or $E_8$-Padé chart preserves the exact argmax winner across all $V$ vocabulary logits requires upper-bounding both the perturbation distance $\|x - x_c\|_2$ and host floating-point evaluation error. Naive `binary64` norm evaluation $\sqrt{\sum_i v_i^2}$ fails catastrophically at extreme scales because `binary64` exponents span $[-1022, +1023]$: squaring a coordinate smaller than $2^{-537}$ underflows silently to `0.0`, while squaring a coordinate larger than $2^{512}$ overflows to `inf`.

`FusedSubspaceChartRouter` in `algebraic_inference.runtime.fused_whole_model_atlas` eliminates both failure modes by factoring out the maximum binary exponent via exact IEEE-754 `math.frexp` / `np.frexp` before any multiplication:
- Write each vector as $v = 2^e \tilde{v}$ with $\max_i |\tilde{v}_i| \in [\frac{1}{2}, 1)$.
- Evaluate the scaled sum of squares $\sum_i \tilde{v}_i^2 \in [\frac{1}{4}, D]$ completely inside the normal `binary64` range—with **zero possibility of intermediate underflow or overflow**!
- Multiply by the rigorous directed-rounding factor $(1 + \tilde{\gamma}_D)$ and rescale via exact exponent shift `np.ldexp(..., e)` (which modifies only the IEEE-754 exponent bits without mantissa rounding!).

**Live Three-Scale Benchmark (`_row_l2_norm_upper` on $v = [3s, 4s]$, Exact Norm $= 5s$):**

| Scale Factor $s$ | Exact Euclidean Norm $5s$ | Naive `sqrt(sum(v * v))` | `frexp`/`ldexp` Upper Bound (`_row_l2_norm_upper`) | Ratio `bound / (5s)` | Safety Verdict |
| :--- | :--- | :--- | :--- | ---: | :--- |
| **`2^{-600}`** | `1.2049599325514420e-180` | **`0.0` (SILENT UNDERFLOW!)** | **`1.2049599325514436e-180`** | **`1.0000000000000013`** | **Exact rigorous upper bound** |
| **`1.0`** | `5.0` | `5.0` | `5.000000000000006` | **`1.0000000000000013`** | **Exact rigorous upper bound** |
| **`10^{200}`** | `5.0e+200` | **`inf` (OVERFLOW!)** | **`5.0000000000000056e+200`** | **`1.0000000000000013`** | **Exact rigorous upper bound** |

Across **380 orders of magnitude** ($2^{-600} \approx 2.41 \times 10^{-181}$ to $10^{200}$), the `frexp`/`ldexp` enclosure maintains the **exact same tight relative factor `1.0000000000000013`** (strictly $\ge 1$, guaranteeing soundness) with zero underflow and zero overflow!

### 5.3 Conditional Three-Tier Dispatch (Lean Abstraction vs. Python Router) and Zero Silent Error (`OUT_OF_ATLAS`)

**Theorem 5.1 (Conditional Real-and-Float Host Chart Transport & Three-Tier Zero-Silent-Error Dispatch).**
*Compiled Lean 4 Anchors:*
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.rounded_chart_transport_margin_certifies_both_real_and_float_host`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.three_tier_fused_dispatch_zero_silent_error`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.multilayer_depth_error_recursion`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.lipschitz_body_budget_certifies_argmax`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.fused_atlas_compression_crossover`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.amortized_hit_rate_asymptote`
- `AlgebraicInference.Foundations.FiniteStoneZaslavskyCore.card_stoneSpectrum_eq_card_guardQuotient`

We distinguish clearly between the **Lean 4 conditional dispatch abstraction** and the **executable Python router** implementing it:

- **Lean 4 Abstraction (`FusedWholeModelAtlasRuntime.lean`):** Models Tier 1 as a *fast readout chart hit* (`h1` soundness premise), Tier 2 as a *certified compressed-MLP body* (`h2` soundness premise), and Tier 3 as exact fallback. `three_tier_fused_dispatch_zero_silent_error` proves **conditionally on `h1, h2`** that every non-fallback decision equals the exact argmax winner; `rounded_chart_transport_margin_certifies_both_real_and_float_host` proves **conditionally on `hTrans` (real transport bound $\tau$) and `hHost` (rounded host evaluation bound $\eta_x$)** that clearing the rounded margin certifies winner invariance on both real and float hosts (live witness: `winner = 0`, `min_certified_margin_lb = 93/32`, `real_strict = True`, `float_strict = True`).
- **Python Concrete Router (`FusedSubspaceChartRouter`):** Instantiates those soundness conditions via (1) **Tier 1 (Local Top-K Subspace Chart)** using `_scaled_dot_div_with_err`, (2) **Tier 2 (Full-Vocabulary Coarse Cauchy Enclosure)** certifying dominance over all remaining logits $j \notin \text{Top-K}$ via `frexp`/`ldexp` Cauchy bounds, and (3) **Tier 3 (`OUT_OF_ATLAS` Exact Fallback & Online Chart Spawning)** whenever no existing chart clears both bounds (`spawn_chart`), never guessing on marginal queries.

**Live Multi-Chart and Budget Verification (`algebraic_inference.run_all_certificates()`):**
- **Single-Chart Failure vs. Multi-Chart Contraction (`certify_multichart_contraction_exact`):** Against logit margin `2`, a single global chart suffers error `4 > 2` (cannot certify), whereas splitting into local charts contracts error to `1 < 2` (certified!).
- **Multi-Layer Depth Error Recursion (`certify_multilayer_error_budget_exact`):** Propagating exact rational layerwise budgets yields trajectory `["0", "1/4", "5/8"]`, strictly enclosing the measured trajectory error `3/8 <= 5/8`.
- **Self-Growing Atlas Stream (`certify_self_growing_atlas_stream_exact`):** Over 3 streaming queries, `spawns = 2`, `hits = 1`, `final_charts = 2`, `min_certified_hit_margin_lb = 1.9167283904807666`, and **`silent_errors = 0`**.
- **Edit Hodge Curl (`certify_edit_hodge_curl_exact`):** Non-commuting sequential chart edits with commutator `1` enforce an irreducible Hodge $L^2$ curl floor of `1/4`.

---

## 6. Counterexamples, Failure Boundaries and Measured Scope Limits

Every guarantee in `sequence-optim` and `algebraic-inference` carries an explicit boundary separating proved theorems from non-applicable regimes:

| Mechanism | Certified Regime | Explicit Failure Boundary / Counterexample | Formal / Executable Anchor |
| :--- | :--- | :--- | :--- |
| **Doob Martingale Attribution** | Exact `IsProbVec` + refining filtration (`hrefine`, `hadapted`, `hmart`) | Adapted correlated `M_1=(1/4,1/4,-1/4,-1/4)` gives `3/8 != 1/2`; `2^-44` drift gives `3/2^91` gap caught in $\mathbb{Q}$, missed by `1e-12` float | `doob_filtration_martingale_variance_decomposition` |
| **Level-1 vs. Level-3 Scope** | Level-1 holds for arbitrary real weights $\pi$ | Level-1 does **not** certify centered probabilistic variance or stochastic martingales; formal identities do not imply empirical RLHF convergence | `probSecondMoment_eq_probVar_add_sq_mean` |
| **Monte Carlo Prefix Estimates** | Exact conditional expectations on finite filtration | Finite-sample Monte Carlo $\hat{M}_t$ carries sampling variance outside the exact dyadic certificate | `doob_kl_selection_recovers_full_restoring_force` |
| **DPO / Bradley–Terry Scalar Models** | Transitive preference graphs ($H^1 = 0$) | Cyclic $p = 2/3$ RPS 3-edge unit-weighted excess KL risk $\ge 8/225$ (two-sided) and $\ge 1/18$ (tighter one-sided; true infimum $\ln(32/27) \approx 0.1699$); held-out edge $\ge 98/225$ ($\beta \neq 0$) | `SequenceOptim.Training.KLSoftmaxDuality.rps_directed_cycle_pinsker_floor_one_eighteenth` |
| **Muon / LoRA & Newton–Schulz** | Aligned SVD frames $(U_B, R, V_A)$; Newton–Schulz on $(0, \sqrt{3})$ | Unaligned LoRA factors break exact Gram balance; $x = 2 > \sqrt{3}$ maps to $p(2) = -1$ and diverges (`bounded_incomplete`) | `SequenceOptim.Training.MuonSpectralNormGauge.aligned_svd_muon_balanced_invariant` |
| **RoPE & MLA Geometry** | YaRN high-freq invariance; decoupled MLA latents; non-degenerate $\sin\omega_a \neq 0$ | Uniform PI destroys lag-1 induction; coupled static absorption across distinct RoPE frequencies is impossible | `pi_destroys_lag1_induction_plane_witness`, `coupled_rope_frequency_mixing_impossible` |
| **Single-Chart vs. Multi-Chart Routing** | Multi-chart error `1 < margin 2`, conditional on `h1, h2, hTrans, hHost` | Single global chart error `4 > margin 2` triggers `OUT_OF_ATLAS`; `bf16` rounding can flip near-zero real margins (developed in companion paper `P05`) | `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.three_tier_fused_dispatch_zero_silent_error`, `ExactNumerics.IEEE754.FloatCancellationFlipLaw.bf16_vs_fp32_silent_flip` |

**Declaration & Scope Accounting:** Every Lean 4 FQN cited above resolves to a compiled `Primary declaration` (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`, strictly separated from `Compiler auxiliaries`). No finite-instance runtime verification is extrapolated to an unproved universal convergence claim.

---

## 7. Reproducibility Protocol and External Prior-Art Positioning

### 7.1 Offline Zero-Torch Reproducibility (Python 3.10+ Compatible)

All Lean 4 proofs and pure-NumPy/exact-rational runtime auditors execute offline with zero PyTorch dependencies (use `-I -B -O -X utf8` on Python 3.10 and `-I -P -B -O -X utf8` on Python 3.11+):

```bash
# Build Lean 4 packages with zero warnings
lake build VerificationKernel --wfail
lake build ExactNumerics --wfail
lake build EconomicNetworks --wfail
lake build AlgebraicInference --wfail
lake build Relic --wfail
lake build SequenceOptim --wfail

# Install Python distributions and run exact-rational certificate suites
pip install verification-kernel exact-numerics economic-networks algebraic-inference relic-lenses sequence-optim
# Python 3.10: use -I -B -O -X utf8  |  Python 3.11+: use -I -P -B -O -X utf8
python -I -B -O -X utf8 -c "import sequence_optim as so, algebraic_inference as ai; print('SO:', all(v['holds'] for v in so.run_all_certificates().values()), 'AI:', all(v['holds'] for v in ai.run_all_certificates().values()))"
python -I -B -O -X utf8 -m unittest discover -s tests
```

All packages are published under `github.com/OperatorPhoenix/{verification-kernel,exact-numerics,economic-networks,algebraic-inference,relic,sequence-optim}` (`MITNC-1.1` (`LicenseRef-MITNC-1.1`) for code and Lean 4 formalizations; `MITNC-1.1` for prose and manuscripts; target release `2027-01-01`).

### 7.2 Honest Prior-Art Positioning

Every external publication below is verified against primary bibliographic records (see the self-contained **References** section below and `REFERENCES.md`):

- **Direct Preference Optimization — Rafailov, Sharma, Mitchell, Ermon, Manning, & Finn (2023),** *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* (NeurIPS 2023, `arXiv:2305.18290`) and **Azar, M. G., Guo, Z. D., Piot, B., Munos, R., Rowland, M., Valko, M., & Calandriello, D. (2024),** *A General Theoretical Paradigm to Understand Learning from Human Preferences* (AISTATS 2024, `PMLR 238:4447–4455`, `arXiv:2310.12036`): Formulated DPO and generalized pairwise $\Psi$PO/IPO objectives. Our contribution proves exact, machine-checked Condorcet RPS Pinsker lower bounds on the unit-weighted 3-edge directed cycle (`8/225` general two-sided holonomy bound and tighter `1/18` one-sided non-positive-edge bound—strictly below the exact convex infimum $\ln(32/27) \approx 0.1699$—plus `98/225` held-out reversal for $\beta \neq 0$) with exact rational runtime witnesses.
- **Combinatorial Hodge Theory for Ranking — Jiang, Lim, Yao, & Ye (2011),** *Statistical ranking and combinatorial Hodge theory* (Mathematical Programming, Series B, 127(1), 203–244, `DOI: 10.1007/s10107-010-0419-x`): Introduced Hodge decomposition of pairwise comparisons into gradient (transitive) and harmonic (cyclic) flows. Our contribution connects the vanishing cycle sum of transitive coboundaries directly to exact rational binary-KL Pinsker floors in DPO and to non-commuting edit Hodge curl floors in `algebraic-inference`.
- **Parallel Linear Transformers with Delta Rule — Yang, Wang, Zhang, Shen, & Kim (2024),** *Parallelizing Linear Transformers with the Delta Rule over Sequence Length* (NeurIPS 2024, `arXiv:2406.06484`): Introduced hardware-efficient parallel DeltaNet training. Our contribution formalizes bounded-write associative memory invariants (`DeltaNetActionSuffix`) alongside RoPE/MLA commutant obstructions and Muon polar steepest-descent gauge laws in Lean 4.
- **Floating-Point Error Analysis — Higham (2002),** *Accuracy and Stability of Numerical Algorithms* (2nd ed., SIAM, `DOI: 10.1137/1.9780898718027`): Established rigorous rounding-error analysis for inner products and norms. Our contribution implements exponent-factored `frexp`/`ldexp` upper-bound enclosures certified against both real and rounded floating-point hosts (`rounded_chart_transport_margin_certifies_both_real_and_float_host`), eliminating silent underflow at $2^{-600}$ and overflow at $10^{200}$ while guaranteeing zero silent errors via `OUT_OF_ATLAS` exact fallback.

---

## 8. References

1. Mohammad Gheshlaghi Azar, Zhaohan Daniel Guo, Bilal Piot, Remi Munos, Mark Rowland, Michal Valko, & Daniele Calandriello (2024). *A General Theoretical Paradigm to Understand Learning from Human Preferences*. AISTATS 2024, Proceedings of Machine Learning Research (PMLR), Vol. 238, pp. 4447-4455. `arXiv:2310.12036; PMLR 238:4447-4455`.
2. Jeremy Bernstein, & Laker Newhouse (2024). *Old Optimizer, New Norm: An Anthology*. arXiv preprint. `arXiv:2409.20325`.
3. Ralph A. Bradley, & Milton E. Terry (1952). *Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons*. Biometrika, 39(3/4), 324-345. `DOI: 10.1093/biomet/39.3-4.324`.
4. John H. Conway, & Neil J. A. Sloane (1999). *Sphere Packings, Lattices and Groups (3rd ed.)*. Grundlehren der mathematischen Wissenschaften, Vol. 290, Springer. `DOI: 10.1007/978-1-4757-6568-7; ISBN: 978-0-387-98585-5`.
5. DeepSeek-AI (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model*. arXiv technical report. `arXiv:2405.04434`.
6.  DeepSeek-AI, Aixin Liu, Bei Feng, Bing Xue, Bingxuan Wang, Bochao Wu, et al. (2024). *DeepSeek-V3 Technical Report*. arXiv technical report (DOI: 10.48550/arXiv.2412.19437). `arXiv:2412.19437`.
7. Nicholas J. Higham (2002). *Accuracy and Stability of Numerical Algorithms (2nd ed.)*. Society for Industrial and Applied Mathematics (SIAM). `DOI: 10.1137/1.9780898718027`.
8. Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, & Weizhu Chen (2022). *LoRA: Low-Rank Adaptation of Large Language Models*. International Conference on Learning Representations (ICLR 2022). `arXiv:2106.09685`.
9. Xiaoye Jiang, Lek-Heng Lim, Yuan Yao, & Yinyu Ye (2011). *Statistical ranking and combinatorial Hodge theory*. Mathematical Programming, Series B, 127(1), 203-244. `DOI: 10.1007/s10107-010-0419-x`.
10. Bowen Peng, Jeffrey Quesnelle, Honglu Fan, & Enrico Shippole (2024). *YaRN: Efficient Context Window Extension of Large Language Models*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.00071`.
11. Rafael Rafailov, Archit Sharma, Eric Mitchell, Stefano Ermon, Christopher D. Manning, & Chelsea Finn (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model*. Advances in Neural Information Processing Systems (NeurIPS 2023, Oral). `arXiv:2305.18290`.
12. Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models*. arXiv preprint. `arXiv:2402.03300`.
13. Jianlin Su, Murtadha Ahmed, Yu Lu, Shengfeng Pan, Bo Wen, & Yunfeng Liu (2024). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. Neurocomputing, 568, 127063. `DOI: 10.1016/j.neucom.2023.127063; arXiv:2104.09864`.
14. Yunhao Tang, & Rémi Munos (2025). *On a few pitfalls in KL divergence gradient estimation for RL*. arXiv preprint (DOI: 10.48550/arXiv.2506.09477). `arXiv:2506.09477`.
15. Teun van der Weij, Paul M. Schindler, Joschka Braun, Gabriel Wu, Richard Qi, Buck Shlegeris, & Alexander Meinke (2026). *Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition*. arXiv preprint (DOI: 10.48550/arXiv.2612.04323). `arXiv:2612.04323`.
16. Guangxuan Xiao, Yuandong Tian, Beidi Chen, Song Han, & Mike Lewis (2024). *Efficient Streaming Language Models with Attention Sinks*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.17453`.
17. Songlin Yang, Jan Kautz, & Ali Hatamizadeh (2024). *Gated Delta Networks: Improving Mamba2 with Delta Rule*. arXiv preprint (DOI: 10.48550/arXiv.2412.06464). `arXiv:2412.06464`.
18. Songlin Yang, Bailin Wang, Yu Zhang, Yikang Shen, & Yoon Kim (2024). *Parallelizing Linear Transformers with the Delta Rule over Sequence Length*. Advances in Neural Information Processing Systems (NeurIPS 2024). `arXiv:2406.06484`.
