# Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Hardness Magnification for MCSP (Lean 4) — v2.0.0

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25174479.svg)](https://doi.org/10.5281/zenodo.25174479)

**Author:** Edinson Yesid Carvajal Amaya  
**Toolchain:** Lean `v4.37.0-rc2` (`Mathlib` revision `0c200c9b54fe785fbaeea52be8f47c60245788bc`)  
**Verification Status:** 100% machine-checked across **25 Lean 4 modules** (`0 sorry`, standard axioms only: `propext`, `Classical.choice`, `Quot.sound`).

---

## Overview

This repository contains a formal Lean 4 development investigating conditional **Hardness Magnification** for the **Minimum Circuit Size Problem (MCSP)** toward **P ≠ NP**. Version `2.0.0` expands the initial `v1.0.0` framework with full formalizations of tree-circuit XOR masking, worst-case polynomial amplification via XOR-shift averaging, Markov–Chebyshev derivative bounds, low-weight DNF upper bounds, an unconditional $\sqrt{2^n/32}$ approximate degree lower bound for `MCSP 0`, and end-to-end conditional magnification theorems.

## Build Instructions

```bash
lake build Spec
```

## Module Inventory (25 Verified Files)

### Phase 1: Algebraic Degree, Multiparty NOF & Conditional Magnification
* `Spec/Circuit.lean` — Tree Boolean circuits (`BoolCircuit`), gate size, and minimum circuit complexity `CC(f)`.
* `Spec/ANF.lean` — Algebraic Normal Form (`anfCoeff`, `anfDegree`) over `ZMod 2`.
* `Spec/Orbits.lean` & `Spec/AffineFixed.lean` — Input permutations, order-2 involutions, and symmetric/affine fixed-point characterizations.
* `Spec/TruthTable.lean` & `Spec/TopCoeff.lean` — Truth-table representation and top-degree parity criterion.
* `Spec/MCSPDegree.lean` & `Spec/MCSPDegreeExample.lean` — Full ANF degree $2^n$ for `MCSP s` and constructive witness for $n=3, s=0$.
* `Spec/ApproxDegree.lean` & `Spec/Symmetrization.lean` — $\varepsilon$-approximate degree and Minsky–Papert symmetrization via descending Pochhammer polynomials.
* `Spec/Gowers.lean` — Multiparty cube (box) norm `gowersNorm` and Cauchy–Schwarz inequalities.
* `Spec/NOF.lean`, `Spec/NOFProtocol.lean` & `Spec/NOFGeneral.lean` — BNS correlation inequality and $k$-party NOF communication lower bounds for all $k \ge 1$.
* `Spec/Discrepancy.lean` — Multiparty discrepancy and block partitioning (`blockEquiv`, `blockedFn`).
* `Spec/FreeSimulation.lean` & `Spec/BlockMiss.lean` — Zero-cost simulation of subcircuits missing a block and Block-Miss Lemma (`size + 1 < k`).
* `Spec/Magnification.lean` — Oracle-circuit reduction and Conditional Magnification Theorem (`magnification_step_oracle`).

### Phase 2: Self-Correction, Markov Bounds & End-to-End Magnification
* `Spec/SelfCorrection.lean` — Tree-circuit XOR subadditivity (`CC(f ⊕ r) ≤ 2·CC(f) + 2·CC(r) + 4`) and hardness masking.
* `Spec/SelfCorrectionPolys.lean` — Degree invariance under XOR-shifts and worst-case amplification (`worstCase_of_shift_avg`).
* `Spec/GowersInverseBridge.lean` — Box-norm dual witness extraction (`exists_cylinder_correlation_of_gowersNorm`) and degree-driven magnification.
* `Spec/MCSPApproxDegree.lean` — Prefix-free Shannon circuit counting and slice-separation lower bounds (`approxDegree ≥ 1`).
* `Spec/MarkovBound.lean` — Markov–Chebyshev derivative inequality (`abs_derivative_le_of_abs_le_Icc`) and $\sqrt{2^n / (32(w_1 - w_0))}$ jump bound.
* `Spec/MCSPThresholdJump.lean` — Low-weight DNF circuit upper bound and unconditional proof that $\widetilde{\deg}_{1/3}(\text{MCSP}_0) \ge \sqrt{2^n / 32}$ for $n \ge 2$.
* `Spec/EndToEndMagnification.lean` — Layer-specific Shannon counting and end-to-end conditional magnification (`end_to_end_mcsp_jump_magnification`, `end_to_end_mcsp_zero_magnification`).

## Citation

```bibtex
@software{carvajal_amaya_2026_mcsp_lean4,
  author       = {Carvajal Amaya, Edinson Yesid},
  title        = {{Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Hardness Magnification for MCSP (Lean 4)}},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v2.0.0},
  doi          = {10.5281/zenodo.25174479},
  url          = {https://doi.org/10.5281/zenodo.25174479}
}
```
