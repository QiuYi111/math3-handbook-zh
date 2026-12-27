---
title: 振动定理
---

上一节的角随着$\lambda$在$\mathbb{R}$上变化，从$0$增大到无穷大。每个高度$\beta + (k - 1)\pi$都恰好被穿过一次，每次穿过都是一个本征值。这就同时给出了本征值的存在性、它们的次序，以及每个本征函数的零点个数。

## 特征值与零点

::: theorem thm:strm-oscillation (斯图姆振动定理)
正则的斯图姆–刘维尔问题有无穷多个本征值。它们都是实数、单重的，并构成一个序列
$$ \lambda_1 < \lambda_2 < \lambda_3 < \cdots , \qquad \lambda_k \to \infty . $$
本征值$\lambda_k$是方程$\theta(b, \lambda) = \beta + (k - 1)\pi$的唯一解，属于$\lambda_k$的每个本征函数在开区间$(a, b)$内恰好有$k - 1$个零点。
:::

::: proof
由@eq:strm-eigen-angle，$\lambda$是本征值，当且仅当对某个整数$j \ge 0$有$\theta(b, \lambda) = \beta + j\pi$。由@prop:strm-pruefer-monotone，函数$\lambda \mapsto \theta(b, \lambda)$连续且严格递增，极限为$0$和$\infty$。当$k \ge 1$时，高度$\beta + (k - 1)\pi$为正，所以由介值定理，每个这样的高度恰好在唯一的$\lambda_k$处取到；又因高度递增，有$\lambda_1 < \lambda_2 < \cdots$。$\lambda_k$无界，因为对每个$\lambda$，$\theta(b, \cdot)$都是有限值。没有其他实本征值；由@thm:strm-real-orthogonal，也没有复本征值。由@prop:strm-simple，它们都是单重的。

设$y$是$\lambda_k$的本征函数，相应的角为$\theta = \theta(\cdot, \lambda_k)$。它在$(a, b)$内的零点，是满足$\theta(t) = j\pi$的点$t$，其中$j$为整数。角从$\alpha < \pi$出发，每个高度$j\pi$至多穿过一次，而且只向上穿，最终到达$\theta(b) = \beta + (k - 1)\pi$。由于$0 < \beta \le \pi$，有$(k - 1)\pi < \theta(b) \le k\pi$。所以$\theta$在$(a, b)$内穿过的高度$\pi, 2\pi, \dots, (k - 1)\pi$正好是这些高度：它在$a$之后不再穿过$0$；它到达$k\pi$当且仅当$\beta = \pi$，且此时在$t = b$到达。属于$\lambda_k$的每个本征函数都是$y$的倍数，零点也相同。
:::

定理按本征函数给本征值编号：第一个本征函数内部没有零点，第二个有一个零点，依此类推。第一个本征函数不变号，它是最低模态的形状。这种计数是斯图姆 1836 年论文的内容，他用比较定理得到了它。这里的证明用角，出自普鲁弗。

@fig:strm-eigenfunctions展示了环形鼓上的定理。半径$1$和$2$的两个圆之间的膜，边界固定，有径向模态$y(r)$，满足$(r y')' + \lambda r y = 0$和$y(1) = y(2) = 0$。作代换$t = r - 1$后，这就是问题
$$ -\big( (1 + t) y' \big)' = \lambda (1 + t) y , \qquad y(0) = y(1) = 0 , $$
满足$p = w = 1 + t$和$q = 0$。解是第 6 章中$J_0(\sqrt{\lambda} r)$和$Y_0(\sqrt{\lambda} r)$的组合，本征值还没有已知公式。@alg:strm-pruefer-shoot给出$\lambda_1 = 9.7533$、$\lambda_2 = 39.3560$、$\lambda_3 = 88.7026$和$\lambda_4 = 157.7894$。

::: figure fig:strm-eigenfunctions {fig=n4-strm-eigenfunctions width=1.0}
$-((1 + t) y')' = \lambda (1 + t) y$在$[0, 1]$上满足$y(0) = y(1) = 0$的前四个本征函数，即半径$1$和$2$之间环的径向模态，分别为$k = 1$（实线）、$2$（虚线）、$3$（点线）和$4$（点划线）。它们的加权范数为$1$，第$k$个在区间内$k - 1$个零点。它们对应的本征值为$9.7533$、$39.3560$、$88.7026$和$157.7894$。
:::

特征值接近弦的特征值，$(k\pi)^2 = 9.8696, 39.4784, 88.8264, 157.9137$。差异为$-0.116$、$-0.122$、$-0.124$、$-0.124$，且它们趋于$-\frac18$。原因是代换$u = \sqrt{1 + t} \, y$，这个代换也给出了@eq:frob-bessel-normal。它将方程转化为
$$ -u'' - \frac{1}{4 (1 + t)^2} \, u = \lambda u , \qquad u(0) = u(1) = 0 . $$
这是带有小势能$q = -\frac{1}{4 (1 + t)^2}$的弦。当$k$较大时，本征函数接近$\sqrt2 \sin k\pi t$，本征值偏移约等于势能的平均值，即$-\frac14 \int_0^1 \frac{dt}{(1 + t)^2} = -\frac18$。

## 特征值的增长

本征值增长得多快？对于长为$\ell$的弦，$\lambda_k = (k\pi / \ell)^2$。对一般问题，必须用正确的方式度量长度。引入新变量$s = \int_a^t \sqrt{w / p} \, d\tau$和新函数$u = (p w)^{1/4} y$后，方程变为$-u_{ss} + \tilde q \, u = \lambda u$，定义在长度为
$$ \ell = \int_a^b \sqrt{\frac{w(t)}{p(t)}} \, dt , $$
当$p$和$w$属于$C^2$类时。这就是@exr:strm-liouville中的刘维尔变换。再把角与常系数方程$u'' + (\lambda \pm C) u = 0$的角比较，其中$C$被$|\tilde q|$界住，就得到$\sqrt{\lambda_k}$与$k \pi / \ell$之差有界。所以
$$ \lambda_k = \Big( \frac{k \pi}{\ell} \Big)^2 \big( 1 + O(1/k) \big) , \qquad k \to \infty . $$ {#eq:strm-weyl}
这是外尔定律的一维情形，N9 对区域上的拉普拉斯算子证明了它。对@ex:strm-euler，它给出$\ell = \int_0^1 \frac{dt}{1 + t} = \ln 2$，精确的本征值是$(k\pi / \ln 2)^2 + \frac14$。对环，有$\ell = 1$。

@fig:strm-weyl用三个系数都有、且带第三类条件的问题来检验这条定律：
$$ -\big( (1 + t) y' \big)' + t \, y = \lambda y , \qquad y(0) = 0 , \quad y'(1) + y(1) = 0 . $$
这里$\ell = \int_0^1 (1 + t)^{-1/2} \, dt = 2 (\sqrt2 - 1) = 0.8284$，且在$t = 1$处的条件为$\cos\beta \, y(1) - 2 \sin\beta \, y'(1) = 0$与$\cot\beta = -2$。前几个特征值是$6.6374$、$35.7098$、$93.2728$、$179.5706$和$294.6239$。右图显示了该规律的下一项。偏差$\ell \sqrt{\lambda_k} / \pi - k$趋于$-\frac12$，而非趋于$0$。当$\lambda$较大时，导数$y'(1)$的量级为$\sqrt{\lambda}$乘以$y$，因此条件中的项$y(1)$变得越来越不重要。该条件相当于$y'(1) = 0$，而对于具有$y(0) = 0$和$y'(\ell) = 0$的弦，其特征值为$\big( (k - \frac12) \pi / \ell \big)^2$。

::: figure fig:strm-weyl {fig=n4-strm-weyl width=1.0}
$-((1 + t) y')' + t y = \lambda y$在$[0, 1]$上满足$y(0) = 0$和$y'(1) + y(1) = 0$的本征值。左图：当$k = 1, \dots, 12$时$\lambda_k$的各值（点），以及定律@eq:strm-weyl中的项$(k \pi / \ell)^2$（虚线），其中$\ell = 2(\sqrt2 - 1)$。右图：偏差$\ell \sqrt{\lambda_k} / \pi - k$，它从$k = 1$时的$-0.32$趋向$-\frac12$（虚线）。在$k = 12$时它为$-0.490$。
:::

## 两个结论

第一个本征函数在$(a, b)$内没有零点，其他每个本征函数都有一个零点。这给出了最低本征值的判别法：如果对某个$\lambda$，存在一个在$(a, b)$内没有零点的本征函数，则$\lambda = \lambda_1$。对满足$q \ge 0$、$\alpha \in [0, \frac{\pi}{2}]$和$\beta \in [\frac{\pi}{2}, \pi]$的问题，所有本征值都至少为$0$，如@exr:strm-lower-bound所示。结合振动定理，就能知道本征值在数轴上的位置。

相邻特征函数的零点交错：在$y_k$的两个连续零点之间有一个$y_{k + 1}$的零点。对于狄利克雷边界条件，端点$a$和$b$也视为零点。这由@thm:strm-comparison得出，因为$y_{k+1}$是具有较大系数$\lambda_{k+1} w - q$的方程的解。@exr:strm-interlace-modes提出了细节，@fig:strm-eigenfunctions展示了这一规律。

::: check chk:strm-oscillation
1. $(0, 1)$的第五个特征函数在环问题中有多少个零？
2. 计算$\ell$：在$[0, 1]$上解$-y'' = \lambda (1 + t)^2 y$，满足$y(0) = y(1) = 0$，并由@eq:strm-weyl预测$\lambda_{10}$。
3. 一个正规问题的特征函数在$(a, b)$内恰好有两个零点。它属于哪个特征值？
:::
