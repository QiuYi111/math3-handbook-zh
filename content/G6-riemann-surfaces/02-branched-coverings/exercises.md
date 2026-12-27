---
title: 练习
---

::: exercise exr:brc-rational-degree {level=1}
设$f(z) = (z^3 - 1)/(z^2 + 1)$在$\mathbb{P}^1$上。

1. 求$\deg f$，用@prop:brc-rational-degree。
2. 求纤维 $f^{-1}(\infty)$ 及其上的重数，并验证它们的和为 $\deg f$。
:::

::: exercise exr:brc-joukowski {level=1}
设$f(z) = z + 1/z$在$\mathbb{P}^1$上。

1. 求$\deg f$，其分叉点及分支点。
2. 检查 @eq:brc-riemann-hurwitz 是否符合 $f$。
:::

::: exercise exr:brc-sextic {level=1}
设$X$为$y^2 = x^6 - 1$的表面。求$x \colon X \to \mathbb{P}^1$的分支点，$X$在$\infty$上的点，以及$X$的亏格。
:::

::: exercise exr:brc-degree-one {level=1}
1. 证明：一个紧黎曼面之间的全纯映射，若其度为$1$，则为双全纯映射。
2. 证明不存在从$\mathbb{P}^1$到环面$\mathbb{C} / \Lambda$的非常量全纯映射。
:::

::: exercise exr:brc-fibre-count {level=2}
设$f \colon X \to Y$是分支覆盖，次数为$n$。

1. 证明$q$上方的纤维有$n - \sum_{p \in f^{-1}(q)} (e_p - 1)$个点。
2. 证明每个$q \in Y$都有一个邻域$V$，使得$V$上方每个纤维的点数至少和$q$上方的纤维一样多。
:::

::: exercise exr:brc-trigonal {level=2}
设$X$为$y^3 = x^4 - 1$的表面。求$x \colon X \to \mathbb{P}^1$在$x^4 = 1$的四个根以及$\infty$上的重数，并证明$X$的亏格为$3$。
:::

::: exercise exr:brc-fermat-quotient {level=2}
设$C_d$为费马曲线$x^d + y^d = z^d$，设$G$为映射$(x : y : z) \mapsto (a x : b y : z)$的群，具有$a^d = b^d = 1$。

1. 证明$G$的阶为$d^2$，并作用于$C_d$，且$(x : y : z) \mapsto (x^d : z^d)$在其轨道上为常数。
2. 找出$C_d$中稳定子非平凡的点，并求该作用的符号。
3. 求$C_d$在@eq:brc-quotient-rh下的亏格。
:::

::: exercise exr:brc-cubic-monodromy {level=2}
设$f(z) = z^3 - 3z$在$\mathbb{P}^1$上。

1. 求$f$的分叉点，及其重数，以及它的分支点。
2. 以基点$0$为出发点，证明在两个有限分支点处的局部单值化是换位，且它们的乘积是一个$3$循环。$\sigma_\infty$是什么排列？
:::

::: exercise exr:brc-wp-prime {level=2}
设 $E = \mathbb{C}/\Lambda$，并将 $\wp'$视为一个映射 $E \to \mathbb{P}^1$。

1. 证明 $\deg \wp' = 3$，并求 $e_0$。
2. 用@eq:brc-riemann-hurwitz证明，其余分支点对总和贡献$4$，并且它们是$\wp''$的零点，零点的阶为$e_p - 1$-1。
:::

::: exercise exr:brc-equal-genus {level=2}
设$f \colon X \to Y$是亏格为$g$的紧黎曼面的分支覆盖。

1. 若$g \ge 2$，则$f$是双全纯的。
2. 若$g = 1$，则$f$无分支点。
3. 给出一个满足$g = 0$和$\deg f = 2$的映射。
:::

::: exercise exr:brc-cells {level=3}
本题另辟蹊径，以G5代替提升的三角剖分来证明@thm:brc-riemann-hurwitz。设$D_b$为围绕分支点$b \in B$的若干互不相交的闭合圆盘，如图@eq:brc-over-disc所示。

1. 设$Y'$为$Y$去掉各$D_b$的内部，且$X' = f^{-1}(Y')$。证明$f \colon X' \to Y'$是一个有$n$层的覆盖。
2. 证明 $\chi(Y') = 2 - 2h - |B|$ 和 $\chi(X') = 2 - 2g - |f^{-1}(B)|$。
3. 使用@prop:cell-covering-euler来证明@eq:brc-riemann-hurwitz。
:::

::: exercise exr:brc-plane-curve {level=3}
补充证明@prop:brc-plane-curve-genus的细节。

1. 证明可以选取$O$和坐标，使得$O \notin C$且$(1 : 0)$不是$\pi$的分支点。
2. 证明$G = F_y / z^{d-1}$是在$C$上的亚纯函数，在$(1 : 0)$的每一个点处有阶为$d - 1$的极点。
3. 证明在$C$中满足$z \ne 0$的点$p$处，$G$的阶为$e_p - 1$。
4. 说明为什么$G$的零点与极点一样多（按阶数计）。
:::

::: exercise exr:brc-genus-two {level=3}
设$X$的亏格为$2$。

1. 证明$X$的阶为素数$p$的自同构至多有$2 + 4/(p - 1)$个不动点，因而至多有$6$个。
2. 设$X$为$y^2 = x(x^4 - 1)$的曲面，并设$\varphi(x, y) = (i x, e^{\pi i / 4} y)$。证明$\varphi$是$X$的阶为$8$的自同构，且满足$\varphi^4 = \iota$。
3. 求$\langle \varphi \rangle$作用的符号，并检验@eq:brc-quotient-rh。
:::

::: exercise exr:brc-hurwitz-next {level=3}
设$G$作用在亏格为$g \ge 2$的曲面上，且$|G| < 84 (g - 1)$。证明$|G| \le 48 (g - 1)$，并求$|G| = 48 (g - 1)$和$|G| = 40 (g - 1)$时的符号。
:::

::: exercise exr:brc-hurwitz1891 {level=4 source=hurwitz1891a}
赫尔维茨通过数排列的列表，数出了$\mathbb{P}^1$的具有给定分支点的分支覆盖。

1. 设$B$为有限且非空。若分支点集恰好为$B$，则存在分支覆盖次数为$2$的覆盖当且仅当$|B|$为偶数，且该覆盖是唯一的。
2. 设$B$有四个点。数出$S_3$中乘积为$1$且生成传递群的四个对换的列表。证明在同构意义下，恰好有$4$个度为$3$的覆盖，在$B$的每个点上方恰有一个简单分支点。
3. 求这些覆叠的亏格。
:::

::: exercise exr:brc-macbeath1965 {level=4 source=macbeath1965}
赫尔维茨群是生成元为$a$和$b$、满足$a^2 = b^3 = (ab)^7 = 1$的有限群$G \ne 1$。

1. 证明赫尔维茨群等于它的换位子群。
2. 用@thm:brc-existence证明赫尔维茨群$G$作用在亏格为$1 + |G|/84$的紧黎曼面上。
3. 群$\operatorname{PSL}(2, \mathbb{F}_8)$是阶为$504$的赫尔维茨群。求其曲面的亏格。
:::

::: exercise exr:brc-compute {level=2 compute=true}
使用 Go 包`monodromy`，沿绕各自分支点的标准回路追踪$y^2 = x^5 - 1$和$x^4 + y^4 = 1$的根。报告局部单值群，检查它们的乘积为$1$，并用@alg:brc-genus计算亏格。
:::

::: exercise exr:brc-lean-klein {level=2 lean=true}
克莱因四次曲线有$168$个自同构，在商映射的三个分支点的上方分别有$84$、$56$和$24$个点，其分支指数分别为$e = 2$、$3$和$7$。在 Lean 中用`norm_num`检验黎曼-赫尔维茨计数$2 \cdot 3 - 2 = 168 \cdot (-2) + 84 \cdot 1 + 56 \cdot 2 + 24 \cdot 6$。

```lean
import Mathlib.Tactic.NormNum

example : (2 * 3 - 2 : ℤ) = 168 * (-2) + 84 * 1 + 56 * 2 + 24 * 6 := by
  sorry
```
:::
