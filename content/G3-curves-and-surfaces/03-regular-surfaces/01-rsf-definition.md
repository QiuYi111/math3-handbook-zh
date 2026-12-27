---
title: 正则曲面
---

N2 每次只处理一个参数化片。球面不是单独一个片。将平面开集映射到整个球面上的映射不可能是同胚，因为球面是紧致的，而该开集不是。因此，我们用许多片来描述一个曲面，每片覆盖曲面的一部分，并要求这些片能相互拼合。本节给出定义，并用三种方式在球面上验证它。

本章中，[光滑]{.idx}指$C^\infty$类。多数结论对$C^3$类也成立，且证明相同；后面的章节最多需要参数化的三阶导数。我们和 do Carmo 一样，用$\mathbf{x}$表示参数化，用$\mathbf{x}_u$、$\mathbf{x}_v$表示它的偏导数。字母$\mathbf{N}$表示曲面的单位法向量。本章中它与曲线的密切平面法向量无关。

## 曲面的开集

设$S \subseteq \mathbb{R}^3$。集合$A \subseteq S$叫作[在$S$中开]{.idx}，如果$A = V \cap S$，其中$V$是$\mathbb{R}^3$中的开集。定义在集合$A \subseteq \mathbb{R}^3$上的映射$\mathbf{f} \colon A \to \mathbb{R}^k$在$\mathbf{p} \in A$处连续，是指对每个$\varepsilon > 0$，都存在$\delta > 0$，使得对所有满足$\lVert \mathbf{q} - \mathbf{p} \rVert < \delta$的$\mathbf{q} \in A$，都有$\lVert \mathbf{f}(\mathbf{q}) - \mathbf{f}(\mathbf{p}) \rVert < \varepsilon$，如同@def:continuous-rn中那样。只看$A$中的点。欧氏空间中两个集合之间的双射$\mathbf{f} \colon A \to B$叫作[同胚]{.idx}，如果$\mathbf{f}$和$\mathbf{f}^{-1}$都连续。

## 定义

::: definition def:rsf-regular-surface (正则曲面)
集合$S \subseteq \mathbb{R}^3$叫作**正则曲面**，如果对每个$\mathbf{p} \in S$，都存在$\mathbb{R}^3$中的开集$V$，满足$\mathbf{p} \in V$；存在$\mathbb{R}^2$中的开集$U$；以及一个到$V \cap S$上的映射$\mathbf{x} \colon U \to V \cap S$，使得：

1. $\mathbf{x}$作为从$U$到$\mathbb{R}^3$的映射是光滑的；
2. $\mathbf{x}$是$U$到$V \cap S$的同胚；
3. 对于每一个$\mathbf{q} \in U$，微分$d\mathbf{x}_{\mathbf{q}} \colon \mathbb{R}^2 \to \mathbb{R}^3$是一对一的。
:::

::: lean def:rsf-regular-surface
:::

::: definition def:rsf-parametrization (参数化与坐标)
如@def:rsf-regular-surface中的映射$\mathbf{x}$是$S$的一个**曲面参数化**，也称为**坐标图**。开集$\mathbf{x}(U) = V \cap S$是一个[坐标邻域]{.idx}，而$(u, v) = \mathbf{x}^{-1}(\mathbf{p})$是$\mathbf{p}$的坐标。固定$v_0$时，曲线$u \mapsto \mathbf{x}(u, v_0)$是一条[坐标曲线]{.idx}，$v \mapsto \mathbf{x}(u_0, v)$也是一条坐标曲线。
:::

::: lean def:rsf-parametrization
:::

@fig:rsf-opening展示了环面上的一个坐标邻域。$d\mathbf{x}_{\mathbf{q}}$的矩阵是$3 \times 2$雅可比矩阵，其两列为$\mathbf{x}_u$和$\mathbf{x}_v$。它单射当且仅当这两列线性无关，即当$\mathbf{x}_u \times \mathbf{x}_v \ne \mathbf{0}$时。因此，条件3说明$\mathbf{x}$是 N2 意义下的正则曲面片，其中$\mathbf{x}_u \times \mathbf{x}_v$是@def:normal-vector的法向量，且永不为$\mathbf{0}$。

每个条件都有作用。条件1让我们能在$S$上进行微积分。条件3使每个点都有一个切平面，由$\mathbf{x}_u$和$\mathbf{x}_v$张成。条件2不那么显眼。它使$\mathbf{x}$是单射，并排除会绕回自身附近的片。映射$(\sin 2u, \sin u, v)$在$(0, 2\pi) \times \mathbb{R}$上光滑、单射且正则，其像是以八字形为底的柱面。它的逆映射在点$(0, 0, v)$处不连续，这些点满足$u = \pi$，因为其像中靠近这些点的点的$u$既接近$0$，也接近$2\pi$。在@sec:rsf-change-of-parameters中，条件2使从一个坐标图到另一个坐标图的变换光滑。

条件2需要检验。下一个引理给出我们最常用的检验方法。

::: lemma lem:rsf-continuous-inverse (连续映射的连续逆映射)
设$U \subseteq \mathbb{R}^2$为开集，$\mathbf{x} \colon U \to \mathbb{R}^3$连续且单射。假设存在$\mathbb{R}^3$的开集$W$，满足$\mathbf{x}(U) \subseteq W$，并存在连续映射$\mathbf{g} \colon W \to \mathbb{R}^2$，使得对所有$\mathbf{q} \in U$都有$\mathbf{g}(\mathbf{x}(\mathbf{q})) = \mathbf{q}$。则$\mathbf{x}^{-1} \colon \mathbf{x}(U) \to U$连续。
:::

::: proof
对于$\mathbf{p} \in \mathbf{x}(U)$我们有$\mathbf{x}^{-1}(\mathbf{p}) = \mathbf{g}(\mathbf{p})$。所以$\mathbf{x}^{-1}$是$\mathbf{g}$在$\mathbf{x}(U)$上的限制，而连续映射的限制仍是连续的。
:::

::: lean lem:rsf-continuous-inverse
:::

## 用图像法表示球面

设$S^2 = \{ (x, y, z) : x^2 + y^2 + z^2 = 1 \}$为单位球，设$D = \{ (u, v) : u^2 + v^2 < 1 \}$为开单位圆盘。考虑
$$ \mathbf{x}_1(u, v) = \big( u, v, \sqrt{1 - u^2 - v^2} \big) , \qquad (u, v) \in D . $$ {#eq:rsf-hemisphere}
它的像是开的上半球面 $\{ z > 0 \} \cap S^2$，且 $\{ z > 0 \}$ 在 $\mathbb{R}^3$ 中是开集。平方根在 $1 - u^2 - v^2 > 0$ 处光滑，因此满足条件1。映射 $\mathbf{g}(x, y, z) = (x, y)$ 在 $W = \{ z > 0 \}$ 上连续，并且可以恢复 $\mathbf{x}_1$，因此满足条件2（由 @lem:rsf-continuous-inverse 得出）。偏导数 $\mathbf{x}_u = (1, 0, *)$ 和 $\mathbf{x}_v = (0, 1, *)$ 是线性无关的，因此满足条件3。

同样地，下半球$z < 0$是$(u, v, -\sqrt{1 - u^2 - v^2})$的像，半球$x > 0$、$x < 0$、$y > 0$、$y < 0$分别是另外两个坐标平面上单位圆盘上的函数的图像。$S^2$上的每个点都至少有一个坐标不为$0$，因此它属于六个半球之一。所以$S^2$是正则曲面，由六个坐标图覆盖（@fig:rsf-sphere-charts）。

::: figure fig:rsf-sphere-charts {fig=g3-rsf-sphere-charts width=1.0}
覆盖单位球面的六个半球中，以下三个分别是坐标平面上开单位圆盘上函数的图像：$z > 0$、$x > 0$和$y > 0$。其余三个是它们的镜像。
:::

## 球坐标系

地理学家使用纬度和经度。设
$$ \mathbf{x}(\theta, \varphi) = (\cos\varphi\cos\theta, \ \cos\varphi\sin\theta, \ \sin\varphi) , \qquad U = \{ 0 < \theta < 2\pi, \ -\pi/2 < \varphi < \pi/2 \} , $$ {#eq:rsf-spherical}
其中经度为$\theta$，纬度为$\varphi$。于是$\mathbf{x}_\theta \times \mathbf{x}_\varphi = \cos\varphi\,\mathbf{x}$，它在$U$上长度为$\cos\varphi > 0$。其像是球面去掉从北极到南极的闭半圆$C = \{ (x, 0, z) \in S^2 : x \ge 0 \}$。它在$S^2$中是开的，因为$C$在$\mathbb{R}^3$中是闭的。

逆映射连续。纬度是$\varphi = \arcsin z$。对于经度，不在$C$上的点有$(x, y) = \rho(\cos\theta, \sin\theta)$，其中$\rho > 0$，并且$\theta \in (0, 2\pi)$是它与沿正$x$轴的剖开线所成的角：
$$ \theta = \pi + 2\arctan\frac{y}{x - \rho} , \qquad \rho = \sqrt{x^2 + y^2} . $$
点$-(x, y)$的角度为$\theta - \pi \in (-\pi, \pi)$，这是它的半角公式。分母$x - \rho$恰在半平面$\{ y = 0, \ x \ge 0 \}$之外为负，所以公式在开集$\mathbb{R}^3$上连续，其中$x - \rho < 0$。于是@lem:rsf-continuous-inverse适用。另一张同样形式的坐标图割线在另一边，覆盖$C$去掉极点后的部分，而半球坐标图覆盖极点。极点是所有经线相交的地方，这种形式的单个坐标图都不包含它们，因为在那里$\cos\varphi = 0$。

## 球极投影坐标图

从北极$\mathbf{n} = (0, 0, 1)$出发的球极投影把$S^2$上的点$\mathbf{p} = (x, y, z) \ne \mathbf{n}$映到过$\mathbf{n}$和$\mathbf{p}$的直线与平面$z = 0$的交点（@fig:rsf-stereographic）。这条直线是$\mathbf{n} + t(\mathbf{p} - \mathbf{n})$，当$t = 1/(1 - z)$时它的第三个坐标是$0$。所以
$$ \pi_{\mathbf{n}}(x, y, z) = \Big( \frac{x}{1 - z}, \ \frac{y}{1 - z} \Big) . $$ {#eq:rsf-stereo}

::: proposition prop:rsf-stereographic (球极投影坐标图)
映射
$$ \mathbf{x}(u, v) = \frac{1}{u^2 + v^2 + 1} \big( 2u, \ 2v, \ u^2 + v^2 - 1 \big) , \qquad (u, v) \in \mathbb{R}^2 , $$ {#eq:rsf-stereo-inverse}
是$S^2$的参数化，其像为$S^2 \setminus \{ \mathbf{n} \}$，其逆为$\pi_{\mathbf{n}}$。当$r^2 = u^2 + v^2$时，它有
$$ \mathbf{x}_u \cdot \mathbf{x}_v = 0 , \qquad \lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = \frac{2}{1 + r^2} . $$ {#eq:rsf-stereo-metric}
把第三坐标变号的同一公式，是一个像为$S^2 \setminus \{ -\mathbf{n} \}$的参数化。这两张坐标图覆盖$S^2$。
:::

::: proof
三个坐标的平方和为$\big( 4r^2 + (r^2 - 1)^2 \big)/(r^2 + 1)^2 = 1$，所以$\mathbf{x}(u, v) \in S^2$。第三个坐标小于$1$，所以$\mathbf{x}(u, v) \ne \mathbf{n}$。由于$1 - z = 2/(r^2 + 1)$，我们得到$\pi_{\mathbf{n}}(\mathbf{x}(u, v)) = (u, v)$。反之，对于$\mathbf{p} \in S^2 \setminus \{\mathbf{n}\}$，点$\mathbf{x}(\pi_{\mathbf{n}}(\mathbf{p}))$位于经过$\mathbf{n}$和$\mathbf{p}$的直线上，并且位于$S^2$上。这条直线与$S^2$仅交于$\mathbf{n}$和$\mathbf{p}$，所以$\mathbf{x}(\pi_{\mathbf{n}}(\mathbf{p})) = \mathbf{p}$。因此$\mathbf{x}$是到$S^2 \setminus \{\mathbf{n}\}$在$S^2$中是开的，其逆为$\pi_{\mathbf{n}}$。公式@eq:rsf-stereo在$z < 1$上连续，所以条件2由$\mathbb{R}^3$成立。@lem:rsf-continuous-inverse.

导数是
$$ \mathbf{x}_u = \frac{2}{(1 + r^2)^2} \big( 1 - u^2 + v^2, \ -2uv, \ 2u \big) , \qquad \mathbf{x}_v = \frac{2}{(1 + r^2)^2} \big( -2uv, \ 1 + u^2 - v^2, \ 2v \big) . $$
括号内两个向量的点积为$-2uv(1 - u^2 + v^2) - 2uv(1 + u^2 - v^2) + 4uv = 0$。第一个向量长度的平方为$(1 - u^2 + v^2)^2 + 4u^2v^2 + 4u^2 = (1 + u^2 + v^2)^2$，第二个只是把$u$和$v$对调，结果相同。于是得@eq:rsf-stereo-metric，两个导数正交且都不为$\mathbf{0}$，所以线性无关。第二张坐标图是第一张关于平面$z = 0$的镜像。
:::

::: lean prop:rsf-stereographic
:::

::: figure fig:rsf-stereographic {fig=g3-rsf-stereographic width=0.7}
从北极点进行立体投影$\mathbf{n}$。连接$\mathbf{n}$与球面上一点$\mathbf{p}$的直线与平面$z = 0$相交于点$\pi_{\mathbf{n}}(\mathbf{p})$。南半球投影到单位圆内部，北半球投影到单位圆外部。
:::

@eq:rsf-stereo-inverse的坐标图称为球面的**球极投影坐标图**。方程@eq:rsf-stereo-metric说明投影保持角度，第四章会用到这一点。球面至少需要两张坐标图。若只用一张，就是平面开集到紧集$S^2$的同胚，而$\mathbb{R}^2$的紧开集既闭又有界。$\mathbb{R}^2$中既开又闭的集合只能是空集或整个$\mathbb{R}^2$，所以它会是空集。

::: check chk:rsf-definition
1. 证明平面$z = 0$是正则曲面，且只需一张坐标图。哪些$\mathbb{R}^3$的开集与其交于开单位圆盘？
2. 求$\mathbf{p} = (0, \frac35, -\frac45)$的$\pi_{\mathbf{n}}(\mathbf{p})$，并用@eq:rsf-stereo-inverse检验。
3. 映射$\mathbf{x}(u, v) = (u^3, v, 0)$在$\mathbb{R}^2$上光滑，是到平面$z = 0$的同胚。它不满足@def:rsf-regular-surface的哪一条？该平面还是正则曲面吗？
:::
