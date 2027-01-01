# P07C — Three-Regime Pre-Genetic Autocatalysis Reconciliation and Exact Mass-Action Divisive Biophysics in Lean 4

> **Specialized External Edition:** Standalone mathematical-biology and biophysical-dynamics manuscript derived from Part II of Open Research Library report `P07` (`P07_algebraic_polymorphisms_and_tensor_discrepancy.md`; see `P07_DIVISION_JUSTIFICATION.md` for the 3-way partition into `P07A`, `P07B`, and `P07C`).
> **Owning Package:** `theia-biophysics` (`TheiaBiophysics.*`, downstream of `arche-dynamics` [`Arche.*`] and `theia-dynamics` [`Theia.*`], `github.com/OperatorPhoenix/theia-biophysics`)
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Lean 4 formalizations and Python verifiers under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); manuscript prose under `MITNC-1.1`.
> **Provenance:** Research questions, biophysical architecture, and adversarial falsification standards were directed by Phoenix; Lean 4 formalizations and pure exact-rational verifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`).

---

## Abstract

Mathematical models of pre-genetic polymer autocatalysis, enzyme reaction networks, ecological trophic interactions, higher-order contagion, and physiological homeostasis routinely transport qualitative conclusions across incompatible kinetic laws. A 2-wing autocatalytic polymer diamond that locks permanently at saturation $z = 1$ under a hard-clipped recurrence ($2 g^2 \ge 1$) strictly contracts toward extinction under canonical divisive Michaelis–Menten / Hill normalization (`ARCHĒ`) whenever $m g < 4 g_L$; conversely, odd-order strand-complementarity duality, destructive wing-interference reset, and linear-vs.-quadratic nascent folding ratios transfer verbatim into divisive normalization—often with strictly stronger impedance or amplitude-confinement guarantees. Similarly, every positive-cone divisive hypergraph compiles with zero quasi-steady-state (QSS) residual into a nonnegative mass-action enzyme network, whereas any negative-sign edge ($s_e = -1$) is provably unrealizable by nonnegative enzyme catalysis without dual-rail encoding.

We present `TheiaBiophysics.*`, a self-contained, zero-`sorry` Lean 4 library (`5` compiled modules, `39` primary theorems audited at `verdict: GREEN` with `0` unused binders and `0` circular hypotheses: `36` universal `law` theorems and `3` finite `point` witnesses) paired with `22` pure-`Fraction` Semantic `C14` v3 executable verifiers (`0` floating-point tolerances, `0` `torch` dependencies). Our formalization comprises **`20` newly reconciled original theorems** in `TheiaBiophysics.GeneticOriginsReconciled` together with **`19` domain-packaged re-exports** of upstream canonical divisive laws (`Theia.Steering.Part05`, `Part11`, `Part12`, `Part13`) across `MassActionCRN`, `Ecology`, `Contagion`, and `Homeostasis`. We prove: (1) formal three-regime separation between unnormalized monomials, hard-clipped recurrences, and canonical divisive `ARCHĒ` dynamics (with explicit counterexample $g = 3/5, g_L = 1/2, m = 2$ refuting naive $gm \ge 1$ locking and concrete `point` witness $g = 3/4 \implies F_{\text{ARCHE}}(1/2) = 3/7 < 1/2$); (2) tightened non-circular laws for thermal anti-prion solubility (`9/50` vs. `27/25`), canonical divisive $m = 6$ vs. $m = 8$ shunt filtering (`539/739` vs. `539/689` at dimensionless shunt $d_{\text{sleep}} = 1/4$), bidirectional (`↔`) saturated and unsaturated isothermal chiral helicase unzipping, exit-tunnel shielding (`100/289`) + coprime vernier Chinese-Remainder-Theorem scan completeness, multi-domain honeycomb incidence ($12/11 < d(K) \le 18/11 < 4$), diploid hydrolytic survival dominance (`0.9227` vs. `0.4305`), and strictly `point`-scoped finite $N = 11$ degree-8 conformer coverage (`154/165` vs. `165/165`); (3) exact positive-cone mass-action CRN compilation (Tikhonov tracking bound `49/1900`, `0` QSS residual) vs. signed-edge impossibility; and (4) unified divisive laws across Holling II/III prey refuge, Gause vs. keystone coexistence, simplicial patient-zero extinction (`1` tick) vs. quarantine eradication ($m_{\text{quar}}^* = 3/16$), and zero-overshoot opponent-shunt integral homeostasis ($\eta \le 8/143$) vs. signed-integrator ringing (`729/128`).

---

## 1. Introduction, Research Question, and Provenance Boundaries

### 1.1 The Core Research Question

In theoretical biophysics and origin-of-life chemistry (Eigen 1971; Michaelis & Menten 1913; Feinberg 2019), identical interaction graphs behave dramatically differently depending on whether cooperative catalysis is modeled by unbounded mass-action monomials, flat saturation clipping, or saturating divisive normalization (Carandini & Heeger 2012). Informal models often blur these regimes, hide circular threshold assumptions inside proofs, or extrapolate small finite-ring conformer counts to arbitrary polymer lengths.

This manuscript addresses a single, tightly scoped biophysical question:

> *Which structural laws of pre-genetic autocatalysis survive unchanged when transported from unnormalized monomial and hard-clipped recurrences into canonical divisive mass-action normalization (`ARCHĒ`), which laws strictly fail across model classes, and how does the same divisive normalization law unify exact mass-action enzyme compilation, trophic ecology, simplicial contagion, and overdamped physiological homeostasis under machine-checked Lean 4 proofs and exact-rational runtime verification?*

### 1.2 Relationship to Integrated `P07`, Companion Papers, and Upstream Re-Exports

Within the Open Research Library catalog, integrated report `P07` (`P07_algebraic_polymorphisms_and_tensor_discrepancy.md`) combines `formal-mathematics` with `theia-biophysics`. As established quantitatively in `P07_DIVISION_JUSTIFICATION.md`, `theia-biophysics` shares **zero Lean 4 imports and zero Python imports** with `formal-mathematics` (`P07A` and `P07B`), sitting instead directly downstream of `arche-dynamics` (`P01`) and `theia-dynamics` (with biophysical homeostasis and developmental dynamics connecting to `P09`).

To maintain full attribution transparency inside `TheiaBiophysics.*` (`5` modules, `39` primary theorems):
- **`20` newly reconciled original theorems (`TheiaBiophysics.GeneticOriginsReconciled`):** Form the core original contribution of §2–§3, surgically removing unused binders and circular hypotheses from earlier pre-genetic drafts and proving formal three-model separation and transfer theorems.
- **`19` domain-packaged upstream re-exports (`MassActionCRN`, `Ecology`, `Contagion`, `Homeostasis`):** Re-export and package canonical divisive theorems proved upstream in `Theia.Steering.Part05` (`r23_*`, `r25_*`), `Part11` (`r47_*`), `Part12` (`r49_*`), and `Part13` (`r53_*`), pairing each with exact-rational Semantic `C14` v3 demonstrations in §4–§5.

All shunt parameters follow the standardized library convention (`P01`): lowercase $d^0$ denotes the dimensionless $g$-normalized shunt ($d_{\text{sleep}} = 1/4$), while uppercase $D^0 := g\,d^0$ denotes physical conductance ($D_{\text{sleep}} = g/4 = 11/128$ at canonical $g = 11/32, g_L = 1/2$).

---

## 2. Formal Three-Regime Dynamical Separation for Pre-Genetic Heredity

### 2.1 Defining Models A, B, and C

To eliminate regime conflation in pre-genetic polymer autocatalysis, `TheiaBiophysics.GeneticOriginsReconciled` explicitly distinguishes three discrete-time update laws acting on molecular activity states $z \in \mathbb{R}$ with positive coupling gain $g > 0$, basal leak conductance $g_L > 0$, multiplicity $m \in \mathbb{N}^+$, cooperativity order $k$, dimensionless external shunt $d^0 \ge 0$, and quiet-floor shrinkage $\tau \ge 0$ (`shrinkTauReal`):

1. **Model A (Unnormalized Monomial Dynamics):** $z_{t+1} = g\,m\,z_t^k$ (pure multiplicative catalytic feedback; unbounded above threshold).
2. **Model B (Hard-Clipped Recurrence):** $z_{t+1} = \mathrm{hardClip}(\text{poly}(z_t))$ where $\mathrm{hardClip}(x) := \max(-1, \min(1, x))$. For a 2-wing shared-chord diamond, the round-trip loop drive is $g(g + g) = 2 g^2$.
3. **Model C (Canonical Divisive `ARCHĒ` Normalization):**
   $$F_{\text{ARCHE}}(z) := \mathrm{shrink}_\tau\!\left(\frac{u + g\,S(z)}{g_L + |u| + g\,(d^0 + D(z))}\right), \qquad \mathrm{shrink}_\tau(y) := \begin{cases} y - \tau & y > \tau, \\ y + \tau & y < -\tau, \\ 0 & |y| \le \tau, \end{cases}$$
   where $S(z) = \sum_e s_e m_e \prod_{j \in e} z_j$ is the signed catalytic flux and $D(z) = \sum_e m_e \prod_{j \in e} |z_j|$ is the nonnegative enzyme-occupancy denominator. For a pure $m$-fold quadratic self-latch ($k = 2, u = 0, d^0 = 0, \tau = 0$), $F_{\text{ARCHE}}(z) = \frac{m g z^2}{g_L + m g z^2}$.

### 2.2 Exact Bifurcation Laws, Counterexample to Naive $g m \ge 1$, and Concrete `point` Separation Witness

**Theorem 2.1 (Tightened Law 1A & Universal Three-Model Diamond Separation).**
*Lean 4 Anchors:* `TheiaBiophysics.GeneticOriginsReconciled.topologicalPersistence_overlap_bifurcation`, `TheiaBiophysics.GeneticOriginsReconciled.monomial_vs_arche_divisive_diamond_separation`, `TheiaBiophysics.GeneticOriginsReconciled.monomial_vs_arche_divisive_separation_witness`.

1. **Hard-Clip Overlap Persistence Bifurcation (`topologicalPersistence_overlap_bifurcation`, `extent = "law"`, `0` unused binders):** For every $g > 0$, isolated degree-1 wires are contractive ($g^2 < 1$) while 2-triple shared-chord diamonds are supercritical ($1 < 2 g^2$) **if and only if** $1/\sqrt{2} < g < 1$. Whenever **$2 g^2 \ge 1$**, the hard-clipped diamond chord locks identically at saturation: $\mathrm{hardClip}(g(g + g)) = 1$.
2. **Canonical Divisive Subcritical Contraction (`monomial_vs_arche_divisive_diamond_separation`, `extent = "law"`):** For all $g > 0, g_L > 0, m \ge 1$:
   - Unlike Model A (unbounded) and Model B (saturating at exact $1$), canonical divisive `ARCHĒ` satisfies **$F_{\text{ARCHE}}(z) < 1$ strictly** for every $z > 0$ (because $g_L > 0$ in the denominator).
   - Whenever **$m g < 4 g_L$**, the quadratic discriminator $(m g) z^2 - (m g) z + g_L = m g (z - \frac{1}{2})^2 + (g_L - \frac{m g}{4}) > 0$ forces **strict 1-step contraction $F_{\text{ARCHE}}(z) < z$ for every $z > 0$**! Indeed, by AM–GM on $g_L + m g z^2 \ge 2\sqrt{g_L m g}\,z$, the uniform contraction ratio satisfies $F_{\text{ARCHE}}(z)/z \le \sqrt{m g / (4 g_L)} < 1$, implying asymptotic extinction $z_t \to 0$.
3. **Why Naive $g m \ge 1$ Fails (Explicit Counterexample):** One might conjecture that $g m \ge 1$ suffices to lock Model B at $z = 1$. Take **$g = 3/5, g_L = 1/2, m = 2$**: then $g m = 6/5 \ge 1$ and $g m = 6/5 < 4 g_L = 2$, yet the 2-wing hard-clipped diamond chord is $2 g^2 = 18/25 < 1$, so Model B does **not** lock at $1$! True simultaneous separation requires **$2 g^2 \ge 1$ AND $m g < 4 g_L$**.
4. **Concrete Separation Witness (`monomial_vs_arche_divisive_separation_witness`, `extent = "point"`):** At $(g = 3/4, g_L = 1/2, m = 2, k = 2, d^0 = 0, \tau = 0, z = 1/2)$:
   - **Model B (Hard-Clip):** $2 g^2 = 2(9/16) = 9/8 \ge 1 \implies \mathrm{hardClip}(9/8) = \mathbf{1}$ (locks permanently at $1$).
   - **Model C (Canonical Divisive `ARCHĒ`):** $m g = 3/2 < 4 g_L = 2$, and at $z = 1/2$:
     $$F_{\text{ARCHE}}\!\left(\frac{1}{2}\right) = \frac{2 \cdot \frac{3}{4} \cdot \frac{1}{4}}{\frac{1}{2} + 2 \cdot \frac{3}{4} \cdot \frac{1}{4}} = \frac{3/8}{1/2 + 3/8} = \frac{\mathbf{3}}{\mathbf{7}} < \frac{1}{2}$$
     (contracts strictly toward $0$ at every step!).

---

## 3. Reconciled Pre-Genetic Laws: Transfers, Tightened Thresholds, and Finite `N = 11` Conformer Scope

Every theorem in `TheiaBiophysics.GeneticOriginsReconciled` (`20` theorems total) was audited independently via the standalone Lean 4 anti-hollowness checker (`verdict: GREEN`, `red_count = 0`, `0` unused binders, `0` circular hypotheses). We organize the complete set of reconciled laws into three functional groups: (a) laws transferring directly into canonical divisive `ARCHĒ`, (b) tightened non-circular thermal, chiral, and developmental-scaling laws, and (c) the strictly `point`-scoped finite $N = 11$ conformer coverage witness.

### 3.1 Exact Transfers Into Canonical Divisive `ARCHĒ` Dynamics

1. **Odd-Order Strand Complementarity vs. Even-Order Polarity Erasure (`TheiaBiophysics.GeneticOriginsReconciled.oddOrder_complementaryParity_duality`, `TheiaBiophysics.GeneticOriginsReconciled.evenOrder_pairwise_loses_strandPolarity`, `TheiaBiophysics.GeneticOriginsReconciled.arche_divisive_odd_parity_equivariance`):**
   - For any finite hyperedge $e$ of **odd** cardinality, complementary sign inversion $z \mapsto -z$ flips the catalytic product $\prod_{i \in e} (-z_i) = -\prod_{i \in e} z_i$, while preserving 4-hop relational invariance $(-w)^4 = w^4$ and allowing `-Antisense` templates to transcribe `+Sense` workers in one complementary step (`-(-w) = w`). Because the divisive denominator $D(-z) = D(z)$ is strictly even in $z$ while the numerator $S(-z) = -S(z)$ is odd, `arche_divisive_odd_parity_equivariance` proves exact odd equivariance under `shrinkTauReal` for every $\tau \ge 0$:
     $$\mathrm{shrink}_\tau\!\left(\frac{g(-S)}{g_L + g D}\right) = -\mathrm{shrink}_\tau\!\left(\frac{g S}{g_L + g D}\right).$$
   - *Sharp Adversary (`evenOrder_pairwise_loses_strandPolarity`):* For any **even**-cardinality hyperedge (such as pairwise $k = 2$ binding), $\prod_{i \in e}(-z_i) = +\prod_{i \in e} z_i$, erasing `+Sense / -Antisense` strand polarity in one step (`genetic_even_parity_counterexample` refuted cleanly by `theia_biophysics`!).
2. **Coherent Destructive Wing Reset With Divisive Impedance Bonus (`TheiaBiophysics.GeneticOriginsReconciled.destructiveWingInterference_exact_zero_reset`, `TheiaBiophysics.GeneticOriginsReconciled.arche_divisive_wing_reset_with_impedance_bonus`):**
   - Opposing wings ($w_2 = -w_1$) annihilate net catalytic drive $g(b w_1 + b(-w_1)) = 0$ identically without weight plasticity, whereas aligned wings ($w_2 = w_1 \neq 0$) reinforce at $2 g b w_1 \neq 0$.
   - *Strictly Stronger Divisive Guarantee:* In canonical `ARCHĒ`, opposing wings not only zero the unforced target ($S = 0 \implies F = 0$) but also leave a strictly positive shunting term $g(|b w_1| + |b(-w_1)|) = 2 g |b w_1| > 0$ in the denominator, strictly attenuating any extraneous perturbation $u \neq 0$:
     $$\left|\frac{u}{g_L + |u| + 2 g |b w_1|}\right| < \left|\frac{u}{g_L + |u|}\right|.$$
     Live exact-rational verification (`certify_wing_interference_reset_with_impedance`): `arche_opposing_target = 0`, unshunted perturbation response **`1/3`** drops strictly to shunted response **`8/35`** (`8/35 < 1/3`, `impedance_bonus = True`).
3. **Exit-Tunnel $\varepsilon$ vs. $\varepsilon^2$ Nascent Shielding & Bounded Divisive Amplitude (`TheiaBiophysics.GeneticOriginsReconciled.exitTunnel_linearVsQuadratic_shielding_iff`, `TheiaBiophysics.GeneticOriginsReconciled.arche_exit_tunnel_ratio_transfer_vs_amplitude_bound`):**
   - Linear template H-bond drive $G \varepsilon s_T$ strictly dominates $M$-pathway premature quadratic 3D misfolding $M(G w_3 \varepsilon^2)$ by factor $K > 0$ **if and only if** $\varepsilon < s_T / (K M w_3)$. Because the divisive denominator cancels in the flux ratio, this exact `↔` shielding criterion transfers verbatim into canonical `ARCHĒ`, while simultaneously confining target amplitude strictly below $1$ for all $\varepsilon > 0$. Live exact verification (`certify_exit_tunnel_and_vernier_exact`): critical threshold `eps_critical = 100/289`, exact divisive amplitude `278179/20278179 < 1`.
4. **Canonical Divisive `ARCHĒ` Anti-Prion Shunt Filter (`TheiaBiophysics.GeneticOriginsReconciled.arche_divisive_prion_m6_vs_m8_shunt_filter`, `extent = "point"`):**
   - At canonical `ARCHĒ` constants $(g = 11/32, g_L = 1/2)$ under ambient dimensionless shunt load $d_{\text{sleep}} = 1/4$ (conductance $D_{\text{sleep}} = g/4 = 11/128$), a poised $m = 6$ fold lies above its critical shunt $d_{\text{crit}}(6) = 1/22$ and strictly contracts for all $z > 0$ ($F_6(7/8) = \mathbf{539/739} < 7/8$), whereas a dense $m = 8$ prion core lies below $d_{\text{crit}}(8) = 6/11$ and sustains an exact positive fixed point $z^* = \frac{1 + \sqrt{13/88}}{2} \in (0, 1)$ ($F_8(7/8) = \mathbf{539/689}$; note Lean proves fixed-point *existence* here, while local stability follows from the supercritical saddle-node branch in `contagion_simplicial_order2_critical_mass` and `P01`).

### 3.2 Tightened Non-Circular Thermal, Chiral-Helicase, Vernier, Honeycomb, and Diploid Laws

1. **Thermal Solubility Anti-Prion Filter (`TheiaBiophysics.GeneticOriginsReconciled.thermalSolubility_antiPrion_filter`, Law 5 Tightened):**
   - In earlier drafts, `dPrion` and `hPrion` were unused placeholders. The reconciled Lean theorem proves an inductive trajectory separation over **all ticks $T \in \mathbb{N}$**: whenever $2 g_{\text{warm}}^2 < 1$, a poised 2-wing motif decays below any occlusion threshold $\theta_{\text{occ}} \in (0, 1)$ in finite ticks $T$, whereas a dense $d_{\text{prion}}$-wing hard-clipped prion satisfying $d_{\text{prion}} g_{\text{warm}}^2 \ge 1$ stays identically fixed at $(F_{\text{clip}})^{[T]}(1) = 1 > \theta_{\text{occ}}$ for **every** $T \in \mathbb{N}$.
   - *Worked Exact Witness:* $(g_{\text{warm}} = 3/10,\; d_{\text{prion}} = 12,\; \theta_{\text{occ}} = 1/10,\; z_0 = 1)$: poised 2-wing loop gain is $2(9/100) = \mathbf{9/50} < 1$, melting to $(9/50)^2 = 81/2500 = 0.0324 < 1/10$ by **tick `2`**; the degree-12 prion has loop gain $12(9/100) = \mathbf{27/25} > 1$ and remains permanently locked at $1$.
2. **Non-Circular Bidirectional (`↔`) Isothermal Chiral Helicase Unzipping (`TheiaBiophysics.GeneticOriginsReconciled.isothermalChiralHelicase_saturated_threshold_iff`, `TheiaBiophysics.GeneticOriginsReconciled.isothermalChiralHelicase_unsaturated_threshold_iff`, Law 6 Tightened):**
   - Replacing the earlier circular `hUnzip` premise, Lean derives exact necessary-and-sufficient (`↔`) chiral coupling thresholds at supercritical cold gain ($1 < 2 G w_3$, $G > 0$):
     * *Equilibrium symmetric base-pairing ($w_{\text{pair}} \ge 0$):* Reinforces template drive to $G(2 w_3 + w_{\text{pair}}\min(1, G w_{\text{pair}})) \ge 2 G w_3 > 1$ (permanent lockup).
     * *Saturated chiral drive ($G c \ge 1$):* Pulls template drive below the cubic latch saddle $1/(2 G w_3)$ **if and only if**
       $$c > 2 w_3 - \frac{1}{2 G^2 w_3}.$$
       Exact witness ($G = 2, w_3 = 3/10, w_{\text{pair}} = 1/5, c = 3/5$): supercritical drive $2 G w_3 = 6/5 > 1$, saddle threshold $1/(2 G w_3) = \mathbf{5/6}$, equilibrium lockup drive $\mathbf{34/25} > 5/6$, exact chiral coupling threshold $2 w_3 - 1/(2 G^2 w_3) = 3/5 - 5/12 = \mathbf{11/60}$, and chiral net drive $\mathbf{0} < 5/6$ (**unzipped**).
     * *Unsaturated chiral drive ($0 < c$, $G c \le 1$):* Pulls template drive below $1/(2 G w_3)$ **if and only if**
       $$c^2 > \frac{1}{G}\!\left(2 w_3 - \frac{1}{2 G^2 w_3}\right).$$
       At $(G = 2, w_3 = 3/10)$, the exact squared-coupling threshold is $(11/60)/2 = \mathbf{11/120} \approx 0.0917$. At witness $c = 2/5$, $c^2 = 4/25 = 0.16 > 11/120$, yielding chiral net drive $G(2 w_3 - G c^2) = 6/5 - 16/25 = \mathbf{14/25} < 5/6$ (**unzipped**). At counterexample $c = 1/4$, $c^2 = 1/16 = 0.0625 < 11/120$, yielding net drive $6/5 - 1/4 = \mathbf{19/20} > 5/6$ (**remains zipped**).
3. **Coprime Vernier Pair-Scanning Completeness vs. Equal-Period Stall (`TheiaBiophysics.GeneticOriginsReconciled.coprimeVernier_allPairs_completeness_vs_equalPeriod_stall`, Law 7B):**
   - By the Chinese Remainder Theorem (`Nat.chineseRemainder`), two autonomous rotating pulse clocks with coprime periods $\gcd(M_1, M_2) = 1$ visit **every** residue pair $(a, b) \in \mathrm{Fin} M_1 \times \mathrm{Fin} M_2$ within $M_1 M_2$ ticks, whereas equal-period phase-locked clocks ($M_1 = M_2 = M$) never visit any off-diagonal pair $a \neq b$.
4. **Multi-Wing Ghost Explosion & Internalized Honeycomb Scaling (`TheiaBiophysics.GeneticOriginsReconciled.multiWing_ghostTriple_quadratic_explosion`, `TheiaBiophysics.GeneticOriginsReconciled.internalizedHoneycomb_multiDomain_incidence_bound`, Laws 4A & 8):**
   - Sharing an excited chord across $m$ wings produces $2\binom{m}{2} = m(m - 1)$ ghost triples (vanishing iff $m \le 1$, reaching $\ge 12$ once $m \ge 4$). By contrast, ligating $K \ge 1$ 11-site domains across 2-triple allosteric linkers ($N = 11K$, $|E| = 4K + 2$) yields strictly decreasing mean site incidence
     $$d(K) = \frac{3(4K + 2)}{11K} \in \left(\frac{12}{11},\, \frac{18}{11}\right] < 4, \qquad d(K + 1) < d(K) \quad (\forall K \ge 1),$$
     permanently avoiding the $d \ge 4$ serialization cliff (at $K = 4$, exact $d(4) = 54/44 = \mathbf{27/22}$).
5. **Sub-Saddle Diploid Complementation SNR & Hydrolytic Survival Dominance (`TheiaBiophysics.GeneticOriginsReconciled.subSaddle_diploidComplementation_snr_iff`, `TheiaBiophysics.GeneticOriginsReconciled.diploidHydrolysis_survivalDominance_over_haploid`, Laws 9A & 9B):**
   - Under homologous diploid co-templating ($g_{\text{eff}}, A_T, c > 0$), single-parent true complementation $\frac{1}{2} g_{\text{eff}} A_T^4 c^3$ strictly dominates 2-parent ghost crosstalk $g_{\text{eff}}^2 A_T^5 c^3$ **iff** $A_T < 1/(2 g_{\text{eff}})$.
   - Across $E \ge 1$ essential triples with per-triple bond hydrolysis probability $p \in (0, 1)$, diploid survival $(1 - p^2)^E$ strictly dominates haploid survival $(1 - p)^E$ with exact per-triple survival gain $p(1 - p) > 0$. Live exact witness ($E = 8, p = 1/10$): haploid survival $(9/10)^8 = \mathbf{43{,}046{,}721 / 10^8}$ (`0.43046721`) vs. diploid survival $(99/100)^8 = \mathbf{9{,}227{,}446{,}944{,}279{,}201 / 10^{16}}$ (`0.9227446944...`).

### 3.3 Strictly `point`-Scoped Finite `N = 11` Degree-8 Conformer Coverage (`Law 2B`)

**Theorem 3.1 (Finite $N = 11$ Degree-8 Conformer Coverage — `extent = "point"`).**
*Lean 4 Anchor:* `TheiaBiophysics.GeneticOriginsReconciled.conformerDegree8_Z11_exact_154_and_twoConformer_165`.

On the cyclic ring $\mathbb{Z}/11\mathbb{Z}$, a 4-offset circulant conformer $(o_1, o_2, o_3, o_4) \subseteq \{1, 2, 3, 4, 5\}$ connects sites $u \neq v$ iff their circular ring distance lies in $\{o_1, o_2, o_3, o_4\}$ (regular degree $2 \times 4 = 8$). A conformer *covers* a 3-subset $\{a, b, c\}$ (`hasTwoHopWedge11`) if the induced subgraph on $\{a, b, c\}$ contains a 2-hop wedge (at least 2 edges). Exhaustive kernel decision (`decide`) proves:
- Total strictly ordered 3-subsets of $\mathbb{Z}/11\mathbb{Z}$: $\binom{11}{3} = 165$.
- Single static conformer $S_1 = \{1, 2, 4, 5\}$ covers exactly **`154 / 165`** triples (`14/15`, missing the `11` equilateral distance-3 triangles).
- Combining $S_1 = \{1, 2, 4, 5\}$ with a second breathing degree-8 conformer $S_2 = \{1, 2, 3, 4\}$ covers all **`165 / 165`** triples.
- *Scope Boundary:* Because this theorem has zero free variables and holds over `Fin 11`, it is strictly tagged **`mathematical_extent = "point"`** in both Lean and Python receipts and is never extrapolated to $N \neq 11$.

---

## 4. Exact Mass-Action Enzyme Compilation and the Signed-Edge Non-Realizability Wall

`TheiaBiophysics.MassActionCRN` (`4` universal `law` theorems re-exported from `Theia.Steering.Part05.r23_*`) establishes the exact physical bridge between canonical divisive `ARCHĒ` hypergraphs and nonnegative mass-action enzyme catalysis (Michaelis & Menten 1913; Tikhonov 1952; Feinberg 2019).

**Theorem 4.1 (Positive-Cone QSS Conservation, Linear Complexity, Tikhonov Tracking, and Signed-Edge Impossibility).**
*Lean 4 Anchors:* `TheiaBiophysics.MassActionCRN.crn_positive_cone_qss_conservation_and_target`, `TheiaBiophysics.MassActionCRN.crn_linear_species_and_reaction_complexity`, `TheiaBiophysics.MassActionCRN.crn_tikhonov_qss_tracking_bound`, `TheiaBiophysics.MassActionCRN.crn_signed_edge_unrealizable_by_nonneg_enzyme`.

1. **Zero-Residual Positive-Cone Compilation (`crn_positive_cone_qss_conservation_and_target`):** For any positive-cone `ARCHĒ` hypergraph ($s_e \in \{0, +1\}$, nonnegative states $z \ge 0$ and inputs $u \ge 0$), associating each site $i$ with a conserved unit enzyme pool $E_{\text{free}, i} + E_{\text{cat}, i} + E_{\text{inh}, i} = 1$ (where activating edges $s_e = +1$ sequester enzyme into catalytic complexes $C^+_{i,e}$ and pure shunts $s_e = 0$ sequester enzyme into inhibitory complexes $C^0_{i,e}$) yields exact Michaelis–Menten / Hill quasi-steady-state equilibrium:
   $$E_{\text{free}, i}^* = \frac{g_L}{g_L + u_i + g D_i(z)}, \qquad E_{\text{cat}, i}^* = \frac{u_i + g S_i(z)}{g_L + u_i + g D_i(z)} = F_{\text{ARCHE}, i}(z), \qquad E_{\text{inh}, i}^* = \frac{g(D_i(z) - S_i(z))}{g_L + u_i + g D_i(z)},$$
   with **identically zero conservation residual and identically zero QSS target residual**.
2. **Linear Species/Reaction Complexity & Tikhonov Tracking (`crn_linear_species_and_reaction_complexity`, `crn_tikhonov_qss_tracking_bound`):** Total species and reaction counts scale linearly in $N$ and maximum in-degree $d_{\max}$ (zero combinatorial blowup). Under fast enzyme-binding timescale separation $\varepsilon > 0$ with quasi-steady-state defects bounded by $\varepsilon M_f$ and $\varepsilon M_c$, the catalytic complex error $|E_{\text{cat}} - F_{\text{ARCHE}}|$ is strictly enclosed by a closed-form $O(\varepsilon)$ Tikhonov tracking bound. Live exact witness (`E_free = 16/38, E_cat = 11/38`): `e_star = 11/38`, `actual_error = 0`, certified tight bound **`49/1900`**.
3. **Two Exact Rational Compilations ($g = 11/32, g_L = 1/2, z = 3/4$):**
   - *Unshunted 1-edge $m = 8$ quadratic latch (`[[CircuitTerm(1, 8, (0, 0))]]`):* `3` species ($Z_0, E_0, C^+_{0,0}$), `4` reactions, exact QSS fractions $E_{\text{free}} = \mathbf{32/131}$, $E_{\text{cat}} = \mathbf{99/131}$, $E_{\text{inh}} = 0$ (sum $= 1$, QSS target residual $= 0$).
   - *Shunted 2-edge `python -m theia_biophysics demo` circuit (`[[CircuitTerm(1, 8, (0, 0)), CircuitTerm(0, 2, (0,))]]`):* `4` species ($Z_0, E_0, C^+_{0,0}, C^0_{0,1}$), `6` reactions, exact QSS fractions $E_{\text{free}} = \mathbf{8/41}$, $E_{\text{cat}} = \mathbf{99/164}$, $E_{\text{inh}} = \mathbf{33/164}$ ($8/41 + 99/164 + 33/164 = 1$, target `99/164`, residual `0`).
4. **Sharp Obstruction Wall — Signed Edges Are Non-Realizable (`crn_signed_edge_unrealizable_by_nonneg_enzyme`):** Whenever $u_i + g S_i(z) < 0$ (driven by a negative-sign edge $s_e = -1$), the `ARCHĒ` target is strictly negative (`ol1Target < 0`), so **no nonnegative enzyme complex $E_{\text{cat}} \ge 0$ can realize it** (`crn_signed_edge_counterexample` on `[[CircuitTerm(-1, 4, (0,))]]` refuted fail-closed by `theia_biophysics`!). Realizing signed edges physically requires explicit dual-rail species encoding ($z = z^+ - z^-$).

---

## 5. Unified Divisive Laws Across Ecology, Simplicial Contagion, and Overdamped Homeostasis

The remaining `15` universal `law` theorems in `TheiaBiophysics.{Ecology, Contagion, Homeostasis}` (domain-packaged re-exports from `Theia.Steering.Part12`, `Part11`, `Part13`, and `Part05`) show that the exact same divisive normalization law recovers classical ecological, epidemiological, and physiological phase transitions with exact rational thresholds.

### 5.1 Trophic Ecology (`TheiaBiophysics.Ecology`)

*Lean 4 Anchors:* `TheiaBiophysics.Ecology.ecology_holling_functional_response_isomorphism`, `TheiaBiophysics.Ecology.ecology_holling_type2_vs_type3_prey_refuge`, `TheiaBiophysics.Ecology.ecology_gause_competitive_exclusion`, `TheiaBiophysics.Ecology.ecology_keystone_predator_invasion_permanence`, `TheiaBiophysics.Ecology.ecology_overharvesting_global_extinction`.

1. **Holling Type II ($k = 1$) vs. Type III ($k = 2$) Prey Refuge (Holling 1959):** A single divisive `ARCHĒ` edge of multiplicity $m$ and order $k$ produces exact Holling functional response $F_k(n) = \frac{m g n^k}{g_L + m g n^k}$ (`ecology_holling_functional_response_isomorphism`). Per-capita predation $F_k(n)/n$ is strictly **decreasing** in prey density $n$ for Type II ($k = 1$, destabilizing rare prey), whereas for Type III ($k = 2$) it is strictly **increasing** at low density ($0 < n_1 < n_2$ near $0$), creating a low-density prey refuge (`ecology_holling_type2_vs_type3_prey_refuge`).
   - *Exact Parameters & Live Output:* $\alpha = 4, n_1 = 1/10, n_2 = 1/5 \implies$ Holling II per-capita predation drops **`20/7 -> 20/9`**; Holling III rises **`5/13 -> 20/29`**.
2. **Gause Competitive Exclusion vs. Order-3 Keystone Predator Coexistence (Gause 1934; Paine 1966):** Under pure cross-shunting competition ($a = 1/2, m = 4, c_{\text{cr}} = 6, z_s = 3/5, z_w = 1/5$), the stronger competitor (`72/157`) strictly suppresses the weaker (`8/213`) (`ecology_gause_competitive_exclusion`). Introducing an order-3 keystone predator selectively shunting the dominant competitor ($d_{\text{key}} = 8, z_p = 1/2, z_{\text{inv}} = 1/5$) lifts the rare invader's per-capita growth to **`40/73 > 1/2`** (`ecology_keystone_predator_invasion_permanence`).
3. **Overharvesting Global Extinction:** Whenever harvesting shunt $H$ pushes $m \le a + H$, every positive population contracts monotonically toward extinction (`ecology_overharvesting_global_extinction`; at $a = 1/2, H = 2, m_g = 2, z = 1/2, \tau = 0$, next state contracts to **`2/7`**).

### 5.2 Simplicial Contagion (`TheiaBiophysics.Contagion`)

*Lean 4 Anchors:* `TheiaBiophysics.Contagion.contagion_order1_transcritical_threshold`, `TheiaBiophysics.Contagion.contagion_simplicial_order2_critical_mass`, `TheiaBiophysics.Contagion.contagion_simplicial_patient_zero_extinction`, `TheiaBiophysics.Contagion.contagion_critical_quarantine_shunt_eradication`, `TheiaBiophysics.Contagion.contagion_quarantine_all_time_suppression`.

1. **Order-1 Transcritical Bifurcation vs. Order-2 Simplicial Discontinuity (Iacopini et al. 2019):** Pairwise ($k = 1$) contagion exhibits a smooth transcritical threshold at $R_0 = M_1 / a = 1$ (`contagion_order1_transcritical_threshold`; at $a = 1/2, M_1 = 2, z = 1/4$, $R_0 = \mathbf{4} > 1$ with exact endemic fixed point $z^* = \mathbf{3/4}$). By contrast, pure order-2 simplicial contagion (every activating hyperedge requires $\ge 2$ distinct infected neighbors) annihilates **any isolated single patient zero in exactly 1 tick** (`contagion_simplicial_patient_zero_extinction`; at $n = 3, z_0 = 4/5$, state drops to **`[0, 0, 0]`** in 1 step), while sustaining an explosive bistable outbreak once $M_2 > 4 a$ (`contagion_simplicial_order2_critical_mass`).
2. **Exact Quarantine Shunt Eradication:** Adding quarantine shunt multiplicity $m_{\text{quar}}$ at quarantine level $z_Q > 0$ globally eradicates an established simplicial outbreak **if and only if** $m_{\text{quar}} > (M_2 / 4 - a)/z_Q$ (`contagion_critical_quarantine_shunt_eradication`, `contagion_quarantine_all_time_suppression`). Exact witness ($a = 1/2, M_2 = 11/4, z_Q = 1, m_{\text{quar}} = 1, z = 3/4$): critical quarantine threshold $m_{\text{quar}}^* = \mathbf{3/16}$ ($\rho^2 = 11/24$), driving $z = 3/4 \mapsto \mathbf{33/65} < 3/4$!

### 5.3 Overdamped Opponent-Shunt Homeostasis (`TheiaBiophysics.Homeostasis`)

*Lean 4 Anchors:* `TheiaBiophysics.Homeostasis.homeostasis_overdamped_pure_shunt_no_overshoot`, `TheiaBiophysics.Homeostasis.homeostasis_opponent_shunt_integral_contraction`, `TheiaBiophysics.Homeostasis.homeostasis_signed_integrator_ringing_converse`, `TheiaBiophysics.Homeostasis.homeostasis_dale_opponent_balance_and_scale_invariance`, `TheiaBiophysics.Homeostasis.homeostasis_bistable_switch_mismatch_radius_iff`.

1. **Zero-Overshoot Opponent-Shunt Control vs. Signed Linear Ringing:** Under canonical Dale-compliant opponent-shunt integral control (`homeostasis_dale_opponent_balance_and_scale_invariance`, `homeostasis_overdamped_pure_shunt_no_overshoot`), step size $\eta \le \frac{g_L^2}{g m_e (g_L + 2 g m_s)}$ guarantees **strict monotone contraction with zero overshoot** (`homeostasis_opponent_shunt_integral_contraction`). By contrast, a high-gain signed linear integrator $x_{t+1} = x_t + K(x_{\text{step}} - x_t)$ with $K > 1$ obeys $x_t - x_{\text{step}} = (1 - K)^t (x_0 - x_{\text{step}})$, ringing with alternating sign reversals and diverging whenever $K > 2$ (`homeostasis_signed_integrator_ringing_converse`).
   - *Exact Parameters & Live Output:* $g = 11/32, g_L = 1/2, m_e = m_s = 4, \eta = 1/20, x_{\text{step}} = 3/4, \hat x_0 = 1/4, K_{\text{lin}} = 5/2$, `6` ticks: exact stability ceiling $\eta \le \mathbf{8/143}$ (`0.05594...`), yielding monotone zero-overshoot convergence (final residual `~0.040236`), while the linear adversary oscillates wildly to **`729/128 = 5.6953125`**.
2. **Exact Bistable Switch Mismatch Radius (`homeostasis_bistable_switch_mismatch_radius_iff`):** Under relative parameter mismatch $|\delta_a|, |\delta_m| \le \delta < 1$, a bistable biological switch ($m > 4 a$) remains strictly supercritical for all worst-case perturbations **if and only if** $\delta < \frac{m - 4 a}{m + 4 a}$. At $(a = 1/2, m = 11/4, \delta = 1/10)$, the exact mismatch radius is **`3/19`** (`0.15789... > 1/10`); mismatch exceeding `3/19` collapses bistability!

---

## 6. Pure Exact-Rational Semantic `C14` v3 Verification, Reproducibility, and Honest Limits

### 6.1 Fail-Closed Pure-`Fraction` Verification Architecture (`theia_biophysics/semantic_c14.py`)

Every one of the `22` executable demonstrations in `theia_biophysics.demos.run_all_biophysics_demos()` (`20` positive applicable theorems + `2` planted counterexamples refuted fail-closed: `genetic_even_parity_counterexample` and `crn_signed_edge_counterexample`) is governed by `semantic_c14.py`:

- **Exact Dyadic `Fraction` Arithmetic (`exact_dyadic`):** Zero `float` tolerances, zero `.limit_denominator` approximations; refuses `bool`, `numpy.bool_`, `NaN`, `Inf`, empty sequences, and mismatched dimensions (`16`-class `B4` admission).
- **Strict Receipt Integrity (`verify_biophysics_semantic_c14_v3_receipt`):** Refuses vacuous empty `premise_discharge = {}`, requires strict `type(...) is bool` on all verdict booleans, enforces the 4-state `certificate_status` contract (`"exact"`, `"refuted"`, `"conditional"`, `"bounded_incomplete"`), blocks `algebraic_identity` receipts from emitting statistical/probabilistic keys (`var_total`/`VAR_TOTAL`) recursively, and preserves exact `mathematical_extent` (`36/39` `law` vs. `3/39` `point`) and `model_regime` labels (`monomial`, `hard_clip`, `arche_divisive`, `three_model_comparison`).

### 6.2 Offline Zero-Torch Reproducibility (Python 3.10+ Compatible)

```bash
# 1. Build Lean 4 package (0 sorry, 0 warnings)
# Clone from github.com/OperatorPhoenix/theia-biophysics
cd theia-biophysics
lake build TheiaBiophysics --wfail

# 2. Install Python packages and run all 22 exact-rational C14 v3 demos (Python 3.10+ safe)
pip install arche-dynamics theia-dynamics theia-biophysics
python -I -B -O -X utf8 -m theia_biophysics demo
python -I -B -O -X utf8 -c "import theia_biophysics as tb; r = tb.run_all_biophysics_demos(); print(r['demos_executed'], r['c14_v3_receipts_verified'], r['positive_applicable'], r['counterexamples_refuted'])"
```

### 6.3 Honest Biophysical Scope Limits

1. **Deterministic Mean-Field / QSS Kinetics vs. Stochastic Master Equations:** All Lean 4 proofs in `TheiaBiophysics.*` analyze exact discrete-time recurrences and deterministic mass-action / Tikhonov-QSS equations. They do **not** claim equivalence to finite-copy-number stochastic chemical master equations (Gillespie noise) or wet-lab experimental validation.
2. **Fixed-Point Existence vs. Local Stability:** `arche_divisive_prion_m6_vs_m8_shunt_filter` proves existence of $z^* = (1 + \sqrt{13/88})/2 \in (0, 1)$; local attracting stability on the upper saddle-node branch is established separately via `contagion_simplicial_order2_critical_mass` and `P01`.
3. **Finite-Ring Conformer Scope:** `conformerDegree8_Z11_exact_154_and_twoConformer_165` holds strictly at $N = 11$ (`extent = "point"`).

---

## 7. Verified Primary Literature and Conclusion

### 7.1 Primary Prior-Art Positioning

- **Prebiotic Autocatalysis & Enzyme Kinetics:** Eigen, M. (1971), *Selforganization of matter and the evolution of biological macromolecules*, Naturwissenschaften 58, 465–523 (DOI: `10.1007/BF00623322`); Michaelis, L., & Menten, M. L. (1913), *Die Kinetik der Invertinwirkung*, Biochemische Zeitschrift 49, 333–369; Tikhonov, A. N. (1952), *Systems of differential equations containing small parameters in the derivatives*, Matematicheskii Sbornik 31(73), 575–586; Feinberg, M. (2019), *Foundations of Chemical Reaction Network Theory*, Applied Mathematical Sciences Vol. 202, Springer (DOI: `10.1007/978-3-030-03858-8`, synthesizing classical Horn–Jackson–Feinberg CRN theory).
- **Divisive Normalization, Ecology & Simplicial Contagion:** Carandini, M., & Heeger, D. J. (2012), *Normalization as a canonical neural computation*, Nature Reviews Neuroscience 13, 51–62 (DOI: `10.1038/nrn3136`); Holling, C. S. (1959), *The components of predation as revealed by a study of small-mammal predation of the European pine sawfly*, The Canadian Entomologist 91(5), 293–320 (DOI: `10.4039/Ent91293-5`); Gause, G. F. (1934), *The Struggle for Existence* (Williams & Wilkins, Baltimore); Paine, R. T. (1966), *Food web complexity and species diversity*, The American Naturalist 100(910), 65–75 (DOI: `10.1086/282400`); Iacopini, I., Petri, G., Barrat, A., & Latora, V. (2019), *Simplicial models of social contagion*, Nature Communications 10, 2485 (DOI: `10.1038/s41467-019-10431-6`).

### 7.2 Conclusion

Standing completely independent of `FormalMathematics.*` (`P07A`/`P07B`), `P07C` demonstrates that formalizing dynamical-model boundaries inside Lean 4 (`39` audited primary theorems, `0` unused binders, `0` circular hypotheses) paired with pure-`Fraction` Semantic `C14` v3 runtime certificates (`22/22` verified) resolves concrete regime confusions in pre-genetic autocatalysis while unifying positive-cone mass-action enzyme compilation, trophic ecology, simplicial contagion, and zero-overshoot opponent-shunt homeostasis under a single auditable divisive law.

---

## 8. References

1. Matteo Carandini, & David J. Heeger (2012). *Normalization as a canonical neural computation*. Nature Reviews Neuroscience, 13, 51-62 (published online Nov 2011; print issue Jan 2012). `DOI: 10.1038/nrn3136`.
2. Manfred Eigen (1971). *Selforganization of matter and the evolution of biological macromolecules*. Naturwissenschaften, 58(10), 465-523. `DOI: 10.1007/BF00623322`.
3. Martin Feinberg (2019). *Foundations of Chemical Reaction Network Theory*. Applied Mathematical Sciences, Vol. 202, Springer. `DOI: 10.1007/978-3-030-03858-8`.
4. Georgy Frantsevich Gause (1934). *The Struggle for Existence*. Williams & Wilkins, Baltimore, MD (1934). `DOI: 10.5962/bhl.title.4489 (Biodiversity Heritage Library)`.
5. Crawford Stanley Holling (1959). *Some Characteristics of Simple Types of Predation and Parasitism*. The Canadian Entomologist, 91(7), 385-398. `DOI: 10.4039/Ent91385-7`.
6. Iacopo Iacopini, Giovanni Petri, Alain Barrat, & Vito Latora (2019). *Simplicial models of social contagion*. Nature Communications, 10, Article 2485. `DOI: 10.1038/s41467-019-10431-6`.
7. Leonor Michaelis, & Maud Leonora Menten (1913). *Die Kinetik der Invertinwirkung*. Biochemische Zeitschrift, 49, 333-369 (1913); English translation: Johnson & Goody (2011), FEBS Letters 585(18), 2837-2841. `DOI: 10.1016/j.febslet.2011.07.019 (2011 historical translation)`.
8. Robert T. Paine (1966). *Food Web Complexity and Species Diversity*. The American Naturalist, 100(910), 65-75. `DOI: 10.1086/282400`.
9. Andrey Nikolayevich Tikhonov (1952). *Systems of differential equations containing small parameters in the derivatives*. Matematicheskii Sbornik (N.S.), 31(73), No. 3, 575-586. `Math-Net.Ru: sm5548 (Mat. Sb., 31(73):3, 575-586, 1952)`.
