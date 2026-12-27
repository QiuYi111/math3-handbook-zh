---
title: 轨道与用分数逼近
---

一个实数$\alpha$用分数$p/q$逼近的程度能有多好？一个较好的度量是$q\,|q\alpha - p| = q^2\,|\alpha - p/q|$。设$\lVert x \rVert$为实数$x$到最近整数的距离，并令
$$ c(\alpha) = \inf_{q \ge 1} q\,\lVert q\alpha \rVert . $$ {#eq:mahl-bad}
如果实数$\alpha$满足$c(\alpha) > 0$，则称它*难以逼近*。有理数有$c(\alpha) = 0$，因为对它的分母$q$有$\lVert q\alpha \rVert = 0$。本节把问题转化为关于$X_2$中轨道的问题。设
$$ \Lambda_\alpha = \begin{pmatrix} 1 & \alpha \\ 0 & 1 \end{pmatrix}\mathbb{Z}^2 = \{ (q\alpha - p, \, q) : p, q \in \mathbb{Z} \} , \qquad g_t = \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} . $$ {#eq:mahl-alpha-lattice}
当$t$增大时，矩阵$g_t$使第一个坐标（即分数的误差）变长，使第二个坐标（即分母）变短。一个好的分数$p/q$是在某一时刻较短的向量。

::: proposition prop:mahl-dirichlet (狄利克雷定理)
对每个无理数$\alpha$，都存在无穷多个$q \ge 1$满足$q\,\lVert q\alpha \rVert \le 1/\sqrt3$。
:::

::: proof
设$t > 1$。由@cor:mahl-hermite，格$g_t\Lambda_\alpha$有一个非零向量$(e^tx, e^{-t}q)$，满足$x = q\alpha - p$和$e^{2t}x^2 + e^{-2t}q^2 \le 2/\sqrt3$。若$q = 0$，则$|x| \ge 1$，这与$e^2 > 2/\sqrt3$矛盾。所以可以取$q \ge 1$。由算术平均与几何平均的不等式，有$2q|x| \le 2/\sqrt3$。此外，$0 < |x| < 2e^{-t}$。当$t$很大时，这个$|x|$比任意有限多个$q'$的个数$\lVert q'\alpha \rVert$都小。因此我们不断找到新的$q$。
:::

::: lean prop:mahl-dirichlet
:::

::: theorem thm:mahl-dani (有界轨道) {lean="none: not in Mathlib"}
设$\alpha$为一个实数。

1. $\inf_{t \ge 0} \ell(g_t\Lambda_\alpha) = \sqrt{2c(\alpha)}$.
2. 轨道$\{ g_t\Lambda_\alpha : t \ge 0 \}$在$X_2$中有紧闭包，当且仅当$\alpha$是难以逼近的。
3. 若$\alpha$是有理数，则当$t \to \infty$时$\ell(g_t\Lambda_\alpha) \to 0$。若$\alpha$是无理数，则对任意大的$t$都有$\ell(g_t\Lambda_\alpha) \ge 1$。
:::

::: proof
1\. 设$v = (x, q) \in \Lambda_\alpha$为非零向量，并设$q \ge 0$。当$q = 0$时，有$|g_tv| \ge e^t \ge 1$。当$q \ge 1$时，有$|x| \ge \lVert q\alpha \rVert$且
$$ |g_tv|^2 = e^{2t}x^2 + e^{-2t}q^2 \ge 2q|x| \ge 2c(\alpha) . $$ {#eq:mahl-am-gm}
还有$2c(\alpha) \le 2\lVert \alpha \rVert \le 1$。所以当$t \ge 0$时$\ell(g_t\Lambda_\alpha)^2 \ge 2c(\alpha)$。

反过来，设$q \ge 1$，并选取$p$满足$|x| = \lVert q\alpha \rVert$。若$x = 0$，则$|g_tv| = e^{-t}q \to 0$且$c(\alpha) = 0$。若$x \ne 0$，则$|x| \le \frac12 < q$，因此存在$t > 0$满足$e^{2t} = q/|x|$。对这个$t$，@eq:mahl-am-gm中的第一个不等式取等号，且$|g_tv|^2 = 2q\,\lVert q\alpha \rVert$。对$q$取下确界，得到第1部分。

2\. 由@thm:mahl-mahler，闭包是紧的，当且仅当第1部分中的下确界为正。

3\. 第一句是第1部分中$x = 0$的情形。设$\alpha$是无理数。$\Lambda_\alpha$中没有非零向量满足$x = 0$，因此对每个这样的向量都有$|g_tv| \to \infty$。所以最短向量必须反复变化。在变化的那一刻，两个线性无关的向量$v, w$都是最短的，所以$\ell(g_t\Lambda_\alpha)^2 = |g_tv||g_tw| \ge |\det(v, w)| \ge 1$。
:::

第2部分归功于达尼@dani1985，他处理的是矩阵而不是数$\alpha$。通俗地说，对$\alpha$的逼近是轨道进入尖点的一次游走，而$q\,\lVert q\alpha \rVert$较小的分数对应一次游走。

::: example ex:mahl-golden (黄金数)
设$\varphi = \frac{1 + \sqrt5}{2}$，并设$p$为最接近$q\varphi$的整数，满足$x = q\varphi - p$。整数$p^2 - pq - q^2 = (p - q\varphi)(p + q/\varphi)$不为$0$。由于$\varphi + 1/\varphi = \sqrt5$，第二个因子是$q\sqrt5 - x$。所以
$$ q|x| \ge \frac{q}{q\sqrt5 + |x|} \ge \frac{1}{\sqrt5 + 1/(2q)} . $$ {#eq:mahl-golden}
对$q \ge 2$，这个值至少为$0.402$。对$q = 1$，有$\lVert \varphi \rVert = 2 - \varphi = \varphi^{-2} \approx 0.382$，它更小。因此$c(\varphi) = \varphi^{-2}$，整个轨道上最短向量的长度为$\sqrt2/\varphi \approx 0.8740$。轨道在$t = \log\varphi \approx 0.481$处取得这个长度，对应的分数是$2/1$。
:::

::: example ex:mahl-pi (数$\pi$与一个有理数)
对$\alpha = \pi$，分数$\frac{22}{7}$给出$2 \cdot 7 \cdot |7\pi - 22| \approx 0.1239$，所以轨道在时刻$t = 3.34$有一个长度为$0.3520$的向量。分数$\frac{355}{113}$在时刻$t = 7.57$给出一个长度为$0.0825$的向量。这是两次进入尖点的游走（@fig:mahl-dani）。由@eq:mahl-short，随机格只有以概率$0.0065$才有这样短的向量。

对$\alpha = \frac27$，满足$q = 7$和$x = 0$的向量长度为$7e^{-t}$。轨道进入尖点后不再返回。
:::

::: figure fig:mahl-dani {fig=g12-mahl-dani width=0.95}
三个数$\alpha$所对应的$g_t\Lambda_\alpha$的最短向量长度。对黄金数，它保持在$0.874$之上（虚线）。对$\pi$，分数$22/7$和$355/113$给出两个低谷。对$2/7$，长度趋于$0$。
:::

这幅图不能确定$\pi$是否难以逼近，因为它只显示了轨道的一部分。像$\sqrt2$这样的二次无理数是难以逼近的，原因是其轨道是紧的（@exr:mahl-quadratic）。

::: check chk:mahl-dani
1. 计算$\ell(\Lambda_{1/2})$，并求当$t \to \infty$时$e^t\,\ell(g_t\Lambda_{1/2})$的极限。
2. 证明$\alpha$难以逼近，当且仅当$\alpha + 1$难以逼近，并且此时$c(\alpha + 1) = c(\alpha)$。
3. 为什么$t \to -\infty$的轨道不能提供关于$\alpha$的信息？
:::
