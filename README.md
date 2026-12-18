# Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Boolean Symmetric Hardness Magnification for MCSP (Lean 4) — v10.0.0

[![DOI](https://zenodo.org/badge/github/1495711251.svg)](https://doi.org/10.5281/zenodo.25174478)

**Author:** Edinson Yesid Carvajal Amaya  
**Toolchain:** `leanprover/lean4:v4.37.0-rc2`  
**Mathlib Revision:** `0c200c9b54fe785fbaeea52be8f47c60245788bc`  
**Verification Status:** 58 modules compiled cleanly, `0 sorry`, standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Key Verified Milestones in v10.0.0 (Modules 54–58)

1. **`multiOrbitBoolTest_abs_advantage_lt_two_fifths` (`Spec/MultiOrbitBooleanCylinders.lean`):** Universal proof that for **every** $n \ge 2$, **every** block partition $2^n = k \cdot B$, and **every** choice of $\{0,1\}$-valued selectors $M \in \{0, 1\}$, $(p_w, q_w) \in \{0, 1\}^2$ across **all $n + 1$ Hamming-weight orbits simultaneously**, the resulting $S_n$-invariant multi-orbit product test satisfies $|\mathrm{balancedAdvantage}(\mathrm{MCSP}_0, C)| \le \mathrm{extremePointValue}(n) < 3/8 < 2/5$.
2. **`not_inUniformP_MCSP_of_boolean_two_fifths_bridge` & `not_inUniformP_MCSP_superpoly_of_boolean_two_fifths_bridge` (`Spec/BooleanSymmetricBridge.lean`):** Proves that restricting the symmetric bridge conjecture to $\{0,1\}$-valued symmetric cylinders (`BooleanSymmBridgeConjecture`) eliminates the fractional $q = 22/25$ weight-1 counterexample at $n = 50$ (`Spec/IntermediateWeightOrbits.lean`, `Spec/WeightOneCylinderObstruction.lean`) while preserving full $\mathrm{P}/\mathrm{poly}$ circuit separation (`¬ InUniformP`).
3. **`boolean_weightOrbitTest_abs_advantage_lt_two_fifths` (`Spec/GeneralWeightOrbitTests.lean`):** Establishes closed-form binomial advantage formulas and proves $|\mathrm{adv}| \le 1/6 < 2/5$ for all $\{0,1\}$-parameter product tests supported on any intermediate Hamming-weight orbit $1 \le w \le n - 1$ for every $n \ge 2$.
4. **`no_symm_oracle_circuit_MCSP_zero_n3` & `no_symm_circuit_MCSP_zero_n3` (`Spec/SymmetricBridgeN3.lean`, `Spec/AsymptoticSymmetricBridge.lean`):** Unconditional separation at $n = 3, k = 2, B = 4, s = 0$ (zero open hypotheses), derived from the exact $S_3$-invariant cylinder maximum $M_3 = 224/1255 < 1/5$.

## Complete Module Inventory (58 Verified Files)

### Phase 1: Symmetries, ANF Degree, Box Norms & Conditional Magnification
1. `Spec/Circuit.lean` — Tree Boolean circuits, `CC(f)`, `MCSP`, negation symmetry, and permutation invariance.
2. `Spec/ANF.lean` — Algebraic Normal Form over `ZMod 2`, uniqueness, and permutation degree invariance.
3. `Spec/Orbits.lean` — Refutation of full $S_n$ orbit parity and order-2 involution parity theorems.
4. `Spec/AffineFixed.lean` — Complete classification of affine fixed points (`anfDegree_le_one_isFixed_iff`).
5. `Spec/TruthTable.lean` — Truth-table encoding (`inputIndex`, `tableToFun`, `predFn`).
6. `Spec/TopCoeff.lean` — Top-degree ANF coefficient parity criterion (`top_coeff_criterion`).
7. `Spec/MCSPDegree.lean` — Full ANF degree $2^n$ of $\mathrm{MCSP}_s$ under coordinate swaps.
8. `Spec/MCSPDegreeExample.lean` — Functional completeness and constructive instance $n = 3, s = 0$ (degree $8$).
9. `Spec/ApproxDegree.lean` — $\varepsilon$-approximate degree (`approxDegree`) and fundamental bounds.
10. `Spec/Symmetrization.lean` — Minsky–Papert symmetrization (`minsky_papert_symmetrization`).
11. `Spec/Gowers.lean` — Multiparty cube (box) norm (`gowersNormPow`, `gowersNorm`) and non-negativity.
12. `Spec/NOF.lean` — Cylinder intersections (`IndepOfBlock`, `IsCylinder`) and BNS bounds for $k = 1, 2$.
13. `Spec/NOFProtocol.lean` — Deterministic NOF broadcast trees (`NOFProtocol`) and communication lower bounds.
14. `Spec/NOFGeneral.lean` — Inductive BNS and NOF bounds for all $k \ge 1$.
15. `Spec/Discrepancy.lean` — Multiparty discrepancy (`multipartyDiscrepancy`) and block partition (`blockEquiv`).
16. `Spec/FreeSimulation.lean` — Free Simulation Lemma for subcircuits missing at least one block.
17. `Spec/BlockMiss.lean` — Small-circuit block-miss lemma (`size + 1 < k`) and combination width lower bound.
18. `Spec/Magnification.lean` — Non-uniform size classes, oracle circuits (`BoolCircuit.subst`), and conditional magnification.

### Phase 2: XOR Self-Correction, Markov–Chebyshev Bounds & Threshold Jumps
19. `Spec/SelfCorrection.lean` — Tree XOR masking (`2·CC + 4`) and finite truth-table circuit search (`native_decide`).
20. `Spec/SelfCorrectionPolys.lean` — XOR-shift invariance and worst-case amplification (`worstCase_of_shift_avg`).
21. `Spec/GowersInverseBridge.lean` — Box-norm dual witness (`exists_cylinder_correlation_of_gowersNorm`) and contrapositive.
22. `Spec/MCSPApproxDegree.lean` — Polish-notation Shannon counting and $\widetilde{\deg}_{1/3}(\mathrm{MCSP}_s) \ge 1$.
23. `Spec/MarkovBound.lean` — Markov's inequality (constant $4$) and square-root jump bound $\sqrt{2^n / 32\Delta w}$.
24. `Spec/MCSPThresholdJump.lean` — Low-weight DNF circuit upper bounds and $\widetilde{\deg}_{1/3}(\mathrm{MCSP}_0) \ge \sqrt{2^n / 32}$.
25. `Spec/EndToEndMagnification.lean` — Layer-specific Shannon counting and end-to-end jump magnification.

### Phase 3: Global Bias Resolution & Balanced Magnification
26. `Spec/BlockProducts.lean` — Multilinear block-omitting representation (`mlPoly_of_indepOfBlock`) and `BridgeConjecture`.
27. `Spec/BridgeTest.lean` — Global-bias refutation of `BridgeConjecture 0` via constant block products.
28. `Spec/CenteredBridge.lean` — Bias-free centering (`centeredFn`) and centered magnification.
29. `Spec/CenteredBridgeTest.lean` — Exact parity correlation analysis ($1/2$) for $n = 2, k = B = 2$.
30. `Spec/BalancedMCSP.lean` — Balanced 50/50 advantage (`balancedAdvantage`), $(1 - \mu^2)$ rescaling identity, and `balanced_nof_lower_bound`.
31. `Spec/BalancedMagnification.lean` — `BalancedBridgeConjecture`, `balanced_magnification_from_approxDegree`, and `balanced_end_to_end_mcsp_jump` ($2^w \cdot \gamma < 1$).

### Phase 4 & 5: Walsh–Fourier Spectral Analysis & Structural Obstructions
32. `Spec/FourierOrthogonality.lean` — Walsh characters (`walshChar`), orthogonality, and exact drop from $2/3$ to $1/3$ under parity orthogonality.
33. `Spec/HighDegreeBridge.lean` — Affine orthogonality (`IsAffineOrthogonal`), degree-2 counterexample ($1/3$), and exact threshold $1/3 < \gamma^4$.
34. `Spec/LowDegreeOrthBridge.lean` — Low-degree orthogonality (`IsLowDegreeOrthogonal`), parity-complement duality, and `lowDegree_orth_balanced_magnification`.
35. `Spec/SpectralCancellationN3.lean` — Exact Walsh spectrum for $n = 3$ ($128/251$ dilution bound) and asymptotic limit $1/2$.
36. `Spec/AsymptoticFourierBound.lean` — Subexponential support bound $(n+5)^{2s+2}$, exact dilution threshold $2N < 2^{2^n}$, and Master Synthesis Theorems.
37. `Spec/PvsNPConnection.lean` — Polynomial-size circuit connection (`InUniformP`) and conditional $\mathrm{P}/\mathrm{poly}$ separation.
38. `Spec/ParameterScaling.lean` — Asymptotic parameter scaling ($k = 2^{\lfloor n/2 \rfloor}$, $s = n^{\lfloor \log_2 n \rfloor}$, $n \ge 128$).
39. `Spec/SuperpolyThresholdJump.lean` — Central binomial slice hardness and comparator upper-bound obstruction ($s < 2n$).
40. `Spec/DirectSuperpolyMagnification.lean` — Refutation of doubly-exponential $\gamma^{2^k}$ bridges at superpolynomial size.
41. `Spec/TwoPartyBridge.lean` — Calibrated $k = 2$ regime ($\gamma^4 = 1/256$) and geometric slice-fraction bound.
42. `Spec/DirectDiscrepancyBridge.lean` — Direct cylinder advantage bridge (`DirectDiscrepancyBridgeConjecture`) and immunity of all-zero block cylinders.
43. `Spec/CylinderCoverObstruction.lean` — Projective YES-cover cylinder obstruction and necessary flood regime ($\frac{1}{2}\#\mathrm{NO} < \#\mathrm{YES} \cdot 2^B$).
44. `Spec/TwoSidedCylinderBridge.lean` — Two-sided obstruction via complement duality for dense cylinders.

### Phase 6 & 7: Symmetric-Cylinder Magnification, Exact $n = 3$ Bounds & Fixed-Point Immunity
45. `Spec/SymmetricCylinderBarrier.lean` — Persistence under linear $S_n$-averaging and non-constant symmetric cylinders (`allZeroTableCylinder`).
46. `Spec/SymmetricBridgeMagnification.lean` — `IsSymmCylinder`, `SymmetricCylinderBridgeConjecture`, and exact $1/6$ maximum at $n = 2$.
47. `Spec/SymmetricOracleMagnification.lean` — Negation-pairing bound for `evalZeroCylinder` and symmetric NOF lower bound ($1 \le 2^{\text{cost}+1}\delta$).
48. `Spec/SymmetricEndToEnd.lean` — End-to-end symmetric magnification and unconditional $n = 2$ NOF separation ($\delta = 1/5$).
49. `Spec/SymmetricCircuitBridge.lean` — `IsSymmOracleCircuit`, atomic fiber decomposition, `symmetric_oracle_magnification`, and unconditional $n = 2$ circuit separation.
50. `Spec/SymmetricBridgeN3.lean` — Exact $S_3$-invariant cylinder maximum $M_3 = 224/1255 < 1/5$ at $n = 3$ and unconditional separation (`no_symm_oracle_circuit_MCSP_zero_n3`).
51. `Spec/ExtremePointCylinders.lean` — Closed-form advantage of $[f(0^n) = \mathrm{false}] \cdot [f(1^n) = \mathrm{true}]$ for all $n \ge 2$ and asymptotic convergence to $3/8$.
52. `Spec/AsymptoticSymmetricBridge.lean` — Compatibility at threshold $\delta = 2/5$ ($< 1/2$) and general symmetric circuit exclusion (`no_symm_circuit_of_two_fifths_bridge`).
53. `Spec/SymmetricPolyBridge.lean` — Equivalence `inSymmP_MCSP_iff_inUniformP`, conditional $\mathrm{P}/\mathrm{poly}$ separation (`not_inUniformP_MCSP_of_two_fifths_bridge`), and fixed-point product bound.
54. `Spec/SymmetricOrbitDecomposition.lean` — Complete factorization of two-party fixed-point cylinders (`fixedPoint_cylinder_factorizes`) and universal $< 2/5$ immunity across all block partitions (`general_split_fixedPoint_cylinder_lt_two_fifths`).

### Phase 8 & 9: Boolean Symmetric Bridge & Universal Multi-Orbit Immunity
55. Spec/IntermediateWeightOrbits.lean — Exact closed-form advantage on the Hamming-weight-1 orbit and fractional counterexample at $n = 50$ ($q = 22/25$, $\mathrm{adv} \approx 0.41 > 2/5$).
56. Spec/WeightOneCylinderObstruction.lean — Block-location analysis proving weightOneOrbitTest is a valid symmetric cylinder for every $k \ge 2$ split, refuting the continuous $2/5$ bridge at $n = 50$.
57. Spec/BooleanSymmetricBridge.lean — {0,1}-valued Boolean Symmetric Cylinder Bridge (BooleanSymmBridgeConjecture), preserving full $\mathrm{P}/\mathrm{poly}$ separation (not_inUniformP_MCSP_of_boolean_two_fifths_bridge) while bounding all Boolean weight-1 tests by $\le 1/6 < 2/5$.
58. Spec/GeneralWeightOrbitTests.lean — Closed-form binomial advantage and universal $\le 1/6 < 2/5$ immunity across all intermediate Hamming-weight orbits $1 \le w \le n - 1$ for every $n \ge 2$.
59. Spec/MultiOrbitBooleanCylinders.lean — Exact multi-orbit sums and universal immunity (multiOrbitBoolTest_abs_advantage_lt_two_fifths: $|\mathrm{adv}| \le \mathrm{extremePointValue}(n) < 3/8 < 2/5$) across all $n + 1$ Hamming-weight orbits simultaneously.

## Building

```bash
lake exe cache get
lake build
```

## Citation

```bibtex
@software{carvajal_amaya_2026_mcsp_lean4,
  author       = {Carvajal Amaya, Edinson Yesid},
  title        = {{Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Symmetric Hardness Magnification for MCSP in Lean 4}},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v7.0.0},
  doi          = {10.5281/zenodo.25341643},
  url          = {https://doi.org}
}
```
