---
title: 本章小结
---

- 正则曲面是$S \subseteq \mathbb{R}^3$中的一个点集，其中每一点都有坐标图（@def:rsf-regular-surface）。坐标图是平面上开集的光滑映射，它是到$S$的一个开集片上的同胚，且其微分是一一的。球面有六张图形坐标图、一张经纬度坐标图和两张球极平面投影坐标图（@prop:rsf-stereographic）。
- 光滑函数的图像和正则值$c$的水平集$F^{-1}(c)$都是正则曲面（@thm:rsf-graph，@thm:rsf-level-set）。每个正则曲面局部上是某个坐标平面上开集内的图形（@prop:rsf-local-graph），而圆锥在其顶点处不是正则的（@prop:rsf-cone）。
- 两张坐标图之间的参数变换是微分同胚（@thm:rsf-change-of-parameters）。因此，可以在每个点附近的任一坐标图中检验曲面上的光滑函数与光滑映射（@def:rsf-smooth-function，@def:rsf-smooth-map）。
- 切平面$T_{\mathbf{p}}S$是经过$\mathbf{p}$的$S$上曲线的速度集合。它是$d\mathbf{x}$的像，由$\mathbf{x}_u$和$\mathbf{x}_v$张成，对于一个等值面，它等于$\nabla F(\mathbf{p})^\perp$（@thm:rsf-tangent-plane，@cor:rsf-level-tangent）。光滑映射在切平面之间具有线性微分，当微分为可逆时，它是局部微分同胚（@prop:rsf-differential，@thm:rsf-inverse-function）。
- 一个曲面是可定向的，当且仅当它具有连续的单位法向量场。这等价于该曲面存在一个坐标图册，其坐标变换的雅可比行列式为正（@thm:rsf-orientable-atlas）。正则值的等值集是可定向的（@prop:rsf-level-orientable），而莫比乌斯带则不是。
- 旋转曲面是正则的（@prop:rsf-revolution）。直纹面$\boldsymbol{\alpha}(t) + v\,\mathbf{w}(t)$在$\boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$处是正则的，单叶双曲面是双直纹的（@prop:rsf-hyperboloid-ruled）。沿曲线半径为$r$的管面在$r\kappa\cos\theta \ne 1$处是正则的（@eq:rsf-tube-normal）。
- 在计算机上，法向量由中心差分的叉积得到，网格检验给出面积元的下界，三角网格以$1/n^2$阶的误差近似面积（@alg:rsf-surface，@alg:rsf-mesh）。这些检验不能证明正则性，也不能证明坐标图是一对一的，恩内珀曲面即为一例。
