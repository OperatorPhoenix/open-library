# P05A — Fail-Closed Exact Numerical Verification: Operation-Grain Floors, Hardware-Invariant IEEE-754 Reduction Trees, Signed-Rank Galois Abstract Domains, and Cryptographic Model-Digest Checkpoints

> **Owning Packages:** Layer 0 `verification-kernel` (`github.com/OperatorPhoenix/verification-kernel`, Lean 4 root `VerificationKernel.*` / `Grain.*`, PyPI `verification-kernel`, `import verification_kernel`) and Layer 1 `exact-numerics` (`github.com/OperatorPhoenix/exact-numerics`, Lean 4 root `ExactNumerics.*`, PyPI `exact-numerics`, `import exact_numerics`)
> **Companion & Integrated Reports:** Specialized computer-arithmetic and formal-verification manuscript paired with companion economic-networks manuscript `P05B_economic_networks_and_discrete_clearing.md`; both refine and specialize the unified Layer-0/Layer-1 architectural survey retained intact as `P05_exact_numerics_hodge_and_clearing.md`.
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Explanatory prose and this manuscript are licensed under `MITNC-1.1`. All accompanying software packages, C kernels, Python distributions, and Lean 4 formalizations are licensed under `MITNC-1.1` (`LicenseRef-MITNC-1.1`).
> **Provenance:** Research questions, formal verification architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 proofs and zero-`torch` executable certifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, three standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Real-valued soundness proofs routinely break silently when numerical code executes under finite IEEE-754 rounding, reordered GPU/SIMD reduction trees, fused multiply-add (FMA) toggling, logit gauge shifts across floating-point binades, or unbound regression-tree exports. Standard floating-point test harnesses conceal these failures behind heuristic tolerance thresholds, implicit coercion of signed zeros and `NaN` payloads into rationals, or unverified analytical hypotheses. We present a standalone, two-layer formal and executable verification architecture—**`verification-kernel`** (Layer 0: `376` compiled modules, `12,753` primary declarations, `7,877` explicit primary theorems, `5,307` compiler auxiliaries) and **`exact-numerics`** (Layer 1: `17` compiled modules, `482` primary declarations, `338` explicit primary theorems, `224` compiler auxiliaries)—that replaces heuristic numerical checks with fail-closed, machine-checked verification over declared precision grains.

First, we establish an **operation-grain floor algebra** (`Grain.no_certificate_below_floor`, `Grain.floor_le_charge`, `Grain.coarsen_le` proving $\mathrm{floor}_{\text{coarse}} \le \mathrm{floor}_{\text{fine}}$), sound lower envelopes (`VerificationKernel.Mechanics.Recovered.lower_envelope_le_certificate`), sharp normalized read balls (`VerificationKernel.Mechanics.Recovered.NormalizedReadBall.strict_threshold_iff`), and deliberation-tree closure (`VerificationKernel.Mechanics.Recovered.DeliberationTree.all_resolved`) alongside mechanized Higham cancellation bounds (`higham_lemma_3_1`, `higham_prod_bound`, `roundedEval_higham_bound`). Second, we prove **singularity-free leaf-depth reduction-tree bounds** (`ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.abs_evalDelta_sub_exactSum_le`, valid for all $u \ge 0$ without the $d u < 1$ denominator singularity), constructive **zero-relaxation-gap recursive interval attainment** (`exists_validDelta_eq_treeLo`, `exists_validDelta_eq_treeHi`), necessary-and-sufficient **hardware invariance across explicit finite schedule families $\mathcal{F}$** (`all_trees_hardware_invariant_iff`), and native `binary32` FMA-toggle and parenthesization nerve-fracture witnesses (`native_binary32_fma_toggle_nerve_fracture`, `native_binary32_parenthesization_nerve_fracture`). Third, we characterize **gauge-breaking `bfloat16` decision instability**—proving exact margin collapse at $c = -100$ (`bfloat16_minus_100_margin_collapse_witness`) and strict zero-shift argmax reversal (`zero_shift_gauge_strict_argmax_reversal_witness`)—paired with an executable **raw-word IEEE-754 `bfloat16` certifier** (`exact_numerics.bf16_bits`, `certify_bf16_conversion_exact`) that inspects raw `uint64` bit patterns *before* rational coercion, preserves `-0.0` (`0x8000`) and subnormals verbatim, and cleanly separates six distinct equivalence semantics (`mathematical_rational_equal`, `ieee754_numerical_equal`, `ieee754_word_equal`, `signed_zero_preserved`, `nan_semantic_equivalent` vs. `nan_payload_preserved`, and `direct_rne_vs_double_rounding_equal`). Fourth, we formalize **signed-rank `binary32` Galois Difference Bound Matrix (DBM) and Octagon abstract domains** with exact round-to-nearest-even (RNE) parity-flip transfer (`b32_galoisConnection`, `rneParityFlipTransfer`) and complete finite-horizon box dichotomies (`box_dichotomy_complete`, `galois_nary_box_dichotomy_complete`), separating IEEE-754 integer-tick summation verification (`certify_rounded_tree_with_vk`, preserving `None` when $d u \ge 1$) from LightGBM-free JSON regression **model-digest tree checkpoints** (`certify_tree_ensemble_box`, SHA-256 `packet_digest`).

---

## 1. Introduction and Research Question

### 1.1 The Problem: Silent Breakdown Between Real Analysis and Hardware Arithmetic

High-assurance numerical libraries, quantized machine-learning classifiers, and static program analyzers share a structural fault line: analytical guarantees are proved over $\mathbb{R}$, while production execution occurs over discrete bit strings in IEEE-754 `binary32`, `binary64`, or `bfloat16` evaluated along hardware-specific parallel schedules. Five concrete failure modes recur across real deployments:

1. **Schedule-Dependent Sign Flips:** Floating-point addition fails associativity. Reordering a parallel reduction tree across GPU warps, SIMD lanes, or distributed all-reduce rings—or toggling a single hardware fused multiply-add (FMA) instruction—can flip the sign of a decision margin without raising any exception.
2. **Binade Gauge-Shift Collapse and Argmax Reversal:** Over $\mathbb{R}^d$, translating a logit vector $z \mapsto z + c \mathbf{1}$ leaves $\mathrm{argmax}(z)$ and $\mathrm{softmax}(z)$ identically invariant. In IEEE-754 `bfloat16`, shifting logits into a coarser exponent binade where $\mathrm{ulp}(c)$ exceeds the exact margin annihilates the margin to exact zero—or, under exact zero-sum gauge perturbations, strictly reverses the winning class.
3. **Coercive Bit-Semantics Erasure:** Verification scripts that immediately convert floating-point inputs into exact rationals (`Fraction(x)`) silently erase IEEE-754 signed zeros (`-0.0` $\mapsto$ `+0.0`, destroying `0x8000`), conflate quiet and signaling `NaN` payloads, and blur the distinction between mathematical equality in $\mathbb{Q}$, IEEE-754 numerical equality (`NaN != NaN`), bit-word equality (`uint16`), and single- vs. double-rounding (`float64 -> bfloat16` vs. `float64 -> float32 -> bfloat16`).
4. **Unsound Abstract-Domain Transfers and Fabricated Bounds:** Relational abstract domains (DBMs and octagons) that apply real-valued rounding transfers without accounting for round-to-nearest-even (RNE) midpoint parity flips lose soundness on boundary words; runtime certifiers that substitute default numbers (`0` or `1`) when an analytical hypothesis such as $d \cdot u < 1$ fails emit false certificates.
5. **Unbound Ensemble Checkpoints:** Certifying interval bounds on a regression tree ensemble without cryptographically binding the parsed model parameters to a canonical SHA-256 digest leaves no verifiable link between the certified leaf bounds and deployed inference weights.

### 1.2 Research Question and Relationship to `P05` / `P05B`

This paper answers a focused question in computer arithmetic and formal verification:

> **Research Question:** *How can we construct an acyclic, zero-`torch` formal-and-executable stack—verified in Lean 4 and sealed by canonical SHA-256 runtime receipts—that certifies exact operation-grain floors, zero-relaxation-gap reduction-tree hardware invariance, raw-word IEEE-754 `bfloat16` conversion semantics, RNE-exact `binary32` Galois DBM/Octagon domains, and model-bound decision-tree enclosures while failing closed whenever any mathematical hypothesis or digest check fails?*

**Relationship to Integrated Report `P05` and Companion Manuscript `P05B`:** In the library's public documentation, `P05_exact_numerics_hodge_and_clearing.md` remains intact as a unified Layer-0/Layer-1 architectural survey connecting numerical verification and economic networks via their shared order-theoretic spine (`galois_nary_box_dichotomy_complete`). For external peer review and domain-specialist readership (CAV, ARITH, JAR, FMCAD), the present manuscript **`P05A`** provides a self-contained, deeply detailed treatment of Layer-0 **`verification-kernel`** and Layer-1 **`exact-numerics`** (incorporating raw-word IEEE-754 signed-zero, subnormal, and `qNaN`/`sNaN` conversion certification), while companion manuscript **`P05B_economic_networks_and_discrete_clearing.md`** provides the self-contained economic-networks treatment of discrete-cent clearing lattices, exact rational Hodge decomposition, and cooperative obstructions.

### 1.3 Summary of Original Contributions

- **Layer-0 Operation-Grain Floor & Evidence-Admission Kernel (`verification-kernel`):** Machine-checked operation-partition coarsening inequality (`Grain.coarsen_le`: $\mathrm{floor}_{\text{coarse}} \le \mathrm{floor}_{\text{fine}}$), lower-envelope and normalized read-ball soundness (`lower_envelope_le_certificate`, `NormalizedReadBall.strict_threshold_iff`), deliberation-tree closure (`DeliberationTree.all_resolved`), exact separation of Higham's three Lemma 3.1 bounds (`higham_lemma_3_1`, `higham_prod_bound`, `roundedEval_higham_bound`), and immutable fail-closed `Verdict` receipts.
- **Singularity-Free Zero-Gap Reduction-Tree Hardware Invariance (`exact-numerics`):** Exact per-leaf depth envelope $\sum_i ((1+u)^{d_T(i)} - 1)|x_i|$ valid for all $u \ge 0$ (`abs_evalDelta_sub_exactSum_le`), constructive zero-relaxation-gap interval attainment (`exists_validDelta_eq_treeLo`/`Hi`), necessary-and-sufficient finite-schedule invariance (`all_trees_hardware_invariant_iff`), and native `binary32` FMA/parenthesization nerve-fracture proofs.
- **Gauge-Breaking `bfloat16` Instability & Raw-Word Six-Semantic Conversion Certifier:** Machine-checked margin-collapse (`bfloat16_minus_100_margin_collapse_witness`) and strict argmax-reversal (`zero_shift_gauge_strict_argmax_reversal_witness`) witnesses paired with raw `uint64`-inspecting `bfloat16` certification (`RawIEEE754Word`, `compare_bf16_conversion_semantics`, `certify_bf16_conversion_exact`, `_verify_bf16_word_soundness`) preserving `-0.0` (`0x8000`) and cleanly disaggregating rational, IEEE-754 numerical, bit-word, signed-zero, `NaN` semantic vs. payload, and direct-vs-double-rounding equivalences.
- **Signed-Rank `binary32` Galois DBMs/Octagons & Model-Bound Tree Checkpoints:** Complete order-theoretic Galois adjunction (`b32_galoisConnection`), RNE midpoint parity-flip transfer (`rneParityFlipTransfer`), finite-horizon box dichotomy (`box_dichotomy_complete`), and strict API separation between integer-tick summation verification (`certify_rounded_tree_with_vk`) and SHA-256 model-bound JSON regression tree ensembles (`certify_tree_ensemble_box`, `native_tree_atlas`).

---

## 2. Layer-0 Operation-Grain Floors, Read Balls, and Fail-Closed Verdicts (`verification-kernel`)

### 2.1 Operation-Partition Grain Floors and the Coarsening Inequality

Formal exactness always specifies a **grain**: a partition of additive rounding operations $i \in S$ across an admissible input domain $T$, a fixed IEEE-754 format, or a finite query horizon. Closing verification at one grain never discharges a distinct grain, and no sound certificate may claim an error tighter than the floor induced by the declared operation partition.

In `VerificationKernel/Foundations/BOX_RepairGrain.lean`, let $S$ be a finite index set of additive rounding operations, $T$ a nonempty set of inputs, and $a : X \times \iota \to \mathbb{Q}$ the per-operation error functional. Given a grouping map $p : \iota \to \kappa$ partitioning operations into coarse blocks $k \in p(S)$, define:
$$\mathrm{floor}_{\text{fine}}(S, T) := \sum_{i \in S} \sup_{x \in T} a(x, i), \qquad \mathrm{floor}_{p}(S, T) := \sum_{k \in p(S)} \sup_{x \in T} \sum_{\substack{i \in S \\ p(i) = k}} a(x, i).$$

**Theorem 2.1 (Operation-Grain Floor Monotonicity — `Grain.no_certificate_below_floor`, `Grain.floor_le_charge`, `Grain.coarsen_le`).** *On any finite additive operation set $S$ and nonempty input domain $T$:*
1. *Every sound certificate issued at grain $p$ obeys $\mathrm{floor}_p(S, T) \le \mathrm{cert}$ (`Grain.no_certificate_below_floor`).*
2. *Every verified verification charge upper-bounds the grain floor: $\mathrm{floor}_p(S, T) \le \mathrm{charge}$ (`Grain.floor_le_charge`).*
3. *Coarsening the operation partition via $p : \iota \to \kappa$ weakly **lowers** the grain floor toward the joint supremum $\sup_{x \in T} \sum_{i \in S} a(x, i)$ (`Grain.coarsen_le`):*
   $$\mathrm{floor}_{p}(S, T) \;\le\; \mathrm{floor}_{\text{fine}}(S, T).$$

**Hand-Checkable Derivation and Planted Witness.** Fix any coarse block $k \in p(S)$. For every input $x \in T$ and every operation $i \in S$ with $p(i) = k$, $a(x, i) \le \sup_{y \in T} a(y, i)$. Summing over $i \in p^{-1}(k) \cap S$ yields $\sum_{p(i)=k} a(x, i) \le \sum_{p(i)=k} \sup_{y \in T} a(y, i)$ for all $x \in T$. Taking the supremum over $x \in T$ preserves the inequality, and summing over disjoint fibers $k \in p(S)$ yields $\mathrm{floor}_p(S, T) \le \mathrm{floor}_{\text{fine}}(S, T)$. Intuitively, grouping operations allows opposing rounding errors within a shared block to cancel *before* taking the worst-case supremum over inputs.

In `BOX_RepairGrain.lean`'s planted two-point witness over $T = \{0, 1\}$ and $S = \{0, 1\}$ with $a(0, 0) = 1/4,\; a(1, 0) = -1/4,\; a(0, 1) = -1/4,\; a(1, 1) = 1/4$:
- Fine per-operation partition ($p = \mathrm{id}$): $\sup_x a(x, 0) + \sup_x a(x, 1) = \frac{1}{4} + \frac{1}{4} = \frac{1}{2}$.
- Joint coarse partition ($p(0) = p(1) = 0$): for both $x \in \{0, 1\}$, $a(x, 0) + a(x, 1) = 0$, so $\mathrm{floor}_{\text{coarse}} = 0 < \frac{1}{2} = \mathrm{floor}_{\text{fine}}$ strictly.

### 2.2 Lower Envelopes, Normalized Read Balls, and Deliberation-Tree Closure

To lift abstract grain floors to concrete numerical decision boundaries, `VerificationKernel.Mechanics.Recovered` proves three structural soundness guarantees:
- **Lower-Envelope Soundness (`VerificationKernel.Mechanics.Recovered.lower_envelope_le_certificate`):** Any certified lower envelope lies pointwise at or below the certified target functional across its chart, ensuring compositional safety margins never overestimate true clearance.
- **Sharp Normalized Read Balls (`VerificationKernel.Mechanics.Recovered.NormalizedReadBall.sub_chart`, `VerificationKernel.Mechanics.Recovered.NormalizedReadBall.strict_threshold_iff`):** Certified normalized read balls restrict soundly to any sub-chart (`sub_chart`), and strict margin preservation across the entire ball holds **if and only if** the normalized read margin clears the exact decision threshold (`strict_threshold_iff`).
- **Deliberation-Tree Closure (`VerificationKernel.Mechanics.Recovered.DeliberationTree.all_resolved`, `VerificationKernel.Mechanics.Recovered.DeliberationTree.actual_stopping`):** Recursive case-splitting verification trees terminate soundly only when every leaf branch is explicitly discharged or marked incomplete—forbidding silent truncation of unexamined branches.

### 2.3 Exact Separation of Higham's Three Layer-0 Cancellation Bounds

In `VerificationKernel.Foundations.Numerics.FloatCancellationFlipLaw`, Higham's classical Lemma 3.1 forward-error bounds (Higham 2002) are mechanized cleanly as three distinct theorems so downstream callers never conflate scalar binomial bounds, chained multiplicative perturbations, and depth-bounded summation trees. For $n \in \mathbb{N}$ and unit roundoff $u \ge 0$ satisfying $n u < 1$, let $\gamma_n := \frac{n u}{1 - n u}$:

1. **Scalar Binomial Bound (`VerificationKernel.Foundations.Numerics.FloatCancellationFlipLaw.higham_lemma_3_1`):** $(1 + u)^n - 1 \le \gamma_n$.
2. **Chained Signed-Perturbation Bound (`VerificationKernel.Foundations.Numerics.FloatCancellationFlipLaw.higham_prod_bound`):** For any sequence $|\delta_1|, \dots, |\delta_n| \le u$,
   $$\left|\prod_{k=1}^n (1 + \delta_k) - 1\right| \le \gamma_n.$$
3. **Depth-Bounded Summation-Tree Bound (`VerificationKernel.Foundations.Numerics.FloatCancellationFlipLaw.roundedEval_higham_bound`):** For any binary summation tree $t$ satisfying $t.\text{depth} \cdot u < 1$, every rounded evaluation $v$ satisfies $|v - t.\text{exactSum}| \le \gamma_{t.\text{depth}} \cdot t.\text{absSum}$.

When $t.\text{depth} \cdot u \ge 1$, the rational denominator $1 - t.\text{depth} \cdot u$ vanishes or turns negative and $\gamma_{t.\text{depth}}$ becomes undefined. As shown in §3.1 and §6.1, Layer 1 solves this in two complementary ways: (i) proving a strictly sharper, singularity-free Lean bound for all $u \ge 0$, and (ii) forcing the Higham-based Python certifier (`certify_rounded_tree_with_vk`) to preserve `analytical_error_bound_ticks = None` and fail closed as `bounded_incomplete` whenever $d \cdot u \ge 1$.

### 2.4 Immutable `Verdict` Architecture and Fail-Closed Integrity Checking

Every Layer-1 certificate in `exact-numerics` wraps an immutable `verification_kernel.certificates.core.Verdict` sealed by two nested canonical SHA-256 digests (`decision_projection_sha256` and `en_receipt_sha256`, schema `exact-numerics-receipt/v1`):
- **Non-Vacuity Guard (`_is_vacuous_count_only_claims`):** Rejects any verdict whose predicates test only trivial sample counts (`count >= 1`, `size >= 1`).
- **Strict Type & Non-Finite Rejection:** Rejects Python `bool` / `numpy.bool_` disguised as integers, nested containers inside 1D vectors, non-finite inputs unless `allow_specials=True`, and any mismatch between emitted `measured_abs_error_ticks` and `|exact_ticks - rounded_ticks|`.
- **Unmodified Evidence Fidelity:** When an analytical bound is unavailable (`analytical_bound_available == 0`), `_verify_bound_soundness` explicitly forbids emitting any numeric `analytical_error_bound_ticks` or claiming `holds = True` or `certificate_status = "exact"`.
- **Explicit Layer-0 vs. Layer-1 Semantic `C14` v3 Scope:** `exact_numerics.certificates._seal_receipt` embeds and verifies `semantic_c14_v3` via `verify_semantic_c14_v3_envelope`, operating on the two operational receipt states `("exact", "bounded_incomplete")` and binding a single coarse `premise_discharge` key (`"exact_arithmetic_and_exhaustive_scope"`). Per-binder Lean hypothesis tracking in Layer 1 is tracked alongside Layer-0's four-state applicability contract (`verification_kernel.certificates.semantic_applicability`).

---

## 3. Hardware-Invariant IEEE-754 Reduction Trees Across Finite Schedule Families (`exact-numerics`)

### 3.1 Singularity-Free Leaf-Depth Envelope and Zero-Relaxation-Gap Interval Attainment

Let $T : \mathrm{SumTree}\,\mathbb{R}$ be a binary summation tree whose leaves hold real numbers $x_i$ at depth $d_T(i) \in \mathbb{N}$ (the number of internal addition nodes above leaf $i$). Under per-node relative rounding perturbations $\delta$ satisfying $|\delta_k| \le u$ ($u \ge 0$), let $\mathrm{eval}_\Delta(T, \delta)$ denote the rounded tree value, $T.\text{exactSum} = \sum_i x_i$, $T.\text{absSum} = \sum_i |x_i|$, and $\mathrm{weightedAbsSum}(u, T) := \sum_i (1 + u)^{d_T(i)} |x_i|$.

Define recursive lower and upper interval bounds $(\mathrm{treeLo}(u, T),\, \mathrm{treeHi}(u, T))$ inductively:
- At a leaf $x$: $\mathrm{treeLo}(u, \text{leaf } x) = \mathrm{treeHi}(u, \text{leaf } x) = x$.
- At an internal node $T = \text{node}(L, R)$: letting $s_{\min} := \mathrm{treeLo}(u, L) + \mathrm{treeLo}(u, R)$ and $s_{\max} := \mathrm{treeHi}(u, L) + \mathrm{treeHi}(u, R)$,
  $$\mathrm{treeLo}(u, T) := s_{\min} - u\,|s_{\min}|, \qquad \mathrm{treeHi}(u, T) := s_{\max} + u\,|s_{\max}|.$$

**Theorem 3.1 (Singularity-Free Envelope, Zero Relaxation Gap, and Schedule Invariance — `ExactNumerics.IEEE754.ReductionTreeHardwareInvariance`).** *For every binary summation tree $T : \mathrm{SumTree}\,\mathbb{R}$ and every $u \ge 0$ (with no $d_T(i) u < 1$ restriction):*
1. **Singularity-Free Leaf-Depth Bound (`ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.abs_evalDelta_sub_exactSum_le`, `ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.abs_evalDelta_le_weightedAbsSum`):** *For every admissible perturbation $\delta$ ($|\delta_k| \le u$),*
   $$\left|\mathrm{eval}_\Delta(T, \delta) - T.\text{exactSum}\right| \;\le\; \mathrm{weightedAbsSum}(u, T) - T.\text{absSum} \;=\; \sum_{i} \bigl((1 + u)^{d_T(i)} - 1\bigr)\,|x_i|.$$
2. **Soundness and Zero-Relaxation-Gap Constructive Attainment (`ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.evalDelta_mem_treeInterval`, `ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.exists_validDelta_eq_treeLo`, `ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.exists_validDelta_eq_treeHi`):** *For every admissible $\delta$, $\mathrm{eval}_\Delta(T, \delta) \in [\mathrm{treeLo}(u, T),\, \mathrm{treeHi}(u, T)]$. Conversely, there exist explicit admissible perturbation assignments $\delta_{\min}, \delta_{\max}$ achieving exact endpoint equality:*
   $$\mathrm{eval}_\Delta(T, \delta_{\min}) = \mathrm{treeLo}(u, T), \qquad \mathrm{eval}_\Delta(T, \delta_{\max}) = \mathrm{treeHi}(u, T).$$
3. **Necessary and Sufficient Schedule-Family Hardware Invariance (`ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.all_delta_pos_iff_treeLo_pos`, `ExactNumerics.IEEE754.ReductionTreeHardwareInvariance.all_trees_hardware_invariant_iff`):** *For any explicit finite schedule list $\mathcal{F} : \mathrm{List}(\mathrm{SumTree}\,\mathbb{R})$,*
   $$\bigl(\forall T \in \mathcal{F},\; \forall \delta \text{ admissible},\; \mathrm{eval}_\Delta(T, \delta) > 0\bigr) \;\Longleftrightarrow\; \bigl(\forall T \in \mathcal{F},\; \mathrm{treeLo}(u, T) > 0\bigr).$$

**Proof Sketch of Zero Relaxation Gap.** Proceed by structural induction on $T = \text{node}(L, R)$. By the inductive hypothesis, there exist admissible perturbations $\delta_L^-, \delta_R^-$ attaining $\mathrm{treeLo}(u, L)$ and $\mathrm{treeLo}(u, R)$ independently on disjoint subtrees. At the root node, $s_{\min} = \mathrm{eval}_\Delta(L, \delta_L^-) + \mathrm{eval}_\Delta(R, \delta_R^-)$. Setting the root perturbation to $\delta_{\text{root}} := -u$ if $s_{\min} \ge 0$ and $\delta_{\text{root}} := +u$ if $s_{\min} < 0$ satisfies $|\delta_{\text{root}}| = u \le u$ and evaluates identically to $s_{\min}(1 + \delta_{\text{root}}) = s_{\min} - u|s_{\min}| = \mathrm{treeLo}(u, T)$. Because subtrees carry independent perturbation slots, no dependency-induced interval over-approximation occurs—yielding exact equivalence in `all_trees_hardware_invariant_iff`.

### 3.2 Native `binary32` FMA-Toggle and Parenthesization Fracture Witnesses

Theorem 3.1's `iff` characterization is sharp: once an exact margin falls inside the rounding envelope, concrete hardware schedule changes break the decision boundary in native IEEE-754 `binary32` arithmetic. `ExactNumerics.ChartStability.IdealVsNativeBinary32` mechanizes two explicit fracture theorems:
- **FMA-Toggle Fracture (`ExactNumerics.ChartStability.IdealVsNativeBinary32.native_binary32_fma_toggle_nerve_fracture`):** Evaluating a fused multiply-add $\mathrm{fma}(a, b, c)$ (single rounding) versus unfused $\mathrm{fl}(\mathrm{fl}(a \cdot b) + c)$ (two roundings) places the exact same rational inputs on opposite sides of a decision boundary, fracturing the induced decision nerve.
- **Parenthesization Fracture (`ExactNumerics.ChartStability.IdealVsNativeBinary32.native_binary32_parenthesization_nerve_fracture`):** Re-parenthesizing an identical finite sum from left-associative to balanced binary tree flips the native `binary32` sign despite identical real-number sum.

---

## 4. Gauge-Breaking `bfloat16` Instability and Raw-Word Six-Semantic Conversion Certification

### 4.1 Logit Gauge Collapse at $c = -100$ and Zero-Shift Argmax Reversal

Over $\mathbb{R}^d$, shifting logits by a constant $z \mapsto z + c\mathbf{1}$ or adding a zero-sum cancellation pair $(+M, -M)$ preserves exact class margins (`ExactNumerics.ChartStability.GaugeBreakingDecisionStability.gauge_shift_preserves_margins`, `centered_gauge_preserves_strict_margin`). In `bfloat16` (1 sign bit, 8 exponent bits, 7 stored significand bits, $\mathrm{ulp}_{\text{bf16}}(2^e) = 2^{e - 7}$), both invariances break:

1. **Silent Format Divergence (`ExactNumerics.IEEE754.FloatCancellationFlipLaw.bf16_vs_fp32_silent_flip`, `ExactNumerics.IEEE754.FloatCancellationFlipLaw.cancellation_injection_silent_rounding_flip`):** Injecting a mathematically zero-sum pair $(+M, -M)$ preserves exact real margins while forcing `bfloat16` and `binary32` evaluations to disagree on the sign/winner.
2. **Gauge-Shift Margin Collapse (`ExactNumerics.ChartStability.GaugeBreakingDecisionStability.gauge_shift_collapses_margin_at_ulp_gt_m`, `ExactNumerics.ChartStability.GaugeBreakingDecisionStability.bfloat16_minus_100_margin_collapse_witness`):** Shifting logits into a binade where $\mathrm{ulp}(c) > m$ annihilates positive margins. Specifically, at $c = -100.0$, since $100 = 64 + 32 + 4 = 1.1001000_2 \times 2^6$, the `bfloat16` representation of $-100.0$ is `1_10000101_1001000` $= \mathtt{0xC2C8}$ (`49864`, even significand LSB `0`), flanked by $-99.5$ (`0xC2C7`) and $-100.5$ (`0xC2C9`), so $\mathrm{ulp}_{\text{bf16}}(-100) = 0.5$ and the half-ULP tie radius is $0.25$.
   - On Lean's compiled witness $(z_1, z_2) = (3/20, -3/20)$ (exact margin $m = 0.30 < 0.5$): shifting by $c = -100$ produces $(-99.85, -100.15)$, both within $0.15 < 0.25$ of $-100.0$, collapsing both words identically to `0xC2C8` (`49864`, observed margin `0.0`).
   - On the dyadic witness $(1/8, 0)$ (exact margin $0.125$): at $c = 0.0$ the words are `0x3E00` (`15872`) and `0x0000` (`0`); at $c = -100.0$ both collapse identically to `0xC2C8` (`49864`).
3. **Strict Argmax Reversal Under Zero-Sum Gauge Shift (`ExactNumerics.ChartStability.GaugeBreakingDecisionStability.zero_shift_gauge_strict_argmax_reversal_witness`):** Worse than tying, a zero-sum shift can **strictly invert** the winning class. Take hidden state $h = (1, 1, 1, 1)$, class weights $w_1 = (0, 3, 3, 0)$ and $w_2 = (0, 0, 5, 0)$, and zero-sum gauge vector $\mu = (1024, 0, 0, -1024)$ ($\sum_i \mu_i = 0$):
   - Over $\mathbb{R}$: $\langle h, w_1 + \mu \rangle = 0 + 3 + 3 + 0 = 6 > 5 = \langle h, w_2 + \mu \rangle$ (class 1 wins strictly by $+1$).
   - Under sequential left-to-right `bfloat16` accumulation ($\mathrm{ulp}_{\text{bf16}}(1024) = 2^{10 - 7} = 8$, half-ULP $= 4$): for class 1, $1024 \oplus 3 = 1024$ (since $3 < 4$), $(1024 \oplus 3) \oplus 3 = 1024$, and $1024 \oplus (-1024) = 0$; for class 2, $1024 \oplus 0 = 1024$, $1024 \oplus 5 = 1032$ (since $5 > 4$, rounding up by one ULP $= 8$!), and $1032 \oplus (-1024) = 8$. Thus exact **`6 > 5`** strictly reverses to **`0 < 8`** in `bfloat16`!

### 4.2 Raw-Word IEEE-754 Bit Inspection and Six-Semantic Conversion Certification

A recurring vulnerability in Python numerical certifiers is converting `float` inputs through `Fraction(x)` before inspecting bit patterns: because `Fraction(-0.0) == Fraction(0, 1)`, naive rational validation silently erases the sign bit of `-0.0` (`0x8000` $\mapsto$ `0x0000`) and crashes or silently coerces `qNaN`/`sNaN` payloads.

`exact-numerics` resolves this cleanly in `exact_numerics.bf16_bits` and `exact_numerics.certificates.certify_bf16_conversion_exact` by inspecting **raw 64-bit IEEE-754 `binary64` words (`u64`) before any rational conversion** (supporting `float`, `np.floating`, `Fraction`, negative-zero strings `"-0.0"`, `raw_u64=True`, and explicit `RawIEEE754Word(u64)` containers that preserve signaling NaN `sNaN` bit patterns independently of host FPU quietening):

- **Direct Single-Rounding RNE (`bf16_u16_from_f64_u64_exact_rne`):** Computes exact `binary64 -> bfloat16` round-to-nearest-even directly from the exact rational magnitude and sign bit of `u64`, preserving `-0.0 -> 0x8000`, `+0.0 -> 0x0000`, subnormal quantum $2^{-133}$ (`0x0001`, `0x8001`), normal/subnormal boundary $2^{-126}$ (`0x0080`), overflow to `+-inf` (`0x7F80`/`0xFF80`), and portable canonical quiet NaN (`0x7FC0`/`0xFFC0`).
- **Double-Rounded Path (`bf16_u16_from_f64_u64_double_rounded`):** Mirrors `float64 -> float32 -> bfloat16` while preserving `-0.0` (`0x8000`) and setting the quiet bit `0x0040` on `NaN`s.
- **Explicit Six-Semantic Separation (`compare_bf16_conversion_semantics`):** Every conversion receipt disaggregates six distinct notions of equivalence in its canonical `summary` and cross-checks them fail-closed inside `_verify_bf16_word_soundness`:
  1. `mathematical_rational_equal`: exact equality in $\mathbb{Q}$ (`-0.0 == +0.0`; `None` if any `+-inf` or `NaN` is present);
  2. `ieee754_numerical_equal`: IEEE-754 `==` on decoded `bf16` values (`-0.0 == +0.0`, `NaN != NaN` $\implies$ `False` whenever any `NaN` is present);
  3. `ieee754_word_equal`: bit-for-bit `uint16` word equality (`0x8000 != 0x0000`);
  4. `signed_zero_preserved`: every `+0.0` maps to `0x0000` and every `-0.0` maps to `0x8000` across *both* direct and double-rounded paths;
  5. `nan_semantic_equivalent` vs. `nan_payload_preserved`: distinguishes portable quiet-NaN semantic equivalence (`True` for `qNaN`/`sNaN` $\to$ `0x7FC0`) from strict sign-and-payload preservation (`False` whenever an `sNaN` is quietened or lower payload bits are truncated);
  6. `direct_rne_vs_double_rounding_equal`: word-equal on every non-NaN value and semantically equivalent on every `NaN` value.
- **Three Substantive Propositions:** `certify_bf16_conversion_exact` accepts `proposition` $\in$ `{zero_double_rounding_disagreement, double_rounding_disagreement_witness, signed_zero_and_word_fidelity}`, certifying `signed_zero_preserved == 1` across all three and rejecting any tampered `exact_u16`/`double_rounded_u16` word in `verify_en_receipt_integrity`.

---

## 5. Signed-Rank `binary32` Galois DBMs, Octagons, and Complete Box Dichotomy

Static analysis over floating-point variables cannot borrow real-arithmetic transfer functions safely because midpoint ties round to even significands rather than toward zero or infinity. `exact-numerics` establishes an exact order-isomorphism between all finite IEEE-754 `binary32` bit words and a symmetric integer rank lattice $\mathcal{R}_{32} \subset \mathbb{Z}$ bounded by `maxFiniteRank` (`ExactNumerics.DBM.Binary32MonotoneAbstractDomain.abs_signedRank_le_maxFiniteRank`), lifting floating-point relational verification into integer-exact lattice theory:

1. **Monotone `binary32` Galois Connection (`ExactNumerics.DBM.Binary32MonotoneAbstractDomain.b32_galoisConnection`):** The floor-rank abstraction $\alpha$ and concretization $\gamma$ form an exact Galois connection $\alpha(S) \le r \iff S \subseteq \gamma(r)$ across finite `binary32` words (`ExactNumerics.DBM.Binary32MonotoneAbstractDomain.b32FloorRank_spec`, `ExactNumerics.DBM.Binary32MonotoneAbstractDomain.b32Val_strictMono`).
2. **Symmetric Octagon Galois Domain (`ExactNumerics.DBM.Binary32OctagonGalois.SymmetricRankGrid.galois_floor`, `ExactNumerics.DBM.Binary32OctagonGalois.SymmetricRankGrid.ceilRank_le_iff`):** Extends unary and difference constraints $x_i - x_j \le c$ to full octagonal constraints $\pm x_i \pm x_j \le c$ while preserving exact Galois floor/ceiling duality.
3. **Exact RNE Midpoint Parity-Flip Transfer (`ExactNumerics.DBM.Binary32CompleteMonotoneSynthesis.rneParityFlipTransfer`, `ExactNumerics.DBM.Binary32CompleteMonotoneSynthesis.b32FloorRank_project_eq_signedRank_nearestWord`):** Proves that rounding transfers across exact midpoints between adjacent `binary32` words agree bit-for-bit with signed-rank nearest-even projection (`nearestWord`), preserving both soundness and tightness at parity boundaries.
4. **Complete Finite-Horizon Box Dichotomy (`ExactNumerics.DBM.BoxDichotomy.box_dichotomy_complete`, `ExactNumerics.DBM.BoxDichotomy.feasible_iff_iterate_ge_lo`, `ExactNumerics.DBM.BoxDichotomy.infeasible_iff_exists_replay_below_lo`, `ExactNumerics.DBM.NaryGaloisLattice.galois_nary_box_dichotomy_complete`):** For any monotone operator on a finite rank box $[\ell, u]$, synchronous descending Kleene iteration from $u$ terminates within the box horizon at one of two exhaustive, decidable outcomes with zero undecidable gap:
   - **Feasible:** iteration stabilizes at the greatest feasible fixed point $r^* \ge \ell$; or
   - **Infeasible:** a finite counterexample replay drops strictly below $\ell$ at an explicit step index and coordinate.
   *(This exact order-theoretic dichotomy theorem is the shared spine reused in companion manuscript `P05B` for discrete-cent financial clearing lattices.)*

In executable `exact_numerics.certificates.certify_ed10_dbm_cycle`, verifying the `ED10` DBM/octagon negative cycle crosses the lower wall (`-16`) in exactly **`33` steps** (`certificate_status = "exact"`, `holds = True`), while passing `max_steps=5` halts fail-closed as `certificate_status = "bounded_incomplete"`, `holds = False`, with explicit reason `["max_steps=5 reached before crossing -16"]`.

---

## 6. Summation-Tree Certifiers vs. Cryptographic Model-Digest Decision-Tree Checkpoints

A critical architectural discipline in `exact-numerics` is keeping **IEEE-754 summation reduction trees** strictly distinct from **machine-learning regression decision-tree ensembles**, together with transparent packaging of optional native C cross-check kernels:

### 6.1 Integer-Tick Summation Trees (`certify_rounded_tree_with_vk`)
`certify_rounded_tree_with_vk(tree, *, mantissa_bits=23, binary32=True)` evaluates nested binary integer-tick summation trees through `vk.certify({"mode": "rounded-tree", ...})` against `ExactNumerics.IEEE754.BitExactSummation.flTree_higham_bound`:
- **Discharged Hypothesis (`depth * rate < 1`):** On `tree = [100, 50]` (`mantissa_bits = 23`, `binary32 = True`), exact sum $= 150$, rounded ticks $= 150$, measured error $= 0$, certified analytical error bound $= 75 / 8{,}388{,}608$, `analytical_bound_status = "certified_analytic_enclosure"`, `certificate_status = "exact"`, `holds = True`.
- **Violated Hypothesis (`depth * rate >= 1`):** On a depth-5 tree `[[[[[1, 1], 1], 1], 1], 1]` at `mantissa_bits = 1`, `binary32 = False` ($u = 1/5$, $d \cdot u = 1 \not< 1$), the certifier refuses to fabricate a numeric bound: it emits `analytical_error_bound_ticks = None`, `analytical_bound_status = "unavailable_hypothesis_failed"`, `certificate_status = "bounded_incomplete"`, `holds = False`, and `incompleteness_reasons = ["analytical_error_bound_unavailable_hypothesis_failed"]`.

### 6.2 LightGBM-Free JSON Regression Tree Checkpoints (`certify_tree_ensemble_box` & `native_tree_atlas`)
For regression tree ensembles serialized as LightGBM-free JSON dumps, `certify_tree_ensemble_box(dump, ...)` compiles exact `binary64` atom-cover partitions via `exact_numerics.construct.native_tree_atlas.compile` and binds the canonical SHA-256 `packet_digest` directly into the sealed receipt summary:
- On the canonical two-tree ensemble dump, the compiler certifies exact leaf interval enclosure `min_raw = 7/4`, `max_raw = 7/2` (`min_raw <= max_raw` enforced inside `_verify_bound_soundness`) and records `packet_digest`.
- Mutating any split threshold or leaf value changes `packet_digest` immediately, and calling `native_tree_atlas.restore` on any checkpoint payload with a tampered digest raises `ValueError` fail-closed.
- **Candid Theorem-Binding Disclosure:** Inside `EN_OPERATION_THEOREMS["nn4_tree_ensemble_box"]`, the current `v0.1.x` receipt binds the coarse grid-monotonicity lemma `ExactNumerics.ChartStability.GaugeBreakingDecisionStability.roundToGrid_monotone` rather than a dedicated Lean formalization of the full JSON tree-atlas partition compiler (tracked explicitly in §8 as an open formalization target).

### 6.3 Native C Kernel Packaging Parity (`native_exp32_kernel.c`)
Where low-level C evaluation is included for cross-verification (`exact_numerics/geometry/native_exp32_kernel.c`), packaging rules (`[tool.setuptools.package-data]` and `MANIFEST.in`) keep the C source byte-identical across both wheel (`.whl`) and source distribution (`.tar.gz`) builds under clean `git archive -> python -m build` checks.

---

## 7. Live Computational Validation and Clean-Environment Reproducibility

Table 1 summarizes live exact outputs verified directly from `verification-kernel` and `exact-numerics` (`0` PyTorch dependency, `0` floating-point tolerances, canonical SHA-256 integrity verified on every receipt).

| Verification Case | Entrypoint / Lean Anchor | Input Witness | Status / `holds` | Exact Certified Output / Witness |
| :--- | :--- | :--- | :---: | :--- |
| **Operation-grain coarsening** | `Grain.coarsen_le` (`BOX_RepairGrain.lean`) | Planted $2 \times 2$ opposing signs $\pm 1/4$ | Lean `0 sorry` | $\mathrm{floor}_{\text{coarse}} = 0 < 1/2 = \mathrm{floor}_{\text{fine}}$ |
| **Signed-zero preservation (`-0.0`, `+0.0`)** | `certify_bf16_conversion_exact` | `[-0.0, +0.0]` | `exact` / `True` | `exact_u16 = ['0x8000', '0x0000']`, `signed_zero_preserved = True`, `word_eq = True`, `num_eq = True`, `rat_eq = True` |
| **Subnormals & boundary** | `certify_bf16_conversion_exact` | `[2^-133, -2^-133, 2^-126]` | `exact` / `True` | `exact_u16 = ['0x0001', '0x8001', '0x0080']` (`2` subnormals, `1` normal/subnormal boundary) |
| **Double-rounding precursor** | `certify_bf16_conversion_exact` | `[1094713345 / 2^30]` | `exact` / `False` | Direct RNE `0x3F83` ($131/128$) $\ne$ double-rounded `0x3F82` ($65/64$), `double_rounding_diffs = 1` |
| **`qNaN` & `sNaN` six-semantic split** | `certify_bf16_conversion_exact(..., allow_specials=True)` | `[RawIEEE754Word(0x7FF8...0001), RawIEEE754Word(0x7FF0...0001)]` | `exact` / `True` | `exact = dbl = ['0x7FC0', '0x7FC0']`, `nan_sem = True`, `nan_pay = False`, `num_eq = False`, `rat_eq = None` |
| **`bf16` gauge collapse ($c = -100$)** | `bfloat16_minus_100_margin_collapse_witness` | $(3/20, -3/20) - 100$ and $(1/8, 0) - 100$ | Lean `0 sorry` | Both words collapse identically to `0xC2C8` (`49864`, $-100.0$); exact $m = 0.30 \to 0.0$ |
| **Zero-shift argmax reversal** | `zero_shift_gauge_strict_argmax_reversal_witness` | $h = (1,1,1,1), w_1 = (0,3,3,0), w_2 = (0,0,5,0), \mu = (1024,0,0,-1024)$ | Lean `0 sorry` | Exact $6 > 5$ reverses strictly to $0 < 8$ under sequential `bf16` accumulation |
| **Rounded tree (discharged)** | `certify_rounded_tree_with_vk` | `[100, 50]`, `mantissa_bits=23, binary32=True` | `exact` / `True` | `exact_ticks = 150`, `err = 0`, `analytical_error_bound_ticks = 75/8388608` |
| **Rounded tree ($d \cdot u \ge 1$ fail-closed)** | `certify_rounded_tree_with_vk` | Depth-5 tree, `mantissa_bits=1, binary32=False` | `bounded_incomplete` / `False` | `analytical_error_bound_ticks = None`, `analytical_bound_status = "unavailable_hypothesis_failed"` |
| **ED10 DBM/Octagon cycle** | `certify_ed10_dbm_cycle` | Default vs. `max_steps=5` | `exact` (`True`) / `bounded_incomplete` (`False`) | Crosses lower wall `-16` at step `33`; `max_steps=5` fails closed cleanly |
| **Regression tree checkpoint** | `certify_tree_ensemble_box` | Two-tree JSON dump vs. tampered digest | `exact` (`True`) / `ValueError` | `min_raw = 7/4`, `max_raw = 7/2`, SHA-256 `packet_digest` tamper rejected |

*Table 1: Live verified Lean 4 and exact-rational Python validation matrix for `verification-kernel` and `exact-numerics`.*

### 7.1 Clean-Environment Reproducibility Commands (Python 3.10+)

All checks execute offline without PyTorch under Python 3.10-safe isolated flags (`-I -B -O -X utf8`; on Python 3.11+, `-I -P -B -O -X utf8` may additionally be used):

```bash
# 1. Compile standalone Lean 4 packages (0 sorry, 3 standard axioms)
lake build VerificationKernel --wfail
lake build ExactNumerics --wfail

# 2. Install clean zero-torch Python packages (MITNC-1.1 (LicenseRef-MITNC-1.1), target release 2027-01-01)
pip install verification-kernel exact-numerics

# 3. Execute isolated unit tests and raw-word signed-zero / NaN / tree self-checks
python -I -B -O -X utf8 -m unittest discover -s tests
python -I -B -O -X utf8 -c "
from exact_numerics.bf16_bits import RawIEEE754Word
from exact_numerics.certificates import (
    certify_bf16_conversion_exact,
    certify_ed10_dbm_cycle,
    certify_rounded_tree_with_vk,
    verify_en_receipt_integrity,
)
c1 = certify_bf16_conversion_exact([-0.0, +0.0])
c2 = certify_bf16_conversion_exact([1094713345 / (1 << 30)])
c3 = certify_bf16_conversion_exact([RawIEEE754Word(0x7FF8000000000001)], allow_specials=True)
c4 = certify_rounded_tree_with_vk([100, 50], mantissa_bits=23, binary32=True)
c5 = certify_ed10_dbm_cycle()
for c in (c1, c2, c3, c4, c5):
    verify_en_receipt_integrity(c)
print('P05A_ALL_VERIFIED', c1['summary']['exact_u16_hex'], c2['summary']['double_rounding_diffs'])
"
```

---

## 8. Prior-Art Positioning, Explicit Limitations, and Conclusion

### 8.1 Verified External Literature Positioning

Every external citation below is verified against primary bibliographic records (see the self-contained **References** section below and `REFERENCES.md`):

- **Floating-Point Error Analysis:** Higham, N. J. (2002), *Accuracy and Stability of Numerical Algorithms* (2nd ed., SIAM, DOI: `10.1137/1.9780898718027`), establishes Lemma 3.1 ($\gamma_n$ forward-error bounds) and cancellation conditioning. We separate Higham's three Lemma 3.1 inequalities explicitly inside Layer-0 Lean 4 (`higham_lemma_3_1`, `higham_prod_bound`, `roundedEval_higham_bound`), sharpen summation-tree bounds to the singularity-free per-leaf envelope $\sum_i ((1+u)^{d_T(i)} - 1)|x_i|$ with constructively attained zero-relaxation-gap intervals (`abs_evalDelta_sub_exactSum_le`, `exists_validDelta_eq_treeLo`, `all_trees_hardware_invariant_iff`), and bind fail-closed `None` preservation when $d u \ge 1$.
- **Formal Floating-Point Libraries in Proof Assistants:** Boldo, S., & Melquiond, G. (2011), *Flocq: A Unified Library for Proving Floating-Point Algorithms in Coq* (20th IEEE Symposium on Computer Arithmetic, ARITH 2011, pp. 243–252, DOI: `10.1109/ARITH.2011.40`), establishes comprehensive formal floating-point arithmetic in Coq. Rather than replicating a full transcendental IEEE-754 standard library like Flocq, `exact-numerics` targets Lean 4 hardware-schedule invariance, FMA-toggle and `bfloat16` gauge-shift decision fractures, raw-word signed-zero/NaN six-semantic runtime certification, and model-digest ensemble checkpoints.
- **Relational Abstract Domains:** Cousot, P., & Cousot, R. (1977, *Abstract interpretation*, POPL '77, DOI: `10.1145/512950.512973`) established Galois-connection abstract interpretation, Campion, M., Dalla Preda, M., Giacobazzi, R., & Urban, C. (2026, DOI: `10.1145/3776707`) analyzed abstract-domain imprecision, and Miné, A. (2006), *The Octagon Abstract Domain* (*Higher-Order and Symbolic Computation*, 19(1), 31–100, DOI: `10.1007/s10990-006-8609-1`), introduces octagonal relational abstract interpretation. We formalize signed-rank `binary32` Galois DBMs and octagons (`b32_galoisConnection`, `SymmetricRankGrid.galois_floor`) with exact RNE midpoint parity-flip transfer (`rneParityFlipTransfer`) and complete finite-horizon box dichotomies (`box_dichotomy_complete`).

### 8.2 Explicit Limitations and Scope Boundaries

1. **Precision-Grain, Rounding-Mode, and Hardware Locality:** Every Lean theorem and Python certificate holds strictly for the declared IEEE-754 format (`binary32`, `binary64`, or `bfloat16`), declared finite schedule list $\mathcal{F}$, and round-to-nearest-even mode. Enabling flush-to-zero (FTZ) subnormal modes, directed rounding, or undeclared FMA fusion outside the certified tree model invalidates the certificate and triggers concrete fracture witnesses (`native_binary32_fma_toggle_nerve_fracture`).
2. **`NaN` Payload Canonicalization vs. Semantic Equivalence:** In `certify_bf16_conversion_exact(..., allow_specials=True)`, portable quiet-NaN canonicalization (`0x7FC0`) satisfies `nan_semantic_equivalent = True` while explicitly reporting `nan_payload_preserved = False` whenever lower `binary64` payload bits are truncated or an `sNaN` is quietened; bit-for-bit `NaN` payload identity across different hardware/PyTorch backends (`0x7FC0` vs. `0xFFFF`) is never claimed.
3. **Coarse Lean Binding for Decision-Tree Ensembles:** While `certify_tree_ensemble_box` enforces exact `binary64` atom-cover intervals and tamper-evident SHA-256 `packet_digest` restoration, its `EN_OPERATION_THEOREMS` anchor currently binds `roundToGrid_monotone` rather than a full mechanized Lean 4 proof of the JSON partition compiler.
4. **No Universal Runtime-Witness Overclaim:** Across `verification-kernel` (`12,753` primary declarations, `7,877` explicit primary theorems, `5,307` compiler auxiliaries) and `exact-numerics` (`482` primary declarations, `338` explicit primary theorems, `224` compiler auxiliaries), pure algebraic helper lemmas do not each carry individual Python test scripts; runtime certifiers cover the core executable decision theorems (`rounded_tree`, `bf16_conversion`, `ed10_dbm_cycle`, `nn4_tree_ensemble_box`) and their adversarial failure modes.
5. **Coarse Single-Key `premise_discharge` in Layer-1 `exact-numerics`:** While `exact_numerics.certificates` validates `semantic_c14_v3` envelopes and forbids vacuous count-only predicates, expanding its single coarse `premise_discharge` key into per-binder Lean hypothesis ledgers (matching `economic-networks` and `relic-lenses`) remains future engineering work.

### 8.3 Conclusion

By anchoring Layer-1 exact numerical certifiers directly onto Layer-0 operation-grain floors (`Grain.coarsen_le`) and fail-closed `Verdict` digests, `verification-kernel` and `exact-numerics` close five silent breakdown channels in numerical computing: reduction-tree reordering (`all_trees_hardware_invariant_iff` with zero relaxation gap), `bfloat16` binade gauge collapse and zero-shift argmax reversal, raw-word signed-zero/subnormal/`NaN` semantic conflation (`compare_bf16_conversion_semantics`), RNE midpoint soundness in `binary32` Galois DBMs/octagons (`rneParityFlipTransfer`, `box_dichotomy_complete`), and unbound regression-tree exports (`packet_digest`). Companion manuscript `P05B_economic_networks_and_discrete_clearing.md` extends the same order-theoretic Galois box dichotomy (`galois_nary_box_dichotomy_complete`) and zero-tolerance exact-rational verification discipline to discrete-cent financial clearing, cellular-sheaf Hodge decomposition, and cooperative power obstructions.

---

## 9. References

1. Sylvie Boldo, & Guillaume Melquiond (2011). *Flocq: A Unified Library for Proving Floating-Point Algorithms in Coq*. 20th IEEE Symposium on Computer Arithmetic (ARITH 2011), pp. 243-252. `DOI: 10.1109/ARITH.2011.40`.
2. Marco Campion, Mila Dalla Preda, Roberto Giacobazzi, & Caterina Urban (2026). *A Logic for the Imprecision of Abstract Interpretations*. Proceedings of the ACM on Programming Languages, 10, 1876-1904. `DOI: 10.1145/3776707`.
3. Patrick Cousot, & Radhia Cousot (1977). *Abstract interpretation: a unified lattice model for static analysis of programs by construction or approximation of fixpoints*. Conference Record of the Fourth Annual ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages (POPL '77), 238-252. `DOI: 10.1145/512950.512973`.
4. Rina Dechter, Itay Meiri, & Judea Pearl (1991). *Temporal constraint networks*. Artificial Intelligence, 49, 61-95. `DOI: 10.1016/0004-3702(91)90006-6`.
5. Nicholas J. Higham (2002). *Accuracy and Stability of Numerical Algorithms (2nd ed.)*. Society for Industrial and Applied Mathematics (SIAM). `DOI: 10.1137/1.9780898718027`.
6. Antoine Mine (2006). *The Octagon Abstract Domain*. Higher-Order and Symbolic Computation, 19(1), 31-100. `DOI: 10.1007/s10990-006-8609-1`.
