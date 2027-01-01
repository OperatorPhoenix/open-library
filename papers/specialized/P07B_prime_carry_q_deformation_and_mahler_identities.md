# P07B — Formalized Prime-Carry Cohomology, Polynomial $q$-Deformation Algebra, Weighted Matrix Congruences, and Blaschke–Landau–Mahler Inequalities in Lean 4

> **Specialized External Edition:** Standalone algebraic-number-theory, $q$-series, and complex polynomial-inequality manuscript derived from Part I of Open Research Library report `P07` (`P07_algebraic_polymorphisms_and_tensor_discrepancy.md`; see `P07_DIVISION_JUSTIFICATION.md` for the 3-way partition into `P07A`, `P07B`, and `P07C`).
> **Owning Package:** `formal-mathematics` (`FormalMathematics.{Numerics,Descent [CyclicCarry*],SelfReference}.*`, Mathlib-only, `external_cone_size = 0`, `github.com/OperatorPhoenix/formal-mathematics`)
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Lean 4 formalizations and Python verifiers under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); manuscript prose under `MITNC-1.1`.
> **Provenance:** Research architecture, theorem selection, and formalization-depth firewall standards were directed by Phoenix; Lean 4 proofs and executable verification routines were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Formalizing ideas drawn from algebraic number theory, $q$-series, and Diophantine geometry inside a proof assistant creates a sharp epistemic hazard: internal file and declaration names frequently echo classical arithmetic-geometry terminology (such as *shtukas*, *Habiro rings*, *Brandt matrices*, *Frey curves*, or *Arakelov slopes*), even when the actual Lean 4 kernel checks elementary polynomial algebra, weighted integer linear algebra, or conditional real-number inequality rearrangements. Without an explicit formalization-depth firewall, readers cannot tell where unconditional machine-checked mathematics ends and conditional Diophantine hypotheses begin.

We present a transparent, zero-`sorry` Lean 4 formalization (`32` indexed Mathlib-only modules + `1` empty relocation stub, `530` primary theorems, standard axioms `[propext, Classical.choice, Quot.sound]`) that isolates the **unconditional algebraic and complex-analytic core** of `FormalMathematics.{Numerics,Descent,SelfReference}.*` while documenting every conditional arithmetic-geometry boundary verbatim. Our unconditional machine-checked contributions span four self-contained domains: (1) **Prime-Carry 2-Cocycles and Non-Splitting Central Extensions** (`CyclicCarryObstruction`, `CyclicCarryGroupExtension`, `AbcNegativeSpaceConstraints`, `BorgerCarryCohomologyAndAbcLattice`), proving that the Fermat quotient $\delta_p(n) = (n - n^p)/p$ obeys an exact carry defect governed by the Witt/Borger 2-cocycle $C_p(a, b) = ((a+b)^p - a^p - b^p)/p$, certifying non-triviality in Mathlib `groupCohomology` (`borgerCarryFactor_not_coboundary`), proving odd-prime factorization $ab(a+b) \mid C_p(a, b)$ with exact $p$-adic valuation conservation (`carryCocycle_odd_prime_prime_pow_iff`), and constructing finite Heisenberg $\mathbb{Z}/p\mathbb{Z}$ central extensions whose every abelian quotient splits while the non-abelian extension does not (`all_abelian_shadows_split`, `nonsplit_with_split_abelian_images`); (2) **Polynomial $q$-Frobenius, $q$-Verschiebung, $q$-Hecke, and $q$-Pochhammer Algebra** (`HabiroQPrismaticAbsoluteShtuka`, `HabiroHeckeCorrespondenceAndPicardParshinLattice`, `HabiroMotivicCohomologyAndGl2Rigidity`, `GaroufalidisScholzeBlochQDilogAndGasbarriMultiPointSlopeEngine`), establishing $q$-Frobenius $\ell^2$ isometry, coprime $U_p$/$V_p$/$T_p^{(k)}$ commutation and prime-square recursion, exact polynomial $H^0$/$H^1$ cocycle rigidity, the $q$-Pochhammer shift difference equation, and the 5-term Steinberg pentagon cocycle; (3) **Weighted Self-Adjoint Integer Matrices and Isotropic Jordan Flags** (`BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine`), proving isotropic Jordan-block criteria modulo $q$, simultaneous isotropic flags for commuting families, and weighted adjugate-trace divisibility over arbitrary commutative rings; and (4) **Blaschke–Landau–Mahler Complex Polynomial Bounds** (`BlaschkeLandauMahler`), proving unit-circle Blaschke reflection isometry, Landau's $L^2$ inequality $M(P)^2 \le \|P\|_2^2$ and $M(P) \le \|P\|_2$, and Vieta's coefficient bound $|a_k| \le \binom{d}{k} M(P)$. Section 6 provides an exhaustive Terminology and Formalization-Depth Firewall Table certifying that **no unconditional proof of the `abc` conjecture, Roth's theorem, Mordell's conjecture, or Arakelov bundle inequalities is claimed**.

---

## 1. Introduction, Research Question, and Terminology Discipline

### 1.1 The Core Research Question

Two opposing errors distort formal mathematics inspired by arithmetic geometry: either dismissing genuine unconditional algebra (such as Witt/Borger carry cocycles, polynomial $q$-Hecke operators, weighted self-adjoint adjugate congruences, and complex Blaschke–Landau–Mahler bounds) because it sits inside a larger exploratory repository, or over-claiming that polynomial/scalar toy models formalize deep geometric objects (such as Drinfeld shtukas, completed Habiro rings $\widehat{\mathbb{Z}[q]}$, quaternion Eichler orders, or Arakelov vector bundles).

This manuscript answers a precise mathematical and methodological question:

> *Which prime-carry cohomological obstructions, polynomial $q$-deformation operator laws, weighted integer-matrix congruences, and Blaschke–Landau–Mahler inequalities are proved unconditionally inside a Mathlib-only Lean 4 kernel (`0 sorry`, standard axioms), and how can we draw a razor-sharp, machine-auditable boundary separating those unconditional results from polynomial/matrix models and conditional Diophantine implication wrappers?*

### 1.2 Three-Tier Formalization-Depth Firewall (Enforced Throughout `P07B`)

Every declaration discussed in this paper is explicitly assigned to one of three non-overlapping tiers:

1. **Tier 1 — Unconditional Classical & Elementary Algebra / Complex Analysis:** Direct, standard-definition formalizations with zero metaphorical naming drift—specifically Mathlib `ℂ[X]` Blaschke–Landau–Mahler theorems (`§5`), `ℤ`/`ZMod p` Fermat-quotient and Witt/Borger 2-cocycle theorems in Mathlib `groupCohomology` (`§2`), Heisenberg $\mathbb{Z}/p\mathbb{Z}$ central extension splitting obstructions (`§2`), and polynomial Wronskian divisibility (`§2`).
2. **Tier 2 — Unconditional Polynomial, Operator, and Integer-Matrix Algebra Carrying Internal Metaphorical Names:** Genuine, non-trivial Lean 4 theorems over $\mathbb{Z}[q]$, $K[X]$, and weighted integer matrices (`§3`–`§4`) whose internal Lean identifiers (`HabiroAbsoluteShtuka`, `qPrimeHecke`, `peterssonInner`, `freyC4/C6/Delta`, `Brandt*`) mirror classical objects without formalizing Drinfeld shtukas, completed Habiro rings $\widehat{\mathbb{Z}[q]}$, modular-form integration over $\Gamma \backslash \mathbb{H}$, Mathlib `WeierstrassCurve`, or quaternion algebras. In this paper, we state the **exact compiled Lean object** first and disclose the internal identifier transparently.
3. **Tier 3 — Conditional Real-Inequality Implication Wrappers (`§6`):** Lean theorems whose conclusions hold strictly conditional on assumed real-number height, slope, or `abc`-type inequalities supplied as explicit hypotheses (`noether_xiao_implies_delta_bound`, `bombieri_belyi_rational_abc_implies_effective_roth`, `HorizontalArakelovShtuka`). These are documented solely as conditional implication boundaries—never as proofs of open conjectures or formalizations of algebraic surfaces or Arakelov bundles.

### 1.3 Relationship to Integrated `P07` and Sibling Editions

As audited in `P07_DIVISION_JUSTIFICATION.md`, integrated Open Library overview `P07` (`P07_algebraic_polymorphisms_and_tensor_discrepancy.md`) spans `50` indexed modules across `formal-mathematics` and `theia-biophysics`. `P07B` extracts the complete `32`-module (`530`-theorem) number-theoretic, $q$-algebraic, and complex-polynomial slice (`Numerics`, `Descent.CyclicCarry*`, `SelfReference`), which has **zero Lean 4 imports and zero Python imports** in common with either `P07A` (Boolean Fourier, Strassen tensor rank, `CAT(0)`, CSP/Tseitin) or `P07C` (three-regime pre-genetic heredity reconciliation separating monomial, hard-clipped, and canonical divisive `ARCHĒ` dynamics alongside exact mass-action divisive biophysics).

---

## 2. Prime-Carry 2-Cocycles, Borger $\delta$-Derivations, and Non-Splitting Heisenberg Extensions

### 2.1 Zero Derivations on $\mathbb{Z}$ vs. Fermat Quotients and the Witt/Borger 2-Cocycle

A classic contrast between polynomial rings $K[X]$ (where the Mason–Stothers theorem follows cleanly from the formal derivative and Wronskian) and the integers $\mathbb{Z}$ is the absence of nontrivial $\mathbb{Z}$-linear derivations on $\mathbb{Z}$. `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints` and `BorgerCarryCohomologyAndAbcLattice` formalize both sides of this contrast unconditionally:

**Theorem 2.1 (Vanishing Integral Derivations, Polynomial Wronskian Divisibility, and the Prime-Carry Defect).**
*Lean 4 Anchors:* `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.int_derivation_eq_zero`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.poly_wronskian_abc_identity`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.poly_pow_dvd_derivative_and_wronskian`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.pDerivation_mul_leibniz`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.pDerivation_add_carry_defect`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.pDerivation_pow_dvd_drop`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.carryCocycle_is_normalized_symm_two_cocycle`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.carryCocycle_mod_p_not_coboundary`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.carryCocycle_archimedean_blowup`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.carryCocycle_three_eq`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.carryCocycle_five_eq`.

1. **No Nonzero Additive Derivations on $\mathbb{Z}$ (`int_derivation_eq_zero`):** Every $\mathbb{Z}$-derivation $D : \mathbb{Z} \to M$ into any $\mathbb{Z}$-module $M$ vanishes identically ($D = 0$). By contrast, in any polynomial ring $K[X]$ with $a + b = c$, the Wronskian $W(a, b) = a b' - a' b$ satisfies $W(a, b) = W(a, c) = W(c, b)$ (`poly_wronskian_abc_identity`), and $f^{e+1} \mid a \implies f^e \mid W(a, b)$ (`poly_pow_dvd_derivative_and_wronskian`).
2. **Fermat Quotient (`pDerivation`) and Witt/Borger Carry 2-Cocycle (`carryCocycle`):** For any prime $p$, Fermat's Little Theorem gives $p \mid (n - n^p)$ and $p \mid ((a + b)^p - a^p - b^p)$ on $\mathbb{Z}$ (`prime_dvd_sub_pow`, `prime_dvd_add_pow_sub`), defining the exact integer Fermat quotient and prime-carry 2-cocycle (Joyal 1985; Borger 2009):
   $$\delta_p(n) := \frac{n - n^p}{p} \in \mathbb{Z}, \qquad C_p(a, b) := \frac{(a + b)^p - a^p - b^p}{p} \in \mathbb{Z}.$$
   Lean proves three exact structural identities unconditionally for every prime $p$ and all $a, b, c \in \mathbb{Z}$:
   - *Twisted multiplicative Leibniz rule (`pDerivation_mul_leibniz`):* $\delta_p(ab) = a^p \delta_p(b) + b^p \delta_p(a) + p\,\delta_p(a)\delta_p(b)$.
   - *Exact additive carry defect (`pDerivation_add_carry_defect`):* $\delta_p(a + b) = \delta_p(a) + \delta_p(b) - C_p(a, b)$.
   - *Prime-power valuation drop (`pDerivation_pow_dvd_drop`):* For $e \ge 2$, $p^e \mid n \implies p^{e-1} \mid \delta_p(n)$.
   - *Normalized symmetric 2-cocycle (`carryCocycle_is_normalized_symm_two_cocycle`):* $C_p(a, 0) = C_p(0, b) = 0$, $C_p(a, b) = C_p(b, a)$, and $C_p(a, b) + C_p(a + b, c) = C_p(b, c) + C_p(a, b + c)$.
3. **Cohomological Non-Triviality Modulo $p$ (`carryCocycle_mod_p_not_coboundary` & `borgerCarryFactor_not_coboundary`):**
   - `carryCocycle_mod_p_well_defined` proves that $C_p(a, b) \bmod p$ depends only on $(a \bmod p, b \bmod p)$, descending to a well-defined map `carryCocycleZMod p : ZMod p → ZMod p → ZMod p`.
   - `FormalMathematics.SelfReference.BorgerCarryCohomologyAndAbcLattice.borgerCarryFactor_isCocycle` and `FormalMathematics.SelfReference.BorgerCarryCohomologyAndAbcLattice.borgerCarryFactor_not_coboundary` lift this map directly into Mathlib's `groupCohomology.IsMulCocycle₂` and prove **`¬ groupCohomology.IsMulCoboundary₂ (borgerCarryFactor p)`** for every prime $p$! *Proof insight:* If $C_p(x, y) \equiv g(x) + g(y) - g(x + y) \pmod p$ for some $g : \mathbb{Z}/p\mathbb{Z} \to \mathbb{Z}/p\mathbb{Z}$, summing over $x = 1, \dots, p - 1$ with $y = 1$ telescopes the coboundary sum to $p\,g(1) = 0 \pmod p$, whereas $\sum_{x=1}^{p-1} C_p(x, 1) \equiv C_p(p - 1, 1) \equiv 1 \pmod p$ (the carry from $(p-1) + 1 = p$!), contradiction!

### 2.2 Exact Odd-Prime Factorization, $p$-Adic Valuation Conservation, and Polynomial `C_3`/`C_5` Weierstrass Identities

**Theorem 2.2 (Odd-Prime $ab(a+b)$ Divisibility, Exact $p$-Adic Valuation Conservation, and Bare Polynomial Identities).**
*Lean 4 Anchors:* `FormalMathematics.SelfReference.BorgerCarryCohomologyAndAbcLattice.carryCocycle_two_eq`, `FormalMathematics.SelfReference.BorgerCarryCohomologyAndAbcLattice.carryCocycle_odd_prime_factor`, `FormalMathematics.SelfReference.BorgerCarryCohomologyAndAbcLattice.carryCocycle_odd_prime_dvd_abc`, `FormalMathematics.SelfReference.BorgerCarryCohomologyAndAbcLattice.carryCocycle_odd_prime_prime_pow_iff`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.frey_jInv_eq_borger_carry_ratio`, `FormalMathematics.SelfReference.AbcNegativeSpaceConstraints.frey_weierstrass_discriminant_identity`.

1. **Small-Prime Closed Forms:** $C_2(a, b) = ab$, $C_3(a, b) = ab(a + b)$, and $C_5(a, b) = ab(a + b)(a^2 + ab + b^2)$.
2. **Universal Odd-Prime Factorization & $p$-Adic Valuation Conservation:** For every odd prime $p \neq 2$, there exists an integer polynomial factor $Q(a, b) \in \mathbb{Z}$ such that
   $$C_p(a, b) = a b (a + b)\, Q(a, b),$$
   and whenever $\gcd(a, b) = 1$ and $p \mid ab(a + b)$, **$p \nmid Q(a, b)$** (`carryCocycle_odd_prime_factor`). Consequently, for every exponent $e \in \mathbb{N}$ (`carryCocycle_odd_prime_prime_pow_iff`),
   $$p^e \mid C_p(a, b) \quad \Longleftrightarrow \quad p^e \mid a b (a + b).$$
   Thus for coprime $a, b$, the carry cocycle $C_p(a, b)$ preserves the exact $p$-adic valuation of the triple product $ab(a+b)$ while simultaneously exhibiting archimedean degree-$p$ growth $a^{p-1} b \le C_p(a, b)$ on $\mathbb{N}$ (`carryCocycle_archimedean_blowup`).
3. **Exact Polynomial Identity for `freyC4`, `freyC6`, `freyDelta` (Tier-2 Scope Disclosure):** Defining bare integer polynomials `freyC4(a, b) := 16(a^2 + ab + b^2)`, `freyC6(a, b) := -32(a - b)(2a + b)(a + 2b)`, and `freyDelta(a, b) := 16 a^2 b^2 (a + b)^2` in $\mathbb{Z}[a, b]$, `frey_jInv_eq_borger_carry_ratio` and `frey_weierstrass_discriminant_identity` verify the exact `ring` identities linking $C_5(a, b)/C_3(a, b) = a^2 + ab + b^2$ to `freyC4^3 / freyDelta` and `freyC4^3 - freyC6^2 = 1728 * freyDelta`. *Transparent scope:* These are exact unconditional polynomial identities in $\mathbb{Z}[a, b]$; they do **not** construct Mathlib `WeierstrassCurve` schemes or invoke modularity.

### 2.3 Non-Splitting Heisenberg $\mathbb{Z}/p\mathbb{Z}$ Extensions With All Abelian Shadows Split

Complementing prime carries on $\mathbb{Z}$, `FormalMathematics.Descent.{CyclicCarryObstruction, CyclicCarryGroupExtension, CyclicGaugeReflection}` (`32` primary theorems) establishes a sharp group-cohomological local-vs.-global obstruction for non-abelian extensions:

**Theorem 2.3 (Cyclic Carry Obstruction & Heisenberg Central Extension Invisible to Every Abelian Quotient).**
*Lean 4 Anchors:* `FormalMathematics.Descent.CyclicCarryObstruction.carry_cocycle`, `FormalMathematics.Descent.CyclicCarryObstruction.neutralizable_iff_root`, `FormalMathematics.Descent.CyclicCarryObstruction.Heisenberg.power_coordinates`, `FormalMathematics.Descent.CyclicCarryObstruction.Heisenberg.pow_prime`, `FormalMathematics.Descent.CyclicCarryObstruction.Heisenberg.all_abelian_shadows_split`, `FormalMathematics.Descent.CyclicCarryGroupExtension.splitting_iff_neutralizable`, `FormalMathematics.Descent.CyclicCarryGroupExtension.generator_power`, `FormalMathematics.Descent.CyclicCarryGroupExtension.nonsplit_with_split_abelian_images`.

For any group $G$, central element $z \in Z(G)$, and modulus $n = m + 2$, the cyclic carry map `carry z i j` ($i, j \in \mathrm{Fin} n$) satisfies the 2-cocycle equation (`carry_cocycle`) and defines a group extension $1 \to G \to \mathrm{Total}(n, z) \to \mathbb{Z}/n\mathbb{Z} \to 1$ (`extension`). Lean proves:
1. The extension splits if and only if $z$ is neutralizable, which holds iff there exists $x \in G$ with $x^{m+2} z = 1$ (`neutralizable_iff_root`, `splitting_iff_neutralizable`).
2. Over the finite Heisenberg group $H(\mathbb{Z}/p\mathbb{Z})$ for any odd prime $p > 2$, exact power coordinates $2(a^n)_t = 2 n a_t + n(n - 1) a_x a_y$ (`power_coordinates`) prove that **every** element has exponent $p$: $a^p = 1$ (`pow_prime`). Hence the nontrivial central unit `centralUnit` ($x = 0, y = 0, t = 1$) cannot satisfy $x^p \cdot \text{centralUnit} = 1$, so the extension fails to split (`¬ Neutralizable p centralUnit`).
3. Yet for **every** abelian group $A$ and **every** homomorphism $\varphi : H(\mathbb{Z}/p\mathbb{Z}) \to A$, `centralUnit` lies in the commutator subgroup and therefore maps to $\varphi(\text{centralUnit}) = 1$ (`map_centralUnit`), forcing **every abelian pushout extension to split** (`all_abelian_shadows_split`, `nonsplit_with_split_abelian_images`)!

---

## 3. Polynomial $q$-Frobenius, $q$-Verschiebung, Coprime $q$-Hecke Algebra, and $q$-Pochhammer Identities

*Tier-2 Naming Firewall:* The modules `HabiroQPrismaticAbsoluteShtuka`, `HabiroHeckeCorrespondenceAndPicardParshinLattice`, `HabiroMotivicCohomologyAndGl2Rigidity`, and `GaroufalidisScholzeBlochQDilogAndGasbarriMultiPointSlopeEngine` contain genuine, non-trivial algebra over polynomial rings $\mathbb{Z}[q]$ and $K[X]$. Throughout this section we state the **exact compiled polynomial and operator definitions**; no completed Habiro ring $\widehat{\mathbb{Z}[q]}$ (Habiro 2004), Drinfeld/Varshavsky shtuka over curves, or analytic modular form over $\mathbb{H}$ is formalized in Lean.

### 3.1 Polynomial $q$-Frobenius, $q$-Verschiebung, and Coprime $q$-Hecke Operators

Define the polynomial $q$-Frobenius endomorphism $\Phi_m(f)(q) := f(q^m)$ (`qFrob m`), the $q$-integer $[n]_q := \sum_{j=0}^{n-1} q^j$ (`qInt n`), the $q$-Verschiebung operator $(U_m f)_k := f_{mk}$ (`qVerschiebung m`), and the weight-$k$ polynomial $q$-Hecke operator (`qPrimeHecke k p`):

$$(T_p^{(k)} f)(q) := (U_p f)(q) + p^{k-1} (\Phi_p f)(q), \qquad \text{so}\quad (T_p^{(k)} f)_n = f_{pn} + \begin{cases} p^{k-1} f_{n/p} & \text{if } p \mid n, \\ 0 & \text{otherwise.} \end{cases}$$

**Theorem 3.1 (Exact Polynomial $q$-Frobenius, $q$-Verschiebung, and Coprime $q$-Hecke Algebra).**
*Lean 4 Anchors:* `FormalMathematics.SelfReference.HabiroQPrismaticAbsoluteShtuka.qFrob_comp`, `FormalMathematics.SelfReference.HabiroQPrismaticAbsoluteShtuka.qFrob_preserves_qPochhammer`, `FormalMathematics.SelfReference.HabiroQPrismaticAbsoluteShtuka.qInt_mul_qFrob`, `FormalMathematics.SelfReference.HabiroQPrismaticAbsoluteShtuka.qInt_prime_pow_eq_frob_orbit`, `FormalMathematics.SelfReference.HabiroQPrismaticAbsoluteShtuka.qFrob_l2_isometry`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qVerschiebung_comp`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qVerschiebung_qFrob_id`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qVerschiebung_qFrob_comm_of_coprime`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qVerschiebung_l1_contraction`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qPrimeHecke_coeff`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qPrimeHecke_comm_of_coprime`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qPrimeHecke_sq_recursion`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.qPrimeHecke_l1_bound`, `FormalMathematics.SelfReference.HabiroHeckeCorrespondenceAndPicardParshinLattice.disjoint_cyclotomic_integral_matrix_realization`.

For all integers $m, n, p, l \ge 1$ and $f \in \mathbb{Z}[q]$:
1. **Multiplicative Semigroup & $\ell^2$ Isometry:** $\Phi_m \circ \Phi_n = \Phi_{mn}$ (`qFrob_comp`), $[m]_q \cdot \Phi_m([n]_q) = [mn]_q$ (`qInt_mul_qFrob`), $[p^e]_q = \prod_{j=0}^{e-1} \Phi_{p^j}([p]_q)$ (`qInt_prime_pow_eq_frob_orbit`), and $\sum_k (\Phi_m f)_k^2 = \sum_k f_k^2$ (`qFrob_l2_isometry`).
2. **Left-Inverse & Coprime Commutation:** $U_m \circ \Phi_m = \mathrm{id}$ (`qVerschiebung_qFrob_id`), $\|U_m f\|_{\ell^1} \le \|f\|_{\ell^1}$ (`qVerschiebung_l1_contraction`), and whenever $\gcd(m, n) = 1$, $U_m \circ \Phi_n = \Phi_n \circ U_m$ (`qVerschiebung_qFrob_comm_of_coprime`).
3. **Coprime $q$-Hecke Commutation, Prime-Square Recursion, and $\ell^1$ Growth:** Whenever $\gcd(p, l) = 1$,
   $$T_p^{(k)} \circ T_l^{(k)} = T_l^{(k)} \circ T_p^{(k)} \qquad (\text{qPrimeHecke\_comm\_of\_coprime}),$$
   while at a single prime $p$, $(T_p^{(k)})^2 f = T_{p^2}^{(k)} f + p^{k-1} f$ (`qPrimeHecke_sq_recursion`) and $\|T_p^{(k)} f\|_{\ell^1} \le (1 + p^{k-1}) \|f\|_{\ell^1}$ (`qPrimeHecke_l1_bound`).
4. **Disjoint Cyclotomic Matrix Interpolation (`disjoint_cyclotomic_integral_matrix_realization`):** For any coprime $p, l$ and any integer matrices $A_p, A_l \in \mathrm{Mat}_r(\mathbb{Z})$, there exists $M \in \mathrm{Mat}_r(\mathbb{Z}[q])$ simultaneously congruent to $A_p \pmod{[p]_q}$ and to $A_l \pmod{[l]_q}$.
5. **Finite-Degree Concrete Witness (`point` extent):** `x0_11_habiro_pochhammer_hecke_eigenform` verifies that a specific truncated polynomial matches weight-2 $T_2$ eigenvalue $-2$ on coefficients $1 \le n \le 6$ (while `x0_11_without_level11_frob_fails_at_six` exhibits an adversary failing at $n = 6$). Because these evaluate fixed finite polynomials, they are strictly `point`-extent witnesses—never infinite $q$-series modular-form proofs.

### 3.2 Multiplicative Polynomial 1-Cocycles and $H^0$/$H^1$ Rigidity

In `HabiroQPrismaticAbsoluteShtuka` and `HabiroMotivicCohomologyAndGl2Rigidity`, the structure named `HabiroAbsoluteShtuka r` is defined explicitly as a multiplicative monoid 1-cocycle $M : \mathbb{N}^+ \to \mathrm{Mat}_r(\mathbb{Z}[q])$ satisfying $M(p l) = M(p) \cdot \Phi_p(M(l))$. Lean proves unconditionally:
- **Commutation at $q = 1$ and Cyclotomic Semilinearity (`HabiroAbsoluteShtuka.{commutes, eval_one_comm, cyclotomic_leg_semilinear}`):** Evaluating $M(p)$ at $q = 1$ produces commuting integer matrices (`eval_one_mul`, `eval_one_comm`), while specializing at an $l$-th root of unity $\zeta^l = 1$ satisfies exact semilinear commutation.
- **Exact Polynomial $H^0$ Tate-Weight Rigidity (`habiro_H0_tate_weight_iff`):** Over any characteristic-zero field $K$ and any $r \in \mathbb{N}$, a polynomial $f \in K[q]$ satisfies $f(q)(1 + q)^r = f(q^2)$ **if and only if** $f(q) = c (q - 1)^r$ for some constant $c \in K$!
- **Complete Weight-1 Polynomial 1-Cocycle Classification (`habiro_H1_weight_one_complete_classification`, `habiro_unramified_weight_one_cocycle_splits`):** Classifies all multiplicative 1-cocycles $u : \mathbb{N}^+ \to K[q]$ with $u(1) = 0$ and $u(mn) = \Phi_m(u(n)) + [m]_q u(m)$ (and proves splitting when unramified), paired with prime-$q$-Pochhammer non-divisibility (`habiro_missing_prime_pochhammer_square_not_dvd`, `habiro_missing_prime_pochhammer_square_invariant`).

### 3.3 $q$-Pochhammer Shift Difference Equation and the 5-Term Steinberg Pentagon Cocycle

**Theorem 3.2 (Unconditional $q$-Pochhammer Difference Equation & 5-Term Pentagon Identity).**
*Lean 4 Anchors:* `FormalMathematics.SelfReference.GaroufalidisScholzeBlochQDilogAndGasbarriMultiPointSlopeEngine.bloch_qpochhammer_qshift_difference_equation`, `FormalMathematics.SelfReference.GaroufalidisScholzeBlochQDilogAndGasbarriMultiPointSlopeEngine.bloch_qpochhammer_wagner_qhodge_abc_residue_and_cyclotomic_flatness`, `FormalMathematics.SelfReference.GaroufalidisScholzeBlochQDilogAndGasbarriMultiPointSlopeEngine.bloch_steinberg_five_term_pentagon_cocycle`, `FormalMathematics.SelfReference.GaroufalidisScholzeBlochQDilogAndGasbarriMultiPointSlopeEngine.gasbarri_herblot_multipoint_blaschke_exact_quadratic_weight`.

1. **Exact Finite $q$-Pochhammer Shift Equation:** Setting $(z; q)_N := \prod_{k=0}^{N-1} (1 - q^k z) \in (\mathbb{Z}[q])[z]$, `bloch_qpochhammer_qshift_difference_equation` proves unconditionally for every $N \in \mathbb{N}$:
   $$(1 - z)\,(qz; q)_N = (1 - q^N z)\,(z; q)_N,$$
   whose telescoping residue $(1 - z)((qz; q)_N - (z; q)_N) = (1 - q^N) z (z; q)_N$ vanishes modulo $(1 - q^N)$ (`bloch_qpochhammer_wagner_qhodge_abc_residue_and_cyclotomic_flatness`).
2. **Exact 5-Term Steinberg Symbol Pentagon Cocycle (`bloch_steinberg_five_term_pentagon_cocycle`):** Over any field $K$ and commutative ring $R$, for any two logarithmic homomorphisms $v, w : K^\times \to R$ ($v(ab) = v(a) + v(b)$), the antisymmetric Steinberg pairing $\langle a, b \rangle := v(a) w(b) - v(b) w(a)$ satisfies the exact 5-term Bloch–Wigner pentagon cocycle identity on every admissible pair $(x, y)$ ($x, y \notin \{0, 1\}$, $xy \neq 1$).
3. **Exact Multi-Point Quadratic Weight Identity (`gasbarri_herblot_multipoint_blaschke_exact_quadratic_weight`):** For any binary indicator sequence $r : \mathbb{N} \to \{0, 1\}$ on `Finset.range M`, $2 \sum_{s < M} r_s \sum_{t < s} r_t = (\sum r_s)(\sum r_s - 1)$ (exact combinatorial identity; companion slope/Bézout theorems in the same module are Tier-3 conditional bounds documented in §6).

---

## 4. Weighted Self-Adjoint Integer Matrices, Isotropic Jordan Flags, and Adjugate-Trace Divisibility

*Tier-2 Naming Firewall:* `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine` (`25` primary theorems) is named after Eichler–Brandt matrices, which motivate weighted self-adjointness in modular-form arithmetic. **Zero quaternion algebras, Eichler orders, or classical Brandt matrices are formalized in Lean**; instead, Lean proves clean, completely general theorems for **arbitrary $w$-self-adjoint matrices** over commutative rings $R$ and modular quotients $\mathbb{Z}/q\mathbb{Z}$.

Let $w : \mathrm{Fin} h \to R$ be a weight vector defining the weighted bilinear form $\langle u, v \rangle_w := \sum_{i=0}^{h-1} w_i u_i v_i$ (`weightedInner w u v`) and norm squared $\|v\|_w^2 := \langle v, v \rangle_w$ (`weightedNormSq w v`). A matrix $B \in \mathrm{Mat}_h(R)$ is *$w$-self-adjoint* if $w_i B_{ij} = w_j B_{ji}$ for all $i, j$.

**Theorem 4.1 (Weighted Self-Adjointness, Isotropic Jordan Chains, Simultaneous Flags, and Adjugate-Trace Divisibility).**
*Lean 4 Anchors:* `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.weightedSelfAdjoint_inner_mulVec`, `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.weightedSelfAdjoint_image_ortho_eigenvector`, `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.weightedNormSq_dvd_iff_isotropic_zmod`, `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.jordan_chain_implies_isotropic`, `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.isotropic_jordan_block_flag_of_simple_ker`, `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.commuting_family_simultaneous_isotropic_flag`, `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.weighted_adjugate_symm`, `FormalMathematics.SelfReference.BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.weighted_adjugate_trace_divisibility`.

1. **Adjointness & Image Orthogonality:** For every $w$-self-adjoint $B$ over any commutative ring $R$, $\langle B u, v \rangle_w = \langle u, B v \rangle_w$ (`weightedSelfAdjoint_inner_mulVec`), and if $B v = a v$, then $\langle (B - a I) u, v \rangle_w = 0$ for all $u$ (`weightedSelfAdjoint_image_ortho_eigenvector`).
2. **Jordan Chain $\implies$ Isotropic Eigenvector (`jordan_chain_implies_isotropic`):** Whenever $(B - a I) v = 0$ and $(B - a I) u = v$ (a non-trivial length-2 Jordan chain), setting $u$ into image orthogonality immediately forces
   $$\|v\|_w^2 = \langle v, v \rangle_w = \langle (B - a I) u, v \rangle_w = \langle u, (B - a I) v \rangle_w = 0!$$
   Over $\mathbb{Z}$ reduced modulo $q$, this holds **if and only if** $q \mid \|v\|_w^2$ (`weightedNormSq_dvd_iff_isotropic_zmod`), explaining purely algebraically why modular congruence collisions ($q \mid \|v\|_w^2$) are necessary for non-semisimple Jordan blocks!
3. **Simultaneous Isotropic Flags & Weighted Adjugate Divisibility:** For any commuting family $\{B_\ell\}_{\ell \in \iota}$ of $w$-self-adjoint matrices over $\mathbb{Z}/q\mathbb{Z}$ sharing an eigenvector $v$ and generalized eigenvector $u$, `commuting_family_simultaneous_isotropic_flag` proves simultaneous isotropy across the entire commuting family, while `weighted_adjugate_symm` and `weighted_adjugate_trace_divisibility` prove exact $w$-symmetry of the classical adjugate matrix and divisibility of its weighted trace whenever $q$ divides the weighted norm square.

**Worked Exact Integer Example (Verified by Hand and Exact $\mathbb{Z}$ Arithmetic):**
Take $h = 2$, weights $w = (1, 1)$, modulus $q = 5$, and symmetric integer matrix $B = \begin{pmatrix} 1 & 2 \\ 2 & 3 \end{pmatrix}$ ($w_i B_{ij} = w_j B_{ji}$ holds identically). Over $\mathbb{Z}/5\mathbb{Z}$, $B - 2I = \begin{pmatrix} -1 & 2 \\ 2 & 1 \end{pmatrix}$ satisfies $\det(B - 2I) = (-1)(1) - 4 = -5 \equiv 0 \pmod 5$ and $\mathrm{tr}(B - 2I) = 0 \pmod 5$. Thus $a = 2$ is an eigenvalue with eigenvector $v = (2, 1)^\top$ (verifying $(-1)(2) + 2(1) = 0$ and $2(2) + 1(1) = 5 \equiv 0 \pmod 5$) and generalized eigenvector $u = (0, 1)^\top$ satisfying $(B - 2I) u = (2, 1)^\top = v \pmod 5$. Exactly as `jordan_chain_implies_isotropic` and `weightedNormSq_dvd_iff_isotropic_zmod` predict, the weighted norm squared satisfies $\|v\|_w^2 = 2^2 + 1^2 = 5 \equiv 0 \pmod 5$—an exact isotropic modular congruence.

---

## 5. Blaschke Unit-Circle Reflection, Landau's $L^2$ Mahler Bound, and Vieta Coefficient Inequalities

Unlike the polynomial models of §3–§4, `FormalMathematics.Numerics.BlaschkeLandauMahler` (`10` primary theorems) is a **Tier-1 unconditional complex-analytic formalization** directly over Mathlib's `Polynomial ℂ` (`ℂ[X]`) proving the classical Landau (1905) and Mahler (1960) inequalities!

For a complex polynomial $P(z) = c \prod_{\alpha \in R} (z - \alpha) \in \mathbb{C}[X]$ (with leading coefficient $c = P.\text{leadingCoeff}$ and root multiset $R = P.\text{roots}$), define its algebraic Mahler product:

$$M(P) := \mathrm{mahlerProd}(c, R) := |c| \prod_{\alpha \in R} \max(1, |\alpha|).$$

For each root $\alpha \in \mathbb{C}$, define the linear Blaschke-reflected factor `blaschkeFactor α`: if $|\alpha| > 1$, replace $(z - \alpha)$ by the reflected linear polynomial $(1 - \bar{\alpha} z)$ (which moves the root inside the unit disk to $1/\bar{\alpha}$ while multiplying the leading coefficient norm by $|\alpha|$); if $|\alpha| \le 1$, keep $(z - \alpha)$. Multiplying over all roots yields the reflected polynomial `blaschkeReflect c R` $\in \mathbb{C}[X]$.

**Theorem 5.1 (Blaschke Unit-Circle Isometry, Landau's $L^2$ Bound, and Mahler–Vieta Coefficient Bounds).**
*Lean 4 Anchors:* `FormalMathematics.Numerics.BlaschkeLandauMahler.mahlerProd_nonneg`, `FormalMathematics.Numerics.BlaschkeLandauMahler.mahlerProd_mul`, `FormalMathematics.Numerics.BlaschkeLandauMahler.blaschkeFactor_unit_circle_norm_eq`, `FormalMathematics.Numerics.BlaschkeLandauMahler.blaschkeReflect_unit_circle_norm_eq`, `FormalMathematics.Numerics.BlaschkeLandauMahler.blaschkeReflect_degree_and_top_coeff`, `FormalMathematics.Numerics.BlaschkeLandauMahler.landau_mahler_le_l2_norm`, `FormalMathematics.Numerics.BlaschkeLandauMahler.landau_mahler_le_l2_norm_of_poly`, `FormalMathematics.Numerics.BlaschkeLandauMahler.landau_mahler_le_sqrt_l2_norm_of_poly`, `FormalMathematics.Numerics.BlaschkeLandauMahler.poly_coeff_norm_le_choose_mul_mahler`, `FormalMathematics.Numerics.BlaschkeLandauMahler.poly_coeff_norm_le_choose_mul_mahler_of_poly`.

1. **Exact Unit-Circle Norm Preservation (`blaschkeFactor_unit_circle_norm_eq`, `blaschkeReflect_unit_circle_norm_eq`):** For every $z \in \mathbb{C}$ with $|z| = 1$ and every $\alpha \in \mathbb{C}$,
   $$|1 - \bar{\alpha} z| = |\bar{z} - \bar{\alpha}| = |z - \alpha| \qquad (\text{since } |z| = 1 \implies z \bar{z} = 1).$$
   Multiplying across the root multiset gives $|(\text{blaschkeReflect } c\; R)(z)| = |P(z)|$ pointwise on the entire unit circle $S^1$.
2. **Leading Coefficient Equals Mahler Measure (`blaschkeReflect_degree_and_top_coeff`):** The reflected polynomial has degree at most $|R| = \deg P$, and the modulus of its top-degree coefficient equals $M(P)$ identically:
   $$\bigl\|(\text{blaschkeReflect } c\; R).\text{coeff}(\deg P)\bigr\| = M(P).$$
3. **Landau's $L^2$ Mahler Inequality (`landau_mahler_le_l2_norm_of_poly`, `landau_mahler_le_sqrt_l2_norm_of_poly`):** By Parseval's identity on the unit circle, the sum of squared coefficient moduli of `blaschkeReflect c R` equals the sum of squared coefficient moduli of $P$ (both equal $\frac{1}{2\pi}\int_0^{2\pi} |P(e^{i\theta})|^2\,d\theta$). Dropping all lower-degree nonnegative terms retains the squared top coefficient $M(P)^2$:
   $$M(P)^2 \le \sum_{k \in \mathrm{supp}(P)} |a_k|^2 = \|P\|_2^2 \qquad \Longleftrightarrow \qquad M(P) \le \|P\|_2.$$
4. **Mahler–Vieta Coefficient Bound (`poly_coeff_norm_le_choose_mul_mahler_of_poly`):** Expanding elementary symmetric functions of the roots gives, for every $P \in \mathbb{C}[X]$ and every index $k \in \mathbb{N}$,
   $$|a_k| \le \binom{\deg P}{k} M(P).$$

**Worked Exact Numerical Verification:**
- *Linear polynomial $P(z) = z - 2$:* Leading coefficient $1$, single root $\alpha = 2$ ($|\alpha| = 2 > 1$). Reflected polynomial is $1 - 2z$ (top coefficient $-2$, norm $2 = M(P)$). On $|z| = 1$, $|1 - 2z| = |z - 2|$. Landau bound: $M(P)^2 = 4 \le 1^2 + (-2)^2 = 5 = \|P\|_2^2$ ($2 \le \sqrt{5} \approx 2.2361$). Vieta bounds: $|a_0| = 2 \le \binom{1}{0} \cdot 2 = 2$ (tight!), $|a_1| = 1 \le \binom{1}{1} \cdot 2 = 2$.
- *Quadratic polynomial $P(z) = (z - 2)(z - \frac{1}{2}) = z^2 - \frac{5}{2} z + 1$:* Exact Mahler product $M(P) = 1 \cdot \max(1, 2) \cdot \max(1, \frac{1}{2}) = 2$. Reflected polynomial $(1 - 2z)(z - \frac{1}{2}) = -2z^2 + 2z - \frac{1}{2}$ has top coefficient norm $2 = M(P)$ and exact Parseval norm squared $(-2)^2 + 2^2 + (-\frac{1}{2})^2 = \frac{33}{4} = 1^2 + (-\frac{5}{2})^2 + 1^2 = \|P\|_2^2$. Landau bound: $4 \le 33/4 = 8.25$. Vieta bound on $k = 1$: $|-\frac{5}{2}| = 2.5 \le \binom{2}{1} \cdot 2 = 4$.

---

## 6. Strict Boundary With Conditional Diophantine and Arithmetic-Geometry Hypotheses

The remaining `12` modules in `FormalMathematics.SelfReference.*` (`170` primary theorems) combine genuinely unconditional elementary lemmas with **conditional real-number implication wrappers**. To prevent any reader or automated index from misinterpreting an internal name as a proof of an open conjecture, Table 6.1 records the exact compiled boundary for every component:

| Module / Lean Identifier | Actual Compiled Lean 4 Object | Formalization-Depth Tier | What Is **NOT** Claimed |
| :--- | :--- | :--- | :--- |
| `BlaschkeLandauMahler.*` | `ℂ[X]` Blaschke reflection, Parseval $L^2$, Landau & Vieta bounds | **Tier 1 (Unconditional Complex Analysis)** | N/A (complete classical theorem) |
| `CyclicCarry*`, `AbcNegativeSpaceConstraints.*`, `BorgerCarryCohomologyAndAbcLattice.{borgerCarryFactor_*, carryCocycle_*}` | `ℤ`/`ZMod p` Fermat quotient, Witt/Borger 2-cocycle in `groupCohomology`, odd-prime factorization & $p$-adic valuation conservation, Heisenberg non-splitting extension | **Tier 1 (Unconditional Algebra & Number Theory)** | No unconditional `abc` bound |
| `frey_jInv_eq_borger_carry_ratio`, `frey_weierstrass_discriminant_identity` | Bare polynomials `freyC4`, `freyC6`, `freyDelta` in $\mathbb{Z}[a, b]$ | **Tier 2 (Exact Polynomial `ring` Identity)** | No Mathlib `WeierstrassCurve`, no modularity |
| `HabiroQPrismaticAbsoluteShtuka.*`, `HabiroHeckeCorrespondenceAndPicardParshinLattice.*`, `HabiroMotivicCohomologyAndGl2Rigidity.*`, `GaroufalidisScholzeBlochQDilog*` | $\mathbb{Z}[q]$ / $K[X]$ operators `qFrob`, `qVerschiebung`, `qPrimeHecke`, monoid 1-cocycles `HabiroAbsoluteShtuka r`, $q$-Pochhammer shift & 5-term Steinberg cocycle | **Tier 2 (Unconditional Polynomial / Operator Algebra)** | No Drinfeld/Varshavsky shtukas, no completed Habiro ring $\widehat{\mathbb{Z}[q]}$, no analytic modular forms |
| `PeterssonHabiroRamanujanAndBostSlopeEngine.peterssonInner` | Formal coefficient sum $\sum_{n \ge 1} a_n b_n / n^{k-1}$ on $\mathbb{Z}[q]$ | **Tier 2 (Formal Coefficient Inner Product)** | No hyperbolic integral over $\Gamma \backslash \mathbb{H}$ |
| `BrandtIsotropicJordanAdjugateCongruenceAndCrestEngine.*` | Arbitrary $w$-self-adjoint integer matrices ($w_i B_{ij} = w_j B_{ji}$), isotropic Jordan flags mod $q$, weighted adjugate trace divisibility | **Tier 2 (Unconditional Weighted Integer Linear Algebra)** | No quaternion algebras, Eichler orders, or classical Brandt matrices |
| `DiophantineBootstrapBelyiRothAndTFreeSubspaceEngine.{belyi_folding_poly_double_root_at_critical_point, nat_radical_belyi_factorization_bound, hypercube_rademacher_second_and_fourth_moments}` | Exact polynomial derivative/double-root identity on $\frac{(a+b)^{a+b}}{a^a b^b} X^a (1 - X)^b$, elementary radical divisibility $\mathrm{rad}(c_0 F^M G) \mid c_0 F G$, exact Rademacher 2nd/4th moments | **Tier 1 (Unconditional Elementary Algebra / Number Theory)** | Standalone elementary lemmas; do not prove Roth's theorem |
| `DiophantineBootstrapBelyiRothAndTFreeSubspaceEngine.{bombieri_belyi_rational_abc_implies_effective_roth, rational_abc_implies_t_free_effective_ridout}` | Conditional real-exponent implication taking assumed inequalities `hlow`, `hF_arch`, `hG_arch`, `habc` as hypotheses | **Tier 3 (Conditional Real-Inequality Implication Wrapper)** | Does **not** formalize Belyi's theorem for algebraic numbers or prove effective Roth/Ridout unconditionally |
| `noether_xiao_implies_delta_bound`, `fixed_surface_hodge_index_sign_trap`, `castelnuovo_severi_weil_trace_bound` | Scalar real-number inequality rearrangements (`12 λ = κ + δ`, etc.) | **Tier 3 (Abstract Scalar Implication Wrapper)** | No algebraic surfaces, curves, or étale/Hodge cohomology formalized in Lean |
| `TwistedLatticeHasNormalFormAndAbsoluteShtukaSynthesisEngine.HorizontalArakelovShtuka` (`absolute_shtuka_horizontal_admissibility_unifies_four_flagships`) | 5-scalar real record `(d, μ_sub, h_∞, N_i, det_int)` rearranging `log det_int <= d(-2 μ_sub + h_∞) + ∑ log N_i` into `2 μ_sub <= h_∞ + L/d` | **Tier 3 (1-Line Real-Arithmetic Rearrangement)** | Does **not** formalize Arakelov vector bundles, Harder–Narasimhan slopes, Roth, Subspace, `abc`, or Mordell! |

**Explicit Non-Claim Statement:** Nothing in `P07B` or `formal-mathematics` proves the `abc` conjecture, effective Roth or Schmidt Subspace theorems, Faltings/Mordell finiteness, or any unconditional Arakelov slope inequality. Every Tier-3 theorem is strictly a conditional algebraic reduction whose hypotheses must be supplied externally.

---

## 7. Computational Validation, Extent Stratification, and Reproducibility

### 7.1 `RD-05` Exact-Arithmetic Hardening (`v0.1.5`) and Extent Stratification

In Pass-3 independent audit (`REVIEW_P07_FORMAL_MATHEMATICS.md`), four Python-wrapper and metadata defects in `formal-mathematics` `v0.1.3` affecting `P07B`'s slice were identified and **closed in Pass-4 Track `B1` (`formal-mathematics` `v0.1.5`, `B1_FORMAL_MATHEMATICS_HARDENING_REPORT.{md,json}`)**:

1. **Exact Arithmetic vs. Float Tolerances (`v0.1.5` Closed):** `abc_positive_engine.py` replaced `math.log`/`1e-12`/`1e-9` checks with exact integer-power comparisons (`x^q <= N^p`, immune to `2^60 + 1 == 2^60` float64 aliasing) and 50-digit exact rational interval brackets, isolating transcendental logarithms under `numerical_diagnostic_only`; `brandt_isotropic_jordan_congruence.py` replaced `abs(h_l2 - rhs) < 1e-12` with exact algebraic `Fraction(l2_sq)*crest_sq - Fraction(h*max_sq) == 0` (`arakelov_exact_residual == 0`).
2. **Conditional Certificate Status & Strict Receipt Integrity (`v0.1.5` Closed):** Across all `57 / 57` reconciled certifiers (`47` unconditional `FormalMathematics.*` `"exact"` + `5` `"conditional"` wrappers + `3` sibling-anchored + `2` `"computational_only"`), Tier-3 conditional certifiers emit `certificate_status = "conditional"` with explicit `assumption_provenance` and `"assumed"` `premise_discharge`, and `verify_fm_receipt_integrity` blocks empty `premise_discharge`, non-bool `holds`, `var_total`/`VAR_TOTAL` overclaims, and `assumed -> verified` / `conditional -> exact` tampering even after rehashing.
3. **`FM_CERTIFY_THEOREM_MAP` Alignment (`57 / 57` Reconciled, `0` Misses):** Reconciled every FQN mapping (`60 / 60` primary + companion FQNs verified verbatim against compiled PTIs, with `certify_sym_m_khatri_rao_separation` and `certify_gross_waldspurger_cm_loops` explicitly marked `"computational_only"`, `theorem_fqn = None`).
4. **`point` vs. `law` Extent Stratification (`872` `law` + `32` `point`):** Deterministic `.olean` `ConstantInfo.type` classification (`pti_extent_classifier.py`) classifies `formal-mathematics`'s `904` primary theorems into **`872` `law` + `32` `point`**, tagging concrete zero-parameter witnesses (`x0_11_habiro_pochhammer_hecke_eigenform`, `x0_11_without_level11_frob_fails_at_six`, etc.) cleanly as `point` while preserving universally quantified theorems (`carryCocycle_mod_p_not_coboundary`, `qPrimeHecke_comm_of_coprime`, `jordan_chain_implies_isotropic`, `landau_mahler_le_sqrt_l2_norm_of_poly`) as `law`.

### 7.2 Offline Zero-Torch Reproducibility (Python 3.10+ Compatible)

```bash
# 1. Build Lean 4 package (0 sorry, 0 warnings)
# Clone from github.com/OperatorPhoenix/formal-mathematics
cd formal-mathematics
lake build FormalMathematics --wfail

# 2. Install Python package and run P07B check suites (Python 3.10: -I -B -O -X utf8 | 3.11+: -I -P -B -O -X utf8)
pip install formal-mathematics
python -I -B -O -X utf8 -m unittest \
  tests/checks/check_abc_positive_engine.py \
  tests/checks/check_brandt_isotropic_jordan_congruence.py \
  tests/checks/check_bloch_qdilog_multipoint_bost.py \
  tests/checks/check_habiro_hecke_picard_parshin.py \
  tests/checks/check_habiro_motivic_rigidity.py
```

---

## 8. Verified Primary Literature and Conclusion

### 8.1 Primary Prior-Art Positioning

- **Landau & Mahler Polynomial Inequalities:** Landau, E. (1905), *Sur quelques théorèmes de M. Pétrovic relatifs aux zéros des fonctions analytiques*, Bulletin de la Société Mathématique de France 33, 251–261; Mahler, K. (1960), *An application of Jensen's formula to polynomials*, Mathematika 7(2), 98–100 (DOI: `10.1112/S0025579300001637`). *Contribution:* Direct Mathlib `ℂ[X]` mechanization via Blaschke unit-circle reflection isometry and Parseval's identity.
- **$\delta$-Rings, Witt Vectors, and Prime-Carry Cohomology:** Joyal, A. (1985), *$\delta$-anneaux et vecteurs de Witt*, C. R. Math. Rep. Acad. Sci. Canada 7(3), 177–182 (Zbl `0583.13008`); Borger, J. (2009), *Lambda-rings and the field with one element*, `arXiv:0906.3146` (DOI: `10.48550/arXiv.0906.3146`). *Contribution:* Machine-checked Mathlib `groupCohomology` non-coboundary proof for $C_p(a, b) \bmod p$, odd-prime factorization $ab(a+b) \mid C_p(a, b)$ with exact $p$-adic valuation conservation, and Heisenberg $\mathbb{Z}/p\mathbb{Z}$ central extensions invisible to all abelian quotients.
- **Cyclotomic Completions & $q$-Series Inspiration:** Habiro, K. (2004), *Cyclotomic completions of polynomial rings*, Publications of the Research Institute for Mathematical Sciences (RIMS) 40(4), 1127–1146 (DOI: `10.2977/PRIMS/1145475444`). *Contribution:* Unconditional polynomial-ring algebra over $\mathbb{Z}[q]$ and $K[X]$ ($q$-Frobenius, $q$-Verschiebung, coprime $q$-Hecke commutation, polynomial $H^0$/$H^1$ rigidity, finite $q$-Pochhammer shift difference equation, and 5-term Steinberg pentagon cocycle), explicitly scoped away from the completed Habiro ring $\widehat{\mathbb{Z}[q]}$.

### 8.2 Conclusion

By isolating `P07B` (`32` indexed Mathlib-only modules, `530` primary theorems, `0 sorry`) from both TCS complexity (`P07A`) and divisive biophysics (`P07C`) and enforcing a strict three-tier formalization-depth firewall, this manuscript makes the genuine unconditional algebraic and complex-analytic results of `formal-mathematics` immediately auditable to specialists in number theory, $q$-series, and formalized mathematics—without a single metaphorical title overclaim or unverified Diophantine promise.

---

## 9. References

1. James Borger (2009). *Lambda-rings and the field with one element*. arXiv preprint. `arXiv:0906.3146`.
2. Kazuo Habiro (2004). *Cyclotomic completions of polynomial rings*. Publications of the Research Institute for Mathematical Sciences (Publ. RIMS), 40(4), 1127-1146. `DOI: 10.2977/PRIMS/1145475444 (also J-STAGE DOI: 10.2977/prims/1145474617); arXiv:math/0209324`.
3. Andre Joyal (1985). *Delta-anneaux et vecteurs de Witt*. Comptes Rendus Mathematiques de l'Academie des Sciences, La Societe Royale du Canada, 7(3), 177-182. `ISSN: 0706-1994 (Math. Rep. Acad. Sci. Canada, Vol. 7, No. 3, June 1985, pp. 177-182)`.
4. Edmund Landau (1905). *Sur quelques theoremes de M. Petrovic relatifs aux zeros des fonctions analytiques*. Bulletin de la Societe Mathematique de France, 33, 251-261. `DOI: 10.24033/bsmf.760`.
5. Kurt Mahler (1960). *An application of Jensen's formula to polynomials*. Mathematika, 7(2), 98-100. `DOI: 10.1112/S0025579300001637`.
