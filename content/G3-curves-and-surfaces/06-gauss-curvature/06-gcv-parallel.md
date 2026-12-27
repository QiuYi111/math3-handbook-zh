---
title: 平行曲面
---

沿其法线方向将表面的每个点移动相同的距离$t$，这些点构成一个与原表面平行的新表面，如同厚度为$t$的漆层表面。该新表面的面积和漆层体积是$t$的多项式，其系数分别为面积、总平均曲率和总高斯曲率。这赋予了平均曲率独立的意义。

## 平行曲面的曲率

::: definition def:gcv-parallel-surface (平行曲面)
设$S$是带单位法向量$\mathbf{N}$的定向曲面，$t$是一个数。曲面$S$在距离$t$处的**平行曲面**是由点$\mathbf{p} + t\,\mathbf{N}(\mathbf{p})$（其中$\mathbf{p} \in S$）组成的集合$S^t$。曲面$S$上的一个坐标图$\mathbf{x}$给出映射$\mathbf{x}^t = \mathbf{x} + t\,\mathbf{N}$。
:::

::: lean def:gcv-parallel-surface
:::

::: proposition prop:gcv-parallel (平行曲面的曲率) {lean="none: this library has only the area formula at one point, not the curvatures of the parallel surface"}
在法向量取为坐标图法向量的坐标图中，
$$ \mathbf{x}^t_u \times \mathbf{x}^t_v = \big( 1 - 2Ht + Kt^2 \big)\, \mathbf{x}_u \times \mathbf{x}_v . $$ {#eq:gcv-parallel-area}
在$1 - 2Ht + Kt^2 > 0$时，映射$\mathbf{x}^t$是正则的，它在$\mathbf{x}^t(u, v)$处的坐标图法向量是$\mathbf{N}(u, v)$，主曲率沿相同的主方向为$k_i/(1 - tk_i)$。因此
$$ K^t = \frac{K}{1 - 2Ht + Kt^2} , \qquad H^t = \frac{H - Kt}{1 - 2Ht + Kt^2} . $$ {#eq:gcv-parallel}
:::

::: proof
由于$\mathbf{N}_u = -W\mathbf{x}_u$，我们有$\mathbf{x}^t_u = (I - tW)\,\mathbf{x}_u$和$\mathbf{x}^t_v = (I - tW)\,\mathbf{x}_v$，其中$I$是$T_{\mathbf{p}}S$上的恒等变换。如同@lem:gcv-normal-cross的证明，它们的叉积是$\det(I - tW)\,\mathbf{x}_u \times \mathbf{x}_v$。在由主方向构成的基下，$\det(I - tW) = (1 - tk_1)(1 - tk_2) = 1 - 2Ht + Kt^2$。

当这个因子为正时，$\mathbf{x}^t_u$和$\mathbf{x}^t_v$都在$T_{\mathbf{p}}S$中，它们的叉积是$\mathbf{N}$的正倍数。因此，$\mathbf{x}^t$的坐标图法向量是$\mathbf{N}$，其导数为$\mathbf{N}_u = -W\mathbf{x}_u = -W(I - tW)^{-1}\mathbf{x}^t_u$，对$v$也有同样的结论。所以，$\mathbf{x}^t$的形状算子是$W(I - tW)^{-1}$。若$\mathbf{e}_i$是$W$的一个主方向，则它是该算子的特征向量，对应特征值为$k_i/(1 - tk_i)$。于是$K^t = k_1k_2/((1 - tk_1)(1 - tk_2))$，并且
$$ H^t = \frac{1}{2}\Big( \frac{k_1}{1 - tk_1} + \frac{k_2}{1 - tk_2} \Big) = \frac{k_1 + k_2 - 2tk_1k_2}{2(1 - tk_1)(1 - tk_2)} = \frac{H - Kt}{1 - 2Ht + Kt^2} . $$
:::

对于半径为$r$、取向外法向量的球面，$k_i = -1/r$，其平行曲面满足$k_i/(1 - tk_i) = -1/(r + t)$。它是半径为$r + t$的球面。

因子$1 - tk_i$在$t = 1/k_i$处为零，该点是主曲率中心$\mathbf{p} + \mathbf{N}/k_i$。所有这些中心构成$S$的焦点集；平行曲面与焦点集相交之处会出现奇点。平面中也有同样的现象：设曲线$\boldsymbol{\alpha}$有单位法向量$\mathbf{n}$，其有向曲率为$\kappa$，则$(\boldsymbol{\alpha} + t\mathbf{n})' = (1 - t\kappa)\,\boldsymbol{\alpha}'$；如@fig:gcv-parallel所示，它的平行曲线在它的渐屈线上形成尖点。

::: figure fig:gcv-parallel {fig=g3-gcv-parallel width=0.62}
半轴为$2$和$1.4$的椭圆（粗线），沿内法向距离$-0.5$、$0.5$和$1.7$处的平行曲线（细线），以及它的渐屈线，即曲率中心的轨迹（虚线）。距离为$1.7$的曲线在渐屈线上有四个尖点；这些尖点处$1 - t\kappa = 0$。
:::

## 施泰纳公式

对于一个紧致曲面，小距离处的平行曲面是正则的且不会自交。

::: lemma lem:gcv-tube (小平行曲面)
设$S$为一个紧致定向曲面。存在一个$\varepsilon > 0$，使得$1 - 2Hs + Ks^2 > 0$在$S$上对$\lvert s \rvert < \varepsilon$成立，且映射$(\mathbf{p}, s) \mapsto \mathbf{p} + s\,\mathbf{N}(\mathbf{p})$在$S \times (-\varepsilon, \varepsilon)$上是一一对应的。
:::

::: proof
由@prop:gcv-principal-from-kh可知，主曲率是连续的，所以在$S$上有界，界为某个数$k$。当$\lvert s \rvert < 1/(2k)$时，两个因子$1 - sk_i$均为正。

假设没有$\varepsilon$使映射是一对一的。那么对于每一个$n$，都存在成对的$(\mathbf{p}_n, s_n) \ne (\mathbf{q}_n, \sigma_n)$，使得$\lvert s_n \rvert, \lvert \sigma_n \rvert < 1/n$且像相同。由@thm:bolzano-weierstrass-rn可假设$\mathbf{p}_n \to \mathbf{p}$和$\mathbf{q}_n \to \mathbf{q}$。由于$\lVert \mathbf{p}_n - \mathbf{q}_n \rVert \le \lvert s_n \rvert + \lvert \sigma_n \rvert$，有$\mathbf{p} = \mathbf{q}$。设$\mathbf{x}$是关于$\mathbf{p} = \mathbf{x}(u_0, v_0)$的一个坐标图。映射$\mathbf{G}(u, v, s) = \mathbf{x}(u, v) + s\,\mathbf{N}(u, v)$在$(u_0, v_0, 0)$处的雅可比矩阵的列是$\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$，它们是线性无关的。由@thm:inverse-function知，$\mathbf{G}$在$(u_0, v_0, 0)$附近是一对一的。当$n$足够大时，这两对点都落在这个邻域内，这导致矛盾。
:::

::: theorem thm:gcv-steiner (施泰纳公式)
设$S$为一个紧致定向曲面，且$\varepsilon$如@lem:gcv-tube所述。对于$\lvert t \rvert < \varepsilon$，$S^t$的面积是
$$ A(S^t) = A(S) - 2t\iint_S H\,dA + t^2 \iint_S K\,dA , $$ {#eq:gcv-steiner-area}
以及对于$0 < t < \varepsilon$，层$\{ \mathbf{p} + s\,\mathbf{N}(\mathbf{p}) : \mathbf{p} \in S, \ 0 \le s \le t \}$的体积是
$$ V(t) = t\,A(S) - t^2\iint_S H\,dA + \frac{t^3}{3} \iint_S K\,dA . $$ {#eq:gcv-steiner-volume}
:::

::: proof
将$S$分割成若干部分$\mathbf{x}(Q)$，在每一块上，@eq:gcv-parallel-area乘以一个正因数得到
$$ A(\mathbf{x}^t(Q)) = \iint_Q \big( 1 - 2Ht + Kt^2 \big)\, \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, du\,dv . $$
将各部分相加。对于体积而言，引理中的映射$\mathbf{G}$在$Q \times [0, t]$上是一一对应的。其雅可比矩阵的行列式是三重积$\langle \mathbf{x}^s_u \times \mathbf{x}^s_v, \mathbf{N} \rangle = (1 - 2Hs + Ks^2)\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert > 0$。由@thm:change-of-variables可知，$\mathbf{G}(Q \times [0, t])$的体积是该表达式在$Q \times [0, t]$上的积分。先对$s$积分，再将各部分相加。
:::

这些多项式是**斯坦纳公式**。对于半径为$r$的球体，以向外法向量为基准，$\iint H\,dA = -4\pi r$和$\iint K\,dA = 4\pi$，以及@eq:gcv-steiner-area得出$4\pi r^2 + 8\pi rt + 4\pi t^2 = 4\pi(r + t)^2$。对于半径为@eq:gmap-torus的环面，$H\,dA = -\frac12(A + 2R\cos v)\,du\,dv$由@eq:gcv-torus得到，因此$\iint H\,dA = -2\pi^2 A$。结合$\iint K\,dA = 0$，可得$A(S^t) = 4\pi^2 A(R + t)$，即管径为$R + t$的环面面积。

@eq:gcv-steiner-area在$t = 0$处的导数是$-2\iint H\,dA$。因此，总平均曲率是当表面沿其法线移动时，面积变化的速率。第11章将每个点沿其自身距离移动，并找出那些面积在一阶上无法减少的表面：它们具有$H = 0$。

::: check chk:gcv-parallel
1. 求圆柱体半径为$r$的平行曲面在向外法向量方向下的$K^t$和$H^t$，并描述这些曲面。
2. 对于哪个$t$，@eq:gcv-steiner-volume能给出半径为$r$和$r + t$的两个球之间的壳层体积？验证一下。
:::
