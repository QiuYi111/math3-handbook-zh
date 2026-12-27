---
title: 正则曲面的切平面
---

G3 用曲线定义了$\mathbb{R}^3$中曲面的切平面和微分。本节通过曲面在$\mathbb{R}^3$中的包含映射，说明它们与本章的切空间和微分一致。

## G3 的切平面与微分 {#sec:tgt-link-g3-planes link=G3}

设$S$是正则曲面。由@prop:smf-regular-surface，它是光滑的$2$维流形，其坐标图是各参数化的逆。G3 称向量$\mathbf{w} \in \mathbb{R}^3$在$S$上点$\mathbf{p}$处与该曲面相切，如果它是$S$上经过$\mathbf{p}$的一条曲线的速度；这些向量的集合就是 G3 的切平面$T_{\mathbf{p}}S$（@def:rsf-tangent-plane）。由@thm:rsf-tangent-plane，它等于参数化$\mathbf{x}$在满足$\mathbf{x}(\mathbf{q}) = \mathbf{p}$时的像$d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2)$。

$S$的坐标图满足@prop:tgt-level-set的条件。参数化$\mathbf{x}$到$\mathbb{R}^3$是光滑的；由 G3 的@lem:rsf-smooth-inverse，它的逆在每一点附近都是$\mathbb{R}^3$的某个开集上光滑映射的限制。缩小坐标图后，@prop:tgt-level-set适用，且$d\iota_{\mathbf{p}}$是从@def:tgt-tangent-space的切空间$T_{\mathbf{p}}S$到 G3 切平面的同构。由@eq:tgt-coordinate-vector，坐标图$\mathbf{x}^{-1}$的坐标切向量分别映到向量$\mathbf{x}_u(\mathbf{q})$和$\mathbf{x}_v(\mathbf{q})$：
$$ d\iota_{\mathbf{p}}\Big( \frac{\partial}{\partial u}\Big|_{\mathbf{p}} \Big) = \mathbf{x}_u(\mathbf{q}) , \qquad d\iota_{\mathbf{p}}\Big( \frac{\partial}{\partial v}\Big|_{\mathbf{p}} \Big) = \mathbf{x}_v(\mathbf{q}) . $$

现在设$\boldsymbol{\varphi} \colon S_1 \to S_2$为两个曲面之间的光滑映射（@def:rsf-smooth-map）。在坐标图$\mathbf{x}^{-1}$和$\mathbf{y}^{-1}$中，它的局部表示为$\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$，所以它是@def:tgt-smooth-map意义下的光滑流形映射，反之亦然。G3 用$d\boldsymbol{\varphi}_{\mathbf{p}}(\boldsymbol{\alpha}'(0)) = (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0)$（@def:rsf-differential）定义它的微分。由@prop:tgt-velocity-derivation，@def:tgt-differential的微分满足同样的规则。因此，在$d\iota$给出的对应下，两个微分是同一个线性映射。

曲面的反函数定理@thm:rsf-inverse-function，是@thm:tgt-inverse-function中$\dim = 2$的情形。G3也是这样证明的：先转到图册，再用N2的定理。

这种新观点为曲面增加了什么？G3的切平面是$\mathbb{R}^3$中的一个平面，不同点处的两个切平面可能相交。本章的切空间属于曲面本身，按构造作为$TS$的纤维两两不交。G3的切向量是$\mathbb{R}^3$中的一个向量，本章的切向量是导子；@prop:tgt-level-set把二者对应起来。用导子的观点可以处理$\mathbb{R}P^2$，而它如第1章所指出的，不是正则曲面。G3还使用了曲面的法向量$\mathbf{N}$，这需要它周围的空间。流形没有法向量，第9章用定向取代了单位法向量的选择。

::: check chk:tgt-link-g3
1. 设$\mathbf{x}(u, v) = (\cos u \cos v, \sin u \cos v, \sin v)$为$S^2$由经度和纬度参数化的表达式。求$d\iota(\partial/\partial u)$和$d\iota(\partial/\partial v)$在点$(1, 0, 0)$处的值。
2. 设$\boldsymbol{\varphi}$是$S^2$绕$z$轴旋转$\pi/2$得到的映射。$d\boldsymbol{\varphi}_{\mathbf{p}}$在$\mathbf{p} = (1, 0, 0)$处作为$\mathbb{R}^3$中平面之间的映射是什么？
:::
