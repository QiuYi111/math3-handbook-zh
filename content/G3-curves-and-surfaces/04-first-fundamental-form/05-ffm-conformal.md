---
title: 共形映射与等面积映射
---

平面上的地球地图不能保持所有长度，第七章证明了这一点。它可以保持角度，这样小图形的形状就正确。它也可以改为保持面积，这样国家的大小就正确。本节研究这两种地图，并证明同时具有这两种性质的地图能保持长度。

## 共形映射

::: definition def:ffm-conformal (共形映射)
设$V \subseteq S$为开集。若存在一个在$V$上光滑的函数$\lambda > 0$，使得局部微分同胚$\boldsymbol{\varphi} \colon V \to \bar S$是**共形的**，则称该映射为共形映射。
$$ \langle d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_1), \, d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_2) \rangle = \lambda(\mathbf{p})^2 \, \langle \mathbf{w}_1, \mathbf{w}_2 \rangle $$ {#eq:ffm-conformal}
对所有 $\mathbf{p} \in V$ 和 $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$ 成立。数 $\lambda(\mathbf{p})$ 是在 $\mathbf{p}$ 处的尺度因子。
:::

::: lean def:ffm-conformal
:::

在每一点，共形映射以相同的因子$\lambda$拉伸所有切向量。因子$\lambda^2$在@eq:ffm-angle中约去，因此共形映射保持曲线的夹角。反之，保持所有角度的平面线性映射是某个线性等距变换的倍数（@exr:ffm-angle-linear）。因此，共形映射就是保持角度的局部微分同胚。局部等距变换是共形映射，其因子为$\lambda = 1$。

::: theorem thm:ffm-conformal-criterion (局部坐标中的共形映射)
设$\mathbf{x} \colon U \to S$和$\bar{\mathbf{x}} \colon U \to \bar S$为参数化，设$\mu > 0$为定义在$U$上的光滑函数，且
$$ \bar E = \mu^2 E , \qquad \bar F = \mu^2 F , \qquad \bar G = \mu^2 G . $$
则$\boldsymbol{\varphi} = \bar{\mathbf{x}} \circ \mathbf{x}^{-1}$是共形的，尺度因子为$\lambda = \mu \circ \mathbf{x}^{-1}$。
:::

::: proof
@thm:ffm-isometry-criterion的证明对$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$给出$\lVert d\boldsymbol{\varphi}(\mathbf{w}) \rVert^2 = \bar E a^2 + 2\bar F ab + \bar G b^2 = \mu^2 \lVert \mathbf{w} \rVert^2$。极化将其化为@eq:ffm-conformal。
:::

## 立体投影与墨卡托投影

::: proposition prop:ffm-stereographic-conformal (球极投影是共形的)
@eq:rsf-stereo的球极投影$\pi_{\mathbf{n}}$是把$S^2 \setminus \{ \mathbf{n} \}$映到平面$z = 0$上的共形映射，尺度因子为$\lambda(x, y, z) = 1/(1 - z)$。
:::

::: proof
取@eq:rsf-stereo-inverse的球极坐标图$\mathbf{x}$和平面的坐标图$\bar{\mathbf{x}}(u, v) = (u, v, 0)$，两者都定义在$U = \mathbb{R}^2$上。于是$\bar{\mathbf{x}} \circ \mathbf{x}^{-1} = \pi_{\mathbf{n}}$。其中$r^2 = u^2 + v^2$，由@eq:rsf-stereo-metric得$E = G = 4/(1 + r^2)^2$和$F = 0$，以及$\bar E = \bar G = 1$、$\bar F = 0$。所以@thm:ffm-conformal-criterion适用于$\mu = (1 + r^2)/2$。在点$\mathbf{x}(u, v)$处有$1 - z = 2/(1 + r^2)$，所以$\mu = 1/(1 - z)$。
:::

比例因子在南纬极点处为$\frac12$，接近$\mathbf{n}$时趋于无穷大。立体投影也将球面上的圆映射为圆或直线（@exr:ffm-stereo-circles）。@fig:ffm-stereographic-circles中展示了一些例子。

::: figure fig:ffm-stereographic-circles {fig=g3-ffm-stereographic-circles width=1.0}
左图：单位球面上的三个圆，其中一个经过北极点$\mathbf{n}$。右图：它们在$\pi_{\mathbf{n}}$下的像，即两个圆和一条直线，其中赤道是虚线的单位圆。
:::

@prop:ffm-loxodrome的高度$\psi(\varphi) = \ln\tan(\pi/4 + \varphi/2)$是$(-\pi/2, \pi/2)$到$\mathbb{R}$的递增微分同胚，其导数为$\psi' = 1/\cos\varphi$。**墨卡托投影**是映射
$$ \mathbf{x}(\theta, \varphi) \mapsto (\theta, \ \psi(\varphi)) $$ {#eq:ffm-mercator}
它把去掉半条经线$C$的@eq:rsf-spherical映到平面上的带状区域$0 < \theta < 2\pi$。经线变成竖直线，纬线变成水平线。@fig:ffm-opening展示了两幅图中经线和纬线的网格。

::: proposition prop:ffm-mercator (墨卡托投影是共形的)
墨卡托投影是共形的，尺度因子为$\lambda = 1/\cos\varphi$，并且把每条等角航线映为直线。
:::

::: proof
带状区域的坐标图$\bar{\mathbf{x}}(\theta, \varphi) = (\theta, \psi(\varphi), 0)$有$\bar{\mathbf{x}}_\theta = \mathbf{e}_1$和$\bar{\mathbf{x}}_\varphi = \mathbf{e}_2/\cos\varphi$。于是$\bar E = 1$，$\bar F = 0$和$\bar G = 1/\cos^2\varphi$。由@eq:ffm-sphere可知，取$\mu = 1/\cos\varphi$时它们分别是$\mu^2 E$、$\mu^2 F$和$\mu^2 G$，而且@thm:ffm-conformal-criterion适用。由@eq:ffm-loxodrome可知，等角航线满足$\theta = \theta_0 \pm \tan\beta\,\psi(\varphi)$，因此它的像是平面坐标$(X, Y)$中直线$X = \theta_0 \pm Y\tan\beta$的一段。
:::

航海员在墨卡托海图上从港口到目标画一条直线，读出它和竖直方向的夹角，就得到要走的罗盘航向。这就是1569年的海图能成为航海图的原因。代价是尺度因子$1/\cos\varphi$：在纬度$60^\circ$处，长度加倍，面积乘以$4$。@exr:ffm-mercator-formulas计算更多这样的数。

## 等面积映射

::: definition def:ffm-equiareal (等面积映射)
设$V \subseteq S$为开集。局部微分同胚$\boldsymbol{\varphi} \colon V \to \bar S$是**等积**的，如果$A(\boldsymbol{\varphi}(R)) = A(R)$对每个如@def:ffm-area所示且位于$\boldsymbol{\varphi}$一对一定义的开集内的区域$R$成立。
:::

::: lean def:ffm-equiareal
:::

用坐标图$\mathbf{x}$和$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$表示时，该映射是等面积映射当且仅当
$$ \bar E \bar G - \bar F^2 = EG - F^2 \quad \text{on } U . $$ {#eq:ffm-equiareal}
若此式成立，由@eq:ffm-area可知$R = \mathbf{x}(Q)$和$\boldsymbol{\varphi}(R) = \bar{\mathbf{x}}(Q)$的面积相同。若它在某点不成立，两个连续的被积函数在包含该点的一个小方块$Q$上不同，它们的面元也不同。

::: theorem thm:ffm-archimedes (阿基米德投影保持面积。)
设$Z = \{ x^2 + y^2 = 1, \ \lvert z \rvert < 1 \}$为围绕单位球面的开圆柱面。映射
$$ \boldsymbol{\varphi}(x, y, z) = \Big( \frac{x}{\sqrt{x^2 + y^2}}, \ \frac{y}{\sqrt{x^2 + y^2}}, \ z \Big) $$
把去掉两个极点的球面映到$Z$上，是等面积映射。它不是共形映射。
:::

::: proof
该映射把每个点沿水平方向从$z$轴伸到$Z$上。用坐标图@eq:rsf-spherical表示，$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$为$\bar{\mathbf{x}}(\theta, \varphi) = (\cos\theta, \sin\theta, \sin\varphi)$。其导数为$(-\sin\theta, \cos\theta, 0)$和$(0, 0, \cos\varphi)$，所以$\bar E = 1$，$\bar F = 0$和$\bar G = \cos^2\varphi$。由@eq:ffm-sphere可知两个坐标图都有$EG - F^2 = \cos^2\varphi$，且@eq:ffm-equiareal成立。另一种同类的坐标图覆盖半条经线$C$。该映射不是共形的，因为$\bar E / E = 1/\cos^2\varphi$和$\bar G / G = \cos^2\varphi$在赤道外不同。
:::

纬线伸长为原来的$1/\cos\varphi$，经线缩短为$\cos\varphi$，两种效果相互抵消。@fig:ffm-archimedes展示了球面上的一个带和它的像。介于高度$z_0 < z_1$之间的带映为圆柱面上高度为$z_1 - z_0$、面积为$2\pi (z_1 - z_0)$的带。这证明了@ex:ffm-cap的法则，结合$z_0 = -1$和$z_1 = 1$，得到整个球面的$4\pi$。阿基米德在《论球与圆柱》中证明了这两个事实。用@sec:ffm-isometries把它展开到平面上，该映射就成为兰伯特的等面积世界地图（@exr:ffm-lambert）。

::: figure fig:ffm-archimedes {fig=g3-ffm-archimedes width=0.7}
单位球面位于圆柱面$Z$内。每个点都沿水平方向远离轴，移到圆柱面上。球面上的阴影带与圆柱面上等高带的面积相等。
:::

## 两者同时

::: theorem thm:ffm-conformal-equiareal (共形且等面积的映射)
共形且等面积的映射是局部等距映射。
:::

::: proof
取坐标图$\mathbf{x}$和$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$。由@eq:ffm-push和@eq:ffm-conformal，取$\mu = \lambda \circ \mathbf{x}$时有$\bar E = \mu^2 E$，$\bar F = \mu^2 F$和$\bar G = \mu^2 G$。所以$\bar E \bar G - \bar F^2 = \mu^4 (EG - F^2)$。由@eq:ffm-equiareal可知这就是$EG - F^2$，它是正的。所以$\mu^4 = 1$和$\mu = 1$，且@thm:ffm-isometry-criterion适用。
:::

所以，把球面的一部分映到平面上的地图不可能既共形又等积，因为球面与平面并不局部等距。每一张地球地图都得放弃一些东西。

::: check chk:ffm-conformal
1. 证明平面上的映射$(u, v) \mapsto (2u, 2v)$是共形的，但不是等积的。
2. 求墨卡托投影在纬度$45^\circ$处的缩放因子，以及它在该处把面积放大的倍数。
:::
