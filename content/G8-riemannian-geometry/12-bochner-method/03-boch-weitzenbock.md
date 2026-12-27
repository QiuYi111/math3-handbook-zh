---
title: Weitzenböck 公式
---

具有$\Delta_H\omega = 0$的形式是闭合且余闭合的。我们希望更强的条件：它具有平行性。为此，我们将$\Delta_H$与一个零空间由平行形式构成的算子进行比较。

## 粗糙拉普拉斯算子

设$T$为一个张量场，例如一个向量场或一个形式。它的二阶协变导数是
$$ \nabla^2_{X,Y} T = \nabla_X \nabla_Y T - \nabla_{\nabla_X Y} T . $$ {#eq:boch-second}
$p$的值仅取决于$X_p$和$Y_p$。在平行于$p$的坐标系中，有$\nabla^2_{e_i,e_j}T = \nabla_{e_i}\nabla_{e_j}T$在$p$处。由于$\nabla_X Y - \nabla_Y X = [X, Y]$，
$$ \nabla^2_{X,Y} T - \nabla^2_{Y,X} T = R(X, Y) T . $$ {#eq:boch-commute}

::: definition def:boch-rough (粗糙拉普拉斯算子)
**粗糙拉普拉斯算子**是 $\nabla^*\nabla T = -\sum_i \nabla^2_{e_i,e_i} T$，对任意正交坐标系成立。
:::

关于函数 $\nabla^*\nabla f = -\Delta f$。因此所有算子在符号上一致（@fig:boch-signs）。

::: figure fig:boch-signs {fig=g8-boch-signs width=0.8}
在单位圆上的函数$f(\theta) = \cos\theta + \frac14 \cos 2\theta$，具有$\Delta f = f''$和$\Delta_H f = \nabla^*\nabla f = -f''$。在最大值$\theta = 0$处，有$\Delta f = -2$和$\Delta_H f = 2$。
:::

::: proposition prop:boch-rough (长度的平方)
对于每个张量场 $T$，满足 $|\nabla T|^2 = \sum_i |\nabla_{e_i} T|^2$，
$$ \tfrac12 \Delta |T|^2 = |\nabla T|^2 - \langle \nabla^*\nabla T, T \rangle . $$ {#eq:boch-rough}
若$M$是紧集，则$(\nabla^*\nabla T, T) = \int_M |\nabla T|^2 \, dV_g$。所以$\nabla^*\nabla T = 0$当且仅当$T$平行。
:::

::: proof
在与$p$平行的坐标系中，有$\frac12 \Delta|T|^2 = \sum_i e_i \langle \nabla_{e_i} T, T \rangle = \sum_i \langle \nabla_{e_i}\nabla_{e_i} T, T \rangle + \sum_i |\nabla_{e_i} T|^2$在$p$处成立。式@eq:boch-rough左侧的积分在紧致的$M$上为$0$。
:::

## 1-形式的公式

对于一个$1$-形式$\omega$，设$\operatorname{Ric}(\omega)$为$1$-形式$Y \mapsto \operatorname{Ric}(\omega^\sharp, Y)$。同样地，对于一个场$X$，设$\operatorname{Ric}(X)$为具有$\langle \operatorname{Ric}(X), Y \rangle = \operatorname{Ric}(X, Y)$的场。

::: theorem thm:boch-weitzenbock (韦它森博克公式)
对于每一个 $1$-形式 $\omega$
$$ \Delta_H \omega = \nabla^*\nabla \omega + \operatorname{Ric}(\omega) . $$ {#eq:boch-weitzenbock}
:::

这是**韦它森博克公式**。

::: proof
取一个与$p$平行的坐标系。在$p$处进行计算，并写出$\nabla^2_{ij} = \nabla^2_{e_i,e_j}$。由于$\delta\omega = -\sum_i (\nabla_{e_i}\omega)(e_i)$，
$$ (d\delta\omega)(e_j) = -\sum_i (\nabla^2_{ji} \omega)(e_i) . $$
由@lem:boch-d$d\omega(X, Y) = (\nabla_X\omega)(Y) - (\nabla_Y\omega)(X)$可知。所以
$$ (\delta d\omega)(e_j) = -\sum_i (\nabla_{e_i} d\omega)(e_i, e_j) = -\sum_i (\nabla^2_{ii}\omega)(e_j) + \sum_i (\nabla^2_{ij}\omega)(e_i) . $$
右边的第一个和是 $(\nabla^*\nabla\omega)(e_j)$。由 @eq:boch-commute可知，其余各项相加得 $\sum_i (R(e_i, e_j)\omega)(e_i)$。由 @eq:boch-nabla-form得 $(R(X, Y)\omega)(Z) = -\omega(R(X, Y)Z)$。利用 @prop:rcur-symmetries的对称性，可得
$$ -\sum_i \langle R(e_i, e_j) e_i, \omega^\sharp \rangle = \sum_i \langle R(e_i, e_j) \omega^\sharp, e_i \rangle = \operatorname{Ric}(e_j, \omega^\sharp) . $$ {#eq:boch-ricci-term}
:::

为检验符号，取 $dz$ 在 $S^2$ 上。我们有 $\operatorname{Hess} z = -z g$，因为线性函数在 $S^2$ 上沿每条大圆的二阶导数为 $-z$。所以 $\nabla_X dz = -z \langle X, \cdot \rangle$，且 $\nabla^*\nabla dz = \sum_i e_i(z) \, e^i = dz$。由 @ex:lcc-sphere-curvature 得 $K = 1$，因此 $\operatorname{Ric}(dz) = dz$。和为 $2 \, dz$，如 @eq:boch-dz 所示。

@eq:boch-weitzenbock的两边属于不同种类。左边是谐和形式的$0$，由拓扑提供。右边的$\nabla^*\nabla$永远非负，最后一项是曲率。

## 博chner公式

::: corollary cor:boch-formula (博chner公式)
对于每一个 $1$-形式 $\omega$
$$ \tfrac12 \Delta|\omega|^2 = |\nabla\omega|^2 - \langle \Delta_H\omega, \omega \rangle + \operatorname{Ric}(\omega^\sharp, \omega^\sharp) . $$ {#eq:boch-formula}
:::

这就是**博chner公式**。它由@eq:boch-rough和@eq:boch-weitzenbock推导得出。

::: corollary cor:boch-functions (函数的公式)
对每个函数 $f$，给定 $\nabla f = \operatorname{grad} f$，
$$ \tfrac12 \Delta|\nabla f|^2 = |\operatorname{Hess} f|^2 + \langle \nabla f, \nabla \Delta f \rangle + \operatorname{Ric}(\nabla f, \nabla f) . $$ {#eq:boch-functions}
:::

::: proof
将$\omega = df$代入@eq:boch-formula。然后$\omega^\sharp = \nabla f$，$\nabla df = \operatorname{Hess} f$，和$\Delta_H \, df = d\Delta_H f = -d\Delta f$。
:::

在$\mathbb{R}^n$中这是乘积法则和$\partial_i\partial_j = \partial_j\partial_i$。在$M$中交换两个导数会带来里奇项（@exr:boch-normal）。

::: check chk:boch-weitzenbock
1. 检查 @eq:boch-functions 在 $f = \frac12 |x|^2$ 中于 $\mathbb{R}^n$。
2. @eq:boch-weitzenbock在双曲面上说了什么，$K = -1$？
3. 一个调和$1$-形式$\omega$在具有$\operatorname{Ric} \ge 0$的流形上长度恒定，则它是平行的。
:::
