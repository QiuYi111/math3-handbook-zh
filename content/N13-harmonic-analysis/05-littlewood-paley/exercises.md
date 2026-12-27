---
title: 练习
---

::: exercise exr:hlp-three-frequencies {level=1}
设$f(x) = \cos 2\pi x + \cos 6\pi x + \cos 16\pi x$在$\mathbb{T}$上，频率为$1$、$3$和$8$。求所有分块$\Delta_j f$（$j \ge 0$），以及函数$\sum_j |\Delta_j f|^2$。
:::

::: exercise exr:hlp-low-symbol {level=1}
求$\sum_{j < 3} \Delta_j$在$\xi \ne 0$上的符号。它在哪些地方等于$1$，在哪些地方等于$0$？
:::

::: exercise exr:hlp-khinchin-two {level=1}
对$p = 2$，利用$A_2 = B_2 = 1$，由$r_i r_j$的积分证明@eq:hlp-khinchin。
:::

::: exercise exr:hlp-dilation {level=1}
设$f \in L^p(\mathbb{R}^n)$和$f_2(x) = f(2x)$。由$f$的分块求$f_2$的分块，并由$Sf$求$S f_2$。
:::

::: exercise exr:hlp-fourth-moment {level=2}
设$a_1, \dots, a_N$为实数，$F = \sum_j a_j r_j$和$\sigma^2 = \sum_j a_j^2$。证明@eq:hlp-fourth-moment。由具有$p = 2$和$p = 4$的范数推导出$\lVert F \rVert_1 \ge \frac{\sigma}{\sqrt3}$。
:::

::: exercise exr:hlp-marcinkiewicz-zygmund {level=2}
证明 @prop:hlp-marcinkiewicz-zygmund。
:::

::: exercise exr:hlp-dual-square {level=2}
设 $1 < p < \infty$，且假设我们仅知道 $\lVert Sf \rVert_p \le K \lVert f \rVert_p$ 对所有 $f \in L^p(\mathbb{R}^n)$ 成立。证明 $\lVert f \rVert_{p'} \le 3K \lVert Sf \rVert_{p'}$ 对所有 $f \in L^2 \cap L^{p'}$ 成立。
:::

::: exercise exr:hlp-gradient {level=2}
设$1 \le p \le \infty$，且$f \in L^p(\mathbb{R}^n)$的频率在$|\xi| \le R$中。证明$\lVert \nabla f \rVert_p \le C R \lVert f \rVert_p$。对$\Delta_j f$，证明反方向的不等式$\lVert \Delta_j f \rVert_p \le C 2^{-j} \lVert \nabla \Delta_j f \rVert_p$。
:::

::: exercise exr:hlp-sobolev-sup {level=2}
设$s > \frac n2$和$f \in H^s(\mathbb{R}^n)$。用这些部分证明$\lVert f \rVert_\infty \le C \lVert f \rVert_{H^s}$。
:::

::: exercise exr:hlp-fs-small-p {level=3}
证明@eq:hlp-fs-weak，再证明@thm:hlp-fefferman-stein中$1 < p < r$的情形。
:::

::: exercise exr:hlp-fs-one {level=3}
对@ex:hlp-many-intervals中的函数$f_j$，证明对所有$x \in [0, 1)$有$\sum_{j=1}^N Mf_j(x) \ge \frac12 \log N$。由此推出@eq:hlp-fefferman-stein对$r = 1$及每个$p$不成立。
:::

::: exercise exr:hlp-sharp-endpoint {level=3}
设$f$是定义在$\mathbb{R}$上的施瓦茨函数，且满足$\hat f(1) \ne 0$。证明$D_0 f \notin L^1(\mathbb{R})$。因此，@thm:hlp-sharp的上界对$p = 1$不成立。证明单算子$D_0$存在弱界。
:::

::: exercise exr:hlp-weierstrass {level=3}
设$0 < \gamma < 1$和$W(x) = \sum_{j \ge 1} 2^{-j\gamma} \cos(2\pi 2^j x)$。证明$W \in C^{0,\gamma}$，且对每个$\beta > \gamma$有$W \notin C^{0,\beta}$。@thm:fwrk-nowhere的作用是什么？
:::

::: exercise exr:hlp-riesz-products {level=3}
设$(k_j)$是稀疏序列，设$\sum_j |a_j|^2 < \infty$，且$f$的和$\sum_j a_j e_{k_j}$有界。证明$\sum_j |a_j| < \infty$。将$f$与乘积$\prod_j \big( 1 + \operatorname{Re}(\varepsilon_j e_{k_j}) \big)$作内积，其中$|\varepsilon_j| = 1$，先对比值较大的序列证明。
:::

::: exercise exr:hlp-best-constant {level=4 source=haagerup1981}
证明$A_1 = \frac{1}{\sqrt2}$对实系数和复系数都是$p = 1$在@eq:hlp-khinchin中的最佳常数。设$\varepsilon \in \{1, -1\}^N$和$\varphi(\varepsilon) = |\sum_j a_j \varepsilon_j|$，并令$\varepsilon^i$是把$\varepsilon$中第$i$个符号改变后得到的。首先证明$\sum_i \varphi(\varepsilon^i) \ge (N - 2) \varphi(\varepsilon)$。
:::

::: exercise exr:hlp-arbitrary-intervals {level=4 source=rubiodefrancia1985}
设 $I_j = [j, j + 1)$ 对于 $j \in \mathbb{Z}$。

1. 证明@eq:hlp-rubio对这些区间和$2 \le p < \infty$成立。
2. 证明@eq:hlp-rubio对这些区间和$1 < p < 2$不成立。
:::

::: exercise exr:hlp-compute {level=2 compute=true}
用@alg:hlp-pieces和@alg:hlp-exponent计算函数$|\sin \pi x|^{3/4}$、$|\sin \pi x|^{3/2}$和$\sum_{j=1}^{15} 2^{-j/4} \cos(2\pi 2^j x)$的指数，并给出拟合的标准误差。在三个函数中，哪一个的指数比霍尔德类（Hölder class）提供的信息更多？
:::

::: exercise exr:hlp-lean {level=2 lean=true}
设有理数列表$a_j$，$S(u)$是$(u \pm a_1 \pm \dots \pm a_N)^4$在所有$2^N$种符号选择下的和。在 Lean 中对列表作归纳，证明
$$ S(u) = 2^N \Big( u^4 + 6 u^2 \sigma^2 + 3 \sigma^4 - 2 \sum_{j=1}^N a_j^4 \Big) , \qquad \sigma^2 = \sum_{j=1}^N a_j^2 . $$
取$u = 0$时，这等于@eq:hlp-fourth-moment。为什么归纳法需要对所有$u$成立？
:::

::: lean exr:hlp-lean
:::

## 讨论一下

- 向朋友解释：为什么改变$D_j f$中某些部分的符号，@thm:hlp-sharp中的平方函数不变；以及这说明$f$的范数有什么性质。
- 讨论：本章哪些证明本质上依赖于希尔伯特空间$\ell^2$，哪些证明可以在$\ell^r$上成立？
- 项目：录制一段简短的音频，计算它的各部分，并逐一聆听每一部分。
