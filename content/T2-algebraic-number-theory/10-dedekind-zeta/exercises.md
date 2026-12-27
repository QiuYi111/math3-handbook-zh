---
title: 练习
---

::: exercise exr:dzet-gauss-ten {level=1}
写出$K = \mathbb{Q}(i)$的$\zeta_K(s)$的前十个系数，并为每个出现的范数指出一个理想。
:::

::: exercise exr:dzet-eisenstein {level=1}
计算$\zeta_K(s)$在$s = 1$处的留数，其中$K = \mathbb{Q}(\sqrt{-3})$。
:::

::: exercise exr:dzet-minus-seven {level=1}
由@thm:dzet-finite-formula计算$h(-7)$。
:::

::: exercise exr:dzet-euler-five {level=1}
求$K = \mathbb{Q}(\sqrt[3]2)$在$p = 5$处$\zeta_K(s)$的因子。然后求$2$处和$7$处的因子。
:::

::: exercise exr:dzet-half-plane {level=2}
证明 @prop:dzet-half-plane。

1. 设 $\sigma = \operatorname{Re} s > 0$。证明 $\lvert m^{-s} - (m+1)^{-s}\rvert \leq \lvert s\rvert\int_m^{m+1}x^{-\sigma-1}\,dx$。
2. 用$A(m)$写出$\sum_{m=M+1}^{N}a_mm^{-s}$，在$\sigma > b$时作估计，并证明第1部分。
3. 将第1部分应用于系数$a_mm^{-s_0}$，以证明第2部分。
:::

::: exercise exr:dzet-euler {level=2}
证明 @prop:dzet-euler。将范数至多为 $X$的素理想上的乘积，与范数至多为 $X$的理想上的和进行比较。
:::

::: exercise exr:dzet-minus-163 {level=2}
设$K = \mathbb{Q}(\sqrt{-163})$。每个满足$p < 41$的素数在$K$中都是惰性的，且$h_K = 1$。写出级数$L(1, \chi_{-163})$的前十二项并求其和。为什么$\zeta_K$的留数如此之小？
:::

::: exercise exr:dzet-quadratic {level=2}
设$K$为判别式为$d$的二次域。证明$\zeta_K(s) = \zeta(s)L(s, \chi_d)$对$\operatorname{Re} s > 1$成立。
:::

::: exercise exr:dzet-disc {level=2}
设$N(t)$是$\mathbb{Z}^2$在圆盘$x^2 + y^2 \leq t^2$内的点数。证明对$t \geq 1$，有$\lvert N(t) - \pi t^2\rvert \leq 7t$。在每个点上放一个以该点为中心的单位正方形。
:::

::: exercise exr:dzet-zeta-eight {level=2}
哪些素数在$\mathbb{Q}(\zeta_8)$中完全分裂？给出最小的五个及其密度。证明其他每个奇素数恰在域$\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt2)$、$\mathbb{Q}(\sqrt{-2})$之一中分裂。
:::

::: exercise exr:dzet-half-sum {level=3}
证明@eq:dzet-half-sum对基本判别式$d < -4$成立。当$d$为奇数时，将$a\chi_d(a)$的总和以两种方式写出：一种按对$a$与$\lvert d\rvert - a$配对，另一种按对$2a$与$\lvert d\rvert - 2a$配对。当$d$为偶数时，先证明对奇数$a$有$\chi_d(a + \lvert d\rvert/2) = -\chi_d(a)$。
:::

::: exercise exr:dzet-residues {level=3}
设$p > 3$为满足$p \equiv 3 \pmod 4$的素数。证明在$0$与$p/2$之间，二次剩余的个数多于非二次剩余的个数。证明若$p \equiv 3 \pmod 8$，则该差能被$3$整除。
:::

::: exercise exr:dzet-bauer {level=3}
证明@cor:dzet-bauer。先证明：素数在复合域$KL$中完全分裂，当且仅当它在$K$和$L$中都完全分裂。
:::

::: exercise exr:dzet-no-root {level=3}
设$f \in \mathbb{Z}[x]$为首一且不可约，次数至少为$2$。证明对于无穷多个素数$p$，多项式$f$在模$p$下无根。利用@lem:dzet-degree-one及完全分裂的素数。
:::

::: exercise exr:dzet-cube-coefficients {level=3}
设 $a_m$为范数为 $m$的 $\mathbb{Z}[\sqrt[3]2]$的理想个数。求出每个素数 $p$ 和 $k \geq 0$ 对应的 $a_{p^k}$。然后计算 $a_1, \dots, a_{12}$ 和 $a_{775}$，并验证 $I_K(10) = 9$。
:::

::: exercise exr:dzet-perlis {level=4 source=perlis1977}
设$\alpha = \sqrt[8]3$和$\beta = \sqrt[8]{48} = \sqrt2\,\alpha$为正实数，设$K = \mathbb{Q}(\alpha)$和$L = \mathbb{Q}(\beta)$。

1. 证明$16$对每一个奇素数都是八次剩余。由此可得，当$p \nmid 6$时，$p$在$K$和$L$中的素因子具有相同的剩余次数。
2. 证明$K$和$L$在$3$上有一个素点，在$2$上有一个素点，所有剩余类次数均为$1$。对于$2$和$L$，设$b = \sqrt[4]3$、$M = \mathbb{Q}(b)$和$\pi = b - 1$，并证明$L = M(\sqrt u)$与$u = 2b/\pi^4 \equiv 1 + \pi \pmod{\pi^2}$。
3. 证明$\zeta_K = \zeta_L$，且$K$与$L$不同构。
:::

::: exercise exr:dzet-compute-hr {level=2 compute=true}
编写一个程序，求出$I_K(10^5)$，并由此得到$h_KR_K$的近似值，用于根域$x^3 - 2$、$x^3 - x - 1$、$x^3 + x^2 - 2x - 1$和$x^3 - x^2 - 3x - 3$。这些域的判别式分别为$-108$、$-23$、$49$和$-300$，每次对应的整数环均为$\mathbb{Z}[a]$。最后一个域是$\mathbb{Q}(\sqrt[3]{10})$的@ex:nrmd-cube-root-10。与第7章中的调节数进行比较。
:::

::: exercise exr:dzet-lean {level=2 lean=true}
在 Mathlib 中，定理`riemannZeta_residue_one`说明：对$s \to 1$，有$(s - 1)\zeta(s) \to 1$。所以$\zeta(s)$在$1$处的留数是$1$。用它来在 Lean 中证明$\zeta(s)^2$在该处有$2$阶极点。

```lean
import Mathlib.NumberTheory.LSeries.RiemannZeta

open Filter Topology in
example : Tendsto (fun s : ℂ => (s - 1) ^ 2 * riemannZeta s ^ 2)
    (𝓝[≠] 1) (𝓝 1) := by
  sorry
```
:::
