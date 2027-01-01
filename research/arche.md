# ARCHĒ: Saturating Hypergraph Dynamics

When interacting units excite and inhibit one another through bounded divisive feedback, four structural questions govern what the network can do. Can it retain a memory after external input stops? How can identical components take turns without a central clock? How quickly and reliably can finite-fan-in voters reach consensus under faults? And when can a large network be collapsed into a smaller macro-model without distorting its dynamics?

**ARCHĒ** (ASCII: `ARCHE`, **Saturating Hypergraph Dynamics**) answers those questions through a single local discrete-time law, closed-form thresholds, and proved impossibility walls. Whether the units are neurons in a microcircuit, enzymes sharing a substrate pool, nodes in a consensus fabric, or elements of an analog circuit, these bounds tell you before building a simulator which designs will hold and which simplifications will fail.

---

## How Can I Use This?

Before writing a simulation, picking a coarse-grained model, or laying out a hardware circuit, the formulas below let you check four things by hand or with exact rational arithmetic:

- Compute the exact load where a self-sustaining latch collapses, see how any positive noise deadzone lowers that threshold, and predict whether a decaying trace hits exact zero in finite steps or lingers in a geometric tail.
- Test whether symmetric components can break ties on their own to take turns, and distinguish linear instability at zero deadzone from excitable bistability under a positive deadzone.
- Calculate the tick latency needed to merge votes through finite-fan-in hardware without losing signal margin, and check whether an asynchronous relay permits temporal-skew forgery.
- Verify whether grouping nodes into macro-variables will distort mixed-order interactions, and compute the gain rescaling and multiplicity budget needed to preserve the macro-law.

---

## The Governing Law

Each node $i \in \{0, \dots, N-1\}$ holds a bounded state $z_i(t) \in (-1, 1)$ (or $z_i(t) \in [0, 1)$ in positive-cone circuits) and receives external drive $u_i(t)$ alongside a finite list of incoming multi-input interactions (**hyperedges**) $e \in E(i)$. Each hyperedge carries a sign $s_e \in \{-1, 0, +1\}$ (excitatory, pure denominator shunt, or inhibitory), an integer multiplicity $m_e \in \mathbb{N}^+$, and a product monomial $p_e(z) = \prod_{j \in e} z_j$. Native hardware fabrics cap fan-in arity at $k_e \le 3$ and multiplicity at $m_e \le 8$ so every directed interaction fits a fixed-width 16-bit edge record.

With hyperedge gain $g > 0$, intrinsic leak $g_L > 0$, optional dimensionless tonic shunt $d_i^0 \ge 0$ (physical conductance $D_i^0 = g\,d_i^0$, dimensionless load $c_i = g_L/g + d_i^0$), deadzone threshold $\tau \ge 0$, and per-node update rate $r_i \in (0, 1]$, the update is:

$$
y_i(t) = \frac{u_i(t) + g \sum_{e \in E(i)} s_e\, m_e\, p_e(z(t))}{g_L + |u_i(t)| + g\, d_i^0 + g \sum_{e \in E(i)} m_e\, |p_e(z(t))|},
\qquad
z_i(t+1) = (1 - r_i)\, z_i(t) + r_i\, \mathrm{shrink}_\tau\!\big(y_i(t)\big)
$$

Here $\mathrm{shrink}_\tau(y)$ pulls $y$ toward zero by $\tau$ and sends any $|y| \le \tau$ to exact $0$. Worked constructions use the canonical rational parameters $g = 11/32$, $g_L = 1/2$ (so $g_L/g = 16/11$), and $\tau = 2^{-20}$.

Two confinement facts stay separate. Because the denominator exceeds the numerator magnitude, the single-step target satisfies $|F_i(u, z)| = |\mathrm{shrink}_\tau(y_i)| < 1$ for *any* real state $z$. Multi-tick confinement $|z_i(t)| \le 1$ for all $t \ge 0$ requires two extra conditions: convex rates $r_i \in (0, 1]$ and initial states $|z_i(0)| \le 1$. Over-relaxing ($r_i > 1$) can push a trajectory outside $[-1, 1]$ in one tick even though the target stays inside $(-1, 1)$.

---

## Four Concrete Uses and Worked Arithmetic Examples

### 1. Computing Memory Collapse Thresholds, Deadzone Shifts, and Extinction Kinematics

Consider a self-sustaining quadratic latch ($u = 0$, multiplicity $m_s$, dimensionless load $c = g_L/g + d^0$). Because $(1 - r)z + r F(z) = z$ holds if and only if $F(z) = z$, every relaxation rate $r \in (0, 1]$ shares the same fixed points.

**Smooth limit ($\tau = 0$).** Solving $z = \frac{m_s z^2}{c + m_s z^2}$ for $z > 0$ gives $z^2 - z + c/m_s = 0$, with positive roots $z_\pm = \frac{1 \pm \sqrt{1 - 4c/m_s}}{2}$. Memory persists if and only if $c \le c^*(m_s, 0) = m_s / 4$, with saddle-node coordinate $z_{\text{sn}}(0) = 1/2$. At canonical parameters ($g_L/g = 16/11$):

- An $m_s = 4$ latch has $c^*(4, 0) = 1 < 16/11$ and cannot self-sustain even at zero external shunt.
- An $m_s = 6$ latch survives up to $c^*(6, 0) = 3/2$ (shunt margin $d_{\text{crit}}^0 = 1/22 \approx 0.0455$).
- An $m_s = 8$ latch survives up to $c^*(8, 0) = 2$ (shunt margin $d_{\text{crit}}^0 = 6/11 \approx 0.5455$).

That gap enables selective sleep pruning with a single uniform shunt. Setting $d_{\text{sleep}} = 1/4$ (conductance $D_{\text{sleep}} = g/4 = 11/128$) raises the load to $c = 16/11 + 1/4 = 75/44 \approx 1.7045$. That value sits above $3/2$, erasing $m_s = 6$ traces, yet stays below $2$, preserving $m_s = 8$ cores near $z^* \approx 0.6922$. If surface traces and revisable deep cores share equal multiplicity ($m = 7$), however, a single-phase uniform shunt erases unrehearsed deep cores along with surface traces. Protecting equal-multiplicity cores requires two orthogonal sleep phases.

**How positive deadzone ($\tau > 0$) shifts the threshold.** Turning on any deadzone $\tau > 0$ changes the fixed-point curve to $c(z; m_s, \tau) = \frac{m_s z^2 (1 - \tau - z)}{z + \tau}$. Maximizing over $z$ yields the exact saddle-node coordinate (independent of $m_s$ and $r$):

$$
z_{\text{sn}}(\tau) = \frac{1 - 4\tau + \sqrt{1 + 8\tau}}{4} < \frac{1}{2}, \qquad c^*(m_s, \tau) < \frac{m_s}{4}.
$$

Even the small canonical deadzone $\tau = 2^{-20}$ lowers the $m_s = 8$ critical load from $2$ to $c^*(8, 2^{-20}) \approx 1.99999237$. Right at the rim, a smooth $\tau = 0$ formula overestimates stability.

**Single-rate extinction ($r = 1$) vs. fractional-rate geometric tails ($0 < r < 1$).** Above the collapse load ($c > c^*$), the update rate $r$ determines whether a decaying state ever reaches zero. Take $m_s = 6$, $d^0 = 1/4$, $g = 11/32$, $g_L = 1/2$, $\tau = 1/16$, and $z(0) = 1/16$. The pre-shrinkage target is:

$$
T\!\left(\frac{1}{16}\right) = \frac{\frac{11}{32}\cdot 6 \cdot \frac{1}{256}}{\frac{1}{2} + \frac{11}{32}\left(6\cdot\frac{1}{256} + \frac{1}{4}\right)} = \frac{11}{811} \approx 0.013564 < \frac{1}{16} = \tau,
$$

so $\mathrm{shrink}_\tau(T(1/16)) = 0$. At **single rate $r = 1$**, $z(1) = 0$ in one step (and starting from $z(0) = 1/2$ at canonical $\tau = 2^{-20}$, $z(t)$ hits exact zero at tick $12$). At **fractional rate $r = 1/2$**, the $(1 - r)z(t)$ retention term blocks exact extinction for every finite tick. Once inside the deadzone, the state follows $z(t_0 + d) = (1 - r)^d z(t_0) > 0$: from $z(0) = 1/16$, $z(t) = 2^{-(t+4)} > 0$ for every $t \ge 0$, and from $z(0) = 1/2$ at $\tau = 2^{-20}$, $z(30) \approx 1.288 \times 10^{-5} > 0$ long after the $r = 1$ latch has vanished.

### 2. Coordinating Turn-Taking Without a Central Clock and Diagnosing Oscillators

If two identical nodes share symmetric wiring and start at equal states $z_1(0) = z_2(0)$, graph-automorphism equivariance locks them at $z_1(t) = z_2(t)$ for all $t \ge 0$. A symmetric network cannot break ties on its own to establish time-division turn-taking (TDMA). Breaking the symmetry through wiring or initial state breaks the automorphism orbit and yields 1-tick arbitration.

Chiral excitatory-inhibitory rings expose a second trap when carrying linear analysis into deadzone networks. At $\tau = 0$, a complex-conjugate eigenvalue crossing $|\lambda| > 1$ proves linear instability of the origin, which is weaker than proving a global nonlinear Hopf limit cycle. Once $\tau > 0$, every small perturbation lands inside the deadzone and maps to $0$, so the Jacobian at the origin vanishes. No linear Hopf bifurcation from the origin exists for $\tau > 0$. Instead, the ring enters an **excitable bistable regime** where small noise dies to zero while finite-amplitude rotating waves persist above threshold.

### 3. Designing Bounded-Fan-In Consensus Trees and Avoiding Asynchronous Forgery

Hardware fan-in limits ($k_e \le 3$, $m_e \le 8$) rule out arbitrary-fan-in voting in a single hop. Cascading raw cubic hyperedges across $L$ hops also erodes signal amplitude exponentially: from $z_0 = 1$ at canonical constants, a raw cubic chain drops to $0.846$ at hop 1, $0.769$ at hop 2, and $0.502$ by hop 7.

To hold voting margins above $3/5$ at arbitrary voter count $K$, every ternary merge layer needs a 1-tick quadratic gain-restoration layer before the next merge. A balanced ternary tree of logical merge depth $L = \lceil \log_3 K \rceil$ therefore spends $L$ merge ticks plus $L - 1$ intermediate restoration ticks, for an exact synchronous physical latency of:

$$
T_{\text{phys}}(K) = 2L - 1 = 2\lceil \log_3 K \rceil - 1.
$$

| Voter Count $K$ | Merge Depth $L = \lceil \log_3 K \rceil$ | Restoration Stages | Physical Latency $T = 2L - 1$ |
|---:|---:|---:|---:|
| $3$ | $1$ | $0$ | **$1$ tick** |
| $9$ | $2$ | $1$ | **$3$ ticks** |
| $27$ | $3$ | $2$ | **$5$ ticks** |
| $81$ | $4$ | $3$ | **$7$ ticks** |

**Synchronous simultaneous quorum vs. asynchronous temporal-skew forgery.** In a synchronous balanced tree, every root decision combines leaf values from one snapshot tick, so two conflicting values cannot hold simultaneous quorums. An un-gated asynchronous relay that holds earlier sub-quorum pulses breaks that guarantee. In a 9-leaf tree ($6$ honest, $3$ Byzantine) where at most $2$ honest leaves fire on any tick, the synchronous balanced tree outputs $0$, while an un-gated asynchronous relay reaches a forged root output above $3/5$ by tick $5$ even though no simultaneous quorum ever existed. Holding fixed single-epoch support closes this temporal-skew attack for any Byzantine fault bound $f \ge 1$ inside native $k_e \le 3, m_e \le 8$ wiring whenever $2f + 1 \le N$, $2f + 1 \le 3^L$, $0 \le \tau \le 1/64$, and stages follow a synchronous schedule.

### 4. Knowing When a Large Network Can Safely Be Simplified into a Macro-Model

Suppose you collapse $M$ micro-nodes per group (a uniform fiber of size $M$) into one macro-node by averaging states within each fiber. Because products do not commute with averages ($\frac{1}{M}\sum z_a^2 \neq (\frac{1}{M}\sum z_a)^2$), standard partition shortcuts break down in three predictable ways:

1. Equitable partitions (balanced colorings) preserve the macro-dynamics *only* on the synchronized diagonal where every micro-node in a fiber starts at the same value. Off-diagonal states split permanently and fiber-mean projection fails to commute with the update.
2. Shared incoming wiring contracts intra-fiber differences when nodes are interchangeable, yet still fails as an all-state behavioral quotient at every rate $r \in (0, 1]$ if an asymmetric leader latch is present.
3. Holding the same canonical gain $g$ and leak $g_L$ on both the micro-network and macro-network makes an exact all-state fiber quotient impossible for any uniform fiber size $M \ge 2$.

**Exact arity-compensated scaling.** On the nonnegative cone ($s_e \neq -1$, drive $u_0 \ge 0$, states $z \ge 0$, needed so fiber averaging commutes with $|z|$ in the denominator), expanding an arity-$k_e$ macro-edge across fibers of size $M$ creates $M^{k_e}$ micro-terms. In a mixed-arity network combining unary ($k_e = 1$), quadratic ($k_e = 2$), and cubic ($k_e = 3$) edges, naive averaging skews relative weights by factors of $M, M^2, M^3$. Rescaling micro-gain to $g_{\text{micro}} = g / M^{d_{\max}}$ (with leak $g_L$ fixed) and multiplying each arity-$k_e$ edge by $M^{d_{\max} - k_e}$ cancels that distortion ($g_{\text{micro}} \cdot M^{d_{\max} - k_e} \cdot M^{k_e} = g$) and reproduces the unaltered prescribed macro-system from *any* nonnegative microstate.

This exact lift fits inside the native multiplicity cap $m \le 8$ **if and only if** $M^{d_{\max} - k_e} m_e \le 8$. At $d_{\max} = 3$ and $M = 2$, a quadratic macro-edge $(k_e = 2, m_e = 4)$ lifts to micro-multiplicity $2^{3-2}\cdot 4 = 8 \le 8$ and fits natively. Under those same dimensions, a linear macro-edge $(k_e = 1, m_e = 3)$ jumps to $2^{3-1}\cdot 3 = 12 > 8$ and requires multi-stage decomposition. When all edges share uniform arity $k_e = d_{\max}$, $M^0 = 1$, so any $m_e \le 8$ lifts at arbitrary $M$ under $g_{\text{micro}} = g / M^{d_{\max}}$.

For computational expressiveness, positive-cone arity-2 hypergraphs compile any $P$-instruction, $D$-capacity 2-counter Minsky machine on $N = P + 2(D+1)$ nodes with exact noiseless synchronous ($r = 1$) step equality. Universality belongs to the uniform extensible family as register capacity $D$ grows; any fixed-$N$ network has finite capacity $D$.

---

## Role in the Open Library (and What Is Independent)

`ARCHĒ` is the mathematical foundation for the saturating hypergraph dynamics family: the standalone `arche-dynamics` package, downstream simulation, compiler, biophysics, and structural-network packages in `THEIA`, and the discrete side of `PHYSIS`.

Other major parts of the Open Library rest on independent mathematical foundations and do not reduce to the `ARCHĒ` equation:

- `formal-mathematics` is an independent Mathlib library covering Boolean Fourier analysis, Strassen tensor rank, `CAT(0)` metric geometry, constraint-satisfaction polymorphisms, prime-carry cohomology, and Blaschke–Landau–Mahler inequalities.
- `ATLAS` (`atlas-whitebox`, `algebraic-inference`, `verification-kernel`, `exact-numerics`, `sequence-optim`) analyzes static neural-network weights, algebraic inference, IEEE-754 floating-point arithmetic, and preference optimization using exact algebraic and numerical verification independent of `ARCHĒ`.
- `economic-networks` is an independent Layer-1 and `RELIC` companion studying discrete-cent clearing, Hodge decomposition, and multi-bloc voting pivotality.
- `RELIC` formalizes relational, access, and federation frameworks across multi-agent systems.
- Continuous developmental `PHYSIS` evolves via continuous-time differential equations. Its exact one-step correspondence with discrete `ARCHĒ` updates holds under explicit-Euler discretization (`leakyFieldStep`) on nonnegative-cone $\tau = 0$ regimes ($r = \Delta t \cdot \lambda \le 1$), bounded by five conditional obstructions, while general nonlinear conjugacy remains open.

---

## Open Boundaries and Unclaimed Frontiers

Five mathematical frontiers remain open and are not claimed as proved theorems:

1. Tight analog margin lower bounds for arbitrary un-restored multi-hop directed acyclic graphs (DAGs) under positive deadzone, beyond the proved one-hop ceilings and ternary restoration law.
2. Multi-epoch rotating-active asynchronous Byzantine view-change reset beyond fixed-support single-epoch composition, plus optimal $3f + 1$ abstention recovery in pure positive-cone hypergraphs.
3. Optimal multi-stage native $m \le 8$ factorizations when $M^{d_{\max} - k_e} m_e > 8$.
4. Global bifurcation manifolds for asymmetric coupled non-equitable networks under positive deadzone.
5. An empirical bulk-stiffening phase freeze observed in simulations on 17-node complete graphs ($K_{17}$), where dense mutual coupling locks the network; this transition is not yet closed as a Lean theorem.

---

## Going Deeper

- Standalone package and Lean 4 formalization at `github.com/OperatorPhoenix/arche-dynamics` (`pip install arche-dynamics`, `import arche_dynamics as arche`; Mathlib-only Lean 4 root `Arche` with `423` primary theorems across `21` modules: `419` universal `law` theorems and `4` concrete `point` witnesses, `0 sorry`, standard Lean 4 axioms only).
- Full technical manuscript `P01` (*Phase Diagrams, Quorum Latency, Prescribed-Macro Quotients, and Composed Byzantine Consensus in Saturating Multilinear Hypergraphs*), indexed in [PUBLICATIONS.md](../PUBLICATIONS.md).
- Cross-library guides: [DISCOVERIES.md](../DISCOVERIES.md) · [CONNECTIONS.md](../CONNECTIONS.md) · [LIMITATIONS.md](../LIMITATIONS.md) · [REPRODUCING.md](../REPRODUCING.md).
