---
title: 本章小结
---

- 切向量场沿曲线的协变导数$D\mathbf{w}/dt$，是$\mathbf{w}'$的切向分量（@def:geo-covariant-derivative）。在坐标图下，它只需要克里斯托费尔符号，因此是内在的（@thm:geo-covariant-intrinsic）。满足$D\mathbf{w}/dt = \mathbf{0}$的场是平行的；沿曲线的平行移动，是切平面之间的线性等距（@def:geo-parallel-transport，@thm:geo-transport-isometry）。沿纬线圈移动一圈，每个向量转过$-2\pi\sin v_0$（@ex:geo-transport-latitude）。
- 单位速度曲线在曲面上的曲率向量分解为 $\kappa\mathbf{n} = k_n\mathbf{N} + \kappa_g\,\mathbf{N} \times \mathbf{T}$（@thm:geo-curvature-split）。测地曲率 $\kappa_g$是内在的（@def:geo-geodesic-curvature），在正交坐标系中，利奥维尔公式给出它（@thm:geo-liouville）。
- 测地线是一条具有$D\boldsymbol{\gamma}'/dt = \mathbf{0}$（@def:geo-geodesic）的曲线。它具有恒定速度和$\kappa_g = 0$（@prop:geo-constant-speed）。在局部坐标系中，它满足测地线方程@eq:geo-equations（@prop:geo-equations）。对于每一个点和初速度，存在一条唯一的最大测地线，且其依赖于初始数据是光滑的（@thm:geo-existence）。球面的测地线是大圆，圆柱面的测地线是螺旋线、圆周和直线（@prop:geo-sphere，@prop:geo-cylinder）。
- 在旋转曲面上，$r\cos\theta$沿每条单位速度的测地线保持不变（@thm:geo-clairaut）。这使得测地线保留在区域$r \ge \lvert c \rvert$内，并将测地线的方程化为一个积分。在环面中，它将测地线分为穿过孔洞的和在外部摆动的两类。
- 指数映射$\exp_{\mathbf{p}}(\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(1)$是从$T_{\mathbf{p}}S$的一个小圆盘到正常邻域@def:geo-exponential-map的微分同胚（@thm:geo-exp-diffeo）。由高斯引理（@def:geo-polar-coordinates，@thm:geo-gauss-lemma），测地极坐标满足$E = 1$和$F = 0$。
- 在正常邻域内，径向测地线是唯一的最短曲线（@thm:geo-locally-shortest）。长度的一阶变分表明，每条以恒定速度运动的最短曲线都是测地线（@thm:geo-first-variation，@prop:geo-shortest-is-geodesic）。
- 在极坐标下，$g = \sqrt{G}$满足雅可比方程$g_{\rho\rho} + Kg = 0$，且满足$g(0) = 0$和$g_\rho(0) = 1$（@thm:geo-jacobi-polar）。因此半径为$r$的测地圆的长度是$2\pi r - \frac{\pi}{3}K(\mathbf{p})r^3 + O(r^4)$（@thm:geo-circumference）；且满足$K = 0$的曲面局部等距于平面（@cor:geo-flat）。
- 龙格-库塔方法计算测地线和平行移动，在初始速度上用牛顿法求两点间的测地线（@alg:geo-integrate，@alg:geo-shooting，@alg:geo-transport）。
