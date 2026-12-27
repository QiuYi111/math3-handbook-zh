---
title: 主曲率
---

法向曲率$II_{\mathbf{p}}(\mathbf{T})$是二次型在$T_{\mathbf{p}}S$的单位圆上的取值。A1的谱定理描述了这样的函数：它具有最大和最小值，分别在正交方向上取得，中间部分遵循固定规律。

## 主曲率与主方向

选取$T_{\mathbf{p}}S$的一个正交归一基。由@thm:gmap-self-adjoint可知，$W_{\mathbf{p}}$在此基下的矩阵是一个对称$2 \times 2$矩阵。谱定理（@thm:spectral-real）给出$T_{\mathbf{p}}S$的一个正交归一基$\mathbf{e}_1$、$\mathbf{e}_2$，它们是$W_{\mathbf{p}}$的特征向量，对应的特征值为实数$k_1 \ge k_2$。

::: definition def:gmap-principal-curvatures (主曲率与主方向)
形状算子$W_{\mathbf{p}}$的特征值$k_1 \ge k_2$是曲面$S$在点$\mathbf{p}$处的**主曲率**。$W_{\mathbf{p}}$的一个单位特征向量是$S$在点$\mathbf{p}$处的一个**主方向**。
:::

::: lean def:gmap-principal-curvatures
:::

主曲率随定向的改变而变号，此时$k_1$和$k_2$互换名称。当$k_1 > k_2$时，有两个主方向（不计正负），即$\pm\mathbf{e}_1$和$\pm\mathbf{e}_2$，它们互相垂直。当$k_1 = k_2$时，$T_{\mathbf{p}}S$的每一个单位向量都是主方向。

在单位球面上，取外法向时，$W = -\mathrm{id}$由@ex:gmap-forms可知，所以$k_1 = k_2 = -1$。在半径为$r$的圆柱面上，取外法向时，母线方向$(0, 0, 1)$的特征值为$0$，水平方向的特征值为$-1/r$，所以$k_1 = 0$，$k_2 = -1/r$。在正鞍面$z = xy$的原点处，$W$在基$(1, 0, 0)$、$(0, 1, 0)$下的矩阵元素为$0, 1, 1, 0$。所以沿方向$(1, 1, 0)/\sqrt{2}$有$k_1 = 1$，沿方向$(1, -1, 0)/\sqrt{2}$有$k_2 = -1$。

## 欧拉公式

::: theorem thm:gmap-euler (欧拉公式)
设$\mathbf{e}_1$、$\mathbf{e}_2$为点$\mathbf{p}$处的正交主方向，对应主曲率分别为$k_1$、$k_2$。单位向量$\mathbf{T} = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$的法曲率为
$$ k_n(\theta) = II_{\mathbf{p}}(\mathbf{T}) = k_1 \cos^2\theta + k_2 \sin^2\theta . $$ {#eq:gmap-euler}
特别地，$k_1$是$\mathbf{p}$处最大的法曲率，$k_2$是最小的法曲率。
:::

::: proof
$W\mathbf{T} = k_1\cos\theta\,\mathbf{e}_1 + k_2\sin\theta\,\mathbf{e}_2$，所以 $\langle W\mathbf{T}, \mathbf{T} \rangle = k_1\cos^2\theta + k_2\sin^2\theta$。这是 $k_2 + (k_1 - k_2)\cos^2\theta$，位于 $k_2$ 和 $k_1$ 之间，并取到这两个值。
:::

::: lean thm:gmap-euler
:::

最后一个结论也是自伴映射$W_{\mathbf{p}}$的瑞利定理（@thm:rayleigh）。代入$\cos^2\theta = (1 + \cos 2\theta)/2$后，公式变为
$$ k_n(\theta) = \frac{k_1 + k_2}{2} + \frac{k_1 - k_2}{2} \cos 2\theta . $$
法向曲率是以$\pi$为周期、以$(k_1 + k_2)/2$为平均值、振幅为$(k_1 - k_2)/2$的波。两个正交方向$\theta$和$\theta + \pi/2$的法向曲率之和为$k_1 + k_2$，所有方向上$k_n$的平均值为$(k_1 + k_2)/2$。@fig:gmap-euler为两个点绘制了该波形。

::: figure fig:gmap-euler {fig=g3-gmap-euler width=1.0}
法曲率$k_n(\theta)$随$0 \le \theta \le \pi$的变化如图所示。（a）$k_1 = 2$，$k_2 = 0.5$：所有方向都朝同一侧弯曲。（b）$k_1 = 1$，$k_2 = -2$：在两个方向$\theta_0$和$\pi - \theta_0$上，法曲率为零，其中$\tan^2\theta_0 = -k_1/k_2$。
:::

欧拉于1767年在《1760年柏林论文集》中发表了这个公式，当时他使用的是正交截面的曲率半径，而非曲率本身。他指出，最大和最小曲率的截面总是互相垂直的，且三个截面可以确定所有其他截面（@exr:gmap-euler1767）。

## 脐点

::: definition def:gmap-umbilical (脐点)
若$S$上的点$\mathbf{p}$满足$k_1 = k_2$，则称它为**脐点**。此时$W_{\mathbf{p}} = k\,\mathrm{id}$，其中$k = k_1 = k_2$，且在$\mathbf{p}$处的所有法截线都有相同的曲率$\lvert k \rvert$。
:::

::: lean def:gmap-umbilical
:::

平面上的所有点都是脐点，曲率为$k = 0$；半径为$r$的球面上的所有点都是脐点，曲率为$k = \pm 1/r$。圆柱面上没有脐点。三轴互异的椭球面恰好有四个（@exr:gmap-ellipsoid-umbilics）脐点，下一节@fig:gmap-lines-curvature中将展示它们。平面与球面的连通开区域是唯一没有其他脐点的连通曲面。

::: theorem thm:gmap-umbilical (脐点曲面)
若一个连通的正则曲面$S$上的所有点都是脐点，则$S$位于一个平面或一个球面上。
:::

证明见@exr:gmap-umbilical-proof。在坐标图中，$\mathbf{N}_u = -k\,\mathbf{x}_u$和$\mathbf{N}_v = -k\,\mathbf{x}_v$，混合偏导数相等，从而推出$k$为常数。若$k = 0$，法向量为常向量，该坐标图位于一个平面内。若$k \ne 0$，点$\mathbf{x} + \mathbf{N}/k$为常点，该坐标图位于以它为中心的球面上。由连通性，结论从一个坐标图推广到整个$S$。

::: check chk:gmap-principal
1. 在满足$k_1 = 3$和$k_2 = 1$的点处，求与$\mathbf{e}_1$成$60^\circ$角的方向上的法曲率，以及满足$k_n = 2$的方向。
2. 证明：若某点在三个方向上的法截线有相同的带符号曲率，且这三个方向中任意两个既不相同也不相反，则该点是脐点。
:::
