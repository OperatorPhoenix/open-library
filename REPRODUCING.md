# How to Verify and Reproduce Results

You can verify claims in this library at whatever depth fits your time and tools. Read exact theorem statements and counterexamples on GitHub with no software installed, check standalone Python packages against published SHA-256 digests, or compile the Lean 4 proof libraries from source.

> **Local Staging vs. Live Remote Publication:**
> All 19 packages, 38 deterministic wheels and source distributions, dual-interpreter Python test suites (`Python 3.11.9` and `Python 3.13.5`), and the 17-root Lean 4 external consumer build passed local verification in the sealed January 1, 2027 pre-launch release candidate. Live remote GitHub pushes, connected GitHub Actions runs on `ubuntu-24.04` (`Python 3.12`), OIDC trusted-publisher token exchanges, and PyPI uploads have **not** run yet and await Phoenix's publication release.

---

## Route 1: Verify Claims by Reading (Zero Software Required)

You do not need Python, Lean 4, or a local checkout to check what a result claims, what assumptions it requires, and where it stops.

1. Read [LIMITATIONS.md](LIMITATIONS.md) first for the library's main impossibility walls, numerical traps, and open questions (including why `PHYSIS` continuous-discrete equivalence requires nonnegative states at zero deadzone while five conditional obstructions block naive extensions, and why `GENESIS` six-step motion prediction breaks on two-object collisions).
2. Use [PUBLICATIONS.md](PUBLICATIONS.md) and [publications/manuscripts.md](publications/manuscripts.md) to trace any plain-English claim to its matching integrated paper (`P01`–`P10`) or focused disciplinary edition (`P04A/B`, `P05A/B`, `P07A/B/C`).
3. Follow the exact compiled Lean 4 declaration names listed in each manuscript and pillar guide (`research/*.md`), such as `Arche.Phase.CTS01_05_PhaseAndQuorum.cts01a_positive_tau_multirate_saddle_node_phase_diagram` or `Physis.Bridge.ContinuousDiscreteCorrespondence.C1_exact_positive_cone_leaky_weber_conjugacy`, to inspect the proof source on GitHub.

---

## Route 2: Verify Standalone Python Packages and Examples

Every repository ships a pure-Python (`py3-none-any`) package compatible with **Python 3.10 through 3.13** (`numpy>=1.24`, zero `torch` requirement for core verification tests).

### Collision-Safe Package and Import Names

Five research areas use collision-safe PyPI distribution and Python import names to avoid overlapping with unrelated third-party packages on PyPI:

| Research Area | GitHub Repository | PyPI Distribution (`pip install`) | Python Import |
| :--- | :--- | :--- | :--- |
| **ARCHĒ** | `OperatorPhoenix/arche-dynamics` | `arche-dynamics` | `import arche_dynamics as arche` |
| **THEIA** | `OperatorPhoenix/theia` | `theia-dynamics` | `import theia_dynamics as theia` |
| **PHYSIS** | `OperatorPhoenix/physis` | `physis-dynamics` | `import physis_dynamics as physis` |
| **RELIC** | `OperatorPhoenix/relic` | `relic-lenses` | `import relic_lenses` |
| **GENESIS** | `OperatorPhoenix/genesis` | `genesis-dynamics` | `import genesis_dynamics as genesis` |

All other fourteen repositories use matching repository and distribution names (see [reference/repositories.md](reference/repositories.md) for the complete nineteen-package table).

### Checking Artifact Digests Before Installing

Before running code from a release archive (whether from a local release bundle or after live PyPI publication), verify wheel (`.whl`) and source distribution (`.tar.gz`) digests against the Pass-5B checksum manifest:

- Checksum file: [`SHA256SUMS_RC_JAN1_PASS5B_FINAL.txt`](SHA256SUMS.txt)
- Deterministic build epoch: `SOURCE_DATE_EPOCH=1798761600` (`2027-01-01T00:00:00Z`)
- Locked build toolchain: `pip==25.3`, `setuptools==80.9.0`, `wheel==0.48.0`, `build==1.6.1`, `pyproject_hooks==1.3.3`, `packaging==26.4`, `colorama==0.4.6`, `tomli==2.2.1`, with `zlib 1.3.1` stream compatibility (`Generator: setuptools (80.9.0)`).
- Metadata verification split: `twine==7.0.0` runs in its own isolated `Python 3.12` verification job (`.github/release_twine_verifier.constraints.txt`), separated from the `Python 3.10–3.13` build and runtime matrix (`.github/release_build_toolchain.constraints.txt`).

On Linux or macOS:

```bash
sha256sum -c SHA256SUMS_RC_JAN1_PASS5B_FINAL.txt
```

On Windows PowerShell (checking any single archive):

```powershell
Get-FileHash .\arche_dynamics-0.1.6-py3-none-any.whl -Algorithm SHA256
```

### Installing and Running Package Checks

Once live PyPI publication is complete (or from a local wheelhouse directory using `--no-index --find-links <wheelhouse>`):

```bash
# Example: install and test the exact verification kernel and neural forensics reader
pip install verification-kernel==0.1.6 atlas-whitebox==0.1.6
python -I -B -O -X utf8 -c "import verification_kernel, atlas_whitebox; print('OK')"
```

```bash
# Example: install and test the saturating hypergraph core and THEIA readout tools
pip install arche-dynamics==0.1.6 theia-dynamics==0.1.6
python -I -B -O -X utf8 -c "import arche_dynamics as arche, theia_dynamics as theia; print('OK')"
```

```bash
# Example: install and test PHYSIS developmental physics and blind worlds
pip install physis-dynamics==0.1.4 physis-worlds==0.1.4 physis-lab==0.1.4
python -I -B -O -X utf8 -c "import physis_dynamics as physis, physis_worlds, physis_lab; print('OK')"
```

For `Python 3.11+`, adding `-P` (`python -I -P -B -O -X utf8`) further isolates the current working directory from `sys.path`. Every individual repository README in `repo-readmes/<slug>/README.md` lists the self-tests and worked examples for that package, with full specs in `repo-readmes/<slug>/REFERENCE.md`.

### Completed Local Verification vs. Pending External Runs

Locally, all `19 / 19` wheels match the prior sealed pass byte-for-byte, and all `38 / 38` wheels and source distributions rebuild bit-identically across `Python 3.11.9` and `Python 3.13.5`. All `19 / 19` repositories pass isolated zero-`torch` unit and runtime tests (`253` package unit tests, `18 / 18` `theia-dynamics` checks, and all `7 / 7` structural diagnostic modes) on both interpreters. All `1,755` Python files parse under `Python 3.10` AST, and `30 / 30` planted release adversaries fail closed.

Pending external steps include live GitHub Actions workflows on `ubuntu-24.04`, live PyPI uploads, large-scale multi-checkpoint GPU sweeps for frontier LLMs (beyond the `13 / 13` local offline pilot checks across `6` cached model families / `9` checkpoint snapshots up to 35B MoE and 8B dense), and observational runs on external longitudinal community logs.

---

## Route 3: Compile and Audit the Lean 4 Formal Proofs

Seventeen of the nineteen repositories carry compiled Lean 4 libraries (`physis-worlds` and `physis-lab` are pure-Python simulation and benchmark packages). Every Lean 4 library targets **`leanprover/lean4:v4.32.1`**, compiles with zero `sorry`, and uses only the three standard Lean axioms (`[Classical.choice, Quot.sound, propext]`).

### Acyclic Build Order (Layers 0 through 4)

The seventeen Lean 4 roots form a directed acyclic graph (`29` internal Lake dependency pins, zero circular imports):

| Build Layer | Repositories (`Lean 4 Root`) | Internal Lake Dependencies |
| :--- | :--- | :--- |
| **Layer 0 (Independent Roots)** | `arche-dynamics` (`Arche`), `verification-kernel` (`VerificationKernel`), `formal-mathematics` (`FormalMathematics`), `genesis` (`Genesis`) | `mathlib` only |
| **Layer 1** | `theia` (`Theia`), `exact-numerics` (`ExactNumerics`), `economic-networks` (`EconomicNetworks`), `algebraic-inference` (`AlgebraicInference`) | `Arche` (for `Theia`); `VerificationKernel` (for the other three) |
| **Layer 2** | `theia-silicon` (`TheiaSilicon`), `theia-communities` (`TheiaCommunities`), `theia-swarms` (`TheiaSwarms`), `theia-biophysics` (`TheiaBiophysics`), `theia-algorithms` (`TheiaAlgorithms`), `physis` (`Physis`), `relic` (`Relic`) | `Arche` + `Theia` (for THEIA spokes and `Physis`); `VerificationKernel` + `EconomicNetworks` (for `Relic`) |
| **Layer 3** | `sequence-optim` (`SequenceOptim`) | `VerificationKernel`, `EconomicNetworks`, `AlgebraicInference`, `Relic` |
| **Layer 4** | `atlas-whitebox` (`AtlasWhitebox`) | `VerificationKernel`, `FormalMathematics`, `ExactNumerics`, `EconomicNetworks`, `AlgebraicInference`, `Relic`, `SequenceOptim` |

### Building a Standalone Lean 4 Package

Install `elan` and the pinned toolchain `leanprover/lean4:v4.32.1`, then run inside any cloned repository:

```bash
lake build --wfail
```

To check that a specific theorem uses only standard axioms and zero `sorry`, add `#print axioms <Full.Theorem.Name>` in a scratch Lean file importing the package root and run `lake env lean <scratch.lean>`.

In local pre-launch rehearsal, a downstream `ExternalLaunchConsumer.lean` project importing all `17` Lean roots compiled under `lake build --wfail`, with all `29 / 29` internal Lake commit pins verified exact.

---

## Optional Offline Companion Resources

For offline reading or printed sheets, the release preserves an optional static site (`reproduce.html`, `boundaries.html`, searchable Theorem Explorer, and interactive Gallery) alongside print-ready PDF editions of all seventeen manuscripts. None of those optional tools are required to read, check, or use the research.
