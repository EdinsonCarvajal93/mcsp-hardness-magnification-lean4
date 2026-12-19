# Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Boolean Symmetric Hardness Magnification for MCSP (Lean 4) — v13.0.0

[![DOI](https://zenodo.org/badge/github/1495711251.svg)](https://doi.org/10.5281/zenodo.25174478)

**Author:** Edinson Yesid Carvajal Amaya  
**Toolchain:** `leanprover/lean4:v4.37.0-rc2`  
**Mathlib Revision:** `0c200c9b54fe785fbaeea52be8f47c60245788bc`  
**Verification Status:** 65 modules compiled cleanly, `0 sorry`, standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Key Verified Milestones in v13.0.0 (Modules 60–65)

1. **`boolCylinder_twoParty_eq_rect` (`Spec/PartialOrbitBooleanCylinders.lean`):** Exact characterization proving that every $\{0,1\}$-valued two-party cylinder ($k = 2$) is either identically zero or equals the combinatorial rectangle indicator $[x_0 \in S_0] \cdot [x_1 \in S_1]$, governed by $\mathrm{balancedAdvantage}(\mathrm{MCSP}_0, \mathrm{boolRect}\; S_0\; S_1) = \frac{1}{2}\left(\frac{h}{n+2} - \frac{|S_0||S_1| - h}{2^{2^n} - (n+2)}\right)$.
2. **`symmRect_dictator_clustering` & `boolRect_dictator_only_lt_two_fifths_iff` (`Spec/SymmetricRectangleInvariance.lean`):** Refutes the strict dense-factor inequality (`not_DenseFactorStrictClaim` at $n = 3$), proves the sharp density bound $|S_0|, |S_1| \ge \frac{3}{4} 2^B$ when $|S_0||S_1| > \frac{3}{4} D$, and proves that any $S_n$-invariant Boolean rectangle containing one dictator point contains all $n$ dictators ($h \ge n$), with exact threshold $|\mathrm{adv}| < 2/5 \iff |S_0||S_1| - n > \frac{n - 8}{5(n + 2)} D$ for $n \ge 4$.
3. **`exists_compl_pair_in_dense_inter` (`Spec/DenseSymmetricRectangles.lean`, `Spec/TwoPartyBooleanBridgeComplete.lean`):** Proves that dictator-free rectangles have at most $h \le 2$ constant YES-hits and $|\mathrm{adv}| \le 3/8 < 2/5$ when $|S_0||S_1| \le \frac{3}{4} D$, while dense rectangles ($|S_0||S_1| > \frac{3}{4} D$) satisfy the strict diagonal overlap $|S_0 \cap S_1| > 2^{B - 1}$ and contain a complementary pair $a, \neg a \in S_0 \cap S_1$.
4. **`twoParty_booleanSymmBridge_n2_n3` & `symmRect_s_pred_invariant` (`Spec/SymmetricDenseOrbitClosure.lean`):** Unconditionally verifies `BooleanSymmBridgeConjecture 0 0 _ (2/5)` at $n = 2$ and $n = 3$, and proves via `embedPerm` that $S_0$, $S_1$, and $S_0 \cap S_1$ are invariant under the blockwise action of $S_{n-1}$.
5. **`twoParty_boolSymmCylinder_synthesis` & `boolRect_dictator_only_n4_to_n8_lt_two_fifths` (`Spec/SymmetricRectangleSynthesis.lean`):** Completely eliminates dictator-only rectangles for $4 \le n \le 8$ and classifies every two-party Boolean symmetric cylinder for $n \ge 4$ into either $|\mathrm{adv}| < 2/5$ or two tightly constrained $S_{n-1}$-invariant structural families (clustered with $h \ge n$, or dense dictator-free with $h \le 2$ and a complementary pair in $S_0 \cap S_1$).

## Complete Module Inventory (65 Verified Files)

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
35. `Spec/SpectralCancellationN3.lean` — Exact Walsh spectrum for $n = 3$ ($128/251$ dilution ceiling) and asymptotic limit $1/2$.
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
53. Spec/SymmetricPolyBridge.lean — Equivalence inSymmP_MCSP_iff_inUniformP, conditional $\mathrm{P}/\mathrm{poly}$ separation (not_inUniformP_MCSP_of_two_fifths_bridge), and fixed-point product bound.
54. Spec/SymmetricOrbitDecomposition.lean — Complete factorization of two-party fixed-point cylinders (fixedPoint_cylinder_factorizes) and universal $< 2/5$ immunity across all block partitions (general_split_fixedPoint_cylinder_lt_two_fifths).

### Phase 8 & 9: Boolean Symmetric Bridge & Universal Multi-Orbit Immunity

55. Spec/IntermediateWeightOrbits.lean — Exact closed-form advantage on the Hamming-weight-1 orbit and fractional counterexample at $n = 50$ ($q = 22/25$, $\mathrm{adv} \approx 0.41 > 2/5$).
56. Spec/WeightOneCylinderObstruction.lean — Block-location analysis proving weightOneOrbitTest is a valid symmetric cylinder for every $k \ge 2$ split, refuting the continuous $2/5$ bridge at $n = 50$.
57. Spec/BooleanSymmetricBridge.lean — ${0,1}$-valued Boolean Symmetric Cylinder Bridge (BooleanSymmBridgeConjecture), preserving full $\mathrm{P}/\mathrm{poly}$ separation (not_inUniformP_MCSP_of_boolean_two_fifths_bridge) while bounding all Boolean weight-1 tests by $\le 1/6 < 2/5$.
58. Spec/GeneralWeightOrbitTests.lean — Closed-form binomial advantage and universal $\le 1/6 < 2/5$ immunity across all intermediate Hamming-weight orbits $1 \le w \le n - 1$ for every $n \ge 2$.
59. Spec/MultiOrbitBooleanCylinders.lean — Exact multi-orbit sums and universal immunity (multiOrbitBoolTest_abs_advantage_lt_two_fifths: $|\mathrm{adv}| \le \mathrm{extremePointValue}(n) < 3/8 < 2/5$) across all $n + 1$ Hamming-weight orbits simultaneously.

### Phase 10: Two-Party Rectangular Decomposition, $S_{n-1}$ Orbit Closure & Synthesis

60. Spec/PartialOrbitBooleanCylinders.lean — Rectangular characterization of two-party Boolean cylinders (boolCylinder_twoParty_eq_rect), exact YES-hit advantage formula, and $\le 3/8 < 2/5$ bound for $\le 1$ hit with moderate area.
61. Spec/SymmetricRectangleInvariance.lean — Strict dense-factor refutation (not_DenseFactorStrictClaim), sharp bound $|S_0|, |S_1| \ge \frac{3}{4} 2^B$, mandatory clustering of all $n$ dictators (symmRect_dictator_clustering), and exact area-excess threshold $\frac{n - 8}{5(n + 2)} D$.
62. Spec/DenseSymmetricRectangles.lean — At most $2$ constant YES-hits in dictator-free rectangles (boolRect_no_dictator_hits_le_two), $< 2/5$ immunity under moderate area, and $|S_0 \cap S_1| \ge 2^{B - 1}$ overlap in the dense regime.
63. Spec/TwoPartyBooleanBridgeComplete.lean — Strict diagonal overlap $|S_0 \cap S_1| > 2^{B - 1}$ via AM–GM inequality, mandatory existence of complementary pairs $(a, \neg a)$ in $S_0 \cap S_1$ (exists_compl_pair_in_dense_inter), and refined trichotomy.
64. Spec/SymmetricDenseOrbitClosure.lean — Unconditional validation of BooleanSymmBridgeConjecture 0 0 _ (2/5) at $n = 2$ and $n = 3$ (twoParty_booleanSymmBridge_n2_n3), blockwise action embedPerm of $S_{n-1}$, and invariance of $S_0$, $S_1$, and $S_0 \cap S_1$ (symmRect_s_pred_invariant).
65. Spec/SymmetricRectangleSynthesis.lean — Complete elimination of dictator-only rectangles for $4 \le n \le 8$ (boolRect_dictator_only_n4_to_n8_lt_two_fifths), full coverage $n \le 3$ (twoParty_booleanSymmBridge_all_le_three), and Master Rectangular Synthesis Theorem for $n \ge 4$ (twoParty_boolSymmCylinder_synthesis).

## Building

~~~bash
lake exe cache get
lake build
~~~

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
