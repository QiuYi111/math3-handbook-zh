---
title: 答案与解法
---

## 自我检测

::: answer chk:lgb-angles
1. $\mathbf{x}_r = (\cos\theta, \sin\theta, 0)$和$\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$，故$E = 1$、$F = 0$、$G = r^2$，且曲面法向量为$(0, 0, 1)$。于是$\mathbf{e}_1 = (\cos\theta, \sin\theta, 0)$和$\mathbf{e}_2 = (-\sin\theta, \cos\theta, 0)$。由$F = 0$和@eq:lgb-ab可得$a = -E_\theta/(2r) = 0$与$b = G_r/(2r) = 1$。
2. 沿圆取$r = r_0$，$\theta = s/r_0$。其切向量为$\mathbf{e}_2$，故$\varphi = \pi/2$为常数，由@eq:lgb-kappa-g得$\kappa_g = 0 + 0 + b\,\frac{d\theta}{ds} = 1/r_0$。
3. $(-\mathbf{w})' \cdot (\mathbf{N} \times (-\mathbf{w})) = \mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w})$，因为两个符号相互抵消。
:::

::: answer chk:lgb-simple-regions
1. 在每个角处，切向量向右转直角，故每个外角为$-\pi/2$。各边是直的，故@eq:lgb-turning的左端为$4 \cdot (-\pi/2) = -2\pi$。顺时针曲线的旋转指标为$-1$。
2. 赤道把球面分成北半球和南半球。每个半球各含一个极点，而这张图恰好漏掉这两个极点。所以两个半球都不是这张图定义域中某个区域的像。
3. 设内角为$\iota_i$，则$\theta_i = \pi - \iota_i$，故外角为$\frac{\pi}{2}$、$\frac{\pi}{2}$和$\frac{2\pi}{3}$。其和为$\frac{5\pi}{3}$，各边与区域的曲率必须合起来补足剩下的$\frac{\pi}{3}$。
:::

::: answer chk:lgb-theorem
1. 由$K = 1$，@eq:lgb-gauss-bonnet得$\pi + A = 2\pi$，所以$A = \pi$。
2. $\oint \kappa_g\,ds = \frac1r \cdot 2\pi r = 2\pi$，平面的曲率为$K = 0$，且没有顶点。总和为$2\pi$。
3. $\oint \kappa_g\,ds = 2\pi - \iint_R K\,dA$，且$\iint_R K\,dA \le 0$。
:::

::: answer chk:lgb-triangles
1. 超出部分为$\frac{\pi}{2} + \frac{\pi}{3} + \frac{\pi}{3} - \pi = \frac{\pi}{6}$，这就是面积。
2. 不能。两个直角的和已经大于$\pi$，因为第三个角是正的。但由@thm:lgb-angle-sum可知角和为$\pi + \iint K\,dA < \pi$。
3. 由@thm:lgb-angle-sum取$n = 4$，得$2\pi = 2\pi + \iint K\,dA$，故总曲率为$0$。
:::

::: answer chk:lgb-holonomy
1. 球冠$z \ge \frac12$位于纬度$v_0 = \pi/6$以北，面积为$2\pi(1 - \frac12) = \pi$。故平行移动角为$\pi$：向量回到原处时方向反转。
2. 圆柱的$K = 0$，且沿圆周的平行向量场与该圆周（它是一条测地线）保持恒定夹角。所以向量不转向。@thm:lgb-holonomy不适用，因为该圆不围成简单区域；不过结果仍是$0$。
3. 由$23.93/\lvert\sin v_0\rvert = 47.86$得$\lvert\sin v_0\rvert = \frac12$，故在北纬和南纬$30^\circ$。
:::

::: answer chk:lgb-consequences
1. 不成立。由@thm:lgb-angle-sum，角和为$\pi + \iint K\,dA$，而积分为负，因为在三角形上$K < 0$，且三角形面积为正。
2. 腰圆绕双曲面一周，它不围成简单区域。双曲面在圆的一侧，并不在圆内。
3. 由@prop:lgb-small-loop，$K(\mathbf{p}) \approx -0.003/0.01 = -0.3$。
:::

## 练习题

::: solution exr:lgb-three-right-angles
1. 取顶点$(0, 0, 1)$、$(1, 0, 0)$和$(0, 1, 0)$。三边位于坐标平面内，这些平面两两垂直，故三个角都是$\pi/2$。超出部分为$\pi/2$，该三角形是球面的八分之一，面积为$4\pi/8 = \pi/2$。
2. 由@thm:lgb-girard，面积为$r^2(\frac{3\pi}{2} - \pi) = \pi r^2/2$，而球的面积为$4\pi r^2$。
3. 不能。由@thm:lgb-angle-sum，角和为$\pi + \iint K\,dA \le \pi$，但三个直角加起来是$\frac{3\pi}{2}$。
:::

::: solution exr:lgb-disc
1. 各边的$\kappa_g = 0$，每个角的外角为$\pi/2$，且$K = 0$。总和为$4 \cdot \frac{\pi}{2} = 2\pi$。
2. 从$(-r, 0)$到$(r, 0)$沿直径走，再沿半圆返回。直径的$\kappa_g = 0$。半圆的$\kappa_g = 1/r$，长度为$\pi r$，得到$\pi$。在$(r, 0)$处，切向量从$(1, 0)$转到$(0, 1)$；在$(-r, 0)$处，从$(0, -1)$转到$(1, 0)$，故两个外角都是$\pi/2$。总和为$\pi + \pi = 2\pi$。
:::

::: solution exr:lgb-cap-holonomy
1. 球冠的面积为$2\pi r^2(1 - \cos(\rho/r))$，且$K = 1/r^2$，故平行移动角为$2\pi(1 - \cos(\rho/r))$，模$2\pi$。
2. 在每个$\rho$上，商为$1/r^2$。在每个点处这就是$K$，正如@prop:lgb-small-loop在极限情形所述。
3. 由$0 < 1 - \cos(\rho/r) < 2$，角度是$2\pi$的倍数仅当$\cos(\rho/r) = 0$，故取$\rho = \pi r/2$时：球冠是半球，其边界是大圆。
:::

::: solution exr:lgb-spherical-area
1. 每个三角形的面积为$4\pi/4 = \pi$，故其内角和为$2\pi$。四面体的对称性可以任意置换一个三角形的三个顶点，故三个角相等，每个角为$2\pi/3$。
2. 设$A = (1, 1, 1)/\sqrt3$，$B = (1, -1, -1)/\sqrt3$，$C = (-1, 1, -1)/\sqrt3$。则$A \cdot B = A \cdot C = B \cdot C = -\frac13$。在$A$处的切向量为$\mathbf{t}_B = B + \frac13 A$和$\mathbf{t}_C = C + \frac13 A$，且$\mathbf{t}_B \cdot \mathbf{t}_C = -\frac13 - \frac29 + \frac19 = -\frac49$、$\lVert \mathbf{t}_B \rVert^2 = \lVert \mathbf{t}_C \rVert^2 = 1 - \frac29 + \frac19 = \frac89$。故该角的余弦为$-\frac12$，角为$2\pi/3$。
3. 每个四边形的面积为$4\pi/6 = 2\pi/3$。由@thm:lgb-angle-sum取$n = 4$，内角和为$2\pi + 2\pi/3$，再由对称性，每个角为$2\pi/3$。立方体的每个顶点有三个面相交，且$3 \cdot 2\pi/3 = 2\pi$，正应如此。
:::

::: solution exr:lgb-pseudosphere-triangle
1. 在$(c, 0)$处到$A$和$C$距离相等的中心满足$c^2 + 2.25 = (1.5 - c)^2 + 6.25$，故$c = 25/12$、$R_1^2 = 949/144$，$R_1 \approx 2.5672$。对$B$和$C$，按$c^2 + 16 = (1.5 - c)^2 + 6.25$得$c = -5/2$和$R_2^2 = 89/4$，$R_2 \approx 4.7170$。
2. 半圆的切线与半径垂直。在$A$处，半径为$(-\frac{25}{12}, \frac32)$，故$AC$的切线沿$(\frac32, \frac{25}{12})$方向，它与$AB$向上方向的夹角的正切为$\frac{3/2}{25/12} = \frac{18}{25}$：$35.75^\circ$。在$B$处，半径为$(\frac52, 4)$，$BC$的切线沿$(4, -\frac52)$方向；它与向下方向的夹角的正切为$\frac85$：$57.99^\circ$。在$C$处，两圆之间的夹角是半径$(-\frac{7}{12}, \frac52)$与$(4, \frac52)$之间的夹角，其余弦为$94/\sqrt{84461} \approx 0.3234$：$71.13^\circ$。总和为$164.88^\circ$。
3. 其中$v_1(u) = \sqrt{R_1^2 - (u - \frac{25}{12})^2}$在下，$v_2(u) = \sqrt{R_2^2 - (u + \frac52)^2}$在上，内层积分为$1/v_1 - 1/v_2$，并且
$$ A = \arcsin\frac{25}{\sqrt{949}} - \arcsin\frac{7}{\sqrt{949}} - \arcsin\frac{8}{\sqrt{89}} + \arcsin\frac{5}{\sqrt{89}} \approx 0.26394 . $$
于是$\pi - A \approx 2.87765$，即$164.88^\circ$。
:::

::: solution exr:lgb-latitude-region
1. 法向量为$\mathbf{x}$，切向量为$\mathbf{e}_1$（向东），且$\mathbf{N} \times \mathbf{e}_1 = \mathbf{e}_2$指向北，即指向球冠。所以球冠在左侧。边界的$\kappa_g = \tan v_0$，长度为$2\pi\cos v_0$，故$\oint \kappa_g\,ds = 2\pi\sin v_0$。球冠的$K = 1$，面积为$2\pi(1 - \sin v_0)$。总和为$2\pi$。
2. 反向曲线$\boldsymbol{\beta}(s) = \boldsymbol{\alpha}(-s)$有$\boldsymbol{\beta}' = -\boldsymbol{\alpha}'$和$\boldsymbol{\beta}'' = \boldsymbol{\alpha}''$，故其测地曲率$\boldsymbol{\beta}'' \cdot (\mathbf{N} \times \boldsymbol{\beta}')$为$-\tan v_0$。南极球冠在其左侧，面积为$2\pi(1 + \sin v_0)$。总和为$-2\pi\sin v_0 + 2\pi(1 + \sin v_0) = 2\pi$。
3. 由南极点出发的球极投影图（@prop:rsf-stereographic），其中球冠是绕原点的圆盘。对南极球冠，用从北极点出发的投影图。
:::

::: solution exr:lgb-paris
1. $\sin 48.85^\circ \approx 0.7530$。一个恒星日内，平面顺时针转过$360^\circ \cdot 0.7530 \approx 271.1^\circ$，即每小时$11.33^\circ$。转满一周需$23.93/0.7530 \approx 31.8$ 小时。
2. 周期为$2\pi\sqrt{67/9.81} \approx 16.42$ 秒。一次摆动中，平面转过$11.33^\circ \cdot 16.42/3600 \approx 0.052^\circ$，约$3$ 角分。
3. 由$360^\circ \lvert\sin v_0\rvert = 90^\circ$可得$\lvert\sin v_0\rvert = \frac14$，所以$v_0 \approx \pm 14.48^\circ$。
:::

::: solution exr:lgb-angle-derivative
提示：对$\mathbf{w}' = \varphi'(-\sin\varphi\,\mathbf{v} + \cos\varphi\,\mathbf{u}) + \cos\varphi\,\mathbf{v}' + \sin\varphi\,\mathbf{u}'$求导。因为$\mathbf{v}$和$\mathbf{u}$是单位向量，所以$\mathbf{v}' \cdot \mathbf{v} = \mathbf{u}' \cdot \mathbf{u} = 0$；又因为$\mathbf{u} \cdot \mathbf{v} = 0$，所以$\mathbf{u}' \cdot \mathbf{v} = -\mathbf{v}' \cdot \mathbf{u}$。于是与$\cos\varphi\,\mathbf{u} - \sin\varphi\,\mathbf{v}$的点积为$\varphi' + (\cos^2\varphi + \sin^2\varphi)\,\mathbf{v}' \cdot \mathbf{u}$，由@eq:lgb-algebraic得$\mathbf{v}' \cdot \mathbf{u} = [D\mathbf{v}/dt]$。
:::

::: solution exr:lgb-cylinder-geodesics
提示：这个坐标图是平面到曲面的局部等距映射，所以直线$u = 0$和$v = cu$的像都是测地线。在$t = 2\pi$处，螺旋线上对应的点是$\mathbf{x}(2\pi, 2\pi c) = \mathbf{x}(0, 2\pi c)$。在这两点处，两条测地线之间的夹角等于$(0, 1)$与$(1, c)$之间的夹角，即$\arctan(1/c)$。如果这两段弧围成一个简单区域，那么它会有$K = 0$、$\kappa_g = 0$和两个顶点，于是@thm:lgb-gauss-bonnet会给出$\theta_1 + \theta_2 = 2\pi$。但每个外角都小于$\pi$。由这两段弧构成的闭合曲线绕圆柱一圈，且它的两侧都不是紧致区域，所以不存在这样的简单区域，@prop:lgb-no-digon也就不能给出结论。
:::

::: solution exr:lgb-annulus
提示：1. 由@exr:lgb-latitude-region，$\oint \kappa_g\,ds$在下圆上为$2\pi\sin v_1$，在上圆上为$-2\pi\sin v_2$。该区域的面积是$2\pi(\sin v_2 - \sin v_1)$。两者之和为$0$。2. 每条割线正、反方向各走一次，所以沿割线的$\kappa_g$积分相互抵消。在割线的四个端点处，$R_1$和$R_2$的内角之和为$\pi$，所以它们的外角之和为$2\pi - \pi = \pi$。把两个定理相加，得$4\pi = \oint_{\partial Z} \kappa_g\,ds + \iint_Z K\,dA + 4\pi$。第10章把这个结果与圆盘的定理结合起来，得到一个含欧拉示性数的公式。
:::

::: solution exr:lgb-holonomy-per-area
提示：1. 这里$a = \sin v$，$b = 0$，所以$\psi' = -u'\sin v$。在下边，$u$在$v = v_0$处从$u_0$走到$u_1$，贡献$-(u_1 - u_0)\sin v_0$。在上边，$u$在$v = v_1$处返回，贡献$(u_1 - u_0)\sin v_1$。两条竖边的贡献为$u' = 0$。起点和终点的标架相同。2. 面积为$(u_1 - u_0)\big(2(v_1 - v_0) + \sin v_1 - \sin v_0\big)$，比值$(\sin v_1 - \sin v_0)/\big(2(v_1 - v_0) + \sin v_1 - \sin v_0\big)$趋于$\cos v_0/(2 + \cos v_0) = K$。3. $v_0 = 1$，$v_1 = \pi - 1$：外部部分的正曲率抵消了内部部分的负曲率。
:::

::: solution exr:lgb-gauss1827
出处：[@gauss1827]第20条和第26至29条。1. 由@thm:gcv-area-ratio，小块区域在$\mathbf{N}$下的像的有向面积约为其面积的$K$倍；在细密分割上求和，得$\iint K\,dA$。2. 当$n = 3$时，@thm:lgb-angle-sum说明内角和减去$\pi$等于$\iint_T K\,dA$。这就是高斯的结果，因为最短线就是测地线。3. 在球面上，超出量等于面积除以$r^2$；边长约为$\ell$的三角形，其面积约为$\ell^2$的量级。边长为$100$ km 的等边三角形面积为$\frac{\sqrt3}{4}\,100^2 \approx 4330$ km$^2$，所以超出量为$4330/6371^2 \approx 1.067 \cdot 10^{-4}$，约为$22''$。
:::

::: solution exr:lgb-bonnet1848
出处：[@bonnet1848]。1. 一块与圆盘同胚、边界光滑的区域是没有顶点的简单区域，其总曲率为$\iint K\,dA$。2. 在外角为$\theta$的顶点处，用一小段弧代替该顶点，切线在这段弧上转过$\theta$。这段弧给$\oint \kappa_g\,ds$增加约$\theta$，而面积的变化趋于$0$。取极限时，博内公式变成含顶点的@eq:lgb-gauss-bonnet；对于测地三角形，它给出@thm:lgb-angle-sum。3. 对于@exr:lgb-annulus的带状区域，其和为$0$，而不是$2\pi$。
:::

::: solution exr:lgb-foucault1851
出处：[@foucault1851]。1. 当$v_0 = \pi/2$时，$\sin v_0 = 1$：地球每自转一圈，飞机相对于地面转过$2\pi$。2. 由@prop:lgb-foucault，平行场每转一圈相对于$\mathbf{e}_1$转过$2\pi\sin v_0$，而$2\pi$是地球的转角。3. 设$\omega$为地球绕自转轴的角速度。在纬度$v_0$处，竖直分量为$\omega\sin v_0$，沿子午线的水平分量为$\omega\cos v_0$。水平分量使地面绕水平轴倾斜，但不使它绕竖直轴转动；竖直分量以速率$\omega\sin v_0$使飞机下方的地面转动。
:::

::: solution exr:lgb-torus-holonomy-compute
1. 用$t \mapsto (2\pi t, v_0)$时，各角为$-3.012320$、$0.996067$、$0.569901$和$-0.886683$，即$-2\pi\sin v_0$化到$(-\pi, \pi]$后的值。如同@exr:lgb-holonomy-per-area，沿$[0, 2\pi] \times [v_0, \pi]$的边界积分$\psi' = -u'\sin v$：两条竖边以相反方向覆盖同一子午线，边$v = \pi$贡献$0$。结果$2\pi(\sin\pi - \sin v_0)$是$\cos v$在矩形上的积分，即$v = v_0$与$v = \pi$之间带状区域的总曲率。
2. 三者都是$0$：子午线上$u' = 0$，两条赤道上$\sin v = 0$。
3. 这些商分别约为$0.28799$、$0.29109$和$0.29186$，误差为$-4.13 \cdot 10^{-3}$、$-1.03 \cdot 10^{-3}$和$-2.6 \cdot 10^{-4}$，参照值是$K \approx 0.29212$。每把$\rho$减半一次，误差就除以$4$。
:::

::: solution exr:lgb-lean
三角形的内角和为$\pi$，三个外角是$\pi$减去对应的内角。结合$p_3 = C$和事实$B \ne A$，Mathlib 引理`angle_add_angle_add_angle_eq_pi`给出$\angle A B C + \angle B C A + \angle C A B = \pi$。这正是目标中的三个角，所以`linarith`即可完成证明。

```lean
open EuclideanGeometry in
example (A B C : EuclideanSpace ℝ (Fin 2)) (hAB : A ≠ B) (hBC : B ≠ C) (hCA : C ≠ A) :
    (Real.pi - ∠ C A B) + (Real.pi - ∠ A B C) + (Real.pi - ∠ B C A) = 2 * Real.pi := by
  have h := angle_add_angle_add_angle_eq_pi C hAB.symm
  linarith
```
:::
