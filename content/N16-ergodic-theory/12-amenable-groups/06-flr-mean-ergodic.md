---
title: 均值遍历定理
---

冯·诺依曼定理（@thm:bkh-von-neumann）需要关于平均值的一个事实：时间推进一步，平均值变化很小。Følner序列按定义就具有这一性质。

::: theorem thm:flr-mean-ergodic (可驯群的平均遍历定理)
设$\Gamma$作用在概率空间$(X, \mathcal{B}, \mu)$上，并保持$\mu$。设$(F_n)$是$\Gamma$的Følner序列。

1. 如果 $f \in L^2(\mu)$，那么 $\lVert A_{F_n}f - \mathbb{E}[f \mid \mathcal{I}_\Gamma] \rVert_2 \to 0$。
2. 如果 $f \in L^1(\mu)$，那么 $\lVert A_{F_n}f - \mathbb{E}[f \mid \mathcal{I}_\Gamma] \rVert_1 \to 0$。
:::

::: proof
*第一部分.* 映射 $V_hf = f \circ T_h$ 是保持标量积的 $L^2$ 上的线性双射。设 $M$ 是由满足 $u \in L^2$ 和 $h \in \Gamma$ 的函数 $V_hu - u$ 张成的空间。我们有 $\langle f, V_hu - u \rangle = \langle V_h^{-1}f - f, u \rangle$。因此，$f$ 与 $M$ 正交，当且仅当对所有 $h$ 都有 $f \circ T_{h^{-1}} = f$。由 @lem:flr-invariant 可知，在零测集意义下，这些 $f$ 构成 $L^2(\mathcal{I}_\Gamma)$。由 @thm:hilb-decomposition 和 @prop:hilb-perp-perp，每个 $f \in L^2$ 都可以写成 $f = f_1 + f_2$ 与 $f_1 \in L^2(\mathcal{I}_\Gamma)$ 之和，其中后者满足 $f_2 \in \overline{M}$。由 @thm:cexp-l2-projection 得 $f_1 = \mathbb{E}[f \mid \mathcal{I}_\Gamma]$。

我们几乎处处有 $A_{F_n}f_1 = f_1$。对于另一部分，由 @eq:flr-average 得 $\lVert A_{F_n}(V_hu - u) \rVert_2 \le \lVert u \rVert_2 \cdot \lvert hF_n \triangle F_n \rvert / \lvert F_n \rvert \to 0$。因此，对每个 $v \in M$ 有 $A_{F_n}v \to 0$。由于 $\lVert A_{F_n}v \rVert_2 \le \lVert v \rVert_2$，这可推广到 $M$ 的闭包，且 $A_{F_n}f_2 \to 0$。

*第二部分.* 设 $\varepsilon > 0$，选取 $g \in L^2$ 使得 $\lVert f - g \rVert_1 < \varepsilon$。无论是 $A_{F_n}$ 还是条件期望，都不会增大 $L^1$ 的范数（@prop:cexp-contraction）。因此 $\lVert A_{F_n}f - \mathbb{E}[f \mid \mathcal{I}_\Gamma] \rVert_1 \le 2\varepsilon + \lVert A_{F_n}g - \mathbb{E}[g \mid \mathcal{I}_\Gamma] \rVert_1$。最后的范数不超过 $L^2$ 的范数，而它趋于 $0$。
:::

该极限与 Følner 序列无关。对于 $\mathbb{Z}$，只要 $l_n \to \infty$，区间 $[c_n, c_n + l_n)$ 不论起点 $c_n$ 如何选取，定理都成立。对于两个可交换的映射，它给出平均值 @eq:flr-square-average 的极限。

::: example ex:flr-coloring (平面的着色)
用公平硬币把 $\mathbb{Z}^2$ 中每个点染成黑色或白色：若点 $0$ 为黑色，令 $f(x) = 1$；否则令 $f(x) = 0$。该平移是遍历的（@prop:flr-bernoulli）。因此，正方形 $[0, n)^2$ 中黑点的比例在 $L^2$ 中趋于 $\frac12$。由于各点相互独立，其标准差为 $\frac{1}{2n}$。在一次计算出的染色中，当 $n = 8$、$64$ 和 $1024$ 时，黑点比例分别为 $0.4531$、$0.5078$ 和 $0.4998$（@fig:flr-average）。
:::

::: figure fig:flr-average {fig=n16-flr-average width=0.95 panels=2}
左图：一个随机染色的 $[0, 32)^2$，其中有边长分别为 $4$、$8$ 和 $16$ 的正方形。右图：同一染色中，当 $n = 4, 8, \dots, 1024$ 时 $[0, n)^2$ 内黑点的比例。灰色带表示 $\frac12 \pm \frac1n$，即两倍标准差。
:::

该定理并不是说，某一次染色的平均值会收敛。

::: check chk:flr-mean-ergodic
1. 设 $\Gamma$ 有限，且 $F_n = \Gamma$。定理有什么结论？
2. 兰兰的证明在对 $f \circ T_g^{-1}$ 取 $F_n$ 上的平均值时，会在哪里失败？对哪些群，这没有区别？
:::
