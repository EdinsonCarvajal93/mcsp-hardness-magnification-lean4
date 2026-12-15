# Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Balanced Hardness Magnification for MCSP (Lean 4) — v3.0.0

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25174479.svg)](https://doi.org/10.5281/zenodo.25174479)

**Author:** Edinson Yesid Carvajal Amaya  
**Toolchain:** `leanprover/lean4:v4.37.0-rc2`  
**Mathlib Revision:** `0c200c9b54fe785fbaeea52be8f47c60245788bc`  
**Verification Status:** 31 modules compiled cleanly, `0 sorry`, standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`).

---

## Overview

This repository contains a machine-checked formalization in **Lean 4** establishing a conditional Hardness Magnification framework toward separating **P ≠ NP** via the Minimum Circuit Size Problem ($\mathrm{MCSP}_s$).

Version `3.0.0` resolves the global-bias obstruction identified in earlier versions by introducing the **Balanced Two-Distribution Advantage** ($\mathrm{balancedAdvantage}$), proving the exact rescaling identity $(1 - \mu^2)\cdot \mathrm{balancedAdvantage}(F, T) = \mathbb{E}[(\mathrm{signFn}\,F - \mu)\cdot T]$, and deriving the bias-free **Balanced Magnification Theorem** (`balanced_end_to_end_mcsp_jump`) under the threshold $2^w \cdot \gamma < 1$.

---

## Included Artifacts

* `5bc377ec-d7ad-57e9-8200-4ea6bb50afcc-aristotle.tar.gz` — Complete Lean 4 source archive containing `Spec.lean`, `lean-toolchain`, and all 31 verified modules under `Spec/`.
* `Manuscript_MCSP_P_vs_NP_v3_0_EN.docx` — Full academic manuscript in English (v3.0.0).
* `Manuscrito_Final_MCSP_P_vs_NP_v3_0.docx` — Full academic manuscript in Spanish (v3.0.0).
* `README.md` — Technical documentation and complete module inventory.

---

## Complete Module Inventory (31 Verified Files)

### Phase 1: Foundations, ANF, Box Norms, NOF Protocols & Conditional Magnification
1. `Spec/Circuit.lean` — Tree Boolean circuits, minimum circuit complexity `CC(f)`, `MCSP`, negation symmetry (`neg_circuit_complexity_le`), and permutation invariance (`mcsp_perm_invariant`).
2. `Spec/ANF.lean` — Algebraic Normal Form over `ZMod 2` (`anfCoeff`, `anfDegree`), Möbius uniqueness (`anf_unique`), and permutation degree invariance (`anfDegree_permAct`).
3. `Spec/Orbits.lean` — Refutation of full $S_n$ orbit parity (`not_orbitParityClaim`, `not_fixedPointClaim`) and proofs of order-2 involution pairing (`orbitUnder_involution_ncard`, `even_card_not_fixed_involution`).
4. `Spec/AffineFixed.lean` — Complete classification of affine permutation-invariant functions (`anfDegree_le_one_isFixed_iff`).
5. `Spec/TruthTable.lean` — Truth-table encoding (`inputIndex`, `tableToFun`, `predFn`).
6. `Spec/TopCoeff.lean` — Top-degree ANF coefficient parity criterion (`top_coeff_criterion`).
7. `Spec/MCSPDegree.lean` — Full ANF degree $2^n$ of $\mathrm{MCSP}_s$ under coordinate swaps (`anfDegree_MCSP_eq_of_odd_swap_fixed`).
8. `Spec/MCSPDegreeExample.lean` — Functional completeness (`circuitComputable_all_fun`) and constructive witness for $n = 3, s = 0$ (`anfDegree_MCSP_zero_three`).
9. `Spec/ApproxDegree.lean` — $arepsilon$-approximate degree (`approxDegree`) and basic bounds.
10. `Spec/Symmetrization.lean` — Minsky–Papert symmetrization (`minsky_papert_symmetrization`).
11. `Spec/Gowers.lean` — Multiparty cube (box) norm (`gowersNormPow`, `gowersNorm`) and non-negativity for all $k \ge 1$.
12. `Spec/NOF.lean` — Cylinder intersections (`IndepOfBlock`, `IsCylinder`) and BNS correlation bounds for $k = 1, 2$.
13. `Spec/NOFProtocol.lean` — Deterministic NOF broadcast trees (`NOFProtocol`) and communication lower bounds.
14. `Spec/NOFGeneral.lean` — General inductive BNS and NOF lower bounds for all $k \ge 1$ (`bns_k`, `nof_lower_bound_std_k`).
15. `Spec/Discrepancy.lean` — Multiparty discrepancy (`multipartyDiscrepancy`) and block partition (`blockEquiv`).
16. `Spec/FreeSimulation.lean` — Free Simulation Lemma (`eval_indep_of_not_touchesAllBlocks`) for subcircuits missing at least one block.
17. `Spec/BlockMiss.lean` — Small-circuit block-miss lemma (`size + 1 < k`) and combination width lower bound (`combination_width_lower_bound`).
18. `Spec/Magnification.lean` — Non-uniform size classes, oracle circuits (`BoolCircuit.subst`), and conditional magnification (`magnification_step_oracle`).

### Phase 2: XOR Masking, Markov Bounds, Shannon Counting & End-to-End Jump Magnification
19. `Spec/SelfCorrection.lean` — Tree XOR masking (`circuitComplexity_xor_le_two_mul`, `hardness_xor_masking_two_mul`) and finite truth-table circuit search.
20. `Spec/SelfCorrectionPolys.lean` — XOR-shift invariance (`degree_shift_mlPoly`) and worst-case amplification (`worstCase_of_shift_avg`).
21. `Spec/GowersInverseBridge.lean` — Box-norm dual witness (`exists_cylinder_correlation_of_gowersNorm`) and degree-driven magnification (`magnification_from_approxDegree`).
22. `Spec/MCSPApproxDegree.lean` — Polish-notation Shannon counting (`exists_hard_function_of_size_lt`) and $\widetilde{\deg}_{1/3}(\mathrm{MCSP}_s) \ge 1$.
23. `Spec/MarkovBound.lean` — Markov's inequality with constant $4$ (`abs_derivative_le_of_abs_le_Icc`) and square-root jump bound $\sqrt{2^n / (32\Delta w)}$.
24. `Spec/MCSPThresholdJump.lean` — Low-weight DNF circuit upper bounds and unconditional bound $\widetilde{\deg}_{1/3}(\mathrm{MCSP}_0) \ge \sqrt{2^n / 32}$ (`approxDegree_MCSP_zero`).
25. `Spec/EndToEndMagnification.lean` — Layer-specific Shannon counting (`exists_hard_in_weight_slice`) and end-to-end jump magnification (`end_to_end_mcsp_jump_magnification`).

### Phase 3: Bias Elimination, Centered Analysis & Balanced Magnification
26. `Spec/BlockProducts.lean` — Multilinear block-omitting representation (`mlPoly_of_indepOfBlock`) and `BridgeConjecture`.
27. `Spec/BridgeTest.lean` — Global-bias refutation of `BridgeConjecture 0` via constant block products (`not_bridgeConjecture_MCSP_zero`).
28. `Spec/CenteredBridge.lean` — Bias-free centering (`centeredFn`) and centered magnification (`centered_magnification_from_approxDegree`).
29. `Spec/CenteredBridgeTest.lean` — Exact parity correlation analysis ($1/2$) for $n = 2, k = B = 2$ (`centered_max_corr_n2`).
30. `Spec/BalancedMCSP.lean` — Balanced 50/50 two-distribution advantage (`balancedAdvantage`), rescaling identity (`one_sub_sq_mul_balancedAdvantage`), and `balanced_nof_lower_bound`.
31. `Spec/BalancedMagnification.lean` — `BalancedBridgeConjecture`, `balanced_magnification_from_approxDegree`, and bias-free `balanced_end_to_end_mcsp_jump` ($2^w \cdot \gamma < 1$).

---

## Building & Verification

To verify all 31 modules locally with Lean 4:

```bash
tar -xzf 5bc377ec-d7ad-57e9-8200-4ea6bb50afcc-aristotle.tar.gz
lake exe cache get
lake build Spec
```

---

## Citation

```bibtex
@software{carvajal_amaya_2026_mcsp_lean4,
  author       = {Carvajal Amaya, Edinson Yesid},
  title        = {{Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Balanced Hardness Magnification for MCSP (Lean 4)}},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {3.0.0},
  doi          = {10.5281/zenodo.25174479},
  url          = {https://doi.org/10.5281/zenodo.25174479}
}
```
