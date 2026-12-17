# Disproof of Katz's Challenge 2.2, Variant (2) for Smooth Plane Curves

[![Verify Lean 4](https://github.com/sntntHb/katz-challenge-2-2-plane-curves-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/katz-challenge-2-2-plane-curves-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311563.svg)](https://doi.org/10.5281/zenodo.25311563)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![Unsolved Science PR](https://img.shields.io/badge/unsolved--science-PR%20%234974-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4974)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository contains a complete, first-principles disproof and standalone Lean 4 formalization resolving **Variant (2) of Challenge 2.2** from:

> Nicholas M. Katz, *Some Open Questions about Curves and Abelian Varieties over Finite Fields*, *Vietnam Journal of Mathematics* **51** (2023), 715–720, DOI `10.1007/s10013-023-00612-8` (preprint `k-curves_15.pdf`).

## Problem Resolved

In Section 2 (p. 3) of Katz (2023), after posing Challenge 2.2 for $`\mathcal{M}_g(\mathbb{F}_q)`$, Katz formulates the natural variant for smooth plane curves:

> **Challenge 2.2, Variant (2).** Let $`\mathrm{Plane}_d(\mathbb{F}_q)`$ denote the set of $`\mathbb{F}_q`$-isomorphism classes of smooth projective plane curves of degree $d$ over $`\mathbb{F}_q`$ (of genus $g = (d-1)(d-2)/2$). For $d \ge 6$, does there exist a constant $`D_{\mathrm{plane}, g}`$ (depending only on $d$, independent of $q$ and $p$) such that the map
> $$\mathrm{Plane}_d(\mathbb{F}_q) \longrightarrow \mathrm{Sp}\mathcal{W}_g(\mathbb{F}_q), \qquad C/\mathbb{F}_q \longmapsto P_{C/\mathbb{F}_q}(T),$$
> is at most $`(\#\mathrm{Gal}(\mathbb{F}_q/\mathbb{F}_p)) \cdot D_{\mathrm{plane}, g}`$ to one?

**Main Result (Disproof):** The answer is **NO**. For every odd prime $p \ge 5$, setting $d = p + 1 \ge 6$ and $g = p(p-1)/2 \ge 10$ (starting at the very first threshold $d = 6, p = 5, g = 10$, and covering infinitely many degrees $d = 6, 8, 12, 14, 18, 20, \dots$), there exists **no** constant $D$ such that every fiber of $`\mathrm{Plane}_{p+1}(\mathbb{F}_{p^r}) \to \mathrm{Sp}\mathcal{W}_g(\mathbb{F}_{p^r})`$ has cardinality at most $r \cdot D$ for all $r \ge 1$.

In fact, the explicit 1-parameter family of smooth plane curves
$$C_a : Y^p Z + Y Z^p - X^{p+1} - a X^2 Z^{p-1} = 0, \qquad a \in \mathbb{F}_{p^r}^\times,$$
produces at least $(p^r - 1)/(p + 1)$ pairwise non-isomorphic smooth plane curves of degree $p + 1$ over $`\mathbb{F}_{p^r}`$, while mapping to at most $5^g$ distinct Weil polynomials in $`\mathrm{Sp}\mathcal{W}_g(\mathbb{F}_{p^r})`$ (independent of $r$). By the pigeonhole principle, the maximum fiber size grows exponentially as $`\Omega_p(p^r)`$, whereas $`\#\mathrm{Gal}(\mathbb{F}_{p^r}/\mathbb{F}_p) \cdot D = r \cdot D`$ grows only linearly in $r$.

Note: Challenge 2.2 itself (for general curves $`\mathcal{M}_g(\mathbb{F}_q)`$) is strictly excluded from this work, and every construction here uses odd prime characteristic $p \ge 5$ (zero characteristic-2 degenerate cases).

## Files

- `KatzPlaneCurvesDisproof.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization of every algebraic, arithmetic, and combinatorial pillar of the disproof.
- `lean-toolchain` — Toolchain specification (`leanprover/lean4:v4.36.0`).
- `verify_all.py` — Portable Python standard-library verification script checking smoothness, projective rigidity, brute-force point counts, quadratic-form zero-count identities, and exponential fiber growth for $p \in \{5, 7, 11\}$.
- `REPORT.md` — Full mathematical proof, formalization audit, axioms verification, and status of the other open questions in Katz (2023).

## Verification

1. **Lean 4 compilation:**
   ```bash
   lean KatzPlaneCurvesDisproof.lean
   ```
   Compiles with exit code 0, zero warnings, and only standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

2. **Python verification:**
   ```bash
   python3 verify_all.py
   ```
   Passes all exhaustive checks.
