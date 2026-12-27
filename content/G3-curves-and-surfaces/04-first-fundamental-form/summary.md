---
title: 本章小结
---

- 曲面（正则曲面）的第一基本形式是把$\mathbb{R}^3$的内积限制在每个切平面上（@def:ffm-first-fundamental-form）。在一个坐标图中，其系数为$E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle$、$F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle$、$G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$，矩阵为$J^{\mathsf T}J$，行列式为$EG - F^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2$（@eq:ffm-gram）。坐标变换会把矩阵变成$D\boldsymbol{\phi}^{\mathsf T} M\,D\boldsymbol{\phi}$（@eq:ffm-change）。
- 以单位速度曲线生成的旋转曲面有$E = f^2$、$F = 0$、$G = 1$（@prop:ffm-revolution）。用纬度和经度表示的球面有$E = \cos^2\varphi$、$F = 0$、$G = 1$（@eq:ffm-sphere）。
- 曲面上曲线的长度以及曲线之间的夹角来自$E$、$F$、$G$（@def:ffm-length、@eq:ffm-angle）。在$F = 0$处，坐标曲线互相正交。球面上的等角航线与所有经线成同一角度，并且无限次绕每个极点（@prop:ffm-loxodrome）。
- 一个区域的面积是$\sqrt{EG - F^2}$的积分（@def:ffm-area），且与所选坐标图无关（@thm:ffm-area-invariant）。环面的面积是$4\pi^2AR$，单位球面上高为$h$的球冠面积为$2\pi h$。
- 等距变换保持第一基本形式；两个曲面局部等距，当且仅当它们有坐标图使$E$、$F$、$G$相同（@thm:ffm-isometry-criterion）。平面与圆柱面、圆锥面局部等距，螺旋面与悬链面通过一族系数相同的曲面局部等距（@prop:ffm-helicoid-catenoid）。
- 共形映射把第一基本形式乘以$\lambda^2$（@def:ffm-conformal、@thm:ffm-conformal-criterion）。球极投影和墨卡托投影都是共形的，且在墨卡托图上等角航线是直线（@prop:ffm-stereographic-conformal、@prop:ffm-mercator）。阿基米德投影到圆柱上是等面积的（@thm:ffm-archimedes），既共形又等面积的映射是局部等距（@thm:ffm-conformal-equiareal）。
- 地图在某点的变形是该点微分的两个奇异值，可用泰索特指示椭圆画出来（@prop:ffm-tissot）。每个曲面上都有等温坐标，满足$E = G$和$F = 0$（@thm:ffm-isothermal-existence，此处陈述），因此任意两个曲面局部共形。
- 用计算机算，中心差分给出$E$、$F$、$G$，并用中点法则计算曲面上曲线的长度和面积，其在球面上的误差接近$\pi^3/(6n^2)$（@alg:ffm-coefficients）。
