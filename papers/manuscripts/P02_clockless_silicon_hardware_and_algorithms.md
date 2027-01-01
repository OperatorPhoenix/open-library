# P02 — Positive-Cone Clockless Computation: Dual-Rail Compilation, Incomplete-Quotient Propagation, Ten Certified Algorithm & Hardware Families, and Four-Level Idealized Circuit Scoping

> **Owning Packages:** `theia-dynamics` (`Theia.*`, `import theia_dynamics as theia`), `theia-silicon` (`TheiaSilicon.*`), `theia-algorithms` (`TheiaAlgorithms.*`), atop `arche-dynamics` (`Arche.*`)
> **Repository Hosting:** `github.com/OperatorPhoenix/{theia,theia-silicon,theia-algorithms,arche-dynamics}`
> **Target Release Date:** `January 1, 2027` (`2027-01-01`)
> **Licensing:** Software packages and Lean 4 formalizations are licensed under `MITNC-1.1` (`LicenseRef-MITNC-1.1`); this manuscript is licensed under `MITNC-1.1`.
> **Provenance:** Phoenix directed the scientific questions, architectural boundaries, and adversarial falsification standards. Formal Lean 4 proofs and executable Python verifiers were co-developed with AI research agents and checked independently by the Lean 4 kernel (`0 sorry`, standard axioms `[propext, Classical.choice, Quot.sound]`) and independent exact rational reference oracles.

---

## Abstract

Unconventional computing, neuromorphic hardware, and analog-circuit proposals routinely suffer from two reciprocal failures: formal results are proved on idealized continuous differential equations that silently break when compiled into bounded finite-arity substrates, while physical energy claims ("zero dark power," "cryogenic zero-watt decoding") blur the line between algebraic circuit identities and fabricated silicon measurements. This paper presents a unified, machine-checked compilation and verification stack built strictly inside the bounded positive-cone saturating hypergraph substrate (`s in {0, +1}`, multiplicities `m <= 8`, factor arity `k <= 3`, with soft-threshold deadzone `tau >= 0`). The stack spans four layers: (i) an exact isomorphism between positive-cone divisive targets and passive two-rail (`+1 V` / `0 V`) Kirchhoff resistive dividers under idealized zero off-conductance (`G_off = 0`), paired with proved strictly positive Kirchhoff Joule dissipation lower bounds on irreversible shunt bit erasure and directed phase ratchets; (ii) a formally verified bounded-Python-to-hypergraph silicon compiler (`theia-silicon`) implementing dual-rail Shannon multiplexers, quadratic read-disturb-free fanout repeaters, ROBDD forward-bisimulation quotienting (`682 -> 345` coordinate reduction on an industrial valve controller benchmark), CEGAR counterexample refusal, and clockless `DONE and not BUSY` hybrid co-processor handover; (iii) ten classical algorithmic, coding, control, and idealized hardware families (`theia-algorithms`)—Ford–Fulkerson max-flow/min-cut, bidirectional shortest paths, Knaster–Tarski Horn-SAT and stratified Datalog, tropical Viterbi trellis inference, Pearl `do(X)` causal interventions, QP-free control safety barriers, TDMA / `2L - 1` quorum trees / BFT consensus, cryogenic `d = 3` and `d = 5` QEC syndrome decoders, Pelgrom analog mismatch self-calibration, and Shannon `C_5` zero-error capacity, Hamming `[7,4,3]`, girth-6 Tanner LDPC, and `AG(2,3)` compressed sensing—each paired with an independent exact rational (`fractions.Fraction`) or `GF(2)` Python reference oracle and planted counterexamples; and (iv) a strict four-level hardware claim scoping discipline separating Level-1 idealized circuit equations, Level-2 executable simulations, Level-3 behavioral/RTL verification, and Level-4 physical bench measurements (explicitly unclaimed).

---

## 1. Scientific Stakes, Problem Formulation & Four-Level Hardware Scoping

### 1.1 Why Positive-Cone Divisive Compilation Matters

Digital VLSI executes logic through high-gain switching inverters driven by global clock trees, while classical neural and analog neuromorphic models rely on signed additive synapses (`w_ij in R`) paired with post-hoc clipping or global normalization. Signed additive architectures encounter three structural pathologies when mapped onto passive physical substrates or audited for formal guarantees:

1. **Standing rail-to-rail current burn:** Realizing a negative coupling weight (`s = -1`) in a resistive divider requires an active inverting rail (`-1 V`), which burns strictly positive standing power even when excitatory and inhibitory drives cancel to a zero steady state (`V = 0`).
2. **Unbounded denominator cancellation and silent arithmetic hazards:** Additive signed sums permit catastrophic cancellation and `log(0) = -inf` singularities in probabilistic or tropical inference circuits, breaking exact rational verification.
3. **Unverified abstraction collapse:** Heuristic hardware/circuit compilers routinely merge states or prune registers without machine-checked bisimulation certificates, allowing unmodeled control-plane leaks to escape into deployed netlists.

The positive-cone saturating hypergraph law (`ARCHE` / `THEIA`) restricts every interaction term to either an excitatory conductance (`s = +1`) connected to the `+1 V` supply rail or a pure divisive shunt (`s = 0`) connected to the `0 V` ground rail, with integer multiplicity `1 <= m <= 8` and multilinear factor arity `1 <= k <= 3`. For a hypergraph `G` on `N` coordinates with coupling gain `g > 0`, leak `g_L > 0`, external drive `u : Fin N -> R`, and deadzone `tau >= 0`, the instantaneous target and synchronous update at coordinate `i` are:

```text
S_i(z) = sum_{e in incoming(i)} sign(e) * m_e * prod_{j in factors(e)} z_j
D_i(z) = sum_{e in incoming(i)}           m_e * |prod_{j in factors(e)} z_j|

F_i(z) = (u_i + g * S_i(z)) / (g_L + |u_i| + g * D_i(z))
z_i^+  = shrink_tau(F_i(z))
       = max(0, F_i(z) - tau)   when F_i(z) >= 0,
         min(0, F_i(z) + tau)   when F_i(z) < 0.
```

When `u_i >= 0`, `z_j >= 0`, and every edge satisfies `sign(e) in {0, +1}` (the positive cone), `0 <= S_i(z) <= D_i(z)` holds identically, forcing `0 <= F_i(z) < 1`. Crucially, as established by `Arche.Core.ol1Step_abs_lt_one` (see companion foundational paper `P01`, *ARCHE Saturating Hypergraph Dynamics*, for full proofs of shared `Arche.*` substrate laws `ol1Step_abs_lt_one`, `cts02`, `cts04a`, `cts12`, `cts14a/b`, and `msl4`), this bound certifies **instantaneous target confinement** (`|F_i(z)| < 1`) on every single evaluation; multi-tick relaxed trajectory confinement (`|z_i(t)| <= 1` for all `t >= 0`) requires the additional explicit hypotheses of convex relaxation rates `r_i in (0, 1]` and initial state confinement `|z_i(0)| <= 1`. Whenever an algorithm requires an aggregate integer pure-shunt weight `d > 8` (for example `m_sh_min = 15` in §4.6), the additive denominator `D_i(z)` compiles `d` losslessly into `ceil(d / 8)` parallel positive-cone shunt edges each obeying `1 <= m_e <= 8` (e.g., `8 + 7 = 15`).

### 1.2 The Four-Level Hardware Claim Scoping Contract

A central discipline of this work is preventing mathematical circuit identities from being misread as physical tape-out or laboratory wattage claims. Every hardware, cryogenic, analog, and Kirchhoff claim across `theia-dynamics`, `theia-silicon`, and `theia-algorithms` is explicitly tagged with one of four non-interchangeable levels enforced fail-closed by `theia_algorithms.scoping`:

| Level | Formal Identifier | Exact Scientific Meaning | Status in This Release |
| :---: | :--- | :--- | :---: |
| **1** | `level_1_idealized_mathematical_model` | Exact algebraic and two-rail Kirchhoff nodal identities proved in Lean 4 under idealized zero off-conductance (`G_off = 0`), clean quiescent drive (`G_pos = 0`), and zero parasitic leakage. | **Formally proved (Lean 4)** |
| **2** | `level_2_executable_simulation` | Deterministic exact rational (`fractions.Fraction`) and `float32` hypergraph rollouts checked against independent exact Python reference oracles under `python -I -P -B -O`. | **Verified executable** |
| **3** | `level_3_circuit_behavioral_rtl_verification` | Bit-exact `Q8.16` fixed-point mirrors, synthesizable IEEE-1364 Verilog behavioral parity, and ROBDD/CEGAR formal quotient checks. | **Behavioral parity verified** |
| **4** | `level_4_physical_bench_measurement` | Fabricated CMOS/memristive silicon, subthreshold/gate transistor leakage, interconnect capacitance, and physical cryogenic dilution-refrigerator cooling overhead. | **NONE CLAIMED (`physical_bench_measured = False`)** |

Under this contract, every quiescent `"0.0 W"` or zero-cryo-watt theorem in `Theia.*` and `TheiaAlgorithms.*` holds **strictly at Level 1** under the idealized zero-off-conductance passive circuit equations (`G_off = 0`, `G_pos = 0`). Attempting to emit a Level-4 claim or to smuggle phrases asserting zero physical CMOS leakage or zero physical cryo-cooler wattage into any certificate raises a fail-closed `AlgorithmsRefusal`.

---

## 2. Passive Kirchhoff Divider Isomorphism, Landauer Erasure Heat & Pelgrom Self-Calibration

### 2.1 Exact Nodal Equilibrium & Thomson Minimum Joule Heat

Define on any positive-cone `OneLawHypergraph N` with `u_i >= 0`, `z_j >= 0`, and `sign(e) != -1` the passive `+1 V` rail conductance `G_pos(i)` and `0 V` ground conductance `G_gnd(i)`:

```text
G_pos(i) = u_i + g * sum_{e in incoming(i), sign(e) = +1} m_e * prod_{j in factors(e)} z_j
G_gnd(i) = g_L + g * sum_{e in incoming(i), sign(e) =  0} m_e * prod_{j in factors(e)} z_j
```

**Theorem 2.1 (Passive Kirchhoff Divider Equivalence & Thomson Minimum — Level 1 Idealized `G_off = 0` Model).**
- **Lean 4 Anchors:** `Theia.Steering.Part09.r36_passive_kirchhoff_divider_exact_ol1Target_equivalence`, `Theia.Steering.Part09.r36_thomson_minimum_joule_heat_and_zero_dark_power_identity`, `Theia.Steering.Part09.r36_signed_negative_edge_passive_kirchhoff_impossibility`, `Theia.Steering.Part09.r36_signed_balanced_pair_standing_joule_burn_vs_zero_power_shunt`.

*Statement and Proof Structure.* For every positive-cone coordinate `i` with `g >= 0`, `g_L > 0`, `u_i >= 0`, and `z >= 0`:
1. `G_pos(i) >= 0` and `G_gnd(i) > 0`, and `V* = ol1Target(g, g_L, G, u, z, i) = G_pos(i) / (G_pos(i) + G_gnd(i))` is the **unique** real voltage satisfying Kirchhoff's Current Law `G_pos(i) * (1 - V) - G_gnd(i) * V = 0`.
2. Define the two-rail branch Joule power `P(V) = (1 - V)^2 * G_pos + V^2 * G_gnd` in **normalized circuit units** (supply rail `V_DD = 1 V`, unit reference conductance `G_0 = 1 S`, so all reported idealized power values denote dimensionless normalized power `P / (G_0 * V_DD^2)`, written in unit-volt normalized `W` strictly at Level 1). Completing the square yields Thomson's global minimum identity:
   `P(V) - P(V*) = (G_pos + G_gnd) * (V - V*)^2 >= 0`,
   with equilibrium dissipation `P(V*) = (G_pos * G_gnd) / (G_pos + G_gnd) = V* * (1 - V*) * (G_pos + G_gnd) <= (G_pos + G_gnd) / 4`.
3. Under the idealized `G_off = 0` model, `P(V*) = 0` holds **if and only if** `G_pos = 0` (quiescent clean input).
4. **Negative-edge impossibility converse:** Whenever a signed negative edge drives `u_i + g * S_i(z) < 0`, `ol1Target < 0` and **no** nonnegative passive conductances `(G_pos, G_gnd)` can satisfy two-rail KCL. Even when a balanced signed pair `(+1, m, fs)` and `(-1, m, fs)` produces an identical `ol1Step` to a pure shunt `(0, 2m, fs)` at `V = 0`, the balanced three-rail pair dissipates strictly positive standing power `2 * g * m * p > 0` while the idealized passive shunt dissipates exact `0`.

**Worked Exact-Rational Example (Passive vs. Active vs. Signed Divider).** Using canonical parameters `g = 11/32` and `g_L = 1/2` (normalized units `V_DD = 1 V, G_0 = 1 S`) on a single self-latching node `incoming[0] = [(+1, 8, (0, 0))]` evaluated via `theia_algorithms.certify_passive_kirchhoff_crossbar`:
- At quiescent state `z = 0, u = 0`: `G_pos = 0`, `G_gnd = 1/2`, `V* = 0`, `max_kcl_residual_exact = 0`, `max_joule_identity_residual_exact = 0`, and idealized Level-1 dissipation `P(V*) = 0` (`hardware_claim_scope.level = level_1_idealized_mathematical_model`, `physical_bench_measured = False`).
- At active state `z = 3/4, u = 0`: `G_pos = (11/32) * 8 * (9/16) = 99/64`, `G_gnd = 1/2 = 32/64`, `V* = 99/131`, and exact equilibrium normalized Joule heat `P(V*) = (99/64 * 32/64) / (131/64) = 99/262` (`~0.377863` in normalized `G_0 * V_DD^2` units, `max_kcl_residual_exact = 0`, `hardware_claim_scope.level = level_3_circuit_behavioral_rtl_verification`).
- Replacing the edge with a signed negative edge `(-1, 8, (0,))` at `z = 1/2, u = 0`: `G_neg = (11/32) * 8 * (1/2) = 11/8`, `G_gnd = 1/2`, `V* = (-11/8) / (1/2 + 11/8) = -11/15`, `passive_2rail_realizable = False`, `holds = False`, `hardware_claim_scope.level = level_3_circuit_behavioral_rtl_verification`, and the three-rail active divider burns exact normalized Joule heat `P(V*) = (-1 - (-11/15))^2 * (11/8) + (-11/15)^2 * (1/2) = 22/225 + 121/450 = 165/450 = 11/30` (`~0.366667` in normalized `G_0 * V_DD^2` units, `max_kcl_residual_exact = 0`).

### 2.2 Strictly Positive Active Erasure & Ratchet Joule Heat

Quiescent Level-1 zero-power standby must never be confused with zero-energy computation. Two sharp thermodynamic lower bounds prove that irreversible state collapse and directed cyclic transport strictly dissipate Joule heat:

**Theorem 2.2 (Landauer Shunt Erasure Heat & Active Ratchet Bound).**
- **Lean 4 Anchors:** `Theia.Steering.Part11.r45_landauer_pure_shunt_erasure_many_to_one_irreversibility`, `Theia.Steering.Part11.r45_active_shunt_bit_erasure_strictly_positive_kirchhoff_joule_heat`, `Theia.Steering.Part11.r45_reversible_rtz_spacer_zero_state_and_zero_kirchhoff_power`, `Theia.Steering.Part16.r65_active_ratchet_transition_universal_kirchhoff_joule_heat_lower_bound`, `Theia.Steering.Part16.r65_zero_joule_power_perpetual_ratchet_impossibility_and_dark_quiescence`.

*Worked Exact Erasure Witness (`theia_silicon.audit_landauer_shunt_erasure_joule_heat`).* On a 2-node erasure circuit with latch `(0)` holding `z_high = 3/4` (`m_latch = 8`) and active erase shunt `(1)` at `3/4` (`m_erase = 8`), both initial states `(0, 3/4)` and `(3/4, 3/4)` collapse many-to-one onto identical `(0, z_latched)` in finite ticks. At tick 1, `G_pos = 99/64` and `G_gnd = 1/2 + (11/32)*8*(3/4) = 41/16 = 164/64`, so the erased node dissipates exact positive Joule heat:

```text
P_erase(tick 1) = (99/64 * 164/64) / (263/64) = 4059 / 4208   (~0.964591 in normalized G_0 * V_DD^2 units > 0)
```

In contrast, an un-driven return-to-zero (RTZ) reversible spacer (`G_pos = 0`) dissipates exact `0` at Level 1. Similarly, `r65_zero_joule_power_perpetual_ratchet_impossibility_and_dark_quiescence` forbids perpetual zero-power ratchets: any strictly positive cyclic current requires broken detailed balance and strictly positive Schnakenberg entropy production (`TheiaAlgorithms.DistributedCoordination.c10a_02_bipartite_gale_shapley_detailed_balance_vs_roommates_and_schnakenberg_ratchet`).

### 2.3 Autonomous Pelgrom Analog Mismatch Self-Calibration

Deep-submicron analog circuits suffer random transistor mismatch governed by Pelgrom's area scaling law (Pelgrom et al., 1989). In fixed-threshold comparators, a conductance spread `Delta > (I_hi - I_lo) / (I_hi + I_lo)` causes unavoidable yield scrap regardless of threshold placement.

**Theorem 2.3 (Ratiometric Common-Mode Invariance & Autonomous Shunt-Trim Calibration).**
- **Lean 4 Anchors:** `TheiaAlgorithms.CryoQECAndPelgrom.c8c_03_ratiometric_common_mode_invariance_shunt_trim_and_msl4_weber_order` (Extended `C3` kernel `Expr`-preserved extraction composing `Theia.Steering.Part21.r80_ratiometric_common_mode_gain_scale_invariance_on_hypergraph`, `Theia.Steering.Part21.r80_autonomous_shunt_trim_calibrator_monotone_gain_equalization_on_hypergraph`, `Theia.Steering.Part21.r80_pelgrom_mismatch_fixed_threshold_scrap_converse`, `Theia.Steering.Part21.r80_ratiometric_bridge_zero_scrap_across_arbitrary_positive_mismatch`, and `Arche.Seeds.MasterSeedLaws.msl4_weber_order_scale_invariance_and_compression`).

*Mechanism and Worked Exact Verification (`theia_algorithms.certify_pelgrom_mismatch_calibration`).* Scaling all conductances simultaneously by any `lambda = 1 + delta > 0` leaves both `ol1Target` and `ol1Step` **bit-identically invariant** (`common_mode_residual_exact = 0`). Furthermore, for any feasible reference voltage `0 < v_ref <= u_in / (g_L + u_in)`, a pure-shunt trim node with multiplicity `m_trim >= 1` achieves exact zero target residual at:

```text
z_cal* = (u_in / v_ref - g_L - u_in) / (g * m_trim)
```

For canonical `g = 11/32, g_L = 1/2, u_in = 1, v_ref = 1/2, m_trim = 8`, the unshunted ceiling is `u_in / (g_L + u_in) = 2/3` and `z_cal* = 2/11`. Under both `+50%` (`delta = +1/2`, `lambda = 3/2`) and `-50%` (`delta = -1/2`, `lambda = 1/2`) common-mode Pelgrom mismatch:
- Fixed-threshold comparator scrap threshold for `(I_lo, I_hi) = (1, 2)` is `Delta_crit = (2 - 1)/(2 + 1) = 1/3`, so **`|delta| = 1/2 > 1/3` forces mandatory fixed-comparator scrap** (`fixed_comparator_scraps_at_delta = True`).
- The ratiometric bridge and autonomous shunt trim maintain `common_mode_residual_exact = 0`, `trim_residual_exact = 0`, and `scaled_trim_residual_exact = 0` (`ratiometric_bridge_zero_scrap = True`) across both `+50%` and `-50%` corners—and even at extreme dyadic scales `lambda = 1 + 2^-600` and `lambda = 10^200` in exact rational arithmetic.
- **Refutation boundary:** Requesting `v_ref = 9/10 > 2/3` (above the unshunted ceiling) fails closed (`holds = False`, `certificate_status = "refuted"`), and non-positive conductance `delta <= -1` raises `AlgorithmsRefusal`. All claims remain strictly Level 1–2 (`physical_bench_measured = False`).

---

## 3. Verified Clockless QDI Silicon & ROBDD / CEGAR Compilation (`theia-silicon`)

### 3.1 Compilation Pipeline & Incomplete-Quotient Propagation

`theia-silicon` compiles typed, bounded finite-state Python specifications (`MachineSpec` / SSA intermediate representation) into pure positive-cone hypergraphs and synthesizable IEEE-1364 Verilog, enforcing formal behavioral equivalence at every lowering stage:

```text
Typed Bounded Python Program / FSM Spec
   |
   +--> [1] SSA Lowering & Unobservable Register Projection (SHL_02)
   |          Strips write-only / dead telemetry registers across arbitrary bit-width
   |
   +--> [2] Backward Active-Cone Elimination (PC_04) & Clone Substitution (SHL_03)
   |          Deletes unreachable cones and deduplicates identical shadow registers
   |
   +--> [3] ROBDD Forward Bisimulation Quotient (PC_05, SHL_01)
   |          <--- CEGAR Leaking-Witness Refusal (PC_06): forbids unsound state merges!
   |
   +--> [4] Dual-Rail Positive-Cone Gate Lowering (PC_01, PC_02, PC_03)
   |          Shannon Mux (0 bleed) + Quadratic Fanout Repeater (0 read disturb)
   |          + DONE and not BUSY Hybrid Co-Processor Handover (SHL_04, SHL_05)
   |
   +--> [5] Q8.16 Exact Fixed-Point Mirror & Behavioral Verilog Parity (Level 3)
```

**Theorem 3.1 (Verified Dual-Rail Silicon Compiler & Symbolic Bisimulation Laws).**
- **Lean 4 Anchors:**
  - `TheiaSilicon.ProgramCompilerLaws.PC_01_dual_rail_shannon_mux_selects_active_rail_with_zero_bleed`
  - `TheiaSilicon.ProgramCompilerLaws.PC_02_quadratic_fanout_repeater_preserves_latch_and_propagates_without_read_disturb`
  - `TheiaSilicon.ProgramCompilerLaws.PC_03_ol3_sensory_power_gated_motor_relay_zero_dark_and_powered_readout`
  - `TheiaSilicon.ProgramCompilerLaws.PC_04_backward_active_cone_elimination_preserves_all_time_trajectory`
  - `TheiaSilicon.ProgramCompilerLaws.PC_05_forward_bisimulation_quotient_preserves_observable_trace`
  - `TheiaSilicon.ProgramCompilerLaws.PC_06_cegar_leaking_witness_forbids_sound_quotient_merge`
  - `TheiaSilicon.SymbolicAndHybridLifterLaws.SHL_01_symbolic_bisimulation_inductive_fixed_point_implies_all_word_trace_equality`
  - `TheiaSilicon.SymbolicAndHybridLifterLaws.SHL_02_symbolic_unobservable_register_projection_soundness_across_arbitrary_width`
  - `TheiaSilicon.SymbolicAndHybridLifterLaws.SHL_03_symbolic_clone_substitution_preserves_all_time_mealy_trace`
  - `TheiaSilicon.SymbolicAndHybridLifterLaws.SHL_04_positive_cone_coprocessor_busy_interlock_holds_caller_latch_and_blocks_commit`
  - `TheiaSilicon.SymbolicAndHybridLifterLaws.SHL_05_positive_cone_coprocessor_done_handover_commits_result_vs_stuck_busy_quench`

### 3.2 Incomplete-Quotient Propagation, `11`-Bit Budget Wall & CEGAR Refusal

A common trap in hardware abstraction is *incomplete quotienting*: merging two micro-states `(q_1, q_2)` that agree on 1-step outputs or coarse summary fingerprints (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts05b_summary_fingerprint_collision_vs_cegar_separation`) while disagreeing on a deeper multi-step input word `w`. `PC_06_cegar_leaking_witness_forbids_sound_quotient_merge` proves that any single leaking witness word strictly forbids quotient identification, and `Arche.Core.CEGAR.cegar_refine_strictly_splits_leakage` guarantees that counterexample-guided refinement strictly splits the colliding equivalence class until an inductive symbolic bisimulation fixed point (`SHL_01`) is reached.

**Quantitative Benchmark 1 (`BLOATED_INDUSTRIAL_VALVE_CONTROLLER_PROGRAM`).** Compiling the 6-state-variable industrial valve controller (which contains `valve_stage`, `diag_panel`, `purge_armed`, plus two unobservable counters `cosmetic_led_timer`, `unused_telemetry_counter` and one redundant mirror `shadow_purge_clone`) via `theia_silicon.compile_program_to_theia` yields:

| Compilation Stage | Coordinate Count | Reduction / Status | Verified Formal Invariant |
| :--- | :---: | :---: | :--- |
| Raw lowered positive-cone circuit (`raw_csr`) | `682` | baseline | Direct dual-rail lowering (`PC_01`, `PC_02`) |
| Bisimulation-minimized circuit (`reduced_csr`) | `345` | **`49.4%` smaller** (`quotient_certificate_status = "exact"`) | Exact observable Mealy trace equality (`PC_04`, `PC_05`, `SHL_01..03`) |

**Quantitative Benchmark 2 (Incomplete-Quotient Propagation on an `11`-Bit Counter & ROBDD Node-Budget Wall).** When a program's reachable state space exceeds symbolic peeling budgets, `theia-silicon` refuses to mislabel a partial partition as `"exact"`:
- Compiling an `11`-bit register counter (`2,048` reachable states) under default budgets (`max_reach_steps = 1024`, `max_macro_classes_peel = 1024`) produces `bisimulation_macro_classes = 1024`, `peel_complete = False`, `quotient_certificate_status = "bounded_incomplete"`, and explicit `incompleteness_reasons = ("max_reach_steps=1024", "max_macro_classes_peel=1024")`.
- This `bounded_incomplete` status propagates durably into the serialized `.theia_symbols.json` artifact; tampering the file to claim `"exact"`—even with a recomputed SHA-256 digest—is rejected fail-closed by `verify_program_symbol_map_consistency`.
- **ROBDD Node-Budget Scalability Limit:** Raising budgets to `max_reach_steps = 2048, max_macro_classes_peel = 2048` on the `11`-bit counter hits the symbolic ROBDD node cap (`THEIA[BDD-NODE-BUDGET-EXCEEDED]: ROBDD exceeded max_nodes=200000`) during reaching-trace reconstruction. The compiler fails closed rather than emitting an unverified quotient, marking the concrete scalability wall of exact symbolic ROBDD minimization in the current release.

In addition, `Theia.Steering.Part06.r26_actionability_iff_downstream_shunt_leverage`, `Theia.Steering.Part08.r35_constant_output_level_passive_scaling_gauge_wall`, and `Theia.Bridges.Arche.TomographyAndImpedance.ftm03_sylvester_determinant_tomography_and_jacobi_complementary_minor` establish the exact algebraic boundary between passive observability and active controllability: 100% passive readout never implies steerability unless downstream shunt leverage is strictly positive, and passive scaling induces a gauge wall recoverable only via multi-perturbation Sylvester/Jacobi minor tomography.

### 3.3 Hybrid Co-Processor Handover, Clockless Completion Barriers & Level-3 Verilog Parity

When a positive-cone hypergraph invokes an external bounded arithmetic co-processor (Mode-A/B hybrid execution), `SHL_04` and `SHL_05` prove that a `BUSY` pure-shunt interlock holds the caller latch safely and blocks premature commit, while the `DONE and not BUSY` conjunction commits the result cleanly; if the co-processor stalls (`BUSY` stuck high), the commit rail quenches deterministically to zero instead of latching garbage. Similarly, on ring cellular automata (`Theia.Steering.Part12.r48_ca_ring_completion_barrier_blocks_unready_cell`), positive-cone completion barriers block unready cells from firing out of phase.

**Level-3 Behavioral RTL & `Q8.16` Fixed-Point Parity (`theia_silicon.verify_synthesizable_verilog_parity`).** Exporting the positive-cone QDI Muller C-element block (`compile_qdi_block("muller_c")`, `n_coords = 4`, `n_edges = 6`) to synthesizable IEEE-1364 Verilog and checking `Q8.16` fixed-point execution against exact rational rollouts over 4 steps returns `status = "PARITY_VERIFIED"`, `max_q16_vs_exact_abs_err = 7.687e-06`, `decision_mismatches = 0`, `false_rail_glitches = 0`, `dual_rail_lut_mismatches = 0`, and a `1,967`-byte self-checking testbench (strictly Level-3 behavioral verification; no post-synthesis gate-level SPICE timing is claimed).

---

## 4. Ten Certified Algorithm, Coding, Control & Idealized Hardware Families (`theia-algorithms`)

`theia-algorithms` consolidates **16 primary Lean 4 theorems** across 6 domain modules (`9` exact Extended `C3` kernel `Expr`-preserved extractions + `7` domain-capstone compositions, all audited `verdict = GREEN`, `0` unused binders, `0 sorry`, 3 standard axioms) and pairs every algorithmic or coding family with an **independent exact rational or `GF(2)` Python reference oracle**, a tamper-checked Semantic `C14` v3 receipt (`open-library-semantic-c14/v3`), and planted failure/converse witnesses.

### 4.1 Family 01 — Network Flow & Back-Pressured Ford–Fulkerson Max-Flow / Min-Cut

- **Lean 4 Anchor:** `TheiaAlgorithms.FlowAndRouting.c10a_01_ford_fulkerson_backpressured_mincut_and_blind_splitter_overflow` (composing `Theia.Steering.Part13.r54_capacitated_flow_conservation_st_cut_throughput_upper_bound`, `Theia.Steering.Part13.r54_backpressured_multicorridor_exact_ford_fulkerson_mincut_saturation`, and `Theia.Steering.Part13.r54_unbackpressured_blind_splitter_congestion_insensitivity_and_overflow`).
- **Exact Mechanism & Topology Scope:** `r54_capacitated_flow_conservation_st_cut_throughput_upper_bound` proves the general-graph `max_flow <= min_cut` upper bound, while `r54_backpressured_multicorridor_exact_ford_fulkerson_mincut_saturation` proves back-pressured saturation specifically on **2-stage disjoint parallel `K`-corridor networks** with stage capacities `(c_1, c_2)`: each corridor flow `f_k = min(c_1(k), c_2(k)) * P / (a + P)` obeys `0 <= f_k <= min(c_1(k), c_2(k))` strictly with zero overflow and approaches the exact min-cut `C_min = sum_k min(c_1(k), c_2(k))` with closed-form residual `(a / (a + P)) * C_min`.
- **Worked Live Verification (`solve_backpressured_max_flow` vs. `edmonds_karp_exact_oracle`):** On general directed graphs (including cross-edged topologies), `solve_backpressured_max_flow` computes the exact max-flow / min-cut via the independent exact `Fraction` Edmonds–Karp oracle and evaluates the closed-form back-pressure scaling factor `P / (a + P)` on `C_min` (not a general cross-edged hypergraph rollout). On the cross-edged 4-node directed graph `[(0,1,5), (0,2,4), (1,2,2), (1,3,3), (2,3,6)]` (`source = 0, sink = 3`, `P = 1000, a = 1`), the oracle certifies `max_flow_exact = 9`, `min_cut_capacity_exact = 9`, exact `(S, T) = ({0}, {1, 2, 3})` in 3 augmentations, exact edge flows `{0->1: 5, 0->2: 4, 1->2: 2, 1->3: 3, 2->3: 6}`, scaled back-pressured flow `9000/1001`, and exact residual `9/1001`.
- **Edge Cases & Planted Converse:** Disconnected and zero-capacity graphs certify `max_flow_exact = 0` cleanly; cycles terminate without looping; negative, `bool`, `NaN`, or `Inf` capacities fail closed. Under an unbackpressured blind splitter (`inflow = 3/4, drain = 1/2, buffer_max = 5`), buffer overflow occurs at exact tick `T = 21` (`accumulated = 21/4 > 5`).

### 4.2 Family 02 — Bidirectional Shortest Paths & Clockless Wavefront Routing

- **Lean 4 Anchor:** `TheiaAlgorithms.FlowAndRouting.ta_bidirectional_shortest_path_halving_and_zero_detour` (composing `Theia.Steering.Part11.r46_regenerative_wavefront_exact_shortest_hop_ignition` and `Theia.Steering.Part21.r83_bidirectional_meet_in_the_middle_halved_depth_theorem`, `r83_disconnected_goal_zero_bolt_and_zero_kirchhoff_corridor_power_on_hypergraph`, and `r83_mutual_shunt_winner_corridor_prunes_longer_detour_branch_on_hypergraph`).
- **Worked Live Verification (`solve_bidirectional_shortest_path` vs. `dijkstra_exact_oracle`):** In Python, `solve_bidirectional_shortest_path` executes exact bidirectional BFS/Dijkstra over finite weighted/unweighted graphs (matched against `dijkstra_exact_oracle`; see Table 4.10 for execution grain). On the 6-vertex chorded ring `[(0,1),(1,2),(2,3),(3,4),(4,5),(1,4)]` (`0 -> 5`), exact shortest path is `[0, 1, 4, 5]` (`hops = 3`), colliding at midpoint `1` in bidirectional depth `2 <= ceil(3/2)` while pruning the longer 5-hop detour. On a disconnected graph `[(0,1),(2,3)]` (`0 -> 3`), `reachable = False` and the idealized Level-1 corridor dissipation equals exact `0` (`physical_bench_measured = False`). Negative edge weights fail closed.

### 4.3 Family 03 — Knaster–Tarski Horn-SAT & Stratified Datalog Deduction

- **Lean 4 Anchor:** `TheiaAlgorithms.DeductionAndInference.ta_horn_sat_and_stratified_datalog_fixed_point_vs_converse` (composing `Theia.Steering.Part12.r51_horn_iter_converges_in_N_steps_to_least_horn_model`, `r51_horn_sat_goal_conflict_decision_iff_on_minimal_model`, `r51_non_horn_signed_negation_frustrated_oscillation_converse`, and `Theia.Steering.Part17.r69_datalog_monotone_chain_soundness_and_path_completeness`, `r69_stratified_antijoin_pure_shunt_exact_relational_difference`, `r69_premature_unstratified_antijoin_hazard_and_self_negation_converse`).
- **Worked Live Verification:**
  - *Horn-SAT (`solve_horn_sat_certified` vs. `horn_sat_exact_oracle`):* Definite clauses compile to 100% pure-excitatory (`s = +1`, `m = 8`, `k <= 3`, automatic Tseitin splitting for `> 3` premises) circuits whose exact rational rollout from `z(0) = 0` ascends monotonically (`z(t+1) >= z(t)`) to the exact Dowling–Gallier least model. On `x0; x0 => x1; x1 => FALSE`, `minimal_true_vars = [0, 1]`, `unprovable_exact_zero_vars = [2]`, `is_sat = False`, matching the oracle identically.
  - *Non-Horn Converse (`demonstrate_non_horn_frustration_counterexample`):* Introducing a single signed-negation edge `(-1, 8, (0,))` with `u = 3/2, g = 11/32, g_L = 1/2, tau = 2^-20` yields `z(1) = 786431/1048576 > 7/10` followed by `z(2) = -2473872588811/17867052417024 < 0`, proving frustrated sign-flip oscillation.
  - *Stratified Datalog (`solve_stratified_datalog_certified` vs. `datalog_warshall_exact_oracle`):* Stratum 1 computes monotone transitive closure with `0` hallucinated tuples, after which opening Stratum 2 applies a pure-shunt relational anti-join (`P minus R*`) with exact `0` false-tuple leak—contrasted with `r69_premature_unstratified_antijoin_hazard_and_self_negation_converse` where querying negation at tick 1 before 2-hop closure emits a spurious `true` flipped to `false` at tick 2.

### 4.4 Family 04 — Tropical Viterbi Trellis Inference

- **Lean 4 Anchor:** `TheiaAlgorithms.DeductionAndInference.c9c_02_tropical_viterbi_bellman_trellis_pruning_and_greedy_trap_recovery` (Extended `C3` extraction composing `Theia.Steering.Part18.r72_greedy_emission_argmax_trap_vs_viterbi_trellis_recovery`, `Theia.Steering.Part18.r72_positive_cone_order3_trellis_impossible_transition_exact_zero_pruning`, and `Theia.Steering.Part18.r72_async_trellis_committed_column_all_time_backpointer_invariance`).
- **Exact Mechanism & Worked Verification (`solve_viterbi_trellis_certified` vs. `viterbi_exact_dp_oracle`):** Rather than taking `log(0) = -inf` on forbidden transitions, positive-cone `Order-3` trellis columns multiply transition-gate factors directly so any forbidden transition (`g_ij = 0`) annihilates to exact `0` without floating-point `NaN`s. The independent exact rational DP oracle tracks ties deterministically (returning lexicographically smallest optimal path plus `optimal_path_count` and `has_ties`). On the greedy trap `init = [0, 0]`, `trans = [[0, 0], [0, 5]]`, `emits = [[3, 2], [1, 1]]`, myopic step-0 argmax chooses state `0` (max total score `4`), whereas Viterbi selects path `[1, 1]` with exact score `8 > 4`.

### 4.5 Family 05 — Causal Interventions & Pearl `do(X)` Structural Clamping

- **Lean 4 Anchor:** `TheiaAlgorithms.CausalAndControl.ta_pearl_do_surgery_backdoor_recovery_and_zero_collateral` (composing `Theia.Steering.Part14.r58_pearl_backdoor_adjustment_bias_decomposition_and_exact_recovery`, `r58_confounded_backdoor_sign_reversal_vs_true_do_causal_effect`, and `r58_surgical_pure_shunt_do_zero_severance_and_zero_collateral`).
- **Worked Live Verification (`certify_pearl_do_intervention` vs. `dag_scm_exact_oracle`, plus `apply_pearl_do_hypergraph_surgery` & `demonstrate_simpson_backdoor_sign_reversal_counterexample`):** Two distinct executable entrypoints separate SCM algebra from hypergraph surgery: `certify_pearl_do_intervention` executes an exact `Fraction` **linear** DAG structural causal model (`dag_scm_exact_oracle`, enforcing strict acyclicity via Kahn topological sort with `CAUSAL-CYCLE-REFUSED` on any cycle or self-loop and verifying exact zero collateral `obs[v] == do[v]` on every non-descendant), while `apply_pearl_do_hypergraph_surgery` performs pure-shunt incoming-edge severance on positive-cone hypergraphs and `demonstrate_simpson_backdoor_sign_reversal_counterexample()` verifies the exact `R58` Simpson confounding witness (`p = (1/2, 1/2)`, `Y(1, u) = (1/10, 8/10)`, `Y(0, u) = (2/10, 9/10)`, `p_cond1 = (1/10, 9/10)`, `p_cond0 = (9/10, 1/10)`): the observational difference is strictly positive (`+23/50`), the true causal `do(X)` effect is strictly negative (`-1/10`—negative in both strata), and the confounding bias equals exact `+14/25`, satisfying `23/50 - (-1/10) = 14/25` identically.

### 4.6 Family 06 — QP-Free Control Safety Barriers (CBF)

- **Lean 4 Anchor:** `TheiaAlgorithms.CausalAndControl.ta_qp_free_cbf_invariance_and_unshielded_breach_converse` (composing `Theia.Steering.Part18.r75_discrete_cbf_all_time_forward_safety_invariance_and_exponential_margin`, `r75_closed_form_minimal_integer_cbf_shunt_synthesis_iff`, `r75_pure_shunt_cbf_shield_exact_zero_interior_invasiveness`, and `r75_unshielded_nominal_controller_finite_step_barrier_breach_converse`).
- **Worked Live Verification (`synthesize_qp_free_cbf_shield_certified` vs. `cbf_discrete_exact_oracle`):** Instead of solving an online quadratic program at every control tick, `R75_02` gives an exact closed-form minimal integer aggregate pure-shunt weight `m_sh_min = ceil((g * S_max * (1 - v_safe - tau) - g_L * (v_safe + tau)) / (g * z_haz * (v_safe + tau)))`. For `S_max = 8, v_safe = 1/3, z_haz = 1, g = 11/32, g_L = 1/2, tau = 2^-20`, exact synthesis returns `d_lower = 167771848/11534369` (`~14.545`), minimal aggregate integer shunt `m_sh_min = 15`—which realizes cleanly inside the native `m <= 8` edge cap via `ceil(15 / 8) = 2` parallel pure-shunt edges (e.g., `m_1 = 8, m_2 = 7 <= 8`, additive identically in `D_i(z)`)—yielding shielded actuator `92274419/282066944 <= 1/3` (down from unshielded `11534323/13631488 ~ 0.846`), exact zero interior invasiveness (`z_haz = 0` yields identical nominal actuation), and 8-tick forward invariance. Omitting the shield (`x_0 = 0, x_obs = 3, v_min = 4/5`) breaches the barrier at exact tick `4` (`x_4 = 16/5`, `h = -1/5 < 0`).

### 4.7 Family 07 — Distributed Coordination, TDMA, `2L - 1` Quorum Trees & Sync vs. Async BFT

- **Lean 4 Anchors:** `TheiaAlgorithms.DistributedCoordination.c10a_02_bipartite_gale_shapley_detailed_balance_vs_roommates_and_schnakenberg_ratchet`, `c10a_03_huygens_synchronization_vs_tdma_zero_collision_and_antiphase_fairness`, `ta_distributed_tdma_quorum_tree_and_bft_sync_async_separation` (composing `Theia.Steering.Part13.r55_dominating_inhibition_fixed_point_iff_complete_gale_shapley_stable_matching`, `Theia.Steering.Part16.r66_antiphase_m_slot_tdma_schedule_zero_collision_and_exact_fairness`, `Theia.Steering.Part16.r66_mutual_phaseshunt_tdma_shared_bus_zero_collision_invariant`, and `Arche.Phase.{CTS01_05_PhaseAndQuorum.cts04a_tdma_symmetry_obstruction_vs_broken_symmetry_convergence, CTS10_12_CubicQuotientLatency.cts12_unrestored_cubic_decay_vs_all_depth_2L_minus_1_gain_restored_quorum_tree_margin, CTS13_14_ArityAndAsyncBFT.cts14a_synchronous_balanced_tree_simultaneous_quorum_vs_async_relay_temporal_skew_forgery, cts14b_composed_arbitrary_f_native_arity3_mult8_async_bft_relay_commit_machine}`).
- **Worked Live Verification:**
  - *TDMA Symmetry Obstruction (`certify_tdma_symmetry_breaking`):* Under `n_slots = 3`, `g = 11/32, g_L = 1/2, tau = 1/64, m_exc = m_sh = 8`, a uniform seed `[1/2, 1/2, 1/2]` remains symmetric at every tick and collapses to `[0, 0, 0]`, whereas a symmetry-broken seed `[0.6092, 0, 0]` locks onto unique winner `[~0.7264, 0, 0]` while anti-phase `M`-slot scheduling grants every oscillator exactly `1` slot per `M`-tick frame.
  - *`2L - 1` Quorum Trees (`certify_gain_restored_quorum_tree`):* Unrestored cubic trees decay geometrically (`<= (19/20)^d * x_0 -> 0`), whereas alternating cubic quorum gates with quadratic gain-restoration stages sustains uniform root margin `> 1/2` across `3^L` leaves at exact latency `T = 2L - 1` (`L = 3` -> `27` leaves, latency `5` ticks).
  - *Sync vs. Async Temporal-Skew BFT (`certify_bft_sync_vs_async_commit`):* Synchronous balanced trees block forgery whenever at least one leaf is zero at every tick, whereas asynchronous frozen relays allow temporally disjoint subgroups (`A` at `t = 0`, `B` at `t = 1`) to forge a commit without simultaneous quorum (`cts14a`), repaired by epoch-gated owned native arity-3 `m <= 8` commit machines (`cts14b`).

### 4.8 Family 08 — Cryogenic QEC (`d = 3` Toric `XOR4` & `d = 5` Cluster Growth, Level 1–2 Scoped)

- **Lean 4 Anchors:** `TheiaAlgorithms.CryoQECAndPelgrom.c9c_01_toric_xor4_zero_watt_cryogenic_stabilizer_and_homological_boundary_invariance` (composing `Theia.Steering.Part17.r68_d3_toric_54_single_qubit_pauli_syndrome_injectivity`) and `TheiaAlgorithms.CryoQECAndPelgrom.ta_d5_cryo_qec_clean_zero_power_vs_unfrozen_percolation_converse` (composing `Theia.Steering.Part21.r82_clean_syndrome_zero_cluster_growth_and_zero_cryo_watts_on_hypergraph`, `Theia.Steering.Part21.r82_distance_five_two_defect_manhattan_pairing_threshold`, and `Theia.Steering.Part21.r82_unfrozen_cluster_runaway_percolation_converse_on_hypergraph`; the companion even-cluster halting lemma `Theia.Steering.Part21.r82_frozen_even_cluster_permanent_growth_halt_on_hypergraph` is proved separately in `theia-dynamics`).
- **Worked Live Verification (`certify_cryo_qec_d3_toric`, `certify_cryo_qec_d5_cluster_decoder`):**
  - On the `3 x 3` toric code (`18` data qubits, `9` plaquettes, `9` stars), positive-cone `XOR4` stabilizers achieve exact `16/16` parity truth, satisfy homological boundary invariance (`d_1 o d_2 = 0`), and injectively separate all **`54 / 54` single-qubit Pauli (`X, Y, Z`) errors** (e.g., `Y` on `(2, 1, 1)` uniquely decodes back to `(2, 1, 1), Y`).
  - Under clean syndrome (`0` errors), idealized Level-1 passive standby dissipation equals exact `0` in normalized `G_0 * V_DD^2` units (`G_off = 0, G_pos = 0`, `physical_bench_measured = False`)—strictly contrasted with `2 * M_chk * g * m_cmp * p_bias > 0` standing burn in signed comparators.
  - **Refuted Failure Boundaries & Exact `d = 5` Verifier Scope:** Any weight-2 multi-error on `d = 3` (exceeding radius `t = 1`), any weight-3 noncontractible logical loop (`0` syndrome, undetected logical error), and any `d = 5` configuration with `>= 3` defects or single-pair Manhattan separation `> 2` are explicitly **refuted** (`holds = False, certificate_status = "refuted"`). Crucially, `certify_cryo_qec_d5_cluster_decoder` verifies **single-pair (`0`- or `2`-defect) contiguous chain errors with toroidal Manhattan distance `<= 2`** only—it does **not** implement general multi-pair `d = 5` minimum-weight perfect matching: passing two separated weight-1 single-qubit errors (total Pauli weight `2 = t`, producing **4 syndrome defects** `[(0, 0), (0, 1), (3, 3), (3, 4)]`) returns `holds = False`, `certificate_status = "refuted"`, `failure_mode = "odd_or_multi_defect_exceeds_pair_radius_percolation_risk"`.

### 4.9 Family 09 & Family 10 — Pelgrom Mismatch, `C_5` Zero-Error, Hamming `[7,4,3]`, Girth-6 LDPC, `AG(2,3)` CS & Passive Kirchhoff

- **Lean 4 Anchors:** `TheiaAlgorithms.CodingSensingAndKirchhoff.{c10a_04_hamming74_order3_syndrome_intersection_clean_zero_disturb_and_rate_advantage, c10a_05_order3_2sparse_zero_ghost_and_explaining_away_deadzone, c10a_07_donoho_elad_coherence_uniqueness_and_hamming_two_bit_aliasing_converse, ta_c5_zero_error_tanner_ldpc_and_passive_kirchhoff_divider}` plus `Theia.Steering.Part08.r33_multibit_tmr_bank_simultaneous_single_replica_fault_isolation`.

| Family / Construction | Positive Proved Regime | Exact Oracle Verification | Sharp Converse / Planted Refutation |
| :--- | :--- | :--- | :--- |
| **Shannon `C_5` Zero-Error (`R63`)** | 5 codewords `{(0,0),(1,2),(2,4),(3,1),(4,3)}` over 2 symbols (`Theta(C_5) = sqrt(5)`) | All `25/25` output pairs have `<= 1` consistent codeword | Confusable symbols `0` and `4` tie on output `0` (`r63_confusable_codewords_ambiguous_output_tie_converse_on_hypergraph`) |
| **Hamming `[7,4,3]` (`R44`)** | Order-3 3-syndrome unique 1-hot locator; `0` clean disturbance; `P_fail <= 21 p^2 < p` on `(0, 1/21)` at rate `4/7 > 1/3` | Exhaustive `128 / 128` (`16` codewords x `8` 0/1-bit patterns) exact recovery | Any 2 distinct bit flips alias onto a nonzero wrong syndrome and miscorrect (`holds = False`, `c10a_07`) |
| **Girth-6 Tanner LDPC (`R64`)** | Circulant `{0, 1, 3, 7} mod 16` (`16` vars, `0` 4-cycles), 3-of-4 syndrome quorum | Exact 1-round recovery of 1- and 2-bit flips | Even-intersection stopping sets emit `0` syndrome and trap bit-flip decoders (`r64_even_intersection_stopping_set_zero_syndrome_trapping_converse`) |
| **`AG(2,3)` Compressed Sensing (`R67`)** | `9` sensors (`F_3^2`), `12` lines of size `3`, max overlap `1`, exact coherence `mu = 1/3` | Exact 2-sparse zero-ghost recovery (e.g., support `(0, 4)`) | Sub-threshold amplitude (`1/10`) quenched by `tau = 1/8`; 3 vertical lines `(0, 1, 2)` cover all 9 points and ignite all 9 non-vertical ghost atoms (`holds = False`) |
| **Passive Kirchhoff (`R36`)** | Positive-cone two-rail divider, exact KCL & Thomson minimum | `max_kcl_residual = 0`, `max_joule_identity_residual = 0` | Signed negative edge breaks passive 2-rail realizability (`holds = False`, normalized `11/30`, Level 3 behavioral) |

### 4.10 Implementation Grain & Resource Accounting Summary

To keep the boundary between formal Lean 4 proofs, full hypergraph rollouts, classical exact reference oracles, and behavioral RTL completely transparent, the table below summarizes the exact execution grain and asymptotic resource footprint of every layer:

| Layer / Family | Lean 4 Formalization Scope | Executable Python Grain | Resource / Complexity Footprint | Behavioral RTL (`L3`) / Physical Silicon (`L4`) |
| :--- | :--- | :--- | :--- | :--- |
| **Kirchhoff (`R36`), Erasure (`R45`), Pelgrom (`R80`)** | Exact positive-cone `OneLawHypergraph` nodal KCL, erasure heat, & trim identities | Exact `Fraction` hypergraph / nodal evaluation | `O(|V| + |E|)` per tick; `0` rounding drift across `2^-600..10^200` | `L3`: `Q8.16` structural mirrors / **`L4`: None claimed** |
| **Silicon Compiler (`theia-silicon`)** | Dual-rail lowering (`PC_01..06`), symbolic bisimulation & handover (`SHL_01..05`) | Full compiler + ROBDD quotient + `bounded_incomplete` ledger | `682 -> 345` coords (`49.4%` cut); BDD cap `max_nodes = 200,000` | `L3`: `muller_c` Verilog parity (`7.687e-06` Q8.16 err) / **`L4`: None** |
| **Horn-SAT, Datalog, TDMA, `2L-1` Tree, BFT, `AG(2,3)`** | Full positive-cone hypergraph laws & sharp converses | Full positive-cone hypergraph rollouts + independent exact oracles | Horn-SAT: `O(N)` ticks + linear Tseitin 3-premise split; Tree: `2L - 1` depth, `O(3^L)` nodes | N/A / **`L4`: None claimed** |
| **Max-Flow (`F01`), Shortest Path (`F02`), Viterbi (`F04`), Pearl `do(X)` (`F05`), QEC (`F08`), `C_5`/Hamming/LDPC (`F10`)** | Algebraic/combinatorial component & local-node hypergraph laws (e.g., 2-stage corridors `r54`, 2-step Bellman `r72`, single-pair `d=5` `r82`) | Exact `Fraction` / `GF(2)` classical reference oracles (Edmonds–Karp, Dijkstra, arbitrary-horizon DP, linear DAG SCM, 54-entry toric lookup, single-pair Manhattan) | Polynomial-time exact rational / `GF(2)` reference execution | N/A / **`L4`: None claimed** |

---

## 5. Counterexamples, Failure Boundaries & Scope Limits

Honest engineering requires delineating exactly where these theorems stop applying:

1. **Instantaneous vs. Trajectory Confinement:** `Arche.Core.ol1Step_abs_lt_one` bounds the single-step target `|F_i(z)| < 1`; multi-tick confinement requires explicit convex relaxation `r_i in (0, 1]` and initial state `|z_i(0)| <= 1`.
2. **Idealized Level-1 Power vs. Physical Hardware:** Every `"0.0 W"` standby theorem (`r36`, `r68`, `r82`, `r83`) assumes idealized zero off-conductance (`G_off = 0`), zero active input (`G_pos = 0`), and normalized units (`V_DD = 1 V, G_0 = 1 S`). Physical CMOS subthreshold leakage, wire capacitance, and cryogenic dilution-refrigerator cooling budgets are Level-4 physical measurements and are **explicitly unclaimed**; moreover, active erasure (`4059/4208` at tick 1) and ratchets strictly dissipate positive Joule heat even at Level 1.
3. **Linear Instability vs. Nonlinear `tau > 0` Excitable Bistability:** Linear complex eigenvalue crossing (`|lambda| > 1` at `tau = 0`) is distinct from a full nonlinear Hopf bifurcation and distinct from the `tau > 0` deadzone excitable bistability (`Arche.Phase.CTS01_05_PhaseAndQuorum.cts02_positive_tau_excitable_ring_bistability`), where sub-threshold pulses extinguish to exact `0` in finite steps.
4. **Complexity, Distance & ROBDD Scalability Walls:** Definite Horn-SAT compiles linearly to pure-excitatory circuits because it is `P`-complete; non-Horn signed negation induces frustrated oscillation (`r51`) and does not give polynomial-size circuits for NP-complete 3-SAT. Similarly, Hamming `[7,4,3]` fails on weight `>= 2`, `d = 3` toric QEC fails on weight `>= 2` and weight-3 logical loops, `d = 5` QEC in `certify_cryo_qec_d5_cluster_decoder` covers only `0`- or `2`-defect single contiguous chains (refuting 4-defect separated weight-2 errors and `> 2` separation), Order-3 `AG(2,3)` compressed sensing generates ghost supports once `|S| >= 3`, and symbolic ROBDD quotienting in `theia-silicon` hits `THEIA[BDD-NODE-BUDGET-EXCEEDED]` (`max_nodes = 200000`) when peeling `2,048`-state `11`-bit counters past the default `1,024`-class `bounded_incomplete` cap.
5. **Primary Declarations vs. Runtime Witnesses:** Not every Lean 4 declaration or structure carries an individual Python runtime witness; runtime Semantic `C14` v3 receipts bind specific executable certifiers to compiled primary theorems while explicitly separating primary declarations (`primary_source_declaration`) from Lean compiler auxiliaries (`compiler_auxiliary`).

---

## 6. Reproducibility & Verification Protocols

All Lean 4 proofs and Python oracle suites are reproducible offline without `torch` or network access:

```bash
# Lean 4 kernel verification (BelowNormal, 0 sorry, 3 standard axioms)
lake build Theia --wfail
lake build TheiaSilicon --wfail
lake build TheiaAlgorithms --wfail

# Isolated zero-torch Python installation and self-checks
# (Python 3.10 uses `-I -B -O -X utf8`; Python 3.11+ may also pass `-P`)
pip install "arche-dynamics>=0.1.6" "theia-dynamics>=0.1.6" "theia-silicon>=0.1.6" "theia-algorithms>=0.1.4"
python -I -B -O -X utf8 -m theia_algorithms self-check
python -I -B -O -X utf8 -m theia_algorithms scoping
python -I -B -O -X utf8 -c "import theia_silicon as ts; b = ts.compile_program_to_theia(ts.BLOATED_INDUSTRIAL_VALVE_CONTROLLER_PROGRAM); print(ts.audit_landauer_shunt_erasure_joule_heat()['tick1_active_erasure_joule_watts_exact'])"
```

```python
from fractions import Fraction
import theia_dynamics as theia
import theia_algorithms as ta

# Verify Ford-Fulkerson max-flow/min-cut against independent Edmonds-Karp oracle
flow = ta.solve_backpressured_max_flow(
    4, [(0, 1, 5), (0, 2, 4), (1, 2, 2), (1, 3, 3), (2, 3, 6)], 0, 3
)
ok_flow = flow["holds"] and ta.verify_algorithms_semantic_c14_v3_receipt(flow["receipt"])

# Verify Pelgrom +-50% ratiometric calibration & strict Level-1/2 scoping
pelg = ta.certify_pelgrom_mismatch_calibration(mismatch_delta=Fraction(1, 2))
ok_pelg = pelg["holds"] and (pelg["hardware_claim_scope"]["physical_bench_measured"] is False)
print("theia_dynamics:", theia.__version__, "flow_ok:", ok_flow, "pelgrom_ok:", ok_pelg)
```

---

## 7. Prior-Art Positioning

Every external citation below corresponds to verified bibliographic records listed in the self-contained **References** section at the end of this paper (and in the library-wide `REFERENCES.md`):
- **Asynchronous QDI silicon & formal verification:** Sutherland (1989) micropipelines, Martin (1990) delay-insensitivity limits, Bryant (1986) ROBDDs, and Clarke et al. (2000) CEGAR established the foundations of clockless circuit design and counterexample-guided abstraction. Our contribution is an end-to-end positive-cone divisive lowering with machine-checked Lean 4 forward bisimulation (`PC_05`), CEGAR refusal (`PC_06`), and `DONE and not BUSY` hybrid handover (`SHL_05`).
- **Hardware physics & analog matching:** Landauer (1961) established thermodynamic erasure heat and Pelgrom et al. (1989) characterized MOS threshold mismatch. We formalize exact two-rail Kirchhoff equivalence (`r36`), strictly positive active erasure/ratchet Joule bounds (`r45`, `r65`), and exact zero-residual ratiometric shunt calibration (`c8c_03`) under an explicit four-level hardware scoping contract.
- **Coding theory, causal inference & distributed coordination:** Hamming (1950, DOI: `10.1002/j.1538-7305.1950.tb00463.x`), Ford & Fulkerson (1956, DOI: `10.4153/CJM-1956-045-5`), Shannon (1956, DOI: `10.1109/TIT.1956.1056798`), Gale & Shapley (1962, DOI: `10.2307/2312726`), Viterbi (1967, DOI: `10.1109/TIT.1967.1054010`), and Pearl (2009, DOI: `10.1017/CBO9780511803161`) established error-correcting codes, max-flow min-cut duality, zero-error capacity (`C_5`), stable matching, trellis decoding, and `do`-calculus, and Lamport, Shostak & Pease (1982) / Castro & Liskov (1999, 2002) established Byzantine fault tolerance. `theia-algorithms` unifies ten such families inside one positive-cone formal framework paired with exact rational reference oracles and sharp converse witnesses.

---

## 8. References

1. Randal E. Bryant (1986). *Graph-Based Algorithms for Boolean Function Manipulation*. IEEE Transactions on Computers, C-35(8), 677-691. `DOI: 10.1109/TC.1986.1676819`.
2. Miguel Castro, & Barbara Liskov (1999). *Practical Byzantine Fault Tolerance*. Proceedings of the 3rd USENIX Symposium on Operating Systems Design and Implementation (OSDI '99), pp. 173-186. `DOI: 10.5555/296806.296824`.
3. Miguel Castro, & Barbara Liskov (2002). *Practical Byzantine Fault Tolerance and Proactive Recovery*. ACM Transactions on Computer Systems (TOCS), 20(4), 398-461. `DOI: 10.1145/571637.571640`.
4. Edmund M. Clarke, Orna Grumberg, Somesh Jha, Yuan Lu, & Helmut Veith (2000). *Counterexample-Guided Abstraction Refinement*. Computer Aided Verification (CAV 2000), LNCS 1855, pp. 154-169. `DOI: 10.1007/10722167_15`.
5. L. R. Ford, Jr., & D. R. Fulkerson (1956). *Maximal Flow Through a Network*. Canadian Journal of Mathematics, 8, 399-404. `DOI: 10.4153/CJM-1956-045-5`.
6. David Gale, & Lloyd S. Shapley (1962). *College Admissions and the Stability of Marriage*. The American Mathematical Monthly, 69(1), 9-15. `DOI: 10.1080/00029890.1962.11989827`.
7. Richard W. Hamming (1950). *Error Detecting and Error Correcting Codes*. Bell System Technical Journal, 29(2), 147-160. `DOI: 10.1002/j.1538-7305.1950.tb00463.x`.
8. Leslie Lamport, Robert Shostak, & Marshall Pease (1982). *The Byzantine Generals Problem*. ACM Transactions on Programming Languages and Systems (TOPLAS), 4(3), 382-401. `DOI: 10.1145/357172.357176`.
9. Rolf Landauer (1961). *Irreversibility and Heat Generation in the Computing Process*. IBM Journal of Research and Development, 5(3), 183-191. `DOI: 10.1147/rd.53.0183`.
10. Alain J. Martin (1990). *The Limitations to Delay-Insensitivity in Asynchronous Circuits*. In W. J. Dally (Ed.), Advanced Research in VLSI (6th MIT Conference), MIT Press, pp. 263-278. `Proceedings chapter (MIT Press, 1990)`.
11. Judea Pearl (2009). *Causality: Models, Reasoning, and Inference (2nd ed.)*. Cambridge University Press. `DOI: 10.1017/CBO9780511803161`.
12. Marcel J. M. Pelgrom, Aad C. J. Duinmaijer, & Anton P. G. Welbers (1989). *Matching properties of MOS transistors*. IEEE Journal of Solid-State Circuits, 24(5), 1433-1439. `DOI: 10.1109/JSSC.1989.572629`.
13. Claude E. Shannon (1956). *The zero error capacity of a noisy channel*. IRE Transactions on Information Theory, 2(3), 8-19. `DOI: 10.1109/TIT.1956.1056798`.
14. Ivan E. Sutherland (1989). *Micropipelines*. Communications of the ACM, 32(6), 720-738. `DOI: 10.1145/63526.63532`.
15. Andrew J. Viterbi (1967). *Error bounds for convolutional codes and an asymptotically optimum decoding algorithm*. IEEE Transactions on Information Theory, 13(2), 260-269. `DOI: 10.1109/TIT.1967.1054010`.
