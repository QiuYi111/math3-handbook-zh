---
title: 练习
---

::: exercise exr:dcfr-matrix-product {level=1}
将$[2; 3, 4]$表示为三个矩阵的乘积。从乘积中读出其值及其前一个收敛值。
:::

::: exercise exr:dcfr-root-three {level=1}
计算$\sqrt3$的近似常数。
:::

::: exercise exr:dcfr-neighbors {level=1}
求$(1, 5, 13)$在马尔可夫三元组树中的三个邻居。
:::

::: exercise exr:dcfr-seven-points {level=1}
求$\xi = \sqrt2 - 1$和$N = 7$时各条弧的长度，以及每种长度出现的次数。
:::

::: exercise exr:dcfr-hurwitz {level=2}
设$S_n = x_{n+1} + q_{n-1}/q_n$。证明：在相邻的三个数$S_{n-1}, S_n, S_{n+1}$中，只要有$n \geq 1$，就至少有一个大于$\sqrt5$。再由此推出$1/k(\xi) \geq \sqrt5$。
:::

::: exercise exr:dcfr-negative {level=2}
证明$\xi$与$-\xi$等价，并求出由$\xi$的部分商确定$-\xi$的部分商。
:::

::: exercise exr:dcfr-root-thirteen {level=2}
证明拉格朗日谱包含 $\sqrt{13}$。
:::

::: exercise exr:dcfr-coprime {level=2}
证明马克劳夫三元组中的两个成员没有大于$1$的公因数。
:::

::: exercise exr:dcfr-edges {level=2}
设$F_n$为斐波那契数，设$P_0 = 0$、$P_1 = 1$、$P_{n+1} = 2P_n + P_{n-1}$。证明$(1, F_{2n-1}, F_{2n+1})$和$(2, P_{2n-1}, P_{2n+1})$是$n \geq 1$的马尔可夫三元组（不计顺序）。
:::

::: exercise exr:dcfr-first-integral {level=2}
计算$A_1$和$A_2$中的@eq:dcfr-integrals。由$A_2$推得$\frac{19}{7} < e < 2.7265$。
:::

::: exercise exr:dcfr-square {level=2}
设$\xi^2$为无理数。证明$\mu(\xi) \leq 2\mu(\xi^2)$。
:::

::: exercise exr:dcfr-moebius {level=2}
设$\xi$为无理数，设$a, b, c, d$为整数，且满足$ad - bc \neq 0$。证明$\frac{a\xi+b}{c\xi+d}$的无理性指数为$\xi$。
:::

::: exercise exr:dcfr-e-quotient {level=2}
证明 $\frac{e+1}{e-1} = [2; 6, 10, 14, \dots]$。首先从 @eq:dcfr-e-recurrences 推导出 $A_{n+1} = (4n+2)A_n + A_{n-1}$。
:::

::: exercise exr:dcfr-third {level=3}
证明拉格朗日谱的第三个元素是$\sqrt{221}/5$，且它仅属于等价于$[\overline{2; 2, 1, 1}]$的数。
:::

::: exercise exr:dcfr-uncountable {level=3}
证明有不可数多个数具有逼近常数$\frac13$。用越来越长的$1$段分隔$2, 2$块。
:::

::: exercise exr:dcfr-prime-power {level=4 source=zhang2007}
设$m = p^n$为一个马尔可夫数，其具有素数$p$和$n \geq 1$。证明$m$是恰好一个马尔可夫三元组中的最大项。对于两个三元组$(a, b, m)$和$(a', b', m)$，考察$(ab')^2 - (a'b)^2$和$(aa')^2 - (bb')^2$对$m^2$的模。
:::

::: exercise exr:dcfr-table {level=2 compute=true}
列出满足@prop:dcfr-period的非平方数$d \leq 50$对应的表格$1/k(\sqrt d)$。猜测一个公式并加以证明。
:::

::: exercise exr:dcfr-lean {level=2 lean=true}
在 Lean 中证明马尔可夫三元组树的下降步骤。

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring

example (x y z : ℤ) (hx : 0 < x) (hxy : x < y) (hyz : y < z)
    (h : x ^ 2 + y ^ 2 + z ^ 2 = 3 * x * y * z) :
    x ^ 2 + y ^ 2 + (3 * x * y - z) ^ 2 = 3 * x * y * (3 * x * y - z) ∧
      0 < 3 * x * y - z ∧ 3 * x * y - z < y := by
  sorry
```
:::
