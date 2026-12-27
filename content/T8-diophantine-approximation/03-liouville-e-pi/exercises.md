---
title: 练习
---

::: exercise exr:dliu-digits {level=1}
找出一个其小数位全是$0$或$2$的李欧维数。
:::

::: exercise exr:dliu-linear {level=1}
计算积分 $I(t)$ 为 @eq:dliu-hermite-identity 在 $f(x) = x$ 上的值，有两种方法。
:::

::: exercise exr:dliu-e-squared {level=1}
用@prop:dliu-hermite-fractions证明，但不使用@thm:dliu-e，可知$e^2$是无理数。
:::

::: exercise exr:dliu-shift {level=2}
证明：刘维尔数与有理数的和是刘维尔数。
:::

::: exercise exr:dliu-tree {level=2}
不使用博雷尔定理证明$\mathcal{L}$是不可数的。使用数字构成的树来证明。
:::

::: exercise exr:dliu-product {level=2}
证明每一个正数都是两个刘维尔数的乘积。
:::

::: exercise exr:dliu-rational-powers {level=2}
设$a$和$b$为正整数。用埃尔米特积分证明$e^{a/b}$是无理数。
:::

::: exercise exr:dliu-degree-two {level=2}
设$a_0, a_1, a_2$为绝对值不超过$10$的整数，且设$a_0 \neq 0$。证明$p = 5$或$p = 7$足以推出$a_0 + a_1e + a_2e^2 \neq 0$。
:::

::: exercise exr:dliu-sine {level=2}
证明$\sin1$是超越数。使用赫尔米特积分，其零点位于$i, 2i, \dots, mi$。
:::

::: exercise exr:dliu-chebyshev-quotient {level=2}
证明对每个$n \geq 1$，$\frac{(30n)!\,n!}{(15n)!\,(10n)!\,(6n)!}$均为整数。
:::

::: exercise exr:dliu-maximum {level=2}
在开单位正方形上，用偏导数求$\frac{x(1-x)y(1-y)}{1-xy}$的最大值。
:::

::: exercise exr:dliu-binomial-sum {level=2}
证明$b_n$的@thm:dliu-beukers也是$\sum_{k=0}^{n}(-1)^{n+k}\binom nk\binom{n+k}k^2$。
:::

::: exercise exr:dliu-pi-and-e {level=2}
证明至少有一个数$\pi + e$或$\pi e$是超越数。
:::

::: exercise exr:dliu-two-bases {level=3}
在@lem:dliu-sequence中，只知道$s^{n(1+o(1))} \leq \lvert b_n\xi - a_n\rvert \leq r^{n(1+o(1))}$，且$0 < s \leq r < 1$。证明$\mu(\xi) \leq \frac{\log R + \log(1/s)}{\log(1/r)}$。
:::

::: exercise exr:dliu-log-two {level=3}
设$P_n$为多项式@eq:dliu-legendre。用$\int_0^1\frac{P_n(x)}{1+x}\,dx$证明$\mu(\log2) \leq 5.37$。
:::

::: exercise exr:dliu-e-not-liouville {level=4}
只用 Hermite 分数的$m = 1$情形，证明$\mu(e) = 2$。特别地，$e$不是 Liouville 数。
:::

::: exercise exr:dliu-least-prime {level=2 compute=true}
编写程序，找出最小的素数，使界@eq:dliu-e-small能证明$P(e) \neq 0$。用$x^2 - 3x + 1$、$3x - 8$和$7x - 19$测试该程序。
:::

::: exercise exr:dliu-lean {level=2 lean=true}
在 Lean 中证明实系数多项式的 Hermite 恒等式。在 Mathlib 中，`f.sumIDeriv`是全部导数的和$F$。

```lean
import Mathlib.Algebra.Polynomial.SumIteratedDerivative
import Mathlib.Analysis.Calculus.Deriv.Polynomial
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Topology.Algebra.Polynomial

example (f : Polynomial ℝ) (t : ℝ) :
    ∫ u in (0 : ℝ)..t, Real.exp (t - u) * f.eval u =
      Real.exp t * f.sumIDeriv.eval 0 - f.sumIDeriv.eval t := by
  sorry
```
:::
