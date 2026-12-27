---
title: 简单区域
---

局部高斯-博内定理讨论的是曲面上由带角点的闭曲线围成的区域。本节确定区域的类型以及角点处的角，并把平面中带角点的切线转角定理（@thm:gpc-hopf-piecewise）推广到坐标卡中。

## 曲线多边形

::: definition def:lgb-curvilinear-polygon (曲线多边形)
设$S$为定向曲面。$S$上的**曲线多边形**是一条连续闭曲线$\boldsymbol{\alpha} \colon [0, \ell] \to S$，满足对$0 \le s < s' < \ell$有$\boldsymbol{\alpha}(s) \ne \boldsymbol{\alpha}(s')$，并配有一个分割$0 = s_0 < s_1 < \dots < s_k = \ell$。对每个$i$，$\boldsymbol{\alpha}$在$[s_{i-1}, s_i]$上的限制$\boldsymbol{\alpha}_i$必须属于$C^2$类且满足$\lVert \boldsymbol{\alpha}_i' \rVert = 1$。点$\boldsymbol{\alpha}(s_i)$是它的[顶点]{.idx}，曲线$\boldsymbol{\alpha}_i$是它的[边]{.idx}。
:::

::: lean def:lgb-curvilinear-polygon
:::

因此参数是每一侧的弧长。在顶点$\boldsymbol{\alpha}(s_i)$处，曲线以单位切向量$\mathbf{T}_i^- = \boldsymbol{\alpha}_i'(s_i)$到达，以$\mathbf{T}_i^+ = \boldsymbol{\alpha}_{i+1}'(s_i)$离开，其中最后一侧之后的下一侧就是第一侧，$s_k$表示$s_0$。当$\mathbf{T}_i^+ = -\mathbf{T}_i^-$时，该顶点是尖点。

::: definition def:lgb-exterior-angle (外角)
设$\boldsymbol{\alpha}(s_i)$是曲线多边形的一个非尖点顶点。该曲线多边形在这一顶点的**外角**是满足下式的数$\theta_i \in (-\pi, \pi)$：
$$ \mathbf{T}_i^+ = \cos\theta_i \, \mathbf{T}_i^- + \sin\theta_i \, (\mathbf{N} \times \mathbf{T}_i^-) . $$ {#eq:lgb-exterior-angle}
:::

::: lean def:lgb-exterior-angle
:::

数$\lvert \theta_i \rvert$是$\mathbf{T}_i^-$与$\mathbf{T}_i^+$之间的角，当曲线在顶点处向左转、朝向$\mathbf{N} \times \mathbf{T}_i^-$时，有$\theta_i > 0$。在平面中，当$\mathbf{N} = (0, 0, 1)$时，向量$\mathbf{N} \times \mathbf{T}$是$\mathbf{T}$逆时针旋转$\pi/2$得到的，而$\theta_i$是@sec:gpc-turning-tangents的外角$\varepsilon_i$。曲线不转弯的顶点有$\theta_i = 0$，因此可以在多边形中加入顶点而不改变下面的和。数$\pi - \theta_i \in (0, 2\pi)$是该顶点的[内角]{.idx}。

## 图表中的简单区域

::: definition def:lgb-simple-region (简单区域)
设$\mathbf{x} \colon U \to S$为正则坐标卡。设$\boldsymbol{\beta}$是$U$中的闭曲线，使$\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$是无尖点的曲线多边形。设$D$是$\boldsymbol{\beta}$及其内部（即@thm:jordan-curve）的并，并假设$D \subseteq U$。那么$R = \mathbf{x}(D)$是$S$的一个**简单区域**。如果$\boldsymbol{\beta}$按逆时针方向运行，即$D$在其左侧，那么$\boldsymbol{\alpha}$是$R$的[正向边界]{.idx}。
:::

条件$D \subseteq U$很重要。球面的纬线是@ex:lgb-latitude坐标卡中的闭曲线，但它以北的球冠包含北极，而此坐标卡并不包含北极。不过，该球冠在另一个坐标卡中仍是简单区域。从南极出发的@prop:rsf-stereographic球极投影坐标卡包含整个球冠，且该坐标卡中纬线的内部是一个圆盘。

由于$\mathbf{x}$为正，其微分把$\mathbb{R}^2$的一个正基映为切平面的一个基$\mathbf{w}_1, \mathbf{w}_2$，且满足$(\mathbf{w}_1 \times \mathbf{w}_2) \cdot \mathbf{N} > 0$。因此，若$\boldsymbol{\alpha}$是$R$的取正定向的边界，则向量$\mathbf{N} \times \boldsymbol{\alpha}'$指向$R$内部：从$\mathbf{N}$所指的一侧看，区域位于其边界的左侧。@fig:lgb-polygon画出了一个有四条边的单连通区域。

::: figure fig:lgb-polygon {fig=g3-lgb-polygon width=1.0}
(a) 定义域$U$中的一个坐标图内，在内部有四条边的闭曲线$\boldsymbol{\beta}$，按逆时针方向走一圈。(b) 它在曲面$z = \frac14(u^2 - v^2)$上的像$\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$，是一个曲线多边形，围成一个单连通区域。在每个顶点处，两个箭头分别给出$\mathbf{T}_i^-$和$\mathbf{T}_i^+$，圆弧标出外角$\theta_i$。
:::

## 坐标图中的切线转向

设$\boldsymbol{\alpha}$是一个单连通区域的取正定向的边界，坐标图的标架为$\mathbf{e}_1$、$\mathbf{e}_2$。在每一条边$\boldsymbol{\alpha}_i$上，设$\varphi_i$是$\boldsymbol{\alpha}_i'$与$\mathbf{e}_1$的夹角，如图@sec:lgb-angles所示。则$\varphi_i(s_i) - \varphi_i(s_{i-1})$是切线沿该边相对于标架所转过的角度。

::: theorem thm:lgb-turning-tangents-patch (坐标图中的切线转向)
设$\boldsymbol{\alpha}$是一个单连通区域在正坐标图中的取正定向的边界，外角为$\theta_1, \dots, \theta_k$，各边与$\mathbf{e}_1$的夹角为$\varphi_i$。则
$$ \sum_{i=1}^{k} \big( \varphi_i(s_i) - \varphi_i(s_{i-1}) \big) + \sum_{i=1}^{k} \theta_i = 2\pi . $$ {#eq:lgb-turning}
:::

::: proof
思路是：把坐标图的第一基本形式连续变形为平面的点积，在变形过程中应用@thm:gpc-hopf-piecewise，同时观察@eq:lgb-turning的左边如何变化。

对于$0 \le \tau \le 1$和$(u, v) \in U$，设$g_\tau$是$\mathbb{R}^2$上的一个内积，其矩阵为
$$ (1 - \tau) \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + \tau \begin{pmatrix} E & F \\ F & G \end{pmatrix} . $$
它是正定的，因为这两个矩阵都是正定的。设$\mathbf{f}_1$是$(1, 0)$沿$g_\tau$有长度$1$的倍数。设$\mathbf{f}_2$是沿$g_\tau$有长度$1$的向量，它沿$g_\tau$与$\mathbf{f}_1$正交，并使$\mathbf{f}_1$、$\mathbf{f}_2$成为$\mathbb{R}^2$的正基。这些向量连续依赖于$\tau$和$(u, v)$。在此标架中度量$\boldsymbol{\beta}$的速度：在$i$一侧，设
$$ \mathbf{c}_i(\tau, s) = \frac{\big( g_\tau(\boldsymbol{\beta}', \mathbf{f}_1), \ g_\tau(\boldsymbol{\beta}', \mathbf{f}_2) \big)}{\sqrt{g_\tau(\boldsymbol{\beta}', \boldsymbol{\beta}')}} \in S^1 , $$
其中$\mathbf{f}_1$、$\mathbf{f}_2$、$g_\tau$分别取在$\boldsymbol{\beta}(s)$和$\boldsymbol{\beta}' = \boldsymbol{\beta}_i'(s)$处。它在矩形$[0, 1] \times [s_{i-1}, s_i]$上连续，而这个矩形是紧的、凸的。由@thm:gpc-lifting可知，它有一个连续的角函数$\varphi_i(\tau, s)$。在每个顶点处，设$\theta_i(\tau) \in (-\pi, \pi)$是从$\mathbf{c}_i(\tau, s_i)$到$\mathbf{c}_{i+1}(\tau, s_i)$的夹角。这是良定义的：因为这两个向量永远不会反向。事实上，它们正好在$\boldsymbol{\beta}_{i+1}'(s_i)$是$\boldsymbol{\beta}_i'(s_i)$的负倍数时反向。这个条件与$\tau$无关；而在$\tau = 1$处，它会使该顶点成为尖点。两个不反向的单位向量之间的夹角连续依赖于这两个向量，所以$\theta_i$是连续的。设
$$ I(\tau) = \sum_{i=1}^{k} \big( \varphi_i(\tau, s_i) - \varphi_i(\tau, s_{i-1}) \big) + \sum_{i=1}^{k} \theta_i(\tau) . $$
这是关于$\tau$的连续函数。对每个$\tau$，它都是$2\pi$的倍数。事实上，数$\varphi_i(\tau, s_i) + \theta_i(\tau)$是$\mathbf{c}_{i+1}(\tau, s_i)$的一个夹角，所以它与$\varphi_{i+1}(\tau, s_i)$相差一个$2\pi$的整数倍。把各边的项加起来，首尾相消，结果是从$\mathbf{c}_1(\tau, 0)$的一个角到同一向量的另一个角。在区间上取值于$2\pi\mathbb{Z}$的连续函数一定是常数，所以$I(0) = I(1)$。

在$\tau = 0$处，标架就是标准基，$\mathbf{c}_i$是$\boldsymbol{\beta}$在平面中的单位切向量，而$\theta_i(0)$是它的外角。所以$I(0)$就是@eq:gpc-hopf-piecewise在度量$\boldsymbol{\beta}$下的左边。它等于$2\pi$，因为$\boldsymbol{\beta}$是逆时针绕行的。

在$\tau = 1$处，内积$g_1$就是第一基本形式，所以$d\mathbf{x}$把$(\mathbb{R}^2, g_1)$映到切平面上，并保持点积，也保持长度和角度。它把$(1, 0)$映为$\mathbf{x}_u$，所以把$\mathbf{f}_1$映为$\mathbf{e}_1$。它把$\mathbf{f}_2$映为一个垂直于$\mathbf{e}_1$的单位向量；又因为坐标图是正的，它映为满足$\mathbf{e}_1 \times d\mathbf{x}(\mathbf{f}_2) = \mathbf{N}$的那一个，也就是$\mathbf{e}_2$。所以$\mathbf{c}_i(1, s) = (\boldsymbol{\alpha}' \cdot \mathbf{e}_1, \ \boldsymbol{\alpha}' \cdot \mathbf{e}_2)$的角函数正是定理中各角$\varphi_i$。在标架$\mathbf{e}_1$、$\mathbf{e}_2$中，映射$\mathbf{T} \mapsto \mathbf{N} \times \mathbf{T}$就是转过$\pi/2$，所以$\theta_i(1)$是@def:lgb-exterior-angle的外角。因此$I(1)$是@eq:lgb-turning的左边，并且它就等于$I(0) = 2\pi$。
:::

证明只用到第一基本形式，即通过内积$g_\tau$。所以这个定理是关于曲面上的角的一个结论：切线相对于标架的转向与外角之和等于$2\pi$，无论曲面如何弯曲。

::: check chk:lgb-simple-regions
1. 正方形的边界按顺时针方向走一圈。它的外角是多少？@eq:lgb-turning的左边是什么？
2. 为什么在@ex:lgb-latitude所示的坐标图中，球面的赤道不是该图中一个单连通区域的边界？
3. 一个曲线多边形有三个顶点，内角分别为$\frac{\pi}{2}$、$\frac{\pi}{2}$和$\frac{\pi}{3}$。求它的外角。
:::
