# Formal Verification of Multiparty Lower Bounds, Approximate Degree, and Hardness Magnification for MCSP (Lean 4)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25174479.svg)](https://doi.org/10.5281/zenodo.25174479)

**Author:** Edinson Yesid Carvajal Amaya  
**Formal Verification Assistant:** Aristotle (Harmonic)  
**Toolchain:** Lean `v4.37.0-rc2` | `Mathlib` revision `0c200c9b54fe785fbaeea52be8f47c60245788bc`  
**Verification Status:** 100% Machine-Checked (`0` `sorry` placeholders; standard axioms only: `propext`, `Classical.choice`, `Quot.sound`).

---

## 1. Overview & Scientific Scope

This repository contains a standalone, machine-verified formalization in **Lean 4** implementing a conditional proof architecture toward **P ≠ NP** via the **Minimum Circuit Size Problem ($	ext{MCSP}_s$)** and **Hardness Magnification**.

Every algebraic, combinatorial, communication-theoretic, and circuit-simulation reduction is formally proved and type-checked. The final magnification theorem (`magnification_step_oracle` in `Spec/Magnification.lean`) is conditional on a single quantitative hypothesis: an upper bound on the multiparty Gowers box norm of the sign indicator of $	ext{MCSP}_s$.

---

## 2. Build & Verification Instructions

To verify all modules locally from scratch:

```bash
# Ensure elan / Lean v4.37.0-rc2 is installed
lake exe cache get
lake build Spec
```

A clean build with zero warnings regarding `sorryAx` confirms that all theorems depend exclusively on Lean's three foundational axioms (`propext`, `Classical.choice`, `Quot.sound`).

---

## 3. Detailed Architecture of the Verified Modules

Below is the complete dependency and theorem inventory across all formal modules in the `Spec/` directory:

### Phase I: Boolean Circuits & Meta-Complexity Foundations
1. **`Spec/Circuit.lean`**
   * **Definitions:** `BoolCircuit n` (inductive tree circuits with `.input`, `.const`, `.not`, `.and`, `.or`), `BoolCircuit.size`, `BoolCircuit.eval`, `circuitComplexity f` (`sInf` over valid circuit sizes), `MCSP s f`, and input variable permutation action `permAct σ f`.
   * **Verified Theorems:**
     * `neg_circuit_complexity_le`: $	ext{CC}(
eg f) \le 	ext{CC}(f) + 1$.
     * `permute_size_eq`: Relabeling inputs by $\sigma \in S_n$ preserves circuit size.
     * `mcsp_perm_invariant`: $	ext{MCSP}_s(	ext{permAct}\,\sigma\,f) \leftrightarrow 	ext{MCSP}_s(f)$.

### Phase II: Algebraic Normal Form (ANF) & Involution Orbit Parity
2. **`Spec/ANF.lean`**
   * **Definitions:** `anfCoeff f S` ($\sum_{T \subseteq S} f(1_T) \pmod 2$) and `anfDegree f` over $\mathbb{Z}_2$.
   * **Verified Theorems:** `anf_expansion` (exact multilinear expansion), `anf_unique` (uniqueness of coefficients), and `anfDegree_permAct` (invariance of ANF degree under permutations).
3. **`Spec/Orbits.lean`**
   * **Refutation & Correction:** Formally refutes the naive $S_n$ orbit-parity claim (`not_orbitParityClaim`, counterexample at $n=3$ with orbit size 3) and the fixed-point claim (`not_fixedPointClaim`, counterexample via $n$-ary AND).
   * **Verified Theorems:**
     * `isFixed_iff_symmetric`: $S_n$-invariance characterizes symmetric functions depending only on Hamming weight (`hammingWeight`).
     * `orbit_card_dvd_factorial`: Every $S_n$-orbit size divides $n!$.
     * `orbitUnder_involution_ncard` & `even_card_not_fixed_involution`: For any involution $	au$ ($	au \circ 	au = 	ext{id}$), non-fixed points pair into orbits of size exactly 2, preserving total parity.
4. **`Spec/AffineFixed.lean`**
   * **Verified Theorems:** `anfDegree_le_one_isFixed_iff` — proves that a function has ANF degree $\le 1$ and is $S_n$-invariant if and only if it is constant `false`, constant `true`, full parity $x_1 \oplus \dots \oplus x_n$, or negated parity.
5. **`Spec/TruthTable.lean`**
   * **Definitions:** Bijective encoding between Boolean functions `(Fin n → Bool) → Bool` and $2^n$-bit truth-table vectors `Fin (2^n) → Bool` (`toTruthTable`, `ofTruthTable`), lifting predicates `P` to higher-order Boolean functions `predFn P`.
6. **`Spec/TopCoeff.lean`**
   * **Verified Theorems:** `top_coeff_criterion` — proves `anfCoeff (predFn P) Finset.univ = 1` over $\mathbb{Z}_2$ if and only if $|\{f \mid P\,f\}|$ is odd, implying maximal ANF degree $2^n$.
7. **`Spec/MCSPDegree.lean`**
   * **Verified Theorems:** `even_card_not_fixed_involution_mcsp` and `anfDegree_MCSP_eq_of_odd_swap_fixed` — proves that whenever the number of swap-invariant functions with $	ext{CC}(f) \le s$ is odd, `anfDegree (predFn (MCSP s)) = 2^n`.
8. **`Spec/MCSPDegreeExample.lean`**
   * **Verified Theorems:** Constructive witness for $n=3, s=0$ proving that every Boolean function is computable by a circuit, characterizing $	ext{CC}(f) = 0$ (constants and single variables), and certifying `anfDegree (predFn (MCSP 0)) = 8`.

### Phase III: Real Approximate Degree & Minsky–Papert Symmetrization
9. **`Spec/ApproxDegree.lean`**
   * **Definitions:** `mlEval` (multilinear real polynomial evaluation) and `approxDegree ε P` (minimum degree of a real multilinear polynomial approximating $1_P$ within $arepsilon$ in $L_\infty$).
   * **Verified Theorems:** Existence of an attaining polynomial for $arepsilon \ge 0$, minimality, upper bound `approxDegree ε P ≤ 2^n`, and triviality `approxDegree ε P = 0` for $arepsilon \ge 1/2$.
10. **`Spec/Symmetrization.lean`**
    * **Verified Theorems:** `minsky_papert_symmetrization` — proves that for any multilinear real polynomial $p$ of degree $\le d$, there exists a univariate polynomial $q \in \mathbb{R}[X]$ with `natDegree q ≤ d` whose evaluation at every integer weight $w \in \{0, \dots, m\}$ equals `sliceAverage c w` (constructed via normalized descending Pochhammer polynomials).

### Phase IV: Multiparty Gowers Box Norms, Discrepancy & NOF Lower Bounds
11. **`Spec/Gowers.lean`**
    * **Definitions:** `cubeVertex`, `gowersNormPow k f` ($2^k$-th power of the multiparty Gowers box norm over $k$-tuples of $B$-bit blocks), and `gowersNorm k f` (real $2^k$-th root).
    * **Verified Theorems:** Closed forms for $k=1, 2$ (`gowersNormPow_one_eq`, `gowersNormPow_two_eq`), general non-negativity `gowersNormPow_nonneg` for all $k \ge 1$, and Cauchy–Schwarz inequality `blockMean_pow_four_le_gowersNormPow_two`.
12. **`Spec/NOF.lean`**
    * **Definitions:** `IndepOfBlock i` (blindness to forehead block $i$) and `IsCylinder k B C` (product of $[0,1]$-valued functions independent of block $i$).
    * **Verified Theorems:** Base-case Babai–Nisan–Szegedy (BNS) correlation bounds `bns_pow_one`, `bns_pow_two`, `bns_one`, and `bns_two`.
13. **`Spec/NOFProtocol.lean`**
    * **Definitions:** `NOFProtocol k B` (deterministic binary broadcast trees where player $i$'s message is `IndepOfBlock i`), `run`, `cost` (tree depth), and `signFn F` ($\pm 1$ indicator).
    * **Verified Theorems:** General tree-induction correlation lemma `protocol_corr_le` and standard communication lower bounds `nof_lower_bound_std_one`, `nof_lower_bound_std_two` ($1 \le 2^c \cdot \| 	ext{signFn } F \|_{\square^k}$).
14. **`Spec/NOFGeneral.lean` & `Spec/Discrepancy.lean`**
    * **Verified Theorems:**
      * `bns_pow_k` and `bns_k`: Full inductive proof of the BNS box-norm correlation inequality for arbitrary $k \ge 1$.
      * `nof_lower_bound_std_k`: General NOF communication lower bound for arbitrary $k \ge 1$.
      * `multipartyDiscrepancy k B f` (`sSup` over cylinders), `discrepancy_le_gowersNorm`, `nof_lower_bound_discrepancy`, and expectation-preserving block partitioning equivalence `blockEquiv k B : (Fin (k * B) → Bool) ≃ (Fin k → (Fin B → Bool))`.

### Phase V: Circuit Simulation, Block-Miss Bound & Conditional Magnification
15. **`Spec/FreeSimulation.lean`**
    * **Definitions:** `blockEval`, `BoolCircuit.UsesInput`, and `touchesAllBlocks k B c`.
    * **Verified Theorems:** `eval_indep_of_not_touchesAllBlocks` (0-bit local simulation when missing a block) and `nof_protocol_of_combination` (simulating arbitrary $w$-ary combinations—including `AND` and threshold gates—of incomplete subcircuits via a deterministic NOF protocol of cost $\le w$).
16. **`Spec/BlockMiss.lean`**
    * **Refutation & Correction:** Formally refutes the off-by-one `size < k` claim (`not_sizeLtBlockMissClaim`, `not_combinationWidthGowersClaim`) and proves the sharp bound `not_touchesAllBlocks_of_size_succ_lt` (`c.size + 1 < k → ¬ touchesAllBlocks k B c`).
    * **Verified Theorems:** `combination_width_lower_bound` — proves $1 \le 2^w \cdot 	ext{multipartyDiscrepancy}_k \le 2^w \cdot \| \cdot \|_{\square^k}$ for any arbitrary combination of $w$ subcircuits with `size + 1 < k`.
17. **`Spec/Magnification.lean`**
    * **Definitions:** `InSizeClass S L` and oracle-tree substitution `BoolCircuit.subst cs C`.
    * **Verified Theorems:**
      * `comb_of_oracle_circuit`: Reduces $w$-query oracle circuits to $w$-ary subcircuit combinations.
      * `magnification_step` & `magnification_step_oracle`: Proves unconditionally that if $2^n = k \cdot B$, $q + 1 < k$, and $2^w \cdot 	ext{gowersNorm } k (	ext{signFn}(	ext{blockedFn } k\,B\,(	ext{castFn } hkB (	ext{predFn}(	ext{MCSP } (s\,n)))))) < 1$, then no oracle circuit with $w$ oracle subcircuits of size $\le q$ can compute $	ext{predFn}(	ext{MCSP } (s\,n))$.

---

## 4. Open Mathematical Frontier

To discharge the conditional hypothesis in `Spec/Magnification.lean` and obtain an unconditional proof of $	ext{NP} 
ot\subseteq 	ext{P/poly}$ (and $	ext{P} 
eq 	ext{NP}$), future work must establish:

> **Open Quantitative Conjecture:** There exists $arepsilon > 0$ such that for sufficiently large $n$ and $2^n = k \cdot B$ with $k = \Theta(n)$ and $s = 2^{arepsilon n}$,
> $$	ext{gowersNorm } k ig(	ext{signFn}(	ext{blockedFn } k\, B\, (	ext{predFn}(	ext{MCSP } s)))ig) < 2^{-w}$$
> for $w = \Omega(n^2)$.
