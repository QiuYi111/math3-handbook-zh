---
title: 答案与解法
---

## 自我检测

::: answer chk:dbak-opening
1. $\Lambda = 3\log2 - 2\log3 = \log\frac89 = -0.11778\ldots$商$\frac89$小于$1$，所以它在$1$的左边。
2. 不是。取$\beta_1 = 1$和$\beta_2 = \sqrt2$，配以$\alpha_1 = 2$和$\alpha_2 = 3$。这些对数在$\mathbb{Q}$上线性无关，如@ex:dbak-three-logs所示。如果这个数是代数数$\beta$，那么$-\beta \cdot 1 + \log2 + \sqrt2\log3 = 0$将与@thm:dbak-homogeneous矛盾。
3. 取$\alpha = 2$，其值为$\log2$和$\log2 + 2\pi i$。具有有理系数$r, s$的关系式$r\log2 + s(\log2 + 2\pi i) = 0$的虚部为$2\pi s = 0$，所以$s = 0$，进而$r = 0$。
:::

::: answer chk:dbak-height
1. $-\frac{12}{18} = -\frac23$已化为最简形式，所以$h = \log\max(2, 3) = \log3$除以@eq:dbak-height-rational。
2. 由$x^2 = \frac12$得$2x^2 - 1$。它的根$\pm\frac{\sqrt2}2$在单位圆内，所以$M = 2$且$h = \frac12\log2$。
3. 这一步$\lvert P\rvert_v = 1$。如果某个素数$p$整除所有系数，那么对$p$之上的素点$v$，有$\lvert P\rvert_v < 1$。有限素点于是给出$r\log a$再加上一个负数，公式就错了。
:::

::: answer chk:dbak-auxiliary
1. 当$n = 3$时，有$\gamma_r(\lambda) = \lambda_r + \lambda_3\beta_r$。向量$(1, 0, 1)$给出$\gamma_1 = 1 + \beta_1$和$\gamma_2 = \beta_2$，$(0, 1, 0)$给出$\gamma_1 = 0$和$\gamma_2 = 1$。所以
$$ \Phi(z_1, z_2) = \exp\bigl((1 + \beta_1)z_1\log\alpha_1 + \beta_2z_2\log\alpha_2\bigr) - \exp(z_2\log\alpha_2) . $$
2. 当$m = (1, 0)$时，每一项都乘上因子$\gamma_1(\lambda)$，它对第二项为$0$。所以$\varphi_m(l) = (1 + \beta_1)\alpha_1^l\alpha_3^l$。它在$K$中。
3. 这些方程的系数属于$K$。西格尔引理在$K$（@cor:dgsc-siegel-number-field）中，把每个方程转化为关于$\mathbb{Q}$的$d$个方程。只有当未知数至少有$2dM$个时，其指数$dM/((L + 1)^n - dM)$才至多为$1$。
:::

::: answer chk:dbak-extrapolation
1. $S_{16} = N^{1 + 16/16} = N^2$，所以指数是$2$，且$T_{16}/N^2 = 2^{-16}$。
2. 只有当$l \geq 0$是整数时，$e^{\ell(\lambda)l}$才是$\alpha_i$的幂的乘积。此时$\varphi_m(l)$是代数数，可以应用@lem:dbak-values的第3部分。
3. 于是$L\rho = N^{2 - 1/(8n) + 1 + (J+2)/(8n)} = N^{3 + (J+1)/(8n)}$，但$ST$仍然是$N^{3 + J/(8n)}/2^{J+2}$的量级。$f$在圆上的界中，$N$的幂次高于增益的幂次，因此@eq:dbak-upper不会给出负数。这一步不成立。
:::

::: answer chk:dbak-proof
1. 对$\mu \in \mathbb{Z}$，我们有$\ell(\mu) = \mu i\pi$。它属于$2\pi i\mathbb{Z}$当且仅当$\mu$是偶数。因此该群是$2\mathbb{Z}$，且$\tau = 2$（或$-2$）。
2. $l = 1, 2$的行是$(2, 3)$和$(4, 9)$。行列式为$18 - 12 = 6$，公式给出$2 \cdot 3 \cdot (3 - 2) = 6$。
3. 当@lem:dbak-exponential分离各类时，会用到这些点：它需要$(L + 1)^n \leq S_{J_1}$。在处理某一类的步骤中，会用到这些导数：对$k \leq L$，它需要$ke_r$阶导数，因此$L \leq T_{J_1}$。
:::

::: answer chk:dbak-explicit
1. 只有因子 $1 + \log B$发生变化。它变为 $1 + 2\log B$，因此上界乘以了 $\frac{1 + 2\log B}{1 + \log B}$。这小于 $2$。
2. 这里$d = 1$和$h(\frac{11}{10}) = \log11 = 2.3979\ldots$，而$\lvert\log1.1\rvert = 0.0953\ldots$所以$A = \log11$。
3. 这些数具有乘法依赖性：$8 = 2^3$。对于$b_1 = 3$和$b_2 = 1$，形式$\log8 - 3\log2$是$0$。
:::

::: answer chk:dbak-reduction
1. 满足$n \geq \log(Aq/\varepsilon)/\log B = \log_{10}20000 = 4.30\ldots$的解被排除。因此剩下$n = 0, 1, 2, 3, 4$。
2. 我们需要$\varepsilon > 0$，并且$\lVert\nu q\rVert \leq \frac12$。因此$M\lVert\tau q\rVert$必须小于$\frac12$。对于收敛项$\lVert\tau q\rVert < \frac1q$（@thm:cfr-error）的分母$q$，有$q > 6M$，由此得到$M\lVert\tau q\rVert < \frac16$。
3. 在线性形式中：$n \geq 13$使$\frac{9\lvert\psi\rvert^n}{c\sqrt5} < 0.01$成立。因此@eq:dbak-fibonacci中的括号为负，$\Gamma \neq 0$，且$\lvert\Gamma\rvert < 1.01 \cdot 10^{-m}$。
:::

::: answer chk:dbak-uses
1. $n$和$n + 1$都必须具有形式$2^i3^j$。这些数在$101$以内为$1, 2, 3, 4, 6, 8, 9, 12, 16, 18, 24, 27, 32, 36, 48, 54, 64, 72, 81, 96$。相邻的是$(1, 2)$、$(2, 3)$、$(3, 4)$和$(8, 9)$。因此$n = 1, 2, 3, 8$。
2. 只有一个根的多项式是$a(x - r)^k$，其中$r$是有理数。当$f = x^2$且$n = 2^j$时，值$f(n) = 4^j$的最大素因子是$2$，它不会增大。
3. 这里$x = 3$、$p = 2$、$y = 2$和$q = 3$。两者都成立：$p = 2$整除$y = 2$，且$q = 3$整除$x = 3$。
:::

## 练习题

::: solution exr:dbak-three-fifths
位置$5$给出$\lvert\frac35\rvert_5 = 5$和项$\log5$。位置$3$给出$\lvert\frac35\rvert_3 = \frac13$，无穷位置给出$\frac35$。这两项都是$0$。因此$h(\frac35) = \log5$。

其原始最小多项式是$5x - 3$，其中$M = 5\max(1, \frac35) = 5$。由@thm:dbak-height-mahler再次得到$h = \log5$。
:::

::: solution exr:dbak-root-two
其原始最小多项式是$x^2 - 2$，它的根为$\pm\sqrt2$。因此$M = 2$且$h(\sqrt2) = \frac12\log2$。

由@prop:dbak-height-rules的第2部分可知，$2h(\sqrt2) = h(2) = \log2$。这得到相同的值。
:::

::: solution exr:dbak-height-zero
如果$\alpha = 0$，那么$h(\alpha) = 0$。如果$\alpha^n = 1$且$n \geq 1$，那么由@prop:dbak-height-rules的第2部分得到$n\,h(\alpha) = h(1) = 0$。

反过来，设$\alpha \neq 0$的次数为$d$，且$h(\alpha) = 0$。所有满足$k \geq 1$的幂$\alpha^k$都属于$\mathbb{Q}(\alpha)$，所以它们的次数至多为$d$，且$h(\alpha^k) = k\,h(\alpha) = 0$。由@thm:dbak-northcott可知，这样的数只有有限多个。所以对某个$j < k$有$\alpha^j = \alpha^k$，且$\alpha^{k-j} = 1$。
:::

::: solution exr:dbak-mahler-quadratic
根是 $2 \pm \sqrt3$，即 $3.7320\ldots$ 和 $0.2679\ldots$。因此 $M = 2 + \sqrt3 = 3.7320\ldots$。该多项式不可约，因为它的根是无理数。由 @thm:dbak-height-mahler 可知，两个根的高度均为 $\frac12\log(2 + \sqrt3) = 0.65847\ldots$。
:::

::: solution exr:dbak-height-inverse
设$\alpha \neq 0$的次数为$d$，其原始最小多项式是$P = a_d(x - \alpha_1)\cdots(x - \alpha_d)$，其中$\alpha_1 = \alpha$。没有根为$0$，因为$P$不可约且$\alpha \neq 0$。因此$a_0 = P(0) = a_d\prod(-\alpha_i) \neq 0$。其逆多项式为
$$ P^*(x) = x^dP\Bigl(\frac1x\Bigr) = a_d\prod_{i=1}^d(1 - \alpha_ix) = a_0\prod_{i=1}^d\Bigl(x - \frac1{\alpha_i}\Bigr) . $$
它的系数是$P$的系数按相反顺序排列。因此它们是互素的整数，且$P^*$的次数为$d$，根为$\frac1\alpha$。由于$\mathbb{Q}(\frac1\alpha) = \mathbb{Q}(\alpha)$，$\frac1\alpha$的次数为$d$。因此$\pm P^*$是$\frac1\alpha$的原始最小多项式。现在
$$ M(P^*) = \lvert a_0\rvert\prod_i\max\Bigl(1, \frac1{\lvert\alpha_i\rvert}\Bigr) = \lvert a_d\rvert\prod_i\lvert\alpha_i\rvert\max\Bigl(1, \frac1{\lvert\alpha_i\rvert}\Bigr) = \lvert a_d\rvert\prod_i\max(\lvert\alpha_i\rvert, 1) = M(P) . $$
由@thm:dbak-height-mahler，$h(\frac1\alpha) = \frac1d\log M(P^*) = \frac1d\log M(P) = h(\alpha)$。

在 Mathlib 中，绝对对数高度是`NumberField.absLogHeight₁`。它使用域$\mathbb{Q}(x)$及其上的高度`Height.mulHeight₁`，对任意特征$0$的域中的元素都有定义；对超越元，其值为$0$。证明使用了$\mathbb{Q}(x^{-1}) = \mathbb{Q}(x)$以及该域中的规则`Height.mulHeight₁_inv`。第一条引理把高度从$\mathbb{Q}(x^{-1})$转移到与它相等的域上。

```lean
import Mathlib.NumberTheory.Height.NumberField

open NumberField IntermediateField

theorem absMulHeight₁_eq_of_adjoin_eq {K : Type*} [Field K] [CharZero K] (x y : K)
    (hx : IsIntegral ℚ x) (F : IntermediateField ℚ K) [NumberField F]
    (hF : ℚ⟮x⟯ = F) (hy : y ∈ F) (hyx : y = x) :
    absMulHeight₁ x =
      (Height.mulHeight₁ (⟨y, hy⟩ : F)) ^ (Module.finrank ℚ F : ℝ)⁻¹ := by
  subst hF
  subst hyx
  unfold absMulHeight₁
  rw [dite_eq_left_of_eq_true (eq_true hx)]
  rfl

theorem absLogHeight₁_inv {K : Type*} [Field K] [CharZero K] (x : K) :
    absLogHeight₁ x⁻¹ = absLogHeight₁ x := by
  unfold absLogHeight₁
  congr 1
  by_cases hx : IsIntegral ℚ x
  · have : FiniteDimensional ℚ ℚ⟮x⟯ := adjoin.finiteDimensional hx
    have : NumberField ℚ⟮x⟯ := {}
    have hmem : x ∈ ℚ⟮x⟯ := mem_adjoin_simple_self ℚ x
    have hF : ℚ⟮x⁻¹⟯ = ℚ⟮x⟯ := by
      apply le_antisymm
      · rw [adjoin_simple_le_iff]
        exact inv_mem hmem
      · rw [adjoin_simple_le_iff]
        have h := inv_mem (mem_adjoin_simple_self ℚ x⁻¹)
        rwa [inv_inv] at h
    rw [absMulHeight₁_eq_of_adjoin_eq x⁻¹ x⁻¹ hx.inv ℚ⟮x⟯ hF (inv_mem hmem) rfl,
      absMulHeight₁_eq_of_adjoin_eq x x hx ℚ⟮x⟯ rfl hmem rfl]
    congr 1
    exact Height.mulHeight₁_inv (⟨x, hmem⟩ : ℚ⟮x⟯)
  · have hx' : ¬ IsIntegral ℚ x⁻¹ := fun h => hx (by simpa using h.inv)
    unfold absMulHeight₁
    rw [dite_eq_right_of_eq_false (eq_false hx), dite_eq_right_of_eq_false (eq_false hx')]
```
:::

::: solution exr:dbak-largest-coefficient
(1) 写出$P = a_d(x - \alpha_1)\cdots(x - \alpha_d)$。$x^{d-k}$的系数是$\pm a_d$乘以$k$个根的$\binom dk$个乘积之和。乘积中，每个根取$k$个。其绝对值至多为$\prod_i\max(1, \lvert\alpha_i\rvert)$。因此，该系数的绝对值至多为$\binom dkM(P) \leq \binom{d}{\lfloor d/2\rfloor}M(P)$。对于$P = (x + 1)^d$，我们有$M(P) = 1$，且$x^{\lfloor d/2\rfloor}$的系数是$\binom{d}{\lfloor d/2\rfloor}$。所以等号成立。

(2) 设 $\lvert a\rvert = 1$。由 $w = z/a$可知 $\lvert z - a\rvert = \lvert w - 1\rvert$，且 $w$沿单位圆变化，其中 $z$。因此，均值为
$$ I = \int_0^1\log\lvert e^{2\pi it} - 1\rvert\,dt = \int_0^1\log(2\sin\pi t)\,dt . $$
这个积分存在：对于$0 < t \leq \frac12$我们有$\sin\pi t \geq 2t$，因此被积函数位于$\log4t$与$\log2$之间，另一部分由对称性$t \mapsto 1 - t$得到。从$2\sin\pi t = 2\sin\frac{\pi t}2 \cdot 2\cos\frac{\pi t}2$，
$$ I = \int_0^1\log\Bigl(2\sin\frac{\pi t}2\Bigr)dt + \int_0^1\log\Bigl(2\cos\frac{\pi t}2\Bigr)dt . $$
以$t = 2u$为依据，第一个积分是$2\int_0^{1/2}\log(2\sin\pi u)\,du = I$，由对称性可知。以$t = 1 - s$为依据，第二个积分变为第一个积分。所以$I = 2I$，且$I = 0$。

现在$\log\lvert z - a\rvert$的平均值是$\log\max(1, \lvert a\rvert)$，对每一个$a$成立。对$P$的根求和：这证明了@eq:dbak-jensen。在单位圆上$\lvert P(z)\rvert \leq \sum_j\lvert a_j\rvert = L(P)$。因此$\log\lvert P\rvert$的平均值至多为$\log L(P)$，即$M(P) \leq L(P)$。
:::

::: solution exr:dbak-height-sum
设$\sigma = \alpha_1 + \dots + \alpha_k$，并设次数为$m$的$K$包含所有$\alpha_i$。对于有限素处$v$，超度量不等式给出$\lvert\sigma\rvert_v \leq \max_i\lvert\alpha_i\rvert_v$，因此$\max(1, \lvert\sigma\rvert_v) \leq \prod_i\max(1, \lvert\alpha_i\rvert_v)$。对于$K$的嵌入$\tau$，
$$ \lvert\tau(\sigma)\rvert \leq k\max_i\lvert\tau(\alpha_i)\rvert \leq k\prod_i\max(1, \lvert\tau(\alpha_i)\rvert) . $$
因此在@eq:dbak-infinite-part中，$m$个嵌入中的每一个最多比$\alpha_i$各项之和大$\log k$。再除以$m$。

$\log k$这个数不可能更小。对于$\alpha_1 = \dots = \alpha_k = 1$，左边是$h(k) = \log k$，且$h(1) = 0$。
:::

::: solution exr:dbak-degree-one
次数为$1$的数是有理数。由@eq:dbak-height-rational可知，最简分数$\frac pq$的系数条件为$\lvert p\rvert \leq 10$且$q \leq 10$。正的有理数是分数$\frac pq$，其中$1 \leq p, q \leq 10$且$\gcd(p, q) = 1$。当$\max(p, q) = k$时，满足$p = k$且$\Phi(k)$的分数有$\Phi(k)$个，其中由欧拉函数$\Phi$计数的是$q = k$个，而$\frac11$被计算了两次。因此共有
$$ 2(\Phi(1) + \dots + \Phi(10)) - 1 = 2 \cdot 32 - 1 = 63 $$
正数。加上$63$个负数和$0$，共有$127$个。
:::

::: solution exr:dbak-trivial
$2^a$是偶数，$3^b$是奇数，所以$\lvert2^a - 3^b\rvert \geq 1$。除以$3^b$：令$\Lambda = a\log2 - b\log3$，得到$\lvert e^\Lambda - 1\rvert \geq 3^{-b}$。

假设 $\lvert\Lambda\rvert \leq \frac12 3^{-b}$。则 $\lvert\Lambda\rvert \leq \frac16$，且 $\lvert e^x - 1\rvert \leq \lvert x\rvert e^{\lvert x\rvert}$给出
$$ \lvert e^\Lambda - 1\rvert \leq \frac12 3^{-b}e^{1/6} < 0.6 \cdot 3^{-b} . $$
这与第一个不等式矛盾。所以 $\lvert\Lambda\rvert > \frac12 3^{-b}$。
:::

::: solution exr:dbak-integral
部分分式分解给出
$$ \frac1{1 + x^3} = \frac{1}{3(1 + x)} - \frac{2x - 1}{6(x^2 - x + 1)} + \frac{1}{2(x^2 - x + 1)} . $$
在$[0, 1]$中，第一项得到$\frac13\log2$。第二项得到$-\frac16\log(x^2 - x + 1)$，它在两端都是$0$。用$x^2 - x + 1 = (x - \frac12)^2 + \frac34$时，第三项得到
$$ \frac12 \cdot \frac2{\sqrt3}\Bigl[\arctan\frac{2x - 1}{\sqrt3}\Bigr]_0^1 = \frac1{\sqrt3} \cdot \frac\pi3 = \frac{\pi\sqrt3}9 . $$
所以积分是$\frac13\log2 + \frac{\pi\sqrt3}9 = 0.835649\ldots$。取$\log(-1) = i\pi$。于是$\pi = -i\log(-1)$，积分变为
$$ \frac13\log2 - \frac{i\sqrt3}9\log(-1) , $$
这是以代数数为系数的对数线性形式。它为正数，所以不是$0$。由@cor:dbak-products可知它是超越数。
:::

::: solution exr:dbak-pi-log-two
由$\log(-1) = i\pi$得$\pi + \log2 = -i\log(-1) + 1 \cdot \log2$。系数$-i$和$1$是代数数，且该数为正数。由@cor:dbak-products知其是超越数。
:::

::: solution exr:dbak-reduction-fails
对整数$k$和实数$x$，有$\lVert kx\rVert \leq \lvert k\rvert\lVert x\rVert$：如果$x = p + e$，其中$p$是整数且$\lvert e\rvert = \lVert x\rVert$，那么$kx = kp + ke$。加上整数$aq$不会改变这个距离。因此
$$ \lVert\nu q\rVert = \lVert aq + b\tau q\rVert = \lVert b\tau q\rVert \leq \lvert b\rvert\lVert\tau q\rVert \leq M\lVert\tau q\rVert , $$
和 $\varepsilon \leq 0$。

若$-M \leq b \leq 0$，则$n = -b$和$m = a$得出$n\tau - m + \nu = -b\tau - a + a + b\tau = 0$。这是一个对所有$A$和$B$都成立的真解，满足$0 \leq n \leq M$。没有任何引理能排除它。
:::

::: solution exr:dbak-powers-diverge
由@thm:dbak-quantitative（已陈述）、$\alpha_1 = 2$、$\alpha_2 = 3$和实对数，可得一个可计算的$C > 0$，满足$\lvert\Lambda\rvert > B^{-C}$，对$\Lambda = a\log2 - b\log3 \neq 0$和$\max(a, b) \leq B$成立。若$a = 0$或$b = 0$，则$\lvert2^a - 3^b\rvert$为$3^b - 1$或$2^a - 1$，命题成立。因此设$a, b \geq 1$且$B = \max(a, b) \geq 2$。则$\Lambda \neq 0$。

设 $X = \max(2^a, 3^b)$。较小的幂是 $Xe^{-\lvert\Lambda\rvert}$，因此 $\lvert2^a - 3^b\rvert = X(1 - e^{-\lvert\Lambda\rvert})$。对于 $0 < x \leq 1$，我们有 $1 - e^{-x} \geq x - \frac{x^2}2 \geq \frac x2$，对于 $x > 1$，我们有 $1 - e^{-x} > \frac12$。另外 $X \geq 2^B$。因此
$$ \lvert2^a - 3^b\rvert \geq \frac12 X\min(1, \lvert\Lambda\rvert) > \frac12 2^BB^{-C} . $$
当$B$时，右边趋于$\infty$。这个结果是有效的：给定$K$，我们可以计算$B_0$，使$\lvert2^a - 3^b\rvert > K$对$\max(a, b) \geq B_0$成立。
:::

::: solution exr:dbak-constant-shape
@prop:dbak-height-rules的第3部分给出$\log\lvert\alpha\rvert \geq -d\,h(\alpha)$。将其也应用于$\frac1\alpha$，并使用$h(\frac1\alpha) = h(\alpha)$：则得$\log\lvert\alpha\rvert \leq d\,h(\alpha)$。因此$\lvert\log\alpha_n\rvert \leq d\,h(\alpha_n)$，我们可以取
$$ A_n = \max(d\,h(\alpha_n), 0.16) \leq d\max(1, h(\alpha_n)) . $$
其他$A_i$是固定的。因此@eq:dbak-matveev给出结论，其中
$$ C = 1.4 \cdot 30^{n+3} \cdot n^{4.5} \cdot d^3(1 + \log d)A_1\cdots A_{n-1} , $$
这与$\alpha_n$和$b_i$无关。

对于$\alpha_n = \alpha^k$和$b_n = 1$，高度是$h(\alpha^k) = k\,h(\alpha)$，界限中含因子$k$。对于$\alpha_n = \alpha$和$b_n = k$，因子是$\max(1, h(\alpha))$，而$k$只通过$1 + \log B$以$B \geq k$的形式出现。当$k$较大时，后一种读法要好得多：用$\log k$代替$k$。
:::

::: solution exr:dbak-nonreciprocal
设$a_d$为首项系数，且$a_0 = P(0)$。则$M(P) \geq \lvert a_d\rvert$。如同@exr:dbak-height-inverse的解法，$M(P^*) = M(P)$，且$P^*$的首项系数为$a_0$，所以$M(P) \geq \lvert a_0\rvert$。若$\lvert a_d\rvert \geq 2$或$\lvert a_0\rvert \geq 2$，则$M(P) \geq 2 > \frac{\sqrt5}2$。因此设$\lvert a_d\rvert = \lvert a_0\rvert = 1$。把$P$换成$-P$没有影响，所以设$a_d = 1$。则$P = \prod(x - \alpha_i)$、$P^*(z) = \prod(1 - \alpha_iz)$和$\prod\lvert\alpha_i\rvert = 1$。

*幂级数。* $P^*$的系数是整数，并且$P^*(0) = 1$。因此$1/P^*$是系数为整数的幂级数，$f = a_0P/P^*$也是。它的常数项是$a_0^2 = 1$。若$f = 1$，则$P^* = a_0P = \pm P$，这被排除。因此$f = 1 + a_kz^k + \dots$，其中$k \geq 1$，且$a_k \neq 0$是整数。

*商*。因为$P$是实数，根成共轭对出现。因此，一组在共轭下封闭的根所对应的因子$1 - \alpha_iz$的乘积，在把$\alpha_i$换成$\overline{\alpha_i}$时保持不变。对于$\lvert\alpha\rvert = 1$，有$1 - \alpha z = -\alpha(z - \overline\alpha)$，所以单位圆上的根给出常数$\kappa = \prod(-\alpha_i)$，其中$\lvert\kappa\rvert = 1$，它出现在$P^*/P$中。令
$$ g(z) = \frac{a_0}\kappa\prod_{\lvert\alpha_i\rvert < 1}\frac{z - \alpha_i}{1 - \overline{\alpha_i}z}, \qquad h(z) = \prod_{\lvert\alpha_i\rvert > 1}\frac{1 - \overline{\alpha_i}z}{z - \alpha_i} . $$
于是，在$0$附近，$f = g/h$。两个函数在半径大于$1$的圆盘内全纯，在单位圆上$\lvert1 - \overline\alpha z\rvert = \lvert\overline z - \overline\alpha\rvert = \lvert z - \alpha\rvert$，因此在那里$\lvert g\rvert = \lvert h\rvert = 1$。在$0$处，
$$ \lvert g(0)\rvert = \prod_{\lvert\alpha_i\rvert < 1}\lvert\alpha_i\rvert = \prod_{\lvert\alpha_i\rvert > 1}\frac1{\lvert\alpha_i\rvert} = \lvert h(0)\rvert = \frac1{M(P)} , $$
因为 $\prod\lvert\alpha_i\rvert = 1$。

*系数。* 记$g = \sum g_jz^j$，$h = \sum h_jz^j$。由$g = fh$得到$g_j = h_j$，其中$j < k$和$g_k = h_k + a_kh_0$。因为$\lvert a_k\rvert \geq 1$，$\lvert g_k - h_k\rvert \geq \lvert h_0\rvert = \frac1M$，所以$\lvert g_k\rvert, \lvert h_k\rvert$中至少有一个不小于$\frac1{2M}$。对这个函数$u$，Parseval 公式给出
$$ \lvert u_0\rvert^2 + \lvert u_k\rvert^2 \leq \sum_j\lvert u_j\rvert^2 = \int_0^1\lvert u(e^{2\pi it})\rvert^2\,dt = 1 . $$
所以$\frac1{M^2} + \frac1{4M^2} \leq 1$，且$M(P) \geq \frac{\sqrt5}2$。
:::

::: solution exr:dbak-alternating
*方程*。设$N$有$m \geq 2$位$abab\dots$，其各位数字为$a \neq b$和$a \geq 1$，且设$w = 10a + b$。若$m$为偶数，则$N = w\frac{10^m - 1}{99}$；若$m$为奇数，则$N = 10w\frac{10^{m-1} - 1}{99} + a$。在两种情况下
$$ 99N = w \cdot 10^m - w', \qquad w' = w \ (m \text{ even}), \quad w' = 10b + a \ (m \text{ odd}) . $$
设 $F_n = N$。由 $\sqrt5F_n = \varphi^n - \psi^n$得
$$ \Gamma = \varphi^n10^{-m}\frac{99}{w\sqrt5} - 1 = 10^{-m}\Bigl(\frac{99\psi^n}{w\sqrt5} - \frac{w'}w\Bigr) . $$
对于$n \geq 8$，有$\frac{99}{\sqrt5}\varphi^{-8} = 0.942\ldots < 1 \leq w'$，所以$\Gamma \neq 0$。商$\frac{w'}w$至多为$\frac{91}{19}$，所以$\lvert\Gamma\rvert < 5 \cdot 10^{-m}$。由$10^m > F_n > (\varphi^n - 1)/\sqrt5$得到$\lvert\Gamma\rvert < 12\varphi^{-n}$，其中$n \geq 20$。

*第一个上界。* 取$K = \mathbb{Q}(\sqrt5)$、$d = 2$，取数$\varphi$、$10$和$\frac{99}{w\sqrt5}$，以及指数$n$、$-m$和$1$，且$B = n$。如同@ex:dbak-fibonacci，$A_1 = \log\varphi$和$A_2 = 2\log10$。第三个数的平方是$\frac{9801}{5w^2}$。这里$9801 = 3^4 \cdot 11^2$，而最大的分母是$5 \cdot 98^2 = 48020$，它与$9801$互素。因此$2h \leq \log48020$，$A_3 = \log48020$为@exr:dbak-constant-shape中的不等式$\lvert\log\alpha\rvert \leq d\,h(\alpha)$所允许。把@thm:dbak-matveev与$n = 3$一起用，得到常数$C = 2.3164\ldots \cdot 10^{13}$，并且
$$ n\log\varphi - \log12 < C(1 + \log n) . $$
对于$n = 2 \cdot 10^{15}$，左边是$9.62 \cdot 10^{14}$，右边是$8.39 \cdot 10^{14}$。所以$n < 2 \cdot 10^{15}$。

*约简。* 由于$\lvert\Gamma\rvert < 0.005$，数$\Lambda = \log(1 + \Gamma)$满足$\lvert\Lambda\rvert < 12.1\varphi^{-n}$。除以$\log10$后，
$$ \lvert n\tau - m + \nu\rvert < 6\varphi^{-n}, \qquad \tau = \frac{\log\varphi}{\log10}, \quad \nu = \frac{\log(99/(w\sqrt5))}{\log10} . $$
对于$81$个数$w$中的每一个，软件包中的函数`TwoDigits`使用@lem:dbak-reduction，取$M = 2 \cdot 10^{15}$、$A = 6$、$B = \varphi$，并取第一个满足$q > 6M$的渐近分数；若$\varepsilon \leq 0$，则取下一个。最大的上界是$n \leq 99$。

*表。* 函数`Alternating`检验$F_n$是否满足$n \leq 99$。形如$abab\dots$、$a \neq b$的至少两位的斐波那契数是$13$、$21$、$34$和$89$。
:::

::: solution exr:dbak-two-logs
*化简为一种形式。* 若$b_2 = 0$，则$\lvert\Lambda\rvert = \lvert b_1\rvert\lvert\log\alpha_1\rvert \geq \lvert\log\alpha_1\rvert > 0$，因为$\alpha_1 \neq 1$。$b_1 = 0$的情形相同。因此设$b_1, b_2 \neq 0$，并令$\beta = \frac{b_1}{b_2}$和$\Lambda_0 = \beta\log\alpha_1 - \log\alpha_2$。则$\lvert\Lambda\rvert = \lvert b_2\rvert\lvert\Lambda_0\rvert \geq \lvert\Lambda_0\rvert$，只需从下方估计$\lvert\Lambda_0\rvert$。若$\lvert\Lambda_0\rvert > 1$，则无需再证。因此设$\lvert\Lambda_0\rvert \leq 1$。则$\lvert\beta\rvert \leq (1 + \lvert\log\alpha_2\rvert)/\lvert\log\alpha_1\rvert$。

设$K = \mathbb{Q}(\alpha_1, \alpha_2)$为次数为$d$的数，设$D \geq 1$为一个整数，满足$D\alpha_1$且$D\alpha_2$，均为代数整数。在本解法中，$c \geq 1$表示仅依赖于$\alpha_1$和$\alpha_2$的数，它不依赖于$b_1$、$b_2$、$B$或$N$。$\beta$的上界为$\lvert\beta\rvert \leq c$。$\beta$的分母至多为$B$。

*参数。* 设$N$为充分大的整数，且$\log B \leq N$。设$L = \lfloor N^{15/8}\rfloor$、$J_1 = 80$、$S_J = N^{1 + J/16}$和$T_J = N^2/2^J$，如同@sec:dbak-extrapolation中$n = 2$的情形。我们证明：若$\lvert\Lambda_0\rvert \leq \exp(-N^{17/2})$，则得出矛盾。

*函数。* 对于满足$0 \leq \lambda_i \leq L$的$\lambda = (\lambda_1, \lambda_2)$，令$\gamma(\lambda) = \lambda_1 + \lambda_2\beta$。取整数$p(\lambda)$，并对整数$m \geq 0$令
$$ \varphi_m(z) = \sum_\lambda p(\lambda)\gamma(\lambda)^me^{\gamma(\lambda)z\log\alpha_1}, \qquad \psi_m(l) = \sum_\lambda p(\lambda)\gamma(\lambda)^m\alpha_1^{\lambda_1l}\alpha_2^{\lambda_2l} . $$
函数$\varphi_m$是整函数，且$\varphi_m' = \log\alpha_1 \cdot \varphi_{m+1}$。当整数$l \geq 0$时，数$\psi_m(l)$属于$K$。由于$\beta\log\alpha_1 = \log\alpha_2 + \Lambda_0$，
$$ \varphi_m(l) - \psi_m(l) = \sum_\lambda p(\lambda)\gamma(\lambda)^m\alpha_1^{\lambda_1l}\alpha_2^{\lambda_2l}\bigl(e^{\lambda_2l\Lambda_0} - 1\bigr) . $$

*估计。* 设$\lvert p(\lambda)\rvert \leq e^{cN^3}$，$m \leq N^2$且$l \leq N^6$。我们有$\lvert\gamma(\lambda)\rvert \leq cL$，所以$\lvert\gamma(\lambda)^m\rvert \leq e^{cN^3}$；又如同在@lem:dbak-values中，

1. 对所有$z$，$\lvert\varphi_m(z)\rvert \leq \exp(c(N^3 + L\lvert z\rvert))$。
2. $b_2^mD^{2Ll}\psi_m(l)$是代数整数，其共轭至多为$\exp(c(N^3 + Ll))$。因子$b_2^m$至多为$B^{N^2} \leq e^{N^3}$。由@lem:dgsc-liouville，要么$\psi_m(l) = 0$，要么$\lvert\psi_m(l)\rvert \geq \exp(-c(N^3 + Ll))$。
3. $\lvert\lambda_2l\Lambda_0\rvert \leq LN^6\lvert\Lambda_0\rvert \leq 1$，且当$\lvert x\rvert \leq 1$时$\lvert e^x - 1\rvert \leq 2\lvert x\rvert$。因此$\lvert\varphi_m(l) - \psi_m(l)\rvert \leq \delta$，其中$\delta = \exp(cN^{63/8})\lvert\Lambda_0\rvert$，因为$Ll \leq N^{63/8}$。

*辅助函数。* 方程$\psi_m(l) = 0$（其中$0 \leq m \leq N^2$、$1 \leq l \leq N$）是关于$K$的至多$2N^3$个线性方程，未知量为$(L + 1)^2 > N^{15/4}$个函数$p(\lambda)$。乘以$b_2^mD^{2LN}$后，其系数是代数整数，其“房子”至多为$\exp(cN^3)$。当$N$较大时，有$N^{15/4} \geq 4dN^3$，于是@cor:dgsc-siegel-number-field给出不全为零的整数$p(\lambda)$，使$\lvert p(\lambda)\rvert \leq e^{cN^3}$成立。

*外推。* 用对$J \leq J_1$的归纳法证明：$\psi_m(l) = 0$对$m \leq T_J$和$1 \leq l \leq S_J$成立。当$J = 0$时，这就是$p(\lambda)$的选法。设$J < J_1$，$m \leq T_{J+1}$且$S_J < l \leq S_{J+1}$，令$f = \varphi_m$、$S = \lfloor S_J\rfloor$、$T = \lfloor T_{J+1}\rfloor + 1$和$E(z) = \prod_{k=1}^S(z - k)^T$。对于$j < T$，有$m + j \leq T_J$，因此由归纳假设和估计 3
$$ \lvert f^{(j)}(k)\rvert = \lvert\log\alpha_1\rvert^j\lvert\varphi_{m+j}(k)\rvert \leq c^j\delta \qquad (1 \leq k \leq S) . $$
现在最大原理被留数定理所取代。设 $\rho = N^{1 + (J+2)/16} \geq 2S_{J+1}$。函数 $f(z)/((z - l)E(z))$ 在圆圈 $\lvert z\rvert = \rho$ 内部的奇点位于 $l$ 和 $1, \dots, S$。所以
$$ \frac{f(l)}{E(l)} = \frac1{2\pi i}\oint_{\lvert z\rvert = \rho}\frac{f(z)\,dz}{(z - l)E(z)} - \sum_{k=1}^S\frac1{2\pi i}\oint_{\lvert z - k\rvert = 1/2}\frac{f(z)\,dz}{(z - l)E(z)} . $$
在$k$附近写$f = P_k + R_k$，其中$P_k$是关于$k$的次数小于$T$的泰勒多项式。则$R_k/((z - l)E)$在盘$\lvert z - k\rvert \leq \frac12$内全纯，因此只有$P_k$对小圆周上的积分有贡献。在该圆周$\lvert P_k\rvert \leq Tc^T\delta$上，有$\lvert z - l\rvert \geq \frac12$和$\lvert E(z)\rvert \geq 2^{-ST}$。所以小圆周上的积分至多为$Tc^T2^{ST}\delta$。在大圆周$\lvert E(l)/E(z)\rvert \leq (2N^{-1/16})^{ST}$上如@eq:dbak-ratio所示，且有$\lvert z - l\rvert \geq \frac\rho2$。由$\lvert E(l)\rvert \leq S_{J+1}^{ST}$可得
$$ \lvert f(l)\rvert \leq 2\bigl(2N^{-1/16}\bigr)^{ST}\max_{\lvert z\rvert = \rho}\lvert f(z)\rvert + S_{J+1}^{ST}STc^T2^{ST}\delta . $$
设 $X = N^{3 + J/16}$。如同 @sec:dbak-extrapolation、$ST \geq X/2^{J+2}$、$L\rho \leq X$，估计 1 得到 $\max\lvert f\rvert \leq e^{cX}$。在第一项中，$(2N^{-1/16})^{ST} \leq \exp(-c'X\log N)$乘以一个常数 $c' > 0$。由于 $ST \leq N^8$且 $S_{J+1} \leq N^6$，第二项至多为 $\exp(cN^8\log N)\delta$。所以
$$ \lvert\psi_m(l)\rvert \leq \lvert f(l)\rvert + \delta \leq 2\exp(cX - c'X\log N) + \exp(cN^8\log N)\delta . $$
另一边 $N^3 + Ll \leq N^3 + LS_{J+1} \leq 2X$。因此一个非零 $\psi_m(l)$ 满足 $\lvert\psi_m(l)\rvert \geq \exp(-2cX)$，由估计 2。对于大的 $N$，第一项小于这一值的一半，因为 $\log N$ 增长。也 $\exp(cN^8\log N)\delta \leq \exp(cN^8\log N + cN^{63/8} - N^{17/2})$，且对于大的 $N$，这小于 $e^{-N^8}$。当 $X \leq N^{127/16}$ 时，这小于 $\exp(-2cX)$ 的一半，对于大的 $N$ 成立。所以 $\psi_m(l) = 0$。

*结束。* 经过 $J_1 = 80$ 步，得到 $\psi_0(l) = 0$ 对于 $1 \leq l \leq S_{80} = N^6$。数字 $a_\lambda = \alpha_1^{\lambda_1}\alpha_2^{\lambda_2}$ 互不相同，因为 $\alpha_1$ 和 $\alpha_2$ 乘法无关，且它们不是 $0$。由 $\psi_0(l) = \sum_\lambda p(\lambda)a_\lambda^l$ 和 $(L + 1)^2 \leq N^6$，@lem:dbak-exponential 与常数多项式相乘得到 $p(\lambda) = 0$ 对所有 $\lambda$ 成立。这与 $p(\lambda)$ 的选取矛盾。

*常数。* 设$N_0$为一个可计算数，使得上述所有“对大的$N$”的条件对$N \geq N_0$成立。取$N = \max(N_0, \lceil\log B\rceil)$。则$\lvert\Lambda_0\rvert > \exp(-N^{17/2})$。当$\log B \geq \log3 > 1$时，有$N \leq (N_0 + 2)\log B$，所以
$$ \lvert\Lambda\rvert \geq \lvert\Lambda_0\rvert > \exp\bigl(-(N_0 + 2)^{17/2}(\log B)^{17/2}\bigr) \geq e^{-C(\log B)^9} $$
对每一个$C \geq (N_0 + 2)^{17/2}$。若$b_1 = 0$或$b_2 = 0$，则$\lvert\Lambda\rvert$至少等于$\lvert\log\alpha_i\rvert$中的较小者。因此，取$C$为$(N_0 + 2)^{17/2}$与两个数$\bigl\lvert\log\lvert\log\alpha_i\rvert\bigr\rvert$中的最大值。该证明给出指数$\frac{17}2$，更少的步骤将得到更小的指数。
:::

::: solution exr:dbak-near-powers
设 $0 < \lvert2^a - 3^b\rvert < 100$。若 $a = 0$，则 $3^b - 1 < 100$ 且 $b \leq 4$。若 $b = 0$，则 $2^a - 1 < 100$ 且 $a \leq 6$。所以设 $a, b \geq 1$，且先设 $b \geq 6$。

线性形式。设$\Lambda = b\log3 - a\log2$和$X = \max(2^a, 3^b)$。如同解@exr:dbak-powers-diverge、$X(1 - e^{-\lvert\Lambda\rvert}) < 100$一样，所以$1 - e^{-\lvert\Lambda\rvert} < 100 \cdot 3^{-b} \leq 0.138$。则$\lvert\Lambda\rvert < 0.149$，且对$0 \leq x \leq 0.149$有$1 - e^{-x} \geq x(1 - \frac x2) \geq 0.92x$。
$$ \lvert\Lambda\rvert < 120 \cdot 3^{-b} . $$

*第一个上界。* 在@thm:dbak-two-logs中代入$\alpha_1 = 2$、$\alpha_2 = 3$、$b_1 = a$、$b_2 = b$和$d = 1$。然后得到$a_1 = 1$和$a_2 = \log3$，并
$$ \log\lvert\Lambda\rvert \geq -24.34\log3\,\bigl(\max(\log b' + 0.14, 21)\bigr)^2, \qquad b' = \frac a{\log3} + b . $$
由$\lvert\Lambda\rvert < 0.149$和$b \geq 6$得$a < 1.63b$，所以$b' < 2.5b$。若$\log b' + 0.14 \leq 21$，则$b\log3 < \log120 + 24.34\log3 \cdot 441$，所以$b < 10739$。否则$b > e^{20.8}/2.5 > 4 \cdot 10^8$，然后$b\log3$远大于$26.8(\log(2.5b) + 0.14)^2$。这不可能。所以$b < 11000$。

*约化。* $\frac{\log3}{\log2}$的连分数收敛项分母为 $1, 1, 2, 5, 12, 41, 53, 306, 665, 15601, \dots$。对于 $1 \leq q < 15601$，$\lvert q\frac{\log3}{\log2} - p\rvert \geq \lvert665\frac{\log3}{\log2} - 1054\rvert$对所有整数 $p$成立，由 @thm:cfr-best-approximation可知。因此对于 $b < 15601$
$$ \lvert\Lambda\rvert \geq \lvert665\log3 - 1054\log2\rvert = 4.365\ldots \cdot 10^{-5} . $$
与$\lvert\Lambda\rvert < 120 \cdot 3^{-b}$一起，得到$3^b < 2.75 \cdot 10^6$，所以$b \leq 13$。

*表.* 对于$b \leq 13$和$2^a < 3^{13} + 100$，程序`NearPowers`列出了所有数对。共有$36$个数对$(a, b)$：

| $b$ | 满足 $0 < \lvert2^a - 3^b\rvert < 100$ 的 $a$ |
| --- | --- |
| $0$ | $1, 2, 3, 4, 5, 6$ |
| $1$ | $0, 1, 2, 3, 4, 5, 6$ |
| $2$ | $0, 1, 2, 3, 4, 5, 6$ |
| $3$ | $0, 1, 2, 3, 4, 5, 6$ |
| $4$ | $0, 1, 2, 3, 4, 5, 6, 7$ |
| $5$ | $8$ |

从$6$到$13$之间没有$b$。最大的幂是$2^8 - 3^5 = 13$。
:::
