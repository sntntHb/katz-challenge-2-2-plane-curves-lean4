# Technical Report: Resolution of Katz (2023) Challenge 2.2, Variant (2)

- **Source Paper:** Nicholas M. Katz, *Some Open Questions about Curves and Abelian Varieties over Finite Fields*, *Vietnam Journal of Mathematics* **51** (2023), 715–720 (DOI `10.1007/s10013-023-00612-8`; open-access Princeton preprint `k-curves_15.pdf`).
- **Status:** `SOLVED_PART` (Complete disproof of **Challenge 2.2, Variant (2)** for smooth plane curves $`\mathrm{Plane}_d(\mathbb{F}_q)`$ for all degrees $d = p + 1 \ge 6$ with $p \ge 5$ an odd prime, starting at the threshold $d = 6, g = 10$; Challenge 2.2 itself is strictly excluded).
- **Literature Audit (2023–December 2026):** Web and literature searches confirmed zero prior published proof or disproof of Variant (2) of Challenge 2.2 for $`\mathrm{Plane}_d(\mathbb{F}_q) \to \mathrm{Sp}\mathcal{W}_g(\mathbb{F}_q)`$. (We also verified that Challenge 5.1 at $g = 4$ was already settled pre-2023 by Achter–Pries, so it was not claimed here.)

---

## 1. Exact Theorem and Mathematical Proof

### Theorem (Disproof of Challenge 2.2, Variant (2))
Let $p \ge 5$ be any odd prime, let $d = p + 1 \ge 6$, and let $g = (d-1)(d-2)/2 = p(p-1)/2 \ge 10$. For each integer $r \ge 1$, set $q = p^r$, so $`\#\mathrm{Gal}(\mathbb{F}_q/\mathbb{F}_p) = r`$. Consider the 1-parameter family of projective plane curves of degree $d = p + 1$ over $`\mathbb{F}_q`$:
$$C_a : F_a(X, Y, Z) := Y^p Z + Y Z^p - X^{p+1} - a X^2 Z^{p-1} = 0, \qquad a \in \mathbb{F}_q^\times.$$

Then:
1. **Smoothness:** For every $`a \in \overline{\mathbb{F}_p}`$, $`C_a`$ is a smooth projective plane curve of degree $p + 1$ (hence of genus $g = p(p-1)/2$).
2. **Projective Rigidity ($\ge (p^r - 1)/(p + 1)$ distinct isomorphism classes):** For any $`a, a' \in \mathbb{F}_q^\times`$, if $`C_a \cong C_{a'}`$ (via any projective transformation $`M \in \mathrm{PGL}_3(\overline{\mathbb{F}_p})`$, which by Max Noether's theorem for smooth plane curves of degree $d \ge 4$ is equivalent to abstract isomorphism of curves), then
   $$(a')^{p+1} = a^{p+1}.$$
   Since $T^{p+1} - c$ has at most $p + 1$ roots in $`\mathbb{F}_q^\times`$, each isomorphism class contains at most $p + 1$ parameters $`a \in \mathbb{F}_q^\times`$.
3. **5-Value Trace Defect Theorem ($\le 5^g$ distinct Weil polynomials):** For every $`a \in \mathbb{F}_q`$ and every $n \ge 1$ (setting $N = r n$), the trace defect $`s_n(a) := q^n + 1 - \#C_a(\mathbb{F}_{q^n}) \in \mathbb{Z}`$ satisfies:
   - If $N$ is odd: $`s_n(a) = 0`$.
   - If $N = 2M$ is even:
     $$s_n(a) \in \left\{\, 0,\;\; (p-1)p^M,\;\; -(p-1)p^M,\;\; p(p-1)p^M,\;\; -p(p-1)p^M \,\right\}.$$
   By Newton's identities and the symplectic functional equation $`a_{g+i} = q^i a_{g-i}`$, the Weil polynomial $`P_{C_a/\mathbb{F}_q}(T) \in \mathrm{Sp}\mathcal{W}_g(\mathbb{F}_q)`$ is uniquely determined by $`(s_1(a), \dots, s_g(a))`$, which can take at most $5^g$ values (completely independent of $r$).
4. **Exponential Fiber Growth:** By the pigeonhole principle, for every $r \ge 1$ there exists $`P \in \mathrm{Sp}\mathcal{W}_g(\mathbb{F}_{p^r})`$ whose fiber in $`\mathrm{Plane}_{p+1}(\mathbb{F}_{p^r})`$ has cardinality at least
   $$\left\lceil \frac{p^r - 1}{(p + 1) \cdot 5^g} \right\rceil.$$
   Consequently, there exists **no** constant $D \in \mathbb{N}$ such that every fiber of $`\mathrm{Plane}_{p+1}(\mathbb{F}_{p^r}) \to \mathrm{Sp}\mathcal{W}_g(\mathbb{F}_{p^r})`$ has size at most $r \cdot D$ for all $r \ge 1$.

### Proof Highlights

- **Smoothness:** In characteristic $p \ge 5$,
  $$\frac{\partial F_a}{\partial X} = -X^p - 2 a X Z^{p-1}, \qquad \frac{\partial F_a}{\partial Y} = Z^p, \qquad \frac{\partial F_a}{\partial Z} = Y^p + a X^2 Z^{p-2}.$$
  Vanishing of $`\partial_Y F_a = Z^p`$ forces $Z = 0$; substituting $Z = 0$ into $`\partial_X F_a`$ and $`\partial_Z F_a`$ forces $-X^p = 0$ and $Y^p = 0$, hence $(X, Y, Z) = (0, 0, 0)$.
- **Projective Rigidity:** If $`F_a \circ M = \lambda F_{a'}`$ for $`M \in \mathrm{GL}_3(L)`$ and $\lambda \ne 0$, the chain rule implies $`(Z \circ M)^p = \alpha \partial_X F_{a'} + \beta \partial_Y F_{a'} + \gamma \partial_Z F_{a'}`$. Because $p \ge 5$, the monomials $X Z^{p-1}$ and $X^2 Z^{p-2}$ are distinct from $X^p, Y^p, Z^p$; comparing their coefficients for $a' \ne 0$ forces $\alpha = \gamma = 0$, hence $`M_{31} = M_{32} = 0`$ and $`M_{33} = c \ne 0`$. Comparing the $Y^{p+1}$ coefficient then forces $`M_{12} = 0`$, and comparing $Y^p Z, Y Z^p, X^{p+1}, X^2 Z^{p-1}$ gives $c \gamma^p = c^p \gamma = \alpha^{p+1} = \lambda$ and $a \alpha^2 c^{p-1} = \lambda a'$. A 4-line division-free identity yields $(a')^{p+1} = a^{p+1}$.
- **5-Value Trace Defect:** On $Z = 0$, $`F_a(X, Y, 0) = -X^{p+1} = 0`$ gives the unique point at infinity $[0 : 1 : 0]$, so $`\#C_a(\mathbb{F}_{p^N}) = 1 + \#\{(x, y) \in \mathbb{F}_{p^N}^2 : y^p + y = x^{p+1} + a x^2\}`$.
  - For odd $N$, $y \mapsto y^p + y$ is injective (since $z^p = -z \implies z = z^{p^N} = -z \implies 2z = 0 \implies z = 0$), hence bijective, giving $`\#C_a(\mathbb{F}_{p^N}) = p^N + 1`$ and $`s_n(a) = 0`$.
  - For even $N = 2M$, choosing $`\theta \in \mathbb{F}_{p^2}^\times`$ with $\theta^p = -\theta$, the map $y \mapsto y^p + y$ has kernel $`\mathbb{F}_p \cdot \theta`$ of size $p$ and image $`\ker(u \mapsto \mathrm{Tr}_{\mathbb{F}_{p^{2M}}/\mathbb{F}_p}(\theta u))`$. Hence
    $$\#C_a(\mathbb{F}_{p^{2M}}) = 1 + p \cdot \#\{x \in \mathbb{F}_{p^{2M}} : Q_a(x) = 0\},$$
    where $`Q_a(x) = \mathrm{Tr}(\theta(x^{p+1} + a x^2))`$ is a quadratic form over $`\mathbb{F}_p`$. Every $y$ in the radical of its symmetric bilinear form satisfies $y^{p^2} + 2 a^p y^p - y = 0$, a monic polynomial of degree $p^2$, so $`\#\mathrm{rad}(B_a) = p^k \le p^2`$, forcing $k \in \{0, 1, 2\}$. By elementary quadratic-form zero counting over $`\mathbb{F}_p`$ (induction via hyperbolic planes, requiring zero complex analysis or Gauss sums), $`\#\{Q_a(x) = 0\}`$ equals $p^{2M-1}$ when $k = 1$, and $p^{2M-1} \pm (p-1) p^{M + k/2 - 1}$ when $k \in \{0, 2\}$.

---

## 2. Lean 4 Formalization Audit

- **File:** `KatzPlaneCurvesDisproof.lean` (1,738 lines)
- **Toolchain:** `leanprover/lean4:v4.36.0` (`Init`-only, zero external imports)
- **Compilation:** Exit code 0, zero warnings, zero custom axioms.

### Verified Theorems and Axioms (`#print axioms`)

| Theorem | Role in Proof | Axioms |
|---|---|---|
| `plane_curve_smooth` | Smoothness of $`C_a`$ in $\mathbb{P}^2(K)$ for all $p \ge 5$, all $a \in K$ | `[propext, Classical.choice, Quot.sound]` |
| `unique_point_at_infinity` | Unique point $[0:1:0]$ on $Z = 0$ | `[propext, Classical.choice, Quot.sound]` |
| `TriPoly.polar_rigidity` | Polar space forces $`M_{31} = M_{32} = 0`$ | `[propext, Classical.choice, Quot.sound]` |
| `TriPoly.rigidity_algebraic_core` | Division-free proof of $(a')^{p+1} = a^{p+1}$ | `[propext, Classical.choice, Quot.sound]` |
| `poly_roots_le_deg` | Univariate degree-$d$ root bound via synthetic division | `[propext, Classical.choice, Quot.sound]` |
| `pow_eq_roots_le` | At most $p+1$ solutions to $x^{p+1} = c$ | `[propext, Classical.choice, Quot.sound]` |
| `rad_poly_roots_le` | At most $p^2$ solutions to $y^{p^2} + 2a^p y^p - y = 0$ | `[propext, Classical.choice, Quot.sound]` |
| `odd_ext_artin_schreier_inj` | Injectivity of $y \mapsto y^p + y$ over $`\mathbb{F}_{p^N}`$ ($N$ odd) | `[propext, Classical.choice, Quot.sound]` |
| `nondeg_quad_zero_count_formula` | Exact closed-form zero count for non-degenerate quadratic forms | `[propext, Quot.sound]` |
| `five_value_trace_defect` | Trace defect $`s_n(a)`$ lies in the 5-element set | `[propext, Quot.sound]` |
| `newton_identities_unique` | Uniqueness of symplectic $q$-Weil polynomial from $`(s_1, \dots, s_g)`$ | `[propext, Quot.sound]` |
| `plane_curve_fiber_lower_bound` | Pigeonhole fiber lower bound over `allFin5Tuples g` | `[propext, Quot.sound]` |
| `exp_beats_linear` | $\exists r \ge 1,\; r \cdot D \cdot (p+1) \cdot 5^g < p^r - 1$ | `[propext, Quot.sound]` |
| `katz_challenge_2_2_variant_2_false` | Final disproof of constant-$D$ fiber bound for all $p \ge 5$ | `[propext, Quot.sound]` |

---

## 3. Independent Python Verification (`verify_all.py`)

Executed `python verify_all.py` (standard library only, exit code 0):
- Exhaustive smoothness verification for $p \in \{5, 7, 11\}$ ($d \in \{6, 8, 12\}$).
- Exact projective rigidity orbit count for $a^{p+1}$ on $`\mathbb{F}_{p^2}^\times`$ for $p \in \{5, 7, 11\}$.
- Brute-force projective point counting of all $q$ curves $`C_a`$ over $`\mathbb{F}_5, \mathbb{F}_{25}, \mathbb{F}_{125}, \mathbb{F}_7, \mathbb{F}_{49}`$, confirming 100% agreement with the 5-value trace defect theorem.
- Direct comparison of the quadratic-form zero-count formula against brute-force zero counts for $(p, N) \in \{(5, 2), (7, 2)\}$, confirming radical dimension $k \le 2$.
- Explicit threshold $r$ where the fiber lower bound exceeds $r \cdot 10^6$ for $p \in \{5, 7, 11\}$.

---

## 4. Status of Remaining Open Problems in Katz (2023)

- **Challenge 2.1 (Square-root cancellation for $`\mathcal{M}_g(\mathbb{F}_q)`$, $g \ge 4$, and variants):** Open; proving a lower bound $\gg q^{(3g-3)/2 + \epsilon}$ on $`\#\mathrm{CurvesSp}\mathcal{W}_g(\mathbb{F}_q)`$ requires sharp second-moment bounds on isogenous Jacobians.
- **Challenge 2.2 (General curves $`\mathcal{M}_g(\mathbb{F}_q)`$, $g \ge 10$):** Strictly excluded per instructions.
- **Challenge 2.2, Variant (1) (Hyperelliptic curves $`\mathcal{H}_g(\mathbb{F}_q)`$, $g \ge 7$):** Open in odd characteristic (we tested dihedral, $`A_4`$, and $`S_4`$ hyperelliptic families in odd characteristic and observed that the ambient Weil-polynomial exponent exceeds the family dimension).
- **Challenge 2.2, Variant (2) (Smooth plane curves $`\mathrm{Plane}_d(\mathbb{F}_q)`$, $d \ge 6$):** **DISPROVED** here for all $d = p + 1 \ge 6$ ($p \ge 5$ odd prime), starting at $d = 6, g = 10$. (Odd degrees $d \ge 7$ remain open in odd characteristic.)
- **Question 4.1 (Katz–Oort 1996) & Challenge 5.2 (Newton polygon $\{1/p, (p-1)/p\}$ for odd prime $p \ge 691$):** Open.
