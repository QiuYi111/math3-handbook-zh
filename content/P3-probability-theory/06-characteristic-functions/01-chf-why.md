---
title: 为何需要一种新的变换
---

P1的矩母函数$M_X(t) = \mathbb{E}[e^{tX}]$把独立变量之和变成乘积，它的极限给出极限分布。但它只对轻尾分布存在。对柯西分布，当$t > 0$时，随$x \to \infty$有$e^{tx} / (1 + x^2) \to \infty$；当$t < 0$时，随$x \to -\infty$有同样的结果，所以对每个$t \ne 0$有$M_X(t) = \infty$。对数正态分布对每个$t > 0$有$M_X(t) = \infty$，右尾像$x$的幂那样下降的每个分布也如此。补救办法是用$it$代替$t$。函数$e^{itx}$的模为$1$，所以它对每个分布都有均值。

## 圆上的点

::: example ex:chf-circle (圆上的点的平均值)
用种子 $2$ 抽取指数分布的 $200$ 个值 $x_1, \ldots, x_{200}$，其均值为 $1$。对于固定的 $t$，每个值对应复平面上单位圆上的点 $e^{itx_j} = \cos t x_j + i \sin t x_j$。由于单位圆盘是凸集，它们的平均值 $\frac{1}{200} \sum_j e^{itx_j}$ 位于闭单位圆盘内。Go 程序输出：

| $t$ | $e^{itx_j}$的平均值 | 其模长 | $1/(1 - it)$ |
| --- | --- | --- | --- |
| $0.5$ | $0.8041 + 0.4083i$ | $0.9018$ | $0.8 + 0.4i$ |
| $1$ | $0.4858 + 0.5458i$ | $0.7307$ | $0.5 + 0.5i$ |
| $3$ | $0.0245 + 0.2731i$ | $0.2742$ | $0.1 + 0.3i$ |

当 $t$ 较小时，点靠近 $1$，平均值靠近圆周。当 $t$ 较大时，角度 $t x_j$ 在圆周上散开，点相互抵消，平均值趋向 $0$。最后一列是精确平均值 $\mathbb{E}[e^{itX}]$，由 @prop:chf-table 计算。有 $200$ 个值时，误差约为 $1/\sqrt{200} = 0.07$。
:::

@fig:chf-circle 画出三个 $t$ 值对应的点及其平均值。

::: figure fig:chf-circle {fig=p3-chf-circle width=1.0 panels=3}
$e^{itx_j}$ 是 $x_j$ 对应的 $200$ 个指数分布值在单位圆上的点，图中还有它们的平均值（大点）和精确值 $1/(1 - it)$（圆圈）。 (a) $t = 0.5$。 (b) $t = 1$。 (c) $t = 3$。这些值由 numpy 生成器以种子 $2$ 生成。
:::

## 复指数

我们需要复数的指数。对于$z \in \mathbb{C}$代入
$$ e^z = \sum_{k=0}^{\infty} \frac{z^k}{k!} . $$ {#eq:chf-exp-series}
级数绝对收敛，因为 $\sum_k \lvert z \rvert^k / k! = e^{\lvert z \rvert}$。对于实数 $z$，它就是 N1 中的指数函数。

::: lemma lem:chf-complex-exp (复指数)
对于复数$z, w$和实数$\theta$：

1. $e^{z + w} = e^z e^w$;
2. $e^{i\theta} = \cos \theta + i \sin \theta$，$\overline{e^{i\theta}} = e^{-i\theta}$和$\lvert e^{i\theta} \rvert = 1$；
3. 对实数$x, y$，有$e^{x + iy} = e^x (\cos y + i \sin y)$，所以$\lvert e^z \rvert = e^{\operatorname{Re} z}$；
4. 实函数$x$↦$x \mapsto e^{zx}$的导数是$z e^{zx}$。
:::

::: proof
1. 两个绝对收敛级数的柯西乘积是级数$\sum_{j + k = n} z^j w^k / (j! \, k!) = (z + w)^n / n!$，由二项式定理可得。@thm:cauchy-product的证明对复级数同样成立，且得到$e^z e^w = e^{z + w}$。
2. 将$e^{i\theta}$的级数分为偶数项和奇数项。由于$i^{2k} = (-1)^k$和$i^{2k+1} = (-1)^k i$，偶数项构成@def:cos的余弦级数，奇数项构成$i$倍的@def:sin的正弦级数。$e^{i\theta}$的共轭级数是$e^{-i\theta}$的级数。然后由第1部分得$\lvert e^{i\theta} \rvert^2 = e^{i\theta} \, \overline{e^{i\theta}} = e^{i\theta} e^{-i\theta} = e^0 = 1$。
3. 这就是把$z = x$和$w = iy$代入第1部分和第2部分所得的结果。
4. $z = a + ib$。由第3条可知，$e^{zx} = e^{ax} \cos bx + i e^{ax} \sin bx$。对实部和虚部分别求导，并以@thm:sin-cos-derivatives为依据整理项：导数为$(a + ib) e^{ax} (\cos bx + i \sin bx) = z e^{zx}$。
:::

将第1部分用于$z = i\alpha$和$w = i\beta$，可得$e^{i(\alpha + \beta)} = e^{i\alpha} e^{i\beta}$。它的实部和虚部正是@prop:elem-addition的加法公式。乘以$e^{i\theta}$，相当于把平面绕原点旋转角度$\theta$。

## 复随机变量

当复函数的实部和虚部都可积时，该函数可积，其积分按实部和虚部分别进行。

::: definition def:chf-complex-expectation (复随机变量及其期望值)
**复随机变量**是从概率空间到$\mathbb{C}$的映射$Z = U + iV$，其实部$U$和虚部$V$都是随机变量。若$\mathbb{E}\lvert Z \rvert < \infty$，则它是可积的，其均值为
$$ \mathbb{E}[Z] = \mathbb{E}[U] + i \, \mathbb{E}[V] . $$
:::

由于$\max(\lvert U \rvert, \lvert V \rvert) \le \lvert Z \rvert \le \lvert U \rvert + \lvert V \rvert$，变量$Z$可积，当且仅当$U$和$V$都可积。对于复系数，期望是线性的：$\mathbb{E}[cZ + W] = c \, \mathbb{E}[Z] + \mathbb{E}[W]$。这只需把$cZ$的实部和虚部分别展开即可验证。此外，还有$\mathbb{E}[\overline{Z}] = \overline{\mathbb{E}[Z]}$。若$Z = g(X)$，其中$X$是分布为$\mu$的随机变量，$g : \mathbb{R} \to \mathbb{C}$是博雷尔函数，那么对实部和虚部分别应用变量替换公式（@thm:pexp-change-variables），得到$\mathbb{E}[g(X)] = \int g \, d\mu$。

复数的三角不等式可以推广到期望。这个界使得每一个特征函数都落在单位圆盘内。

::: lemma lem:chf-modulus (平均值的模)
如果$Z$是可积的复随机变量，则$\lvert \mathbb{E}[Z] \rvert \le \mathbb{E}\lvert Z \rvert$。
:::

::: proof
若$\mathbb{E}[Z] = 0$，则无需证明。否则取$w = \overline{\mathbb{E}[Z]} / \lvert \mathbb{E}[Z] \rvert$，使得$\lvert w \rvert = 1$和$w \, \mathbb{E}[Z] = \lvert \mathbb{E}[Z] \rvert$。于是$\mathbb{E}[wZ] = \lvert \mathbb{E}[Z] \rvert$是实数，因而等于它的实部：
$$ \lvert \mathbb{E}[Z] \rvert = \mathbb{E}[\operatorname{Re}(wZ)] \le \mathbb{E}\lvert wZ \rvert = \mathbb{E}\lvert Z \rvert . $$
:::

在@ex:chf-circle中，模长为$1$的点的平均值，其模长为$0.2742$，在$t = 3$处取到。当且仅当这些点几乎处处指向同一方向时，@lem:chf-modulus取等号。而这对所有$t$都成立，当且仅当$X$为常数。

::: check chk:chf-why
1. 设 $X$ 以概率 $\frac12$ 取值 $0$ 和 $1$。计算 $\mathbb{E}[e^{itX}]$ 在 $t = \pi$ 和 $t = 2\pi$ 处的值。
2. 设$U$在$[0, 2\pi]$和$Z = e^{iU}$上均匀分布。计算$\mathbb{E}[Z]$和$\mathbb{E}\lvert Z \rvert$。
3. 为什么对每个随机变量$X$和每个实数$t$，$\mathbb{E}[e^{itX}]$都存在，而$\mathbb{E}[e^{tX}]$却可能不存在？
:::
