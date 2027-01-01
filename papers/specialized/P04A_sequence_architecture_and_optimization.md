# P04A — Algebraic Geometry of Hybrid Sequence Architectures, Spectral-Norm Optimization, and Scaling-Safe Multi-Chart Certified Inference

> **Specialized External Edition (`P04A`):** Standalone manuscript targeting the machine-learning architecture, optimization, and certified-inference community (companion to the integrated Open Research Library paper `P04` and the statistical alignment/social-choice companion edition `P04B`).
> **Owning Packages:** `sequence-optim` (`SequenceOptim.*`), `algebraic-inference` (`AlgebraicInference.*`), `exact-numerics` (`ExactNumerics.*`), `verification-kernel` (`VerificationKernel.*`)
> **Repository Organization:** `github.com/OperatorPhoenix/{verification-kernel,exact-numerics,algebraic-inference,sequence-optim}`
> **Licensing:** Software and Lean 4 formalizations under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); manuscript prose under `MITNC-1.1`
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Provenance:** Research questions, mathematical architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 formalizations and executable verifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Modern large-context sequence models combine three interacting design layers: hybrid associative-memory and attention primitives (DeltaNet linear recurrences, Rotary Position Embeddings, Multi-Head Latent Attention KV compression, and primacy attention sinks), non-Euclidean matrix optimizers (spectral-norm polar steepest descent via Newton–Schulz iterations and low-rank adaptation), and low-precision runtime acceleration (lattice quantization, rational activation surrogates, and local linear chart caching). Although each layer is widely deployed, its exact algebraic failure boundaries are rarely formalized end to end: DeltaNet step sizes are tuned empirically without exact Householder-contraction boundaries, coupled RoPE and low-rank KV absorption are conflated without characterizing the RoPE commutant, Muon/LoRA Gram balance is extrapolated beyond aligned singular-value subspaces, and floating-point inference enclosures silently underflow to `0.0` at extreme small scales or overflow to `inf` at large scales.

We present a machine-checked Lean 4 formalization (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`) and zero-torch executable verification suite spanning `sequence-optim` and `algebraic-inference` that isolates four sharp mathematical laws and their explicit scope boundaries:
1. **DeltaNet Householder & Kaczmarz Associative Memory:** The rank-1 update operator $H_\beta(k) = I - \beta k k^\top$ on unit keys ($\|k\|_2 = 1$) is contractive if and only if $\beta \in [0, 2]$, expands strictly outside $[0, 2]$, yields an exact Pythagorean projection at $\beta = 1$, and induces a closed-form Frobenius descent identity for in-context Kaczmarz regression (`deltaHouseholder_contractive_iff`, `deltaKaczmarzStep_pythagorean_descent_general`).
2. **RoPE, YaRN, Primacy-Sink, and MLA Commutant Obstructions:** Multi-head latent key-value absorption is algebraically exact when positional channels are decoupled (`mla_multihead_absorption_residual_zero`), whereas under spectrally non-degenerate multi-plane RoPE ($\sin\omega_a \neq 0$, distinct $\cos\omega_a$), any static matrix commuting with relative RoPE rotations must be block-$2\times 2$ conformal—making cross-frequency static absorption algebraically impossible (`coupled_rope_commutant_obstruction_iff`, `coupled_rope_frequency_mixing_impossible`). Uniform Position Interpolation destroys lag-1 induction planes whereas YaRN high-frequency preservation keeps them exact (`pi_destroys_lag1_induction_plane_witness`, `yarn_high_freq_planes_exact_lag_invariance`), and needle mass cascades multiplicatively through primacy sinks and RoPE lag penalties.
3. **Aligned-SVD Muon/LoRA Polar Geometry & Exact `(0, √3)` Newton–Schulz Basin:** Polar factors uniquely maximize spectral-norm steepest descent (`muon_polar_steepest_descent_unique`), cancel second-order LoRA Gram imbalance under full-rank orthonormal polar factors while failing for rank-deficient polar updates (`muon_gramImbalance_second_order_cancel`, `rank_deficient_polar_breaks_second_order_cancel`), preserve exact Gram balance specifically on aligned-SVD frames $(U_B, R, V_A)$ (`aligned_svd_muon_balanced_invariant`), and converge quadratically to the polar factor from every singular value in $(0, \sqrt{3})$ (`nsStep_maps_Ioo_sqrt3_into_Ioc_one`, `nsMatStep_iter_tendsto_polar`) while diverging at $x = 2 \mapsto -1$.
4. **`E₈` Quantization & Scaling-Safe `frexp`/`ldexp` Multi-Chart Routing:** The root lattice $E_8$ achieves squared covering radius $\le 1$ versus $2$ for $\mathbb{Z}^8$ (`e8_covering_radius_sq_le_one_beats_z8`), cleanly separated from conditional activation and score-margin composition lemmas. Exponent-factored `frexp`/`ldexp` $\ell_2$-norm enclosures maintain tight upper-bound ratios (`1.0000000000000013` across $2^{-600}$ to $10^{200}$, `1.000198` on subnormals $10^{-320}$, and `1.0000000000000011` at $10^{307}$) without underflow or overflow, driving a concrete three-tier `FusedSubspaceChartRouter` with `OUT_OF_ATLAS` exact fallback (`0` silent errors).

**Relationship to Integrated Companion `P04`:** Integrated paper `P04` (*Sequence Optimization and Algebraic Inference*) synthesizes both architectural/optimization/inference geometry and statistical alignment theory in one cross-domain Open Research Library survey. This specialized edition `P04A` develops the sequence-architecture, spectral-optimization, and scaling-safe certified-inference results independently with expanded formal hypotheses, derivations, fresh multi-scale numerical benchmarks, and primary literature positioning for ML systems and optimization referees; the Doob martingale attribution hierarchy and Condorcet DPO preference obstructions are developed independently in companion edition `P04B`.

---

## 1. Introduction and Research Questions

Designing and deploying long-context neural architectures requires simultaneous control over three mathematical interfaces: how sequence layers store and retrieve historical states, how matrix optimizers precondition parameter updates, and how runtime inference engines approximate high-dimensional matrix multiplications without introducing silent argmax flips. Across all three interfaces, heuristic engineering rules often obscure exact algebraic phase boundaries:

- **Research Question 1 (Recurrent vs. Attention Memory Obstructions):** Under what exact algebraic conditions is a rank-1 delta-rule associative memory update non-expansive and contractive? Why does Multi-Head Latent Attention (MLA; DeepSeek-AI 2024) require *decoupled* positional RoPE channels to absorb key-value projection matrices without residual error, and how do uniform Position Interpolation (PI), YaRN (Peng et al. 2024), and primacy attention sinks (Xiao et al. 2024) interact quantitatively with needle-in-a-haystack retrieval mass?
- **Research Question 2 (Spectral-Norm Matrix Optimization Preconditions):** When do orthogonalized polar updates (Muon; Bernstein & Newhouse 2024) attain exact spectral-norm steepest descent and preserve LoRA (Hu et al. 2022) factor Gram balance $B^\top B = A A^\top$, where does rank deficiency break second-order cancellation, and what is the exact scalar and matrix capture basin of cubic Newton–Schulz iteration $p(x) = \frac{3}{2}x - \frac{1}{2}x^3$?
- **Research Question 3 (Zero-Silent-Error Certified Inference Across Floating-Point Extremes):** How can a runtime multi-chart router combine zero-codebook $E_8$ lattice quantization (Conway & Sloane 1999) and local subspace charts with rigorous IEEE-754 `binary64` norm enclosures (Higham 2002) that remain sound from subnormal $10^{-320}$ through $2^{-600}$ to near-`DBL_MAX` $10^{307}$, cleanly separating Lean-proved lattice geometry from conditional error-budget composition lemmas and refusing to guess via `OUT_OF_ATLAS` fallback?

We answer all three questions by pairing self-contained Lean 4 proofs (`SequenceOptim.*` and `AlgebraicInference.*`) with zero-torch exact-rational (`fractions.Fraction`) and IEEE-754 `frexp`/`ldexp` Python certifiers. Every theorem cited in this paper resolves directly to a compiled primary Lean 4 declaration (`0 sorry`, standard axioms), and every negative boundary is backed by an explicit counterexample witness.

```text
Sequence Architecture & Certified Runtime Pipeline (P04A Scope)
  │
  ├──► [Layer 1: Hybrid Sequence Memory]
  │      • DeltaNet Householder H_β(k) = I - β k kᵀ: contractive iff β ∈ [0, 2]; Kaczmarz Pythagorean descent
  │      • MLA weight absorption exact iff RoPE decoupled; coupled RoPE commutant = block-2×2 conformal
  │      • YaRN exact lag invariance vs. PI lag-1 destruction; primacy-sink × RoPE lag multiplicative cascade
  │
  ├──► [Layer 2: Spectral-Norm Matrix Optimization]
  │      • Muon polar factor P = U Vᵀ: unique spectral-norm steepest-descent maximizer
  │      • Full-rank polar cancels O(η²) LoRA Gram imbalance (rank-deficient polar breaks cancellation)
  │      • Aligned-SVD frames (U_B, R, V_A) preserve exact balance; Newton–Schulz basin = (0, √3), x=2 diverges
  │
  └──► [Layer 3: Scaling-Safe Certified Inference]
         • E8 root lattice R_cov² ≤ 1 < 2 = R_cov²(Z⁸); explicit conditional error-budget separation
         • Exponent-factored frexp/ldexp L2 norm enclosures across 1e-320 .. 2^-600 .. 1e200 .. 1e307
         • Three-tier FusedSubspaceChartRouter (Top-K -> Full-Vocab Cauchy -> OUT_OF_ATLAS, 0 silent errors)
```

---

## 2. Notation and Formal Verification Preliminaries

Throughout this paper, $\mathbb{R}^{m \times n}$ denotes real $m \times n$ matrices equipped with the Frobenius inner product $\langle A, B \rangle_F = \mathrm{tr}(A^\top B)$, squared Frobenius norm $\|A\|_F^2 = \mathrm{tr}(A^\top A)$, and operator (spectral) norm $\|A\|_2 = \sup_{\|x\|_2 \le 1} \|Ax\|_2$. For semi-orthogonal matrices $U \in \mathbb{R}^{m \times r}$ ($U^\top U = I_r$) and $V \in \mathbb{R}^{n \times r}$ ($V^\top V = I_r$) with nonnegative singular values $\sigma \in \mathbb{R}_{\ge 0}^r$, we denote the singular-value synthesis matrix by $\mathrm{svdMatrix}(U, \sigma, V) = U \mathrm{diag}(\sigma) V^\top$ and its associated polar factor by $\mathrm{polarFactor}(U, V) = U V^\top$. For a LoRA factorization $\Delta W = B A$ with $B \in \mathbb{R}^{m \times r}$ and $A \in \mathbb{R}^{r \times n}$, the **Gram imbalance** is defined as

$$\mathrm{gramImbalance}(B, A) := B^\top B - A A^\top \in \mathbb{R}^{r \times r}.$$

For exact computational witnesses, rational numbers are represented with zero rounding via Python's `fractions.Fraction`; IEEE-754 `binary64` operations denote standard round-to-nearest-even arithmetic with unit roundoff $u = 2^{-53}$ and normal exponent range $[-1022, +1023]$. Every runtime certificate emits a structured status: `"exact"` when all premises and rational inequalities are discharged with zero unverified gap, or `"bounded_incomplete"` when an input exits a theorem's verified domain (such as Newton–Schulz at $x = 2 > \sqrt{3}$).

---

## 3. Hybrid Sequence Memory: DeltaNet, MLA Commutants, and RoPE/Sink Geometry

### 3.1 DeltaNet Householder Contraction and In-Context Kaczmarz Descent

In parallelized linear-attention DeltaNet layers (Yang et al. 2024), a recurrent associative state matrix $S_t \in \mathbb{R}^{d_v \times d_k}$ updates via a rank-1 key-value delta step:

$$S_t = S_{t-1}\!\left(I - \beta_t k_t k_t^\top\right) + \beta_t v_t k_t^\top,$$

where $k_t \in \mathbb{R}^{d_k}$ is the write key, $v_t \in \mathbb{R}^{d_v}$ is the target value, and $\beta_t \in \mathbb{R}$ is the write strength. Define the rank-1 generalized Householder operator $H_\beta(k) v := v - \beta \langle k, v \rangle k$ on an inner product space $E$.

**Theorem 3.1 (Sharp Householder Contraction Boundary and Kaczmarz Pythagorean Descent).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Emergence.DeltaNetHouseholderContraction.deltaHouseholder_contractive_iff`
- `SequenceOptim.Emergence.DeltaNetHouseholderContraction.deltaHouseholder_expands_outside_range`
- `SequenceOptim.Emergence.DeltaNetHouseholderContraction.deltaHouseholder_one_pythagorean`
- `SequenceOptim.Emergence.DeltaNetHouseholderContraction.deltaHouseholder_two_isometry`
- `SequenceOptim.Emergence.DeltaNetKaczmarzICL.deltaKaczmarzStep_pythagorean_descent_general`
- `SequenceOptim.Emergence.DeltaNetActionSuffix.BoundedWrite`
- `SequenceOptim.Emergence.DeltaNetActionSuffix.contraction_at_tie`
- `SequenceOptim.Emergence.DeltaNetActionSuffix.exists_action_iff_short_action`
- `SequenceOptim.Emergence.DeltaNetActionSuffix.fresh_bound`

1. **Exact Contraction Characterization:** For any unit key $\|k\|_2 = 1$ and $\beta \in \mathbb{R}$,
   $$\bigl(\forall v \in E,\; \|H_\beta(k) v\|_2 \le \|v\|_2\bigr) \;\Longleftrightarrow\; 0 \le \beta \le 2.$$
   Moreover, whenever $\beta < 0$ or $\beta > 2$, applying $H_\beta(k)$ to $k$ itself yields strict norm expansion $\|k\|_2 < |1 - \beta| \|k\|_2 = \|H_\beta(k) k\|_2$ (`deltaHouseholder_expands_outside_range`). At the two canonical endpoints:
   - At $\beta = 1$ (orthogonal erase-and-write), $H_1(k)$ is an orthogonal projection onto $k^\perp$ satisfying the exact Pythagorean identity $\|v\|_2^2 = \|H_1(k) v\|_2^2 + \langle k, v \rangle^2$ (`deltaHouseholder_one_pythagorean`).
   - At $\beta = 2$ (pure Householder reflection), $H_2(k)$ is an involutive linear isometry $\|H_2(k) v\|_2 = \|v\|_2$ (`deltaHouseholder_two_isometry`).
2. **Exact In-Context Kaczmarz Frobenius Descent:** For any interpolator matrix $S_\star \in \mathbb{R}^{d_v \times d_k}$ satisfying $S_\star k = v$ and any step size $\beta \in \mathbb{R}$ and non-unit key $k \in \mathbb{R}^{d_k}$, one DeltaNet step $S' = \mathrm{deltaKaczmarzStep}(\beta, k, v, S) := S + \beta (v - Sk) k^\top$ satisfies the exact algebraic identity (`deltaKaczmarzStep_pythagorean_descent_general`):
   $$\|S' - S_\star\|_F^2 = \|S - S_\star\|_F^2 - \beta \bigl(2 - \beta \|k\|_2^2\bigr) \|(S - S_\star) k\|_2^2.$$
   Thus strict Frobenius error reduction against any linear ground-truth association occurs precisely when $0 < \beta \|k\|_2^2 < 2$, with optimal single-step erasure at $\beta = 1 / \|k\|_2^2$ (the normalized Kaczmarz step).
3. **General Four-Inequality Bounded-Write Action Contract:** For gated recurrences $S_t = \lambda_t S_{t-1} H_{\beta_t}(k_t) + \beta_t v_t k_t^\top$, `DeltaNetActionSuffix.BoundedWrite ρ B a` imposes four explicit inequalities: (i) $|\lambda_t| \le \rho$, (ii) $0 \le \beta_t$, (iii) $\beta_t \|k_t\|_2^2 \le 2$, and (iv) $|\beta_t| \|k_t\|_2 \|v_t\|_2 \le (1 - \rho) B$. Under these four conditions, `fresh_bound` preserves state norm bounds across arbitrary write sequences, while `exists_action_iff_short_action` and `contraction_at_tie` quantify bounded-horizon suffix reachability.

*Live Exact-Rational Verification:* `sequence_optim.certify_deltanet_unit_write_exact` executes the unit-key special case ($\|k\|_2^2 = 1$, $\beta = 1$) in exact `Fraction` arithmetic, confirming `k_norm_sq = "1"`, `measured_error = "0"`, and `upper_bound = "0"` (`status = "exact"`): writing a new value to key $k$ annihilates the previous value on $k$ identically while leaving orthogonal keys untouched.

### 3.2 Multi-Head Latent Attention Absorption and the Coupled-RoPE Commutant Wall

Multi-Head Latent Attention (MLA; DeepSeek-AI 2024) compresses per-token key and value states into a shared low-rank latent vector $c_t \in \mathbb{R}^{d_c}$ ($d_c \ll n_h d_h$), avoiding the need to cache full multi-head keys and values during autoregressive decoding. To compute attention without decompressing $c_t$ at inference time, MLA absorbs the up-projection matrices $W_K^{(h)}, W_V^{(h)}$ into the query and output projections. When can this static weight absorption succeed identically, and why must MLA decouple its Rotary Position Embedding (RoPE; Su et al. 2024) channels?

**Theorem 3.2 (Exact Decoupled MLA Absorption vs. Coupled-RoPE Commutant Impossibility).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Attention.MLALatentAttentionGauge.mla_key_matrix_absorption`
- `SequenceOptim.Attention.MLALatentAttentionGauge.mla_multihead_absorption_residual_zero`
- `SequenceOptim.Attention.MLALatentAttentionGauge.coupled_rope_commutant_obstruction_iff`
- `SequenceOptim.Attention.MLALatentAttentionGauge.coupled_rope_frequency_mixing_impossible`
- `SequenceOptim.Attention.RoPEMLASinkCompressionBridge.sink_mla_rope_decoupled_residual_zero`
- `SequenceOptim.Attention.RoPEMLASinkCompressionBridge.sink_mla_rope_self_match_lag_split`

1. **Exact Zero-Residual Content Absorption:** For any latent representations and per-head projections, absorbing key up-projections into the query side ($W_Q^{(h)\top} W_K^{(h)}$) and value up-projections into the output projection ($W_O^{(h)} W_V^{(h)}$) reproduces the full decompressed multi-head attention output with **exact zero residual** (`mla_multihead_absorption_residual_zero`).
2. **Coupled-RoPE Commutant Characterization:** Now insert a multi-plane rotary position matrix $R_\Delta = \bigoplus_{a=1}^P R(\Delta \omega_a)$ between query and key projections, where each $R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ acts on a $2\times 2$ coordinate plane with angular frequency $\omega_a$. Suppose the frequency spectrum is **spectrally non-degenerate**: $\sin(\omega_a) \neq 0$ for every plane $a$ and $\cos(\omega_a) \neq \cos(\omega_b)$ for all $a \neq b$. Then `coupled_rope_commutant_obstruction_iff` proves that a static linear matrix $M \in \mathbb{R}^{2P \times 2P}$ commutes with $R_\Delta$ across relative lags (enabling lag-independent static matrix absorption $R_m^\top M R_n = M R_{n-m}$) **if and only if** $M$ is block-diagonal with each $2 \times 2$ diagonal block being a scaled rotation (`blockConformal`: $\begin{pmatrix} \alpha_a & -\beta_a \\ \beta_a & \alpha_a \end{pmatrix}$).
3. **Impossibility of Static Cross-Frequency Absorption:** Consequently, `coupled_rope_frequency_mixing_impossible` proves that any static matrix $M$ with a nonzero off-diagonal cross-plane entry (`crossPlaneMix`) cannot commute with coupled multi-plane RoPE. Decoupling the positional RoPE subvector from the compressed content latent (`sink_mla_rope_decoupled_residual_zero`) is therefore not an architectural heuristic but a **necessary and sufficient algebraic condition** for exact zero-residual low-rank KV absorption.

### 3.3 RoPE Frequency Warping, YaRN Invariance, Induction Depth, and Primacy-Sink Cascades

Long-context extension methods rescale RoPE frequencies $\omega_a \mapsto \tilde{\omega}_a$ to handle sequence lengths beyond pre-training horizons. Four compiled attention modules in `sequence-optim` quantify the resulting retrieval tradeoffs:

- **Uniform Position Interpolation vs. YaRN High-Frequency Invariance:** `SequenceOptim.Attention.RoPEContextScalingDistortionAndSpectralG1.rope_frequency_warp_lag_logit_distortion_bound` bounds the lag-$\Delta$ attention logit error induced by any frequency warp $\omega_a \mapsto \tilde{\omega}_a$. Crucially, `pi_destroys_lag1_induction_plane_witness` constructs an explicit witness showing that uniform Position Interpolation (scaling all frequencies by $1/s$) degrades lag-1 local induction logits, whereas `yarn_high_freq_planes_exact_lag_invariance` proves that NTK-by-parts preservation of high-frequency planes (YaRN; Peng et al. 2024) preserves lag-1 induction logits with exact zero distortion.
- **Depth-1 vs. Depth-2 In-Context Induction Separation:** `SequenceOptim.Attention.InContextInductionHeadCircuit.one_layer_content_multihead_induction_impossible`, `one_layer_positional_attention_induction_impossible`, and `depth1_vs_depth2_induction_separation` formally separate single-layer attention (which cannot solve general in-context `[A, B, ..., A] -> B` bigram copying due to permutation invariance or content blindness) from two-layer previous-token + induction head composition (`two_layer_induction_head_error_bound`).
- **Primacy-Sink vs. RoPE Lag Dichotomy and Log-Scaling Trichotomy:** For a query/key vector $x$ split into $2\times 2$ rotary planes with squared plane norms $\|x_a\|_2^2$, define the nonnegative RoPE lag penalty $P_{\text{RoPE}}(x, \Delta) := \sum_a \|x_a\|_2^2 (1 - \cos(\Delta \omega_a)) \in [0, 2 \|x\|_2^2]$ (`PrimacySinkVsRoPELagDichotomy.ropeLagPenalty_nonneg`, `ropeLagPenalty_le_two_dotProduct`). The self-match logit satisfies $\langle x, R_\Delta x \rangle = \|x\|_2^2 - P_{\text{RoPE}}(x, \Delta)$ (`ropeMatrix_self_dot_eq_sub_lagPenalty`), and needle retrieval probability cascades multiplicatively through the primacy-sink budget (Xiao et al. 2024) and the RoPE lag decay (`primacy_sink_needle_mass_eq_sinkRopeCascadedBudget`, `postSoftmaxPoEBudget_strictAnti_ropeLag`). In the long-context limit $N \to \infty$, `SequenceOptim.Attention.LongContextAttentionDilution.needle_log_scaling_phase_trichotomy` classifies needle mass under logarithmic inverse-temperature scaling into exact subcritical (vanishing), critical (bounded constant), and supercritical (concentrating) regimes, alongside Fano entropy dilution bounds (`fano_entropy_le`, `fano_entropy_tendsto_zero`).

*Live Exact-Rational Verification:* Evaluating `sequence_optim.certify_rope_lag_penalty_exact` on exact rational plane norms with `total_norm_sq = 3` certifies `penalty = 7/2`, verifying $0 \le 7/2 \le 2 \cdot 3 = 6$ with zero floating-point drift (`holds = True`, `status = "exact"`).

---

## 4. Spectral-Norm Optimization: Aligned-SVD Muon/LoRA Geometry and the `(0, √3)` Newton–Schulz Basin

### 4.1 Polar Factors as Unique Spectral-Norm Steepest-Descent Directions

Euclidean gradient descent minimizes linear local approximations over an $\ell_2$ (Frobenius) ball, whereas spectral-norm steepest descent (Bernstein & Newhouse 2024) solves

$$\max_{\|\Delta\|_2 \le 1} \langle G, \Delta \rangle_F = \max_{\|\Delta\|_2 \le 1} \mathrm{tr}(G^\top \Delta)$$

for a gradient matrix $G = \mathrm{svdMatrix}(U, \sigma, V) \in \mathbb{R}^{m \times n}$ with $U^\top U = I_r$, $V^\top V = I_r$, and $\sigma_i \ge 0$.

**Theorem 4.1 (Spectral-Norm Polar Steepest Descent and Nuclear-to-Frobenius Ratio).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.MuonSpectralNormGauge.muon_polar_steepest_descent`
- `SequenceOptim.Training.MuonSpectralNormGauge.muon_polar_steepest_descent_unique`
- `SequenceOptim.Training.MuonSpectralNormGauge.nuclear_vs_frobenius_sqrt_ratio`

1. **Optimal Polar Value:** The polar factor $P = \mathrm{polarFactor}(U, V) = U V^\top$ satisfies $\|P\|_2 \le 1$, attains inner product $\mathrm{tr}(G^\top P) = \sum_{i=1}^r \sigma_i = \|G\|_*$ (the nuclear norm of $G$), and dominates every competitor $\|\Delta\|_2 \le 1$: $\mathrm{tr}(G^\top \Delta) \le \sum_{i=1}^r \sigma_i$.
2. **Strict Uniqueness under Full-Rank Positive Spectrum:** When $r = n$, $V$ is orthogonal ($V^\top V = V V^\top = I_n$), and all singular values are strictly positive ($\sigma_i > 0$), $P = U V^\top$ is the **unique** maximizer over the unit spectral ball (`muon_polar_steepest_descent_unique`).
3. **Sharp Nuclear–Frobenius Envelope:** For every rank-$r$ matrix $G = \mathrm{svdMatrix}(U, \sigma, V)$, `nuclear_vs_frobenius_sqrt_ratio` proves
   $$\|G\|_F \;\le\; \sum_{i=1}^r \sigma_i \;\le\; \sqrt{r}\,\|G\|_F,$$
   quantifying the exact $\sqrt{r}$ gain of spectral-norm preconditioning over Frobenius steps on well-conditioned rank-$r$ updates.

### 4.2 LoRA Gram Imbalance: Full-Rank Cancellation, Rank-Deficient Breakdown, and Aligned-SVD Preconditions

When applying spectral-norm polar steps $B' = B - \eta P_B$ and $A' = A - \eta P_A$ to a low-rank LoRA factorization $\Delta W = B A$ ($B \in \mathbb{R}^{m \times r}$, $A \in \mathbb{R}^{r \times n}$; Hu et al. 2022), expanding the post-step Gram imbalance gives:

$$\mathrm{gramImbalance}(B', A') = \mathrm{gramImbalance}(B, A) - \eta \bigl(B^\top P_B + P_B^\top B - A P_A^\top - P_A A^\top\bigr) + \eta^2 \bigl(P_B^\top P_B - P_A P_A^\top\bigr).$$

**Theorem 4.2 (Second-Order Cancellation, Rank-Deficiency Failure, and Aligned-SVD Invariance).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.MuonSpectralNormGauge.muon_gramImbalance_second_order_cancel`
- `SequenceOptim.Training.MuonSpectralNormGauge.rank_deficient_polar_breaks_second_order_cancel`
- `SequenceOptim.Training.MuonSpectralNormGauge.aligned_svd_muon_balanced_invariant`
- `SequenceOptim.Training.MuonSpectralNormGauge.aligned_factorGradA_polar_attains_steepest_descent`
- `SequenceOptim.Training.MuonSpectralNormGauge.aligned_factorGradB_unique_polar_maximizer`

1. **Exact $O(\eta^2)$ Cancellation Under Full-Rank Polar Factors:** Whenever $P_B^\top P_B = I_r$ and $P_A P_A^\top = I_r$, the quadratic step-size drift $\eta^2(P_B^\top P_B - P_A P_A^\top)$ vanishes identically (`muon_gramImbalance_second_order_cancel`), leaving only the linear $O(\eta)$ cross term.
2. **Explicit Rank-Deficient Counterexample:** If one factor's polar update is rank-deficient—for instance $P_B = \mathrm{diag}(1, 0)$ while $P_A = I_2$—then from $B = A = 0$ and any $\eta \neq 0$, $\mathrm{gramImbalance}(-\eta P_B, -\eta P_A) = \eta^2 \mathrm{diag}(0, -1) \neq 0$ (`rank_deficient_polar_breaks_second_order_cancel`). Full-rank orthonormality is therefore strictly required for second-order cancellation.
3. **Exact Aligned-SVD Gram Balance (Explicit Scope Boundary):** If the factors share an aligned orthonormal SVD frame $(U_B, R, V_A)$ with $U_B^\top U_B = I_r$, $V_A^\top V_A = I_r$, and **equal initial singular values** $\sigma \in \mathbb{R}^r$, i.e., $B = \mathrm{svdMatrix}(U_B, \sigma, R)$ and $A = \mathrm{svdMatrix}(R, \sigma, V_A)$ updated along $P_B = \mathrm{polarFactor}(U_B, R)$ and $P_A = \mathrm{polarFactor}(R, V_A)$, then the linear term also cancels and $\mathrm{gramImbalance}(B', A') = 0$ holds **identically** for every step size $\eta \in \mathbb{R}$ (`aligned_svd_muon_balanced_invariant`). Crucially, this theorem requires already-aligned SVD frames and equal initial singular values $\sigma$; it does **not** claim unconditional exact Gram balance for arbitrary unaligned or randomly initialized LoRA factor pairs.

*Live Exact-Rational Verification:* `sequence_optim.certify_muon_lora_second_order_cancel_exact` confirms exact cancellation of the $O(\eta^2)$ Gram imbalance on an aligned balanced LoRA pair with `measured_error = "0"` and `upper_bound = "0"` (`holds = True`, `status = "exact"`).

### 4.3 Cubic Newton–Schulz Orthogonalization: Exact `(0, √3)` Capture Basin and Quadratic Doubling

Computing an explicit SVD at every optimizer step is prohibitive at scale, so Muon approximates the polar factor via the cubic Newton–Schulz polynomial iteration

$$p(x) := \frac{3}{2} x - \frac{1}{2} x^3, \qquad X_{k+1} = \frac{3}{2} X_k - \frac{1}{2} X_k X_k^\top X_k.$$

**Theorem 4.3 (Exact Newton–Schulz Residual Factorization, `(0, √3)` Basin, and Matrix Polar Convergence).**
*Compiled Lean 4 Anchors:*
- `SequenceOptim.Training.MuonSpectralNormGauge.nsStep_one_sub`
- `SequenceOptim.Training.MuonSpectralNormGauge.nsStep_maps_Ioo_sqrt3_into_Ioc_one`
- `SequenceOptim.Training.MuonSpectralNormGauge.nsStep_contraction_on_Ioc`
- `SequenceOptim.Training.MuonSpectralNormGauge.nsStep_iter_quadratic_doubling`
- `SequenceOptim.Training.MuonSpectralNormGauge.nsStep_iter_tendsto_one`
- `SequenceOptim.Training.MuonSpectralNormGauge.nsMatStep_iter_tendsto_polar`

1. **Exact Residual Factorization:** For every $x \in \mathbb{R}$,
   $$1 - p(x) = (1 - x)^2 \left(1 + \frac{x}{2}\right)$$
   (`nsStep_one_sub`). Immediately, for $x \in (0, 1]$, $0 \le 1 - p(x) \le \frac{3}{2}(1 - x)^2$ and $x \le p(x) \le 1$ (`nsStep_contraction_on_Ioc`).
2. **Exact Open Capture Basin $(0, \sqrt{3})$:** Because $p(x) = \frac{1}{2} x (3 - x^2)$, $p(x) > 0$ holds on $(0, \sqrt{3})$ and $1 - p(x) \ge 0$ holds for all $x > -2$, so a single step maps the entire open interval $(0, \sqrt{3})$ into $(0, 1]$ (`nsStep_maps_Ioo_sqrt3_into_Ioc_one`).
3. **Quadratic Doubling & Matrix Polar Limit:** On $(0, 1]$, iterating $k$ times yields doubly exponential residual decay (`nsStep_iter_quadratic_doubling`):
   $$\frac{3}{2}\bigl(1 - p^{[k]}(x)\bigr) \;\le\; \left(\frac{3}{2}(1 - x)\right)^{2^k},$$
   forcing $p^{[k]}(x) \to 1$ for every $x \in (0, \sqrt{3})$ (`nsStep_iter_tendsto_one`). Because the matrix step is orthogonally equivariant and acts independently on each singular value (`nsMatStep_orthogonal_equivariant`, `nsMatStep_iter_svd_eq`), any matrix $G = \mathrm{svdMatrix}(U, s, V)$ whose singular values satisfy $0 < s_i < \sqrt{3}$ converges in Frobenius norm to the exact polar factor $\mathrm{polarFactor}(U, V)$ (`nsMatStep_iter_tendsto_polar`).

**Live Exact-Rational Newton–Schulz Trajectory & Divergence Boundary (`sequence_optim.certify_newton_schulz_basin_exact`):**

| Initial $x_0$ | Regime vs. $\sqrt{3} \approx 1.73205$ | Exact Step 1 $p(x_0)$ | Step 2 $p^{[2]}(x_0)$ | Step 3 $p^{[3]}(x_0)$ | Certifier Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`1/2`** | Inside $(0, 1]$ | `11/16` (`0.6875`) | `7117/8192` (`0.8688`) | `0.97529963` | **`holds = True` (`exact`)** |
| **`3/4`** | Inside $(0, 1]$ | `117/128` (`0.9141`, err `11/128 <= 3/32`) | `4149171/4194304` (`0.9892`) | `0.99982694` | **`holds = True` (`exact`)** |
| **`3/2`** | Inside $(1, \sqrt{3})$ | `9/16` (`0.5625` $\in (0, 1]$) | `6183/8192` (`0.7548`) | `0.91716119` | **`holds = True` (`exact`)** |
| **`17/10`** | Near boundary ($\sqrt{3} - 0.032$) | `187/2000` (`0.0935` $\in (0, 1]$) | `0.13984130` | `0.20839461` | **`holds = True` (`exact`)** |
| **`2`** | **Outside basin ($2 > \sqrt{3}$)** | **`-1` (sign flip!)** | **`-1`** | **`-1`** | **`holds = False` (`bounded_incomplete`)** |

At $x_0 = 2 > \sqrt{3}$, the cubic map lands on the unstable negative fixed point $p(2) = -1$ (and for $x_0 > 2$ diverges super-exponentially to $-\infty$). Normalizing input matrices so $\|G\|_2 < \sqrt{3}$ (for example dividing by $\|G\|_F \ge \|G\|_2$) is therefore mathematically mandatory, and `certify_newton_schulz_basin_exact(2)` fails closed as `bounded_incomplete`.

---

## 5. Scaling-Safe Certified Runtime Inference: `E₈` Quantization, `frexp`/`ldexp` Enclosures, and Three-Tier `OUT_OF_ATLAS` Dispatch

### 5.1 Non-Trivial `E₈` Root-Lattice Covering Theorem vs. Conditional Error-Budget Lemmas

Runtime acceleration via low-bit quantization and rational activation approximations risks silent argmax corruption whenever quantization error exceeds half the top-2 logit margin. `algebraic-inference` rigorously separates what Lean 4 proves unconditionally about lattice geometry from conditional error-budget composition lemmas:

**Theorem 5.1 (`E₈` Covering Radius Dominance Over $\mathbb{Z}^8$ and Nested Closure).**
*Compiled Lean 4 Anchors:*
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.e8_add_closed`
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.e8_self_similar_nested_sublattice_closure`
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.e8_covering_radius_sq_le_one`
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.z8_deep_hole_lower_bound`
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.e8_covering_radius_sq_le_one_beats_z8`
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.e8_bit_exact_dyadic_split`

Define the 8-dimensional Gosset root lattice $E_8 := D_8 \cup (D_8 + \frac{1}{2}\mathbf{1})$, where $D_8 = \{v \in \mathbb{Z}^8 : \sum_{i=0}^7 v_i \equiv 0 \pmod 2\}$ (Conway & Sloane 1999). `e8_covering_radius_sq_le_one` proves constructively via the Conway–Sloane two-coset nearest-point decoder that every $x \in \mathbb{R}^8$ lies within squared Euclidean distance $\le 1$ of an $E_8$ lattice point, whereas `z8_deep_hole_lower_bound` proves that the deep hole $(\frac{1}{2}, \dots, \frac{1}{2}) \in \mathbb{R}^8$ lies at squared distance $8 \cdot \frac{1}{4} = 2$ from every point of $\mathbb{Z}^8$. Thus $E_8$ strictly halves the worst-case squared quantization radius at unit covolume with zero learned codebook (`e8_covering_radius_sq_le_one_beats_z8`; verified live by `certify_e8_covering_radius_exact` with `n_points = 3`, `all_in_e8 = True`, `measured_error = 1 <= 1`), while `e8_self_similar_nested_sublattice_closure` preserves nested multi-scale refinement and `e8_bit_exact_dyadic_split` records the exact algebraic dyadic residual split (`lhs = 531/16`, `rhs = 531/16`, `measured_error = 0`).

**Explicit Scope Separation for Conditional Error-Budget Lemmas:**
In Python, `build_rational_pade3_gelu` and `eval_rational_pade3_gelu` implement rational Padé(3,3) GELU surrogates. In Lean 4, however:
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.algebraic_activation_uniform_envelope_bound` takes the uniform pointwise approximation bound `hact : ∀ t, |phi_true t - phi_alg t| ≤ eps_act` as an **explicit hypothesis** (Lean does not formalize the transcendental GELU Padé(3,3) error curve itself).
- `AlgebraicInference.Runtime.AlgebraicE8LatticeWavePadeParityAtlas.algebraic_gpt2_end_to_end_winner_certification` is an abstract score-margin triangle-inequality composition lemma over a generic vocabulary function $Y \to \mathbb{R}$ (containing zero concrete GPT-2 architecture or checkpoint weights).

Distinguishing the non-trivial lattice theorem (`e8_covering_radius_sq_le_one_beats_z8`) from these conditional composition lemmas ensures that readers know precisely which error bounds are proved unconditionally in Lean versus discharged externally per model and activation function.

### 5.2 Exponent-Factored `frexp`/`ldexp` $\ell_2$-Norm Enclosures Across 627 Orders of Magnitude

Certifying that a local linear chart matches a dense vocabulary readout $W_U h$ requires computing rigorous upper bounds on Euclidean row norms $\|w_j\|_2$ and displacement norms $\|h - h_c\|_2$. Standard IEEE-754 `binary64` arithmetic fails silently at both tails of the exponent range $[-1022, +1023]$: squaring coordinates below $2^{-537}$ underflows to `0.0` (causing a naive bound to report **zero error** on a nonzero perturbation!), while squaring coordinates above $2^{512}$ overflows to `inf` (collapsing chart coverage).

Following Higham's (2002) directed rounding-error analysis, `_row_l2_norm_upper` in `algebraic_inference.runtime.fused_whole_model_atlas` eliminates both failure modes by factoring the maximum binary exponent via exact IEEE-754 `frexp` before squaring:
1. For a nonzero row vector $v \in \mathbb{R}^D$, compute $m = \max_i |v_i|$ and decompose $m = \tilde{m} \cdot 2^e$ with $\tilde{m} \in [\frac{1}{2}, 1)$ via exact exponent extraction (`np.frexp`).
2. Scale every entry via exact exponent shift $\tilde{v}_i = \mathrm{ldexp}(v_i, -e)$ (zero mantissa rounding on normal numbers!), guaranteeing $\max_i |\tilde{v}_i| \in [\frac{1}{2}, 1)$ and $\sum_{i=1}^D \tilde{v}_i^2 \in [\frac{1}{4}, D]$ completely inside the normal `binary64` range.
3. Compute the upper-bounded square root with the rigorous Higham rounding inflation factor $(1 + \tilde{\gamma}_D)$ and restore the scale via exact `np.ldexp(..., e)`.

**Live Five-Scale Verification (`_row_l2_norm_upper` on $v = [3s, 4s]$, Exact Norm $= 5s$):**

| Scale Factor $s$ | Exact Euclidean Norm $5s$ | Naive `sqrt(sum(v*v))` | `frexp`/`ldexp` Upper Bound | Ratio `bound / (5s)` | Soundness Verdict |
| :--- | :--- | :--- | :--- | ---: | :--- |
| **`1e-320` (subnormal)** | `4.9999443359134150e-320` | **`0.0` (SILENT UNDERFLOW)** | `5.0009324672050975e-320` | `1.0001976284584981` | **Sound upper bound ($\ge 1$)** |
| **`2^{-600}` (deep normal)** | `1.2049599325514421e-180` | **`0.0` (SILENT UNDERFLOW)** | `1.2049599325514436e-180` | **`1.0000000000000013`** | **Exact tight upper bound** |
| **`1.0` (unit scale)** | `5.0000000000000000e+00` | `5.0000000000000000e+00` | `5.0000000000000062e+00` | **`1.0000000000000013`** | **Exact tight upper bound** |
| **`1e+200` (large normal)** | `4.9999999999999995e+200` | **`inf` (OVERFLOW)** | `5.0000000000000056e+200` | **`1.0000000000000013`** | **Exact tight upper bound** |
| **`1e+307` (near `DBL_MAX`)** | `5.0000000000000001e+307` | **`inf` (OVERFLOW)** | `5.0000000000000060e+307` | **`1.0000000000000011`** | **Sound upper bound ($\ge 1$)** |

Across **627 orders of magnitude**—from IEEE-754 subnormals at $10^{-320}$ through $2^{-600}$ and $10^{200}$ up to near-`DBL_MAX` at $10^{307}$—the enclosure remains strictly $\ge 1.0$ (never underestimating the true norm) and avoids both silent zeroing and overflow.

### 5.3 Conditional Three-Tier Dispatch, Multi-Chart Contraction, and Edit Hodge Curl

**Theorem 5.2 (Conditional Real-and-Float Host Chart Transport, Multi-Chart Contraction, and Zero-Silent-Error Dispatch).**
*Compiled Lean 4 Anchors:*
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.rounded_chart_transport_margin_certifies_both_real_and_float_host`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.three_tier_fused_dispatch_zero_silent_error`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.multilayer_depth_error_recursion`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.lipschitz_body_budget_certifies_argmax`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.fused_atlas_compression_crossover`
- `AlgebraicInference.Runtime.FusedWholeModelAtlasRuntime.amortized_hit_rate_asymptote`
- `AlgebraicInference.Runtime.SelfGrowingMultiChartAtlasAndRolloutClosure.multichart_quadratic_radius_contraction`
- `AlgebraicInference.Runtime.SelfGrowingMultiChartAtlasAndRolloutClosure.runChartCoverageStream_outputs_eq_host`
- `AlgebraicInference.Runtime.SelfGrowingMultiChartAtlasAndRolloutClosure.nonzero_edit_commutator_rules_out_commuting_quotient`
- `AlgebraicInference.Foundations.FiniteStoneZaslavskyCore.card_stoneSpectrum_eq_card_guardQuotient`

We explicitly separate the **Lean 4 conditional dispatch abstraction** from the **concrete Python router**:

1. **Lean 4 Conditional Abstraction (`FusedWholeModelAtlasRuntime.lean`):** Models Tier 1 as a fast readout chart hit (`h1 : hit1 x → tier1 x = host x`), Tier 2 as a certified compressed-MLP body (`h2 : hit2 x → tier2 x = host x`), and Tier 3 as exact host fallback. Conditionally on discharging `h1` and `h2`, `three_tier_fused_dispatch_zero_silent_error` proves that every routed output equals `host x` with zero silent errors; conditionally on valid real transport bound `hTrans` ($\tau$) and rounded host evaluation bound `hHost` ($\eta_x$), `rounded_chart_transport_margin_certifies_both_real_and_float_host` proves that clearing the inflated margin certifies argmax preservation on **both** the exact real model and the rounded floating-point host.
2. **Concrete Python Router (`FusedSubspaceChartRouter`):** Discharges those transport bounds online via three concrete tiers: (i) **Tier 1 (Top-K Subspace Chart)** using exponent-factored `_scaled_dot_div_with_err`, (ii) **Tier 2 (Full-Vocabulary Coarse Cauchy Enclosure)** bounding all remaining logits $j \notin \text{Top-K}$ via `_row_l2_norm_upper`, and (iii) **Tier 3 (`OUT_OF_ATLAS` Exact Host Fallback & Chart Spawning)** via `spawn_chart` whenever margins are insufficient, never emitting an uncertified guess.

**Live Multi-Chart & Budget Certificates (`algebraic_inference.run_all_certificates()`):**

| Certificate (`algebraic-inference`) | Certified Mathematical Quantity | Live Exact Output | Status |
| :--- | :--- | :--- | :---: |
| `certify_rounded_chart_transport_margin_exact` | Real & float host winner invariance | `winner = 0`, `min_certified_margin_lb = 93/32`, `real_strict = True`, `float_strict = True` | `exact` |
| `certify_multichart_contraction_exact` | Single global chart vs. local cover | `single_chart_err = 4 > margin 2`; `multi_chart_err = 1 < 2` | `exact` |
| `certify_multilayer_error_budget_exact` | Recursive Lipschitz depth envelope | `trajectory = ["0", "1/4", "5/8"]`, measured `3/8 <= 5/8` | `exact` |
| `certify_self_growing_atlas_stream_exact` | Streaming routing with `OUT_OF_ATLAS` | `n_queries = 3`, `spawns = 2`, `hits = 1`, `silent_errors = 0`, `min_margin_lb = 1.9167` | `exact` |
| `certify_edit_hodge_curl_exact` | Non-commuting chart edit obstruction | `commutator = 1`, irreducible Hodge $L^2$ curl floor `1/4` | `exact` |

Note also that `certify_chinchilla_inference_feasibility_exact` in `sequence-optim` verifies exact rational lifecycle compute-budget feasibility (`inference_tokens = 30`, `feasible = True`), while `ExactNumerics.IEEE754.FloatCancellationFlipLaw.bf16_vs_fp32_silent_flip` (developed in companion paper `P05` / `P05A`) exhibits how uncertified `bfloat16` cancellation flips near-zero margins that `OUT_OF_ATLAS` refuses cleanly.

---

## 6. Explicit Failure Boundaries, Counterexamples, and Limitations

| Mechanism | Certified Regime | Explicit Counterexample / Scope Limit | Formal Anchor |
| :--- | :--- | :--- | :--- |
| **DeltaNet Rank-1 Update** | Unit key $\beta \in [0, 2]$; general key $0 \le \beta \|k\|_2^2 \le 2$ | $\beta < 0$ or $\beta > 2$ strictly expands $\|H_\beta(k) k\|_2 > \|k\|_2$ | `deltaHouseholder_expands_outside_range` |
| **MLA Weight Absorption** | Decoupled RoPE & content latents; block-conformal $M$ | Nonzero cross-plane mixing under non-degenerate RoPE ($\sin\omega_a \neq 0$, distinct $\cos\omega_a$) cannot be absorbed statically | `coupled_rope_frequency_mixing_impossible` |
| **RoPE Context Scaling** | YaRN high-frequency preservation | Uniform Position Interpolation destroys lag-1 induction plane | `pi_destroys_lag1_induction_plane_witness` |
| **Muon / LoRA Gram Balance** | Full-rank polar factors; aligned SVD frames $(U_B, R, V_A)$ with equal initial $\sigma$ | Rank-deficient $P_B = \mathrm{diag}(1,0), P_A = I_2$ breaks $O(\eta^2)$ cancellation; unaligned LoRA pairs are outside exact invariance | `rank_deficient_polar_breaks_second_order_cancel` |
| **Newton–Schulz Iteration** | Singular values strictly in $(0, \sqrt{3})$ | $x_0 = 2 > \sqrt{3}$ maps to $p(2) = -1$ and exits $(0, 1]$ (`bounded_incomplete`) | `nsStep_maps_Ioo_sqrt3_into_Ioc_one` |
| **`E₈` vs. Padé / GPT-2 Lemmas** | Unconditional $E_8$ covering radius $R_{\text{cov}}^2 \le 1 < 2$ | `algebraic_activation_uniform_envelope_bound` & `algebraic_gpt2_end_to_end_winner_certification` are conditional error-budget composition lemmas, not formal Padé error proofs or real-weight GPT-2 verifiers | `e8_covering_radius_sq_le_one_beats_z8` |
| **Three-Tier `OUT_OF_ATLAS` Dispatch** | Valid transport bound $\tau$ and host rounding bound $\eta_x$ (`h1, h2, hTrans, hHost`) | Single global chart error `4 > margin 2` forces `OUT_OF_ATLAS`; uncertified external host rounding violating $\eta_x$ invalidates Tier 1/2 soundness | `three_tier_fused_dispatch_zero_silent_error` |

**Scope of Empirical Claims:** All executable tests reported in this manuscript run offline on exact rational and pure-NumPy witnesses without PyTorch checkpoints or GPU training runs. Measuring wall-clock throughput and hit rates of `FusedSubspaceChartRouter` or aligned Muon/LoRA trajectories on billion-parameter pretrained weights is an empirical systems evaluation distinct from the formal algebraic guarantees proved here.

---

## 7. Reproducibility Protocol and Primary Prior-Art Positioning

### 7.1 Offline Zero-Torch Reproducibility (Python 3.10+ Compatible)

All Lean 4 proofs and exact-rational / `frexp`-`ldexp` runtime verifiers reproduce offline without PyTorch or network downloads (use `-I -B -O -X utf8` on Python 3.10, or `-I -P -B -O -X utf8` on Python 3.11+):

```bash
# Verify Lean 4 packages with zero warnings (0 sorry, 3 standard axioms)
lake build VerificationKernel --wfail
lake build ExactNumerics --wfail
lake build AlgebraicInference --wfail
lake build SequenceOptim --wfail

# Install Python packages and run architecture, optimizer & routing certificates
pip install verification-kernel exact-numerics algebraic-inference sequence-optim
python -I -B -O -X utf8 -c "import sequence_optim as so, algebraic_inference as ai; print('SO:', all(v['holds'] for v in so.run_all_certificates().values()), 'AI:', all(v['holds'] for v in ai.run_all_certificates().values()))"
python -I -B -O -X utf8 -c "from fractions import Fraction; import sequence_optim as so; print('NS(17/10):', so.certify_newton_schulz_basin_exact(Fraction(17,10))['holds'], 'NS(2):', so.certify_newton_schulz_basin_exact(Fraction(2))['holds'])"
```

### 7.2 Primary-Source Verified Prior-Art Positioning

Every external citation below has been verified against primary bibliographic records:

- **Parallel Linear Transformers with Delta Rule — Yang, S., Wang, B., Zhang, Y., Shen, Y., & Kim, Y. (2024),** *Parallelizing Linear Transformers with the Delta Rule over Sequence Length* (NeurIPS 2024, `arXiv:2406.06484`): Introduced hardware-efficient parallel DeltaNet training. We formalize exact Householder contraction boundaries ($\beta \in [0, 2]$), Kaczmarz Pythagorean Frobenius descent, and four-inequality bounded-write action contracts in Lean 4.
- **Rotary Position Embeddings, Context Extension & Attention Sinks — Su, J., Lu, Y., Pan, S., Murtadha, A., Wen, B., & Liu, Y. (2024),** *RoFormer: Enhanced Transformer with Rotary Position Embedding* (*Neurocomputing*, 568, 127063, `DOI: 10.1016/j.neucom.2023.127063`, `arXiv:2104.09864`), **Peng, B., Quesnelle, J., Fan, H., & Shippole, E. (2024),** *YaRN: Efficient Context Window Extension of Large Language Models* (ICLR 2024, `arXiv:2309.00071`), and **Xiao, G., Tian, Y., Chen, B., Han, S., & Lewis, M. (2024),** *Efficient Streaming Language Models with Attention Sinks* (ICLR 2024, `arXiv:2309.17453`): Introduced RoPE, NTK-by-parts frequency preservation, and attention-sink streaming. We prove exact lag-1 invariance for YaRN versus destruction under uniform PI, multiplicative primacy-sink/RoPE lag cascades, and logarithmic temperature scaling trichotomies.
- **Multi-Head Latent Attention — DeepSeek-AI (2024),** *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model* (`arXiv:2405.04434`): Introduced MLA with decoupled RoPE channels for low-rank KV compression. We prove via the multi-plane RoPE commutant theorem (`coupled_rope_commutant_obstruction_iff`) that decoupling is algebraically necessary and sufficient for exact static cross-plane matrix absorption.
- **Low-Rank Adaptation & Spectral-Norm Steepest Descent — Hu, E. J., Shen, Y., Wallis, P., Allen-Zhu, Z., Li, Y., Wang, S., Wang, L., & Chen, W. (2022),** *LoRA: Low-Rank Adaptation of Large Language Models* (ICLR 2022, `arXiv:2106.09685`) and **Bernstein, J., & Newhouse, L. (2024),** *Old Optimizer, New Norm: An Anthology* (`arXiv:2409.20325`): Established low-rank adaptation and first-order steepest descent under operator norms. We prove uniqueness of polar spectral-norm steepest descent, exact $O(\eta^2)$ Gram-imbalance cancellation (and its rank-deficient failure), aligned-SVD balance invariance, and the exact $(0, \sqrt{3})$ Newton–Schulz matrix polar convergence basin.
- **Root-Lattice Quantization & Floating-Point Error Analysis — Conway, J. H., & Sloane, N. J. A. (1999),** *Sphere Packings, Lattices and Groups* (3rd ed., Springer, *Grundlehren der mathematischen Wissenschaften*, Vol. 290, `DOI: 10.1007/978-1-4757-6568-7`, `ISBN: 978-0-387-98585-5`) and **Higham, N. J. (2002),** *Accuracy and Stability of Numerical Algorithms* (2nd ed., SIAM, `DOI: 10.1137/1.9780898718027`): Established $E_8$ lattice decoding and rigorous floating-point rounding bounds. We formalize the $E_8$ versus $\mathbb{Z}^8$ covering-radius dominance in Lean 4 and engineer scaling-safe `frexp`/`ldexp` norm enclosures driving zero-silent-error `OUT_OF_ATLAS` multi-chart routing across 627 orders of magnitude.

---

## 8. Conclusion

Across hybrid sequence memory, spectral-norm matrix optimization, and certified runtime inference, the boundary between valid algebraic invariance and silent failure is sharp: $\beta \in [0, 2]$ separates Householder contraction from expansion; decoupled RoPE separates exact zero-residual MLA absorption from the block-conformal commutant wall; aligned-SVD full-rank polar updates and $(0, \sqrt{3})$ singular values separate quadratic Newton–Schulz convergence from Gram drift and negative fixed-point collapse; and exponent-factored `frexp`/`ldexp` enclosures paired with `OUT_OF_ATLAS` fallback eliminate silent scale collapse across $10^{-320}$ to $10^{307}$. Packaging these results as machine-checked Lean 4 theorems coupled to fail-closed exact-rational and pure-NumPy verifiers establishes an inspectable foundation for both theoretical analysis and future large-scale empirical systems benchmarks.

---

## 9. References

1. Jeremy Bernstein, & Laker Newhouse (2024). *Old Optimizer, New Norm: An Anthology*. arXiv preprint. `arXiv:2409.20325`.
2. John H. Conway, & Neil J. A. Sloane (1999). *Sphere Packings, Lattices and Groups (3rd ed.)*. Grundlehren der mathematischen Wissenschaften, Vol. 290, Springer. `DOI: 10.1007/978-1-4757-6568-7; ISBN: 978-0-387-98585-5`.
3. DeepSeek-AI (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model*. arXiv technical report. `arXiv:2405.04434`.
4.  DeepSeek-AI, Aixin Liu, Bei Feng, Bing Xue, Bingxuan Wang, Bochao Wu, et al. (2024). *DeepSeek-V3 Technical Report*. arXiv technical report (DOI: 10.48550/arXiv.2412.19437). `arXiv:2412.19437`.
5. Nicholas J. Higham (2002). *Accuracy and Stability of Numerical Algorithms (2nd ed.)*. Society for Industrial and Applied Mathematics (SIAM). `DOI: 10.1137/1.9780898718027`.
6. Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, & Weizhu Chen (2022). *LoRA: Low-Rank Adaptation of Large Language Models*. International Conference on Learning Representations (ICLR 2022). `arXiv:2106.09685`.
7. Bowen Peng, Jeffrey Quesnelle, Honglu Fan, & Enrico Shippole (2024). *YaRN: Efficient Context Window Extension of Large Language Models*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.00071`.
8. Jianlin Su, Murtadha Ahmed, Yu Lu, Shengfeng Pan, Bo Wen, & Yunfeng Liu (2024). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. Neurocomputing, 568, 127063. `DOI: 10.1016/j.neucom.2023.127063; arXiv:2104.09864`.
9. Guangxuan Xiao, Yuandong Tian, Beidi Chen, Song Han, & Mike Lewis (2024). *Efficient Streaming Language Models with Attention Sinks*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.17453`.
10. Songlin Yang, Jan Kautz, & Ali Hatamizadeh (2024). *Gated Delta Networks: Improving Mamba2 with Delta Rule*. arXiv preprint (DOI: 10.48550/arXiv.2412.06464). `arXiv:2412.06464`.
11. Songlin Yang, Bailin Wang, Yu Zhang, Yikang Shen, & Yoon Kim (2024). *Parallelizing Linear Transformers with the Delta Rule over Sequence Length*. Advances in Neural Information Processing Systems (NeurIPS 2024). `arXiv:2406.06484`.
