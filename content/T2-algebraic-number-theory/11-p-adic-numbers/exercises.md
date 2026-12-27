---
title: 练习
---

::: exercise exr:padl-digits {level=1}
求$\frac72$在$\mathbb{Q}_5$中的各位数字。
:::

::: exercise exr:padl-sizes {level=1}
计算$\lvert 50 \rvert_5$和$\bigl\lvert \frac{3}{50} \bigr\rvert_5$。
:::

::: exercise exr:padl-squares-seven {level=1}
下列数字$2$、$3$和$5$中，哪些是$\mathbb{Q}_7$中的平方数？
:::

::: exercise exr:padl-geometric {level=1}
在$\mathbb{Q}_7$中求级数$\sum_{n \geq 0} 7^n$的和及其各位数字。
:::

::: exercise exr:padl-seventeen {level=2}
证明：对每个$k \geq 3$，同余式$x^2 \equiv 17 \pmod{2^k}$模$2^k$恰好有四个解。
:::

::: exercise exr:padl-factorials {level=2}
证明在每一个$\mathbb{Q}_p$中$\sum_{n \geq 0} n \cdot n! = -1$成立。
:::

::: exercise exr:padl-product {level=2}
证明@prop:padl-product。
:::

::: exercise exr:padl-squares {level=2}
证明@prop:padl-squares。
:::

::: exercise exr:padl-circle {level=2}
证明$x^2 + y^2 = 3$在$\mathbb{Q}_3$中无解。
:::

::: exercise exr:padl-not-isomorphic {level=2}
设$p \neq q$为素数。证明域$\mathbb{Q}_p$与$\mathbb{Q}_q$不同构。提示：找出一个整数，它只在其中一个域中是平方，在另一个域中不是。
:::

::: exercise exr:padl-periodic {level=3}
证明@prop:padl-periodic。
:::

::: exercise exr:padl-equivalent {level=3}
证明@prop:padl-equivalent的第3部分蕴含第1部分。
:::

::: exercise exr:padl-quadratic-extensions {level=3}
在$\mathbb{Q}_p$上，$\mathbb{Q}_p$的二次扩张有多少个同构类？
:::

::: exercise exr:padl-density {level=3}
设$S$为有限个素数的集合。证明$\mathbb{Z}$在$\prod_{p \in S}\mathbb{Z}_p$中是稠密的，且$\mathbb{Q}$在$\mathbb{R} \times \prod_{p \in S}\mathbb{Q}_p$中是稠密的。其中$x$表示$(x, \dots, x)$。
:::

::: exercise exr:padl-exponential {level=3}
证明级数$\sum x^n/n!$在$\mathbb{Q}_p$中收敛当且仅当$\lvert x \rvert_p < p^{-1/(p - 1)}$。
:::

::: exercise exr:padl-skolem {level=4 source=skolem1934a}
设$u_0, u_1, \dots$为整数，且对所有$m \geq 0$都有$u_{m + d} = c_1u_{m + d - 1} + \dots + c_du_m$，其中$c_1, \dots, c_d$为整数，$c_d \neq 0$成立。证明所有满足$u_m = 0$的$m$的集合是有限集与有限个形如$\{r, r + M, r + 2M, \dots\}$的集合的并。该方法源于斯科伦 [@skolem1934a]。提示：将$u_m = wA^mz$写成矩阵形式，矩阵为$A$；并选取$M$，使得$A^M$在模$p$下是单位矩阵。
:::

::: exercise exr:padl-compute {level=2 compute=true}
计算在$\mathbb{Z}_7$中与$3$同余的$x^2 = 2$的根的前$100$位数字。每个数字出现的次数是多少？
:::

::: exercise exr:padl-lean {level=2 lean=true}
利用$v_p$中的事实，证明有理数上的强三角不等式。在 Mathlib 中，$p$-进绝对值是`padicNorm`，而`padicValRat.min_le_padicValRat_add`说明：若$x + y \neq 0$，则$v_p(x + y) \geq \min(v_p(x), v_p(y))$。

```lean
import Mathlib.NumberTheory.Padics.PadicVal.Basic
import Mathlib.NumberTheory.Padics.PadicNorm

example (p : ℕ) [Fact p.Prime] (x y : ℚ) :
    padicNorm p (x + y) ≤ max (padicNorm p x) (padicNorm p y) := by
  sorry
```
:::
