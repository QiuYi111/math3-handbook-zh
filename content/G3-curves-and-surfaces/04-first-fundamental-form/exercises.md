---
title: 练习
---

::: exercise exr:ffm-ellipsoid {level=1}
设$a, b, c > 0$，并设$\mathbf{x}(u, v) = (a\cos v\cos u, \ b\cos v\sin u, \ c\sin v)$是@exr:rsf-ellipsoid中椭球面的图卡。求$E$、$F$和$G$。当$a$、$b$、$c$取什么值时，$F = 0$在整个图卡上成立？
:::

::: exercise exr:ffm-loxodrome-length {level=1}
设$\beta \in (0, \pi/2)$。证明纬度$\varphi_0 < \varphi_1$之间（@eq:ffm-loxodrome）的等角航线长度为$(\varphi_1 - \varphi_0)/\cos\beta$。在单位球面上，当$\beta = 75^\circ$时，从南极到北极的等角航线有多长？它绕两极转了多少圈？
:::

::: exercise exr:ffm-band {level=1}
证明单位球面上纬度$\varphi_0 < \varphi_1$之间的球带面积为$2\pi(\sin\varphi_1 - \sin\varphi_0)$。在地球上，南北回归线（纬度$\pm 23.44^\circ$）之间的地区占地球表面的几分之几？
:::

::: exercise exr:ffm-cone {level=2}
设$0 < \alpha < \pi/2$，并设$C$是圆锥$\mathbf{x}(r, \theta) = (r\sin\alpha\cos\theta, \ r\sin\alpha\sin\theta, \ r\cos\alpha)$，$r > 0$，顶点处的半顶角为$\alpha$。

1. 求$E$、$F$、$G$。
2. 设$\bar{\mathbf{x}}(r, \theta) = (r\cos(\theta\sin\alpha), \ r\sin(\theta\sin\alpha), \ 0)$。证明$\bar{\mathbf{x}}$具有相同的系数，并推出$C$与平面局部等距。
3. 描述$C$去掉一条母线的像在等距变换下是什么。把圆锥形纸片沿一条母线剪开、铺平，会得到什么？
:::

::: exercise exr:ffm-meridians {level=2}
1. 单位球面上的两条经线$\theta = \theta_1$和$\theta = \theta_2$，其中$0 < \theta_2 - \theta_1 \le \pi$，它们交于北极。计算它们作为$\mathbb{R}^3$中的曲线在北极处的速度，并证明它们相交成角$\theta_2 - \theta_1$。
2. 为什么不能在图卡@eq:rsf-spherical中用@eq:ffm-angle求出这个角？
3. 等角航线@eq:ffm-loxodrome与纬线相交成什么角？
:::

::: exercise exr:ffm-revolution-area {level=2}
设$S$是曲面，由轮廓曲线$(f(s), g(s))$，$c \le s \le d$，以单位速度参数化且$f > 0$，绕轴旋转得到。

1. 证明它的面积是$2\pi \int_c^d f(s)\,ds$，即$2\pi \bar f L$，其中$L$是轮廓线的长度，$\bar f$是轮廓线到轴的平均距离。
2. 利用第1部分，求环面和球面的面积。
:::

::: exercise exr:ffm-mercator-formulas {level=2}
设$Y = \psi(\varphi)$是墨卡托图上的纵坐标。

1. 证明$\varphi = 2\arctan e^{Y} - \pi/2$，并求纬度$30^\circ$、$60^\circ$和$80^\circ$对应的$Y$。
2. 格陵兰位于纬度$72^\circ$附近。与赤道上同样大小的国家相比，这张地图把它的面积放大了多少倍？
3. 一艘船从坐标$\theta = 0$、$\varphi = 0$的点出发，沿固定航向航行到坐标$\theta = 90^\circ$、$\varphi = 60^\circ$的点。求航向$\beta$与子午线的夹角，以及在半径为$6371$公里的球面上这条路径的长度。
:::

::: exercise exr:ffm-isometry-revolution {level=3}
设$(f(s), g(s))$、$s \in I$为单位速度的轮廓曲线，$f > 0$，且$c > 0$在$I$上，$c\,\lvert f'(s) \rvert < 1$。

1. 设$\bar f = cf$，$\bar g(s) = \int_{s_0}^{s} \sqrt{1 - c^2 f'(t)^2}\,dt$。证明$(\bar f, \bar g)$具有单位速度。
2. 证明$\mathbf{x}(u, s) \mapsto \bar{\mathbf{x}}(u/c, s)$所定义的两个旋转曲面之间的映射是局部等距映射。
3. 将此方法应用于单位球面，分别取$c = \frac12$和$c = 2$。每种情形各覆盖球面的哪些部分？新得到的曲面是什么样子？
:::

::: exercise exr:ffm-angle-linear {level=3}
设$L$是两个带有内积的平面之间的线性映射，且对$\mathbf{w} \ne \mathbf{0}$有$L\mathbf{w} \ne \mathbf{0}$。假设当$\mathbf{w}_1 \perp \mathbf{w}_2$时，有$L\mathbf{w}_1 \perp L\mathbf{w}_2$。证明存在$\lambda > 0$，使得对所有$\mathbf{w}_1$、$\mathbf{w}_2$都有$\langle L\mathbf{w}_1, L\mathbf{w}_2 \rangle = \lambda^2 \langle \mathbf{w}_1, \mathbf{w}_2 \rangle$。请利用一组正交归一基$\mathbf{e}_1$、$\mathbf{e}_2$以及向量$\mathbf{e}_1 \pm \mathbf{e}_2$。由此推出：保持所有曲线夹角的局部微分同胚是共形的。
:::

::: exercise exr:ffm-stereo-circles {level=3}
一个圆是$S^2$与一个平面$S^2$的交集，该平面$ax + by + cz = d$与$a^2 + b^2 + c^2 > d^2$垂直。

1. 利用@eq:rsf-stereo-inverse证明它在$\pi_{\mathbf{n}}$下的像是集合$(c - d)(u^2 + v^2) + 2au + 2bv - (c + d) = 0$。
2. 证明：当圆经过$\mathbf{n}$时，这个像是直线；否则，它是一个半径为$\sqrt{a^2 + b^2 + c^2 - d^2}/\lvert c - d \rvert$的圆。
3. $S^2$上的哪些圆，其像经过原点？
:::

::: exercise exr:ffm-sphere-plane {level=3}
1. 证明共形映射的复合仍是共形映射，并且缩放因子相乘。
2. 证明从平面到去掉原点的平面上的映射$\boldsymbol{\epsilon}(X, Y) = e^{Y}(\cos X, \sin X)$是共形映射，缩放因子为$e^{Y}$。
3. 证明$\boldsymbol{\epsilon}$与墨卡托投影的复合，是球面去掉子午线$C$上的立体投影$\pi_{\mathbf{n}}$。由此推出$\pi_{\mathbf{n}}$是从去掉一点的球面到平面的共形映射，并且它把去掉两极的球面映射到去掉一点的平面。
:::

::: exercise exr:ffm-mercator-1569 {level=4}
杰拉德·墨卡托于1569年为航海员出版了他的世界航海地图。他安排纬线的间距，使等角航线成为直线，而无需使用微积分，也无需使用关于$\psi$的公式。1599年，爱德华·赖特通过按小步长累加各纬度的正割值，算出了这种间距。

1. 说明为什么和$\Delta \sum_{k=1}^{n} \sec(k\Delta)$近似于$\psi(n\Delta)$，以及为什么等角航线是直线这一条件迫使$\psi' = \sec\varphi$成立。
2. 计算以$\Delta = 1^\circ$为起点至$60^\circ$的和，以及将$k\Delta$替换为中点$(k - \frac12)\Delta$的和。将两者与$\psi(60^\circ)$进行比较。
:::

::: exercise exr:ffm-lambert {level=4 source=lambert1772}
1772年，兰伯特发表了他关于绘制地球和天空地图的笔记[@lambert1772]。在第101节中，他把球面投影到圆柱面上，使各个国家保持真实的大小比例。在第103节中，他要求一种地图：经线是以真实角度穿过极点的直线，并且面积保持不变。对于距离极点$\varepsilon$处的纬线的像，他将其半径$x$记为$x\,dx = \sin\varepsilon\,d\varepsilon$。

1. 证明这个将球面映入平面的映射$(\theta, \varphi) \mapsto (\theta, \sin\varphi)$是等积的，并将其与@thm:ffm-archimedes联系起来。
2. 设经度为$\theta$、距北极距离为$\varepsilon$的点的像具有极坐标$(\rho(\varepsilon), \theta)$。证明该映射是等积的，当且仅当$\rho\rho' = \sin\varepsilon$成立，这正是兰伯特的方程，并且$\rho = 2\sin(\varepsilon/2)$。
3. 证明这个映射把去掉南极点的球面映到半径为$2$的开圆盘上，并验证其面积。
:::

::: exercise exr:ffm-gauss1825 {level=4 source=gauss1825}
在1822年的获奖论文[@gauss1825]中，高斯寻找将一个曲面映到另一个曲面、并在极小部分上相似的映射。在第3节中，他发现像的三个量$E$、$F$、$G$必须与曲面的对应量成比例。在第5节中，他用虚数单位$i$对线元的平方进行因式分解。

1. 证明在球面上$\cos^2\varphi\,d\theta^2 + d\varphi^2 = \cos^2\varphi\,(d\theta + i\,d\psi)(d\theta - i\,d\psi)$，其中$\psi = \psi(\varphi)$。由此推出$(\theta, \psi)$是等温坐标。
2. 设$f = X + iY$是关于$w = \theta + i\psi$的复系数多项式，使得$X_\theta = Y_\psi$和$X_\psi = -Y_\theta$成立。证明映射$(\theta, \psi) \mapsto (X, Y)$在$X_\theta^2 + Y_\theta^2 \ne 0$处是共形的。这是高斯一般解$X + iY = f(\theta + i\psi)$的一个情形。
3. 哪个$f$给出墨卡托投影？证明$e^{\psi}(\cos\theta + i\sin\theta) = e^{i(\theta - i\psi)}$，从而立体投影具有形式$f(\theta - i\psi)$，高斯也允许这种形式。
:::

::: exercise exr:ffm-mesh-area {level=2 compute=true}
在单位球面上，使用包`examples/G3/surface`中的`Area`和`Grid(...).Area()`，网格取$2n \times n$个单元，并取$n = 25, 50, 100, 200$。

1. 证明中点法则的误差接近$\pi^3/(6n^2)$，而网格的误差接近该值的$-5$倍。
2. 计算$(5A_{\text{mid}} + A_{\text{mesh}})/6$及其误差。这个误差下降得有多快？
3. 为什么在粗网格上，对环面使用中点法则时，结果精确到舍入误差以内？
:::

::: exercise exr:ffm-lean {level=2 lean=true}
恒等式@eq:ffm-gram说明，由$E$、$F$、$G$组成的矩阵的行列式等于$\mathbf{x}_u \times \mathbf{x}_v$的长度的平方。悬链面的系数$E$与螺旋面的相同（@ex:ffm-catenoid）。补全这两个事实的证明。引理`Matrix.det_fin_two_of`、`Fin.sum_univ_three`和`Real.cosh_sq`会有帮助。

```lean
open Matrix in
example (a b : Fin 3 → ℝ) (u v : ℝ) :
    !![a ⬝ᵥ a, a ⬝ᵥ b; a ⬝ᵥ b, b ⬝ᵥ b].det
        = (a 1 * b 2 - a 2 * b 1) ^ 2 + (a 2 * b 0 - a 0 * b 2) ^ 2 + (a 0 * b 1 - a 1 * b 0) ^ 2 ∧
      (-(Real.cosh v * Real.sin u)) ^ 2 + (Real.cosh v * Real.cos u) ^ 2
        = (-(Real.sinh v * Real.sin u)) ^ 2 + (Real.sinh v * Real.cos u) ^ 2 + 1 := by
  sorry
```
:::

::: lean exr:ffm-lean
:::
