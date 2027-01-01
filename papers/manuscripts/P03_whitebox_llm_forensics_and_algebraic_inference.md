# P03 — Weight-Native Exact Transformer Forensics: Aggregate Attention Recovery, Four-Channel Nonlinear SwiGLU Algebra, Equal-Bias vs. General Flip-Radius Certificates, and Construct–Readback Betti Bridges

> **Owning Packages:** `atlas-whitebox` (`AtlasWhitebox.*`), `algebraic-inference` (`AlgebraicInference.*`), `exact-numerics` (`ExactNumerics.*`), `verification-kernel` (`VerificationKernel.*`)
> **Repository Organization:** `github.com/OperatorPhoenix/{verification-kernel,exact-numerics,algebraic-inference,atlas-whitebox}`
> **Licensing:** Software and Lean 4 formalizations under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); manuscript prose under `MITNC-1.1`
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Companion Empirical Validation Campaign:** For the Pass-4 external open-weight checkpoint selection matrix, native-read validation protocol (`recon == model`, zero SAE/probe surrogates), and live local pilot receipts on cached `gpt2` and `Qwen/Qwen2.5-1.5B` weights (verifying SwiGLU 4-channel decomposition, 1-parameter gauge invariance, KV-projection nullspace firewalls vs. full-block propagation, and relative pre-norm flip-radius witnesses), see `pass4-closure-and-new-mathematics/track-d-empirical-validation/{NEURAL_CHECKPOINT_SELECTION_MATRIX.md,NEURAL_EMPIRICAL_VALIDATION_PROTOCOL.md,LOCAL_NEURAL_PILOT_RECEIPTS.json}`.
> **Provenance:** Research questions, mathematical architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 formalizations and executable verifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Interpretability and model-editing workflows built on forward activation hooks, causal patching, or learned sparse surrogates introduce an unmeasured gap between the explanatory proxy and the underlying network parameters. When a linear concept-erasure projector reports zero linear correlation on a validation slice, nonlinear gated pathways in modern SwiGLU transformers can still transmit exact quadratic and cubic residuals; when a heuristic readout margin is computed in reduced precision or under unequal class biases, a purported stability radius can fail silently. We develop a weight-native algebraic inspection, editing, and topological verification framework (`residual -> 0` recomputed directly from raw weight tensors) formalized in Lean 4 and paired with zero-slack exact rational (`Fraction`) and pure-NumPy runtime certificates.

Our framework establishes six interlocking formal and executable results across `atlas-whitebox` and `algebraic-inference`: (1) necessary and sufficient weight-space criteria for fixed-value aggregate attention write kernels together with direct linear-stage KV-cache nullspace firewalls; (2) 1-parameter gauge-invariant SwiGLU cubic tensor identifiability, orthogonal Jacobi multi-slice unmixing, and exact four-channel nonlinear post-training weight-diff identities (explicitly distinguishing Lean's `PD2` partition from the executable telescoping partition); (3) exact accounting of bilinear and trilinear ghost cross-terms under naive linear weight merging contrasted with zero-ghost disjoint prune-and-graft slot merging and complete nonlinear subspace invariance firewalls that strictly separate from linear LEACE erasure; (4) sharp exact componentwise relative pre-normalization fan flip-radius certification for equal-bias normalized readouts paired with fail-closed refusal whenever unequal biases or inconsistent margins violate the theorem's hypotheses; (5) contravariant Region-Decision Topology (RDT) pullback algebra, closed-map topological folding necessity for disconnected cells, and a closed-loop construct–readback nerve congruence bridge proving identical Eckmann–Hodge simplicial Betti spectra across every homological degree on certified ball covers; and (6) explicit counterexamples and measured scope limits separating standalone zero-`torch` exact algebraic witnesses from partial empirical structure on external dense pretrained checkpoints. Every runtime certificate binds explicitly to a compiled primary Lean 4 declaration, discharges hypotheses without floating-point slack, and preserves unmodified failure diagnostics whenever premises do not hold.

---

## 1. Scientific Stakes and the Weight-Native Epistemic Discipline

Mechanistic interpretability faces an epistemic verification problem before it faces a scaling problem. Suppose a diagnostic pipeline attaches activation hooks to a frozen transformer, trains a sparse autoencoder or linear probe on collected activations, deletes a linear direction from a residual stream, and reports that a target behavior has been isolated or erased. Three distinct sources of silent error remain unseparated:

1. **Surrogate-to-model discrepancy:** The learned proxy explains a fraction of activation variance on a finite prompt sample, leaving no algebraic bound on whether residual behavior resides in unmodeled features or in nonlinear interactions among modeled weights.
2. **Gauge ambiguity and cross-channel leakage:** Modern transformer blocks carry continuous parameter symmetries—general linear basis changes $Q \mapsto Q G, K \mapsto K G^{-\top}$ in attention score maps, 2-parameter scaling $(w_j, u_j, d_j) \mapsto (\alpha_j w_j, \beta_j u_j, (\alpha_j \beta_j)^{-1} d_j)$ in homogeneous bilinear or ReLU-GLU layers, and strictly **1-parameter** linear-branch scaling $(u_j, d_j) \mapsto (\alpha_j u_j, \alpha_j^{-1} d_j)$ in SwiGLU layers (where non-homogeneity $\mathrm{SiLU}(\beta z) \neq \beta \mathrm{SiLU}(z)$ breaks gate rescaling). Any diagnostic that is not invariant under these symmetries measures coordinate artifacts rather than intrinsic function structure, and any purely linear erasure operator can leave nonlinear Hadamard products $\mathrm{SiLU}(W_g x) \odot (W_u x)$ intact.
3. **Hypothesis-to-runtime drift:** Even when a mathematical theorem is true on paper—for instance, a sharp componentwise relative fan flip-radius formula under equal class biases—calling a runtime helper on inputs with unequal biases or inconsistent margins silently produces an invalid certificate unless the software verifies every formal premise in exact arithmetic and refuses execution when any hypothesis fails.

The weight-native discipline formalized in `atlas-whitebox` and `algebraic-inference` replaces surrogate inference with three strict requirements:

- **Native recomputation (`recon == model`):** Every algebraic decomposition, gauge invariant, diff channel, and nullspace projection is computed directly from raw weight matrices and checked against exact algebraic identities with zero residual. Hook-based or surrogate-probe measurements may suggest hypotheses, but never serve as formal evidence.
- **Planted ground-truth calibration prior to external dense-checkpoint claims:** Every recovery algorithm (such as cubic tensor unmixing or slot-level graft isolation) is validated first against exact zero-`torch` planted synthetic witnesses where exact recovery is algebraically guaranteed, strictly separated from empirical measurements on external third-party pretrained checkpoints loaded via optional `[torch]`/`[hf]` extras.
- **Fail-closed Semantic `C14` v3 runtime certificates:** Every executable certifier carries an explicit contract (`THEOREM_SEMANTIC_CONTRACTS`) naming its compiled primary Lean 4 declaration (`Primary declarations` strictly distinguished from `Compiler auxiliaries`), its interpretation tier (`algebraic_identity`, `structural_invariance_law`, `compositional_algebra_law`, `geometric_radius_bound`), and exact rational premise checks (`fractions.Fraction`, zero `.limit_denominator` truncation on decision paths, zero bare `assert` statements). When a premise fails, the certifier returns `holds = False`, `certificate_status = "bounded_incomplete"`, and preserves the exact failure witness without clamping or coercing residuals.

```
Raw Weight Tensors (W_Q, W_K, W_V, W_O, W_g, W_u, W_o, W_readout)
        │
        ├──► Stage A: Attention Write & KV-Cache Nullspace Algebra
        │      • fixed_value_aggregate_iff (exact rank/simplex test)
        │      • kv_nullspace_edit_preserves_future_kv_cache_exact
        │
        ├──► Stage B: SwiGLU Cubic Tensor, 4-Channel Diff & Subspace Firewalls
        │      • swigluCubicForm_gauge_invariant (diagonal gauge invariance)
        │      • swiglu_nonlinear_four_channel_diff (exact residual = 0)
        │      • prune_and_graft_swiglu_zero_ghost vs. bilinear ghost cross-terms
        │      • swiglu_projector_complete_nonlinear_invariance vs. LEACE leak
        │
        ├──► Stage C: Normalized Readout Flip Radius (Equal-Bias vs. Refusal)
        │      • equal_bias_normalized_readout_sharp_flip_iff_any_radius
        │      • fail-closed refusal on bias_diff != 0 or forged margin
        │
        └──► Stage D: Compositional RDT Pullback & Construct–Readback Betti Bridge
               • pullbackDecision_comp & folding_necessary_for_disconnection
               • construct_readback_identical_betti_spectrum (all degrees q >= 0)
```

---

## 2. Weight-Native Aggregate Attention Recovery and Autoregressive KV-Cache Firewalls

### 2.1 Fixed-Value Aggregate Attention Characterization

Consider a single attention head with value projection $V \in \mathbb{R}^{d_v \times d}$ acting on a fixed sequence of $n$ context tokens $\{h_1, \dots, h_n\}$ to produce value vectors $v_i = V h_i \in \mathbb{R}^{d_v}$, output projection $W_O \in \mathbb{R}^{d \times d_v}$, and attention weight vector $p \in \Delta_{n-1} = \{p \in \mathbb{R}^n : \sum_{i=1}^n p_i = 1,\; p_i \ge 0\}$. The head's residual-stream write is

$$y(p) = W_O \sum_{i=1}^{n} p_i v_i.$$

A central question in weight-native attention forensics is identifiability: when does observing the aggregate output $y(p)$ uniquely determine the attention distribution $p$ (or equivalently, when is the aggregate write kernel contrast-independent)? Because $\sum_i (p_i - p'_i) = 0$ for any two simplex distributions $p, p' \in \Delta_{n-1}$, equality $y(p) = y(p')$ holds if and only if $\sum_i (p_i - p'_i) W_O v_i = 0$ for a zero-sum contrast vector $\delta = p - p'$.

**Theorem 2.1 (Fixed-Value Aggregate Attention Characterization).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.Attention.AggregateAttentionWrite.fixed_value_aggregate_iff`
- `AtlasWhitebox.Attention.AggregateAttentionWrite.aggregate_kernel_iff_contrast_independent`
- `AtlasWhitebox.Attention.AggregateAttentionWrite.minimum_observable_coordinates`
- `AtlasWhitebox.Attention.AggregateAttentionWrite.positive_probabilities_iff_contrast_independent`

Assume $W_O$ is injective on the value space ($\mathrm{rank}(W_O) = d_v$) and the value vectors $\{v_1, \dots, v_n\}$ are affinely independent (equivalently, no nonzero zero-sum contrast $\delta$ with $\sum_i \delta_i = 0$ lies in $\ker([v_1 \cdots v_n])$). Then for any two probability vectors $p, p'$ summing to $1$,

$$W_O \sum_{i=1}^{n} p_i v_i = W_O \sum_{i=1}^{n} p'_i v_i \iff p = p'.$$

Moreover, `aggregate_kernel_iff_contrast_independent` shows that the write kernel on the affine simplex hyperplane is trivial if and only if the projected value family $\{W_O v_i\}$ is contrast-independent, and `minimum_observable_coordinates` bounds the minimum linear readout dimension needed to recover attention weights uniquely.

**Worked Exact-Rational Verification (`audit_aggregate_attention_write` / `certify_aggregate_attention_write`).**
In the live default witness certified by `atlas_whitebox.run_all_certificates()`, we take $d_v = 2$, $n = 2$ keys, full-rank output projection $\mathrm{rank}(W_O) = 2$ (`o_injective = True`), and affinely independent value vectors (`v_affine_rank = 2`, `v_affine_independent = True`). Using exact Gaussian elimination (`exact_rref_rank` over `Fraction`) rather than floating-point SVD thresholds:

- Both simplex sums verify identically: $\sum_i p_i = 1$, $\sum_i p'_i = 1$ (`sum_p_exact = "1"`, `sum_p_prime_exact = "1"`).
- Under `AtlasWhitebox.Attention.AggregateAttentionWrite.fixed_value_aggregate_iff`, the four required Lean binders (`hO`, `hV`, `hs`, `hs'`) are discharged exactly in $\mathbb{Q}$, returning `holds = True`, `certificate_status = "exact"`, `interpretation_tier = "algebraic_identity"`.
- **Rank-Deficiency Failure Case:** If $W_O$ drops rank ($\mathrm{rank}(W_O) < d_v$) or two value vectors coincide ($v_1 = v_2$), the zero-sum contrast $\delta = (1, -1)$ lies in the write kernel; distinct attention distributions $p \neq p'$ produce identical writes $y(p) = y(p')$, and the exact certifier immediately marks `o_injective = False` or `v_affine_independent = False` and refuses identifiability.

### 2.2 Attention Gauge Invariance, Pearce Routing and Autoregressive KV-Cache Firewalls

Attention circuits also compose across tokens and layers with exact algebraic invariants:

- **Bilinear QK Gauge Invariance:** `AtlasWhitebox.Attention.AttentionIntrinsicGauge.qkLogits_gl_gauge_invariant` proves that for any invertible head-basis transform $G \in \mathrm{GL}(d_k)$, replacing $(W_Q, W_K) \mapsto (G W_Q, G^{-\top} W_K)$ leaves every query–key logit $q^\top k$ strictly unchanged.
- **Pearce Routing & Dobrushin-Hodge Contraction:** `AtlasWhitebox.Attention.AttentionToPearceCircuitRouting.head_routing_firewall_of_range_in_ker` proves that if an upstream head's output range lies inside the kernel of a downstream projection, cross-coupling vanishes identically (`cross_coupling_zero_iff_range_in_ker`), while `AtlasWhitebox.Attention.AttentionToPearceCircuitRouting.attnOut_diff_norm_le_dobrushin_hodge` bounds attention output perturbations via Dobrushin simplex contraction (`AtlasWhitebox.Attention.AttentionSoftmaxPolytopeGeometry.dobrushin_chain_diam_contraction`).
- **Direct Linear-Stage KV-Cache Nullspace Firewall vs. Terminal-Layer Transplants:** Editing an intermediate residual stream in an autoregressive transformer threatens to perturb downstream key and value projections. Three compiled theorems establish the exact algebraic scope:
  1. `AtlasWhitebox.Attention.AutoregressiveKVCacheFirewallAndTurnTransplant.kv_nullspace_edit_preserves_future_kv_cache_exact`: For direct **linear** key/value projections $W_K, W_V$ (with no intervening `RMSNorm`/`LayerNorm`, which alters radial norm $\|h + \delta h\| \neq \|h\|$, and no intervening nonlinear MLPs), any readout update $W_{d,\text{sub}}$ satisfying $W_K W_{d,\text{sub}} = 0$ and $W_V W_{d,\text{sub}} = 0$ leaves every projected key $W_K(h + \delta h) = W_K h$ and value $W_V(h + \delta h) = W_V h$ identically unchanged (`residual = 0`).
  2. `AtlasWhitebox.Attention.AutoregressiveKVCacheFirewallAndTurnTransplant.terminal_layer_slot_transplant_kv_free_turn_flip`: Because a transformer block computes its attention KV write *before* its terminal SwiGLU MLP, transplanting protocol slots into the final block bypasses any intervening normalization or downstream attention layers and flips the current-turn decision with zero step-$t$ KV-cache pollution whenever `deficit + B_tail < gain`.
  3. `AtlasWhitebox.Attention.AutoregressiveKVCacheFirewallAndTurnTransplant.unprojected_edit_kv_cache_future_attention_drift_witness`: Conversely, an explicit 2D witness (`WU = [1, 0], WV = [1, 1]`) proves that an unprojected edit `dh_raw = [1, 0]` pollutes $W_V \cdot dh_{\text{raw}} = 1 \neq 0$, whereas the KV-nullspace-projected edit `dh_fw = [1, -1]` attains the identical unit readout shift $W_U \cdot dh_{\text{fw}} = 1$ with $W_V \cdot dh_{\text{fw}} = 0$.

---

## 3. SwiGLU Cubic Tensor Identifiability, Jacobi Unmixing and Four-Channel Weight-Diff Algebra

### 3.1 One-Parameter Gauge-Invariant Cubic Tensor and Diagonal Unmixing

Modern decoder-only transformers (following Shazeer 2020) replace single-branch MLPs with SwiGLU blocks, written in the exact branch convention used across all Lean 4 modules and Python certifiers in `atlas-whitebox` ($\mathrm{SiLU}$ applied to the gate branch $W_g$):

$$f(x) = W_d \bigl(\mathrm{SiLU}(W_g x) \odot (W_u x)\bigr) = \sum_{j=1}^{m} d_j \, \mathrm{SiLU}(\langle w_j, x \rangle) \, \langle u_j, x \rangle,$$

where $\mathrm{SiLU}(z) = z \cdot \sigma(z) = \frac{z}{1 + e^{-z}}$, $w_j, u_j \in \mathbb{R}^d$ are the gate and up-projection rows, and $d_j \in \mathbb{R}^{d_{\text{out}}}$ are the down-projection columns. Expanding $\mathrm{SiLU}(z)$ around the origin gives

$$\mathrm{SiLU}(z) = \frac{1}{2} z + \frac{1}{4} z^2 - \frac{1}{48} z^4 + O(z^6).$$

Notice that the cubic term vanishes in $\mathrm{SiLU}(z)$, so the scalar readout $\langle v, f(x) \rangle$ decomposes cleanly by parity:
- Its **even (quadratic)** leading component is $\frac{1}{2} \sum_j \langle v, d_j \rangle \langle w_j, x \rangle \langle u_j, x \rangle$, corresponding to the symmetric bilinear Pearce operator (`pearceOp`).
- Its **odd (cubic)** leading component is the asymmetric degree-3 cubic form (`CubicTensor.lean:38`):

$$T_v(x) = \frac{1}{4} \sum_{j \in s} \langle v, d_j \rangle \, \langle w_j, x \rangle^2 \, \langle u_j, x \rangle.$$

**Theorem 3.1 (SwiGLU Cubic Form 1-Parameter Gauge Invariance & Pre-Norm Odd-Limit Extraction).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.SwiGLU.SwiGLUCubicTensorIdentifiability.swigluCubicForm_gauge_invariant`
- `AtlasWhitebox.SwiGLU.SwiGLUCubicTensorIdentifiability.prenorm_swiglu_odd_div_cube_tendsto_cubicForm`
- `AtlasWhitebox.SwiGLU.SwiGLUCubicTensorIdentifiability.pearceOp_swap_invariant_cubicForm_breaks`
- `AtlasWhitebox.SwiGLU.OrthogonalJacobiMultiSliceUnmixing.frobNormSq_eq_diag_add_offdiag`
- `AtlasWhitebox.SwiGLU.OrthogonalJacobiMultiSliceUnmixing.eq_diagonal_of_offDiagLoss_eq_zero`

Under any nonzero per-neuron **1-parameter** linear-branch rescaling $(u_j, d_j) \mapsto (\alpha_j u_j, \alpha_j^{-1} d_j)$ with $\alpha_j \neq 0$ (holding $w_j$ fixed, since $\mathrm{SiLU}(\beta z) \neq \beta \mathrm{SiLU}(z)$), the cubic tensor $T_v(x)$ is strictly invariant (`swigluCubicForm_gauge_invariant`). Furthermore:
1. For a bias-free Pre-Norm residual SwiGLU block $B(x) = x + \mathrm{GLU}\bigl(\Gamma(C x / \sqrt{\varepsilon + \|C x\|^2 / D})\bigr)$ with $D > 0, \varepsilon > 0$, subtracting the linear skip $-t\langle v, x \rangle$ from the antisymmetric odd probe $\langle v, B(t x) - B(-t x) \rangle / 2$ and dividing by $t^3$ converges as $t \to 0$ directly to $\varepsilon^{-3/2} \mathrm{swigluCubicForm}(s, w, u, d, v, \Gamma(C x))$ (`prenorm_swiglu_odd_div_cube_tendsto_cubicForm`).
2. Unlike the quadratic Pearce operator, which is invariant under swapping $w_j \leftrightarrow u_j$, the cubic form explicitly breaks $(w_j, u_j)$ swap symmetry (`pearceOp_swap_invariant_cubicForm_breaks`), distinguishing the SiLU-gated branch $w_j$ from the linear up-branch $u_j$!
3. When multiple cubic tensor slices are jointly diagonalized by orthogonal Givens rotations (`givens2`), the Frobenius norm decomposes identically into diagonal contrast plus off-diagonal loss (`frobNormSq_eq_diag_add_offdiag`), and zero off-diagonal loss certifies exact diagonalization (`eq_diagonal_of_offDiagLoss_eq_zero`).

**Worked Exact-Rational Gauge Check (`certify_swiglu_cubic_gauge_invariance`).**
The standalone Python certifier `audit_swiglu_cubic_gauge_invariance` evaluates the exact rational trilinear form $\sum_j \langle U_j, x \rangle \langle V_j, x \rangle \langle W_j, x \rangle$ under 1-parameter diagonal rescaling $(U_j, V_j) \mapsto (\alpha_j U_j, \alpha_j^{-1} V_j)$ (algebraically isomorphic in gauge action to `swigluCubicForm_gauge_invariant`, where $\langle w_j, x \rangle^2$ is held fixed). On the live 2-neuron, 2-dimensional witness executed by `atlas_whitebox.run_all_certificates()` with all rescaling factors $\alpha_j \neq 0$ (`all_alpha_nonzero = True`), the original and rescaled forms both evaluate in exact rational arithmetic to

$$T_3^{\text{orig}}(x) = \frac{75}{64}, \qquad T_3^{\text{gauged}}(x) = \frac{75}{64}, \qquad \left|T_3^{\text{orig}}(x) - T_3^{\text{gauged}}(x)\right| = 0.$$

The Lean binder `hα` ($\forall j, \alpha_j \neq 0$) is explicitly verified in $\mathbb{Q}$; passing $\alpha_j = 0$ immediately trips a fail-closed refusal.

### 3.2 Exact Four-Channel Nonlinear Post-Training SwiGLU Diff Decomposition

Given a base SwiGLU block with parameters $(W_d, W_g, W_u)$ and a fine-tuned ("instruct") block $(W_d + \Delta W_d, W_g + \Delta W_g, W_u + \Delta W_u)$, let $g = \mathrm{SiLU}(W_g x)$, $g_{\text{inst}} = \mathrm{SiLU}((W_g + \Delta W_g) x)$, $\Delta g = g_{\text{inst}} - g$, $u = W_u x$, and $\Delta u = \Delta W_u x$. Expanding $F_{\text{inst}}(x) - F_{\text{base}}(x)$ with zero linear-Taylor approximation admits two algebraically equivalent, exact zero-residual 4-channel groupings—which we distinguish explicitly because their per-channel $\ell_1$ norms differ:

1. **Lean `PD2` Emergent-Delta Partition (`swiglu_nonlinear_four_channel_diff`):**
   - `Ch1_PD2` (up/down edits on base gate): $\Delta W_d (g \odot u) + (W_d + \Delta W_d)(g \odot \Delta u)$,
   - `Ch2_PD2` (gate shift on base up/down): $W_d (\Delta g \odot u)$,
   - `Ch3_PD2` (2-way gate-shift cross terms): $\Delta W_d (\Delta g \odot u) + W_d (\Delta g \odot \Delta u)$,
   - `Ch4_PD2` (pure 3-way emergent delta): $\Delta W_d (\Delta g \odot \Delta u)$.
2. **Python Telescoping Partition (`audit_swiglu_four_channel_diff`):**
   - `Ch1_py` (pure readout shift): $\Delta W_d (g \odot u)$,
   - `Ch2_py` (up-branch shift under aligned readout): $(W_d + \Delta W_d)(g \odot \Delta u)$,
   - `Ch3_py` (gate-activation shift under aligned readout): $(W_d + \Delta W_d)(\Delta g \odot u)$,
   - `Ch4_py` (joint gate$\times$up synergy under aligned readout): $(W_d + \Delta W_d)(\Delta g \odot \Delta u)$.

**Theorem 3.2 (Exact Four-Channel Nonlinear & Seven-Channel Cubic Diff Identities).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.Editing.PostTrainingSwiGLUDiffDecomposition.swiglu_nonlinear_four_channel_diff`
- `AtlasWhitebox.Editing.PostTrainingSwiGLUDiffDecomposition.swiglu_forward_instruct_minus_base_exact`
- `AtlasWhitebox.Editing.PostTrainingSwiGLUDiffDecomposition.swiglu_cubic_seven_channel_diff`
- `AtlasWhitebox.Editing.PostTrainingSwiGLUDiffDecomposition.siluReal_global_two_lipschitz`
- `AtlasWhitebox.Editing.PostTrainingSwiGLUDiffDecomposition.siluReal_gate_shift_ball_bound`

Both 4-channel sums equal $F_{\text{inst}}(x) - F_{\text{base}}(x)$ identically with zero residual for every input $x$ and every perturbation $(\Delta W_d, \Delta W_g, \Delta W_u)$ (`swiglu_nonlinear_four_channel_diff`, `swiglu_forward_instruct_minus_base_exact`). Because $\mathrm{SiLU}$ is globally $2$-Lipschitz (`siluReal_global_two_lipschitz`), the gate-shift channels obey exact ball bounds (`siluReal_gate_shift_ball_bound`), and expanding the cubic slice resolves all $2^3 - 1 = 7$ multilinear diff channels (`swiglu_cubic_seven_channel_diff`).

**Live Exact-Rational Decomposition Table (`certify_swiglu_four_channel_diff`, Python Telescoping Partition under Exact Degree-2 `quadratic_silu` Proxy $\tilde\phi(z) = z/2 + z^2/4$).**
To keep all evaluations inside exact $\mathbb{Q}$ (`Fraction`) without transcendental `exp` rounding, `audit_swiglu_four_channel_diff` evaluates `gate_mode = "quadratic_silu"` ($\tilde\phi(z) = \frac{1}{2} z + \frac{1}{4} z^2$). Executing `atlas_whitebox.run_all_certificates()` on the canonical 2D/2-neuron witness yields:

| Quantity (Python Telescoping Partition, `quadratic_silu`) | Exact Rational Value | Decimal Approximation | Algebraic Role |
| :--- | ---: | ---: | :--- |
| Direct difference $\|F_{\text{inst}}(x) - F_{\text{base}}(x)\|_1$ | `2913/1024` | `2.844727` | Exact ground-truth behavioral delta |
| `Ch1_py` ($\Delta W_d (g \odot u)$) $\ell_1$ | `19/32` (`608/1024`) | `0.593750` | Pure readout shift on frozen base features |
| `Ch2_py` ($(W_d + \Delta W_d)(g \odot \Delta u)$) $\ell_1$ | `127/512` (`254/1024`) | `0.248047` | Up-branch shift on frozen base gate |
| `Ch3_py` ($(W_d + \Delta W_d)(\Delta g \odot u)$) $\ell_1$ | `2871/1024` | `2.803711` | Dominant gate-activation shift |
| `Ch4_py` ($(W_d + \Delta W_d)(\Delta g \odot \Delta u)$) $\ell_1$ | `27/128` (`216/1024`) | `0.210938` | Non-additive gate$\times$up synergy |
| **Vector-sum residual $\|F_{\text{inst}} - F_{\text{base}} - \sum_{k=1}^4 C_k\|_1$** | **`0`** | **`0.000000`** | **Exact algebraic closure (`identity_holds = True`)** |

Notice that $\sum_{k=1}^4 \|C_k\|_1 = \frac{3949}{1024} > \frac{2913}{1024}$ due to partial signed cancellation across channels, while the vector sum closes with **exact residual `0`**. Because `Ch1_PD2 = Ch1_py + Ch2_py` and `Ch2_PD2 + Ch3_PD2 + Ch4_PD2 = Ch3_py + Ch4_py`, both partitions close with zero residual while grouping cross-terms differently; downstream consumers comparing per-channel norms must specify which partition they report.

---

## 4. Zero-Ghost Slot Merging vs. Bilinear Cross-Terms and Nonlinear Subspace Firewalls vs. LEACE

### 4.1 Why Linear Parameter Merging Generates Ghost Cross-Terms

Suppose a base model or two task adapters $(\Delta W_g^{(1)}, \Delta W_u^{(1)})$ and $(\Delta W_g^{(2)}, \Delta W_u^{(2)})$ share the same hidden slots and are merged linearly by parameter addition: $W_g = W_g^{(0)} + \Delta W_g^{(1)} + \Delta W_g^{(2)}$ and $W_u = W_u^{(0)} + \Delta W_u^{(1)} + \Delta W_u^{(2)}$ (or directly $W_g = W_g^{(1)} + W_g^{(2)}, W_u = W_u^{(1)} + W_u^{(2)}$ in the zero-base delta form). Even if the two adapters' output readouts are strictly orthogonal, the elementwise Hadamard product inside each neuron expands bilinearly into own terms plus **two bilinear ghost cross-terms**:

$$(W_g^{(1)} x + W_g^{(2)} x) \odot (W_u^{(1)} x + W_u^{(2)} x) = \underbrace{(W_g^{(1)} x \odot W_u^{(1)} x) + (W_g^{(2)} x \odot W_u^{(2)} x)}_{\text{Own terms}} + \underbrace{(W_g^{(1)} x \odot W_u^{(2)} x) + (W_g^{(2)} x \odot W_u^{(1)} x)}_{\text{2 bilinear ghost cross-terms}}.$$

**Theorem 4.1 (Bilinear & Trilinear Merge Ghosts vs. Zero-Ghost Disjoint Prune-and-Graft).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.Editing.ZeroInterferenceSwiGLUMerging.linear_merge_bilinear_ghost_cross_terms`
- `AtlasWhitebox.Editing.ZeroInterferenceSwiGLUMerging.linear_merge_trilinear_ghost_decomposition`
- `AtlasWhitebox.Editing.ZeroInterferenceSwiGLUMerging.orthogonal_readouts_nonlinear_merge_ghost_witness`
- `AtlasWhitebox.Editing.ZeroInterferenceSwiGLUMerging.prune_and_graft_swiglu_zero_ghost`
- `AtlasWhitebox.Editing.ZeroInterferenceSwiGLUMerging.prune_and_graft_base_drift_eq_pruned_tail`
- `AtlasWhitebox.Editing.CrossAdapterJailbreakAndSafetyFirewall.frobenius_orthogonal_adapters_jailbreak_witness`
- `AtlasWhitebox.Editing.CrossAdapterJailbreakAndSafetyFirewall.two_adapter_swiglu_cross_interference_exact`

Linear merging inevitably injects bilinear (and cubic trilinear) ghost cross-terms even when adapter readouts are Frobenius-orthogonal (`orthogonal_readouts_nonlinear_merge_ghost_witness`, `frobenius_orthogonal_adapters_jailbreak_witness`), creating unmonitored cross-adapter jailbreak pathways. By contrast, partitioning the hidden neuron index set $U = S_0 \sqcup S_1 \sqcup S_2$ into pairwise disjoint slot sets (`hcov`, `h01`, `h02`, `h12`) and installing each adapter exclusively on its own pruned-and-grafted slots yields:
1. **Exact zero ghost cross-terms** (`prune_and_graft_swiglu_zero_ghost`), and
2. **Exact base-drift accounting:** the deviation from the base model on untouched tasks equals the pruned-tail contribution identically (`prune_and_graft_base_drift_eq_pruned_tail`).

**Live Exact-Rational Comparison (`swiglu_bilinear_ghost` vs. `swiglu_zero_ghost_merge`).**
In the live `atlas_whitebox.run_all_certificates()` audit:
- **Linear merge (`linear_merge_bilinear_ghost_cross_terms`):** `own_terms_exact = 17/8` (`34/16`), `cross_12_exact = 5/2` (`40/16`), `cross_21_exact = -63/16`, yielding `ghost_total_exact = 40/16 - 63/16 = -23/16` and `merged_bilinear_exact = 34/16 - 23/16 = 11/16` (`residual_exact = 0`). The ghost cross-terms (`-23/16`) invert over two-thirds of the intended own-term signal (`17/8`).
- **Disjoint prune-and-graft (`prune_and_graft_swiglu_zero_ghost`, hidden dim 3):** With `covers_universe = True` and `disjoint_01 = disjoint_02 = disjoint_12 = True`, `ghost_cross_term_l1_exact = "0"` and `zero_ghost_holds = True`.

### 4.2 Nonlinear SwiGLU Subspace Firewall vs. Linear LEACE Leakage

Closed-form linear concept erasure (LEACE, Belrose et al. 2023) constructs an oblique projection removing linear covariance between a concept $Z$ and representation $X$. Why does linear erasure fail inside a SwiGLU block? Consider an antipodal SwiGLU neuron pair with opposing gate/up weights:

**Theorem 4.2 (Antipodal SwiGLU Quadratic Leakage & Complete Nonlinear Subspace Firewall).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.Editing.NonlinearSwiGLULEACESubspaceFirewall.antipodal_swiglu_pair_pure_quadratic`
- `AtlasWhitebox.Editing.NonlinearSwiGLULEACESubspaceFirewall.linear_erasure_quadratic_swiglu_leakage`
- `AtlasWhitebox.Editing.NonlinearSwiGLULEACESubspaceFirewall.hadamard_coactivation_gram_psd`
- `AtlasWhitebox.Editing.NonlinearSwiGLULEACESubspaceFirewall.swiglu_projector_complete_nonlinear_invariance`
- `AtlasWhitebox.Editing.CrossAdapterJailbreakAndSafetyFirewall.swiglu_alphaedit_safety_firewall_exact_invariance`

For an antipodal neuron pair, the exact all-order identity $\mathrm{SiLU}(z) z + \mathrm{SiLU}(-z)(-z) = z \bigl(\mathrm{SiLU}(z) - \mathrm{SiLU}(-z)\bigr) = z^2$ (via `AtlasWhitebox.Editing.PostTrainingSwiGLUDiffDecomposition.siluReal_antipodal_sub`) annihilates every odd order identically—leaving a **purely quadratic** activation (`antipodal_swiglu_pair_pure_quadratic`) whose correlation with any centered symmetric concept is zero, rendering it invisible to linear erasure while leaking nonzero quadratic energy (`linear_erasure_quadratic_swiglu_leakage`). Conversely, projecting inputs through an orthogonal complement projector $P$ satisfying $W_g (I - P) = 0$ and $W_u (I - P) = 0$ (or equivalently annihilating the protected concept subspace directly in both the gate and up-projection kernels before the Hadamard product) enforces **complete nonlinear invariance** (`swiglu_projector_complete_nonlinear_invariance`, `swiglu_alphaedit_safety_firewall_exact_invariance`) across all orders simultaneously. In the live `certify_swiglu_subspace_firewall` audit, both `nullspace_residual_l1_exact = "0"` and `output_residual_l1_exact = "0"` are verified in exact $\mathbb{Q}$, while degenerate $W d = 0$ or nonzero nullspace residuals trigger fail-closed refusal.

---

## 5. Sharp Normalized Readout Relative Fan Flip-Radius Certificates: Equal-Bias vs. General Regimes

In language-model decoding and classification heads, a LayerNorm or RMSNorm layer projects a summed residual-stream fan $x = \sum_{i \in S} w_i$ (where $\{w_i\}_{i \in S}$ are upstream component writes) onto a sphere of radius $\sqrt{D}$ regularized by $\varepsilon_{\text{norm}} > 0$:

$$\mathrm{normVec}_{D,\varepsilon_{\text{norm}}}(x) = \frac{x}{\sqrt{\|x\|_2^2 / D + \varepsilon_{\text{norm}}}}.$$

Let $a_t, a_j \in E$ be the top-1 and runner-up readout vectors with biases $c_t, c_j \in \mathbb{R}$, and define each upstream write's signed contrast $f_i := \langle a_t - a_j, w_i \rangle$ and total pre-normalization fan margin $M := \sum_{i \in S} f_i$. Consider **componentwise relative pre-normalization fan perturbations** $\{\delta_i\}_{i \in S}$ bounded at relative radius $\varepsilon \in \mathbb{R}$ by

$$\forall i \in S, \qquad \bigl|\langle a_t - a_j, \delta_i \rangle\bigr| \le \varepsilon \, |f_i|.$$

**Theorem 5.1 (Equal-Bias Sharp Normalized Readout Relative Fan Flip Radius).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.DecisionContracts.NormalizedReadoutFlipRadius.equal_bias_normalized_readout_sharp_flip_iff_any_radius`
- `AtlasWhitebox.DecisionContracts.ReadoutConvexity.margin_normVec_eq_normalizedReadBall`
- `AlgebraicInference.Foundations.ControlFlipLaw.adversary_flips_of_gt_flipRadius`
- `AlgebraicInference.Foundations.ControlFlipLaw.boundary_adversary_hits_zero`

Under the **strict four-hypothesis regime** (`hD`: $D > 0$, `heps`: $\varepsilon_{\text{norm}} > 0$, `hc`: equal bias $c_t = c_j$, `hM`: positive fan margin $M = \sum_{i \in S} f_i > 0$), the normalized post-perturbation margin $\mathrm{margin}(a, c, t, j, \mathrm{normVec}_{D, \varepsilon_{\text{norm}}}(\sum_{i \in S}(w_i + \delta_i)))$ remains strictly positive for **every** admissible relative fan perturbation $\{\delta_i\}_{i \in S}$ if and only if $\varepsilon$ lies strictly below the **dimensionless relative fan flip radius**:

$$r^\star = \frac{M}{\sum_{i \in S} |f_i|} = \frac{\sum_{i \in S} f_i}{\sum_{i \in S} |f_i|} \in (0, 1].$$

Note carefully that $r^\star$ is a **dimensionless relative pre-normalization fan-perturbation radius** (not an additive Euclidean $\ell_2$ ball radius on $\mathrm{normVec}(x)$). No relative perturbation with $\varepsilon < r^\star$ can flip the decision; every $\varepsilon > r^\star$ admits an explicit adversarial perturbation achieving a strict sign flip (`adversary_flips_of_gt_flipRadius`), and the boundary adversary $\langle a_t - a_j, \delta_i \rangle = -r^\star |f_i|$ hits margin `0` identically (`boundary_adversary_hits_zero`).

### Live Three-Regime Verification and Fail-Closed Refusal Table

Testing `atlas_whitebox.certify_normalized_readout_flip_radius` live in exact `Fraction` arithmetic (where `deltas` denotes the signed fan contrasts $f_i$) demonstrates why binding runtime certificates directly to Lean's exact hypotheses prevents silent false positives:

| Probe Regime | Inputs (`f = deltas`, `D`, `eps`, `c_t - c_j`, `margin`) | `fan_margin_exact` | `sum_abs_delta_exact` | `radius_status` | `flip_radius_exact` | `holds` / `certificate_status` |
| :--- | :--- | ---: | ---: | :--- | ---: | :--- |
| **1. Equal-bias certified pass** | `[7/4, -1/4]`, `4`, `1/100000`, `0`, computed | `3/2` | `2` | `finite_exact` | **`3/4`** | `True` / `exact` |
| **2. Unequal-bias refusal** | `[7/4, -1/4]`, `4`, `1/100000`, `1/4`, computed | `3/2` | `2` | **`unequal_bias`** | `null` | **`False` / `bounded_incomplete`** |
| **3. Forged margin refusal** | `[1, -1]`, `4`, `1/100000`, `0`, supplied `3/2` | `0` | `2` | **`inconsistent_supplied_margin`** | `null` | **`False` / `bounded_incomplete`** |

At Probe 1 ($f = [7/4, -1/4]$), the boundary adversary $\langle a_t - a_j, \delta_i \rangle = -(3/4)|f_i| = [-21/16, -3/16]$ shifts the total fan contrast to $(7/4 - 21/16) + (-1/4 - 3/16) = 7/16 - 7/16 = 0$ identically (and the streaming companion certificate `certify_whitebox_fan_stream_resumable` independently certifies `r* = 3/5` across chunked streams). In Probe 2, the positive fan margin `3/2` and gross mass `2` are identical to Probe 1, yet because $c_t - c_j = \frac{1}{4} \neq 0$, the equal-bias theorem (`hc`) no longer applies—bias breaks radial sign-homogeneity on the normalized sphere! Rather than returning an uncertified `3/4`, the verifier checks `bias_diff_exact == 0` in exact $\mathbb{Q}$ and emits `radius_status = "unequal_bias"` with `flip_radius_exact = null`. In Probe 3, supplying a claimed margin `3/2` that disagrees with the recomputed fan margin `0` is refused identically (`margin_consistent = False`, `radius_status = "inconsistent_supplied_margin"`).

---

## 6. Compositional RDT Pullback Algebra and Closed-Loop Construct–Readback Betti Bridges

### 6.1 Contravariant Pullback Functor, Folding Necessity and `CMD >= W/2` Fiber Collapse

For any decision map $D : Y \to \mathrm{Dec}$ and upstream representation map $F : X \to Y$, define the contravariant pullback $F^*(D) := D \circ F$. A decision cell is $\mathrm{DecisionCell}(D, y) = \{z : D(z) = y\}$, and two labels are boundary-adjacent (`BoundaryAdjacent`) whenever the closures of their cells intersect.

**Theorem 6.1 (Compositional RDT Pullback, Topological Folding Necessity & Compression Dichotomy).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.RDT.CompositionalRDTAlgebra.pullbackDecision_comp`
- `AtlasWhitebox.RDT.CompositionalRDTAlgebra.decisionCell_pullback`
- `AtlasWhitebox.RDT.CompositionalRDTAlgebra.boundaryAdjacent_pullback_imp`
- `AtlasWhitebox.RDT.CompositionalRDTAlgebra.cellJoined_pullback_pushforward`
- `AtlasWhitebox.RDT.CompositionalRDTAlgebra.closed_map_folding_not_bijective`
- `AtlasWhitebox.RDT.CompositionalRDTAlgebra.benign_compression_optimal_cpr_cmd`
- `AtlasWhitebox.RDT.CompositionalRDTAlgebra.benign_vs_destructive_compression_dichotomy`
- `AlgebraicInference.Foundations.DecisionNerveCore.boundaryAdjacent_symm`

Three structural laws govern how upstream layers deform decision geometry:
1. **Exact Contravariant Functoriality:** $(G \circ F)^* D = F^*(G^* D)$ (`pullbackDecision_comp`, verified with `0` pointwise and cell mismatches in `certify_rdt_pullback_comp`), preimage cells satisfy $\mathrm{DecisionCell}(F^* D, y) = F^{-1}(\mathrm{DecisionCell}(D, y))$ (`decisionCell_pullback`), and continuous representation maps push forward both boundary adjacencies (`boundaryAdjacent_pullback_imp`) and intra-cell paths (`cellJoined_pullback_pushforward`).
2. **Topological Folding Necessity:** Pulling back a path-connected downstream decision cell (such as any convex linear-head cell or Pre-Norm cell) into disconnected upstream islands is impossible for any homeomorphism, contractive residual stack, or continuous closed bijective map (`closed_map_folding_not_bijective`, under explicit hypothesis `IsClosedMap F`); a non-injective topological fold (such as a 2-neuron ReLU fold $|x| = \max(0, x) + \max(0, -x)$ splitting $(1, \infty)$ into $(-\infty, -1) \cup (1, \infty)$) is strictly necessary.
3. **Benign Compression vs. Irreversible `CMD >= W/2` Fiber Collapse:** In `benign_vs_destructive_compression_dichotomy`, an upstream state encoder $F$ either defines a sound future congruence—preserving exact causal dynamics and achieving optimal mechanistic interpretability coordinates ($\mathrm{CPR} = W, \mathrm{CMD} = 0$, `benign_compression_optimal_cpr_cmd`)—or else collapses at least one pair of non-future-equivalent states, irreversibly forcing $\mathrm{CPR} \le W/2$ and $\mathrm{CMD} \ge W/2$ across **every** downstream decoder factoring through $F$.

### 6.2 Closed-Loop Construct–Readback Betti Spectrum Isomorphism

When `algebraic-inference` compiles a certified decision datasheet or compressed micro-network—using chamberwise affine/GLU compilation (`AlgebraicInference.Compilers.ChamberwiseAffineAndGLUCompiler.chamberRampPatch_compiles_exact_outside_slab`), Ovchinnikov tropical max–min zero-slab compilation (`AlgebraicInference.Compilers.TropicalMaxMinZeroSlabCompiler.evalReLULatticeTree_eq_exactLattice`), or compressed RMSNorm/GQA micro-net distillation (`AlgebraicInference.Compilers.WholeBlockGQASwiGLUMicroNet.gqa_compressed_rmsnorm_qk_biased_score_exact`, `whole_block_decompiled_micronet_isCertifiedCover`)—how do we guarantee that the compiled network reproduces the exact global topology of the specification rather than merely matching on isolated test points?

**Theorem 6.2 (Closed-Loop Construct–Readback Eckmann–Hodge Betti Isomorphism).**
*Compiled Lean 4 Anchors:*
- `AtlasWhitebox.Foundations.ConstructReadbackBettiBridge.construct_readback_identical_betti_spectrum`
- `AlgebraicInference.Foundations.CertifiedDataFreeSwiGLUPruning.swiglu_atom_l2_ball_bound`
- `AlgebraicInference.Foundations.GaugeOptimality.balanced_min_cost_gauge_invariant`

Let $C$ be a certified finite ball cover (`BallCover`) indexed by $S \subseteq \iota$ with centers $c_i$, radii $r_i$, and labels $y_i$. Whenever a synthesized network $D_{\text{net}}$ agrees with the target specification $D_{\text{spec}}$ on every closed ball $\overline{B}(c_i, r_i)$ ($i \in S$), their restricted Čech nerves

$$\mathcal{N}_S(D) = \mathrm{nerveNonemptySimplices}\!\Bigl(\bigl\{\overline{B}(c_i, r_i) \cap \mathrm{DecisionCell}(D, y_i)\bigr\}_{i \in S}\Bigr)$$

have **identical simplicial Betti numbers at every homological degree $q \in \mathbb{N}$**:

$$\beta_q\bigl(\mathcal{N}_S(D_{\text{net}})\bigr) = \beta_q\bigl(\mathcal{N}_S(D_{\text{spec}})\bigr) \qquad \forall q \in \mathbb{N}.$$

Combined with compiler certified-cover theorems—`AlgebraicInference.Compilers.WholeBlockGQASwiGLUMicroNet.whole_block_decompiled_micronet_isCertifiedCover`, `AlgebraicInference.Compilers.ChamberwiseAffineAndGLUCompiler.chamberRampPatch_compiles_exact_outside_slab`, and `AlgebraicInference.Foundations.CertifiedDataFreeSwiGLUPruning.swiglu_collinear_exact_merge`—this closes the construct-to-readback loop. Note candidly that `construct_readback_identical_betti_spectrum` itself is a clean set-congruence bridge on restricted Čech nerves: its geometric work lies in discharging the ball-cover agreement premise `heq` via the compiler theorems above, after which identical simplicial Betti spectra ($\beta_0, \beta_1, \beta_2, \dots$) follow automatically at every degree $q$.

---

## 7. Counterexamples, Failure Boundaries and Measured Scope Limits

Honest separation between exact standalone algebraic guarantees and empirical dense-network behavior is enforced by four standing boundaries (`WB-B01..WB-B04`) and explicit scope ceilings:

| Boundary / Phenomenon | Exact Certified Regime (Zero-`torch` Standalone) | Observed Failure / Honest Ceiling | Formal / Executable Anchor |
| :--- | :--- | :--- | :--- |
| **Native vs. Surrogate Readout (`WB-B01`)** | Weight-native recomputation (`residual = 0`) | Hook probes / SAEs carry uncertified surrogate error | `fixed_value_aggregate_iff` |
| **Linear Erasure vs. Nonlinear SwiGLU** | Subspace projection annihilating $W_g, W_u$ kernels (`residual = 0`) | Linear LEACE leaks exact quadratic energy $z^2$ on antipodal pairs | `linear_erasure_quadratic_swiglu_leakage` |
| **Linear Merge vs. Slot Graft** | Disjoint slot partition (`ghost = 0`, exact tail drift) | Linear merge on orthogonal adapters creates `-23/16` ghost cross-terms | `orthogonal_readouts_nonlinear_merge_ghost_witness` |
| **Equal-Bias vs. General Fan Flip Radius** | `c_t = c_j`, $M > 0$: sharp relative fan radius $r^\star = M / \sum \lvert f_i \rvert$ | `c_t != c_j` breaks radial sign-homogeneity (`unequal_bias` refusal) | `equal_bias_normalized_readout_sharp_flip_iff_any_radius` |
| **Synthetic Witnesses vs. External Dense Checkpoints** | Exact rational recovery on planted synthetic witnesses (`atlas_whitebox.run_all_certificates()`) | Dense pretrained checkpoints (evaluated separately via optional `[torch]`/`[hf]` extras) show only partial cubic diagonalization and depth-dependent regional enclosure widening | `swigluCubicForm_gauge_invariant`, `whole_block_decompiled_micronet_isCertifiedCover` |
| **Direct Linear KV-Cache Projection** | Updates inside $\ker(W_K) \cap \ker(W_V)$ with no intervening `RMSNorm`/MLP yield `0` projection drift | Intervening `RMSNorm` alters radial norm; unprojected edits cause nonzero KV drift (`dh_raw = [1, 0]` vs. `dh_fw = [1, -1]`) | `unprojected_edit_kv_cache_future_attention_drift_witness` |

**Declaration & Scope Accounting:** All Lean 4 declarations cited in this paper are verified `Primary declarations` (explicit theorems and definitions, never `Compiler auxiliaries` such as `._proof_*` or `._simp_*`), compiled with `0 sorry` and standard axioms `[propext, Classical.choice, Quot.sound]`. Every finite-witness runtime check in `atlas_whitebox` verifies exact instance applicability without extrapolating a single numerical witness to a universal model-wide safety claim.

---

## 8. Reproducibility Protocol and External Prior-Art Positioning

### 8.1 Offline Zero-Torch Reproducibility (Python 3.10+ Compatible)

All Lean 4 proofs and pure-NumPy/exact-rational runtime certificates execute offline without PyTorch, CUDA, or external network access (use `-I -B -O -X utf8` on Python 3.10 and `-I -P -B -O -X utf8` on Python 3.11+):

```bash
# Build Lean 4 packages with zero warnings
lake build VerificationKernel --wfail
lake build ExactNumerics --wfail
lake build AlgebraicInference --wfail
lake build AtlasWhitebox --wfail

# Install Python distributions and run zero-torch exact-rational verification
pip install verification-kernel exact-numerics algebraic-inference atlas-whitebox
# Python 3.10: use -I -B -O -X utf8  |  Python 3.11+: use -I -P -B -O -X utf8
python -I -B -O -X utf8 -c "import atlas_whitebox as wb; r = wb.run_all_certificates(); print({k: (v['holds'], v['certificate_status']) for k, v in r.items()})"
python -I -B -O -X utf8 -m unittest discover -s tests
```

All four repositories are published under `github.com/OperatorPhoenix/{verification-kernel,exact-numerics,algebraic-inference,atlas-whitebox}` (`MITNC-1.1` (`LicenseRef-MITNC-1.1`) for code and Lean 4 formalizations; `MITNC-1.1` for prose and manuscripts; target release `2027-01-01`).

### 8.2 Honest Prior-Art Positioning

Every external reference below is verified against primary bibliographic records (see the self-contained **References** section below and `REFERENCES.md` for complete bibliographic metadata):

- **SwiGLU Gated MLPs — Shazeer (2020),** *GLU Variants Improve Transformer* (`arXiv:2002.05202`, `DOI: 10.48550/arXiv.2002.05202`): Introduced the SwiGLU architecture ubiquitous in modern LLMs. Our contribution formalizes its 1-parameter gauge-invariant cubic form (`swigluCubicForm_gauge_invariant`), exact four-channel post-training diff decomposition (`swiglu_nonlinear_four_channel_diff`), and disjoint zero-ghost slot merging (`prune_and_graft_swiglu_zero_ghost`).
- **Dictionary-Learning Sparse Autoencoders, Causal Tracing, and Interpretability Benchmarks:** Bricken et al. (2023, *Towards Monosemanticity*, Transformer Circuits Thread), Cunningham, Ewart, Riggs, Huben, & Sharkey (2023, *Sparse Autoencoders Find Highly Interpretable Features in Language Models*, ICLR 2024, `arXiv:2309.08600`), Meng, Bau, Andonian, & Belinkov (2022, *Locating and Editing Factual Associations in GPT*, NeurIPS 2022, `arXiv:2202.05262`), and Mueller et al. (2025, *MIB: A Mechanistic Interpretability Benchmark*, `arXiv:2504.13151`) established dictionary-learning activation decomposition, causal-tracing rank-one model edits, and standardized circuit-localization benchmarks, while Anandkumar, Ge, Hsu, Kakade, & Telgarsky (2014, JMLR 15:2773-2832, `arXiv:1210.7559`) formalized Jennrich third-order tensor decompositions and Hoel (2025, `arXiv:2503.13395`) formulated multi-scale causal emergence (`CE 2.0`). Our contribution operates directly on raw parameter matrices without auxiliary learned autoencoders or activation-patching surrogates (`residual -> 0`), exposing exact nonlinear SwiGLU cross-terms, sharp equal-bias flip radii, and structural SAE recovery limits.
- **Linear Concept Erasure — Belrose, Schneider-Joseph, Ravfogel, Cotterell, Raff, & Biderman (2023),** *LEACE: Perfect linear concept erasure in closed form* (NeurIPS 2023, `arXiv:2306.03819`): Established optimal closed-form linear erasure. Our contribution proves why linear erasure leaks exact quadratic energy $z^2$ through antipodal SwiGLU pairs (`linear_erasure_quadratic_swiglu_leakage`) and provides machine-checked nonlinear subspace firewalls (`swiglu_projector_complete_nonlinear_invariance`) plus fail-closed exact rational runtime verifiers.
- **Floating-Point Error Analysis — Higham (2002),** *Accuracy and Stability of Numerical Algorithms* (2nd ed., SIAM, `DOI: 10.1137/1.9780898718027`): Provides the classical foundation for rounding-error bounds. Companion paper `P05` develops the IEEE-754 floating-point cancellation and Galois DBM foundations (`ExactNumerics.IEEE754.FloatCancellationFlipLaw.bf16_vs_fp32_silent_flip`); `atlas-whitebox` pairs those guarantees with exact rational (`Fraction`) premise discharge in runtime interpretability certificates so weight-native audits never mistake floating-point rounding drift for genuine circuit structure.

---

## 9. References

1. Qwen Team (Alibaba) (2024). *Qwen2.5 Technical Report*. arXiv technical report. `arXiv:2412.15115`.
2. Qwen Team (Alibaba) (2025). *Qwen3 Technical Report*. arXiv technical report. `arXiv:2505.09388`.
3. Anima Anandkumar, Rong Ge, Daniel Hsu, Sham M. Kakade, & Matus Telgarsky (2012). *Tensor decompositions for learning latent variable models*. Journal of Machine Learning Research (JMLR), 15, 2773-2832 (arXiv:1210.7559). `arXiv:1210.7559`.
4. Nora Belrose, David Schneider-Joseph, Shauli Ravfogel, Ryan Cotterell, Edward Raff, & Stella Biderman (2023). *LEACE: Perfect linear concept erasure in closed form*. Advances in Neural Information Processing Systems (NeurIPS 2023). `arXiv:2306.03819`.
5. Stella Biderman, Hailey Schoelkopf, Quentin Gregory Anthony, & et al. (2023). *Pythia: A Suite for Analyzing Large Language Models Across Training and Scaling*. ICML 2023, PMLR 202:2397-2430. `arXiv:2304.01373`.
6. Trenton Bricken, Adly Templeton, Joshua Batson, Brian Chen, Adam Jermyn, Tom Conerly, et al. (2023). *Towards Monosemanticity: Decomposing Language Models With Dictionary Learning*. Transformer Circuits Thread. `URL: transformer-circuits.pub/2023/monosemantic-features`.
7. Hoagy Cunningham, Aidan Ewart, Logan Riggs, Robert Huben, & Lee Sharkey (2023). *Sparse Autoencoders Find Highly Interpretable Features in Language Models*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.08600`.
8. Rina Dechter, Itay Meiri, & Judea Pearl (1991). *Temporal constraint networks*. Artificial Intelligence, 49, 61-95. `DOI: 10.1016/0004-3702(91)90006-6`.
9. Gemma Team (Google DeepMind) (2024). *Gemma 2: Improving Open Language Models at a Practical Size*. arXiv technical report. `arXiv:2408.00118`.
10. Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, & et al. (Meta) (2024). *The Llama 3 Herd of Models*. arXiv technical report. `arXiv:2407.21783`.
11. Nicholas J. Higham (2002). *Accuracy and Stability of Numerical Algorithms (2nd ed.)*. Society for Industrial and Applied Mathematics (SIAM). `DOI: 10.1137/1.9780898718027`.
12. Erik Hoel (2025). *Causal Emergence 2.0: Quantifying emergent complexity*. arXiv preprint (DOI: 10.48550/arXiv.2503.13395). `arXiv:2503.13395`.
13. Kevin Meng, David Bau, Alex Andonian, & Yonatan Belinkov (2022). *Locating and Editing Factual Associations in GPT*. Advances in Neural Information Processing Systems (NeurIPS 2022), 35, 17359-17372. `arXiv:2202.05262`.
14. Aaron Mueller, Atticus Geiger, Sarah Wiegreffe, & et al. (2025). *MIB: A Mechanistic Interpretability Benchmark*. arXiv preprint. `arXiv:2504.13151`.
15. Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, & Ilya Sutskever (2019). *Language Models are Unsupervised Multitask Learners*. OpenAI Technical Report.
16. Noam Shazeer (2020). *GLU Variants Improve Transformer*. arXiv preprint. `arXiv:2002.05202; DOI: 10.48550/arXiv.2002.05202`.
