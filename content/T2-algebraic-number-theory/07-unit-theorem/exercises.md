---
title: 练习
---

::: exercise exr:unth-ranks {level=1}
求$\mathbb{Q}(\zeta_7)$、$\mathbb{Q}(\sqrt[3]2)$和$\mathbb{Q}(\sqrt2, \sqrt3)$的单位秩。
:::

::: exercise exr:unth-minus-three {level=1}
不用定理，从方程$\operatorname{N}(u) = 1$找出$\mathbb{Q}(\sqrt{-3})$的所有单位。
:::

::: exercise exr:unth-not-square {level=1}
证明在$\mathbb{Z}[\sqrt2]$中，$1 + \sqrt2$和$-(1 + \sqrt2)$都不是平方。
:::

::: exercise exr:unth-finite {level=1}
证明：只有有限多个单位的数域是$\mathbb{Q}$或虚二次域。
:::

::: exercise exr:unth-fundamental {level=2}
证明@cor:unth-fundamental。
:::

::: exercise exr:unth-regulator {level=2}
证明@prop:unth-regulator。第1、3部分提示：把行$(1, \dots, 1)/\sqrt{r+1}$附加到$M$上，再把所有列都加到其中一列上。
:::

::: exercise exr:unth-minus-23 {level=2}
设$a = 1.324\ldots$是方程$x^3 - x - 1$的实根，并设$K = \mathbb{Q}(a)$。

1. 证明$d_K = -23$，并把单位$a^2 - 1$写成$a$的幂。
2. 设$\varepsilon$是单位，满足$1 < \varepsilon \leq a$，其特征多项式为$g = x^3 - sx^2 + tx - 1$。证明$s \geq 0$和$t \leq s - 1$。利用$a^3 = a + 1$计算$g(a)$，并推出$\varepsilon = a$。
:::

::: exercise exr:unth-sqrt-ten {level=2}
证明$\mathbb{Q}(\sqrt{10})$的调整子为$\log(3 + \sqrt{10})$。
:::

::: exercise exr:unth-gauss-s-units {level=2}
设$K = \mathbb{Q}(i)$，令$S$由$2$和$5$上的素理想组成。求$S$-单位群的秩和生成元。用所求生成元表示$\frac{3 + i}{10}$。
:::

::: exercise exr:unth-finite-index {level=2}
设$r \geq 1$，设$\eta_1, \dots, \eta_r$是$K$的单位，其对数向量$\operatorname{Log}_K(\eta_i)$线性无关。证明$\mu_K\langle\eta_1, \dots, \eta_r\rangle$在$\mathcal{O}_K^{\times}$中的指数有限，并证明@eq:unth-index。
:::

::: exercise exr:unth-artin {level=3}
证明 @lem:unth-artin。设 $x = \sqrt u$，设 $x^{-1}e^{\pm i\varphi}$为 $u$的其他共轭，令 $c = \cos\varphi$和 $2\xi = x^3 + x^{-3}$。

1. 证明$\mathbb{Z}[u]$在$\mathcal{O}_K$中的指数有限，并且$\lvert\operatorname{disc}\mathbb{Z}[u]\rvert = 16(1 - c^2)(\xi - c)^2$。
2. 证明这个关于$c \in [-1, 1]$的函数在$2c^2 - \xi c - 1$的零点$c_0 \in (-\frac12, 0)$处取得最大值，且最大值为$16(\xi^2 + 1 - c_0^2 - c_0^4)$。
3. 证明$c_0 < -\frac1{2x^3}$，并完成证明。
:::

::: exercise exr:unth-cm {level=3}
证明@prop:unth-cm。第2部分：求$u \mapsto u/\bar u$在$\mathcal{O}_K^{\times}$上的核，以及$\mu_KE^+$的像。
:::

::: exercise exr:unth-cyclic-cubic {level=3}
设$K$是$\mathbb{Q}$上的三次伽罗瓦扩张，$\sigma$生成其伽罗瓦群，$u \neq \pm1$是单位。证明$\operatorname{Log}_K(u)$和$\operatorname{Log}_K(\sigma(u))$线性无关。因此，$u$和它的另一个共轭，连同$-1$，生成单位中的一个有限指数子群。举例说明该命题对实二次域的单位不成立。
:::

::: exercise exr:unth-zeta-8 {level=3}
设$K = \mathbb{Q}(\sqrt2, i)$。判断指数$[\mathcal{O}_K^{\times} : \mu_K\mathcal{O}_{K^+}^{\times}]$是$1$还是$2$，并求$R_K$。提示：$K = \mathbb{Q}(\zeta_8)$。把一个单位与$\lambda = 1 - \zeta_8$比较，它的范数为$2$。
:::

::: exercise exr:unth-two-three {level=3}
证明@prop:unth-two-three。
:::

::: exercise exr:unth-remak {level=4 source=remak1952}
Remak证明了：对每个不是CM域的数域，$\lvert d_K\rvert$由$R_K$和次数$n$的函数所界定[@remak1952]。因此，调整子有一个随判别式增长的下界。证明以下各题。

1. 对实二次域$d_K \leq 4\cosh^2R_K$。哪些域中取等号？
2. 对满足$d_K < 0$的三次域，有$\lvert d_K\rvert < 4e^{3R_K} + 24$。
3. 对次数为$4$的CM域，没有这样的界：对奇素数$q$，域$\mathbb{Q}(\sqrt2, \sqrt{-q})$至多有两个不同的调整子，但它们的判别式没有界。
:::

::: exercise exr:unth-pure-table {level=2 compute=true}
对$2 \leq m \leq 30$中所有无立方因子的$m$，求$\mathbb{Q}(\sqrt[3]m)$的基本单位和调整子。哪个$m$的调整子最小？哪个最大？对哪些$m$，界$\varepsilon \leq A_K^2$可以直接证明该单位是基本单位？对$m = 29$，@alg:unth-cubic中的搜索太慢。这时，把实坐标按$e^{-s}$、复坐标按$e^{s/2}$拉伸之后，约化格$j_K(\mathcal{O}_K)$的一组基，其中$s$逐渐增大。
:::

::: exercise exr:unth-lean {level=2 lean=true}
证明每一个幂 $(1 + \sqrt2)^k$ 以 $k \in \mathbb{N}$ 为指数都是 $\mathbb{Z}[\sqrt2]$ 的单位。在 Mathlib 中，该环记为 `ℤ√2`，而 `⟨1, 1⟩` 是元素 $1 + \sqrt2$。

```lean
import Mathlib.NumberTheory.Zsqrtd.Basic

example (k : ℕ) : IsUnit ((⟨1, 1⟩ : ℤ√2) ^ k) := by
  sorry
```
:::
