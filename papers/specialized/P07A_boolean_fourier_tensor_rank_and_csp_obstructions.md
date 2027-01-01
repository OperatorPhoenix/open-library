# P07A — Formalized Boolean Fourier Discrepancy, Strassen Tensor Rank, Metric Non-Embeddability, and Constraint-Satisfaction Obstructions in Lean 4

> **Specialized External Edition:** Standalone complexity, tensor-rank, and proof/constraint-obstruction manuscript derived from Part I of Open Research Library report `P07` (`P07_algebraic_polymorphisms_and_tensor_discrepancy.md`; see `P07_DIVISION_JUSTIFICATION.md` for the complete 3-way partition into `P07A`, `P07B`, and `P07C`).
> **Owning Package:** `formal-mathematics` (`FormalMathematics.{RDT,TensorSpectrum,Descent,Superposition,Editing}.*`, Mathlib-only, `external_cone_size = 0`, `github.com/OperatorPhoenix/formal-mathematics`)
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Lean 4 formalizations and Python verifiers under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); manuscript prose under `MITNC-1.1`.
> **Provenance:** Research architecture, theorem selection, and adversarial falsification standards were directed by Phoenix; Lean 4 proofs and executable verification routines were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Across Boolean analysis, algebraic complexity, metric geometry, and constraint satisfaction, seemingly benign local consistencies or low-complexity relaxations fail sharply to lift into global realizability. A real multilinear polynomial of degree strictly below $n$ matches the $n$-bit parity function locally on large subsets yet suffers an exact Walsh–Fourier $L^2$ error floor of $1$; an inner-product sign representation of the $N \times N$ Walsh–Hadamard matrix cannot exceed the dimension-free margin ceiling $\gamma \le 1/\sqrt{N}$ in any Euclidean dimension; the $2 \times 2 \times 2$ `W`-tensor lies in the closure of rank-$2$ tensors yet has strict exact rank $3$; the 4-point discrete Hamming square violates the `CAT(0)` 4-point comparison inequality and therefore admits no isometric embedding into any non-positively curved metric space; and a 4-face ternary `1-in-3-SAT` hypergraph admits both a real linear-programming solution at $x = (1/3, 1/3, 1/3, 1/3)$ and a $\mathbb{Z}/2\mathbb{Z}$ solution at $(1, 1, 1, 1)$ while having no integer or Boolean global section.

We present a self-contained, zero-`sorry` Lean 4 formalization (`13` compiled Mathlib-only modules, `374` primary theorems, standard axioms `[propext, Classical.choice, Quot.sound]`) unifying four foundational obstruction families together with two algebraic-coding and operator-purification companions inside `FormalMathematics.*`: (1) Walsh–Fourier orthogonality, Minsky–Papert unbounded-weight parity threshold walls, Lindsey rectangle discrepancy, Forster's dimension-free Hadamard margin ceiling (tight at $d = N$), and rank-$r$ Frobenius error floors (`FormalMathematics.RDT.*`); (2) Strassen's 3-tensor semiring, explicit rank-7 $2 \times 2$ matrix multiplication (`0/64` tensor-entry error), exact rank-$3$ vs. border-rank-$2$ separation on `wTensor3`, two-error identity-perturbation rank lower bounds, and all-leg dyadic-halving convexity (`FormalMathematics.TensorSpectrum.{StrassenComplexityAndBorderRank,TwoErrorFlatteningAndPlanarConvexity}`); (3) non-embeddability of the Hamming square into any `CAT(0)` space alongside shifted valued modular lattices and zonotope support convexity (`FormalMathematics.TensorSpectrum.{EuclideanAsymptoticSpectrum,ModularLatticeCAT0AndScaleSplitting,ScoredExteriorMatroidAndZonotope}`); and (4) sheaf global-section polymorphism closure, Schaefer's six-class `1-in-3-SAT` barrier, the 4-face tetrahedron LP/$\mathbb{Z}/2\mathbb{Z}$ mirage, and Tseitin coboundary odd-charge unsatisfiability vs. spanning-tree local satisfiability (`FormalMathematics.Descent.{SheafCSPCohomologyAndPolymorphismWall,TseitinProofComplexityAndLocalBlindness}`), complemented by hypercontractive erasure-resilience and noncommutative Hermite idempotence-purification laws. Every theorem is strictly stratified by mathematical extent (`law` vs. concrete finite `point` witnesses) and paired with reproducible, Python 3.10-safe exact-rational certification and explicit scope limits.

---

## 1. Introduction and Research Question

### 1.1 The Core Research Question

Modern lower-bound arguments in theoretical computer science and combinatorial optimization share a recurring mathematical failure mode: **a relaxation that is exact locally or asymptotically breaks down under a global algebraic, spectral, or topological constraint**. In practice, informal expositions frequently conflate neighboring bounds—confusing dimension-free margin ceilings with sign-rank thresholds, exact tensor rank with border rank, `CAT(0)` metric comparison inequalities with discrete $\ell_1$ geometry, or real/modulo-2 constraint satisfiability with Boolean global sections.

This manuscript addresses a focused question:

> *How can classical and contemporary obstruction theorems across Boolean Fourier discrepancy, Strassen tensor complexity, non-positively curved metric geometry, and constraint-satisfaction / proof complexity be formalized inside a single zero-`sorry`, Mathlib-only Lean 4 kernel so that every normalization constant, dimension quantifier, proof dependency, and `point`-vs.-`law` scope boundary is machine-checked and auditable?*

### 1.2 Scope and Relationship to Integrated `P07` and Sibling Editions

Within the Open Research Library catalog, integrated report `P07` (`P07_algebraic_polymorphisms_and_tensor_discrepancy.md`) surveys both `formal-mathematics` and `theia-biophysics`. As documented quantitatively in `P07_DIVISION_JUSTIFICATION.md`, the `50` compiled modules across those two repositories partition with **zero cross-group Lean 4 imports and zero cross-group Python imports** into three specialized external manuscripts:

- **`P07A` (this manuscript):** `13` Mathlib-only modules (`374` primary theorems) targeting theoretical computer science, algebraic complexity, metric combinatorics, and interactive theorem proving (`FormalMathematics.{RDT,TensorSpectrum,Descent [CSP/Tseitin],Superposition,Editing}.*`).
- **`P07B` (`P07B_prime_carry_q_deformation_and_mahler_identities.md`):** `32` Mathlib-only modules (`530` primary theorems) covering prime-carry 2-cocycles, polynomial $q$-Frobenius/$q$-Hecke algebra, weighted self-adjoint integer matrices, Blaschke–Landau–Mahler inequalities, and the formal boundary against conditional arithmetic-geometry hypotheses.
- **`P07C` (`P07C_pregenetic_autocatalysis_and_divisive_biophysics.md`):** `5` `ARCHĒ`/`THEIA`-dependent modules (`39` primary theorems, `22` pure-`Fraction` Semantic `C14` v3 demos) covering three-regime pre-genetic heredity reconciliation and exact mass-action divisive biophysics.

Every claim in `P07A` is unconditional inside standard Lean 4 logic (`[propext, Classical.choice, Quot.sound]`, `0 sorry`) and makes **zero** claim of $\mathrm{P} \neq \mathrm{NP}$ separation, asymptotic matrix-multiplication exponent improvements beyond Strassen's $\log_2 7$, or super-polynomial circuit lower bounds beyond the proved algebraic/discrepancy walls.

### 1.3 Summary of Contributions

1. **Normalized Boolean Fourier & Hadamard Discrepancy Library (`§2`):** Formalizes Walsh character orthogonality, Parseval's identity, exact parity $L^2$ error floors, direct orthogonality proofs of Minsky–Papert unbounded-weight threshold-degree walls, Lindsey's rectangle discrepancy bound, Forster's **dimension-free** margin ceiling $\gamma \le 1/\sqrt{N}$ (plus tightness at $d = N$), and exact rank-$r$ Frobenius lower bounds $(N - r)N$ without invoking external SVD libraries.
2. **Strassen 3-Tensor Semiring, Border-Rank Gap, and Two-Error Flattening (`§3`):** Mechanizes the 3-tensor direct-sum / Kronecker semiring, Strassen's explicit 7-product $2 \times 2$ matrix-multiplication decomposition (`0/64` tensor-entry errors) with flattening lower bound $\ge 4$, the exact separation `rank(wTensor3) = 3` vs. `border_rank(wTensor3) <= 2`, and two-error perturbed-identity flattening rank lower bounds alongside dyadic-halving joint convexity.
3. **Metric Non-Embeddability & Shifted Valued Modular Lattices (`§4`):** Proves `CAT(0)` 4-point comparison bounds for inner-product spaces, certifies the exact `1/2`-edge / `1`-diagonal Hamming-square violation (`1 < 2`) yielding non-existence of any isometric `CAT(0)` embedding, rigorously separates the concrete numerical witness `geomMean_cutRank_strictly_superadditive` ($2\sqrt{2} < 3$, `point` extent) from universal lattice/zonotope theorems, and formalizes shifted valued modular lattices and zonotope support-function convexity.
4. **Sheaf Polymorphism Closure, Schaefer `1-in-3-SAT` Barrier, Tetrahedron Mirage, and Tseitin Blindness (`§5`):** Proves polymorphism lifting to global solution sheaves, universal refutation of all six Schaefer polymorphism classes by `1-in-3-SAT`, the 4-face tetrahedron real LP ($x_v = 1/3$) and $\mathbb{Z}/2\mathbb{Z}$ ($x = (1,1,1,1)$) mirages vs. integer/Boolean unsatisfiability ($3\sum x_v = 4$), and Tseitin coboundary odd-charge UNSAT vs. rooted spanning-tree local satisfiability—plus companion algebraic-coding erasure-resilience and noncommutative Hermite idempotence-purification laws.

---

## 2. Boolean Fourier Orthogonality, Minsky–Papert Walls, Lindsey Discrepancy, and Forster's Ceiling

### 2.1 Conventions and Unnormalized-to-Expectation Bridge

In `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall`, the $n$-dimensional Boolean cube is represented as `BoolCube n := Fin n → Fin 2` with cardinality $|\text{BoolCube } n| = N = 2^n$ (`card_boolCube`). For each subset $S \subseteq \mathrm{Fin} n$, the Walsh character $\chi_S : \text{BoolCube } n \to \mathbb{R}$ is defined by

$$\chi_S(x) := \prod_{i \in S} (-1)^{x_i} \in \{-1, +1\},$$

with full parity $\chi_{\text{all}}(x) := \chi_{\text{univ}}(x) = \prod_{i=0}^{n-1} (-1)^{x_i}$. All inner-product and Parseval identities are formalized over unnormalized cube sums $\sum_{x \in \{0,1\}^n}$; dividing both sides by $N = 2^n$ converts identically to uniform expectation notation $\mathbb{E}_{x \sim \{0,1\}^n}[\cdot]$. The $N \times N$ Walsh–Hadamard matrix $H_n$ is defined by $H_n(x, y) := (-1)^{\sum_i x_i y_i} \in \{-1, +1\}$, satisfying symmetry $H_n^\top = H_n$ and orthogonality $H_n^2 = N I_N$ (`FormalMathematics.RDT.BooleanHadamardDiscrepancyAndMarginWalls.hadamardMat_orthogonality`).

### 2.2 Walsh–Fourier Parity Orthogonality and Direct Minsky–Papert Sign Walls

**Theorem 2.1 (Walsh Orthogonality, Parseval, and Exact Low-Degree Parity $L^2$ Floor).**
*Lean 4 Anchors:* `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.walshChar_orthogonality`, `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.walshChar_parseval`, `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.low_degree_orthogonal_to_parity`, `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.low_degree_parity_exact_l2_identity`, `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.low_degree_parity_l2_floor`.

1. For any subsets $S, T \subseteq \mathrm{Fin} n$,
   $$\sum_{x \in \{0,1\}^n} \chi_S(x) \chi_T(x) = \begin{cases} 2^n & \text{if } S = T, \\ 0 & \text{if } S \neq T. \end{cases}$$
2. For any real multilinear expansion $P(x) = \sum_{S \subseteq \mathrm{Fin} n} c_S \chi_S(x)$, Parseval's identity holds: $\sum_x P(x)^2 = 2^n \sum_S c_S^2$.
3. Whenever the top-degree parity coefficient vanishes ($c_{\text{univ}} = 0$, which holds in particular for every multilinear polynomial of degree strictly less than $n$), $P$ is strictly orthogonal to full parity (`low_degree_orthogonal_to_parity`):
   $$\sum_{x \in \{0,1\}^n} \chi_{\text{all}}(x) P(x) = 0.$$
   Expanding $(P(x) - \chi_{\text{all}}(x))^2 = P(x)^2 - 2\chi_{\text{all}}(x)P(x) + 1$ and dividing by $2^n$ yields the exact Pythagorean identity and $L^2$ approximation floor:
   $$\mathbb{E}_{x \in \{0,1\}^n}\!\left[\bigl(P(x) - \chi_{\text{all}}(x)\bigr)^2\right] = 1 + \mathbb{E}_x\bigl[P(x)^2\bigr] \ge 1.$$

*Proof structure in Lean:* Bit-flip involution on any index $j \in S \triangle T$ pairs every $x \in \text{BoolCube } n$ with $x \oplus e_j$, inverting $\chi_S(x)\chi_T(x)$ while fixing all other coordinates, so the sum vanishes identically whenever $S \neq T$.

**Theorem 2.2 (Unbounded-Weight Minsky–Papert Parity Sign Walls & Univariate Alternation Core).**
*Lean 4 Anchors:* `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.minsky_papert_parity_unbounded_weight_degree_wall`, `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.minsky_papert_parity_weak_sign_wall`, `FormalMathematics.RDT.BooleanThresholdDegreeAndFourierWall.polynomial_sign_alternations_degree_lower_bound`.

1. **Strict & Weak Sign-Representation Walls:** If $P(x) = \sum_S c_S \chi_S(x)$ has $c_{\text{univ}} = 0$ (arbitrary unbounded real coefficients on all lower-order monomials), then:
   - It is impossible for $\chi_{\text{all}}(x) P(x) > 0$ to hold for all $x \in \{0,1\}^n$ (`minsky_papert_parity_unbounded_weight_degree_wall`).
   - Even weak sign representation—$\chi_{\text{all}}(x) P(x) \ge 0$ for all $x$ with at least one strict inequality $\chi_{\text{all}}(x_0) P(x_0) > 0$—is impossible (`minsky_papert_parity_weak_sign_wall`).
2. **Proof Architecture Precision:** In Lean, both sign walls follow **directly from character orthogonality** (`low_degree_orthogonal_to_parity`): summing a nonnegative function with at least one strictly positive term over `BoolCube n` gives $0 < \sum_x \chi_{\text{all}}(x) P(x) = 0$, a contradiction. Separately, `polynomial_sign_alternations_degree_lower_bound` formalizes the univariate intermediate-value and root-factorization core ($k$ strict sign alternations along $t_0 < t_1 < \dots < t_k \implies k \le \mathrm{natDegree}(P)$ for any nonzero $P \in \mathbb{R}[X]$) used in classical Minsky–Papert symmetrization arguments for general symmetric Boolean functions; no separate Boolean symmetrization map is required or invoked for parity itself.

### 2.3 Lindsey Rectangle Discrepancy, Forster's Dimension-Free Margin Ceiling, and Low-Rank Frobenius Floors

**Theorem 2.3 (Lindsey Discrepancy, Monochromatic Cover, Dimension-Free Forster Ceiling, and Frobenius Floor).**
*Lean 4 Anchors:* `FormalMathematics.RDT.BooleanHadamardDiscrepancyAndMarginWalls.lindsey_hadamard_rectangle_discrepancy`, `FormalMathematics.RDT.BooleanHadamardDiscrepancyAndMarginWalls.monochromatic_rectangle_area_le`, `FormalMathematics.RDT.BooleanHadamardDiscrepancyAndMarginWalls.monochromatic_rectangle_cover_lower_bound`, `FormalMathematics.RDT.BooleanHadamardDiscrepancyAndMarginWalls.forster_hadamard_margin_ceiling`, `FormalMathematics.RDT.BooleanHadamardDiscrepancyAndMarginWalls.forster_hadamard_margin_tight`, `FormalMathematics.RDT.BooleanHadamardDiscrepancyAndMarginWalls.hadamard_low_rank_attention_frobenius_floor`.

Let $N = 2^n$ and $H_n \in \{-1, +1\}^{N \times N}$ be the Walsh–Hadamard matrix.

1. **Lindsey's Lemma & Monochromatic Rectangles:** For any subsets $A, B \subseteq \text{BoolCube } n$, Cauchy–Schwarz together with $H_n^\top H_n = N I_N$ gives
   $$\left|\sum_{x \in A} \sum_{y \in B} H_n(x, y)\right| \le \sqrt{N |A| |B|}.$$
   If $H_n$ is constant on $A \times B$, then $|A||B| \le \sqrt{N|A||B|}$, forcing $|A||B| \le N$ (`monochromatic_rectangle_area_le`). Covering all $N^2$ entries of $H_n$ by monochromatic rectangles therefore requires at least $N$ rectangles (`monochromatic_rectangle_cover_lower_bound`).
2. **Forster's Dimension-Free Margin Ceiling (Exact Statement):** For **every** embedding dimension $d \in \mathbb{N}$ and **every** family of unit vectors $u_x, v_y \in \mathbb{R}^d$ ($\|u_x\|_2 = \|v_y\|_2 = 1$) realizing the sign pattern of $H_n$ with margin $\gamma := \min_{x, y} H_n(x, y) \langle u_x, v_y \rangle \ge 0$, `forster_hadamard_margin_ceiling` proves the **dimension-free** inequality:
   $$\gamma^2 \le \frac{1}{2^n} \qquad \Longleftrightarrow \qquad \gamma \le \frac{1}{\sqrt{N}} = 2^{-n/2} \qquad (\forall d \in \mathbb{N}).$$
   *Derivation:* By Cauchy–Schwarz on the Frobenius inner product between $H_n$ and the Gram matrix $G_{xy} = \langle u_x, v_y \rangle$,
   $$\gamma N^2 \le \sum_{x, y} H_n(x, y) \langle u_x, v_y \rangle = \sum_{k=1}^d \langle \tilde{u}_k, H_n \tilde{v}_k \rangle \le \sum_{k=1}^d \|\tilde{u}_k\|_2 \|H_n \tilde{v}_k\|_2 = \sqrt{N} \sum_{k=1}^d \|\tilde{u}_k\|_2 \|\tilde{v}_k\|_2 \le \sqrt{N} \cdot N = N^{3/2},$$
   because $\|H_n w\|_2 = \sqrt{N}\|w\|_2$ and $\sum_k \|\tilde{u}_k\|_2^2 = \sum_x \|u_x\|_2^2 = N$. Dividing by $N^2$ yields $\gamma \le N^{-1/2}$ independently of $d$. Conversely, `forster_hadamard_margin_tight` attains $\gamma = 1/\sqrt{N}$ tightly at $d = N = 2^n$ via $u_x = e_x$ and $v_y = N^{-1/2} H_n(\cdot, y)$.
3. **Distinction Between Dimension-Free Margin Ceiling and Sign-Rank / Low-Rank Frobenius Floors:** A common pitfall is conflating Forster's margin ceiling $1/\sqrt{N}$ with either $\sqrt{d/N}$ (which falsely claims $\gamma = 1$ at $d = N$) or Forster's sign-rank threshold $\mathrm{sr}(H_n) \ge \sqrt{N}$ (Forster 2002), which implies that embeddings of dimension $d < \sqrt{N}$ cannot achieve *any* positive margin $\gamma > 0$. Separately, for any real matrix $M \in \mathbb{R}^{N \times N}$ of rank at most $r \le N$, finite-dimensional Bessel's inequality on the $(N - r)$-dimensional orthogonal complement of $\mathrm{row}(M)$ proves the exact Frobenius approximation floor (`hadamard_low_rank_attention_frobenius_floor`, proved without external SVD):
   $$\|H_n - M\|_F^2 \ge (N - r) N, \qquad \frac{\|H_n - M\|_F}{\|H_n\|_F} \ge \sqrt{1 - \frac{r}{N}}.$$

| Cube Dim $n$ | Matrix Size $N = 2^n$ | Dimension-Free Margin Ceiling $\gamma \le 1/\sqrt{N}$ (Tight at $d=N$) | Max Monochromatic Rect. Area $\le N$ | Approx. Rank $r$ | Sign-Rank Status ($\mathrm{sr}(H_n) \ge \sqrt{N}$) | Low-Rank Frobenius Floor $(N-r)N$ | Relative $L^2$ Error Floor $\sqrt{1 - r/N}$ |
|---:|---:|---:|---:|---:|---|---:|---:|
| $2$ | $4$ | $1/2$ (`0.5000`) | $4$ | $1$ | $r = 1 < \sqrt{4} = 2$ (no $\gamma > 0$) | $12$ | $\sqrt{3}/2$ (`0.8660`) |
| $3$ | $8$ | $1/\sqrt{8}$ (`0.3536`) | $8$ | $2$ | $r = 2 < \sqrt{8} \approx 2.83$ (no $\gamma > 0$) | $48$ | $\sqrt{3}/2$ (`0.8660`) |
| $4$ | $16$ | $1/4$ (`0.2500`) | $16$ | $4$ | $r = 4 = \sqrt{16}$ (sign-rank threshold) | $192$ | $\sqrt{3}/2$ (`0.8660`) |
| $4$ | $16$ | $1/4$ (`0.2500`) | $16$ | $1$ | $r = 1 < \sqrt{16} = 4$ (no $\gamma > 0$) | $240$ | $\sqrt{15}/4$ (`0.9682`) |
| $6$ | $64$ | $1/8$ (`0.1250`) | $64$ | $4$ | $r = 4 < \sqrt{64} = 8$ (no $\gamma > 0$) | $3{,}840$ | $\sqrt{15}/4$ (`0.9682`) |

---

## 3. Strassen's 3-Tensor Semiring, Border-Rank Separation, and Two-Error Flattening

### 3.1 The 3-Tensor Semiring and Asymptotic Spectral Bounds

`FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank` formalizes finite 3-tensors $T : \mathrm{Fin} d_1 \to \mathrm{Fin} d_2 \to \mathrm{Fin} d_3 \to \mathbb{R}$ equipped with direct sum $\oplus$ (`directSum3`), Kronecker product $\otimes$ (`kronecker3`), Kronecker powers $T^{\otimes k}$ (`tensorPow3`), diagonal unit tensors $\langle r \rangle$ (`diagTensor3 r`), and local linear restriction $T' \le T$ (`LocalRestrict3`).

**Theorem 3.1 (Tensor Rank Subadditivity, Submultiplicativity, and Spectral Lower Bounds).**
*Lean 4 Anchors:* `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.applyLocal3_diagTensor3`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.directSum3_rank_subadditive`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.kronecker3_rank_submultiplicative`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.StrassenSpectralPoint.le_of_rank`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.StrassenSpectralPoint.le_rpow_of_tensorPow_rank`.

1. Tensor rank (minimum $R$ such that $T \le \langle R \rangle$) is subadditive under direct sum and submultiplicative under Kronecker product: $R(T_1 \oplus T_2) \le R(T_1) + R(T_2)$ and $R(T_1 \otimes T_2) \le R(T_1) R(T_2)$.
2. For every Strassen spectral point $\phi \in \Delta(\mathcal{T})$ (a monotone semiring homomorphism $\phi(T_1 \oplus T_2) = \phi(T_1) + \phi(T_2)$, $\phi(T_1 \otimes T_2) = \phi(T_1)\phi(T_2)$, $\phi(\langle r \rangle) = r$) and every integer $k \ge 1$, if $T^{\otimes k} \le \langle R \rangle$, then
   $$\phi(T)^k \le R \qquad \Longrightarrow \qquad \phi(T) \le R^{1/k}.$$
   Taking the infimum over $k \ge 1$ bounds every spectral point below the asymptotic rank $\tilde{R}(T) := \inf_k R(T^{\otimes k})^{1/k}$ (Strassen 1988).

### 3.2 Strassen's Rank-7 $2 \times 2$ Matrix Multiplication and the `W`-Tensor Border-Rank Gap

**Theorem 3.2 (Strassen Rank-7 Upper Bound & Flattening Lower Bound — Concrete `point` Witness + Power Law).**
*Lean 4 Anchors:* `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.strassen_matMul2_rank_le_seven`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.matMulTensor2_rank_ge_four`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.strassen_2x2_rank7_and_flattening_lower_bound`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.strassen_subcubic_power_law`.

Encoding $2 \times 2$ matrix multiplication as the $4 \times 4 \times 4$ structure tensor `matMulTensor2` (`64` entries, with $(a, b, c) \mapsto 1$ iff matrix indices match $A_{ij} B_{jk} = C_{ik}$):
- Strassen's seven-product bilinear algorithm (Strassen 1969) exhibits an explicit rank-7 restriction `matMulTensor2 <= diagTensor3 7` (`strassen_matMul2_rank_le_seven`, verified across all $64$ entries with `0/64` residuals).
- Matricizing (flattening) `matMulTensor2` along any mode yields the $4 \times 4$ identity block on the $4$-dimensional matrix space, forcing `R(matMulTensor2) >= 4` (`matMulTensor2_rank_ge_four`).
- Kronecker powering `matMulTensor2` $k$ times produces $2^k \times 2^k$ matrix multiplication of rank at most $7^k$ (`strassen_subcubic_power_law`), establishing $\omega \le \log_2 7 \approx 2.8074$.

*(Extent note: `strassen_matMul2_rank_le_seven` and `matMulTensor2_rank_ge_four` are zero-parameter concrete witnesses for $2 \times 2$ multiplication — `extent = "point"` — while `strassen_subcubic_power_law` quantifies universally over all powers $k \in \mathbb{N}$ — `extent = "law"`.)*

**Theorem 3.3 (Exact Rank vs. Border Rank Separation on `wTensor3` — Non-Lower-Semicontinuity of Tensor Rank).**
*Lean 4 Anchors:* `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.wTensor3_rank_le_three`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.wTensor3_not_rank_two`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.wBorderApprox_rank_le_two`, `FormalMathematics.TensorSpectrum.StrassenComplexityAndBorderRank.wTensor3_border_rank2_degeneration`.

Define the $2 \times 2 \times 2$ `W`-tensor $W := e_0 \otimes e_0 \otimes e_1 + e_0 \otimes e_1 \otimes e_0 + e_1 \otimes e_0 \otimes e_0$.
1. **Exact Rank Is Strictly $3$:** $W$ visibly sums $3$ rank-$1$ terms (`wTensor3_rank_le_three`), and `wTensor3_not_rank_two` proves strictly that no decomposition of length $2$ exists. *Proof sketch:* The two mode-$3$ slices of $W$ are $M_0 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ (invertible, rank $2$) and $M_1 = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ (rank $1$). If $W$ had rank $2$, then both slices would be linear combinations of the same two rank-$1$ matrices $u_1 v_1^\top, u_2 v_2^\top$, forcing $M_0^{-1} M_1 = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ to be diagonalizable—contradicting its nonzero nilpotency!
2. **Border Rank Is at Most $2$:** For every $\varepsilon \neq 0$, the explicit rank-$2$ tensor
   $$W(\varepsilon) := \frac{1}{\varepsilon}\bigl((e_0 + \varepsilon e_1)^{\otimes 3} - e_0^{\otimes 3}\bigr) = W + \varepsilon (e_0 \otimes e_1 \otimes e_1 + e_1 \otimes e_0 \otimes e_1 + e_1 \otimes e_1 \otimes e_0) + \varepsilon^2 (e_1 \otimes e_1 \otimes e_1)$$
   has rank at most $2$ (`wBorderApprox_rank_le_two`) and converges entrywise to $W$ as $\varepsilon \to 0$ (`wTensor3_border_rank2_degeneration`). Thus exact tensor rank jumps discontinuously from $2$ to $3$ in the limit!

### 3.3 Two-Error Identity Flattening and Dyadic-Halving Joint Convexity

Beyond exact decompositions, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity` formalizes quantitative stability of rank lower bounds under simultaneous sparse/low-rank integer, $q$-divisible, and small Frobenius perturbations:

**Theorem 3.4 (Two-Error Perturbed-Identity Flattening & All-Leg Dyadic-Halving Convexity).**
*Lean 4 Anchors:* `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.two_error_perturbed_identity_rank_ge`, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.det_add_eq_sum_subsets`, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.two_error_minor_divisibility_lower_bound`, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.hadamard_frob_det_upper_bound`, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.two_error_flattening_rank_lower_bound`, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.dyadic_halving_step`, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.dyadic_halving_limit`, `FormalMathematics.TensorSpectrum.TwoErrorFlatteningAndPlanarConvexity.all_leg_joint_convexity_of_halving`.

1. **Perturbed-Identity Rank Floor (`two_error_perturbed_identity_rank_ge`):** If $E_0 \in \mathbb{R}^{r \times r}$ satisfies $\|E_0\|_F^2 \le \varepsilon^2 r$ with $0 \le \varepsilon < 1$, then any matrix $I_r - E_0$ has rank at least $(1 - \varepsilon^2) r$.
2. **Two-Error Divisibility + Hadamard Flattening Bound (`two_error_flattening_rank_lower_bound`):** Suppose $I_r = Z_0 + G_0 + E_0$ where $Z_0$ has integer entries of rank at most $R$, $G_0$ is divisible by an integer modulus $q \ge 1$ (scaled by denominator $b$), and $\|E_0\|_F^2 \le \varepsilon^2 r$. Expanding $\det(Z_{\text{sub}} + G_{\text{sub}})$ over all subsets of rows (`det_add_eq_sum_subsets`) shows that any subset selecting more than $R$ rows from $Z_{\text{sub}}$ has vanishing determinant (`det_eq_zero_of_subset_rows_rank_lt`), forcing $q^{s - R}$ divisibility on every nonzero $s \times s$ minor (`two_error_minor_divisibility_lower_bound`). Comparing this arithmetic lower bound against the Frobenius–Hadamard upper bound $|\det M|^2 \le (\|M\|_F^2 / s)^s$ (`hadamard_frob_det_upper_bound`) forces a quantitative rank floor on $Z_0$.
3. **Dyadic-Halving Joint Convexity (`dyadic_halving_step`, `dyadic_halving_limit`, `all_leg_joint_convexity_of_halving`):** Any real-valued functional $P : E^h \to \mathbb{R}$ satisfying a one-step halving bound with slack $(\gamma / 2^n)\Delta$ along convex combinations $(1 - \alpha)a + \alpha b$ converges in the limit $n \to \infty$ to exact all-leg joint convexity on $E^h$.

---

## 4. Metric Non-Embeddability (`CAT(0)` Obstruction), Valued Modular Lattices, and Zonotopes

### 4.1 The `CAT(0)` 4-Point Inequality and Non-Embeddability of the Hamming Square

Non-positively curved (`CAT(0)`) metric spaces (Bridson & Haefliger 1999) admit unique geodesic barycenters and strong convexity properties that have been proposed as geometric tools in Euclidean asymptotic tensor spectra. `FormalMathematics.TensorSpectrum.EuclideanAsymptoticSpectrum` formalizes `CAT0Space` directly in Lean 4 and establishes an exact finite-metric obstruction:

**Theorem 4.1 (`CAT(0)` 4-Point Comparison Inequality & Non-Embeddability of the Hamming Square).**
*Lean 4 Anchors:* `FormalMathematics.TensorSpectrum.EuclideanAsymptoticSpectrum.innerProductSpace_cat0`, `FormalMathematics.TensorSpectrum.EuclideanAsymptoticSpectrum.cat0_squared_midpoint`, `FormalMathematics.TensorSpectrum.EuclideanAsymptoticSpectrum.cat0_four_point_inequality`, `FormalMathematics.TensorSpectrum.EuclideanAsymptoticSpectrum.hamming_square_violates_cat0_fourPoint`, `FormalMathematics.TensorSpectrum.EuclideanAsymptoticSpectrum.not_exists_cat0_isometric_hamming_square`.

1. **Universal `CAT(0)` 4-Point Comparison (`cat0_four_point_inequality`):** Every real inner-product space is `CAT(0)` (`innerProductSpace_cat0`), and every `CAT(0)` space $(X, d)$ satisfies the 4-point squared-distance inequality for all $a, b, c, d \in X$:
   $$d(a, c)^2 + d(b, d)^2 \le d(a, b)^2 + d(b, c)^2 + d(c, d)^2 + d(d, a)^2.$$
2. **Exact Lean Normalization on the Hamming Square (`hammingSquareDist`):** Equip the 4-point discrete square $\{00, 01, 10, 11\}$ with normalized $\ell_1$ Hamming distance `hammingSquareDist`: adjacent edges have length **$1/2$** and opposite diagonals have length **$1$**. Substituting $(a, b, c, d) = (00, 01, 11, 10)$ gives:
   $$d(00, 11)^2 + d(01, 10)^2 = 1^2 + 1^2 = 2 \;\;>\;\; \left(\frac{1}{2}\right)^2 + \left(\frac{1}{2}\right)^2 + \left(\frac{1}{2}\right)^2 + \left(\frac{1}{2}\right)^2 = 1.$$
   `hamming_square_violates_cat0_fourPoint` certifies this strict arithmetic violation (`1 < 2`, `extent = "point"`), and `not_exists_cat0_isometric_hamming_square` concludes universally that **no `CAT(0)` space admits an isometric embedding of `hammingSquareDist`**!

*(Honest Scope Note on `geomMean_cutRank_strictly_superadditive`:* In `EuclideanAsymptoticSpectrum.lean`, the declaration `geomMean_cutRank_strictly_superadditive` proves the concrete real inequality $\sqrt{2 \cdot 1} + \sqrt{1 \cdot 2} < \sqrt{3 \cdot 3}$, i.e., $2\sqrt{2} < 3$. Although motivated by why geometric means of bipartition cut-ranks fail subadditivity under tensor direct sums, the Lean statement itself contains zero tensor or cut-rank definitions and is strictly a `point`-extent numerical witness—never presented here as a universal cut-rank theorem.)*

### 4.2 Shifted Valued Modular Lattices, Zonotope Convexity, and Exterior CAR Algebras

Three sibling modules in `FormalMathematics.TensorSpectrum.*` expand the metric and exterior-algebraic toolkit (`124` additional universal `law` theorems):

1. **Shifted Valued Modular Lattices (`FormalMathematics.TensorSpectrum.ModularLatticeCAT0AndScaleSplitting`):** Introduces `ShiftedValuedModularLattice L` equipped with an order-preserving $\mathbb{Z}$-shift automorphism (`shift_sup`, `shift_inf`, `shift_le_iff`) and valuation $v : L \to \mathbb{R}$. For the directed tail functional `tailF S A C k`, Lean proves nonnegativity (`tailF_nonneg`), antitonicity in $k$ (`tailF_antitone`), exact reflection antisymmetry `tailF S A C k - tailF S C A (-k) = S.v C - S.v A - k` (`tailF_reflection`), and the directed triangle inequality `tailF S A E (s + t) <= tailF S A C s + tailF S C E t` (`tailF_directed_triangle`).
2. **Zonotope Support Convexity (`FormalMathematics.TensorSpectrum.ScoredExteriorMatroidAndZonotope`):** Proves `segZonotope_add_min_convexOn`, `symZonotope_add_min_convexOn`, and `symZonotope_inner_min_convexOn` establishing global convexity on `Set.univ` of infimal zonotope support functionals over finite linear families in real vector and inner-product spaces, alongside `ExteriorCancellationSensitivity` (`10` theorems) and `RepeatedBlockBypassAndLocalSlab` (`34` theorems).
3. **Exterior CAR Anticommutation (`EuclideanAsymptoticSpectrum`):** Formalizes canonical anticommutation relations over arbitrary commutative rings alongside `six_party_cat0_energy_saving` (acknowledging the classical `CAT(0)` metric theory of Bridson & Haefliger 1999 and finite-dimensional Euclidean asymptotic-spectrum constructions noted in the Lean module header).

---

## 5. Constraint Satisfaction, Tetrahedron Mirages, Tseitin Blindness, and Algebraic Companions

### 5.1 Sheaf Global Sections and Schaefer's Six-Class `1-in-3-SAT` Barrier

`FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall` models a constraint satisfaction instance as a finite relational hypergraph whose global solutions form the sheaf of global sections `globalSections`. A $k$-ary operation $f : D^k \to D$ is a *polymorphism* of a relation $R \subseteq D^r$ if applying $f$ coordinatewise to any $k$ tuples in $R$ produces a tuple in $R$.

**Theorem 5.1 (Polymorphism Lifting, 3-XOR Mal'tsev Closure, and Schaefer's Complete `1-in-3-SAT` Barrier).**
*Lean 4 Anchors:* `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.globalSections_closed_under_polymorphism`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.twoSat_globalSections_closed_under_maj3`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.parity3Rel_closed_under_maltsev3`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.parity3_globalSections_closed_under_maltsev3`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.oneInThree_not_const_false`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.oneInThree_not_const_true`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.oneInThree_refutes_and`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.oneInThree_refutes_or`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.oneInThree_refutes_majority`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.oneInThree_refutes_maltsev`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.oneInThree_complete_schaefer_barrier`.

1. **Global Lifting (`globalSections_closed_under_polymorphism`):** If every local constraint relation of a CSP instance is invariant under $f$, then the global solution set is closed under coordinatewise application of $f$. In particular, 2-SAT global sections are closed under ternary majority (`twoSat_globalSections_closed_under_maj3`), and 3-XOR global sections are closed under the ternary affine Mal'tsev operation $a \oplus b \oplus c$ (`parity3_globalSections_closed_under_maltsev3`).
2. **Complete Six-Class Refutation (`oneInThree_complete_schaefer_barrier`):** For the ternary Boolean relation $R_{\text{1-in-3}} := \{(1, 0, 0), (0, 1, 0), (0, 0, 1)\}$, Lean proves universally that $R_{\text{1-in-3}}$ admits **none** of Schaefer's six tractable polymorphism classes (Schaefer 1978; Zhuk 2020):
   - Neither constant `false` (`(0,0,0) ∉ R`) nor constant `true` (`(1,1,1) ∉ R`);
   - Neither binary `AND` (`(1,0,0) ∧ (0,1,0) = (0,0,0) ∉ R`) nor binary `OR` (`(1,0,0) ∨ (0,1,0) = (1,1,0) ∉ R`);
   - **No** ternary majority operation `IsMajorityOp m` (applying `m` to the three distinct tuples `(1,0,0), (0,1,0), (0,0,1)` yields `(0,0,0) ∉ R`);
   - **No** ternary Mal'tsev operation `IsMaltsevOp p` (applying `p` to `(1,0,0), (0,1,0), (0,1,0)` vs. `(0,0,1)` forces an illegal tuple outside $R_{\text{1-in-3}}$).

### 5.2 The Four-Face Tetrahedron `1-in-3-SAT` LP & $\mathbb{Z}/2\mathbb{Z}$ Mirage

**Theorem 5.2 (Four-Face Tetrahedron Local/LP/$\mathbb{Z}/2\mathbb{Z}$ Mirages vs. Integer/Boolean Unsatisfiability).**
*Lean 4 Anchors:* `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.tetrahedron_pairwise_2consistent`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.tetrahedron_real_lp_satisfiable`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.tetrahedron_zmod2_satisfiable`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.tetrahedron_int_unsatisfiable`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.tetrahedron_bool_unsatisfiable`, `FormalMathematics.Descent.SheafCSPCohomologyAndPolymorphismWall.tetrahedron_lp_zmod2_mirage_vs_unsat`.

Consider the 4-vertex hypergraph `tetraFaces` on $\{0, 1, 2, 3\}$ whose four hyperedges are the triangular faces $\{0, 1, 2\}$, $\{0, 1, 3\}$, $\{0, 2, 3\}$, and $\{1, 2, 3\}$, each carrying the ternary `1-in-3-SAT` linear equation $x_u + x_v + x_w = 1$:

| Relaxation / Consistency Level | Assignment $x = (x_0, x_1, x_2, x_3)$ | Face Sum $x_u + x_v + x_w$ | Satisfiable? | Lean 4 Theorem |
| :--- | :--- | :--- | :---: | :--- |
| **Pairwise 2-Consistency** | Every 2-vertex restriction extends locally | Matches on each face | **YES** | `tetrahedron_pairwise_2consistent` |
| **Real Linear Programming ($\mathbb{R}^4$)** | $x = (\mathbf{1/3}, \mathbf{1/3}, \mathbf{1/3}, \mathbf{1/3})$ | $1/3 + 1/3 + 1/3 = 1$ | **YES** | `tetrahedron_real_lp_satisfiable` |
| **Linear Algebra over $\mathbb{Z}/2\mathbb{Z}$** | $x = (1, 1, 1, 1) \pmod 2$ | $1 + 1 + 1 \equiv 1 \pmod 2$ | **YES** | `tetrahedron_zmod2_satisfiable` |
| **Integer Solutions ($\mathbb{Z}^4$)** | Sum of 4 faces: $3(x_0 + x_1 + x_2 + x_3) = 4$ | $3 \nmid 4$ | **NO** | `tetrahedron_int_unsatisfiable` |
| **Boolean Global Sections ($\{0, 1\}^4$)** | Subset of $\mathbb{Z}^4$ | Impossible | **NO** | `tetrahedron_bool_unsatisfiable` |

*(Counterexample to casual edge-relaxation intuition: assigning $x_v = 1/2$ fails every face with $3/2 \neq 1$; the true LP mirage lives specifically at $x_v = 1/3$ on the 4 triangular faces.)*

### 5.3 Tseitin Coboundary Parity Cancellation and Spanning-Tree Local Blindness

**Theorem 5.3 (Tseitin Global Odd-Charge Obstruction vs. Proper-Subset Local Satisfiability).**
*Lean 4 Anchors:* `FormalMathematics.Descent.TseitinProofComplexityAndLocalBlindness.tseitin_coboundary_sum_zero`, `FormalMathematics.Descent.TseitinProofComplexityAndLocalBlindness.tseitin_odd_charge_unsat`, `FormalMathematics.Descent.TseitinProofComplexityAndLocalBlindness.tseitin_spanning_tree_delete_root_satisfiable`, `FormalMathematics.Descent.TseitinProofComplexityAndLocalBlindness.tseitin_proper_subset_satisfiable`.

For any finite undirected graph $G = (V, E)$ with edge assignment $x : E \to \mathbb{Z}/2\mathbb{Z}$ and vertex charges $\sigma : V \to \mathbb{Z}/2\mathbb{Z}$, define the coboundary parity $(\delta x)_v := \sum_{e \ni v} x(e) \pmod 2$ (Tseitin 1968; Urquhart 1987).
1. **Global Parity Cancellation (`tseitin_coboundary_sum_zero`, `tseitin_odd_charge_unsat`):** Because every edge $e = \{u, v\}$ is incident to exactly two vertices, $\sum_{v \in V} (\delta x)_v = 2 \sum_{e \in E} x(e) \equiv 0 \pmod 2$. Hence any charge assignment with odd total parity $\sum_{v \in V} \sigma(v) = 1 \pmod 2$ has no global solution.
2. **Rooted Spanning-Tree Leaf-Peeling (`tseitin_spanning_tree_delete_root_satisfiable`, `tseitin_proper_subset_satisfiable`):** On any connected finite graph equipped with a rooted spanning tree, deleting any single root vertex $r$ leaves an acyclic tree whose constraints are **strictly satisfiable** by upward leaf-peeling from leaves to $r$—setting each tree edge to absorb the cumulative charge of its child subtree. Every proper vertex subset is therefore locally blind to the global odd-charge obstruction!

### 5.4 Algebraic-Coding and Operator-Purification Companions (`Superposition`, `Editing`, and Polyhedral Auditors)

Two self-contained Mathlib-only companion modules in `P07A`'s dependency-disjoint slice (`91` universal `law` theorems) reinforce the same algebraic-obstruction discipline:

1. **Hypercontractive Erasure Resilience (`FormalMathematics.Superposition.BCHHypercontractiveErasureResilience`, `34` theorems):** For any real encoding matrix $A \in \mathbb{R}^{\iota \times \kappa}$ satisfying exact frame energy `quadForm A v = |ι| * normSq v` (`FormalMathematics.Superposition.BCHHypercontractiveErasureResilience.quadForm_eq_of_transpose_mul_self`) and 4th-moment hypercontractivity $\sum_i (Av)_i^4 \le C |\iota| \|v\|_2^4$, any erased subset $S \subseteq \iota$ of fraction $|S| \le c |\iota|$ captures at most $\sqrt{C c} \cdot |\iota| \|v\|_2^2$ of the energy (`FormalMathematics.Superposition.BCHHypercontractiveErasureResilience.erasure_subset_quadForm_le`), leaving Rayleigh lower bound $(1 - \sqrt{C c}) |\iota|$ on the complement (`FormalMathematics.Superposition.BCHHypercontractiveErasureResilience.erasure_complement_rayleigh_ge`) and guaranteeing exact injectivity on $S^c$ whenever $C c < 1$ (`FormalMathematics.Superposition.BCHHypercontractiveErasureResilience.erasure_complement_injective`).
2. **Noncommutative Hermite Idempotence-Defect Purification (`FormalMathematics.Editing.HermiteIdempotentPurification`, `57` theorems):** For the integer Hermite step polynomials $P_2(X) = 3X^2 - 2X^3$ and $P_3(X) = 10X^3 - 15X^4 + 6X^5$ (and general `hermitePoly k` of degree $\le 2k - 1$), `FormalMathematics.Editing.HermiteIdempotentPurification.noncomm_hermite_idempotence_defect_purification` proves over **every** (possibly noncommutative) unital ring $R$ that there exists $Q \in \mathbb{Z}[X]$ such that
   $$P_k(X)^2 - P_k(X) = (X^2 - X)^k Q(X),$$
   with explicit closed forms `FormalMathematics.Editing.HermiteIdempotentPurification.noncomm_P2_idempotence_defect` ($(X^2 - X)^2 (4(X^2 - X) - 3)$) and `FormalMathematics.Editing.HermiteIdempotentPurification.noncomm_P3_idempotence_defect` ($(X^2 - X)^3 (36(X^2 - X)^2 - 15(X^2 - X) + 10)$)—raising idempotence defects quadratically/cubically without assuming commutativity.
3. **Polyhedral Birkhoff vs. 3D Assignment & CLWE Dual-Distance Python Auditors (`polyhedral_tseitin_and_clwe_cert.py`):** In the companion Python layer, `certify_birkhoff_vs_3d_assignment` contrasts exact Birkhoff–von Neumann integral vertex decomposition in 2D against fractional non-integral extreme points in 3D axial assignment, while `certify_clwe_dual_distance_firewall` inspects dual-lattice Fourier distance floors. We note transparently in §6 that these two Python routines are computational checks whose Pass-3 `FM_CERTIFY_THEOREM_MAP` FQN pointers were flagged for realignment in `v0.1.5` (`B1` hardening) rather than claiming Lean formalizations of Birkhoff's theorem or CLWE hardness inside `FormalMathematics`.

---

## 6. Computational Validation, Extent Stratification, and Reproducibility

### 6.1 Exact-Arithmetic Hardening (`v0.1.3` vs. `v0.1.5` `RD-05`) and Extent Stratification

Honest scientific reporting requires separating **compiled Lean 4 kernel validity** from **Python runtime-wrapper precision**:

1. **Lean 4 Kernel Status (`100%` Machine-Checked):** All `13` modules and `374` primary theorems in `P07A`'s scope compile with `lake build FormalMathematics --wfail`, `0 sorry`, and standard axioms `[propext, Classical.choice, Quot.sound]`.
2. **Extent Stratification (`872` `law` + `32` `point` in `formal-mathematics` `v0.1.5`):** Pass-3 independent audit identified that `formal-mathematics` `v0.1.3` tagged all `904` primary theorems in `public_theorem_index.json` with a blanket `extent = "law"`. In Pass-4 Track `B1` (`formal-mathematics` `v0.1.5`), the deterministic `.olean` `ConstantInfo.type` classifier (`pti_extent_classifier.py`) stratifies all `904` primary theorems into **`872` `law` + `32` `point`** without ever downgrading universally quantified general laws or negated-existential obstructions:
   - **`point`-extent finite concrete witnesses (classified `point` in `v0.1.5`):** e.g., `strassen_matMul2_rank_le_seven`, `wTensor3_not_rank_two`, `hamming_square_violates_cat0_fourPoint`, and `geomMean_cutRank_strictly_superadditive` ($2\sqrt{2} < 3$).
   - **`law`-extent universal & quantified theorems (preserved as `law` in `v0.1.5`):** e.g., `walshChar_orthogonality`, `minsky_papert_parity_unbounded_weight_degree_wall`, `forster_hadamard_margin_ceiling`, `hadamard_low_rank_attention_frobenius_floor`, `StrassenSpectralPoint.le_rpow_of_tensorPow_rank`, `wTensor3_border_rank2_degeneration`, `two_error_flattening_rank_lower_bound`, `not_exists_cat0_isometric_hamming_square`, `globalSections_closed_under_polymorphism`, `oneInThree_complete_schaefer_barrier`, `tetrahedron_lp_zmod2_mirage_vs_unsat`, `tseitin_proper_subset_satisfiable`, `erasure_complement_injective`, and `noncomm_hermite_idempotence_defect_purification`.
3. **Python Exact-Arithmetic Remediation (`RD-05` `v0.1.5` Closed):** Whereas `formal-mathematics` `v0.1.3` used `np.float64` tolerance checks (`1e-11` to `1e-9`) and mis-mapped several `FM_CERTIFY_THEOREM_MAP` entries, `formal-mathematics` `v0.1.5` closes every `P07A` runtime gap across all `57 / 57` certifiers (`47` unconditional `FormalMathematics.*` `"exact"` + `5` `"conditional"` + `3` sibling-anchored cross-package theorems + `2` `"computational_only"`): `csp_polymorphism_and_discrepancy_cert.py` executes exact rational Phase-I Simplex over `Fraction` (`["1/3","1/3","1/3","1/3"]` exact tetrahedron LP witness) plus integer-scaled exact Forster/Lindsey/Frobenius bounds (`0` float tolerance, verified down to `10^-30`); `polyhedral_tseitin_and_clwe_cert.py` uses exact `Fraction` 2-D Birkhoff decomposition (`recon_fro_sq_err_exact == "0"`) and exact $\mathbb{Z}[X]/(\Phi_q(X))$ cyclotomic torus orthogonality while accurately anchoring `certify_birkhoff_vs_3d_assignment` and `certify_clwe_dual_distance_firewall` to their true sibling theorems (`EconomicNetworks...cruseHalfVertex_integrality_gap_eight_lt_nine`, `AtlasWhitebox...clwe_dual_distance_erases_low_degree_moments`); and `two_error_tensor_auditor.py` replaces SVD `rank_tol` and float halving with exact $\mathbb{Q}$-RREF ranks and exact `Fraction` dyadic halving.

### 6.2 Offline Zero-Torch Reproducibility (Python 3.10+ Compatible)

All Lean 4 proofs and executable Python tests run offline with zero `torch` dependency (use `-I -B -O -X utf8` on Python 3.10; `-I -P -B -O -X utf8` on Python 3.11+):

```bash
# 1. Build Lean 4 package (0 sorry, 0 warnings)
# Clone from github.com/OperatorPhoenix/formal-mathematics
cd formal-mathematics
lake build FormalMathematics --wfail

# 2. Install Python package and run P07A verification suites (Python 3.10+ safe)
pip install formal-mathematics
python -I -B -O -X utf8 -m unittest tests/checks/check_csp_sheaf_and_hadamard.py tests/checks/check_two_error_tensor_auditor.py
python -I -B -O -X utf8 -c "import formal_mathematics as fm; print('Certifiers:', len(fm.FM_CERTIFY_THEOREM_MAP))"
```

---

## 7. Verified Primary Literature and Honest Scope Limits

### 7.1 Primary Prior-Art Positioning

Every classical and modern result mechanized in `P07A` is credited directly to its verified primary publication:

- **Boolean Threshold Degree & Discrepancy:** Minsky, M., & Papert, S. (1969), *Perceptrons: An Introduction to Computational Geometry* (MIT Press, ISBN `978-0-262-63022-1`, DOI: `10.7551/mitpress/11301.001.0001`); Lindsey, J. H., II (1964), *Assignment of numbers to vertices*, American Mathematical Monthly 71(5), 508–516 (DOI: `10.1080/00029890.1964.11992272`); Forster, J. (2002), *A linear lower bound on the unbounded error probabilistic communication complexity*, Journal of Computer and System Sciences 65(4), 612–625 (DOI: `10.1016/S0022-0000(02)00019-3`). *Contribution:* Unified Mathlib-only Lean 4 formalizations separating dimension-free margin ceilings ($\gamma \le 1/\sqrt{N}$) from sign-rank thresholds and SVD-free rank-$r$ Frobenius lower bounds.
- **Tensor Rank & Asymptotic Spectrum:** Strassen, V. (1969), *Gaussian elimination is not optimal*, Numerische Mathematik 13(4), 354–356 (DOI: `10.1007/BF02165411`); Strassen, V. (1988), *The asymptotic spectrum of tensors*, Journal für die reine und angewandte Mathematik (Crelle's Journal) 384, 102–152 (DOI: `10.1515/crll.1988.384.102`). *Contribution:* Machine-checked 3-tensor semiring, verified rank-7 $2 \times 2$ decomposition (`0/64` residuals), formal exact-rank `3` vs. border-rank `2` separation on `wTensor3`, and two-error perturbed-identity flattening lower bounds.
- **Non-Positive Curvature (`CAT(0)`):** Bridson, M. R., & Haefliger, A. (1999), *Metric Spaces of Non-Positive Curvature*, Grundlehren der mathematischen Wissenschaften Vol. 319, Springer (ISBN `978-3-540-64324-9`, DOI: `10.1007/978-3-662-12494-9`). *Contribution:* Formalized `CAT(0)` 4-point comparison inequality, isometric non-embeddability of the normalized Hamming square, shifted valued modular lattices, and zonotope support convexity.
- **CSP Polymorphisms & Proof Complexity:** Schaefer, T. J. (1978), *The complexity of satisfiability problems*, Proc. 10th Annual ACM STOC, pp. 216–226 (DOI: `10.1145/800133.804350`); Zhuk, D. (2020), *A proof of the CSP dichotomy conjecture*, Journal of the ACM 67(5), Art. 30, 1–78 (DOI: `10.1145/3402029`); Tseitin, G. S. (1968), *On the complexity of derivation in propositional calculus* (Zap. Nauchn. Sem. LOMI 8, 234–259; English trans. Consultants Bureau, 1970); Urquhart, A. (1987), *Hard examples for resolution*, Journal of the ACM 34(1), 209–219 (DOI: `10.1145/7531.8928`). *Contribution:* Machine-checked universal 6-class Schaefer barrier for `1-in-3-SAT`, explicit 4-face tetrahedron LP/$\mathbb{Z}/2\mathbb{Z}$ mirage vs. integer UNSAT, and rooted spanning-tree leaf-peeling local satisfiability for Tseitin formulas.

### 7.2 Explicit Scope Boundaries and Non-Claims

1. **No Complexity-Class Separations:** Nothing in `P07A` proves $\mathrm{P} \neq \mathrm{NP}$, super-polynomial Boolean circuit lower bounds, or an upper bound on $\omega$ sharper than Strassen's $\log_2 7$.
2. **Concrete Witnesses Stay Scoped to `point`:** Zero-parameter witnesses (`strassen_matMul2_rank_le_seven`, `wTensor3_not_rank_two`, `hamming_square_violates_cat0_fourPoint`, `geomMean_cutRank_strictly_superadditive`, `tetrahedron_*`) are explicitly labeled as finite witnesses rather than asymptotic generalizations.
3. **Minor Lean Binder Hygiene:** As noted in Pass-3 review, `tseitin_spanning_tree_delete_root_satisfiable` retains three benign unused hypotheses (`_hroot`, `_hpos`, `_hinj`) because the induction requires only `hchild`; this weakens nothing in the conclusion.

---

## 8. Conclusion

Separating `P07A` from both prime-carry/$q$-deformation algebra (`P07B`) and divisive biophysics (`P07C`) yields a focused, referee-ready formalization manuscript spanning `13` Mathlib-only Lean 4 modules (`374` primary theorems, `0 sorry`, standard axioms). By unifying Walsh–Hadamard discrepancy, Strassen border-rank separation, `CAT(0)` metric non-embeddability, and Schaefer/Tseitin combinatorial obstructions under exact normalizations and explicit `point`-vs.-`law` extent discipline, `P07A` provides a verified algebraic backbone for complexity-theoretic lower bounds without conflating local relaxations with global realizability.

---

## 9. References

1. Martin R. Bridson, & Andre Haefliger (1999). *Metric Spaces of Non-Positive Curvature*. Grundlehren der mathematischen Wissenschaften, Vol. 319, Springer-Verlag, Berlin. `DOI: 10.1007/978-3-662-12494-9; ISBN: 978-3-540-64324-1`.
2. Jurgen Forster (2002). *A linear lower bound on the unbounded error probabilistic communication complexity*. Journal of Computer and System Sciences, 65(4), 612-625. `DOI: 10.1016/S0022-0000(02)00019-3`.
3. John H. Lindsey II (1964). *Assignment of numbers to vertices*. The American Mathematical Monthly, 71(5), 508-516. `DOI: 10.1080/00029890.1964.11992272`.
4. Marvin Minsky, & Seymour Papert (1969). *Perceptrons: An Introduction to Computational Geometry*. MIT Press, Cambridge, MA. `ISBN: 978-0-262-63022-1; DOI: 10.7551/mitpress/11301.001.0001 (2017 reissue)`.
5. Thomas J. Schaefer (1978). *The complexity of satisfiability problems*. Proceedings of the 10th Annual ACM Symposium on Theory of Computing (STOC '78), pp. 216-226. `DOI: 10.1145/800133.804350`.
6. Volker Strassen (1969). *Gaussian elimination is not optimal*. Numerische Mathematik, 13(4), 354-356. `DOI: 10.1007/BF02165411`.
7. Volker Strassen (1988). *The asymptotic spectrum of tensors*. Journal fur die reine und angewandte Mathematik (Crelle's Journal), 384, 102-152. `DOI: 10.1515/crll.1988.384.102`.
8. Grigori S. Tseitin (1968). *On the complexity of derivation in propositional calculus*. Zapiski Nauchnykh Seminarov LOMI, Vol. 8, pp. 234-259 (1968); English translation in Studies in Constructive Mathematics and Mathematical Logic, Part II, Seminars in Mathematics, V. A. Steklov Mathematical Institute, Leningrad, Vol. 8, Consultants Bureau (1970), pp. 115-125; reprinted in Automation of Reasoning 2, Springer (1983), pp. 466-483. `DOI: 10.1007/978-3-642-81955-1_28 (1983 Springer reprint)`.
9. Alasdair Urquhart (1987). *Hard examples for resolution*. Journal of the ACM (JACM), 34(1), 209-219. `DOI: 10.1145/7531.8928`.
10. Dmitriy Zhuk (2020). *A Proof of the CSP Dichotomy Conjecture*. Journal of the ACM (JACM), 67(5), Article 30, 1-78. `DOI: 10.1145/3402029`.
