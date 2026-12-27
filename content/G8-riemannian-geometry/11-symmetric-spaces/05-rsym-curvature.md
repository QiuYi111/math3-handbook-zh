---
title: 曲率由括号表示
---

本节中$(G, K)$是对称对，$M = G/K$有一个$G$保持不变的度量。我们把$T_oM$与$\mathfrak{p}$等同。每个$X \in \mathfrak{g}$给出$M$上的 Killing 场$X^*$，满足$X^*_x = \frac{d}{dt}|_{t = 0} \exp(tX)x$。值$X^*_o$是$X$在$\mathfrak{p}$中的分量。场$X^*$与$X$在$G$上的右不变场是$\pi$相关的。所以这些场反转括号：$[X^*, Y^*] = -[X, Y]^*$（@exr:lgp-right-invariant）。我们用$\operatorname{ad} X$表示映射$Z \mapsto [X, Z]$。于是$\mathrm{Ad}(\exp tX) = e^{t \operatorname{ad} X}$，因为$\mathrm{Ad}(\exp tX)$在$t = 0$处的导数是$\operatorname{ad} X$（@prop:vff-lie-derivative适用于左不变场）。

::: theorem thm:rsym-curvature (测地线与曲率)
设 $X, Y, Z \in \mathfrak{p}$。

1. 若$X \ne 0$，则$\gamma(t) = \exp(tX)o$是一条测地线，且$\exp(tX)$在$M$上的作用就是沿$\gamma$的推移$\tau_t$。
2. 在点 $o$
$$ R(X, Y)Z = -[[X, Y], Z] . $$ {#eq:rsym-curvature}
:::

对于所有$G$保持不变的度量，这个公式都相同。只有$K(X, Y) = -\langle [[X, Y], Y], X \rangle$（其中$X, Y$是标准正交的）依赖于度量。

::: proof
*第一部分。* 我们有$s_o(\exp(tX)x) = \exp(-tX)s_o(x)$，所以$s_o$把场$X^*$映到$-X^*$。它保持$\nabla$，并且在$o$处等于$-1$。因此对$v \in T_oM$，向量$\nabla_v X^*$既映到$\nabla_{-v}(-X^*) = \nabla_v X^*$，也映到$-\nabla_v X^*$。于是对$X \in \mathfrak{p}$，在$o$处有$\nabla X^* = 0$。设$c$是满足$c'(0) = X$的测地线，设$X'$是沿$c$的推移的速度场。$X^*$和$X'$都是 Killing 场，在$o$处取值$X$，导数$0$（@prop:rsym-transvection）。沿每条从$o$出发的测地线，它们都是 Jacobi 场，在$o$处的初始数据相同（@prop:jac-killing）。所以$X^* = X'$，两者的流一致：在$M$上$\exp(tX) = \tau_t$。特别地，$\exp(tX)o = \tau_t(o) = c(t)$。

*第二部分。* 设$W$是$o$附近的向量场，$X \in \mathfrak{p}$。因为$\nabla$无挠，且$\nabla X^* = 0$在$o$处成立，所以在那里有$\nabla_{X^*}W = [X^*, W]$。$Y^*$的流保持$\nabla$，所以由@prop:vff-lie-derivative，对所有场$V, W$有$[Y^*, \nabla_V W] = \nabla_{[Y^*, V]}W + \nabla_V [Y^*, W]$。我们在$o$处同时用到这两点，在那里$[X^*, Y^*] = \nabla_{X^*}Y^* - \nabla_{Y^*}X^* = 0$：
$$ \nabla_{X^*} \nabla_{Y^*} Z^* = [X^*, \nabla_{Y^*} Z^*] = \nabla_{[X^*, Y^*]}Z^* + \nabla_{Y^*}[X^*, Z^*] = [Y^*, [X^*, Z^*]] . $$
两个括号的符号变化相互抵消，所以这是$[Y, [X, Z]]^*$。交换$X$和$Y$再相减。项$\nabla_{[X^*, Y^*]}Z^*$在$o$处为$0$，所以
$$ R(X, Y)Z = [Y, [X, Z]] - [X, [Y, Z]] = -[[X, Y], Z] $$
由 Jacobi 恒等式可知，它属于$\mathfrak{p}$，依据是@eq:rsym-brackets。
:::

::: example ex:rsym-signs ($S^2$和$\mathbb{H}^2$的符号)
设$E_1, E_2, E_3$是$\mathfrak{so}(3)$的基，满足$[E_1, E_2] = E_3$及其循环形式。对于一点处的稳定化子，其李代数为$\mathbb{R}E_3$，我们有$\mathfrak{p} = \mathbb{R}E_1 + \mathbb{R}E_2$。在单位球面上，$E_1, E_2$是标准正交的，且$R(E_1, E_2)E_2 = -[E_3, E_2] = E_1$，所以$K(E_1, E_2) = 1$。对于$\mathbb{H}^2$，让$\mathrm{SL}(2, \mathbb{R})$作用在上半平面上，其中$K = \mathrm{SO}(2)$，$o = i$。这里$\sigma(g) = (g^{\mathsf{T}})^{-1}$，所以$\mathfrak{p}$由迹为$0$的对称矩阵组成。设$X = \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$和$Y = \frac{1}{2}\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。曲线$\exp(tX)i = e^t i$的速度是$1$，且$X, Y$是标准正交的。我们得到$[X, Y] = \frac{1}{2}\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$和$[[X, Y], Y] = X$。所以$R(X, Y)Y = -X$和$K(X, Y) = -1$。
:::

::: example ex:rsym-group-curvature (回到群)
在@ex:rsym-group-pair中，$\mathfrak{p}$的元素$(X, -X)$是$U$在$1$处的切向量$x = 2X$。对三个这样的元素，$-[[(X, -X), (Y, -Y)], (Z, -Z)]$是$(W, -W)$，其中$W = -[[X, Y], Z]$。用$x, y, z$表示，这就是
$$ R(x, y)z = -\tfrac{1}{4}[[x, y], z] , \qquad \langle R(x, y)y, x \rangle = \tfrac{1}{4}|[x, y]|^2 , $$
@exr:lcc-lie-group的公式。
:::

## 全测地子空间

哪些$\mathfrak{p}$的子空间与一个完全测地子流形相切？

::: definition def:rsym-triple (李三系)
子空间$\mathfrak{s} \subseteq \mathfrak{p}$称为**李三系**，如果$[[X, Y], Z] \in \mathfrak{s}$对所有$X, Y, Z \in \mathfrak{s}$成立。
:::

::: proposition prop:rsym-triple (全测地子流形)
1. 如果$N \subseteq M$是全测地子流形，且$o \in N$，那么$T_oN$是一个李三系。
2. 设$\mathfrak{s}$是一个李三系，设$\exp_o$是从$B_\rho(0)$到法球面的微分同胚。那么$S = \exp_o(\mathfrak{s} \cap B_\rho(0))$是一个全测地子流形，且$T_oS = \mathfrak{s}$。
:::

::: proof
*第一部分.* 如果 $\mathrm{II} = 0$，则 @eq:rcur-codazzi 表明 $R(X, Y)Z$ 与 $N$ 在 $X, Y, Z \in T_oN$ 处相切。

*第二部分。* 设$\mathfrak{h} = \mathfrak{s} + [\mathfrak{s}, \mathfrak{s}]$。由 Jacobi 恒等式，$[[\mathfrak{s}, \mathfrak{s}], [\mathfrak{s}, \mathfrak{s}]] \subseteq [\mathfrak{s}, \mathfrak{s}]$，所以$\mathfrak{h}$是一个李子代数。设$x = ao \in S$，其中$a = \exp X$，$X \in \mathfrak{s}$。

*$T_xS = da(\mathfrak{s})$。* 由@prop:jac-dexp，$T_xS$中的向量是沿$\exp(tX)o$的 Jacobi 场$J$在 t=1 处的值$J(1)$，其中$J(0) = 0$且$J'(0) \in \mathfrak{s}$。记$J(t) = d(\exp tX)j(t)$，其中$j(t) \in \mathfrak{p}$。$\exp tX$的导数是平移，它保持$R$。所以$j'' = -R(j, X)X = [[j, X], X]$。这个方程把$\mathfrak{s}$映到自身，所以$j$一直留在$\mathfrak{s}$中。两者的维数相等。

*切向场。* 设$Z \in \mathfrak{h}$。那么$Z^*_x = da\big((\mathrm{Ad}(a^{-1})Z)^*_o\big)$，且$\mathrm{Ad}(a^{-1})Z = e^{-\operatorname{ad} X}Z \in \mathfrak{h}$。$\mathfrak{h}$的元素在$\mathfrak{p}$中的分量属于$\mathfrak{s}$，因为$[\mathfrak{s}, \mathfrak{s}] \subseteq \mathfrak{k}$。所以$Z^*$在$S$的每一点$x$处都与$S$相切。

*测地线。* 若$M$的一条测地线在$x$处与$S$相切，它就是$a\exp(tY)o = \exp(t \, \mathrm{Ad}(a)Y)x$，其中$Y \in \mathfrak{s}$。它是经过$x$的$(\mathrm{Ad}(a)Y)^*$的积分曲线。这个场与$S$相切，所以对较小的$|t|$，测地线一直留在$S$中。因此$S$是全测地的。
:::

从$o$出发、方向属于$\mathfrak{s}$的所有测地线的并集不必是$M$的闭子集。在平坦环面$\mathbb{R}^2/\mathbb{Z}^2$中，$\mathfrak{p} = \mathbb{R}^2$里的每条直线都是李三系，而斜率为无理数的直线是稠密的。

::: check chk:rsym-curvature
1. $\mathfrak{p}$上的度量被乘以$c > 0$。$R(X, Y)Z$会发生什么变化？$K$会发生什么变化？
2. $\mathfrak{p}$是一个李代数吗？何时一个李三重系统是李子代数？
3. 在$\mathfrak{p}$中找出一个与$\mathbb{C}P^2$对应的平面，使它不是李三系。使用@eq:rcur-cpn。
:::
