---
title: 关于因子的乘积
---

在因子下的像相同的条件下，从$X$中独立选取两个点$x$和$x'$。由此得到$X \times X$上的一个测度。本节中所有空间都是标准空间。

::: definition def:edc-relative (相对独立联合)
设$\pi : X \to Y$和$\pi' : X' \to Y$分别是两个系统到同一系统$(Y, \mathcal{C}, \nu, S)$的因子映射。设$\mu_y$和$\mu'_y$是@thm:edc-disintegration第3部分中相应条件测度。两个系统在$Y$上的**相对独立联合**是【1×X'】上的测度
$$ \lambda(W) = \int_Y (\mu_y \times \mu'_y)(W) \, d\nu(y) $$ {#eq:edc-relative}
在$X \times X'$上。对于一个系统的两个副本和$\mathcal{Y} = \pi^{-1}\mathcal{C}$，我们记作$\mu \times_{\mathcal{Y}} \mu$。
:::

对$W = A \times A'$，函数$y \mapsto \mu_y(A) \, \mu'_y(A')$可测；由π-λ定理，对每个$W$也可测。如果两个系统和$S$都可逆，则$\lambda$是@def:orn-joining意义下的联合系统。见下文第3部分，两个系统的情形见@exr:edc-common-factor。例子见@fig:edc-relative。

::: figure fig:edc-relative {fig=n16-edc-relative width=0.95 panels=2}
左图：以因子$Y$为底的一个系统，图中有三个点。条形表示$X$中各点的权重。右图：测度$\mu \times_{\mathcal{Y}} \mu$。在$Y$的每个点上有一个块，块上的测度是$\mu_y$与自身的乘积。块外测度为$0$。
:::

::: proposition prop:edc-relative (相对独立联合)
设$\pi$为因子映射，$\mathcal{Y} = \pi^{-1}\mathcal{C}$，$\lambda = \mu \times_{\mathcal{Y}} \mu$。

1. 对所有有界可测函数$f$和$g$
$$ \int f(x) \, g(x') \, d\lambda(x, x') = \int \mathbb{E}[f \mid \mathcal{Y}] \, \mathbb{E}[g \mid \mathcal{Y}] \, d\mu , $$ {#eq:edc-relative-integral}
而$\lambda$是唯一具有这一性质的测度。
2. 对$X \times X$上任意有界可测函数$H$，有$\int H \, d\lambda = \int \big( \int H(x, x') \, d\mu_x(x') \big) d\mu(x)$。
3. $\lambda$的两个边缘测度都是$\mu$。如果$T$和$S$可逆，则$T \times T$保持$\lambda$。
4. 集合$X \times_Y X = \{ (x, x') : \pi(x) = \pi(x') \}$的测度为$\lambda(X \times_Y X) = 1$。若$C \in \mathcal{Y}$，则$C \times X$与$X \times C$只相差$\lambda$的一个零测集。
:::

::: proof
*第1部分。* 由@eq:edc-relative，左边等于$\int_Y \int f \, d\mu_y \int g \, d\mu_y \, d\nu(y)$。因为$\nu = \pi_*\mu$且$\mu_x = \mu_{\pi(x)}$，这里恰等于右边。取$f = 1_A$和$g = 1_B$，就得到$\lambda$在集合$A \times B$上的值。这些集合构成生成$X \times X$的σ代数的π系，因此这些值唯一决定$\lambda$。

*第2部分。* 当$H = 1_{A \times B}$时，内层积分作为$x$的函数可测；由π-λ定理，对每个$H$也可测。因此对$X \times X$上的某个测度，右边是$H$的积分。取$H = 1_{A \times B}$时，其值为$\int 1_A \, \mathbb{E}[1_B \mid \mathcal{Y}] \, d\mu = \int \mathbb{E}[1_A \mid \mathcal{Y}] \, \mathbb{E}[1_B \mid \mathcal{Y}] \, d\mu$。所以由第1部分，该测度就是$\lambda$。

*第3部分。* 在@eq:edc-relative-integral中取$g = 1$或$f = 1$。关于不变性，由@thm:edc-factors，$\mathcal{Y}$是不变的；再由@prop:edc-equivariance可得
$$ \int f(Tx) \, g(Tx') \, d\lambda = \int \big( \mathbb{E}[f \mid \mathcal{Y}] \, \mathbb{E}[g \mid \mathcal{Y}] \big) \circ T \, d\mu = \int f(x) \, g(x') \, d\lambda . $$
所以$T \times T$保持每个集合$A \times B$的测度。用@prop:mps-pi-system。

*第4部分。* 该集合可测，因为度量空间$Y$的对角线是闭集。对几乎每个$y$，有$\mu_y(\pi^{-1}\{y\}) = 1$，所以$\mu_y \times \mu_y$赋予$X \times_Y X$测度$1$。若$C = \pi^{-1}B$且$\pi(x) = \pi(x')$，则$x \in C$当且仅当$x' \in C$。
:::

如果$T$和$S$可逆，则$\mu \times_{\mathcal{Y}} \mu$是该系统与自身的联合。由第4部分，σ代数$\mathcal{Y}$在乘积中只有一份。可逆标准系统的不变σ代数$\mathcal{Y}$在模零测集意义下由@thm:edc-factors给出因子映射。因此$\mu \times_{\mathcal{Y}} \mu$有定义。由@eq:edc-relative-integral，它只依赖于$\mathcal{Y}$，不依赖于因子映射的选取。

对$g \cdot U^n f$及其共轭应用@eq:edc-relative-integral。对有界的$f, g$和$n \in \mathbb{Z}$，得到
$$ \int \big\lvert \mathbb{E}[g \cdot U^n f \mid \mathcal{Y}] \big\rvert^2 \, d\mu = \int g(x) \, \overline{g(x')} \, f(T^n x) \, \overline{f(T^n x')} \, d\lambda(x, x') . $$ {#eq:edc-correlation}
因此，关于$(X \times X, \lambda, T \times T)$的遍历定理适用于纤维内的相关性。

::: example ex:edc-skew (关于第一个坐标的斜积)
设$\alpha$为无理数，$F(x, y) = (x + \alpha, y + x)$在$\mathbb{T}^2$上且$\pi(x, y) = x$成立。条件测度为$\delta_x \times m$。因此$\lambda$是有序对$\big( (x, y), (x, y') \big)$的分布律，其中$x, y, y'$为独立的均匀分布。在这三元组上，$F \times F$是映射$(x, y, y') \mapsto (x + \alpha, y + x, y' + x)$。函数$y - y'$是不变的。所以连接不是遍历的，尽管$F$是遍历的（@prop:uqe-tower）。对每个$c$，具有$y - y' = c$的各对构成系统$F$的一个副本，依据$(x, y, y') \mapsto (x, y)$。这些副本是$\lambda$的遍历部分。在第11章中，若$\mu \times_{\mathcal{Y}} \mu$是遍历的，则称系统为$Y$的*弱混合扩张*。因此$F$不是这样的系统。
:::

::: check chk:edc-relative
1. 设$X$有四个点，每个点的权重为$\frac14$；设$\pi$把其中两个点映到$a$，另两个点映到$b$。在$\mu \times_{\mathcal{Y}} \mu$下，$X \times X$中有多少个点具有正测度？它们的权重各是多少？
2. 哪些函数$f$满足$\int f(x) \overline{f(x')} \, d\lambda = 0$？
3. 在@ex:edc-skew中，对$f(x, y) = e^{2\pi i y}$和$g = \overline{f}$分别计算@eq:edc-correlation的两边。
:::
