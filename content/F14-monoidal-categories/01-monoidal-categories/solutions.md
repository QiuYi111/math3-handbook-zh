---
title: 答案与解法
---

## 自测

::: answer chk:mnct-opening
1. 这五个乘积是 $((ab)c)d$、$(a(bc))d$、$(ab)(cd)$、$a((bc)d)$ 和 $a(b(cd))$。一步即可到达 $(a(bc))d$ 和 $(ab)(cd)$。
2. $p_6 = 1 \cdot 14 + 1 \cdot 5 + 2 \cdot 2 + 5 \cdot 1 + 14 \cdot 1 = 42$.
3. 短路中的因子是 $c^2$，长路中的因子是 $c^3$。它们在 $c = 0$ 和 $c = 1$ 时一致。对于 $c = 0$，映射 $c \alpha$ 不是同构，因此只剩下 $\alpha$ 本身。
:::

::: answer chk:mnct-examples
1. $I \times I$ 有两个子集：空关系 $\varnothing$ 和恒等关系 $\{(\ast, \ast)\}$。只有当两个关系都是恒等关系时，复合才是恒等关系；否则它是 $\varnothing$。
2. 次数为 $0$ 的部分是 $V_0 \otimes V_0 \oplus V_1 \otimes V_1$，维数为 $4 + 1 = 5$。次数为 $1$ 的部分是 $V_0 \otimes V_1 \oplus V_1 \otimes V_0$，维数为 $2 + 2 = 4$。
3. 同态 $g \mapsto \chi(g) \psi(g)$ 是同态，因为 $g(v \otimes w) = \chi(g) v \otimes \psi(g) w$。
:::

::: answer chk:mnct-unit
1. 当我们在两边右侧约去 $\alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B)$ 时。
2. 唯一的地图是 $\ast \mapsto 0$。
3. 三角形的两边都把 $(v \otimes c) \otimes w$ 映到 $2c \, v \otimes w$。条件 $\lambda'(u(c) \otimes v) = cv$ 说明 $2 u(c) = c$，因此 $u(c) = c/2$。
:::

::: answer chk:mnct-scalars
1. 对于右单位律 $s \star 1_I = s$。$\rho$ 的自然性给出带有 $\rho_I$ 的这条定律，而乘积 $\star$ 是用 $\lambda_I$ 定义的。
2. 设 $a \cdot b = ab$，并且当 $a = b$ 时设 $a \star b = 1$，否则设 $0$。两者都以 $1$ 为单位元。我们有 $(0 \star 0) \cdot (0 \star 1) = 1 \cdot 0 = 0$，但没有 $(0 \cdot 0) \star (0 \cdot 1) = 0 \star 0 = 1$。
3. 矩阵环的中心是标量矩阵的集合，因此由 @prop:mnct-center 可得 $\operatorname{End}(I) \cong K$。
:::

::: answer chk:mnct-functors
1. 它不强，因为对 $m, n \ge 1$ 有 $4mn \neq 2mn$。它以 $\varphi((v, v') \otimes (w, w')) = (v \otimes w, v' \otimes w')$ 和 $\varphi_0(c) = (c, c)$ 为松弛结构。在两个分量中，@eq:mnct-lax-assoc 和 @eq:mnct-lax-unit 是恒等函子的方程。
2. 一个态射 $K \to V$ 保持次数，而 $K$ 的次数为 $1$。所以一个点是 $V_1$ 中的向量，其中 $1$ 是 $G$ 的单位元。
3. 由 $u = \sum_x u_x e_x$ 中的元素 $K^{(X)}$ 和 $v = \sum_y v_y e_y$ 中的元素 $K^{(Y)}$ 组成的一对元素，映到 $u \otimes v$，然后映到 $\sum_{x, y} u_x v_y \, e_{(x, y)}$。
:::

::: answer chk:mnct-equivalence
1. 不对。自由向量空间函子是强的，而它的右伴随——到集合的遗忘函子——只是松弛的。映射 $U(V) \times U(W) \to U(V \otimes W)$ 对 $V = W = K$ 不是双射，因为 $(0, 0)$ 和 $(0, 1)$ 有相同的像。
2. 由 @thm:adj-adjoint-equivalence，我们可以选取 $\eta$ 和 $\varepsilon$，使得 $G$ 是伴随伪逆。由 @thm:mnct-equivalence，它具有强单子结构，并且作为伪逆，它是范畴等价。
3. 这里 $(f \boxtimes 1)(2i + k) = 2 f(i) + k$，所以 $0, 1, 2, 3$ 映到 $2, 3, 0, 1$。
:::

::: answer chk:mnct-cocycle
1. 该方程是 $\omega(1, 1, 1) \, \omega(0, 0, 1) \, \omega(0, 1, 1) = \omega(0, 1, 0) \, \omega(1, 1, 1)$，即 $(-1) \cdot 1 \cdot 1 = 1 \cdot (-1)$。
2. 于是 $-1 = 1$，所以 $\omega$ 是常数 $1$。这对 $\beta = 1$ 是 $\partial \beta$。
3. 该方程说的是 $(-1)^3 = (-1)^2$。所以只有当 $K$ 的特征为 $2$ 时，它才是上循环。这是 $-\alpha$ 的映射，见 @sec:mnct-opening。
:::

## 练习题

::: solution exr:mnct-pentagon-sets
短路是 $(((x, y), z), t) \mapsto ((x, y), (z, t)) \mapsto (x, (y, (z, t)))$。长路是 $(((x, y), z), t) \mapsto ((x, (y, z)), t) \mapsto (x, ((y, z), t)) \mapsto (x, (y, (z, t)))$。对于三角形，$\alpha$ 然后 $1 \times \lambda$ 得到 $((x, \ast), y) \mapsto (x, (\ast, y)) \mapsto (x, y)$，而 $\rho \times 1$ 直接得到 $(x, y)$。
:::

::: solution exr:mnct-rho-unit
$\rho$ 对态射 $\rho_A \colon A \otimes I \to A$ 的自然性表明 $\rho_A \circ \rho_{A \otimes I} = \rho_A \circ (\rho_A \otimes 1_I)$。由于 $\rho_A$ 是同构，我们可以约去它。第二个方程与 $\lambda_A$ 相同。我们只需知道 $\rho$ 和 $\lambda$ 是自然同构，不需要五边形公理，也不需要三角公理。
:::

::: solution exr:mnct-end-unit
对于集合的积，有一个映射 $\{\ast\} \to \{\ast\}$；对于不交并，有一个映射 $\varnothing \to \varnothing$。对于 $K$-空间，每个线性映射 $K \to K$ 都是乘以 $K$ 中的一个元素。对于分次空间，单位是次数为 $1$ 的 $K$，所有这些映射都保持次数。所以这些数是 $1$、$1$、$q$ 和 $q$。
:::

::: solution exr:mnct-power-set
1. @eq:mnct-lax-assoc 的两边都把 $((S, T), U)$ 映到 $S \times (T \times U)$，因为 $(S \times T) \times U$ 在 $\alpha$ 下的像是这个集合。对于单位，$(\ast, S) \mapsto \{\ast\} \times S$，它在 $\lambda$ 下的像是 $S$。$\rho$ 的方程类似。
2. 在强函子中，$\varphi_0$是从$\{\ast\}$到$P(\{\ast\})$的双射。但这个集合有两个元素$\varnothing$和$\{\ast\}$。
3. 如果$S$和$T$均非空，那么$S \times T$的投影是$S$和$T$，因此结果是$(S, T)$。如果其中一个是空集，则为$S \times T = \varnothing$，结果是$(\varnothing, \varnothing)$。
:::

::: solution exr:mnct-topological-group
1. 设 $H$ 是从 $f$ 到 $f'$ 的回路同伦，$H'$ 是从 $g$ 到 $g'$ 的回路同伦。$G$ 的乘积是连续的，且满足 $ee = e$。因此 $(t, s) \mapsto H(t, s) H'(t, s)$ 是从 $t \mapsto f(t) g(t)$ 到 $t \mapsto f'(t) g'(t)$ 的回路同伦。常值回路 $c_e$ 满足 $f(t) e = f(t) = e f(t)$，所以 $[c_e]$ 是 $\star$ 的单位元。对于回路的乘法，它是群 $\pi_1(G, e)$ 的单位元。
2. 依次进行回路 $t \mapsto f(t) g(t)$ 和 $t \mapsto f'(t) g'(t)$，得到的回路是
$$ t \mapsto \begin{cases} f(2t) \, g(2t) & \text{if } t \le 1/2 , \\ f'(2t - 1) \, g'(2t - 1) & \text{if } t \ge 1/2 . \end{cases} $$
这同时也是$f * f'$与$g * g'$的逐点乘积。因此@eq:mnct-two-products成立，且该定理说明两个乘积相等且可交换。
3. 仅需乘积连续，且$e$是双边单位元。结合律和逆元不需要。
:::

::: solution exr:mnct-invariants
一个态射 $f \colon V \to W$ 将 $V^G$ 映到 $W^G$，因为 $g f(v) = f(gv) = f(v)$。因此我们有一个函子。对于 $v \in V^G$ 和 $w \in W^G$，我们有 $g(v \otimes w) = v \otimes w$，所以包含映射 $V^G \otimes W^G \to V \otimes W$ 的像在 $(V \otimes W)^G$ 中。这就是 $\varphi_{V, W}$。它是单射，因为 $V^G$ 的一个基和 $W^G$ 的一个基可分别延拓为 $V$ 和 $W$ 的基。映射 $\varphi_0 \colon K \to K^G = K$ 是恒等映射。所有映射都是向量空间映射的限制，因此 @eq:mnct-lax-assoc 和 @eq:mnct-lax-unit 成立。

当维数为 $1$ 时，空间 $V^G$ 在 $\chi = 1$ 时是 $V$，否则是 $0$。所以 $V^G \otimes W^G$ 的维数恰好为 $1$ 当且仅当 $\chi = \psi = 1$，而 $(V \otimes W)^G$ 的维数恰好为 $1$ 当且仅当 $\chi \psi = 1$。除 $\chi \psi = 1$ 且 $\chi \neq 1$ 的情形外，映射 $\varphi_{V, W}$ 都是同构。
:::

::: solution exr:mnct-graded-characters
设 $\theta$ 是恒等函子的自然变换。在 $K_a$ 上，它是一个标量 $\chi(a) \in K$。对向量 $v \in V_a$，取态射 $K_a \to V$，$1 \mapsto v$。由自然性，$\theta_V(v) = \chi(a) v$。反之，对每个映射 $\chi \colon G \to K$，此公式定义一个自然变换。@eq:mnct-transformation 的第一个方程说 $\theta_{V \otimes W} = \theta_V \otimes \theta_W$。在 $K_a \otimes K_b$ 上，这就是 $\chi(ab) = \chi(a) \chi(b)$，而这足以推出对所有 $V$ 和 $W$ 成立。第二个方程说 $\chi(1) = 1$。所以 $\chi(a) \chi(a^{-1}) = 1$，并且 $\chi$ 是到 $K^\times$ 的同态。

对于 $\mathbb{Z}/2$，我们需要 $\chi(1)^2 = 1$，所以 $\chi(1) = \pm 1$。这些是两个变换；若 $K$ 的特征为 $2$，则只有一个。
:::

::: solution exr:mnct-one-object
1. 如果存在单子结构，则单位对象是 $\ast$，并且由 @cor:mnct-scalars，$\operatorname{End}(\ast) = M$ 是可交换的。反之，设 $M$ 可交换，并设 $m \otimes n = mn$。交换律说 $(m' m)(n' n) = (m' n')(m n)$，它是成立的。取 $\alpha = \lambda = \rho = 1$ 时，所有公理都成立。
2. 设 $a$ 是元素 $\alpha$。于是 $1 \otimes a = a = a \otimes 1$，所以五边形公理说 $a^3 = a^2$。由于 $a$ 可逆，$a = 1$。三角形公理说 $\lambda = \rho$。对于可逆元素 $u$，映射 $\lambda = \rho = u$ 是自然的，因为 $M$ 可交换，且三角形成立。
:::

::: solution exr:mnct-equivalence-compose
设$F$和$F'$是单子等价，准逆分别为$G$和$G'$。由@prop:mnct-compose知，$F' \circ F$是强单子的。它是以$G \circ G'$为准逆的等价，因为$G G' F' F \cong G F \cong 1$和$F' F G G' \cong F' G' \cong 1$。恒等函子是单子等价，所以该关系是自反的。由@thm:mnct-equivalence可知它是对称的，由第一部分可知它是传递的。
:::

::: solution exr:mnct-identity-endomorphisms
1. 由@prop:mnct-center可知，它们是中心里的元素。对$\mathbb{Z}$来说，这是$\mathbb{Z}$；对$M_n(K)$来说，这是标量矩阵的集合，是$K$的一个副本。$K[S_3]$的元素$\sum_g x_g g$是中心元素，当且仅当$x_g$在共轭类上为常数。群$S_3$有$3$个共轭类，所以中心的维数是$3$。
2. 设$\theta$是自然的。$\mathbb{Z}/n$的自同态是乘以某个$c_n \in \mathbb{Z}/n$。对商映射$\mathbb{Z}/n \to \mathbb{Z}/m$的自然性给出$c_n$和$c_m$上的条件。若$x \in A$的阶是$n$，则同态$\mathbb{Z}/n \to A$、$1 \mapsto x$给出$\theta_A(x) = c_n x$。所以$\theta$由这个族确定。反之，给定一个族，对任意满足$nx = 0$的$n$，令$\theta_A(x) = c_n x$。由该条件可知，它不依赖于$n$。对$x, y \in A$和$n = \lvert A \rvert$，得到$\theta_A(x + y) = \theta_A(x) + \theta_A(y)$，并且$\theta$与同态可交换。

对$n = 2^k m$，当$m$为奇数时，设$c_n$是满足$c_n \equiv 0 \pmod{2^k}$和$c_n \equiv 1 \pmod m$的类。这些类满足该条件。若整数$c$给出这个族，它就会被$2$的所有幂整除，所以$c = 0$。但$c \equiv 1 \pmod 3$。这个变换是有限阿贝尔群到其奇数阶部分的投影。
:::

::: solution exr:mnct-normalize
1. 我们将@eq:mnct-coboundary代入@eq:mnct-cocycle左边的$\partial \beta(b, c, d) \, \partial \beta(a, bc, d) \, \partial \beta(a, b, c)$中。因子$\beta(bc, d)$、$\beta(b, c)$和$\beta(a, bc)$相消，结果是
$$ \frac{\beta(c, d) \, \beta(b, cd) \, \beta(a, bcd)}{\beta(abc, d) \, \beta(ab, c) \, \beta(a, b)} . $$
在右边的$\partial \beta(a, b, cd) \, \partial \beta(ab, c, d)$中，因子$\beta(ab, cd)$被约去，结果相同。
2. 对于$a = b = c = d = 1$，方程@eq:mnct-cocycle表示$\omega(1, 1, 1)^3 = \omega(1, 1, 1)^2$。
3. 我们有$\partial \beta(a, 1, b) = \beta(1, b)/\beta(a, 1)$。设$\beta(a, 1) = \omega(a, 1, 1)$和$\beta(1, b) = \omega(1, 1, b)^{-1}$，并且当$a \neq 1$和$b \neq 1$时$\beta(a, b) = 1$。对$a = b = 1$，由第2部分可知两条规则一致。关于$(a, 1, 1, b)$的方程给出$\omega(a, 1, b) = \omega(a, 1, 1) \, \omega(1, 1, b)$。所以$\omega(a, 1, b) \, \partial \beta(a, 1, b) = 1$。由第1部分，$\omega \cdot \partial \beta$是上循环，并且是正规化的。
:::

::: solution exr:mnct-z3
1. 由于$\zeta^n = 1$，我们可以将$a$替换为同一模$n$类中的任意数。因此，@eq:mnct-cocycle左边除以右边的结果是$\zeta^x$与
$$ x = b \kappa(c, d) + a \kappa([b + c], d) + a \kappa(b, c) - a \kappa(b, [c + d]) - (a + b) \kappa(c, d) . $$
含$b$的项相互抵消。剩下的部分是$a$乘以
$$ \kappa([b + c], d) + \kappa(b, c) - \kappa(b, [c + d]) - \kappa(c, d) . $$
这是$0$，因为$\kappa([b + c], d) + \kappa(b, c)$和$\kappa(b, [c + d]) + \kappa(c, d)$都等于$(b + c + d - [b + c + d])/n$。该上循环是正规化的，因为$\kappa(0, c) = 0$。
2. 由@eq:mnct-coboundary，
$$ N(\partial \beta) = \prod_{j} \frac{\beta(j, 1) \, \beta(1, j + 1)}{\beta(1 + j, 1) \, \beta(1, j)} = 1 , $$
因为当$j$取遍所有值时，$j + 1$取遍$\mathbb{Z}/n$。在$N(\omega_\zeta)$中，只有含$j = n - 1$的因子可能不同于$1$，它是$\zeta^{\kappa(n - 1, 1)} = \zeta$。
3. 由@prop:mnct-coboundary可知，函子存在当且仅当$\omega_\xi/\omega_\zeta$是上边界。这个商是$\omega_{\xi/\zeta}$。若它是上边界，则由第2部分得$1 = N(\omega_{\xi/\zeta}) = \xi/\zeta$。
:::

::: solution exr:mnct-cyclic-classes
关于$(a, b, j, 1)$的方程@eq:mnct-cocycle是$\omega(b, j, 1) \, \omega(a, b + j, 1) \, \omega(a, b, j) = \omega(a, b, j + 1) \, \omega(a + b, j, 1)$。我们对所有$j \in \mathbb{Z}/n$取乘积。$\omega(a, b, j)$的乘积与$\omega(a, b, j + 1)$的乘积相消，得到$F(b) F(a) = F(a + b)$。所以$F$是同态，且$N(\omega) = F(1)$满足$N(\omega)^n = 1$。映射$N$是乘法的，并且由@exr:mnct-z3可知它在边界上取$1$。所以它在类上有定义。由同一道习题可知，它的取值覆盖所有$n$次单位根。

还需证明：若$N(\omega) = 1$，则$\omega$是上边界。由@exr:mnct-normalize可知，可以取$\omega$为正规化的。上边界不改变$N$。因为$F(1) = 1$，对所有$a$都有$F(a) = 1$。对$0 \le b < n$，令$\beta(a, b) = \prod_{j = 0}^{b - 1} \omega(a, j, 1)$。则对所有$b \in \mathbb{Z}/n$都有$\beta(a, b + 1) = \omega(a, b, 1) \, \beta(a, b)$；对$b = n - 1$，这用到了$F(a) = 1$。还有$\beta(a, 1) = \omega(a, 0, 1) = 1$。所以$\partial \beta(a, b, 1) = \beta(a, b + 1)/\beta(a, b) = \omega(a, b, 1)$。上循环$\omega' = \omega/\partial \beta$对所有$a$和$b$都满足$\omega'(a, b, 1) = 1$。关于$(a, b, c, 1)$的方程现在表示$\omega'(a, b, c) = \omega'(a, b, c + 1)$。所以$\omega'(a, b, c) = \omega'(a, b, 1) = 1$，并且$\omega = \partial \beta$。
:::

::: solution exr:mnct-compute-z4
1. `Pentagon(Cyclic(4), Carry(4, k), 4)`对每个$k$都返回 true，并且`Invariant(4, Carry(4, k), 4)`是$k$。由@exr:mnct-z3可知，这四个上循环分属四个不同的类。
2. 恰好有$11$个方程不成立。@eq:mnct-cocycle的每个因子都等于$\omega(1, 1, 1)$，而这样的$4$元组有$20$个。对$(0, 1, 1, 1)$、$(1, 0, 1, 1)$、$(1, 1, 0, 1)$和$(1, 1, 1, 0)$，改变的值在两边都有，因而相消。这排除$8$种情况。对$(1, 1, 1, 1)$，它在左边出现两次，左边变化为$i^2 = -1$。其余$10$个四元组中，它出现一次。
:::

::: solution exr:mnct-lean-units
证明沿用@thm:mnct-kelly证明的最后一部分。步骤`h1`是$\lambda_{I \otimes I} = 1_I \otimes \lambda_I$，`h2`是$\lambda_I \otimes 1_I = \rho_I \otimes 1_I$。引理`leftUnitor_tensor_hom`是@eq:mnct-kelly-left，而`whiskerRight_iff`是消去单位元。

```lean
import Mathlib.CategoryTheory.Monoidal.Category
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] :
    (λ_ (𝟙_ C)).hom = (ρ_ (𝟙_ C)).hom := by
  have h1 : (λ_ (𝟙_ C ⊗ 𝟙_ C)).hom = 𝟙_ C ◁ (λ_ (𝟙_ C)).hom :=
    ((cancel_mono _).1 (leftUnitor_naturality (λ_ (𝟙_ C)).hom)).symm
  have h2 : (λ_ (𝟙_ C)).hom ▷ 𝟙_ C = (ρ_ (𝟙_ C)).hom ▷ 𝟙_ C := by
    rw [← MonoidalCategory.triangle, ← h1, leftUnitor_tensor_hom, Iso.hom_inv_id_assoc]
  exact (whiskerRight_iff _ _).1 h2
```
:::
