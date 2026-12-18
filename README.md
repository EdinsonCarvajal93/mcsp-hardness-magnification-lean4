# Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Boolean Symmetric Hardness Magnification for MCSP (Lean 4) — v10.0.0

[![DOI](https://zenodo.org/badge/github/1495711251.svg)](https://doi.org/10.5281/zenodo.25174478)

**Author:** Edinson Yesid Carvajal Amaya  
**Toolchain:** `leanprover/lean4:v4.37.0-rc2`  
**Mathlib Revision:** `0c200c9b54fe785fbaeea52be8f47c60245788bc`  
**Verification Status:** 58 modules compiled cleanly, `0 sorry`, standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`).

## Key Verified Milestones in v10.0.0 (Modules 54–58)

1. **`multiOrbitBoolTest_abs_advantage_lt_two_fifths` (`Spec/MultiOrbitBooleanCylinders.lean`):** Universal proof that for **every** $n \ge 2$, **every** block partition $2^n = k \cdot B$, and **every** choice of $\{0,1\}$-valued selectors $M \in \{0, 1\}$, $(p_w, q_w) \in \{0, 1\}^2$ across **all $n + 1$ Hamming-weight orbits simultaneously**, the resulting $S_n$-invariant multi-orbit product test satisfies $|\mathrm{balancedAdvantage}(\mathrm{MCSP}_0, C)| \le \mathrm{extremePointValue}(n)  2/5$).
55. `Spec/WeightOneCylinderObstruction.lean` — Block-location analysis proving `weightOneOrbitTest` is a valid symmetric cylinder for every $k \ge 2$ split.
56. Spec/BooleanSymmetricBridge.lean — {0,1}-valued Boolean Symmetric Cylinder Bridge (BooleanSymmBridgeConjecture), preserving full $\mathrm{P}/\mathrm{poly}$ separation (not_inUniformP_MCSP_of_boolean_two_fifths_bridge) while bounding all Boolean weight-1 tests by $\le 1/6 < 2/5$.
57. Spec/GeneralWeightOrbitTests.lean — Closed-form binomial advantage and universal $\le 1/6 < 2/5$ immunity across all intermediate Hamming-weight orbits $1 \le w \le n - 1$ for every $n \ge 2$.
58. Spec/MultiOrbitBooleanCylinders.lean — Exact multi-orbit sums and universal immunity (multiOrbitBoolTest_abs_advantage_lt_two_fifths: $|\mathrm{adv}| \le \mathrm{extremePointValue}(n) < 3/8 < 2/5$) across all $n + 1$ Hamming-weight orbits simultaneously.

Building

bash lake exe cache get lake build 

Citation

bibtex @software{carvajal_amaya_2026_mcsp_lean4, author       = {Carvajal Amaya, Edinson Yesid}, title        = {{Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Boolean Symmetric Hardness Magnification for MCSP in Lean 4}}, year         = {2026}, publisher    = {Zenodo}, version      = {v10.0.0}, doi          = {10.5281/zenodo.25341643}, url          = {https://doi.org} }
