---
title: 本章小结
---

- 定向曲面的高斯映射将每一点映到它在$S^2$上的单位法向量（@def:gmap-gauss-map）。它的微分将$T_{\mathbf{p}}S$映到自身。平面的高斯映射为常值映射，柱面的像是一个圆，球面的像是它自身。
- 形状算子是 $W_{\mathbf{p}} = -d\mathbf{N}_{\mathbf{p}}$（@def:gmap-shape-operator），且是自伴的（@thm:gmap-self-adjoint）。其二次型是第二基本形式 $II_{\mathbf{p}}(\mathbf{w}) = \langle W_{\mathbf{p}}\mathbf{w}, \mathbf{w} \rangle$（@def:gmap-second-form），在局部坐标系中的系数为 $e = \langle \mathbf{N}, \mathbf{x}_{uu} \rangle$、$f = \langle \mathbf{N}, \mathbf{x}_{uv} \rangle$、$g = \langle \mathbf{N}, \mathbf{x}_{vv} \rangle$（@lem:gmap-second-form-coefficients）。在其切平面内，曲面在二阶近似下是 $\frac12 II_{\mathbf{p}}$（@prop:gmap-height）的图形。
- 曲线的法曲率为 $k_n = \langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = \kappa\cos\theta$（@def:gmap-normal-curvature）。它等于 $II_{\mathbf{p}}(\mathbf{T})$，因此仅依赖于切线，具有相同切线的曲线的密切圆位于一个球面上（@thm:gmap-meusnier）。沿方向 $\mathbf{T}$的法截线的曲率为 $\lvert II_{\mathbf{p}}(\mathbf{T}) \rvert$（@prop:gmap-normal-sections）。
- 主曲率$k_1 \ge k_2$是$W_{\mathbf{p}}$的特征值，其主方向互相正交（@def:gmap-principal-curvatures）。欧拉公式$k_n = k_1\cos^2\theta + k_2\sin^2\theta$给出所有法曲率（@thm:gmap-euler）。在脐点处$k_1 = k_2$（@def:gmap-umbilical）；若一个连通曲面上每一点都是脐点，则它位于一个平面或一个球面上（@thm:gmap-umbilical）。
- 曲率线沿主方向（@def:gmap-line-of-curvature），罗德里格斯判别法为$(\mathbf{N} \circ \boldsymbol{\alpha})' = \lambda\boldsymbol{\alpha}'$（@thm:gmap-rodrigues）。渐近曲线沿满足$II = 0$的方向（@def:gmap-asymptotic）。这样的曲线恰好存在于$k_1k_2 \le 0$处，且曲面上的直线是渐近曲线（@prop:gmap-asymptotic）。
- 一个点是椭圆型、双曲型、抛物型或平面型，取决于$k_1k_2 > 0$、$k_1k_2 < 0$，或是$k_i$中的$0$（@def:gmap-point-types）。杜皮指示线$II(\mathbf{w}) = \pm 1$是椭圆、两条双曲线、两条直线或空集（@def:gmap-dupin、@prop:gmap-dupin），它是与切平面平行的薄截面的形状。
- 在图表中，矩阵$d\mathbf{N}_{\mathbf{p}}$为$-M^{-1}B$（@thm:gmap-weingarten）。主曲率满足@eq:gmap-principal-equation，其乘积为$(eg - f^2)/(EG - F^2)$，和为$(eG - 2fF + gE)/(EG - F^2)$（@eq:gmap-det-trace）。旋转曲面的子午线和纬线是测地线，环面在外部是椭圆型，在内部是双曲型，在两个圆上是抛物型（@eq:gmap-torus）。
- 由计算机计算，中心差分得到$e$、$f$、$g$，而$M^{-1}B$的特征值给出主曲率和主方向，误差接近$10^{-8}$（@alg:gmap-principal）。
