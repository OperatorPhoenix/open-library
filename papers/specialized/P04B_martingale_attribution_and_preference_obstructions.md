# P04B — Three-Level Doob Martingale Credit Attribution, Zero-Slack Exact Dyadic Auditing, and Condorcet Preference Obstructions for Scalar Alignment

> **Specialized External Edition (`P04B`):** Standalone manuscript targeting the statistical learning theory, reinforcement-learning alignment, and computational social-choice community (companion to the integrated Open Research Library paper `P04` and the sequence-architecture/optimization/inference companion edition `P04A`).
> **Owning Packages:** `sequence-optim` (`SequenceOptim.*`), `algebraic-inference` (`AlgebraicInference.*`), `verification-kernel` (`VerificationKernel.*`)
> **Repository Organization:** `github.com/OperatorPhoenix/{verification-kernel,algebraic-inference,sequence-optim}`
> **Licensing:** Software and Lean 4 formalizations under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); manuscript prose under `MITNC-1.1`
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Provenance:** Research questions, mathematical architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 formalizations and executable verifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Post-training alignment of autoregressive sequence models relies heavily on two statistical mechanisms: token-level credit assignment of KL-regularized policy updates across multi-token rollouts, and scalar reward fitting from pairwise human preferences (Bradley–Terry modeling and Direct Preference Optimization). Both mechanisms harbor fundamental mathematical obstructions that floating-point implementations routinely obscure. First, standard tokenwise KL projection dilutes a single-turn behavioral decision across an $L$-token rollout by $1/L$, while empirical verification scripts routinely conflate algebraic weighted second-moment sums with centered probabilistic variance or true filtrated Doob martingale orthogonality—and IEEE-754 `binary64` auditors with `1e-12` tolerances silently certify sub-epsilon non-martingale drift. Second, because any scalar reward induces an exact 1-coboundary $d_0(r)(i, j) = r_i - r_j$ whose directed cycle sum vanishes identically, scalar preference optimizers face an unavoidable topological KL floor whenever pairwise preferences exhibit Condorcet cycles.

We present a machine-checked Lean 4 formalization (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`) and exact-rational (`fractions.Fraction`) auditing library (`sequence-optim`) establishing two interlocking frameworks:
1. **Strict Three-Level Doob Martingale Attribution Hierarchy & Exact Dyadic Auditing:** We prove that rollout-uniform KL projection attenuates a first-token restoring force by exactly $1/L$, leaking $(L - 1)/L$ into within-class residual (`apollo_uniform_kl_first_token_slope`, `apollo_uniform_kl_within_class_leak`), whereas prefix-increment Doob projection recovers 100% of the restoring slope with zero leak across all horizons $L$ (`doob_kl_selection_recovers_full_restoring_force`). Crucially, we formally stratify Level-1 algebraic weighted second-moment identities (`doob_martingale_variance_pythagorean`), Level-2 centered probabilistic variance decompositions (`probabilistic_centered_variance_pythagorean`), and Level-3 refining prefix-filtration Doob martingale decompositions (`doob_filtration_martingale_variance_decomposition`), quantified by the exact bias identity $\sum_y \pi(y) X(y)^2 = \mathrm{probVar}_\pi(X) + (\mathrm{probMean}_\pi(X))^2$. In exact dyadic `Fraction` arithmetic, our auditor verifies both uniform (`var_total = 1/2`) and asymmetric (`pi = (1/8, 3/8, 1/4, 1/4)`, `var_total = 25/2`) filtrations while failing closed on non-simplex weights (`sum = 2`), nonzero-mean increments, an adapted zero-mean correlated non-martingale (`sum_step_var = 3/8 != 1/2`), and a single-entry $2^{-44}$ filtration drift whose exact variance gap $3 / 2^{91} \approx 1.21 \times 10^{-27}$ silently passes `1e-12` float64 checks.
2. **Condorcet Rock–Paper–Scissors (RPS) Holonomy Floors, Exact Convex Infimum, and Held-Out Reversal:** On the unit-weighted 3-edge directed cycle $C_3$ with constant cyclic preference $P_{\text{RPS}} = 2/3$, we prove two machine-checked rational Pinsker lower bounds on the **same** unaveraged 3-edge excess KL risk $\sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}(2/3 \,\|\, \sigma(\beta d_0(r)(e)))$: a general two-sided holonomy floor `8/225` ($\approx 0.035556$, `rps_uniform_pinsker_floor_exact`) and a strictly tighter (`25/16 = 1.5625×`) one-sided non-positive-edge floor `1/18` ($\approx 0.055556$, `rps_directed_cycle_pinsker_floor_one_eighteenth`). We prove explicitly that neither rational Pinsker bound is attained on the 3-edge sum, whose unique global convex infimum is $3 D_{\text{KL}}(2/3 \,\|\, 1/2) = \ln(32/27) \approx 0.169899$ (`3.058×` larger than `1/18`), and that fitting any two cycle edges to zero training error under $\beta \neq 0$ reverses the held-out third edge from $2/3$ to $1/5$ with held-out excess KL risk $\ge 98/225 \approx 0.4356$ (exact value $\ln(5/3) \approx 0.5108$; `rps_heldOut_excess_risk_ge_98_over_225`). We further formalize exact Onsager–housekeeping Pythagorean decomposition of log-odds MSE, Kolmogorov cycle-odds equivalence, non-commutative SFT/DPO order-reversal sign flips, and exact policy-gradient Trait Selection Decomposition (GRPO TSD).

**Relationship to Integrated Companion `P04`:** Integrated paper `P04` (*Sequence Optimization and Algebraic Inference*) presents a cross-domain survey uniting alignment attribution, preference holonomy, hybrid sequence memory, and scaling-safe routing. This specialized edition `P04B` develops the martingale credit-attribution theory, exact dyadic filtration auditing, GRPO trait selection decomposition, and Condorcet/Hodge preference obstructions independently with complete hypotheses, derivations, fresh asymmetric/counterexample tables, and statistical/social-choice prior art; the DeltaNet, RoPE/MLA, Muon/LoRA, and `E₈`/`frexp`-`ldexp` runtime results live in companion edition `P04A`.

---

## 1. Introduction and Research Questions

When reinforcement learning from human feedback (RLHF) or Direct Preference Optimization (DPO; Rafailov et al. 2023) updates an autoregressive language model, theoretical analyses invoke two core probabilistic abstractions: martingale decompositions of sequential credit over token trajectories, and variational KL-to-reward dualities over pairwise preference graphs. In practice, both abstractions are frequently applied outside their exact hypotheses, producing subtle statistical artifacts:

- **Research Question 1 (Horizon Dilution and Martingale Conflation):** Suppose a behavioral trait $z(y)$ is decided at a single early turn $t = 0$ of an $L$-token rollout while the remaining $L - 1$ tokens follow the reference policy $\pi_{\text{ref}}$. Why does uniform tokenwise KL attribution lose $(L - 1)/L$ of the restoring force, and what exact mathematical hierarchy separates a purely algebraic weighted sum from a genuine refining-filtration Doob martingale variance decomposition? Furthermore, why do standard IEEE-754 `binary64` verification tests silently accept broken filtrations?
- **Research Question 2 (Topological Obstructions to Scalar Preference Fitting):** When pairwise human or institutional preferences contain a Condorcet cycle (e.g., Rock–Paper–Scissors with $P(i \succ j) = 2/3$ around a 3-cycle), what is the exact mathematical gap between (i) the general two-sided holonomy Pinsker bound (`8/225`), (ii) the one-sided non-positive coboundary edge Pinsker bound (`1/18`), and (iii) the true global convex KL infimum ($\ln(32/27)$) on the unit-weighted 3-edge cycle? What happens when a scalar optimizer fits two cycle edges to zero training loss and evaluates on the held-out third edge?
- **Research Question 3 (Non-Commutative Post-Training & Within-Class Selection):** How do sampled Group Relative Policy Optimization (GRPO; Shao et al. 2024) updates decompose into between-trait selection $\hat{S}$ and orthogonal within-class drift $\hat{W}$, and why do sequential state-dependent post-training stages (such as SFT followed by DPO versus DPO followed by SFT) fail to commute?

We resolve all three questions with machine-checked Lean 4 proofs (`sequence-optim` and `algebraic-inference`) paired with zero-slack exact `Fraction` auditors. Throughout, we distinguish strictly between exact finite-distribution algebraic/probabilistic identities and empirical training convergence claims on large-scale neural checkpoints.

```text
Statistical Alignment & Preference Obstruction Architecture (P04B Scope)
  │
  ├──► [Part I: Sequential Credit Attribution]
  │      • Uniform KL projection -> 1/L slope dilution, (L-1)/L leak into within-class residual
  │      • Doob prefix-increment projection -> 100% restoring force recovery, 0 leak for all L >= 1
  │      • Strict 3-Level Hierarchy: Level 1 (Algebraic) < Level 2 (Centered probVar) < Level 3 (Refining Filtration)
  │      • Exact Fraction auditor refuses: sum(pi)!=1, nonzero mean, correlated adapted M_1, & 2^-44 drift (gap 3/2^91)
  │      • GRPO TSD sum rule (S_hat=11/16, W_hat=-5/16, direct_proj=3/8) & k3 Bregman KL duality
  │
  └──► [Part II: Preference Holonomy & Post-Training Non-Commutativity]
         • Scalar reward d0(r) = r_i - r_j has exact zero cycle sum -> impossible to fit Condorcet cycles
         • Unit-weighted 3-edge RPS sum: 8/225 (two-sided) < 1/18 (one-sided) < ln(32/27) ≈ 0.1699 (true convex inf)
         • Held-out 3rd-edge reversal (beta != 0): q = 1/5, KL = ln(5/3) ≈ 0.5108 >= 98/225
         • Onsager-housekeeping log-odds MSE Pythagorean identity & Kolmogorov cycle-odds equivalence
         • Lie commutator & order-reversal sign flip between sequential SFT and DPO stages
```

---

## 2. Notation and Finite-Distribution Preliminaries

Let $\Omega$ be a finite outcome space (for example, a finite rollout batch or complete finite tree of token trajectories). A weight vector $\pi : \Omega \to \mathbb{R}$ is a **probability simplex vector** (`IsProbVec π`) if $\pi(y) \ge 0$ for all $y \in \Omega$ and $\sum_{y \in \Omega} \pi(y) = 1$, and a **strict probability vector** (`IsStrictProbVec π`) if additionally $\pi(y) > 0$ for all $y \in \Omega$. For any observable $X : \Omega \to \mathbb{R}$, define its weighted expectation, weighted second moment, and centered variance:

$$\mathrm{probMean}_\pi(X) := \sum_{y \in \Omega} \pi(y) X(y), \qquad \mathrm{probSecondMoment}_\pi(X) := \sum_{y \in \Omega} \pi(y) X(y)^2,$$

$$\mathrm{probVar}_\pi(X) := \sum_{y \in \Omega} \pi(y) \bigl(X(y) - \mathrm{probMean}_\pi(X)\bigr)^2.$$

For a discrete horizon $L \ge 1$ and prefix process $M : \mathrm{Fin}(L + 1) \to \Omega \to \mathbb{R}$, the step-$t$ increment is $\Delta M_t(y) := M_{t+1}(y) - M_t(y)$ ($t \in \mathrm{Fin} L$), telescoping identically to $\sum_{t=0}^{L-1} \Delta M_t(y) = M_L(y) - M_0(y)$ (`doobInc_sum_eq_total`). A sequence of discrete partitions $\mathrm{pref}_t : \Omega \to \mathbb{N}$ ($t \in \mathrm{Fin}(L + 1)$) forms a **refining prefix filtration** (`hrefine`) if $\mathrm{pref}_{t+1}(y_1) = \mathrm{pref}_{t+1}(y_2) \implies \mathrm{pref}_t(y_1) = \mathrm{pref}_t(y_2)$. The process $M$ is **adapted** (`hadapted`) if $M_t$ is constant on each $\mathrm{pref}_t$-fiber, and satisfies the **martingale increment condition** (`hmart`) if on every $\mathrm{pref}_t$-fiber $c$,

$$\sum_{y \in \Omega \,:\, \mathrm{pref}_t(y) = c} \pi(y)\,\Delta M_t(y) = 0.$$

On a finite directed preference graph $G = (V, E)$, let $d_0(r)(i, j) := r(i) - r(j)$ denote the graph gradient (1-coboundary) of a scalar reward $r : V \to \mathbb{R}$, $\sigma(t) := (1 + e^{-t})^{-1}$ the logistic sigmoid, and $D_{\text{KL}}(p \,\|\, q) := p \ln\frac{p}{q} + (1 - p) \ln\frac{1 - p}{1 - q}$ the binary Kullback–Leibler divergence for $p, q \in (0, 1)$.

---

## 3. Three-Level Doob Martingale Attribution and Zero-Slack Exact Dyadic Auditing

### 3.1 The `1/L` Uniform Dilution Pathology vs. Prefix-Increment Exactness

Consider an $L$-token rollout in which a model commits to a behavioral trait $z(y)$ at token $t = 0$ under a restoring KL penalty $\kappa_0(y) = c_0 + \gamma_1 (z(y) - p)$ while all subsequent tokens $t \in \{1, \dots, L - 1\}$ match the reference policy ($\kappa_t(y) = 0$). A naive rollout-uniform attribution regresses tokenwise penalties against the constant rollout-level deviation $(z(y) - p)$.

**Theorem 3.1 (`1/L` Uniform Dilution vs. Full Prefix-Increment Recovery).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.apollo_uniform_kl_first_token_slope`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.apollo_uniform_kl_within_class_leak`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.apollo_uniform_kl_leak_fraction_pos`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.doob_martingale_score_decomposition`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.doob_kl_selection_recovers_full_restoring_force`

1. **Horizon Attenuation & Within-Class Leak:** Projecting first-token restoring force $\kappa_0$ uniformly across an $L$-token horizon attenuates the attributed selection slope to $\gamma_{\text{unif}} = \gamma_1 / L$ (`apollo_uniform_kl_first_token_slope`), leaking a strictly positive fraction $(L - 1)/L$ of a purely restoring KL penalty into the within-class residual $W^{\text{KL}}$ whenever $L \ge 2$ (`apollo_uniform_kl_within_class_leak`, `apollo_uniform_kl_leak_fraction_pos`). As $L$ grows into multi-thousand-token reasoning traces, uniform attribution makes single-turn trait decisions appear nearly invisible.
2. **Zero-Leak Prefix-Increment Recovery:** Projecting tokenwise forces $\kappa_t(y) = b_t(y) + \gamma_1 \Delta M_t(y)$ onto pairwise orthogonal prefix increments $\Delta M_t$ recovers **100% of the restoring slope $\gamma_1$** across arbitrary horizon $L \ge 1$ (`doob_kl_selection_recovers_full_restoring_force`) while preserving the rollout score transfer decomposition (`doob_martingale_score_decomposition`).
3. **Temporal Cutset Localization:** In the companion cross-domain synthesis formalization, whenever all martingale increments vanish outside a temporal cutset $T \subseteq \mathrm{Fin} L$ (such as a single sleeper-fork token), 100% of the Level-3 centered variance $\mathrm{probVar}_\pi(M_L - M_0)$ localizes identically onto $\sum_{t \in T} \mathrm{probVar}_\pi(\Delta M_t)$ with zero $1/L$ dilution.

### 3.2 Formal Stratification of Attribution Levels 1, 2, and 3

A recurring error in empirical ML papers is proving or checking an algebraic sum-of-squares identity and reporting it as a "Doob martingale variance theorem" without verifying probability-simplex normalization, centering, or filtration adaptedness. `sequence-optim` separates three strictly nested formal levels:

**Theorem 3.2 (Three-Level Martingale Attribution Hierarchy and Exact Bias Gap).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.probSecondMoment_eq_probVar_add_sq_mean`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.doob_martingale_variance_pythagorean`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.probabilistic_centered_variance_pythagorean`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.filtration_martingale_inc_mean_zero`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.filtration_martingale_inc_orthogonal`
- `SequenceOptim.Training.CertifiedTraitSelectionDynamics.doob_filtration_martingale_variance_decomposition`

1. **Exact Second-Moment vs. Variance Gap:** Under `IsProbVec π`, every observable $X$ satisfies the exact bias identity $\mathrm{probSecondMoment}_\pi(X) = \mathrm{probVar}_\pi(X) + (\mathrm{probMean}_\pi(X))^2$ (`probSecondMoment_eq_probVar_add_sq_mean`). Hence weighted second moments equal centered variance if and only if $\mathrm{probMean}_\pi(X) = 0$.
2. **Level 1 — Algebraic Weighted Second-Moment Identity (`doob_martingale_variance_pythagorean`):** For **arbitrary** real weights $\pi : \Omega \to \mathbb{R}$ (not required to be nonnegative or sum to $1$) and pairwise orthogonal increments $\sum_y \pi(y)\Delta M_u(y)\Delta M_t(y) = 0$ ($u \neq t$),
   $$\sum_{y \in \Omega} \pi(y) \sum_{t=0}^{L-1} (\Delta M_t(y))^2 = \sum_{y \in \Omega} \pi(y) \bigl(M_L(y) - M_0(y)\bigr)^2.$$
   No probabilistic variance or martingale conclusion is licensed at Level 1.
3. **Level 2 — Centered Probabilistic Variance Decomposition (`probabilistic_centered_variance_pythagorean`):** Adding `IsProbVec π` and explicit zero-mean increments ($\mathrm{probMean}_\pi(\Delta M_t) = 0$ for all $t$) upgrades Level 1 to exact centered variance additivity $\sum_{t=0}^{L-1} \mathrm{probVar}_\pi(\Delta M_t) = \mathrm{probVar}_\pi(M_L - M_0)$. Still, Level 2 assumes pairwise orthogonality directly rather than deriving it from a filtration.
4. **Level 3 — Refining Prefix-Filtration Doob Martingale Decomposition (`doob_filtration_martingale_variance_decomposition`):** Given `IsProbVec π`, a refining filtration `hrefine`, adaptedness `hadapted`, and fiberwise martingale condition `hmart`, Lean **derives** both zero-mean increments (`filtration_martingale_inc_mean_zero`) and cross-step orthogonality (`filtration_martingale_inc_orthogonal`) directly from the filtration tower, deducing
   $$\sum_{t=0}^{L-1} \mathrm{probVar}_\pi(\Delta M_t) = \mathrm{probVar}_\pi(M_L - M_0).$$

To prevent silent level inflation at runtime, `sequence-optim`'s Semantic `C14` v3 receipt validator explicitly forbids Level-1 `algebraic_identity` receipts from emitting `var_total` or claiming probabilistic variance.

### 3.3 Exact Dyadic Auditing: Uniform, Asymmetric, Correlated, and `2^{-44}` Counterexamples

To demonstrate how the three-level hierarchy behaves on concrete finite trees—and why IEEE-754 floating-point tolerances fail silently—we execute `sequence_optim.certify_doob_martingale_variance_exact`, `certify_probabilistic_variance_decomposition_exact`, and `certify_weighted_pythagorean_identity_exact` across **six live exact-rational test cases** on a 4-outcome binary prefix tree ($\mathcal{F}_0 = \{\{0,1,2,3\}\}$, $\mathcal{F}_1 = \{\{0,1\}, \{2,3\}\}$, $\mathcal{F}_2 = \{\{0\}, \{1\}, \{2\}, \{3\}\}$):

1. **Exact Uniform Filtration:** $\pi = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$, $M_0 = (0,0,0,0)$, $M_1 = (\frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2})$, $M_2 = (1, 0, 0, -1)$. Step variances are $\frac{1}{4} + \frac{1}{4} = \frac{1}{2} = \mathrm{probVar}_\pi(M_2 - M_0)$.
2. **Exact Asymmetric Filtration:** Non-uniform probabilities $\pi = (\frac{1}{8}, \frac{3}{8}, \frac{1}{4}, \frac{1}{4})$ with terminal trait $M_2 = (5, 1, -2, -6)$. Exact fiberwise conditional expectations give $M_1 = (2, 2, -4, -4)$ (since $\frac{1}{8}\cdot 5 + \frac{3}{8}\cdot 1 = 1 = \frac{1}{2}\cdot 2$ and $\frac{1}{4}(-2) + \frac{1}{4}(-6) = -2 = \frac{1}{2}(-4)$) and $M_0 = (-1, -1, -1, -1)$. Both `var_total` and `sum_step_var` equal exact **`25/2`** with `measured_error = 0`!
3. **Non-Simplex Weights ($\pi = (\frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2})$, $\sum \pi = 2$):** Passes Level-1 algebraic certification (`weighted_second_moment_total = 1`, `sum_weighted_step_second_moments = 1`, `error = 0`), yet is **refused at Level 3** (`holds = False`, `var_total = None`, `bounded_incomplete`) because `IsProbVec π` fails.
4. **Nonzero-Mean Increments (`L2_nonzero_mean`):** Under uniform $\pi = (\frac{1}{4})^4$, $M_0 = (0)^4$, $M_1 = (\frac{1}{2})^4$, $M_2 = (1, 1, 0, 0)$ yields `total_mean = 1/2`, `var_total = 1/4`, and `second_moment_total = 1/2 = 1/4 + (1/2)^2`. Refused at Level 2 (`holds = False`, `bounded_incomplete`).
5. **Adapted Zero-Mean Correlated Non-Martingale:** Under uniform $\pi = (\frac{1}{4})^4$ and $M_2 = (1, 0, 0, -1)$, set $M_1 = (\frac{1}{4}, \frac{1}{4}, -\frac{1}{4}, -\frac{1}{4})$. Here $M_1$ is strictly $\mathcal{F}_1$-adapted and both increments $\Delta M_0 = (\frac{1}{4}, \frac{1}{4}, -\frac{1}{4}, -\frac{1}{4})$ and $\Delta M_1 = (\frac{3}{4}, -\frac{1}{4}, \frac{1}{4}, -\frac{3}{4})$ have exact zero global mean, yet $\mathbb{E}[\Delta M_1 \mid \{0, 1\}] = \frac{1}{4} \neq 0$ (`hmart` fails). Consequently $\mathrm{Cov}(\Delta M_0, \Delta M_1) = \frac{1}{16} \neq 0$, giving `sum_step_var = 1/16 + 5/16 = 3/8 != 1/2 = var_total` (refused `bounded_incomplete`).
6. **Sub-Epsilon Single-Entry `2^{-44}` Drift:** Perturb a single entry $M_1(0) \mapsto \frac{1}{2} + 2^{-44}$ ($\approx \frac{1}{2} + 5.684 \times 10^{-14}$). This violates both adaptedness on $\{0, 1\}$ and `hmart` by $2^{-46}$, yielding exact `sum_step_var = 1237940039285380274899124227 / 2475880078570760549798248448` where the denominator is $2^{91}$ and the exact variance gap is **$3 / 2^{91} \approx 1.21 \times 10^{-27}$**—fifteen orders of magnitude smaller than standard `1e-12` tolerances and eleven orders of magnitude below `binary64` machine epsilon ($2^{-52} \approx 2.22 \times 10^{-16}$)!

| Live Audit Case | Level Tested | `var_total` | `sum_step_var` (Exact $\mathbb{Q}$) | Gap vs. Float `1e-12` | Exact Auditor Verdict |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Exact Uniform Tree** | Level 3 | `1/2` | `1/2` | `0` (Float PASS) | **`holds = True` (`exact`)** |
| **Exact Asymmetric Tree** (`1/8, 3/8, 1/4, 1/4`) | Level 3 | `25/2` | `25/2` | `0` (Float PASS) | **`holds = True` (`exact`)** |
| **Non-Simplex Weights** ($\sum \pi = 2$) | Level 1 vs. 3 | `None` (L3) | `1` (L1 2nd mom.) | L1 PASS / L3 FAIL | **L1 `exact` / L3 `bounded_incomplete`** |
| **Nonzero-Mean Increments** | Level 2 | `1/4` | `1/4` (`2nd mom = 1/2`) | Mean bias `1/2` | **`holds = False` (`bounded_incomplete`)** |
| **Adapted Correlated Non-Martingale** | Level 3 | `1/2` | `3/8` | `1/8` (Float FAIL) | **`holds = False` (`bounded_incomplete`)** |
| **Single-Entry `2^{-44}` Drift** | Level 3 | `1/2` | `...4227 / 2^91` | `3 / 2^91` (**Float SILENT PASS!**) | **`holds = False` (`bounded_incomplete`)** |

### 3.4 Exact GRPO Trait Selection Decomposition and `k_3` Bregman KL Duality

For group-relative policy updates (GRPO; Shao et al. 2024), `sequence-optim` formalizes exact finite-sample decomposition of advantage-weighted score gradients into between-trait selection $\hat{S}$ and orthogonal within-class drift $\hat{W}$ (`SequenceOptim.Training.CertifiedTraitSelectionDynamics.grpo_sampled_direction_split_exact`, `SequenceOptim.Training.CertifiedTraitSelectionDynamics.grpo_sampled_tsd_sum_rule_exact`, `SequenceOptim.Training.CertifiedTraitSelectionDynamics.sampled_withinResidual_orthogonal_binary`), together with a Simpson-confounder within-class sign-reversal witness (`SequenceOptim.Training.CertifiedTraitSelectionDynamics.simpson_confounder_within_class_witness`) and natural-gradient annihilation of within-class drift (`SequenceOptim.Training.CertifiedTraitSelectionDynamics.tabular_natural_gradient_annihilates_within_class`). Live exact-rational evaluation via `sequence_optim.certify_grpo_tsd_sum_rule_exact` verifies `S_hat = 11/16`, `W_hat = -5/16`, `direct_proj = 11/16 - 5/16 = 3/8`, `measured_error = 0`, and `within_orth_err = 0`.

In parallel, for the non-negative Bregman KL estimator $k_3(r) := e^r - r - 1$ used in GRPO regularization, `SequenceOptim.Training.CertifiedTraitSelectionDynamics.k3_expectation_eq_forward_klDiv` proves under **strict positivity** (`IsStrictProbVec π`, `IsStrictProbVec π_ref`) that $\mathbb{E}_\pi[k_3(\ln(\pi_{\text{ref}}/\pi))] = D_{\text{KL}}(\pi \,\|\, \pi_{\text{ref}})$, while `k3_grad_excess_nonneg` proves the scalar convexity inequality $0 \le (e^r - 1) - r$ quantifying the nonnegativity of reverse-KL gradient excess over forward-KL linear approximations. We emphasize explicitly that these theorems are exact finite-distribution identities; they do not claim empirical RLHF or GRPO optimization convergence on neural networks.

---

## 4. Condorcet Preference Holonomy Obstructions for Scalar Alignment

### 4.1 Gibbs Variational Duality, Coboundaries, and Kolmogorov Cycle-Odds Equivalence

In Bradley–Terry paired-comparison models (Bradley & Terry 1952) and Direct Preference Optimization (Rafailov et al. 2023), an exponential-family policy $\pi_\theta(y \mid x) \propto \pi_{\text{ref}}(y \mid x) \exp(\beta^{-1} r(x, y))$ solves the KL-regularized reward objective uniquely via the Gibbs variational identity (`AlgebraicInference.Foundations.GibbsAndRLHF.gibbs_variational_identity`, `SequenceOptim.Training.KLSoftmaxDuality.rlhf_kl_variational_identity`). Canceling the prompt partition function $Z(x)$ (`DPOHodge.dpo_partition_cancellation`) forces the implied pairwise win probabilities on every edge $e = (i, j)$ to take the exact 1-coboundary form

$$q_r(i \succ j) = \sigma\!\bigl(\beta\, d_0(r)(i, j)\bigr) = \frac{1}{1 + \exp(-\beta(r_i - r_j))}.$$

When can a pairwise preference field $P : E \to (0, 1)$ with log-odds $\omega_P(e) := \ln\frac{P(e)}{1 - P(e)}$ be represented without error by a scalar reward $r$?

**Theorem 4.1 (Kolmogorov Cycle-Odds Characterization & Onsager–Housekeeping Pythagorean Identity).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.KLSoftmaxDuality.dpo_onsager_housekeeping_pythagorean`
- `SequenceOptim.Training.KLSoftmaxDuality.dpo_onsager_housekeeping_floor`
- `SequenceOptim.Training.KLSoftmaxDuality.dpo_logOddsMSE_zero_iff_kolmogorov_odds_cycle`
- `SequenceOptim.Training.KLSoftmaxDuality.dpo_kolmogorov_odds_cycle_iff_bradley_terry_scores`
- `SequenceOptim.Training.KLSoftmaxDuality.dpo_hodge_flat_iff_additive_reward`

1. **Exact Coboundary Equivalence:** Log-odds mean-squared error vanishes for a Bradley–Terry/DPO scalar reward **if and only if** the multiplicative odds product around every closed walk equals $1$ (equivalently, every directed cycle holonomy $\sum_{e \in C} \omega_P(e) = 0$; `dpo_logOddsMSE_zero_iff_kolmogorov_odds_cycle`, `dpo_kolmogorov_odds_cycle_iff_bradley_terry_scores`), mirroring the combinatorial Hodge decomposition of pairwise comparisons (Jiang et al. 2011).
2. **Onsager–Housekeeping Pythagorean Split:** For any pairwise log-odds field $\omega_P$, the log-odds MSE of any scalar reward decomposes orthogonally into a reducible gradient mismatch plus an irreducible harmonic ("housekeeping") cycle-curl floor (`dpo_onsager_housekeeping_pythagorean`, `dpo_onsager_housekeeping_floor`).

### 4.2 Dual Condorcet RPS Pinsker Floors (`8/225` vs. `1/18`) vs. Exact Convex Infimum `ln(32/27)`

To translate cycle holonomy from log-odds MSE into the actual **binary-KL DPO excess risk**, consider the unit-weighted 3-edge directed cycle graph $C_3 = (\mathrm{Fin} 3, \{(0,1), (1,2), (2,0)\})$ equipped with a symmetric Condorcet Rock–Paper–Scissors preference distribution $P_{\text{RPS}}(e) = \frac{2}{3}$ on every edge $e \in \mathrm{Fin} 3$ (log-odds $\omega_P(e) = \ln 2$, total holonomy $H = 3 \ln 2$, cycle odds product $2^3 = 8$). Define the **unaveraged, unit-weighted 3-edge excess KL risk**:

$$\mathcal{R}_{C_3}(\beta, r) := \mathrm{dpoExcessRisk}(C_3, \mathbf{1}, P_{\text{RPS}}, \beta, r) = \sum_{e \in \mathrm{Fin} 3} D_{\text{KL}}\!\left(\frac{2}{3} \,\Big\|\, \sigma(\beta\, d_0(r)(e))\right).$$

**Theorem 4.2 (Dual Rational Pinsker Floors, Exact Non-Attained Gap to $\ln(32/27)$, and Held-Out Reversal).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.KLSoftmaxDuality.binary_kl_ge_two_sq`
- `SequenceOptim.Training.KLSoftmaxDuality.pinsker_inequality`
- `SequenceOptim.Training.KLSoftmaxDuality.condorcetPinskerFloor`
- `SequenceOptim.Training.KLSoftmaxDuality.condorcetPinskerFloor_pos`
- `SequenceOptim.Training.KLSoftmaxDuality.rps_uniform_pinsker_floor_exact`
- `SequenceOptim.Training.KLSoftmaxDuality.rps_directed_cycle_pinsker_floor_one_eighteenth`
- `SequenceOptim.Training.KLSoftmaxDuality.rps_heldOut_excess_risk_ge_98_over_225`

For **every** scalar reward $r : \mathrm{Fin} 3 \to \mathbb{R}$ and **every** inverse temperature $\beta \in \mathbb{R}$:

1. **General Two-Sided Holonomy Floor (`8/225`, `rps_uniform_pinsker_floor_exact`):** Since $\sum_{e=0}^2 \beta d_0(r)(e) = 0$ while $\sum_{e=0}^2 \omega_P(e) = 3 \ln 2$, pigeonhole forces at least one hotspot edge $e^\star$ with $|\omega_P(e^\star) - \beta d_0(r)(e^\star)| \ge \ln 2$. Without exploiting the sign of $\beta d_0(r)(e^\star)$, the worst-case two-sided probability gap around $p = \frac{2}{3}$ is
   $$\min\!\left(\sigma(2\ln 2) - \frac{2}{3},\; \frac{2}{3} - \sigma(0)\right) = \min\!\left(\frac{4}{5} - \frac{2}{3},\; \frac{2}{3} - \frac{1}{2}\right) = \min\!\left(\frac{2}{15},\; \frac{1}{6}\right) = \frac{2}{15}.$$
   Applying Pinsker's inequality $D_{\text{KL}}(p \,\|\, q) \ge 2(p - q)^2$ (`binary_kl_ge_two_sq`) to $e^\star$ and dropping the two nonnegative remaining edges yields
   $$\mathcal{R}_{C_3}(\beta, r) \;\ge\; 2\left(\frac{2}{15}\right)^2 = \frac{8}{225} \approx 0.035556.$$
2. **Tighter One-Sided Non-Positive-Edge Floor (`1/18`, `rps_directed_cycle_pinsker_floor_one_eighteenth`):** Exploiting the directed sign of $\sum_{e=0}^2 \beta d_0(r)(e) = 0$ guarantees an edge $e^\star \in \mathrm{Fin} 3$ with $\beta d_0(r)(e^\star) \le 0$, hence $\sigma(\beta d_0(r)(e^\star)) \le \frac{1}{2}$. This eliminates the weaker upward branch $\frac{2}{15}$ and forces a one-sided probability gap $\ge \frac{2}{3} - \frac{1}{2} = \frac{1}{6}$. Applying Pinsker on $e^\star$ yields a bound on the **exact same 3-edge sum** that is strictly $\frac{25}{16} = 1.5625\times$ tighter:
   $$\mathcal{R}_{C_3}(\beta, r) \;\ge\; D_{\text{KL}}\!\left(\frac{2}{3} \,\Big\|\, \sigma(\beta d_0(r)(e^\star))\right) \;\ge\; 2\left(\frac{1}{6}\right)^2 = \frac{1}{18} \approx 0.055556.$$
3. **Explicit Non-Attainment and Exact Global Convex Infimum $\ln(32/27)$:** Neither `8/225` nor `1/18` is attained on the 3-edge sum (hence neither is a sharp infimum!). Define $f(t) := D_{\text{KL}}(\frac{2}{3} \,\|\, \sigma(t)) = \frac{2}{3}\ln\frac{2}{3} + \frac{1}{3}\ln\frac{1}{3} + \ln(1 + e^t) - \frac{2}{3} t$. Since $f''(t) = \sigma(t)(1 - \sigma(t)) > 0$, $f$ is strictly convex on $\mathbb{R}$. By Jensen's inequality over the zero-sum constraint $t_0 + t_1 + t_2 = 0$:
   $$\mathcal{R}_{C_3}(\beta, r) = \sum_{e=0}^2 f(t_e) \;\ge\; 3\, f\!\left(\frac{t_0 + t_1 + t_2}{3}\right) = 3\, f(0) = 3\, D_{\text{KL}}\!\left(\frac{2}{3} \,\Big\|\, \frac{1}{2}\right) = \ln\!\left(\frac{32}{27}\right) \approx 0.16989904,$$
   attained uniquely at $\beta d_0(r) = (0, 0, 0)$ (uniform random guessing $q = \frac{1}{2}$ on every edge), which is **`3.058×` larger than `1/18`** and **`4.778×` larger than `8/225`**. The gap arises for two exact reasons: Pinsker's quadratic lower bound $2(p - q)^2$ is loose away from $p = q$, and both single-edge theorems drop the other two positive KL terms. Their value is providing elementary, closed-form rational certificates verifiable purely in $\mathbb{Q}$.
4. **Held-Out Cycle Reversal (`98/225`, `rps_heldOut_excess_risk_ge_98_over_225`):** Suppose $\beta \neq 0$ and a DPO model trains on two cycle edges $(0 \to 1)$ and $(1 \to 2)$, fitting both to zero training KL risk via $\beta d_0(r) = (\ln 2, \ln 2, -2 \ln 2)$. The zero-sum coboundary forces the held-out edge $(2 \to 0)$ to predict $\sigma(-2\ln 2) = \frac{1}{5}$—**reversing** the true preference $\frac{2}{3}$ across $\frac{1}{2}$ with probability gap $\frac{2}{3} - \frac{1}{5} = \frac{7}{15}$, incurring exact held-out KL $\ln(5/3) \approx 0.510826 \ge 2(\frac{7}{15})^2 = \frac{98}{225} \approx 0.435556$!

**Live Comparison Across Coboundary Vectors (`sequence_optim.run_all_certificates()` & Exact KL Evaluations):**

| Reward Coboundary $\beta d_0(r)$ | Regime / Interpretation | Exact 3-Edge KL Risk $\mathcal{R}_{C_3}$ | vs. `8/225` (`0.0356`) | vs. `1/18` (`0.0556`) | vs. $\ln(32/27)$ (`0.1699`) |
| :--- | :--- | ---: | :---: | :---: | :---: |
| `(0, 0, 0)` | **Unique global convex minimizer** ($q = 1/2$) | **`0.16989904`** (`ln(32/27)`) | `4.778×` | `3.058×` | **`1.000×` (attained)** |
| `(1/2, 1/2, -1)` | Moderate transitive preference | `0.35187315` | `9.896×` | `6.334×` | `2.071×` |
| `(ln 2, ln 2, -2 ln 2)` | **Exact 0 training risk on 2 edges** (held-out $q = 1/5$) | **`0.51082562`** (`ln(5/3)` on edge 3 alone!) | `14.367×` | `9.195×` | `3.007×` (`>= 98/225`) |
| `(1, 1, -2)` | Live `sequence-optim` exact-rational witness | `0.84390888` | `23.735×` | `15.190×` | `4.967×` |

Both `certify_condorcet_dpo_rps_floor_exact` (`d0 = [1, 1, -2]`, `two_sided_prob_gap = 2/15`, `pinsker_lb = 8/225`) and `certify_condorcet_dpo_rps_sharp_floor_exact` (`nonpos_edge_index = 2`, `one_sided_prob_gap = 1/6`, `pinsker_lb = 1/18`) pass in exact $\mathbb{Q}$.

---

## 5. Non-Commutative Post-Training Dynamics and Ranking Warranty Balls

Beyond single-stage DPO holonomy, real alignment pipelines apply multiple state-dependent post-training stages sequentially (e.g., SFT followed by DPO vs. DPO followed by SFT) and evaluate whether a final-layer representation perturbation preserves pairwise preference rankings.

**Theorem 5.1 (Lie Commutator of Sequential Post-Training & Exact DPO Ranking Ball).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.NonCommutativePostTrainingAndDPORewardWarranty.sequential_state_dependent_update_lie_commutator`
- `SequenceOptim.Training.NonCommutativePostTrainingAndDPORewardWarranty.sft_dpo_order_reversal_sign_flip_witness`
- `SequenceOptim.Training.NonCommutativePostTrainingAndDPORewardWarranty.softmax_quotient_dpo_log_ratio_diff_exact`
- `SequenceOptim.Training.NonCommutativePostTrainingAndDPORewardWarranty.dpo_preference_ranking_ball_iff`

1. **Non-Commutative Stage Ordering:** Modeling two affine state-dependent post-training stages $T_k(w) := w + (\Delta_k + J_k w)$ ($k \in \{1, 2\}$), `sequential_state_dependent_update_lie_commutator` proves the exact discrepancy identity
   $$T_2(T_1(W_0)) - T_1(T_2(W_0)) = (J_2 \Delta_1 - J_1 \Delta_2) + (J_2 J_1 - J_1 J_2) W_0.$$
   Whenever $J_2 \Delta_1 \neq J_1 \Delta_2$ or $[J_2, J_1] \neq 0$, stage ordering alters the trained weights; `sft_dpo_order_reversal_sign_flip_witness` constructs an explicit 2D witness ($J_1 = 0$, $(J_2)_{0,1} = 2$, $\Delta_1 = (0, 1)$, $\Delta_2 = (-1, 0)$, $W_0 = 0$) where `stage2(stage1(0))` has positive coordinate $0$ ($+1$) while `stage1(stage2(0))` has negative coordinate $0$ ($-1$), reversing the sign of a downstream preference margin solely from stage ordering.
2. **Exact Preference Ranking Ball:** Writing $w_{\text{diff}}$ for the difference between preferred and dispreferred readout vectors and $c_{\text{ref}}$ for the reference log-odds offset, `dpo_preference_ranking_ball_iff` proves that the DPO preference ordering $0 < \langle w_{\text{diff}}, h \rangle - c_{\text{ref}}$ holds uniformly on the closed Euclidean representation ball $\|h - h_0\|_2 \le r$ ($r \ge 0$) **if and only if**
   $$\|w_{\text{diff}}\|_2 \, r < \langle w_{\text{diff}}, h_0 \rangle - c_{\text{ref}}.$$
   Combined with `SequenceOptim.Training.KLSoftmaxDuality.kl_rlhf_scalar_readout_drift_ceiling` (bounding scalar readout drift by $\sqrt{D_{\text{KL}}/2}$ via Pinsker's inequality), this gives an exact geometric radius linking representation perturbation to preference-ranking stability.

---

## 6. Explicit Failure Boundaries, Counterexamples, and Limitations

| Mechanism | Certified Regime | Explicit Counterexample / Scope Limit | Formal Anchor |
| :--- | :--- | :--- | :--- |
| **Level-3 Doob Variance Decomposition** | `IsProbVec π` + refining filtration (`hrefine`, `hadapted`, `hmart`) | Non-simplex $\sum \pi = 2$ refused; adapted correlated $M_1 = (1/4, 1/4, -1/4, -1/4)$ gives `3/8 != 1/2`; `2^-44` single-entry drift gives `3/2^91` gap caught in $\mathbb{Q}$, missed by `1e-12` float64 | `doob_filtration_martingale_variance_decomposition` |
| **Level-1 vs. Level-2 Scope** | Arbitrary real weights (L1); simplex + zero-mean increments (L2) | L1 does **not** certify centered variance; nonzero mean violates L2 by $(\mathrm{probMean}_\pi(X))^2$; finite-sample Monte Carlo $\hat{M}_t$ carries sampling variance outside exact dyadic certificates | `probSecondMoment_eq_probVar_add_sq_mean` |
| **GRPO TSD & `k_3` Estimator** | Exact finite-distribution identities (`IsStrictProbVec` for `k_3`) | Zero-probability support violates `k_3` log-ratio identity; formal finite-distribution identities do not assert empirical RLHF/GRPO training convergence or reward-hacking immunity | `k3_expectation_eq_forward_klDiv`, `grpo_sampled_tsd_sum_rule_exact` |
| **Condorcet RPS Pinsker Floors** | Arbitrary scalar reward $r$ and $\beta \in \mathbb{R}$ on unit-weighted 3-edge $C_3$ | Neither `8/225` nor `1/18` is attained on the 3-edge sum (true convex infimum is $\ln(32/27) \approx 0.1699$); held-out `98/225` reversal requires $\beta \neq 0$; transitive preference graphs ($H^1 = 0$) admit exact zero KL risk | `rps_directed_cycle_pinsker_floor_one_eighteenth`, `rps_heldOut_excess_risk_ge_98_over_225` |
| **Scalar DPO vs. Non-Transitive Alignment** | Pairwise comparison graphs with cyclic holonomy | Proves impossibility for **scalar** Bradley–Terry/DPO models; does not rule out non-transitive pairwise preference models ($\Psi$PO, Nash learning, HodgeRank curl models) | `dpo_logOddsMSE_zero_iff_kolmogorov_odds_cycle` |
| **Post-Training Non-Commutativity** | State-dependent affine stages ($J_k \neq 0$) | Constant additive updates ($J_1 = J_2 = 0$) commute identically; real nonlinear gradient-descent stages add higher-order curvature terms beyond the affine Lie commutator | `sequential_state_dependent_update_lie_commutator` |

---

## 7. Reproducibility Protocol and Primary Prior-Art Positioning

### 7.1 Offline Zero-Torch Reproducibility (Python 3.10+ Compatible)

All Lean 4 proofs and exact-rational attribution and preference-obstruction certificates execute offline without PyTorch or network access (use `-I -B -O -X utf8` on Python 3.10, or `-I -P -B -O -X utf8` on Python 3.11+):

```bash
# Verify Lean 4 packages with zero warnings (0 sorry, 3 standard axioms)
lake build VerificationKernel --wfail
lake build AlgebraicInference --wfail
lake build SequenceOptim --wfail

# Install Python packages and run all exact-rational attribution & Condorcet certificates
pip install verification-kernel algebraic-inference sequence-optim
python -I -B -O -X utf8 -c "import sequence_optim as so; res = so.run_all_certificates(); print('ALL_HOLD:', all(v['holds'] for v in res.values())); print('RPS_8_225:', res['condorcet_dpo_rps_floor']['summary']['lower_bound'], 'RPS_1_18:', res['condorcet_dpo_rps_sharp_floor']['summary']['lower_bound'])"
```

### 7.2 Primary-Source Verified Prior-Art Positioning

Every external citation below has been verified against primary bibliographic records:

- **Paired Comparisons & Direct Preference Optimization — Bradley, R. A., & Terry, M. E. (1952),** *Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons* (*Biometrika*, 39(3/4), 324–345, `DOI: 10.1093/biomet/39.3-4.324`), **Rafailov, R., Sharma, A., Mitchell, E., Ermon, S., Manning, C. D., & Finn, C. (2023),** *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* (NeurIPS 2023, `arXiv:2305.18290`), and **Azar, M. G., Guo, Z. D., Piot, B., Munos, R., Rowland, M., Valko, M., & Calandriello, D. (2024),** *A General Theoretical Paradigm to Understand Learning from Human Preferences* (AISTATS 2024, `PMLR 238:4447–4455`, `arXiv:2310.12036`): Formulated Bradley–Terry paired-comparison models, DPO, and generalized non-transitive $\Psi$PO/IPO objectives. We prove machine-checked exact rational Pinsker lower bounds (`8/225` two-sided and `1/18` tighter one-sided) on the unit-weighted 3-edge Condorcet RPS cycle, contrast them rigorously with the exact global convex infimum $\ln(32/27)$, and prove the $\beta \neq 0$ held-out edge reversal (`98/225` lower bound, $\ln(5/3)$ exact).
- **Combinatorial Hodge Theory for Ranking — Jiang, X., Lim, L.-H., Yao, Y., & Ye, Y. (2011),** *Statistical ranking and combinatorial Hodge theory* (*Mathematical Programming*, Series B, 127(1), 203–244, `DOI: 10.1007/s10107-010-0419-x`): Introduced Hodge decomposition of pairwise comparisons into gradient (transitive) and harmonic (cyclic) components. We connect vanishing coboundary cycle sums directly to Kolmogorov cycle-odds equivalence, Onsager–housekeeping log-odds MSE floors, and exact binary-KL DPO Pinsker floors in Lean 4.
- **Group Relative Policy Optimization — Shao, Z., Wang, P., Zhu, Q., Xu, R., Song, J., Bi, X., Zhang, H., Zhang, M., Li, Y. K., Wu, Y., & Guo, D. (2024),** *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models* (`arXiv:2402.03300`), **van der Weij, Schindler, Braun, Wu, Qi, Shlegeris, & Meinke (2026),** *Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition* (`arXiv:2612.04323`), and **Tang, Y., & Munos, R. (2025),** *On a few pitfalls in KL divergence gradient estimation for RL* (`arXiv:2506.09477`): Introduced critic-free GRPO, first-order Trait Selection Decomposition (identifying the sequence-uniform tokenwise KL attribution anomaly), and reverse-KL gradient pitfalls. We formalize exact finite-sample GRPO Trait Selection Decomposition (`grpo_sampled_tsd_sum_rule_exact`), exact `IsStrictProbVec` $k_3$ KL expectation duality, and the three-level Doob martingale attribution hierarchy exposing `1/L` horizon dilution and `2^{-44}` float64 auditing blind spots.

---

## 8. Conclusion

Formalizing statistical alignment primitives in Lean 4 and exact dyadic `Fraction` arithmetic exposes two sharp structural boundaries hidden by conventional floating-point pipelines. In sequential credit attribution, uniform tokenwise KL projection leaks $(L - 1)/L$ of a first-token restoring force, while conflating algebraic second-moment sums with filtrated Doob martingales—or auditing filtrations at `1e-12` float64 tolerance—silently admits correlated non-martingales and $2^{-44}$ drift; strict three-level stratification and zero-slack rational verification eliminate both blind spots. In pairwise preference alignment, scalar reward parameterization imposes an irreducible coboundary constraint on cyclic Condorcet preferences, enforcing exact rational Pinsker floors (`8/225` two-sided, `1/18` one-sided) strictly below the true convex infimum $\ln(32/27) \approx 0.1699$ and forcing held-out preference reversal ($\ge 98/225$) whenever two cycle edges are fit to zero training loss. Closing these gaps requires exact prefix-filtration estimators for sequential credit assignment and explicitly non-transitive preference parameterizations for cyclic preference distributions.

---

## 9. References

1. Mohammad Gheshlaghi Azar, Zhaohan Daniel Guo, Bilal Piot, Remi Munos, Mark Rowland, Michal Valko, & Daniele Calandriello (2024). *A General Theoretical Paradigm to Understand Learning from Human Preferences*. AISTATS 2024, Proceedings of Machine Learning Research (PMLR), Vol. 238, pp. 4447-4455. `arXiv:2310.12036; PMLR 238:4447-4455`.
2. Ralph A. Bradley, & Milton E. Terry (1952). *Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons*. Biometrika, 39(3/4), 324-345. `DOI: 10.1093/biomet/39.3-4.324`.
3. Xiaoye Jiang, Lek-Heng Lim, Yuan Yao, & Yinyu Ye (2011). *Statistical ranking and combinatorial Hodge theory*. Mathematical Programming, Series B, 127(1), 203-244. `DOI: 10.1007/s10107-010-0419-x`.
4. Rafael Rafailov, Archit Sharma, Eric Mitchell, Stefano Ermon, Christopher D. Manning, & Chelsea Finn (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model*. Advances in Neural Information Processing Systems (NeurIPS 2023, Oral). `arXiv:2305.18290`.
5. Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models*. arXiv preprint. `arXiv:2402.03300`.
6. Yunhao Tang, & Rémi Munos (2025). *On a few pitfalls in KL divergence gradient estimation for RL*. arXiv preprint (DOI: 10.48550/arXiv.2506.09477). `arXiv:2506.09477`.
7. Teun van der Weij, Paul M. Schindler, Joschka Braun, Gabriel Wu, Richard Qi, Buck Shlegeris, & Alexander Meinke (2026). *Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition*. arXiv preprint (DOI: 10.48550/arXiv.2612.04323). `arXiv:2612.04323`.
