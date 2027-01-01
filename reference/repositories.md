# Repository Directory: Choosing the Right Package for Your Question

Match the question you want to answer, the system you want to diagnose, or the proof you want to inspect to a standalone repository below.

Every repository stands on its own under `https://github.com/OperatorPhoenix/<slug>` (`MITNC-1.1` (`LicenseRef-MITNC-1.1`)). Each entry links to its tight human-first `README.md` and its comprehensive `REFERENCE.md` agent/specialist specification in this staging tree, alongside its target GitHub URL.

> **Architectural note:** These nineteen repositories do **not** all descend from one equation. Exact floating-point arithmetic, cellular-sheaf clearing, Boolean complexity, and white-box neural analysis stand on independent mathematical foundations separate from saturating hypergraph dynamics.

---

## 1. Auditing Neural Networks, Training Credit, and Numerical Reliability

Start here to inspect trained models from raw weights, certify compressed inference, check RLHF/DPO credit attribution and preference limits, or verify that floating-point arithmetic and software certificates cannot fail without warning.

| Repository (`README` · `REFERENCE`) | What You Can Use It For | PyPI / Python Import | Lean 4 Root | Target GitHub URL |
| :--- | :--- | :--- | :--- | :--- |
| [`atlas-whitebox`](https://github.com/OperatorPhoenix/atlas-whitebox) · [`REF`](https://github.com/OperatorPhoenix/atlas-whitebox/blob/main/REFERENCE.md) | Recompute transformer attention and SwiGLU outputs from weights (`residual -> 0`), compute exact normalized-readout flip radii under near-cancellation, and decompose post-training weight edits across four nonlinear channels before installation. | `atlas-whitebox` (`v0.1.6`) · `import atlas_whitebox` | `AtlasWhitebox` | `OperatorPhoenix/atlas-whitebox` |
| [`algebraic-inference`](https://github.com/OperatorPhoenix/algebraic-inference) · [`REF`](https://github.com/OperatorPhoenix/algebraic-inference/blob/main/REFERENCE.md) | Certify when a local linear or multi-chart approximation returns the same winning token as a full model. Catches binary64 cancellation (`2^-53`) and subnormal underflow (`2^-600`) traps and escalates uncertain queries fail-closed. | `algebraic-inference` (`v0.1.6`) · `import algebraic_inference` | `AlgebraicInference` | `OperatorPhoenix/algebraic-inference` |
| [`sequence-optim`](https://github.com/OperatorPhoenix/sequence-optim) · [`REF`](https://github.com/OperatorPhoenix/sequence-optim/blob/main/REFERENCE.md) | Separate true token-by-token martingale credit attribution from correlated noise masked by float tolerances, compute cyclic Condorcet preference error floors (`1/18` directed-cycle bound), and analyze hybrid sequence/optimizer geometry. | `sequence-optim` (`v0.1.6`) · `import sequence_optim` | `SequenceOptim` | `OperatorPhoenix/sequence-optim` |
| [`exact-numerics`](https://github.com/OperatorPhoenix/exact-numerics) · [`REF`](https://github.com/OperatorPhoenix/exact-numerics/blob/main/REFERENCE.md) | Test whether parallel reduction order or IEEE-754 rounding (`binary32`, `bf16`, signed zero `-0.0`) can reverse a numerical conclusion, distinguish certified zero error from an unavailable analytical bound (`None`), and verify exact tree-ensemble checkpoints. | `exact-numerics` (`v0.1.6`) · `import exact_numerics` | `ExactNumerics` | `OperatorPhoenix/exact-numerics` |
| [`verification-kernel`](https://github.com/OperatorPhoenix/verification-kernel) · [`REF`](https://github.com/OperatorPhoenix/verification-kernel/blob/main/REFERENCE.md) | Build zero-trust exact rational verifiers and immutable evidence receipts that refuse `NaN`, floating-point drift, empty checks, and mutable payload tampering fail-closed. | `verification-kernel` (`v0.1.6`) · `import verification_kernel` | `VerificationKernel` | `OperatorPhoenix/verification-kernel` |

---

## 2. Understanding Saturating Network Dynamics and Simplification Limits

Turn to these two repositories when analyzing whether a network of interacting parts holds memory, coordinates without a central clock, survives faulty nodes, or compresses into a smaller macro-model without distorting dynamics, or when you need standalone pure-mathematics lower bounds and algebraic obstructions.

| Repository (`README` · `REFERENCE`) | What You Can Use It For | PyPI / Python Import | Lean 4 Root | Target GitHub URL |
| :--- | :--- | :--- | :--- | :--- |
| [`arche-dynamics`](https://github.com/OperatorPhoenix/arche-dynamics) · [`REF`](https://github.com/OperatorPhoenix/arche-dynamics/blob/main/REFERENCE.md) | Compute exact phase collapse thresholds (`tau = 0` vs. `tau > 0`), rate-dependent extinction vs. geometric decay tails, quorum latency (`2L - 1`), arity-compensated macro-model lifts, and synchronous vs. asynchronous Byzantine consensus walls. | `arche-dynamics` (`v0.1.6`) · `import arche_dynamics as arche` | `Arche` | `OperatorPhoenix/arche-dynamics` |
| [`formal-mathematics`](https://github.com/OperatorPhoenix/formal-mathematics) · [`REF`](https://github.com/OperatorPhoenix/formal-mathematics/blob/main/REFERENCE.md) | Use standalone Lean 4 proofs and exact algebraic certifiers across Boolean Fourier sensitivity, Strassen tensor-rank and discrepancy bounds, constraint-satisfaction polymorphism walls, Hamming `CAT(0)` failure, and prime-carry / $q$-deformation / Mahler identities. | `formal-mathematics` (`v0.1.6`) · `import formal_mathematics` | `FormalMathematics` | `OperatorPhoenix/formal-mathematics` |

---

## 3. Diagnosing Systems, Clockless Hardware, Algorithms, and Biophysics

These four packages cover behavioral state reduction, pre-intervention counterfactual testing, clockless ratiometric circuit compilation, positive-cone algorithm oracles, and biophysical kinetics reconciliation.

| Repository (`README` · `REFERENCE`) | What You Can Use It For | PyPI / Python Import | Lean 4 Root | Target GitHub URL |
| :--- | :--- | :--- | :--- | :--- |
| [`theia`](https://github.com/OperatorPhoenix/theia) · [`REF`](https://github.com/OperatorPhoenix/theia/blob/main/REFERENCE.md) | Run non-invasive dynamical readout, test whether a system compresses to a minimal behaviorally equivalent quotient (with honest `bounded_incomplete` reporting when ROBDD budgets are hit), and simulate structural repairs before applying them. | `theia-dynamics` (`v0.1.6`) · `import theia_dynamics as theia` | `Theia` | `OperatorPhoenix/theia` |
| [`theia-silicon`](https://github.com/OperatorPhoenix/theia-silicon) · [`REF`](https://github.com/OperatorPhoenix/theia-silicon/blob/main/REFERENCE.md) | Compile bounded finite-state interlocks and arbiters into clockless dual-rail ratiometric circuits and IEEE-1364 Verilog, pruning redundant registers via forward bisimulation while refusing leaking counterexamples fail-closed. | `theia-silicon` (`v0.1.6`) · `import theia_silicon` | `TheiaSilicon` | `OperatorPhoenix/theia-silicon` |
| [`theia-algorithms`](https://github.com/OperatorPhoenix/theia-algorithms) · [`REF`](https://github.com/OperatorPhoenix/theia-algorithms/blob/main/REFERENCE.md) | Test ten certified positive-cone realizations of classical algorithms, error-correcting codes, sparse sensing, causal `do(X)` clamping, and idealized passive Kirchhoff/cryo-QEC models paired with independent exact Python oracles. | `theia-algorithms` (`v0.1.4`) · `import theia_algorithms` | `TheiaAlgorithms` | `OperatorPhoenix/theia-algorithms` |
| [`theia-biophysics`](https://github.com/OperatorPhoenix/theia-biophysics) · [`REF`](https://github.com/OperatorPhoenix/theia-biophysics/blob/main/REFERENCE.md) | Compare unnormalized monomial, hard-clipped, and canonically normalized divisive models of pre-genetic autocatalysis, mass-action chemical reaction networks, enzymatic inhibition, trophic coexistence, and homeostatic switches. | `theia-biophysics` (`v0.1.4`) · `import theia_biophysics` | `TheiaBiophysics` | `OperatorPhoenix/theia-biophysics` |

---

## 4. Diagnosing Organizations, Multi-Agent Swarms, Financial Clearing, and Agency

Look here for zero-text organizational screening, survivable repair scheduling under scarce budgets, discrete payment clearing and exact Hodge flows, and relational-agency diagnostics separating persistent substrate state from transient reading and causal actionability.

| Repository (`README` · `REFERENCE`) | What You Can Use It For | PyPI / Python Import | Lean 4 Root | Target GitHub URL |
| :--- | :--- | :--- | :--- | :--- |
| [`theia-communities`](https://github.com/OperatorPhoenix/theia-communities) · [`REF`](https://github.com/OperatorPhoenix/theia-communities/blob/main/REFERENCE.md) | Screen interaction timing and handoff topology (without reading message text) for onboarding overload, maintainer bottlenecks, and post-crisis rigidity, and compute exact feasible repair schedules where greedy heuristics fail. | `theia-communities` (`v0.1.6`) · `import theia_communities` | `TheiaCommunities` | `OperatorPhoenix/theia-communities` |
| [`theia-swarms`](https://github.com/OperatorPhoenix/theia-swarms) · [`REF`](https://github.com/OperatorPhoenix/theia-swarms/blob/main/REFERENCE.md) | Detect rubber-stamp review shortcuts, high-blast-radius unverified actions, sleeper-agent escalation timing, and perverse incentives in multi-agent workflows using structural action-and-verification geometry. | `theia-swarms` (`v0.1.6`) · `import theia_swarms` | `TheiaSwarms` | `OperatorPhoenix/theia-swarms` |
| [`economic-networks`](https://github.com/OperatorPhoenix/economic-networks) · [`REF`](https://github.com/OperatorPhoenix/economic-networks/blob/main/REFERENCE.md) | Check whether an interconnected payment network has a valid discrete-cent clearing fixed point (catching cases where the greatest feasible subsolution misses a smaller fixed point), compute exact rational cellular-sheaf Hodge decompositions, and audit Shapley power bounds. | `economic-networks` (`v0.1.6`) · `import economic_networks` | `EconomicNetworks` | `OperatorPhoenix/economic-networks` |
| [`relic`](https://github.com/OperatorPhoenix/relic) · [`REF`](https://github.com/OperatorPhoenix/relic/blob/main/REFERENCE.md) | Run exact relational-agency lenses across the 3-axis Having-vs.-Reading taxonomy `(L, U, A)` (substrate persistence, automatic live updating, native forward access, kept distinct from downstream causal shunt actionability), measure `21x` near-cancellation fragility in signed memory, audit asymmetric threat-vs.-reward decay, and test 3-cycle cutset opacity. | `relic-lenses` (`v0.1.6`) · `import relic_lenses` | `Relic` | `OperatorPhoenix/relic` |

---

## 5. Studying Experience-Driven Development and Emergent Physical Objects

The final four repositories support embodied developmental physics without coordinate crutches and discrete emergent-matter experiments from uniform microscopic rules.

| Repository (`README` · `REFERENCE`) | What You Can Use It For | PyPI / Python Import | Lean 4 Root | Target GitHub URL |
| :--- | :--- | :--- | :--- | :--- |
| [`physis`](https://github.com/OperatorPhoenix/physis) · [`REF`](https://github.com/OperatorPhoenix/physis/blob/main/REFERENCE.md) | Verify continuous developmental physics contracts (`D1`–`D6`, `PL1`–`PL7`), discrete positive-cone embodied dynamics, and the continuous–discrete bridge (`Physis.Bridge`) with its five conditional obstructions. | `physis-dynamics` (`v0.1.4`) · `import physis_dynamics as physis` | `Physis` | `OperatorPhoenix/physis` |
| [`physis-worlds`](https://github.com/OperatorPhoenix/physis-worlds) · [`REF`](https://github.com/OperatorPhoenix/physis-worlds/blob/main/REFERENCE.md) | Construct and audit cheat-proof, zero-proprietary blind physical worlds enforcing egocentric-only sensing, quiescent rest stationarity, unbroken `in_play == 1` continuity, and conserved resource dynamics. | `physis-worlds` (`v0.1.4`) · `import physis_worlds` | Pure Python | `OperatorPhoenix/physis-worlds` |
| [`physis-lab`](https://github.com/OperatorPhoenix/physis-lab) · [`REF`](https://github.com/OperatorPhoenix/physis-lab/blob/main/REFERENCE.md) | Run reproducible developmental experiments, non-invasive trajectory readouts, experienced-vs.-newborn ablation controls, and the eight-regime `R1`–`R8` developmental benchmark suite. | `physis-lab` (`v0.1.4`) · `import physis_lab` | Pure Python | `OperatorPhoenix/physis-lab` |
| [`genesis`](https://github.com/OperatorPhoenix/genesis) · [`REF`](https://github.com/OperatorPhoenix/genesis/blob/main/REFERENCE.md) | Study how persistent localized patterns, stationary and traveling 4-tick internal clocks, and 6-step blind motion prediction (`0/6,130` isolated errors; breaks on collisions) emerge from a uniform saturating rule, alongside proved conservation obstructions. | `genesis-dynamics` (`v0.1.4`) · `import genesis_dynamics as genesis` | `Genesis` | `OperatorPhoenix/genesis` |

---

## Optional Companion Software, Demos, and Offline Browsers

None of the reading guides, manuscripts, or standalone packages above require launching a web application. Readers who want optional visual exploration can still use two offline companions:

- An untouched offline static site, searchable Theorem Explorer, and interactive Scientific Gallery sit alongside this GitHub-first Markdown library (see [REPRODUCING.md](../REPRODUCING.md) for verification details).
- Both `theia-dynamics` and `physis-lab` include optional command-line simulation and readout utilities documented in their individual `REFERENCE.md` files.
