---
title: 练习
---

::: exercise exr:dlwt-cube-root {level=1}
将$1 + \gamma e$与$\sqrt[3]{2}$的三个共轭$\gamma$相乘。
:::

::: exercise exr:dlwt-log-two {level=1}
由@thm:dlwt-linear在$n = 2$时的情形，推出$\log2$是超越数。
:::

::: exercise exr:dlwt-arctan {level=1}
证明$\arctan2$是超越数。
:::

::: exercise exr:dlwt-formal-product {level=1}
计算形式和$[0] + [1]$与$[0] - [1] + [2]$的乘积。哪些项会相互抵消？
:::

::: exercise exr:dlwt-pi-twice {level=2}
从@thm:dlwt-linear给出$\pi$是超越数的两种证明：一种用$e^{i\pi}$，一种用正弦函数的一个值。
:::

::: exercise exr:dlwt-pairs {level=2}
证明$e$与$e^{\sqrt2}$在$\mathbb{Q}$上代数无关。$e$、$e^{\sqrt2}$与$e^{(1+\sqrt2)/2}$呢？
:::

::: exercise exr:dlwt-arc-end {level=2}
单位圆上的一段弧从$(1, 0)$出发，其长度为代数数$s > 0$。证明这段弧另一端点的两个坐标都是超越数。
:::

::: exercise exr:dlwt-hyperbolic {level=2}
设$\alpha \neq 0$为代数数。证明$\sinh\alpha$、$\cosh\alpha$和$\tanh\alpha$有定义且为超越数。
:::

::: exercise exr:dlwt-tan-fixed {level=2}
证明$\tan x = x$的每个非零实数解$x \neq 0$都是超越数。
:::

::: exercise exr:dlwt-order-products {level=2}
按@lem:dlwt-order的顺序设$z \prec w$。证明对实数$r > 0$，有$rz \prec rw$；并证明$-w \prec -z$。对哪些$u \in \mathbb{C}$，由$z \prec w$可以推出对所有$z$和$w$都有$uz \prec uw$？
:::

::: exercise exr:dlwt-pair-three {level=2}
设$C = [\sqrt2] + [-\sqrt2]$，$l = 1$，$p = 3$。假设$\operatorname{ev}(C) = 0$成立，计算$J_1$和$J_2$，并验证@eq:dlwt-congruence。
:::

::: exercise exr:dlwt-omega {level=2}
证明$xe^x = 1$恰好有一个实数解，且该解是超越数。
:::

::: exercise exr:dlwt-e-coefficients {level=2}
下列级数中，哪些满足@def:dlwt-e-function中的条件2和条件3：指数为代数数$\beta$的$\sin\beta z$、$\ \sum z^n$、$\ \sum z^n/(n!)^2$？
:::

::: exercise exr:dlwt-log-independent {level=2}
假设Schanuel猜想成立。证明$\log2$和$\log3$代数无关。
:::

::: exercise exr:dlwt-polynomial-value {level=3}
设$P(x, y)$是一个代数系数的多项式，设$\alpha \neq 0$是代数数。假设多项式$P(\alpha, y)$不为零。证明$P(\alpha, e^\alpha) \neq 0$。这个值在什么情况下是代数数？
:::

::: exercise exr:dlwt-tower {level=3}
假设Schanuel猜想成立。证明$e$和$e^e$代数无关，再证明$e$、$e^e$、$e^{e^e}$也代数无关。
:::

::: exercise exr:dlwt-linear-form {level=4 source=popken1929}
求$\lvert a_0 + a_1e + a_2e^2\rvert$的下界，其中$a_i$是不全为零、满足$\lvert a_i\rvert \leq H$且$H \geq 3$的整数。下界只能依赖于$H$。证明取某个绝对常数$c$时，可以达到$H^{-c\log\log H}$。（使用@prop:dliu-hermite-fractions中选取合适素数的那些分数。）
:::

::: exercise exr:dlwt-lean {level=2 lean=true}
在Mathlib中，环$\mathcal{E}$是`AddMonoidAlgebra ℂ ℂ`，而$\beta[\alpha]$是`single α β`。用Lean证明两个指数函数乘积的规则，并证明$\mathcal{E}$没有零因子。

```lean
import Mathlib.Algebra.Group.UniqueProds.VectorSpace
import Mathlib.Algebra.MonoidAlgebra.NoZeroDivisors
import Mathlib.Analysis.Complex.Basic

open AddMonoidAlgebra in
example (z w : ℂ) :
    (single z 1 * single w 1 : AddMonoidAlgebra ℂ ℂ) = single (z + w) 1 := by
  sorry

example (a b : AddMonoidAlgebra ℂ ℂ) (ha : a ≠ 0) (hb : b ≠ 0) :
    a * b ≠ 0 := by
  sorry
```
:::
