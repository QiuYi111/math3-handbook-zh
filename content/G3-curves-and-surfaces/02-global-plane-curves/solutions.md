---
title: 答案与解法
---

## 检验你自己

::: answer chk:gpc-signed
1. 对于$(t, t^2)$、$\boldsymbol{\gamma}' = (1, 2t)$和$\boldsymbol{\gamma}'' = (0, 2)$，因此行列式为$2$，在$t = 0$处，速度为$1$，$\kappa_s = 2$。对于$(t, -t^2)$，它是$-2$：第一条抛物线向左开口，第二条向右开口。
2. $\theta(s) = \arctan s$，所以 $\mathbf{e}(\theta) = (1, s)/\sqrt{1 + s^2}$。然后 $\int_0^s du/\sqrt{1 + u^2} = \operatorname{arsinh} s$ 和 $\int_0^s u\,du/\sqrt{1 + u^2} = \sqrt{1 + s^2} - 1$。由 $x = \operatorname{arsinh} s$ 得到 $s = \sinh x$ 和 $y = \cosh x - 1$。
3. $0.3 + 2\pi k$对于整数$k$，因为两个角函数相差一个$2\pi$的常数倍。
:::

::: answer chk:gpc-rotation-index
1. $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = \det\big((-3\sin t, -\cos t), (-3\cos t, \sin t)\big) = -3$，所以 $\kappa_s < 0$ 处处成立，且指数由 @eq:gpc-index-integral 得出为负数。该曲线是 $(3\cos t, \sin t)$ 关于 $x$-轴的镜像，后者指数为 $1$，因此该曲线的指数为 $-1$。
2. $2\pi n = \int_0^{10} \kappa_s\,ds \le 5 < 2\pi$，所以 $n < 1$，且 $n$是整数。
3. 对于$u = 0$，曲线是常点$\mathbf{0}$，具有$\boldsymbol{\gamma}_0' = \mathbf{0}$，因此它不规则。
:::

::: answer chk:gpc-turning-tangents
1. 8字形曲线两次经过原点，分别在$t = 0$和$t = \pi$处。所以，在$\Delta$上偏离对角线的点处，有$\boldsymbol{\beta}(s_2) = \boldsymbol{\beta}(s_1)$；在@eq:gpc-secant的第三种情形中要除以$0$，因此@lem:gpc-secant不成立。
2. 由@thm:gpc-hopf可知指数为$\pm 1$，由@eq:gpc-index-integral可知其符号为$\int \kappa_s\,ds > 0$。
3. 兰兰沿正方形顺时针走，在每个角向右转$\pi/2$，所以每个$\varepsilon_i = -\pi/2$。边不旋转，总和为$4 \cdot (-\pi/2) = -2\pi$。
:::

::: answer chk:gpc-convex
1. 这条曲线是简单的，且$\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = \det\big((-\sin t, 2\cos t), (-\cos t, -2\sin t)\big) = 2 > 0$，所以$\kappa_s > 0$，且该曲线是凸的。
2. 这些线段具有$\kappa_s = 0$。每个半圆在长度$\pi$上具有$\kappa_s = 1$。总曲率为$2\pi$，这与@cor:gpc-plane-total对凸曲线所作的预测一致，尽管该曲线仅属于$C^1$类。
3. 由@thm:gpc-fenchel，$2\pi \le \int_0^L \kappa\,ds \le L$。
:::

::: answer chk:gpc-isoperimetric
1. 矩形有$A = 2$、$L = 6$和$Q = 8\pi/36 = 2\pi/9 \approx 0.698$。等边三角形有$Q_3 = \pi/(3\tan(\pi/3)) = \pi/(3\sqrt3) \approx 0.605$。
2. $A \le L^2/4\pi = 10\,000/4\pi \approx 795.8$ m²，由半径为$50/\pi \approx 15.9$ m 的圆达到。
3. $x(0) = r$和$x(s_1) = -r$的值使$\bar y$连续，因为$\bar y = 0$在两个切换点都成立，且它们使两个积分都等于$F(r) - F(-r) = \pi r^2/2$。
:::

::: answer chk:gpc-four-vertex
1. 在两个相邻顶点之间$\kappa_s'$连续且不$0$，因此具有一个符号。沿曲线绕行一圈后，符号回到初始值，所以符号变化的次数为偶数。
2. 对于$b > 1$，指数为$1$，因为$\boldsymbol{\gamma}' = ie^{it}(b + e^{it})$和$b + e^{it}$保持在右半平面。在$t = \pi$处，@eq:gpc-limacon-curvature的分子取最小值$b^2 - 3b + 2 = (b - 1)(b - 2)$。因此，心形线恰好在$b > 2$时是椭圆。
3. 对于$(t, t^4)$，$\kappa_s = 12t^2/(1 + 16t^6)^{3/2}$，且$d\kappa_s/dt = 24t(1 - 56t^6)/(1 + 16t^6)^{5/2}$。顶点在$t = 0$和$t = \pm 56^{-1/6}$处。该曲线不闭合，因此该定理对它没有说明。
:::

::: answer chk:gpc-numeric
1. 在每个顶点，$\mathbf{a}$与$\mathbf{b}$垂直于$\det(\mathbf{a}, \mathbf{b}) = 1$，因此每个转向角为$\pi/2$。总和为$2\pi$，程序返回$1$和$1$。
2. 取$n = 2$时，多边形是从$(1, 0)$到$(-1, 0)$再返回的线段。在每个顶点处$\mathbf{b} = -\mathbf{a}$，所以转角为$\pi$，即一个尖点，$-\pi$也同样可以。真正的切线在两次采样之间转过$\pi$，而样本没有提供关于转向方向的信息。
3. 内接多边形的面积是$\frac{n}{2}ab\sin(2\pi/n) = \pi ab\big(1 - \frac{2\pi^2}{3n^2} + \dots\big)$，因此误差大约呈$1/n^2$的变化规律。对于$4000$个点，其误差约为$2.6 \times 10^{-6}$。
:::

## 练习题

::: solution exr:gpc-ellipse-vertices
由@eq:gpc-ellipse-curvature可知，最大值为$a/b^2$，出现在长轴的两端$(\pm a, 0)$，最小值为$b/a^2$，出现在$(0, \pm b)$。该处的贴合圆半径分别为$b^2/a$和$a^2/b$。两者的比值为$a^3/b^3$，因此当$a/b = 4^{1/3} \approx 1.587$时，其为$4$。
:::

::: solution exr:gpc-limacon-index
用复数表示法 $\boldsymbol{\gamma} = be^{it} + \frac12(e^{2it} + 1)$，所以 $\boldsymbol{\gamma}' = ie^{it}(b + e^{it})$。对于 $b = 2$，因子 $2 + e^{it}$位于以 $2$为中心、半径为 $1$的圆盘内，且其主辐角在两端处连续且相等。因子 $ie^{it}$绕一圈，因此索引为 $1$。对于 $b = \frac12$，$\boldsymbol{\gamma}' = ie^{2it}(1 + \frac12 e^{-it})$给出 $2$，如 @ex:gpc-index-examples所示。

切线水平当且仅当$y' = 0$。此处$y = b\sin t + \frac12\sin 2t$，所以$y' = 2\cos^2 t + b\cos t - 1$且$\cos t = (-b \pm \sqrt{b^2 + 8})/4$。对于$b = 2$，仅有$\cos t = (\sqrt3 - 1)/2 \approx 0.366$是可能的，出现在两个点$t \approx \pm 1.196$。对于$b = \frac12$，两个根$0.593$和$-0.843$均可能，出现在四个点$t \approx \pm 0.936$和$t \approx \pm 2.574$。
:::

::: solution exr:gpc-rounded-triangle
1. 在多边形$P$的每一条边上，曲线$C_\rho$是沿外法线方向向外平移$\rho$后的边。每个角处有一段半径为$\rho$的圆弧，从一条边的法线转到下一条边的法线。因此，该弧所对的角就是该角的外角$\varepsilon_i$。在各衔接处，两段的切线都垂直于同一个法线，所以$C_\rho$属于$C^1$类。各弧具有$\kappa_s = 1/\rho$，长度分别为$\rho\varepsilon_i$，因此由@ex:gpc-polygon-angles，总曲率为$\sum \varepsilon_i = 2\pi$。$C_\rho$的每一条切线都是形如$\mathbf{x} \cdot \mathbf{u} = c + \rho$的直线，其中$P$位于半平面$\mathbf{x} \cdot \mathbf{u} \le c$内，而$\mathbf{u}$是某条边或某个角的单位法线。于是，距$P$不超过$\rho$的所有点都满足$\mathbf{x} \cdot \mathbf{u} \le c + \rho$，所以$C_\rho$是凸的。
2. 线段的总长度为$p$，弧长为$\rho\sum\varepsilon_i = 2\pi\rho$。该区域由$P$、每边一个宽为$\rho$的矩形，总面积为$p\rho$，以及每个角落一个夹角为$\varepsilon_i$的扇形，总面积为$\frac12\rho^2\sum\varepsilon_i = \pi\rho^2$组成。
3. 由$p = 4$和$a = 1$，$L^2 - 4\pi A = (4 + 2\pi\rho)^2 - 4\pi(1 + 4\rho + \pi\rho^2) = 16 - 4\pi > 0$可知，对每一个$\rho$成立。
:::

::: solution exr:gpc-reflection-sign
1. 的第一列$Q$是单位向量$\mathbf{e}(\alpha)$，第二列是与它正交的单位向量，因此$\pm J\mathbf{e}(\alpha)$。因此$Q$是旋转$R_\alpha$，其中$\det Q = 1$，或者$R_\alpha S$，其中$S = \operatorname{diag}(1, -1)$且$\det Q = -1$。旋转与$J$可交换，后者也是旋转，并且$SJ = -JS$可通过直接计算得到。因此$QJ = (\det Q)\,JQ$.
2. $\tilde{\mathbf{T}} = Q\mathbf{T}$，和 $\tilde{\mathbf{T}}' = Q\mathbf{T}' = \kappa_s QJ\mathbf{T} = (\det Q)\kappa_s\,JQ\mathbf{T} = (\det Q)\kappa_s\,J\tilde{\mathbf{T}}$。
3. 对于$Q = R_\alpha S$，$Q\mathbf{e}(\theta) = \mathbf{e}(\alpha - \theta)$。所以如果$\theta$是曲线的角度函数，$\alpha - \theta$是它的镜像，其变化为$-(\theta(b) - \theta(a))$。此论证只需考虑类$C^1$。
:::

::: solution exr:gpc-rectangle-ratio
1. $A = ab$和$L = 2(a + b)$，所以$Q = 4\pi ab/4(a + b)^2 = \pi ab/(a + b)^2$。由于$4ab \le (a + b)^2$，仅当$a = b$时取等号，正方形具有最大的比值，$\pi/4$。
2. 一个圆盘是凸的，因此如果曲线位于半径为$R$的闭圆盘内，那么它所围成的区域也位于该圆盘内，且$A \le \pi R^2$。曲线上的每一点都通过一条长度不超过$L/2$的弧与曲线上的一个固定点$\mathbf{p}$相连，而弦的长度不超过该弧长。所以，曲线位于以$\mathbf{p}$为中心、半径为$L/2$的圆盘内。
:::

::: solution exr:gpc-closed-condition
1. 如果$\boldsymbol{\beta}$以周期$L$闭合，则$\mathbf{e}(\theta(L)) = \mathbf{T}(L) = \mathbf{T}(0) = \mathbf{e}(\theta(0))$，因此$\int_0^L \kappa = \theta(L) - \theta(0) \in 2\pi\mathbb{Z}$。
2. 对于$\kappa = 0$的积分是$0$，但$\boldsymbol{\beta}(s) = \mathbf{p}_0 + s\,\mathbf{e}(\theta_0)$是一条线。
3. 由于$\kappa$具有周期$L$，所以$\theta(s + L) - \theta(s) = \int_0^L \kappa$对所有$s$成立。如果这个量等于$2\pi n$，那么$\mathbf{e}(\theta)$具有周期$L$，并且$\boldsymbol{\beta}(s + L) - \boldsymbol{\beta}(s) = \int_s^{s+L} \mathbf{e}(\theta) = \int_0^L \mathbf{e}(\theta)$。所以$\boldsymbol{\beta}$具有周期$L$当且仅当这个积分等于$\mathbf{0}$。于是$\boldsymbol{\beta}' = \mathbf{e}(\theta)$也具有周期$L$。逆命题由第1部分和$\boldsymbol{\beta}(L) = \boldsymbol{\beta}(0)$得出。
4. 当$\lvert c \rvert < 1$、$\kappa > 0$和$\int_0^{2\pi} \kappa = 2\pi$时。如果$\boldsymbol{\beta}$是闭合的，那么它将是一个椭圆。当$c \ne 0$时，$\kappa' = -c\sin s$只在$s = 0$和$s = \pi$处为零，因此这个椭圆将有两个顶点，违背@thm:gpc-four-vertex。
:::

::: solution exr:gpc-parallel-curve
1. $\boldsymbol{\beta}_r' = \mathbf{T} - rJ\mathbf{T}' = \mathbf{T} - r\kappa_s J^2\mathbf{T} = (1 + r\kappa_s)\mathbf{T}$。由于$\kappa_s > 0$，速度$1 + r\kappa_s$是正的。单位切向量是$\mathbf{T}$，所以角函数仍是同一个$\theta$，并且根据@prop:gpc-angle-derivative，对于$\boldsymbol{\beta}_r$的弧长参数$\sigma$，其有向曲率为$d\theta/d\sigma = \kappa_s/(1 + r\kappa_s)$。
2. 长度为$\int_0^L (1 + r\kappa_s)\,ds = L + 2\pi r$，因为指标是$1$。
3. $(\boldsymbol{\beta} + rJ\mathbf{T})' = (1 - r\kappa_s)\mathbf{T}$，它在$\kappa_s = 1/r$处为$\mathbf{0}$。因此，内平行曲线是正则的，当且仅当$1/r$不是$\kappa_s$的取值，也就是$r < 1/\max\kappa_s$或$r > 1/\min\kappa_s$。在第二种情况下，它的方向是反向的。
:::

::: solution exr:gpc-curvature-bound
1. 由@thm:gpc-fenchel，$2\pi \le \int_0^L \kappa \le L/R$。
2. 由@eq:gpc-index-integral，$2\pi\lvert n \rvert = \lvert \int_0^L \kappa_s \rvert \le L/R$。
3. 半径为$R$的圆绕行$\lvert n \rvert$圈，其长度为$2\pi R\lvert n \rvert$，并有$\lvert \kappa_s \rvert = 1/R$。
:::

::: solution exr:gpc-epicycle-proof
1. $\boldsymbol{\gamma}' = ie^{it} + iak\,e^{ikt}$，所以$\lVert \boldsymbol{\gamma}' \rVert \ge \lvert 1 - a\lvert k \rvert \rvert > 0$。
2. 若$a\lvert k \rvert < 1$，写为$\boldsymbol{\gamma}' = ie^{it}\big(1 + ak\,e^{i(k-1)t}\big)$。第二个因子位于以$1$为圆心、半径为$a\lvert k \rvert < 1$的圆盘内，并且处于右半平面，因此它的主辐角连续，并且回到初始值。乘积的辐角等于各因子辐角之和，所以指标就是$ie^{it}$的指标，即$1$。若$a\lvert k \rvert > 1$，写为$\boldsymbol{\gamma}' = iak\,e^{ikt}\big(1 + e^{i(1-k)t}/(ak)\big)$。第二个因子仍位于以$1$为圆心、半径为$1/(a\lvert k \rvert) < 1$的圆盘内，并且$iak\,e^{ikt}$的角函数为$kt + c$。因此指标为$k$。
3. 它的复共轭是$e^{it} + 0.4\,e^{-2it}$，其中$k = -2$且$a\lvert k \rvert = 0.8 < 1$，因此指标为$1$。复共轭是关于实轴的反射，所以由@exr:gpc-reflection-sign可知，该曲线的指标为$-1$。
:::

::: solution exr:gpc-hemisphere-sharp
1. 赤道$(\cos t, \sin t, 0)$的长度为$2\pi$。当$\mathbf{m} = \pm\mathbf{e}_3$时，它的所有点都满足$\mathbf{x} \cdot \mathbf{m} = 0$。否则，$\mathbf{m}$在平面$z = 0$上的投影$\mathbf{m}'$不是$\mathbf{0}$，并且赤道上的点$-\mathbf{m}'/\lVert \mathbf{m}' \rVert$满足$\mathbf{x} \cdot \mathbf{m} < 0$。
2. 如果曲线不在任何开半球内，那么对每一个单位向量$\mathbf{m}$，它都有一个点满足$\mathbf{x} \cdot \mathbf{m} \le 0$，并且利用$-\mathbf{m}$，还有一个点满足$\mathbf{x} \cdot \mathbf{m} \ge 0$。由介值定理，它与大圆$\mathbf{x} \cdot \mathbf{m} = 0$相交。反之，位于半球$\mathbf{x} \cdot \mathbf{m} > 0$内的曲线不会与这个大圆相交。长度的上界是@lem:gpc-hemisphere。
3. 由@eq:scv-kappa-tau-any，任意参数下的曲率为$\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert/\lVert \boldsymbol{\gamma}' \rVert^3$，总曲率为$\int_0^{2\pi} \kappa\,\lVert \boldsymbol{\gamma}' \rVert\,dt$。用$4 \times 10^5$个点的求积公式，对$c = 0.1$得到$6.462$，对$c = 0.6$（@fig:gpc-indicatrix）得到$8.950$，对$c = 1$得到$10.107$。这些值都超过$2\pi \approx 6.283$，并且当$c \to 0$时，其值趋近于$2\pi$，此时曲线变为圆。
:::

::: solution exr:gpc-wirtinger
1. $\int_0^{2\pi} e^{i(l - k)s}\,ds$在$l = k$时为$2\pi$，否则为$0$。把$\overline{f}\,g$乘开并逐项积分。
2. $f' = \sum ik\,c_k e^{iks}$，所以由第1部分，$\frac{1}{2\pi}\int \lvert f' \rvert^2 = \sum k^2\lvert c_k \rvert^2 \ge \sum \lvert c_k \rvert^2 = \frac{1}{2\pi}\int \lvert f \rvert^2$，因为$c_0 = 0$，且对$k \ne 0$有$k^2 \ge 1$。等号成立当且仅当对$\lvert k \rvert \ge 2$有$c_k = 0$。
3. 分部积分并利用周期性，得到$\frac{1}{2\pi}\int z' e^{-iks} = ik\,\frac{1}{2\pi}\int z\,e^{-iks} = ikc_k$。由于$\lvert z' \rvert = 1$，由帕塞瓦尔等式得到$1 = \sum k^2\lvert c_k \rvert^2$。接下来，$\overline{z}\,z' = (xx' + yy') + i(xy' - yx')$，所以由@eq:gpc-area，有$A = \frac12\int_0^{2\pi} \operatorname{Im}(\overline{z}\,z')\,ds$。对$z, z'$应用帕塞瓦尔等式，得到$\frac{1}{2\pi}\int \overline{z}\,z' = \sum \overline{c_k}\,ikc_k = i\sum k\lvert c_k \rvert^2$，因此$A = \pi\sum k\lvert c_k \rvert^2$。
4. 对每个整数$k$，都有$k \le k^2$，等号仅在$k = 0$和$k = 1$时成立。所以$A \le \pi\sum k^2\lvert c_k \rvert^2 = \pi$。等号成立要求对所有其他$k$都有$c_k = 0$，因此$z = c_0 + c_1e^{is}$，是一个圆。
:::

::: solution exr:gpc-limacon-vertices
1. 取$\mathbf{e} = \mathbf{e}(t)$和$\mathbf{e}' = J\mathbf{e}$：有$\boldsymbol{\gamma}' = r'\mathbf{e} + rJ\mathbf{e}$和$\boldsymbol{\gamma}'' = (r'' - r)\mathbf{e} + 2r'J\mathbf{e}$。由于$\det(\mathbf{e}, J\mathbf{e}) = 1$，有$\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = 2r'^2 - r(r'' - r)$，以及$\lVert \boldsymbol{\gamma}' \rVert^2 = r'^2 + r^2$。使用@eq:gpc-signed-formula。
2. 取$r = b + \cos t$：有$r^2 + r'^2 = b^2 + 1 + 2b\cos t = D$和$r^2 + 2r'^2 - rr'' = b^2 + 2 + 3b\cos t = N$。然后$d\kappa_s/dt = -\sin t\,\big(3bD^{-3/2} - 3bN D^{-5/2}\big) = 3b\sin t\,(N - D)D^{-5/2}$，以及$N - D = 1 + b\cos t$。
3. 对于$b > 2$，由@chk:gpc-four-vertex可知曲线是卵形线。它的顶点在$\sin t = 0$，即点$t = 0$和$t = \pi$，以及在$\cos t = -1/b$，即另外两个点。在这四个顶点中的每一个处，$d\kappa_s/dt$都改变符号。对于$1 < b < 2$，蚶线仍是简单的，因为$r > 0$，但在$t = \pi$附近有$\kappa_s < 0$，因此它不凸。它仍有同样的四个顶点，正如克内泽定理所预测的那样。
:::

::: solution exr:gpc-rotation-compute
用$2000$个点时，程序返回$1$、$1$和$3$；根据$k = 3$，@exr:gpc-epicycle-proof预测$a < \frac13$的指标为$1$，$a > \frac13$的指标为$3$。用$100$个点并让$a$以$0.001$为步长时，它只在$a = 0.334$和$a = 0.335$处失败，此时它返回$1$而不是$3$。当$a$略大于$\frac13$时，曲线有三个小环，位于$\boldsymbol{\gamma}'$几乎为$\mathbf{0}$的点附近。这些小环比两个采样点之间的距离还小，所以多边形没有环，其真实指标为$1$。
:::

::: solution exr:gpc-lean
这些积分是 Mathlib 中的`integral_cos`和`integral_sin`，接着是$\sin$和$\cos$在$0$和$2\pi$处的值：

```lean
open Real in
example : (∫ s in (0:ℝ)..2 * π, cos s) = 0 ∧ (∫ s in (0:ℝ)..2 * π, sin s) = 0 ∧
    (∫ s in (0:ℝ)..2 * π, (1:ℝ)) = 2 * π := by
  refine ⟨?_, ?_, ?_⟩
  · rw [integral_cos]; simp
  · rw [integral_sin]; simp
  · simp
```

前两个积分是$\boldsymbol{\beta}(2\pi) - \boldsymbol{\beta}(0)$，在@eq:gpc-rebuild中取$\kappa = 1$和$\theta_0 = 0$时，所以曲线是闭合的。第三个是总曲率$\int_0^{2\pi} \kappa\,ds$，它等于$2\pi$，所以指标为$1$。
:::

::: solution exr:gpc-hopf-paper
在第1节中，霍普夫把一个在以某点为中心的星形集上连续映射提升到圆周上。他沿每条从中心出发的射线进行提升，并利用一致连续性证明提升的连续性，这与我们对@thm:gpc-lifting的证明相同，其中用的是从$\mathbf{p}_0$出发的线段。在第2节中，他取参数对的三角形，从曲线上纵坐标最小的点出发，让弦的方向沿着另外两条边变化。于是弦的方向在上半圆转过$\pi$，在下半圆转过$\pi$，从而得到$\pm 2\pi$。他把这个定理归功于黎曼1857年的《阿贝尔函数论》，并提到 G. N. 沃森在1916年首次给出了带适当假设的明确陈述和证明。第4节讨论角点和尖点，如@thm:gpc-hopf-piecewise中那样。
:::

::: solution exr:gpc-whitney-paper
定理1：两条闭正则曲线可以通过闭正则曲线连续形变为彼此，当且仅当它们有相同的旋转数。惠特尼说，这个定理及其证明是 W. C. 格劳斯坦提出的。定理2针对正规曲线，即只有有限多个交叉点、每个交叉都是简单交叉的曲线，并且起点在外侧。它的旋转角是$2\pi(\mu + N^+ - N^-)$。这里$\mu = \pm 1$取决于曲线在起点处的方向，而$N^+$和$N^-$分别计算两种交叉的次数。一个交叉属于哪一种，取决于两条分支被经过的先后顺序。简单闭曲线没有交叉，所以它的指标$\mu = \pm 1$是@thm:gpc-hopf。8字形曲线有一个交叉，它的指标$0$是$\mu \mp 1$。蚶线有一个交叉，它的指标$2$是$1 + 1$。
:::

::: solution exr:gpc-hurwitz-paper
第2节讨论凸曲线。赫维茨把$L^2/4\pi - F$写成傅里叶系数的非负项之和，由此得到不等式，等号仅在所有这些项都为零时成立，此时曲线是圆。第6节不再要求凸性。对于任意一条以弧长为比例的参数化的可求长闭曲线，他把$x$和$y$展开，系数分别为$a_k, b_k$和$a'_k, b'_k$，得到$L^2 = 2\pi^2\sum k^2(a_k^2 + a_k'^2 + b_k^2 + b_k'^2)$和$F = \pi\sum k(a_k b'_k - a'_k b_k)$。由于$2\lvert a_k b'_k - a'_k b_k \rvert \le a_k^2 + a_k'^2 + b_k^2 + b_k'^2$和$k \le k^2$，这给出$L^2 \ge 4\pi F$，如@exr:gpc-wirtinger中那样。等号成立要求所有$k \ge 2$的系数都为零，这就只剩圆。第1节给出了这个证明所需的有界可积函数的帕塞瓦尔定理。
:::

::: solution exr:gpc-four-vertex-survey
设$C$为包含该曲线的最小圆，半径为$R$。若所有接触点都位于$C$的一个开半圆内，将$C$稍微移离这些点就能让曲线松开，之后便会有一个更小的圆包含它。因此，接触集至少由两段组成，或者是一段$C$的弧。在每个接触点处，曲线从内部与$C$相切，所以该处的曲率至少为$1/R$。在相邻两段接触之间，曲线位于$C$内部，并且在某处曲率小于$1/R$。因此，$\kappa_s$在每段接触附近有局部极大值，在相邻接触段之间有局部极小值，而$n$段接触产生$2n$个顶点。弧的情形还可用一个补充论证处理。两种证明都把曲线与一个简单图形作比较。我们的证明用一条经过$\kappa_s'$变号的两点的直线，并用@lem:gpc-moment的积分。Osserman 的证明用一个圆，并比较接触点处的曲率。
:::
