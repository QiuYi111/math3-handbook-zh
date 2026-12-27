---
title: 地球的地图
---

从一个曲面的一小片到另一个曲面的映射，在每一点上用它的微分来度量，这是两个切平面之间的线性映射。线性代数用两个数来描述这样的映射，它们叫奇异值。从奇异值一眼就能看出：映射是否保持角度、面积或长度，又相差多少。

## 一点的形变

设$\boldsymbol{\varphi} \colon V \to \bar S$是局部微分同胚，且$\mathbf{p} \in V$。在$T_{\mathbf{p}}S$和$T_{\boldsymbol{\varphi}(\mathbf{p})}\bar S$的正交基下，微分$d\boldsymbol{\varphi}_{\mathbf{p}}$具有可逆的$2 \times 2$矩阵$A$。换用别的正交基时，$A$变为$QAP$，其中正交矩阵$P$和$Q$分别起作用；$A^{\mathsf T}A$变为$P^{\mathsf T}(A^{\mathsf T}A)P$，它与前者有相同的特征值。所以$A$的奇异值$\sigma_1 \ge \sigma_2 > 0$（@def:singular-value）只依赖于$\boldsymbol{\varphi}$和$\mathbf{p}$。由@prop:ellipse可知，$d\boldsymbol{\varphi}_{\mathbf{p}}$把$T_{\mathbf{p}}S$的单位圆映成半轴为$\sigma_1$和$\sigma_2$的椭圆。这个椭圆就是$\boldsymbol{\varphi}$在$\mathbf{p}$处的**提索指示椭圆**。

::: proposition prop:ffm-tissot (形变与奇异值)
设$\sigma_1 \ge \sigma_2$是$d\boldsymbol{\varphi}_{\mathbf{p}}$的奇异值。

1. 对$T_{\mathbf{p}}S$中的每个$\mathbf{w} \ne \mathbf{0}$都有$\sigma_2 \le \lVert d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) \rVert / \lVert \mathbf{w} \rVert \le \sigma_1$，而且上下界都能取到。
2. 在图卡$\mathbf{x}$和$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$下，数$\sigma_1^2$和$\sigma_2^2$是方程$\det(\bar M - \sigma^2 M) = 0$的根，并且$\sigma_1 \sigma_2 = \sqrt{\bar E \bar G - \bar F^2} / \sqrt{EG - F^2}$。
3. 映射$\boldsymbol{\varphi}$在每一点处共形，当且仅当$\sigma_1 = \sigma_2$；此时$\lambda = \sigma_1$。它在每一点处等积，当且仅当$\sigma_1 \sigma_2 = 1$。它在每一点处是局部等距，当且仅当$\sigma_1 = \sigma_2 = 1$。
:::

::: proof
1. 在正交坐标下，$\lVert A\mathbf{c} \rVert^2 = \mathbf{c}^{\mathsf T} A^{\mathsf T}A \mathbf{c}$介于$\sigma_2^2 \lVert \mathbf{c} \rVert^2$和$\sigma_1^2 \lVert \mathbf{c} \rVert^2$之间，等号在$A^{\mathsf T}A$的特征向量处成立。
2. 设$P$是$\mathbf{x}_u$、$\mathbf{x}_v$在$T_{\mathbf{p}}S$的正交基下的矩阵，于是$M = P^{\mathsf T}P$。在基$\mathbf{x}_u$、$\mathbf{x}_v$下坐标为$\mathbf{c}$的向量，其正交坐标为$P\mathbf{c}$。由@eq:ffm-push得，对一切$\mathbf{c}$都有$\lVert AP\mathbf{c} \rVert^2 = \mathbf{c}^{\mathsf T}\bar M\mathbf{c}$，所以$P^{\mathsf T}A^{\mathsf T}AP = \bar M$。于是
$$ \det(A^{\mathsf T}A - \sigma^2 I) = \det\big( P^{-\mathsf T} (\bar M - \sigma^2 M) P^{-1} \big) = \frac{\det(\bar M - \sigma^2 M)}{\det M} . $$
关于根的二次方程，左边是关于根的表达式，其根的乘积为$\det A^{\mathsf T}A = \det \bar M / \det M$，再由@eq:ffm-gram得到第二个结论。
3. 映射在$\mathbf{p}$处共形，当且仅当$A^{\mathsf T}A = \lambda^2 I$。一个对称矩阵是$I$的倍数，当且仅当它的两个特征值相等。第二个结论由第2部分和@eq:ffm-equiareal推出，第三个是第一个结论在$\lambda = 1$时的情形。
:::

当$F = \bar F = 0$时，矩阵$M$和$\bar M$都是对角矩阵，两个根为$\bar E / E$和$\bar G / G$。由此得到球面上四种映射在纬度$\varphi$处的奇异值。

| 映射 | 公式 | $\sigma$（沿纬线） | $\sigma$（沿经线） | 类型 |
|---|---|---|---|---|
| 方格投影 | $(\theta, \varphi)$ | $1/\cos\varphi$ | $1$ | 两者都不是 |
| 墨卡托投影 | $(\theta, \psi(\varphi))$ | $1/\cos\varphi$ | $1/\cos\varphi$ | 共形 |
| 阿基米德、兰伯特投影 | $(\theta, \sin\varphi)$ | $1/\cos\varphi$ | $\cos\varphi$ | 等积 |
| 球极投影 | @eq:rsf-stereo | $1/(1 - \sin\varphi)$ | $1/(1 - \sin\varphi)$ | 共形 |

第三种映射是先将@thm:ffm-archimedes投影，再把圆柱面展开到平面，这一过程保持第一基本形式。@fig:ffm-tissot在一组网格点处画出前三种映射的指示椭圆，每个椭圆都按同样的小因子缩放。在墨卡托地图上，椭圆都是圆，越靠近两极越大。在兰伯特地图上，椭圆面积都相同，越靠近两极越扁。方格投影两种性质都舍弃了，换来的是经线长度保持不变。

::: figure fig:ffm-tissot {fig=g3-ffm-tissot width=1.0}
三种球面地图在纬度$0^\circ$、$\pm 30^\circ$和$\pm 60^\circ$处的提索指示椭圆。左：方格投影。中：墨卡托投影。右：兰伯特等积投影，即阿基米德投影展开后的结果。每个椭圆都是球面上同半径小圆的像。
:::

## 等温坐标

图卡是把平面上的开集映到$S$的一部分的映射。当坐标曲线互相垂直，并且两个坐标刻度相同时，它是共形的。

::: definition def:ffm-isothermal (等温坐标)
参数化$\mathbf{x} \colon U \to S$具有**等温坐标**，是指它在$U$上满足$E = G$和$F = 0$。
:::

::: lean def:ffm-isothermal
:::

由@thm:ffm-conformal-criterion，取平面的图卡$(u, v, 0)$，$\mathbf{x}$的坐标是等温坐标，当且仅当$\mathbf{x}^{-1}$是把$\mathbf{x}(U)$共形映射到$U$的映射。球极投影图卡、@ex:ffm-catenoid中的悬链面和螺旋面都有等温坐标。在球面上，坐标$(\theta, \psi)$配$\varphi = 2\arctan e^{\psi} - \pi/2$是等温坐标，此时$E = G = \cos^2\varphi$。经度和纬度则不是。

::: theorem thm:ffm-isothermal-existence (等温坐标的存在性)
正则曲面的每一点，都位于某个带等温坐标的参数化的像中。
:::

我们不一般地证明这个定理。它要求解一个偏微分方程，即贝尔特拉米方程，其证明要用到本书之外的分析。第11章对极小曲面给出了证明，那里的解是显式的。高斯在1822年用复数得到了解析曲面的等温坐标（@exr:ffm-gauss1825）。

该定理对映射有一个推论。设$\mathbf{p} \in S$和$\bar{\mathbf{p}} \in \bar S$，它们在同一个圆盘上分别有等温图卡$\mathbf{x}$和$\bar{\mathbf{x}}$。则由@thm:ffm-conformal-criterion（其中$\mu^2 = \bar E / E$）可知，$\bar{\mathbf{x}} \circ \mathbf{x}^{-1}$是共形的。所以任意两个正则曲面局部共形。长度的情况正好相反：第7章找到一个数，即高斯曲率，任何局部等距都必须保持它。

::: check chk:ffm-maps
1. 平面上的映射$(u, v) \mapsto (2u, v)$的奇异值是什么？画出它的提索指示椭圆。
2. 求方格投影在纬度$60^\circ$处的奇异值，以及它在该处把面积放大的倍数。
:::
