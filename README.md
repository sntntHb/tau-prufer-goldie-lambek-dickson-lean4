# Characterization of $\tau$-Prüfer Rings for the Goldie, Lambek, and Dickson Torsion Theories (Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543364.svg)](https://doi.org/10.5281/zenodo.25543364)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](TauPruferTorsionTheories.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science PR #4990](https://img.shields.io/badge/unsolved--science-PR%20%234990-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4990)

Resolution and standalone pure Lean 4 (`v4.36.0`, `Init`-only) formalization of **Problem 11.2 (first part)** from:

> R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, *Scholars Journal of Physics, Mathematics and Statistics* **13**(10) (2026), 331–349, DOI: `https://doi.org/10.36347/sjpms.2026.v13i10.002` (catalog ID `FORM-20821`).

## Open Problem Statement

> **Problem 11.2 (first part).** Call $R$ $\tau$-Prüfer if every $\tau$-torsion-free module is flat. Characterise the $\tau$-Prüfer rings for the Goldie, Lambek and Dickson torsion theories.

Note: The second part of Problem 11.2 on commutative finite-type $\tau$-Prüfer rings is strictly disjoint and covered separately.

## Main Results

Let $R$ be an arbitrary associative unital ring (not assumed commutative, Noetherian, or nonsingular). Let $`E({}_R M)`$ denote an injective hull of a left $R$-module $M$, let $`Z_2({}_R R)`$ denote the Goldie (second singular) radical of $R$, and let $`\tau_D({}_R R) = \bigcap \{K \le_L R : \operatorname{Soc}(R/K) = 0\}`$ denote the Dickson radical of $R$.

1. **Lambek Torsion Theory ($`\tau_L`$) — `lambek_prufer_iff`:**
   $R$ is $`\tau_L`$-Prüfer if and only if $\operatorname{w.gl.dim}(R) \le 1$, $R$ is right coherent, and $`E({}_R R)`$ is flat.

2. **Goldie Torsion Theory ($`\tau_G`$) — `goldie_prufer_iff`:**
   Let $`\bar{R} = R / Z_2({}_R R)`$. Then $R$ is $`\tau_G`$-Prüfer if and only if:
   - $\bar{R}$ is flat as a left $R$-module,
   - $\operatorname{w.gl.dim}(\bar{R}) \le 1$,
   - $\bar{R}$ is right coherent, and
   - $`E({}_{\bar{R}} \bar{R})`$ is flat as a left $\bar{R}$-module.

   Consequently, $`\tau_L`$-Prüfer $\implies$ $`\tau_G`$-Prüfer for every ring (`lambek_implies_goldie`), and the two classes coincide for left nonsingular rings (`nonsingular_goldie_iff_lambek`).

3. **Dickson Torsion Theory ($`\tau_D`$) — `dickson_prufer_iff_injective` & `dickson_prufer_iff`:**
   Let $`\bar{R} = R / \tau_D({}_R R)`$. Then $R$ is $`\tau_D`$-Prüfer if and only if:
   - $\bar{R}$ is flat as a left $R$-module,
   - $\operatorname{w.gl.dim}(\bar{R}) \le 1$,
   - $\bar{R}$ is right coherent, and
   - $`E({}_{\bar{R}} \bar{R}/K)`$ is flat over $\bar{R}$ for every left ideal $`K \le_L \bar{R}`$ with $\operatorname{Soc}(\bar{R}/K) = 0$
   (equivalently: $\bar{R}$ is flat over $R$, $\operatorname{w.gl.dim}(\bar{R}) \le 1$, and every socle-free injective left $\bar{R}$-module is flat).

   When $`\operatorname{Soc}({}_R R) = 0`$, $`\tau_D`$-Prüfer $\implies$ $`\tau_G`$-Prüfer (`zero_socle_dickson_implies_goldie`).

4. **Commutative Integral Domain Criterion for Dickson — `comm_domain_dickson_prufer_iff`:**
   If $R$ is a commutative integral domain that is not a field, then $R$ is $`\tau_D`$-Prüfer if and only if $R$ is a Prüfer domain ($\operatorname{w.gl.dim}(R) \le 1$) and every proper nonzero ideal $I \triangleleft R$ satisfies $\operatorname{Soc}(R/I) \ne 0$.

5. **Concrete Separating Examples (Section 9):**
   - `F2` ($`\mathbb{F}_2`$): $`\tau_L`$-, $`\tau_G`$-, and $`\tau_D`$-Prüfer.
   - `ZMod4` ($\mathbb{Z}/4\mathbb{Z}$): $`\tau_G`$- and $`\tau_D`$-Prüfer, but **not** $`\tau_L`$-Prüfer.
   - `CommSqAlg` (9-dimensional $`\mathbb{F}_2`$-algebra of the commutative square quiver): left nonsingular and $`\tau_D`$-Prüfer, yet **neither** $`\tau_G`$-Prüfer **nor** $`\tau_L`$-Prüfer.
   - `ZTrivZ2` ($\mathbb{Z} \ltimes \mathbb{Z}/2\mathbb{Z}$): quotient $\bar{R} \cong \mathbb{Z}$ is $`\tau_L`$-, $`\tau_G`$-, and $`\tau_D`$-Prüfer, yet $R$ is **none** of the three because $\bar{R}$ is not flat as a left $R$-module.

## Files

- `TauPruferTorsionTheories.lean` — 6,217-line standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization building rings, modules, equational-vs-tensor flatness, Chase's theorem, Zorn's lemma, Baer's criterion, injective hulls via $\mathbb{Q}/\mathbb{Z}$ coinduction, all four main theorems, and all four separating examples.
- `lean-toolchain` — `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable Python standard-library verification and static audit script.
- `REPORT.md` — Full technical report with theorem statements, proof structure, and axiom audit.
- `LICENSE` — MIT License.

## Reproduction

```bash
# Compile standalone Lean 4 file (0 errors, 0 warnings, standard axioms only)
lean TauPruferTorsionTheories.lean

# Run independent Python verification + static audit + live Lean check
python verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543364](https://doi.org/10.5281/zenodo.25543364)
- **Concept DOI (all versions):** [10.5281/zenodo.25543363](https://doi.org/10.5281/zenodo.25543363)
- **Zenodo Record:** https://zenodo.org/record/25543364
