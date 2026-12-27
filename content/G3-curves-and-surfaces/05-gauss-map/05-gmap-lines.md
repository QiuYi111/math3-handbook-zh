---
title: 曲率线与渐近曲线
---

在每一点，形状算子都确定出它的主方向；在法曲率变号的地方，还确定出满足$k_n = 0$的方向。沿这些方向逐点延伸的曲线在曲面上构成网。$W_{\mathbf{p}}$的行列式把点分成四类，杜潘指示线在切平面上为每一类画出一幅图。

## 曲率线

::: definition def:gmap-line-of-curvature (曲率线)
一条在$S$上的正则连通曲线是**曲率线**，当且仅当其在每一点的切向量都是主方向。
:::

::: lean def:gmap-line-of-curvature
:::

平面或球面上的每条曲线都是曲率线，因为那里所有方向都是主方向。在圆柱面上，曲率线是母线和纬线；@exr:gmap-revolution-lines表明，每个旋转曲面的经线和纬线都是曲率线。罗德里格斯发现了一个不涉及主方向的判别法。

::: theorem thm:gmap-rodrigues (罗德里格斯)
$S$上的正则曲线$\boldsymbol{\alpha}$是曲率线，当且仅当
$$ (\mathbf{N} \circ \boldsymbol{\alpha})'(t) = \lambda(t)\, \boldsymbol{\alpha}'(t) $$
对某个函数$\lambda$成立。此时$-\lambda(t)$是方向$\boldsymbol{\alpha}'(t)$上的主曲率。
:::

::: lean thm:gmap-rodrigues
:::

证明见@exr:gmap-rodrigues-proof。沿曲率线，曲面在邻近点处的法线到一阶近似相交（@exr:gmap-rodrigues-proof）。在非脐点附近，两个主方向构成两个光滑的正交线场。因此，曲面有两族互相垂直相交的曲率线，如@fig:gmap-lines-curvature中椭球面上的情形。在脐点处，这两族线以奇异的方式相交。

::: figure fig:gmap-lines-curvature {fig=g3-gmap-lines-curvature width=0.62}
半轴为$1.5$、$1.1$和$0.7$的椭球的曲率线。它们是椭球坐标中某个坐标取常值的曲线。两族曲线互相垂直相交，并围绕最长轴和最短轴所成平面上的四个脐点（用圆点标出）环绕。
:::

## 渐近方向与曲线

::: definition def:gmap-asymptotic (渐近方向与曲线)
单位向量 $\mathbf{T} \in T_{\mathbf{p}}S$是 $S$在 $\mathbf{p}$处的 **渐近方向**，当且仅当 $II_{\mathbf{p}}(\mathbf{T}) = 0$成立。位于 $S$上的正则连通曲线是 **渐近曲线**，当且仅当其在每一点的切向量都是渐近方向。
:::

::: lean def:gmap-asymptotic
:::

::: proposition prop:gmap-asymptotic (渐近方向)
设$k_1 \ge k_2$是点$\mathbf{p}$处的（有序）主曲率，对应的主方向为$\mathbf{e}_1$、$\mathbf{e}_2$。

1. 若$k_1 k_2 > 0$，则点$\mathbf{p}$处没有渐近方向。若$k_1 k_2 < 0$，则有两条这样的直线，它们与$\mathbf{e}_1$的夹角为$\pm\theta_0$，其中$\tan^2\theta_0 = -k_1/k_2$，且主方向平分它们之间的夹角。若$k_1$、$k_2$中恰有一个为$0$，则它的主方向是唯一的渐近线；若$k_1 = k_2 = 0$，则所有方向都是渐近方向。
2. $S$上的正则曲线是渐近曲线，当且仅当它在每一点都满足$\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = 0$。当曲率不为$0$时，这说明它的密切平面就是$S$的切平面。$S$上的每条直线段都是渐近曲线。
:::

::: proof
第1部分见@eq:gmap-euler：当$k_1$与$k_2$同号时，$k_1\cos^2\theta + k_2\sin^2\theta = 0$无解；否则它等价于$\tan^2\theta = -k_1/k_2$。对第2部分，由@eq:gmap-kn-second，曲线的法曲率为$II(\mathbf{T})$；用弧长参数时，它为$\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = \kappa\cos\theta$。当$\kappa \ne 0$时，它恰好在主法向量$\mathbf{n}$位于$T_{\mathbf{p}}S$中时为零，也就是由$\mathbf{T}$和$\mathbf{n}$张成的平面为$T_{\mathbf{p}}S$时。直线段有$\boldsymbol{\alpha}'' = \mathbf{0}$。
:::

::: lean prop:gmap-asymptotic
:::

所以，鞍面$z = xy$、双曲抛物面和单叶双曲面的直母线（@prop:rsf-hyperboloid-ruled）都是渐近曲线。在$z = xy$上，图$(x, y, xy)$有$\mathbf{x}_{xx} = \mathbf{x}_{yy} = \mathbf{0}$，因此在每一点都有$e = g = 0$，渐近曲线恰好是这两族直母线。@fig:gmap-asymptotic画出了它们，旁边还画了圆环面内半部的渐近曲线，那些曲线不是直线。

::: figure fig:gmap-asymptotic {fig=g3-gmap-asymptotic width=1.0}
左图：鞍面$z = xy$及其渐近曲线，即直线$x = \text{const}$和$y = \text{const}$。右图：带有$A = 2$和$R = 0.8$的环面，以及其内半部的渐近曲线；这些曲线满足方程$du/dv = \pm\sqrt{R/(-\cos v\,(A + R\cos v))}$。它们在下圆与上圆之间延伸，并与这两个圆相切。外半部没有渐近方向。
:::

## 四种点

$W_{\mathbf{p}}$的行列式是$k_1 k_2$。改变定向时，$W_{\mathbf{p}}$变号，而$2 \times 2$矩阵的行列式不变。因此，$k_1 k_2$的符号是曲面本身的性质。

::: definition def:gmap-point-types (椭圆点、双曲点、抛物点和平面点)
若$S$上的点$\mathbf{p}$满足$\det W_{\mathbf{p}} > 0$，则称它为**椭圆点**；若满足$\det W_{\mathbf{p}} < 0$，则称它为**双曲点**；若满足$\det W_{\mathbf{p}} = 0$且$W_{\mathbf{p}} \ne 0$，则称它为**抛物点**；若满足$W_{\mathbf{p}} = 0$，则称它为**平面点**。
:::

::: lean def:gmap-point-types
:::

球面上的所有点都是椭圆型的，抛物面的顶点也是椭圆型的。鞍面$z = xy$的原点是双曲型的。圆柱面上的所有点都是抛物型的，平面上的所有点都是平点。由@prop:gmap-height可知，平点是曲面与其切平面在二阶上一致的点。平点不一定在平面上：猴子鞍面$z = x^3 - 3xy^2$的@fig:gmap-monkey在原点处所有二阶导数都为$0$。它在$(r\cos\phi, r\sin\phi)$处的海森矩阵的行列式为$-36 r^2$，因此它的其他所有点都是双曲型的。

::: figure fig:gmap-monkey {fig=g3-gmap-monkey width=0.9}
猴子鞍面$z = x^3 - 3xy^2 = r^3\cos 3\phi$，原点处有一个平点。左图：曲面上过原点、满足$z = 0$的三条线。右图：它的等高线$z = \pm 0.1, \pm 0.3, \pm 0.6$（实线表示$z > 0$，虚线表示$z < 0$），分布在六个正负交替的扇形区域中。
:::

四种点对应着第二基本形式的四幅图像。

## 迪潘指示线

::: definition def:gmap-dupin (迪潘指示线)
$S$上在$\mathbf{p}$处的**迪潘指示线**是满足$II_{\mathbf{p}}(\mathbf{w}) = \pm 1$的$\mathbf{w} \in T_{\mathbf{p}}S$的集合。
:::

::: lean def:gmap-dupin
:::

::: proposition prop:gmap-dupin (指示线的形状) {lean="none: this library has only the planar point and the distances on the rays, not the shapes of parts 1 to 3"}
在主方向下写出$\mathbf{w} = \xi\,\mathbf{e}_1 + \eta\,\mathbf{e}_2$。则指示线是集合$k_1\xi^2 + k_2\eta^2 = \pm 1$，并且：

1. 在椭圆点处，它是一个椭圆，主方向上的半轴分别为$1/\sqrt{\lvert k_1 \rvert}$和$1/\sqrt{\lvert k_2 \rvert}$；
2. 在双曲点处，是一对共轭双曲线，它们的公共渐近线是渐近方向；
3. 在抛物点处，它是一对平行直线，平行于渐近方向；
4. 在平面点上它是空的。

对于满足$k_n(\mathbf{T}) \ne 0$的单位向量$\mathbf{T}$，指示线与$\mathbf{T}$方向的射线在距$\mathbf{0}$$1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$处相交；当$k_n(\mathbf{T}) = 0$时，射线不与它相交。
:::

::: proof
由@thm:gmap-euler，$II(\xi\mathbf{e}_1 + \eta\mathbf{e}_2) = k_1\xi^2 + k_2\eta^2$。在椭圆点处，$k_1$与$k_2$同号，所以两个方程中一个无解，另一个是椭圆。在双曲点处，两个方程给出双曲线，其渐近线为$k_1\xi^2 + k_2\eta^2 = 0$，即@prop:gmap-asymptotic的渐近方向。在抛物点处，例如$k_2 = 0 \ne k_1$，该集合为$\xi = \pm 1/\sqrt{\lvert k_1 \rvert}$。在平点处$II = 0$。最后$II(r\mathbf{T}) = r^2 k_n(\mathbf{T})$，当$r = 1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$时它等于$\pm 1$。
:::

指示曲线具有明确的意义。由@eq:gmap-height可知，一个与$T_{\mathbf{p}}S$平行、在小高度$\varepsilon$处的平面，会在$S$靠近$\mathbf{p}$的部分截出一条接近集合$\frac12 II_{\mathbf{p}}(\mathbf{w}) = \varepsilon$的曲线。这是以$\sqrt{2\lvert\varepsilon\rvert}$为尺度的图形，当$\varepsilon > 0$时对应$+1$的部分，当$\varepsilon < 0$时对应$-1$的部分。因此，指示曲线是与表面切平面平行的薄片的形状，如图@fig:gmap-dupin所示。

::: figure fig:gmap-dupin {fig=g3-gmap-dupin width=1.0}
主坐标下的迪潘指示线$k_1\xi^2 + k_2\eta^2 = \pm 1$。(a) 椭圆点，$k_1 = 2$，$k_2 = 1$。(b) 双曲点，$k_1 = 1$，$k_2 = -2$，渐近方向用虚线表示。(c) 抛物点，$k_1 = 1$，$k_2 = 0$。(d) 猴子鞍面的平点，指示线是空的，截面由三次曲线$x^3 - 3xy^2 = \pm 1$描述。
:::

::: check chk:gmap-lines
1. 求在具有$k_1 = 3$和$k_2 = -1$的点处的渐近方向。
2. 对曲面$z = x^2 + y^3$上的点进行分类。
:::
