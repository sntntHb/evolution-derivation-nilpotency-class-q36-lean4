# Sharp Nilpotency-Class Bound for Derivation Algebras of Evolution Algebras (`arXiv:2610.22248`, Question 36, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542695.svg)](https://doi.org/10.5281/zenodo.25542695)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](EvolutionDerivationObstruction.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #5000](https://img.shields.io/badge/Unsolved%20Science-PR%20%235000-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5000)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) resolution of the explicit nilpotent/solvable realization subquestion of **Question 36 (`q:der`, Realisation of derivation algebras)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026; catalog ID `FORM-20857`).

## Open Question Resolved

Verbatim statement of **Question 36 (`q:der`, Realisation of derivation algebras)** in `arXiv:2610.22248`:

> Which finite-dimensional Lie algebras are isomorphic to $\operatorname{Der}(A)$ for an evolution algebra $A$? **Can every nilpotent or solvable Lie algebra be realised?** Which semisimple ones?

**Answer to the explicit yes/no subquestion:** **No**, for **both** nilpotent and solvable Lie algebras.

## Main Results

1. **Theorem 1 (`der_nilpotent_class_le_three`):** Let $K$ be an algebraically closed field of characteristic $0$, and let $A$ be a finite-dimensional evolution $K$-algebra whose derivation Lie algebra $\operatorname{Der}(A)$ is nilpotent. Then $\operatorname{Der}(A)$ has **nilpotency class at most $3$**: for all $`D_1, D_2, D_3, D_4 \in \operatorname{Der}(A)`$,

   $$
   [[[D_1, D_2], D_3], D_4] = 0.
   $$

   (By flat base change $`\operatorname{Der}(A \otimes_K \bar{K}) \cong \operatorname{Der}(A) \otimes_K \bar{K}`$, the same bound $\le 3$ holds over every field of characteristic $0$.)

2. **Corollary (`filiform5_not_realizable`):** Over any algebraically closed field $K$ of characteristic $0$, the $5$-dimensional nilpotent (hence solvable) filiform Lie algebra $`\mathfrak{f}_5`$ of nilpotency class $4$ is **not** isomorphic to $\operatorname{Der}(A)$ for any finite-dimensional evolution $K$-algebra $A$.

3. **Theorem 2 (`classThreeEvoAlg_exact_class_three`):** The bound $\le 3$ is **sharp** over every field $K$ of characteristic $0$: the explicit $8$-dimensional $\mathbb{Q}$-rational evolution algebra `classThreeEvoAlg K` has an $8$-dimensional nilpotent derivation algebra of **exact nilpotency class $3$** (lower central series dimensions $8 > 4 > 2 > 0$).

## Repository Contents

- [`EvolutionDerivationObstruction.lean`](EvolutionDerivationObstruction.lean): Self-contained pure Lean 4 formalization (`v4.36.0`, `Init`-only, 5,412 lines, zero external imports, zero custom axioms — only `[propext, Classical.choice, Quot.sound]`).
- [`lean-toolchain`](lean-toolchain): `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py): Portable Python 3 stdlib-only verification script (exact rational checks for sharpness witnesses & $`\mathfrak{f}_5`$, hygiene audit, live Lean 4 compilation, `#print axioms` check).
- [`REPORT.md`](REPORT.md): Complete mathematical proof summary, novelty audit record, and verification results.
- [`LICENSE`](LICENSE): MIT License.

## Verification

```bash
lean EvolutionDerivationObstruction.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542695](https://doi.org/10.5281/zenodo.25542695)
- **Concept DOI (all versions):** [10.5281/zenodo.25542694](https://doi.org/10.5281/zenodo.25542694)
- **Zenodo Record:** https://zenodo.org/record/25542695
