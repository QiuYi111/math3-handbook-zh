---
title: 答案与解法
---

## 自我检测

::: answer chk:ffm-definition
1. $\mathbf{x}_u = (1, 0, h_u)$和$\mathbf{x}_v = (0, 1, h_v)$，所以$E = 1 + h_u^2$，$F = h_u h_v$和$G = 1 + h_v^2$。
2. $\mathbf{x}_r = (\cos\theta, \sin\theta, 1)$和$\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$，所以$E = 2$，$F = 0$和$G = r^2$。这是@prop:ffm-revolution具有轮廓$(r, r)$且参数顺序不同的情形。
:::

::: answer chk:ffm-lengths-angles
1. 平行线$v = v_0$在$u$中的速度为$\sqrt{E} = A + R\cos v_0$，因此其长度为$2\pi(A + R\cos v_0)$。经线的速度为$\sqrt{G} = R$，因此其长度为$2\pi R$。
2. 曲线$\theta = \varphi$的速度为$\mathbf{x}_\theta + \mathbf{x}_\varphi$。在赤道$E = G = 1$和$F = 0$处，因此由@eq:ffm-angle可知，它以速度$\mathbf{x}_\theta$与赤道相交，夹角为$\cos\vartheta = 1/\sqrt2$，即$45^\circ$。
:::

::: answer chk:ffm-area
1. $\mathbf{x}_u = (1, 0, v)$和$\mathbf{x}_v = (0, 1, u)$得出$EG - F^2 = (1 + v^2)(1 + u^2) - u^2v^2 = 1 + u^2 + v^2$。面积是$\int_0^1\!\int_0^1 \sqrt{1 + u^2 + v^2}\,du\,dv$。被积函数在除一个点外都大于$1$，因此面积大于$1$。
2. 由@ex:ffm-cap可知，该曲面带的面积为$2\pi(\sin 30^\circ + \sin 30^\circ) = 2\pi$，是$4\pi$的一半。
:::

::: answer chk:ffm-isometries
1. 是的。这个映射是正交矩阵所给线性映射的限制，因此它的微分保持内积，并且它就是自身的逆。
2. 从$(0, 0, 0)$到$(2\pi, 0, 0)$的线段映到圆柱面的圆$v = 0$上，这个圆是闭合的。它的长度是$2\pi$。
:::

::: answer chk:ffm-conformal
1. 它的微分是$2I$，因此$\langle d\boldsymbol{\varphi}(\mathbf{w}_1), d\boldsymbol{\varphi}(\mathbf{w}_2) \rangle = 4\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$，这个映射是共形的，$\lambda = 2$。它把面积放大$4$倍，所以不是等积映射。
2. $\lambda = 1/\cos 45^\circ = \sqrt2$。面积放大$\lambda^2 = 2$倍。
:::

::: answer chk:ffm-maps
1. 矩阵$\operatorname{diag}(2, 1)$的奇异值为$2$和$1$。指示曲线是椭圆$x^2/4 + y^2 = 1$，其宽度是高度的两倍。
2. 由表可知，沿纬线$\sigma = 1/\cos 60^\circ = 2$，沿经线$1$。面积放大$\sigma_1\sigma_2 = 2$倍。
:::

## 练习题

::: solution exr:ffm-ellipsoid
我们有$\mathbf{x}_u = (-a\cos v\sin u, \ b\cos v\cos u, \ 0)$和$\mathbf{x}_v = (-a\sin v\cos u, \ -b\sin v\sin u, \ c\cos v)$。所以
$$ \begin{gathered} E = \cos^2 v\,(a^2\sin^2 u + b^2\cos^2 u) , \qquad F = (a^2 - b^2)\sin u\cos u\sin v\cos v , \\ G = \sin^2 v\,(a^2\cos^2 u + b^2\sin^2 u) + c^2\cos^2 v . \end{gathered} $$
因子$\sin u\cos u\sin v\cos v$在坐标图的某个开部分上不恒为$0$，因此$F = 0$处处成立，当且仅当$a = b$，即椭球面绕$z$轴旋转对称。
:::

::: solution exr:ffm-loxodrome-length
以纬度为参数，$\theta' = \tan\beta/\cos\varphi$，由@eq:ffm-sphere可知速度为$\sqrt{\cos^2\varphi\,\theta'^2 + 1} = \sqrt{\tan^2\beta + 1} = 1/\cos\beta$。因此长度为$(\varphi_1 - \varphi_0)/\cos\beta$。从南极到北极，纬度的变化区间长度为$\pi$，对应长度为$\pi/\cos 75^\circ \approx 12.14$，约为两极间一条经线长度的$3.9$倍。由于两极处$\psi(\varphi) \to \pm\infty$，$\theta$无界，所以等角航线在每个极点周围无限次盘旋。
:::

::: solution exr:ffm-band
由@eq:ffm-sphere可知，面积为$\int_0^{2\pi}\!\int_{\varphi_0}^{\varphi_1} \cos\varphi\,d\varphi\,d\theta = 2\pi(\sin\varphi_1 - \sin\varphi_0)$。在回归线之间，面积为$4\pi\sin 23.44^\circ$，所以比例是$\sin 23.44^\circ \approx 0.398$，约为五分之二。
:::

::: solution exr:ffm-cone
1. $\mathbf{x}_r = (\sin\alpha\cos\theta, \sin\alpha\sin\theta, \cos\alpha)$是一个单位向量，而$\mathbf{x}_\theta = r\sin\alpha\,(-\sin\theta, \cos\theta, 0)$与它正交。因此$E = 1$、$F = 0$和$G = r^2\sin^2\alpha$。
2. 设 $s = \sin\alpha$。则 $\bar{\mathbf{x}}_r = (\cos s\theta, \sin s\theta, 0)$ 和 $\bar{\mathbf{x}}_\theta = rs\,(-\sin s\theta, \cos s\theta, 0)$，所以 $\bar E = 1$，$\bar F = 0$ 和 $\bar G = r^2 s^2$。在 $U = (0, \infty) \times (\theta_0, \theta_0 + 2\pi)$ 上，两个映射都是坐标图，因为 $s < 1$ 保持 $\bar{\mathbf{x}}$ 一一对应。由 @thm:ffm-isometry-criterion，$\bar{\mathbf{x}} \circ \mathbf{x}^{-1}$ 是 $\mathbf{x}(U)$ 到 $\bar{\mathbf{x}}(U)$ 的等距映射。$C$ 中每个点都位于这样的集合中。
3. 像是平面上以原点为顶点的开扇形，顶角为$2\pi\sin\alpha$。把纸锥沿一条母线剪开，可以展平成圆心角为这个角的扇形，并且各点到顶点的距离不变。
:::

::: solution exr:ffm-meridians
1. 经线$\varphi \mapsto \mathbf{x}(\theta_i, \varphi)$的速度为$(-\sin\varphi\cos\theta_i, -\sin\varphi\sin\theta_i, \cos\varphi)$，在$\varphi = \pi/2$处等于$(-\cos\theta_i, -\sin\theta_i, 0)$。这两个向量是单位向量，内积为$\cos\theta_1\cos\theta_2 + \sin\theta_1\sin\theta_2 = \cos(\theta_2 - \theta_1)$，所以夹角是$\theta_2 - \theta_1$。
2. 极点不在坐标图的像中。在$\varphi = \pi/2$处，公式给出$E = 0$和$\mathbf{x}_\theta = \mathbf{0}$，因此坐标图在该处不正则，无法使用@eq:ffm-angle。
3. 向量$\mathbf{x}_\theta/\cos\varphi$和$\mathbf{x}_\varphi$构成切平面的一组标准正交基。速度与第二个向量成角$\beta$，因此与第一个向量成角$\pi/2 - \beta$，第一个向量所指的就是纬线方向。
:::

::: solution exr:ffm-revolution-area
1. 由@prop:ffm-revolution可知，$EG - F^2 = f^2$。所以面积是$\int_c^d\!\int_0^{2\pi} f(s)\,du\,ds = 2\pi\int_c^d f\,ds$。利用$L = d - c$和$\bar f = \frac{1}{L}\int_c^d f\,ds$，面积为$2\pi\bar f L$。
2. 环面的轮廓是$f = A + R\cos(s/R)$，$0 \le s \le 2\pi R$，其中$L = 2\pi R$，$\bar f = A$。它的面积是$4\pi^2 AR$。球面对应于$f = \cos s$，定义在$[-\pi/2, \pi/2]$上，并且$2\pi\int\cos s\,ds = 4\pi$。
:::

::: solution exr:ffm-mercator-formulas
1. 由$e^{Y} = \tan(\pi/4 + \varphi/2)$可得$\varphi = 2\arctan e^{Y} - \pi/2$。高度分别为$\psi(30^\circ) = 0.5493$、$\psi(60^\circ) = 1.3170$和$\psi(80^\circ) = 2.4362$。纬度$80^\circ$处的纬线高度是纬度$30^\circ$处的四倍多。
2. 面积乘以$\lambda^2 = 1/\cos^2 72^\circ \approx 10.5$。
3. 图像是一条从$(0, 0)$到$(\pi/2, \psi(60^\circ)) = (1.5708, 1.3170)$的线段。它与竖直方向的夹角为$\tan\beta = 1.5708/1.3170 = 1.1927$，因此$\beta \approx 50.0^\circ$。由@exr:ffm-loxodrome-length可知，该路径在单位球面上的长度为$(\pi/3)/\cos\beta \approx 1.6299$，即在地球上约为$10\,384$公里。
:::

::: solution exr:ffm-isometry-revolution
1. $\bar f'^2 + \bar g'^2 = c^2 f'^2 + 1 - c^2 f'^2 = 1$.
2. 由@prop:ffm-revolution可知，$\mathbf{x}$的系数是$E = f^2$、$F = 0$、$G = 1$，$\bar{\mathbf{x}}$的系数是$\bar E = c^2 f^2$、$\bar F = 0$、$\bar G = 1$。映射$\mathbf{y}(u, s) = \bar{\mathbf{x}}(u/c, s)$满足$\mathbf{y}_u = \bar{\mathbf{x}}_u/c$和$\mathbf{y}_s = \bar{\mathbf{x}}_s$，所以它的系数是$f^2$、$0$、$1$。在$u$的宽度小于$2\pi\min(1, c)$的条带内，$\mathbf{x}$和$\mathbf{y}$都是坐标图，且@thm:ffm-isometry-criterion适用。
3. 这里$f = \cos s$，$\lvert f' \rvert = \lvert \sin s \rvert$。当$c = \frac12$时，条件对所有$s \in (-\pi/2, \pi/2)$成立，因此球面去掉两极后，与满足$\bar f = \frac12\cos s$的曲面局部等距。轮廓在两端以一定角度与轴相交，因为$\bar f' \to \mp\frac12$，所以这个曲面是纺锤形，两端各有一个锥点。它的纬线长度只有球面的一半，球面绕它缠了两圈。当$c = 2$时，条件是$\lvert \sin s \rvert < \frac12$，即纬度在$\pm 30^\circ$之间的带。新曲面有$\bar f = 2\cos s$，是一个桶形曲面，它的轮廓在边缘变为水平，而这条带覆盖它的一半。
:::

::: solution exr:ffm-angle-linear
向量$\mathbf{e}_1 + \mathbf{e}_2$和$\mathbf{e}_1 - \mathbf{e}_2$互相垂直，所以$0 = \langle L\mathbf{e}_1 + L\mathbf{e}_2, L\mathbf{e}_1 - L\mathbf{e}_2 \rangle = \lVert L\mathbf{e}_1 \rVert^2 - \lVert L\mathbf{e}_2 \rVert^2$。设$\lambda = \lVert L\mathbf{e}_1 \rVert = \lVert L\mathbf{e}_2 \rVert > 0$。由于$L\mathbf{e}_1 \perp L\mathbf{e}_2$，对$\mathbf{w}_i = a_i\mathbf{e}_1 + b_i\mathbf{e}_2$可得$\langle L\mathbf{w}_1, L\mathbf{w}_2 \rangle = \lambda^2(a_1a_2 + b_1b_2) = \lambda^2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$。

设$\boldsymbol{\varphi}$保持曲线的角度。在$\mathbf{p}$处的每个切向量都是一条曲线的速度向量，所以$d\boldsymbol{\varphi}_{\mathbf{p}}$把正交向量映成正交向量。由第一部分可知，存在某个$\lambda(\mathbf{p})$使@eq:ffm-conformal成立。在坐标图中，$\lambda^2 = \lVert d\boldsymbol{\varphi}(\mathbf{x}_u) \rVert^2 / E$是光滑的，所以$\boldsymbol{\varphi}$是共形的。
:::

::: solution exr:ffm-stereo-circles
1. 将$x = 2u/(1 + r^2)$、$y = 2v/(1 + r^2)$、$z = (r^2 - 1)/(r^2 + 1)$代入平面方程并乘以$1 + r^2$，得到$2au + 2bv + c(r^2 - 1) = d(r^2 + 1)$，这就是该平面的方程。由于$\pi_{\mathbf{n}}$是到该平面的双射，它的像正好是这个集合。
2. 圆恰好经过$\mathbf{n} = (0, 0, 1)$当且仅当$c = d$。此时方程为$au + bv = c$，这是一条直线，因为$a^2 + b^2 > d^2 - c^2 = 0$。若$c \ne d$，则除以$c - d$并配方。圆心是$-(a, b)/(c - d)$，半径的平方为
$$ \frac{a^2 + b^2}{(c - d)^2} + \frac{c + d}{c - d} = \frac{a^2 + b^2 + c^2 - d^2}{(c - d)^2} > 0 . $$
3. 原点位于像上当且仅当$c + d = 0$，即当平面包含南极$(0, 0, -1)$时。南极映射到原点。
:::

::: solution exr:ffm-sphere-plane
1. 局部微分同胚的复合仍是局部微分同胚。若$\boldsymbol{\varphi}$和$\boldsymbol{\chi}$的缩放因子分别为$\lambda$和$\mu$，则链式法则给出$\langle d\boldsymbol{\chi}\,d\boldsymbol{\varphi}\,\mathbf{w}_1, d\boldsymbol{\chi}\,d\boldsymbol{\varphi}\,\mathbf{w}_2 \rangle = (\mu \circ \boldsymbol{\varphi})^2\lambda^2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$。
2. 由$\boldsymbol{\epsilon}_X = e^{Y}(-\sin X, \cos X)$和$\boldsymbol{\epsilon}_Y = e^{Y}(\cos X, \sin X)$可得$\bar E = \bar G = e^{2Y}$和$\bar F = 0$。恒等坐标图有$E = G = 1$和$F = 0$，而由@thm:ffm-conformal-criterion可得在$\boldsymbol{\epsilon}$是一对一映射的每个集合上的缩放因子为$e^{Y}$。因此$\boldsymbol{\epsilon}$是共形局部微分同胚。
3. 点$\mathbf{x}(\theta, \varphi)$先映到$(\theta, \psi)$，再映到$e^{\psi}(\cos\theta, \sin\theta)$。这里$e^{\psi} = \tan(\pi/4 + \varphi/2) = (1 + \sin\varphi)/\cos\varphi = \cos\varphi/(1 - \sin\varphi)$。由@eq:rsf-stereo$\pi_{\mathbf{n}}(\mathbf{x}(\theta, \varphi)) = (\cos\varphi\cos\theta, \cos\varphi\sin\theta)/(1 - \sin\varphi)$，结果是同一个点。因此，$\pi_{\mathbf{n}}$在$C$之外是共形的，缩放因子为$e^{\psi}/\cos\varphi = 1/(1 - \sin\varphi)$，与@prop:ffm-stereographic-conformal一致。由@prop:rsf-stereographic，它把$S^2 \setminus \{\mathbf{n}\}$映到平面上，南极点映到原点。因此，球面去掉两个极点后，映到平面去掉原点。
:::

::: solution exr:ffm-mercator-1569
1. 该地图保持经线竖直，并按经度等距排布，所以长度为$2\pi\cos\varphi$的纬线画出的长度为$2\pi$，水平缩放为$\sec\varphi$。由@eq:ffm-loxodrome，等角航线满足$d\theta/d\varphi = \tan\beta\sec\varphi$，因此在高度为$Y(\varphi)$的图上，其斜率为$dY/dX = Y'(\varphi)\cos\varphi/\tan\beta$。该斜率在每条等角航线上保持不变，当且仅当$Y'\cos\varphi$为常数；而赤道上的缩放$1$给出$Y' = \sec\varphi$。于是赖特的和是$\int_0^{n\Delta}\sec\varphi\,d\varphi = \psi(n\Delta)$的黎曼和。
2. 取$\Delta = 1^\circ$时，右端点之和是$1.32577$，中点之和是$1.31691$。值$\psi(60^\circ) = 1.31696$介于两者之间。第一个误差约为$9 \cdot 10^{-3}$，第二个约为$4 \cdot 10^{-5}$。
:::

::: solution exr:ffm-lambert
1. 该平面地图$\bar{\mathbf{x}}(\theta, \varphi) = (\theta, \sin\varphi, 0)$具有$\bar E = 1$、$\bar F = 0$和$\bar G = \cos^2\varphi$。因此由@eq:ffm-sphere得$\bar E\bar G - \bar F^2 = \cos^2\varphi = EG - F^2$，且@eq:ffm-equiareal成立。该映射是先将@thm:ffm-archimedes投影，再经@sec:ffm-isometries中圆柱到平面的局部等距映射得到。
2. 距极点距离$\varepsilon = \pi/2 - \varphi$时，球面有坐标图$(\sin\varepsilon\cos\theta, \sin\varepsilon\sin\theta, \cos\varepsilon)$，其中$E = \sin^2\varepsilon$、$F = 0$、$G = 1$。其像坐标图$\rho(\varepsilon)(\cos\theta, \sin\theta, 0)$有$\bar E = \rho^2$、$\bar F = 0$、$\bar G = \rho'^2$。因此@eq:ffm-equiareal说明$\rho^2\rho'^2 = \sin^2\varepsilon$，即当$\rho$递增时$\rho\rho' = \sin\varepsilon$。结合$\rho(0) = 0$得到$\frac12\rho^2 = 1 - \cos\varepsilon = 2\sin^2(\varepsilon/2)$，所以$\rho = 2\sin(\varepsilon/2)$。
3. 当$\varepsilon$取遍$[0, \pi)$时，$\rho$取遍$[0, 2)$。半径为$2$的圆盘面积为$4\pi$，等于球面的面积。
:::

::: solution exr:ffm-gauss1825
1. 由$(d\theta + i\,d\psi)(d\theta - i\,d\psi) = d\theta^2 + d\psi^2$和$d\psi = d\varphi/\cos\varphi$可知，右边是$\cos^2\varphi\,d\theta^2 + d\varphi^2$。在坐标$(\theta, \psi)$下，这表示$E = G = \cos^2\varphi$和$F = 0$。
2. 对$w^k$，$\psi$中的导数是$\theta$中导数的$i$倍，因此$X_\psi + iY_\psi = i(X_\theta + iY_\theta)$，这给出两个方程。坐标图$(\theta, \psi) \mapsto (X, Y, 0)$有$\bar E = X_\theta^2 + Y_\theta^2$、$\bar F = X_\theta X_\psi + Y_\theta Y_\psi = -X_\theta Y_\theta + Y_\theta X_\theta = 0$和$\bar G = Y_\theta^2 + X_\theta^2 = \bar E$，其雅可比行列式为$X_\theta Y_\psi - X_\psi Y_\theta = \bar E$。在$\bar E \ne 0$处，该映射是局部微分同胚，且@thm:ffm-conformal-criterion成立，其中$\mu^2 = \bar E/\cos^2\varphi$。
3. $f(w) = w$给出$X = \theta$和$Y = \psi$，即墨卡托投影。又由@exr:ffm-sphere-plane，$e^{i(\theta - i\psi)} = e^{\psi + i\theta} = e^{\psi}(\cos\theta + i\sin\theta)$等于$\pi_{\mathbf{n}}$。
:::

::: solution exr:ffm-mesh-area
1. 该程序打印这些误差。

| $n$ | 中点 | $\pi^3/(6n^2)$ | 网格 | 组合 |
|---|---|---|---|---|
| $25$ | $8.272 \cdot 10^{-3}$ | $8.268 \cdot 10^{-3}$ | $-4.130 \cdot 10^{-2}$ | $1.03 \cdot 10^{-5}$ |
| $50$ | $2.067 \cdot 10^{-3}$ | $2.067 \cdot 10^{-3}$ | $-1.033 \cdot 10^{-2}$ | $6.46 \cdot 10^{-7}$ |
| $100$ | $5.168 \cdot 10^{-4}$ | $5.168 \cdot 10^{-4}$ | $-2.584 \cdot 10^{-3}$ | $4.04 \cdot 10^{-8}$ |
| $200$ | $1.292 \cdot 10^{-4}$ | $1.292 \cdot 10^{-4}$ | $-6.460 \cdot 10^{-4}$ | $2.52 \cdot 10^{-9}$ |

网格误差是中点误差的$-4.99$到$-5.00$倍。被积函数$\cos\varphi$与$\theta$无关，且$\varphi$中的中点和为$h/\sin(h/2) = 2 + h^2/12 + \dots$，其中$h = \pi/n$。因此，中点误差为$4\pi h^2/24 + \dots = \pi^3/(6n^2) + \dots$。
2. 该组合消去了$1/n^2$阶的项。每次把 \(n\) 加倍，其误差缩小为原来的$16$分之一，因此它是$1/n^4$阶的。
3. 在环面上，被积函数$R(A + R\cos v)$与$u$无关，且$\cos v$在整个周期内等间距中点上的和为$0$。因此中点和等于积分，唯一的误差来自差值和舍入。
:::

::: solution exr:ffm-lean
$2 \times 2$矩阵的行列式是$ad - bc$；把两边的和展开后，两边都是六个坐标的多项式，因此`ring`能完成目标。对于第二部分，左边减右边等于$(\sin^2 u + \cos^2 u)(\cosh^2 v - \sinh^2 v - 1) + (\sin^2 u + \cos^2 u - 1)$，可由`linear_combination`验证。

```lean
open Matrix in
example (a b : Fin 3 → ℝ) (u v : ℝ) :
    !![a ⬝ᵥ a, a ⬝ᵥ b; a ⬝ᵥ b, b ⬝ᵥ b].det
        = (a 1 * b 2 - a 2 * b 1) ^ 2 + (a 2 * b 0 - a 0 * b 2) ^ 2 + (a 0 * b 1 - a 1 * b 0) ^ 2 ∧
      (-(Real.cosh v * Real.sin u)) ^ 2 + (Real.cosh v * Real.cos u) ^ 2
        = (-(Real.sinh v * Real.sin u)) ^ 2 + (Real.sinh v * Real.cos u) ^ 2 + 1 := by
  constructor
  · simp only [Matrix.det_fin_two_of, dotProduct, Fin.sum_univ_three]
    ring
  · linear_combination (Real.sin u ^ 2 + Real.cos u ^ 2) * Real.cosh_sq v + Real.sin_sq_add_cos_sq u
```
:::
