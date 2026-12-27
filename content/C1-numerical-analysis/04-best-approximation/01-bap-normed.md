---
title: 在赋范空间中的最佳逼近
---

在$[-1, 1]$上，哪条直线最接近$e^{x}$？这个问题要先说清楚怎样衡量两个函数之间的距离才有答案。@fig:bap-norms给出了三条直线的误差，每条直线分别在某一种范数下是最佳。

::: figure fig:bap-norms {fig=c1-bap-norms width=0.9}
三条直线 $p$ 的误差 $e^{x} - p(x)$ 到 $[-1, 1]$。其中第一条是最大范数意义下的最佳直线，标记为 $1.2643 + 1.1752 x$（带斜体，标注为 $\infty$）。另外两条分别是 2-范数意义下的最佳直线 $\sinh 1 + (3/e) x$（标注为 2）和 1-范数意义下的最佳直线 $1.1276 + 1.0422 x$（虚线，标注为 1）。最大误差为 $0.2788$、$0.4394$ 和 $0.5485$。点标记了第一条误差达到 $\pm 0.2788$ 的三个位置。
:::

最大范数直线使最大误差最小。最小二乘直线使误差平方的积分最小，第三条直线使$\lvert e^{x} - p \rvert$的积分最小： $0.2660$，而最小二乘直线为$0.2766$。每条直线在自己的范数下最优，在别的范数下则最差。

## C[a, b] 上的三种范数

在连续实值函数的空间$C[a, b]$中，我们使用三种范数：
$$ \lVert f \rVert_1 = \int_a^b \lvert f(x) \rvert \, dx , \qquad \lVert f \rVert_2 = \Bigl( \int_a^b f(x)^2 \, dx \Bigr)^{1/2} , \qquad \lVert f \rVert_\infty = \max_{a \le x \le b} \lvert f(x) \rvert . $$ {#eq:bap-norms}
它们都满足范数的公理（@def:rn-norm）；对 2-范数，三角不等式就是内积$\langle f, g \rangle = \int_a^b f g \, dx$的 Cauchy-Schwarz 不等式。最大范数就是 N1 中的一致范数。Cauchy-Schwarz 不等式和界估计$\lvert f \rvert \le \lVert f \rVert_\infty$给出
$$ \lVert f \rVert_1 \le \sqrt{b - a} \, \lVert f \rVert_2 \le (b - a) \lVert f \rVert_\infty . $$
反过来没有这样的不等式。反例：在长度为$\varepsilon$的区间上，高为1的帐篷函数满足$\lVert f \rVert_\infty = 1$和$\lVert f \rVert_1 = \varepsilon/2$。所以，无限维空间$C[a, b]$中的这三种范数不等价，这与@thm:norms-equivalent在$\mathbb{R}^{m}$上的情形不同。2-范数的小误差可能在某些点上造成很大的误差。

## 最佳逼近

::: definition def:bap-best (最佳逼近)
设$V$为赋范空间，设$W$是$V$的一个线性子空间，且$f \in V$。点$f$到$W$的距离为$\operatorname{dist}(f, W) = \inf_{w \in W} \lVert f - w \rVert$。满足$\lVert f - w^* \rVert = \operatorname{dist}(f, W)$的元素$w^* \in W$称为$W$到$f$的**最佳逼近元**。对于具有最大范数的$V = C[a, b]$和$W = \mathcal{P}_n$，我们写作
$$ E_n(f) = \min_{p \in \mathcal{P}_n} \lVert f - p \rVert_\infty . $$
:::

::: lean def:bap-best
:::

由于$\mathcal{P}_n \subseteq \mathcal{P}_{n + 1}$，$E_n(f)$随$n$增大而减小。由魏尔斯特拉斯逼近定理（@thm:weierstrass-approximation），对每个连续函数$f$，它趋于$0$。该定理不说明收敛速度；@sec:bap-series把收敛速度与$f$的光滑性联系起来；$E_n(f)$定义中的最小值能取到，这是下一个定理的内容。

::: theorem thm:bap-existence (最佳逼近的存在性)
设$W$是赋范空间$V$中的有限维子空间，则每个$f \in V$均可从$W$中找到最佳逼近。
:::

::: proof
设$\varphi_1, \dots, \varphi_m$是$W$的一组基，令$\nu(c) = \lVert c_1 \varphi_1 + \dots + c_m \varphi_m \rVert$表示$c \in \mathbb{R}^{m}$。由于$\varphi_i$线性无关，$\nu$是$\mathbb{R}^{m}$上的范数，所以它与欧几里得范数等价（@thm:norms-equivalent）。函数$g(c) = \lVert f - \sum c_i \varphi_i \rVert$满足$\lvert g(c) - g(d) \rvert \le \nu(c - d)$，因此连续。集合$K = \{ c : \nu(c) \le 2 \lVert f \rVert \}$是闭集，又由范数等价而有界，所以是紧集（@thm:heine-borel）。因此$g$在$K$上于某点$c^*$取得最小值。对$c \notin K$，
$$ g(c) \ge \nu(c) - \lVert f \rVert > \lVert f \rVert = g(0) \ge g(c^*) , $$
因为 $0 \in K$。所以 $c^*$在 $\mathbb{R}^{m}$上取得最小值。
:::

::: lean thm:bap-existence
:::

证明在一处使用了有限维性：有界闭集是紧集。没有它，该定理就不成立；存在闭的无限维子空间，其中某些$f$没有最近点。

## 唯一性

在内积空间中，答案是唯一的，且它是正交投影。

::: proposition prop:bap-unique-2-norm (2-范数下的唯一性)
设$V$为内积空间，$W$为有限维子空间。则每个$f \in V$在$W$中都有唯一的最佳逼近$w^*$。它是$f$在$W$上的正交投影，因此对所有$w \in W$有$\langle f - w^*, w \rangle = 0$。
:::

::: proof
设$w_1$和$w_2$为最佳逼近，满足$\lVert f - w_1 \rVert = \lVert f - w_2 \rVert = d$。$u = f - w_1$与$v = f - w_2$的平行四边形法则给出
$$ \Bigl\lVert f - \frac{w_1 + w_2}{2} \Bigr\rVert^2 = \frac{2 \lVert u \rVert^2 + 2 \lVert v \rVert^2 - \lVert u - v \rVert^2}{4} = d^2 - \frac{\lVert w_1 - w_2 \rVert^2}{4} . $$
由于$(w_1 + w_2)/2 \in W$，左边至少为$d^2$，所以$w_1 = w_2$。由Gram-Schmidt过程可知$W$具有正交归一基，因此投影存在，且由@thm:best-approximation知它比$W$中的任何其他点更接近$f$。
:::

::: lean prop:bap-unique-2-norm
:::

对于直线@fig:bap-norms，$[-1, 1]$上的条件$\langle e^{x} - a - bx, 1 \rangle = 0$和$\langle e^{x} - a - bx, x \rangle = 0$给出$2a = e - e^{-1}$和$\frac{2}{3} b = 2 e^{-1}$，所以$a = \sinh 1 = 1.1752$且$b = 3/e = 1.1036$。

在1-范数和最大范下，唯一性可能失效。在$[-1, 1]$上取$f = 1$，并取$W = \operatorname{span}\{x\}$。当$\lvert c \rvert \le 1$时，函数$1 - cx$非负，所以
$$ \lVert 1 - cx \rVert_1 = \int_{-1}^{1} (1 - cx) \, dx = 2 , $$
而当$\lvert c \rvert > 1$时，$\lvert 1 - cx \rvert$的积分大于$1 - cx$的积分，因此大于2。每一个满足$\lvert c \rvert \le 1$的$cx$都是最佳逼近。一个练习给出了最大范数下的类似例子，其中$W$相同。

问题在于$x$在区间内部变号为零。维数为$m$的子空间$W \subseteq C[a, b]$满足哈尔条件，是指每个非零的$w \in W$在$[a, b]$中至多有$m - 1$个零点。空间$\mathcal{P}_n$满足该条件，其中$m = n + 1$；而$\operatorname{span}\{x\}$在$[-1, 1]$上不满足。A. 哈尔在1918年证明：对每一个$f$，从$W$中得到的最大范数最佳逼近都是唯一的，当且仅当$W$满足哈尔条件@haar1918。对于$\mathcal{P}_n$，@sec:bap-minimax直接证明其唯一性。

::: pitfall pit:bap-not-projection
在最大范数下，最佳逼近不是投影，也不是关于$f$的线性运算：$f + g$的最佳直线不是$f$与$g$各自最佳直线的和。没有正规方程可解。@sec:bap-minimax提供了一种迭代方法。
:::

::: check chk:bap-normed
1. 计算 $\lVert x \rVert_1$、$\lVert x \rVert_2$ 和 $\lVert x \rVert_\infty$ 在 $[-1, 1]$上的值，并验证上述不等式链。
2. 为何当$W$不是有限维时，@thm:bap-existence的证明会失效？
3. 求$x^2$在$[-1, 1]$上从$\operatorname{span}\{1\}$中的2-范数最佳逼近。
:::
