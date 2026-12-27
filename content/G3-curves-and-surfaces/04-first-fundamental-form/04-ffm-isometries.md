---
title: 等距变换
---

一张纸可以卷成圆柱而不拉伸、不撕裂。纸上所画曲线的长度不变，但纸在空间中弯曲了。这类映射保持第一基本形式；由一个这样的映射相联系的两个曲面，靠曲面上的测量无法区分。

## 等距变换与局部等距

::: definition def:ffm-isometry (等距变换)
设$S$和$\bar S$为正则曲面。若微分同胚$\boldsymbol{\varphi} \colon S \to \bar S$是**等距映射**，则
$$ \langle d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_1), \, d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_2) \rangle = \langle \mathbf{w}_1, \mathbf{w}_2 \rangle $$ {#eq:ffm-isometry}
对所有 $\mathbf{p} \in S$ 和 $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$ 成立。则 $S$ 和 $\bar S$ 是等距的。
:::

::: lean def:ffm-isometry
:::

由@sec:ffm-definition的极化恒等式，@eq:ffm-isometry等价于对所有$\mathbf{w}$有$\lVert d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) \rVert = \lVert \mathbf{w} \rVert$。刚体运动$\mathbb{R}^3$限制在$S$上时，是到其像的等距映射，因为它的微分是正交矩阵的限制。圆柱说明还存在别的等距映射，因此我们需要局部版本。

::: definition def:ffm-local-isometry (局部等距)
开集$V \subseteq S$上的光滑映射$\boldsymbol{\varphi} \colon V \to \bar S$如果对所有的$\mathbf{p} \in V$都满足@eq:ffm-isometry，就称为**局部等距**。如果$S$的每一点都有一个开邻域$V$，并存在局部等距$\boldsymbol{\varphi} \colon V \to \bar S$，就称曲面$S$**局部等距**于$\bar S$。
:::

::: lean def:ffm-local-isometry
:::

保持长度的线性映射是一一的。所以局部等距映射的微分在每一点都是同构；由@thm:rsf-inverse-function，每一点都有开邻域，使该映射把这个邻域微分同胚地映到$\bar S$的一个开集上。它在这个邻域上就是等距映射。局部等距映射保持每条曲线的长度，因为@def:ffm-length中有$\lVert (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})' \rVert = \lVert d\boldsymbol{\varphi}(\boldsymbol{\alpha}') \rVert = \lVert \boldsymbol{\alpha}' \rVert$。由@eq:ffm-angle，它也保持曲线间的夹角。

## 图表中的判据

::: theorem thm:ffm-isometry-criterion (局部等距映射在坐标图中)
设$\mathbf{x} \colon U \to S$和$\bar{\mathbf{x}} \colon U \to \bar S$是具有相同定义域$U$的参数化。

1. 如果$E = \bar E$、$F = \bar F$和$G = \bar G$在$U$上成立，那么$\boldsymbol{\varphi} = \bar{\mathbf{x}} \circ \mathbf{x}^{-1}$是$\mathbf{x}(U)$到$\bar{\mathbf{x}}(U)$的等距映射。
2. 反之，若$\boldsymbol{\varphi} \colon \mathbf{x}(U) \to \bar S$是局部等距映射且$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$，则$E = \bar E$、$F = \bar F$和$G = \bar G$在$U$上成立。
:::

::: proof
在两部分中$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$，因此链式法则给出
$$ \bar{\mathbf{x}}_u = d\boldsymbol{\varphi}(\mathbf{x}_u) , \qquad \bar{\mathbf{x}}_v = d\boldsymbol{\varphi}(\mathbf{x}_v) . $$ {#eq:ffm-push}

1. 映射$\boldsymbol{\varphi}$是$\mathbf{x}(U)$到$\bar{\mathbf{x}}(U)$的双射，并且是光滑的，其逆$\mathbf{x} \circ \bar{\mathbf{x}}^{-1}$也光滑，因为它在两个坐标图中的局部表示是恒等映射。设$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$。由@eq:ffm-push、$d\boldsymbol{\varphi}(\mathbf{w}) = a\,\bar{\mathbf{x}}_u + b\,\bar{\mathbf{x}}_v$，以及由@eq:ffm-efg
$$ \lVert d\boldsymbol{\varphi}(\mathbf{w}) \rVert^2 = \bar E a^2 + 2\bar F ab + \bar G b^2 = E a^2 + 2F ab + G b^2 = \lVert \mathbf{w} \rVert^2 . $$
2. 由@eq:ffm-push和@eq:ffm-isometry，有$\bar E = \langle d\boldsymbol{\varphi}(\mathbf{x}_u), d\boldsymbol{\varphi}(\mathbf{x}_u) \rangle = \langle \mathbf{x}_u, \mathbf{x}_u \rangle = E$，且$F$与$G$相等。
:::

两个曲面在局部是等距的，当且仅当在每一对对应点附近，它们具有系数相同的坐标图。等距也保持面积，因为@eq:ffm-area的积分被积函数在两个坐标图中相同。

## 平面与圆柱体

平面的坐标图$(u, v, 0)$与圆柱的坐标图$(\cos u, \sin u, v)$有$E = G = 1$和$F = 0$（@ex:ffm-plane）。因此，映射
$$ \boldsymbol{\varphi}(u, v, 0) = (\cos u, \ \sin u, \ v) $$
是平面到圆柱的局部等距映射。它是每条带状区域$a < u < a + 2\pi$到去掉一条直线的圆柱的等距映射。它不是整个平面的等距映射，因为它不是一一的。@fig:ffm-cylinder-unroll画出了平面上的一个三角形、一条直线及其像。直线变成螺旋线，三角形沿表面测量的边长和角度保持不变。

::: figure fig:ffm-cylinder-unroll {fig=g3-ffm-cylinder-unroll width=1.0}
左：平面上的一个带三角形和一条线的条带。右：该条带通过$(u, v) \mapsto (\cos u, \sin u, v)$卷成圆柱面。这条线变成螺旋线，三角形的边长和角度保持不变。
:::

没有顶点的圆锥与平面在局部等距（@exr:ffm-cone）。球面与平面不局部等距。第七章用高斯曲率证明这一点，高斯曲率只依赖于$E$、$F$、$G$及其导数。

## 从悬链面到螺旋面

@ex:ffm-catenoid的悬链面和螺旋面有相同的系数$E = G = \cosh^2 v$和$F = 0$。它们属于具有这些系数的一族曲面。设$\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$为悬链面，$\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$。映射$\mathbf{h}$是将@ex:ffm-catenoid的螺旋面$\mathbf{y}$绕$z$轴旋转四分之一圈并沿该轴平移得到的，因为$\mathbf{h}(u, v) = \mathbf{y}(u - \pi/2, v) + (0, 0, \pi/2)$。

::: proposition prop:ffm-helicoid-catenoid (螺旋面与悬链面)
对每一个$t \in [0, \pi/2]$，该映射
$$ \mathbf{x}_t(u, v) = \cos t \, \mathbf{c}(u, v) + \sin t \, \mathbf{h}(u, v) $$ {#eq:ffm-family}
具有$E = G = \cosh^2 v$和$F = 0$。因此它是正则的，并且在每个作为参数化的开集上，由@thm:ffm-isometry-criterion可知它局部等距于悬链面$\mathbf{x}_0$。曲面$\mathbf{x}_{\pi/2}$就是螺旋面。
:::

::: proof
导数满足
$$ \mathbf{h}_u = (\sinh v\cos u, \ \sinh v\sin u, \ 1) = \mathbf{c}_v , \qquad \mathbf{h}_v = (\cosh v\sin u, \ -\cosh v\cos u, \ 0) = -\mathbf{c}_u . $$
设$a = \cos t$和$b = \sin t$。则$\mathbf{x}_u = a\,\mathbf{c}_u + b\,\mathbf{c}_v$和$\mathbf{x}_v = a\,\mathbf{c}_v - b\,\mathbf{c}_u$。悬链面具有$\lVert \mathbf{c}_u \rVert^2 = \lVert \mathbf{c}_v \rVert^2 = \cosh^2 v$和$\langle \mathbf{c}_u, \mathbf{c}_v \rangle = 0$。所以
$$ E = (a^2 + b^2)\cosh^2 v , \qquad F = (ab - ab) \cosh^2 v = 0 , \qquad G = (a^2 + b^2)\cosh^2 v , $$
并且有$a^2 + b^2 = 1$。于是$EG - F^2 = \cosh^4 v > 0$，所以由@eq:ffm-gram可知$\mathbf{x}_t$是正则的。
:::

::: lean prop:ffm-helicoid-catenoid
:::

@fig:ffm-helicoid-catenoid展示了这一族中的五个曲面。当$t$从$0$变化到$\pi/2$时，点$\mathbf{x}_t(u, v)$沿着椭圆从$\mathbf{c}(u, v)$移动到$\mathbf{h}(u, v)$。参数$0 < u < 2\pi$给出的是去掉一条子午线的悬链面，以及螺旋面转一圈的部分。在这两者之间，悬链面的闭合平行圈逐渐展开，子午线扭转成螺旋面的直线。第11章证明这一族的所有曲面都是极小曲面。

::: figure fig:ffm-helicoid-catenoid {fig=g3-ffm-helicoid-catenoid width=1.0}
@eq:ffm-family的曲面$\mathbf{x}_t$定义在$0 \le u \le 2\pi$上，其中$\lvert v \rvert \le 1.2$，分别对应$t = 0$、$\pi/8$、$\pi/4$、$3\pi/8$和$\pi/2$，对应(a)到(e)，从悬链面到螺旋面。它们都有相同的第一基本形式。
:::

::: check chk:ffm-isometries
1. 单位球面到自身的映射$(x, y, z) \mapsto (x, y, -z)$是等距映射吗？
2. 在平面上找一条线段，使它在映射$\boldsymbol{\varphi}$下在圆柱面上的像是闭合曲线。它的长度是多少？
:::
