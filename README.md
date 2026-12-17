# Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Fourier-Driven Hardness Magnification for MCSP (Lean 4) — v5.0.0

[![DOI](https://zenodo.org/badge/github/1495711251.svg)](https://doi.org/10.5281/zenodo.25174478)

**Author:** Edinson Yesid Carvajal Amaya  
**Toolchain:** `leanprover/lean4:v4.34.0`  
**Mathlib Revision:** `0c200c9b54fe785fbaeea52be8f47c60245788bc`  
**Verification Status:** 36 modules compiled cleanly, `0 sorry`, standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Master Verified Theorems (`Spec/AsymptoticFourierBound.lean`)

1. **`mcsp_fourier_magnification_synthesis_balanced`:** Under the Markov–Chebyshev slice-jump condition $d < \sqrt{2^n / (32(w_1 - w_0))}$, $2^w \cdot \gamma < 1$, and `BalancedBridgeConjecture`, no oracle circuit with $w$ oracle gates of subcircuit size $q$ ($q + 1 < k$, $2^n = k \cdot B$) computes $\text{MCSP}_s$.
2. **`mcsp_fourier_magnification_synthesis`:** Under the weaker `LowDegreeOrthBalancedBridgeConjecture` at degree $r$, any small oracle circuit computing $\text{MCSP}_s$ forces a block-omitting $[-1, 1]$-valued product with balanced 50/50 advantage $\ge \gamma^{2^k}$ exhibiting nonzero Fourier correlation with a low-degree Walsh character ($|S| \le r$) or global parity ($S = \text{univ}$).
3. **`abs_balancedAdvantage_walsh_MCSP_lt_one`:** Whenever $2(n + 5)^{2s + 2} < 2^{2^n}$, every non-empty Walsh character has balanced advantage strictly below $1$ (with sharp threshold $2N < 2^{2^n}$).

## Complete Module Inventory (36 Verified Files)

### Phase 1: Symmetries, ANF Degree, Box Norms & Conditional Magnification
1. `Spec/Circuit.lean` — Tree Boolean circuits, `CC(f)`, `MCSP`, negation symmetry, and permutation invariance.
2. `Spec/ANF.lean` — Algebraic Normal Form over `ZMod 2`, uniqueness, and permutation degree invariance.
3. `Spec/Orbits.lean` — Refutation of full $S_n$ orbit parity and order-2 involution parity theorems.
4. `Spec/AffineFixed.lean` — Complete classification of affine fixed points (`anfDegree_le_one_isFixed_iff`).
5. `Spec/TruthTable.lean` — Truth-table encoding (`inputIndex`, `tableToFun`, `predFn`).
6. `Spec/TopCoeff.lean` — Top-degree ANF coefficient parity criterion (`top_coeff_criterion`).
7. `Spec/MCSPDegree.lean` — Full ANF degree $2^n$ of $\text{MCSP}_s$ under coordinate swaps.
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
22. `Spec/MCSPApproxDegree.lean` — Polish-notation Shannon counting and $\widetilde{\deg}_{1/3}(\text{MCSP}_s) \ge 1$.
23. `Spec/MarkovBound.lean` — Markov's inequality (constant $4$) and square-root jump bound $\sqrt{2^n / 32\Delta w}$.
24. `Spec/MCSPThresholdJump.lean` — Low-weight DNF circuit upper bounds and $\widetilde{\deg}_{1/3}(\text{MCSP}_0) \ge \sqrt{2^n / 32}$.
25. `Spec/EndToEndMagnification.lean` — Layer-specific Shannon counting and end-to-end jump magnification.

### Phase 3: Global Bias Resolution & Balanced Magnification
26. `Spec/BlockProducts.lean` — Multilinear block-omitting representation (`mlPoly_of_indepOfBlock`) and `BridgeConjecture`.
27. `Spec/BridgeTest.lean` — Global-bias refutation of `BridgeConjecture 0` via constant block products.
28. `Spec/CenteredBridge.lean` — Bias-free centering (`centeredFn`) and centered magnification.
29. `Spec/CenteredBridgeTest.lean` — Exact parity correlation analysis ($1/2$) for $n = 2, k = B = 2$.
30. `Spec/BalancedMCSP.lean` — Balanced 50/50 advantage (`balancedAdvantage`), $(1 - \mu^2)$ rescaling identity, and `balanced_nof_lower_bound`.
31. `Spec/BalancedMagnification.lean` — `BalancedBridgeConjecture`, `balanced_magnification_from_approxDegree`, and `balanced_end_to_end_mcsp_jump` ($2^w \cdot \gamma < 1$).

### Phase 4 & 5: Walsh–Fourier Spectral Analysis & Asymptotic Synthesis
32. `Spec/FourierOrthogonality.lean` — Walsh characters (`walshChar`), orthogonality, and exact drop from $2/3$ to $1/3$ under parity orthogonality.
33. `Spec/HighDegreeBridge.lean` — Affine orthogonality (`IsAffineOrthogonal`), degree-2 counterexample ($1/3$), and exact threshold $1/3 < \gamma^4$.
34. `Spec/LowDegreeOrthBridge.lean` — Low-degree orthogonality (`IsLowDegreeOrthogonal`), parity-complement duality, and `lowDegree_orth_balanced_magnification`.
35. `Spec/SpectralCancellationN3.lean` — Exact Walsh spectrum for $n = 3$ ($128/251$ dilution bound) and asymptotic limit $1/2$.
36. `Spec/AsymptoticFourierBound.lean` — Subexponential support bound $(n+5)^{2s+2}$, exact dilution threshold $2N < 2^{2^n}$, and Master Synthesis Theorems.

## Citation

```bibtex
@software{carvajal_amaya_2026_mcsp_lean4,
  author       = {Carvajal Amaya, Edinson Yesid},
  title        = {{Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Fourier-Driven Hardness Magnification for MCSP in Lean 4}},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v5.0.0},
  doi          = {10.5281/zenodo.25174479},
  url          = {https://doi.org}
}
```
