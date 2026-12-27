---
title: 练习
---

::: exercise exr:dsie-exponents-four {level=1}
计算@sec:dsie-opening在$n = 4$中的五个指数。哪些$s$的值对应西格尔最小值？
:::

::: exercise exr:dsie-one-equation {level=1}
找出$3x + 5y + 7z = 0$的整数解格的一组基，并验证它满足@eq:dsie-covolume。
:::

::: exercise exr:dsie-index-two-terms {level=1}
计算$x^2y + xy^3$在$(0, 0)$处按权重$\frac12$和$\frac14$的索引，即$d = (2, 4)$。
:::

::: exercise exr:dsie-liouville-constant {level=1}
计算@eq:dsie-liouville在$\alpha = \sqrt[3]{2}$中的常数$c(\alpha)$。将其与$\frac11$和$\frac54$中的$q^3\lvert\alpha - p/q\rvert$进行比较。
:::

::: exercise exr:dsie-cross-product {level=2}
设$(a, b, c) \neq 0$为整数，其最大公约数为$g$。用叉积证明方程$ax + by + cz = 0$的整数解构成一个余体积为$\sqrt{a^2 + b^2 + c^2}/g$的格点。
:::

::: exercise exr:dsie-index-power {level=2}
证明$\operatorname{ind}(P^r) = r\operatorname{ind}P$。计算$(x^3 - y^2)^5$在$(0, 0)$处关于$d = (3, 2)$和$d = (1, 1)$的指标。
:::

::: exercise exr:dsie-index-derivative {level=2}
设$P = 2x^3 + 2 - 3x^2y$、$\alpha = \sqrt[3]{2}$和$d = (2, 1)$。计算$P$和$\partial_{10}P$在$(\alpha, \alpha)$处的指标。这里@prop:dsie-index-rules中的规则 3 是等式吗？
:::

::: exercise exr:dsie-degree-five {level=2}
设$\alpha = \sqrt[5]{2}$、$\delta = \frac15$和$m = 10$。计算$k$，@prop:dsie-thue-polynomial中未知数的个数和方程的个数，以及西格尔引理中的指数。
:::

::: exercise exr:dsie-determinant-family {level=2}
计算@eq:dsie-two-parameters中多项式的行列式$W$。对于哪些分数$p_1/q_1$，$P$和$\partial_{10}P$能在某点$(p_1/q_1, y)$处同时为零？
:::

::: exercise exr:dsie-gap-five-halves {level=2}
设$\tau = \frac52$。证明满足$q \leq q'$的两个不同解满足$q' > \frac12q^{3/2}$。分母介于$10$和$10^6$之间的解最多有多少个？
:::

::: exercise exr:dsie-cubic {level=2}
设$m \neq 0$为整数。由@thm:dsie-thue可推得，$x^3 - 2y^3 = m$在整数范围内的解仅有有限个。
:::

::: exercise exr:dsie-degree-two {level=2}
证明$n = 2$时@thm:dsie-thue可由刘维尔界推出。再设$\alpha$为有理数。证明的哪一步失效？哪些指数只能给出有限多个解？
:::

::: exercise exr:dsie-quadratic {level=2}
证明对所有整数$p$和$q \geq 1$，都有$\lvert\sqrt2 - p/q\rvert > 1/((2\sqrt2 + 1)q^2)$。与$c(\sqrt2)$比较这个常数。为什么指数$2$不能再小？
:::

::: exercise exr:dsie-siegel-thue {level=2}
证明@sec:dsie-opening的西格尔指数在$3 \leq n \leq 6$时等于图厄指数，在$n \geq 7$时更小。
:::

::: exercise exr:dsie-quadratic-siegel {level=3}
设$K$为判别式是$d_K$的实二次域。设$1 \leq M < N$、$A \geq 1$，且$a_{ij} \in \mathcal{O}_K$满足$\operatorname{house}(a_{ij}) \leq A$。证明对于$1 \leq i \leq M$，$\sum_ja_{ij}x_j = 0$有解$x \in \mathcal{O}_K^N$、$x \neq 0$，其中
$$ \operatorname{house}(x_j) \leq d_K^{N/(4(N-M))}(2NA)^{M/(N-M)} . $$
:::

::: exercise exr:dsie-loglog {level=3}
设$\alpha$为实数且$\tau > 2$。证明存在仅依赖于$\tau$的数$c_1$和$c_2$，使得对$N \geq 4$，方程@eq:dsie-tau至多有$c_1 + c_2\log\log N$个解满足$q \leq N$。
:::

::: exercise exr:dsie-siegel-exponent {level=4}
设$1 \leq s < n$。取$P = \sum_{h \leq s}P_h(x)y^h$，满足$(x - \alpha)^m \mid P(x, \alpha)$。假设导数$\partial_{j0}P$在$(p_1/q_1, p_2/q_2)$处不为零，其中$j \leq s + \theta m$，且$\theta$不依赖于$m$和$p_2/q_2$，当$q_1 \to \infty$时$\theta \to 0$。西格尔用$s + 1$阶行列式证明了这一点。证明此时对$\tau > \frac n{s+1} + s$，@eq:dsie-tau只有有限多个解。
:::

::: exercise exr:dsie-lean {level=2 lean=true}
在 Lean 中定义在$(0, 0)$处的指标，并证明满足$c \neq 0$的单项式$cx^ay^b$的指标为$\frac a{d_1} + \frac b{d_2}$。

```lean
import Mathlib.Algebra.MvPolynomial.Basic
import Mathlib.Order.WithBot

open MvPolynomial

noncomputable def ind (d₁ d₂ : ℚ) (P : MvPolynomial (Fin 2) ℚ) : WithTop ℚ :=
  P.support.inf fun s => ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ)

example (d₁ d₂ c : ℚ) (hc : c ≠ 0) (s : Fin 2 →₀ ℕ) :
    ind d₁ d₂ (monomial s c) = ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ) := by
  sorry
```
:::
