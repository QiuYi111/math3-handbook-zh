---
title: 练习
---

::: exercise exr:prc-permutation {level=1}
设$T$是含$n$个点的集合的一个排列，并给每个点赋予测度$\frac1n$。证明集合$A$的每个点都会无限次返回$A$。求当$A = \{x\}$时$r_A$的值，并验证@eq:prc-kac。
:::

::: exercise exr:prc-doubling {level=1}
求二倍映射返回到$[0, \frac12)$的时间分布，以及它的平均值。
:::

::: exercise exr:prc-integers {level=1}
设$T(x) = x + 1$在$\mathbb{Z}$上，使用计数测度。@thm:prc-poincare的证明中哪一步不成立？对于哪些集合$A$，$A$的每个点都会无限次返回？
:::

::: exercise exr:prc-cat-square {level=1}
猫映射是遍历的，正如第 4 章所证明的。求返回到正方形$S = [0, \frac14)^2$的平均返回时间。证明经过一步后，$S$的四分之一回到$S$中。
:::

::: exercise exr:prc-soon-sharp {level=2}
对每一个$N \ge 1$，找出一个系统和一个集合$A$，满足$\mu(A) = \frac1N$和$\mu(A \cap T^{-n}A) = 0$，适用于$1 \le n < N$。
:::

::: exercise exr:prc-induced-ergodic {level=2}
设该系统是遍历的，无论是否可逆，且 $\mu(A) > 0$。证明在测度 $\mu_A$ 下，$T_A$ 是遍历的。
:::

::: exercise exr:prc-differences {level=2}
设$\mu(A) > 0$，并设$n_1 < n_2 < \cdots$为正整数。证明存在$i < j$使$\mu(A \cap T^{-(n_j - n_i)}A) > 0$成立。
:::

::: exercise exr:prc-vdw-finite {level=2}
由@thm:prc-vdw推出@cor:prc-vdw-finite。
:::

::: exercise exr:prc-colorings {level=2}
手动找出 $1, \dots, 8$ 的所有着色方案，用 R 和 B 着色，使得任一种颜色中都不存在三项等差数列。
:::

::: exercise exr:prc-waiting {level=3}
设该系统是遍历的，无论是否可逆，且 $\mu(A) > 0$。证明 $\int_X r_A \, d\mu = \frac12 \int_A r_A (r_A + 1) \, d\mu$。
:::

::: exercise exr:prc-aperiodic {level=3}
设$(X, \mathcal{B}, \mu, T)$是一个几乎无周期点的标准系统。证明@thm:prc-rokhlin的结论。首先，用可数多个集合$F_i$覆盖$X$的几乎全部，且$F_i, T^{-1}F_i, \dots, T^{-(N-1)}F_i$两两不相交。
:::

::: exercise exr:prc-conservative {level=3}
设$T$保持一个σ-有限测度$\mu$。

1. 证明$T$是保守的，当且仅当对于每一个$A$，$A$中的几乎每一个点都无限次地返回到$A$。
2. 证明@thm:prc-hopf的第 3 部分。
:::

::: exercise exr:prc-divergence {level=3}
设$T$保持一个σ-有限测度$\mu$，且设$f > 0$满足：对几乎每一个$x$，都有$\sum_{n \ge 0} f(T^n x) = \infty$。证明$T$是保守的。
:::

::: exercise exr:prc-cat-period {level=3}
该程序发现，对$N \le 300$，网格上猫映射的周期至多为$3N$。证明对每个$N \ge 2$，其周期至多为$N^2 - 1$。
:::

::: exercise exr:prc-boshernitzan {level=4 source=boshernitzan1993}
设$X$是一个度量空间，对某个$\beta > 0$（@def:haus-measure）有$\mathcal{H}^\beta(X) < \infty$，且设$T$在其博雷尔集上保持一个概率测度。证明对几乎每一个$x$都有$\liminf_{n \to \infty} n^{1/\beta} d(T^n x, x) < \infty$。用 Kac 定理处理覆盖的各个部分。
:::

::: exercise exr:prc-gallai {level=4 source=furstenbergweiss1978}
1. 设$T_1, \dots, T_l$是非空紧度量空间$X$上可交换的同胚，且$\varepsilon > 0$。证明存在$x \in X$和$n \ge 1$，使得对$1 \le j \le l$有$d(T_j^n x, x) < \varepsilon$。
2. 推导 Gallai 定理。设$F \subset \mathbb{Z}^d$有限，用$r$种颜色对$\mathbb{Z}^d$着色。则存在$a \in \mathbb{Z}^d$和$n \ge 1$，使得$a + nF$是单色的。
:::

::: exercise exr:prc-vdw-compute {level=2 compute=true}
把@alg:prc-vdw写成程序。找出$W(2, 3)$、$W(3, 3)$和$W(2, 4)$的最长着色。然后让颜色 R 避免$3$项的等差数列，颜色 B 避免$k$项的等差数列。找出最小的$N$，使得对$k = 4, 5, 6$，这在$1, \dots, N$上不可能。
:::

::: exercise exr:prc-lean {level=2 lean=true}
在 Lean 中陈述并证明：对有限集的置换$\sigma$和每个点$x$，存在$n \ge 1$使$\sigma^n x = x$。
:::

## 说一说

- 向朋友解释：为什么一段足够长的气体影片会把开头重新演一遍，以及为什么没人等它。
- 小组讨论：连续十次没有出现$000$之后，$000$就该出现了吗？
- 用纸剪出@fig:prc-kac的列，讲解 Kac 定理。
- 项目：把你自己的图片做成猫映射下的动画，并找出周期短的尺寸。
