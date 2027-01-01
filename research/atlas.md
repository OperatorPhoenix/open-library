# ATLAS: Exact Inspection of Neural Networks, Training Dynamics, and Machine Arithmetic

## How can I use this?

Modern machine learning and numerical software lean on approximations that fail without warning. A language model can predict a token with a healthy-looking logit margin while two large opposing internal pathways nearly cancel inside its residual stream. A linear concept-erasure edit can show zero linear shift on a probe while nonlinear gated layers still leak quadratic signal. A floating-point post-training check can pass a correlated rollout that violates martingale orthogonality. Even reordering additions on a GPU can flip the sign of a decision margin.

**ATLAS** is Peer Pillar III of the Open Research Library. It provides exact mathematical theorems, fail-closed rational auditors, and standalone Python and Lean 4 packages for five concrete jobs:

- Inspect a trained neural network from its raw weight tensors with zero residual, without forward hooks, activation patching, or surrogate probes.
- Compute the exact perturbation needed to flip a winning token under near-cancellation, and withhold the radius whenever theorem premises (such as equal class biases) fail.
- Decompose a fine-tuning or LoRA edit inside a `SwiGLU` block across four exact channels, merge adapters without bilinear ghost cross-terms, and build nonlinear subspace firewalls that stop quadratic leakage.
- Audit language-model post-training and sequence architectures: separate prefix-filtration credit attribution from correlated noise, bound irreducible KL error on cyclic human preferences, and check stability regimes for DeltaNet, RoPE/MLA, and Muon/Newton–Schulz updates.
- Verify whether floating-point rounding order, precision conversion, or approximate chart routing can flip an answer, while preserving raw IEEE-754 bit semantics (including `-0.0`) and sealing verdicts in tamper-evident receipts.

ATLAS is mathematically independent of the saturating hypergraph dynamics in Pillar I (`ARCHĒ`) and is not an umbrella over the rest of the library. Its five standalone packages build upward from an exact-rational verification foundation (`verification-kernel`) into computer arithmetic (`exact-numerics`), certified fast inference (`algebraic-inference`), sequence optimization (`sequence-optim`), and weight-native transformer forensics (`atlas-whitebox`).

---

## 1. Looking Inside Trained Neural Networks Without Surrogates

Most interpretability workflows attach activation hooks to a frozen model and train a second model, such as a linear probe or sparse autoencoder, to explain the first. Even a high-accuracy proxy leaves an unmeasured gap between the proxy and the underlying weight matrices. ATLAS reverses that order: every diagnostic recomputes algebraic identities from raw weight tensors (`recon == model`) in exact rational or IEEE-754 `float64` arithmetic. Hooks and probes remain exploratory hints, never formal evidence.

### Near-Cancellation Fragility and the Exact Flip Radius

Suppose a transformer sums upstream component writes $w_i$ into its residual stream before RMSNorm and a linear readout head with top-1 vector $a_t$, runner-up vector $a_j$, and equal class biases ($c_t = c_j$). Each component contributes a signed contrast $f_i = \langle a_t - a_j, w_i \rangle$. The net pre-normalization margin is $M = \sum_i f_i$, and the gross opposing mass is $G = \sum_i |f_i|$.

When all writes push the same way, $M = G$ and the decision is robust. When large positive and negative writes nearly cancel, $M$ stays small while $G$ grows huge. Under componentwise relative perturbations $|\langle a_t - a_j, \delta_i \rangle| \le \varepsilon |f_i|$, the winning token stays ahead for every admissible perturbation if and only if $\varepsilon$ stays below the dimensionless relative flip radius:

$$r^\star = \frac{M}{G} = \frac{\sum_i f_i}{\sum_i |f_i|} \in (0, 1].$$

For a two-component fan `[2, -1]`, net margin is `1` and gross mass is `3`, so $r^\star = 1/3$. Every perturbation below `1/3` preserves the winner, while an explicit adversary at `1/3` drives the normalized margin to `0`. Raise the opposing writers to `[10, -9]`: the net margin is still `1`, yet gross mass climbs to `19` and $r^\star$ drops to `1/19`.

![Near-cancellation flip radius comparing a quiet decision against large opposing internal pathways](../figures/near-cancellation-flip-radius.svg)

This cancellation appears on real pretrained weights. On locally cached `Qwen/Qwen2.5-1.5B` (28 layers, zero-bias RMSNorm, 57 additive residual writes per prompt) across held-out `wikitext` and `mib-bench/ioi` prompts, gross fan mass ranges from `111` to `245` while net margin sits at `5.4–26.1`. The resulting flip radii fall between `2.83%` and `13.25%`. On the live nonlinear RMSNorm forward pass, `0.99 r*` stays positive on `8/8` prompts, `1.00 r*` lands within `5.33e-15` of zero, and `1.01 r*` flips every prompt negative.

The formula also enforces its own premise boundary. On `openai-community/gpt2`, the final `LayerNorm` bias vector creates a nonzero effective class-bias contrast (`0.755–5.511` across all `8` prompts), breaking radial homogeneity. The verifier detects the unequal effective bias and refuses fail-closed.

### Four-Channel SwiGLU Weight Diffs, Zero-Ghost Merging, and Nonlinear Firewalls

Modern decoder transformers use SwiGLU gated MLPs, $f(x) = W_d(\mathrm{SiLU}(W_g x) \odot (W_u x))$. Because the gate and up branches multiply elementwise, weight edits and merges behave unlike linear layers.

Comparing a base checkpoint $(W_g, W_u, W_d)$ against a fine-tuned checkpoint $(W_g + \Delta W_g, W_u + \Delta W_u, W_d + \Delta W_d)$ splits $f_{\text{inst}}(x) - f_{\text{base}}(x)$ with zero residual into four algebraic channels: readout shifts, up-branch shifts, gate-activation shifts, and nonlinear cross-synergy. On audited layers of `meta-llama/Llama-3.1-8B` vs. `Llama-3.1-8B-Instruct`, the sum closes to `10^-14` in `float64`. Both the formal emergent-delta partition and the executable telescoping partition are tracked separately so per-channel norms are never conflated.

Rescaling the linear up- and down-projections by $(u_j, d_j) \mapsto (\alpha_j u_j, \alpha_j^{-1} d_j)$ leaves both the forward output and the degree-3 SwiGLU cubic tensor unchanged (`1.28e-13` max `float64` residual across all 28 layers of `Qwen/Qwen2.5-1.5B`). Attempting 2-parameter gate rescaling fails at once (`0.375–5.824` residual) because $\mathrm{SiLU}(\beta z) \neq \beta \mathrm{SiLU}(z)$, and re-quantizing an exact gauge transform into native `bfloat16` introduces up to `1.0` quantization drift.

Adding two adapters linearly onto shared hidden neurons injects bilinear ghost cross-terms $(\Delta W_g^{(1)} x \odot \Delta W_u^{(2)} x) + (\Delta W_g^{(2)} x \odot \Delta W_u^{(1)} x)$ even when adapter readouts are orthogonal. In the canonical rational witness, ghost cross-terms of `-23/16` wipe out over two-thirds of the `17/8` intended own-term signal. Partitioning hidden slots into disjoint pruned-and-grafted subsets yields zero ghost interference.

Linear concept erasure (LEACE) removes linear correlation, yet an antipodal SwiGLU neuron pair satisfies $\mathrm{SiLU}(z) z + \mathrm{SiLU}(-z)(-z) = z^2$. All odd orders cancel while pure quadratic signal leaks past linear probes. All-order nonlinear invariance requires annihilating the protected subspace in both gate and up kernels before the Hadamard product.

Finally, in grouped-query attention (`Qwen2.5-1.5B`, 28/28 layers with `rank = 512` and `nullspace_dim = 1,024`), projecting an edit into $\ker(W_K) \cap \ker(W_V)$ holds direct linear key/value drift to `2.34e-15`. Passing that edit through an intervening `RMSNorm` or full transformer block breaks the firewall (`1.09–20.73` L2 drift). Exact KV-cache protection therefore holds on direct linear stages or terminal-layer transplants, while full multi-head attention (`gpt2`, `nullspace_dim = 0`) has no KV nullspace.

---

## 2. Certifying Fast Approximate Inference Without Hidden Misclassification

Speeding up serving with local linear charts, quantization, or rational activations pays off only when approximations do not flip the winning token. `algebraic-inference` pairs lattice geometry with scaling-safe error enclosures so uncertain queries escalate to exact evaluation (`OUT_OF_ATLAS`).

Two concrete floating-point traps break naive runtime certification:

1. Certifying a local chart requires upper-bounding Euclidean vector norms $\|v\|_2$. On $v = [3s, 4s]$ (true norm $5s$), standard `binary64` `sqrt(sum(v * v))` underflows to **`0.0`** at $s = 2^{-600}$ and reports zero transport error on a nonzero shift. At $s = 10^{200}$, it overflows to **`inf`**. Factoring out the maximum binary exponent via `frexp`/`ldexp` before squaring holds a tight upper-bound ratio of **`1.0000000000000013`** across 380 orders of magnitude ($2^{-600}$ to $10^{200}$), remaining sound from subnormal $10^{-320}$ through $10^{307}$.
2. Against a logit margin of `2`, a single global linear chart can suffer error `4 > 2` and fail certification, while splitting into local charts contracts error to `1 < 2`. Including outward rounding inflation for both real transport error and host floating-point evaluation certifies argmax agreement on both real and rounded hosts. Queries outside every certified ball return `OUT_OF_ATLAS` and fall back to the full model with zero silent errors.

For zero-codebook quantization, `algebraic-inference` proves in Lean 4 that the 8-dimensional Gosset root lattice $E_8$ achieves squared covering radius $R_{\text{cov}}^2(E_8) \le 1$, halving the worst-case squared error of the cubic integer grid $\mathbb{Z}^8$ ($R_{\text{cov}}^2(\mathbb{Z}^8) = 2$). It pairs that lattice with 7-scalar rational Padé(3,3) GELU approximants (`linf_err < 1e-5`) and keeps unconditional lattice theorems separate from conditional error-budget composition lemmas.

---

## 3. Auditing Post-Training Attribution, Cyclic Preferences, and Sequence Optimizers

Training and aligning autoregressive models rely on statistical and spectral assumptions that standard scripts seldom check in exact arithmetic. `sequence-optim` formalizes three families of boundaries.

### Token-Level Credit Attribution and the `1/L` Dilution Trap

Suppose a model decides a behavioral trait at token `0` of an $L$-token rollout while the remaining $L - 1$ tokens match the reference policy. Projecting tokenwise KL penalties onto rollout-uniform deviations attenuates the restoring slope by $1/L$ and leaks $(L - 1)/L$ into within-class noise. Projecting onto orthogonal prefix increments recovers `100%` of the restoring force across every horizon $L$.

`sequence-optim` enforces a three-level hierarchy separating (1) algebraic weighted second moments, (2) centered probabilistic variance on genuine simplex weights, and (3) refining prefix-filtration Doob martingales. In exact dyadic `Fraction` arithmetic, the auditor refuses correlated trajectories where step variances miss part of total variance (such as `sum_step_var = 3/8` vs. `var_total = 1/2` on an adapted zero-mean non-martingale). It also catches a single-entry $2^{-44}$ filtration drift whose variance gap ($3 / 2^{91} \approx 1.21 \times 10^{-27}$) passes standard `1e-12` float64 checks undetected.

### Irreducible Error on Cyclic Human Preferences

Any scalar reward model (Bradley–Terry or DPO) assigns pairwise log-odds through a difference $r_i - r_j$, whose sum around any directed 3-cycle is zero: $(r_0 - r_1) + (r_1 - r_2) + (r_2 - r_0) = 0$. Whenever empirical preferences form a Rock–Paper–Scissors cycle ($R \succ S \succ P \succ R$ with probability `2/3`), at least one edge must predict $\le 1/2$.

On the unit-weighted 3-edge cycle, every scalar reward and temperature $\beta$ incurs excess KL risk at least **`8/225`** (general two-sided holonomy gap `2/15`), tightened to **`1/18`** (`1.5625x` tighter via the one-sided non-positive coboundary edge gap `1/6`, below the global convex infimum $\ln(32/27) \approx 0.1699$). Fitting any two edges to zero training loss ($\beta \neq 0$) forces the held-out third edge to reverse from `2/3` down to `1/5` (held-out excess KL $\ge 98/225$). No hyperparameter schedule fixes a scalar DPO model on cyclic preferences; non-transitive preference models are required.

### Sequence-Architecture and Matrix-Optimizer Boundaries

- In DeltaNet memory, the rank-1 Householder update $I - \beta k k^\top$ on unit keys is contractive if and only if $\beta \in [0, 2]$, and expands outside $[0, 2]$.
- In RoPE and Multi-Head Latent Attention (MLA), static low-rank KV absorption closes with zero residual when positional RoPE channels are decoupled. Under coupled non-degenerate multi-plane RoPE, any commuting static matrix must be block-$2\times 2$ conformal, making cross-frequency static absorption impossible. Uniform Position Interpolation degrades lag-1 induction planes, whereas YaRN high-frequency preservation keeps them intact.
- In Muon, LoRA, and Newton–Schulz optimization, polar factors maximize spectral-norm steepest descent. Second-order LoRA Gram cancellation requires full-rank orthonormal polar updates and breaks on rank-deficient polar steps. Exact Gram invariance holds on already-aligned SVD frames with equal initial singular values. Cubic Newton–Schulz $p(x) = \frac{3}{2} x - \frac{1}{2} x^3$ converges from $(0, \sqrt{3})$ into $(0, 1]$ and diverges at $x = 2 \mapsto -1$.

---

## 4. Machine Arithmetic, Reduction Order, and Zero-Trust Receipts

Floating-point rounding can reverse real-number conclusions. Shifting logits `(3/20, -3/20)` (exact margin `0.30`) by `c = -100` moves them into a `bfloat16` binade where $\mathrm{ulp}(-100) = 0.5$, collapsing both values to `0xC2C8` (`-100.0`, margin `0.0`). Adding a zero-sum shift `(1024, 0, 0, -1024)` reverses an exact `6 > 5` comparison into `0 < 8` under sequential `bfloat16` accumulation. Re-parenthesizing a sum or toggling one FMA instruction flips `binary32` decision signs.

![Rounding order divergence in floating-point reduction trees and fail-closed bound availability](../figures/rounding-order-divergence.svg)

Two foundational packages cover this arithmetic layer:

`exact-numerics` proves zero-relaxation-gap recursive interval bounds for hardware-schedule invariance across finite reduction-tree families. It builds order-preserving relational abstract domains (Difference Bound Matrices and Octagons) over signed integer ranks of IEEE-754 `binary32` words with exact round-to-nearest-even midpoint transfers. Its `bfloat16` certifier inspects raw 64-bit IEEE-754 words before rational conversion so `-0.0` (`0x8000`) stays intact across six distinct equivalence checks. When an analytical error bound is unavailable (such as a 5-level 1-mantissa-bit tree whose actual error is `5` ticks), it returns `None` instead of fabricating zero. It also binds LightGBM-free JSON regression-tree intervals to SHA-256 model checkpoints.

`verification-kernel` provides the Layer-0 exact-rational decision engine and immutable-receipt foundation shared across the ATLAS stack. It refuses Python `float`s (`NaN`, `Inf`, `0.5`), booleans disguised as integers, non-rational strings, empty predicate lists (`all([]) == True`), predicates over unemitted values, and post-certification evidence mutation. Every emitted evidence table is locked read-only at runtime and sealed with canonical SHA-256 digests.

---

## 5. Verified Local Scope vs. Pending Empirical Campaigns

Keeping proved mathematics, local empirical checks, and unfinished large-scale sweeps separate is central to ATLAS:

| Evidence Layer | Verified Today | Limits & Pending Work |
| :--- | :--- | :--- |
| **Lean 4 Proofs & Zero-`torch` Exact Certifiers** | All five packages compile with `0 sorry` and standard axioms only (`Classical.choice`, `Quot.sound`, `propext`); standalone Python certifiers run offline with zero PyTorch dependency and fail closed on hypothesis violations. | Formal theorems hold within their declared hypotheses; finite-distribution alignment identities do not assert empirical RLHF training convergence, and pure helper lemmas do not each carry individual Python test scripts. |
| **Local Offline Pretrained Checkpoint Pilot** | **`13 / 13` local offline verification checks passed** (`46.684 s` CPU-only, `0` hooks, `0` SAEs/probes, `0` network downloads) across **6 locally cached model families (`9` checkpoint snapshots)** from 70M to 35B parameters: `EleutherAI/pythia-70m` (`step0`, `step1000`, `step143000`), `openai-community/gpt2`, `Qwen/Qwen2.5-1.5B` (all 28 layers, `8/8` held-out `wikitext`/`ioi` prompts), `google/gemma-2-2b`, `meta-llama/Llama-3.1-8B` vs. `Llama-3.1-8B-Instruct`, and `Qwen/Qwen3.6-35B-A3B`. | The local pilot covers 8 held-out prompts per full-forward model and targeted layer/boundary slices on 8B/35B checkpoints, not full 35B/70B forward passes or large-sample (`>= 256`-prompt) statistical sweeps. |
| **Pending Large-Scale GPU Sweeps** | Preregistered 10-part empirical validation protocol and immutable SHA-256 selection matrix covering additional locally cached models (`SmolLM2-135M`, `Qwen2.5-0.5B`, `Mistral-7B`, `Qwen3-14B`) and external open-weight architectures (`OLMoE`, `OLMo-2`, `DeepSeek-V2-Lite`, `Mamba-2`, `DeltaNet-2.7B`, `Mixtral-8x7B`). | **Not yet executed.** Requires dedicated GPU compute and network fetch; dense pretrained cubic diagonal recovery remains open beyond its `0.44–0.55` partial regime, and deep whole-domain regional enclosures widen past early layers. |

---

## 6. Standalone Repositories and Where to Go Next

Each ATLAS capability ships as a standalone repository with its own plain-English guide, runnable Python examples, CLI self-checks, and Lean 4 formalizations:

| Repository | Primary Audience & Purpose | Local Guide |
| :--- | :--- | :--- |
| **`atlas-whitebox`** | ML interpretability & model-auditing engineers: weight-native readouts, exact normalized flip radii, 4-channel SwiGLU diffs, zero-ghost merging, and Region-Decision Topology (RDT) pullbacks. | [`atlas-whitebox/README.md`](https://github.com/OperatorPhoenix/atlas-whitebox) |
| **`algebraic-inference`** | ML systems & reliable-inference engineers: `frexp`/`ldexp` scaling-safe multi-chart routing, `OUT_OF_ATLAS` zero-silent-error fallback, $E_8$ lattice quantization, and Padé(3,3) activations. | [`algebraic-inference/README.md`](https://github.com/OperatorPhoenix/algebraic-inference) |
| **`sequence-optim`** | RLHF/DPO alignment & optimization researchers: three-level Doob martingale auditing, Condorcet RPS preference floors, Group Relative Policy Optimization trait-selection decomposition (GRPO TSD), DeltaNet, RoPE/MLA, and Muon/Newton–Schulz bounds. | [`sequence-optim/README.md`](https://github.com/OperatorPhoenix/sequence-optim) |
| **`exact-numerics`** | Scientific-computing, hardware, and numerical analysts: hardware-invariant reduction trees, raw-word `bfloat16` `-0.0`/NaN fidelity, signed-rank `binary32` relational abstract domains (DBMs/Octagons), and model-bound tree checkpoints. | [`exact-numerics/README.md`](https://github.com/OperatorPhoenix/exact-numerics) |
| **`verification-kernel`** | Verification engineers & tool builders: zero-trust exact-rational decision certificates, operation-grain floors, deciding-set algebra, and immutable SHA-256 receipts. | [`verification-kernel/README.md`](https://github.com/OperatorPhoenix/verification-kernel) |

Further reading across the Open Research Library:

- [`PUBLICATIONS.md`](../PUBLICATIONS.md): reader guides to `P03`, `P04`, `P04A`, `P04B`, `P05`, and `P05A`.
- [`DISCOVERIES.md`](../DISCOVERIES.md) and [`APPLICATIONS.md`](../APPLICATIONS.md): cross-library findings and problem-oriented applications.
- [`LIMITATIONS.md`](../LIMITATIONS.md) and [`CONNECTIONS.md`](../CONNECTIONS.md): counterexamples, failure boundaries, and how ATLAS relates to the other five peer pillars without forcing false unity.
- [`REPRODUCING.md`](../REPRODUCING.md) and [`reference/repositories.md`](../reference/repositories.md): offline verification commands and the full repository directory.
