---
title: 答案与解法
---

## 自我检测

::: answer chk:scv-any-parameter
1. $\boldsymbol{\gamma}' = (-2\sin t, 2\cos t, 1)$、$\boldsymbol{\gamma}'' = (-2\cos t, -2\sin t, 0)$和$\boldsymbol{\gamma}''' = (2\sin t, -2\cos t, 0)$。所以$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (2\sin t, -2\cos t, 4)$，结合$\lVert \cdot \rVert^2 = 20$，其行列式为$4$。然后$\kappa = \sqrt{20}/5^{3/2} = 2/5$和$\tau = 4/20 = 1/5$。@ex:cur-helix-frenet与$r = 2$及$c = 1$相组合得到$r/(r^2 + c^2) = 2/5$和$c/(r^2 + c^2) = 1/5$。
2. 因为$\boldsymbol{\delta}(t) = \boldsymbol{\gamma}(2t)$，有$\boldsymbol{\delta}' = 2\boldsymbol{\gamma}'$和$\boldsymbol{\delta}'' = 4\boldsymbol{\gamma}''$，所以$\boldsymbol{\delta}' \times \boldsymbol{\delta}'' = 8\,\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$。副法向量不变，并且因子$8$在$\kappa$中与$\lVert \boldsymbol{\delta}' \rVert^3 = 8\lVert \boldsymbol{\gamma}' \rVert^3$相消。
3. 在$t = \pi/4$：$\boldsymbol{\gamma}' = (-\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}, -2)$，$\boldsymbol{\gamma}'' = (-\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}, 0)$，$\boldsymbol{\gamma}''' = (\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}, 8)$。叉积是$(-\sqrt{2}, \sqrt{2}, 1)$，其平方范数为$5$，与$\boldsymbol{\gamma}'''$的点积为$-1 - 1 + 8 = 6$。所以$\tau = 6/5$。
:::

::: answer chk:scv-canonical
1. 在$t = 0$处，该点的坐标为$(1, 0, 0)$，$\boldsymbol{\gamma}' = (0, 1, 1)$和$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, -1, 1)$。法平面是$y + z = 0$，密切平面是$z = y$。
2. 由@eq:scv-canonical可知，$\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$的$\mathbf{B}$坐标为$\kappa\tau s^3/6 + O(s^4)$。对于小的$s > 0$，该坐标为负，因此点位于$-\mathbf{B}$指向的一侧。
3. 到切线的距离是垂直于$\mathbf{T}$的部分的长度，即$(\kappa s^2/2 + O(s^3))\mathbf{N} + O(s^3)\mathbf{B}$的长度。这个长度是$\kappa s^2/2 + O(s^3)$。
:::

::: answer chk:scv-rigid-motions
1. 第一个变换的矩阵行分别为$(0, 1, 0)$、$(1, 0, 0)$、$(0, 0, 1)$，行列式为$-1$，因此是瑕变换。第二个变换是绕$z$轴旋转$\pi$，行列式为$1$，再进行平移，因此是正变换。
2. 不对。映射$M(\mathbf{x}) = \lVert \mathbf{x} \rVert\,\mathbf{e}_1$保持范数，但$M(\mathbf{e}_1) = M(\mathbf{e}_2)$，而$\lVert \mathbf{e}_1 - \mathbf{e}_2 \rVert = \sqrt{2}$。
3. 这条曲线是扭曲三次曲线在反射$(x, y, z) \mapsto (-x, y, z)$下的像，该反射是不正交的。由@prop:scv-invariance可知，它在$t = 0$处的扭率是$-3$，与@ex:scv-twisted-cubic中的值相反。
:::

::: answer chk:scv-linear-ode
1. $y_0 = 1$，$y_1 = 1 + s^2$，$y_2 = 1 + s^2 + s^4/2$，$y_3 = 1 + s^2 + s^4/2 + s^6/6$。这些是$e^{s^2}$的部分和，并且$(e^{s^2})' = 2se^{s^2}$。
2. 函数$\mathbf{0}$是一个解，且由@thm:scv-linear-ode可知它是唯一的解。
3. $Z = X - Y$解$Z' = A(s)Z$时使用$Z(s_1) = \mathbf{0}$。将第2部分应用于$s_0 = s_1$。
:::

::: answer chk:scv-fundamental
1. 由@cor:scv-helix-unique可知，具有$\kappa = 2$和$\tau = 0$的曲线是半径为$1/2$的圆，以单位速度运动。具有$\kappa = 1$和$\tau = -1$的曲线是具有$r = 1/2$和$c = -1/2$的螺旋线，向左旋转，经适当的刚体变换后可得。
2. 它给出$F(F')^{\mathsf T} = FF^{\mathsf T}K^{\mathsf T} = -PK$。没有它，该系统是$P' = KP + PK^{\mathsf T}$，而$I$仅在$K + K^{\mathsf T} = 0$时才能求解。
3. 挠率在$0$处跳跃，因此定理不能在$\mathbb{R}$上应用。把它分别应用在$(-\infty, 0]$和$[0, \infty)$上，在$0$处取相同的点和标架。当$s \le 0$时，曲线沿一个单位圆运动。当$s \ge 0$时，曲线离开圆所在的平面，沿着一条满足$r = c = 1/2$的螺旋线延伸，并在连接处与圆相切。曲线在$0$处是$C^2$类但$C^3$类。
:::

::: answer chk:scv-special
1. 于是$\rho' = 0$。在$\tau \ne 0$处，@eq:scv-spherical给出$\rho\tau = 0$，这是错的。所以$\tau = 0$处处成立，曲线位于一个平面内，并且是该平面内的圆。其半径$1/\kappa$至多为$r$。
2. 不。由@ex:scv-twisted-cubic，$\tau/\kappa$在$t = 0$处为$3/2$，在$t = 1$处为$3 \cdot 14^{3/2}/(38\sqrt{19}) \approx 0.95$，所以它不是常数（@thm:scv-lancret）。
3. 所有曲率中心都是这个圆的圆心，所以渐屈线是一个点。这与@prop:scv-evolute-centres一致，其中条件$\kappa' \ne 0$不满足。
:::

::: answer chk:scv-numeric
1. 计算出的$\mathbf{B}$经归一化后，不必与$\mathbf{T}$和$\mathbf{N}$正交。向量$\mathbf{T} \times \mathbf{N}$是单位向量，且同时与二者正交，使该基组成为合适的基。
2. 这里$\omega = 1$和$L = 10^6 \cdot 0.01 = 10^4$，所以漂移大约是$10^4 \cdot 10^{-10}/72 \approx 1.4 \times 10^{-8}$。
:::

## 解答

::: solution exr:scv-three-curves
1. $\boldsymbol{\gamma}' = 3(1 - t^2, 2t, 1 + t^2)$的长度是$3\sqrt{2}(1 + t^2)$，并且$\kappa = \tau = 1/(3(1 + t^2)^2)$。
2. $\boldsymbol{\gamma}' = (e^t, -e^{-t}, \sqrt{2})$的弧长为$e^t + e^{-t} = 2\cosh t$，且$\kappa = \sqrt{2}/(4\cosh^2 t)$和$\tau = -\kappa$。
3. $\boldsymbol{\gamma}' = (\sinh t, \cosh t, 1)$的弧长为$\sqrt{2}\cosh t$，且$\kappa = \tau = 1/(2\cosh^2 t)$。

每种情况下$\tau/\kappa = \pm 1$都是常数，因此这三条曲线都是广义螺旋线，其中$\theta = \pi/4$或$3\pi/4$。轴线分别是$(0, 0, 1)$、$(1, -1, 0)/\sqrt{2}$和$(0, 1, 0)$：例如在第三种情况下，$\mathbf{T} \cdot (0, 1, 0) = 1/\sqrt{2}$。
:::

::: solution exr:scv-twisted-cubic-planes
在$t = 1$处，点的坐标是$(1, 1, 1)$，$\boldsymbol{\gamma}' = (1, 2, 3)$和$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6, -6, 2)$。因此$\mathbf{T} \parallel (1, 2, 3)$、$\mathbf{B} \parallel (3, -3, 1)$和$\mathbf{N} \parallel \mathbf{B} \times \mathbf{T} \parallel (-11, -8, 9)$。密切平面是$3x - 3y + z = 1$，法平面是$x + 2y + 3z = 6$，从切平面是$11x + 8y - 9z = 10$。
:::

::: solution exr:scv-rigid-matrix
1. 矩阵$Q$的列向量是$\mathbf{T}$、$\mathbf{N}$、$\mathbf{B}$，它把$\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$映到这些列向量上。因此$M(x, y, z) = (z + 1, \, x + 2, \, y + 3)$。矩阵$Q$循环置换坐标，且$\det Q = 1$。
2. 设$Q = F_2^{\mathsf T}F_1$。它是正交矩阵的乘积，因此是正交矩阵，且$\det Q = \det F_2 \det F_1 = 1$，因为两个标架都是正向的。向量$F_1\mathbf{T}_1$的分量是$\mathbf{T}_1 \cdot \mathbf{T}_1$、$\mathbf{N}_1 \cdot \mathbf{T}_1$、$\mathbf{B}_1 \cdot \mathbf{T}_1$，所以它就是$\mathbf{e}_1$，且$Q\mathbf{T}_1 = F_2^{\mathsf T}\mathbf{e}_1 = \mathbf{T}_2$。同样地，$Q\mathbf{N}_1 = \mathbf{N}_2$和$Q\mathbf{B}_1 = \mathbf{B}_2$，以及$M(\mathbf{p}_1) = \mathbf{p}_2$。由@prop:scv-rigid-form可知，每个刚体运动都是$\mathbf{x} \mapsto Q'\mathbf{x} + \mathbf{b}$。基的像确定了$Q'$，$\mathbf{p}_1$的像又确定了$\mathbf{b}$，因此$M$是唯一的。
:::

::: solution exr:scv-evolute-parabola
对于$\boldsymbol{\gamma}(t) = (t, t^2/2)$，有$\boldsymbol{\gamma}' = (1, t)$和$\boldsymbol{\gamma}'' = (0, 1)$，所以$\kappa = (1 + t^2)^{-3/2}$和$\mathbf{N} = (-t, 1)/\sqrt{1 + t^2}$。于是
$$ \mathbf{e} = (t, t^2/2) + (1 + t^2)(-t, 1) = (-t^3, \, 1 + 3t^2/2) . $$
由$x = -t^3$和$t^2 = \lvert x \rvert^{2/3}$可得$y = 1 + \tfrac32\lvert x \rvert^{2/3}$。由于$\mathbf{e}' = (-3t^2, 3t)$，渐屈线只在$t = 0$处不是正则的，该处有尖点$(0, 1)$。这是顶点的曲率中心，其中$\kappa' = 0$。
:::

::: solution exr:scv-planar-det
1. 由@thm:scv-any-parameter可知，挠率处处为$0$，且标架处处有定义。由参数$t$下的 Frenet 方程，$\mathbf{B}' = -\tau v\mathbf{N} = \mathbf{0}$，所以$\mathbf{B}$是常向量$\mathbf{B}_0$。于是$(\boldsymbol{\gamma} \cdot \mathbf{B}_0)' = \boldsymbol{\gamma}' \cdot \mathbf{B}_0 = 0$，且$\boldsymbol{\gamma}$位于与$\mathbf{B}_0$正交的平面内。
2. $e^{-1/t^2}$的所有导数在$t \to 0$时都趋于$0$，因此$\boldsymbol{\gamma}$属于$C^\infty$类，且对$k \ge 2$有$\boldsymbol{\gamma}^{(k)}(0) = \mathbf{0}$。它的第一个坐标是$t$，所以它是正则的。当$t > 0$时，三个导数位于平面$z = 0$内；当$t < 0$时，它们位于平面$y = 0$内。因此行列式在那里为$0$。在$t = 0$处，二阶导数是$\mathbf{0}$。点$(1, e^{-1}, 0)$、$(2, e^{-1/4}, 0)$和$\mathbf{0}$张成平面$z = 0$，因为$e^{-1/4} \ne 2e^{-1}$，且$(-1, 0, e^{-1})$不在该平面内。第 1 部分的假设在$t = 0$处不成立，因为此时$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = \mathbf{0}$。
:::

::: solution exr:scv-cone-helix
这里$\boldsymbol{\gamma}' = (\cos t - t\sin t, \, \sin t + t\cos t, \, 1)$，且$\lVert \boldsymbol{\gamma}' \rVert^2 = 2 + t^2$。由@thm:scv-any-parameter中的公式可得
$$ \kappa = \frac{\sqrt{t^4 + 5t^2 + 8}}{(t^2 + 2)^{3/2}} , \qquad \tau = \frac{t^2 + 6}{t^4 + 5t^2 + 8} . $$
在$t = 0$、$\tau/\kappa = 3/4$以及$t = 1$处它是$\tfrac12 \cdot 3^{3/2}/\sqrt{14} \approx 0.69$。由@thm:scv-lancret可知，这条曲线不是广义螺旋线。
:::

::: solution exr:scv-log-spiral
记$\mathbf{T} = (\cos\theta, \sin\theta)$。则$\mathbf{T}' = \theta'(-\sin\theta, \cos\theta)$，因此向左转的曲线有$\kappa = \theta'$。由$\theta(1) = 0$可得$\theta = \ln s$。积分得
$$ \boldsymbol{\beta}(s) = \frac{s}{2}\big(\cos\ln s + \sin\ln s, \, \sin\ln s - \cos\ln s\big) = \frac{s}{\sqrt2}\big(\cos(\ln s - \tfrac{\pi}{4}), \, \sin(\ln s - \tfrac{\pi}{4})\big) , $$
其导数是$(\cos\ln s, \sin\ln s)$，且$\boldsymbol{\beta}(1) = \tfrac12(1, -1)$。在极坐标下，$r = s/\sqrt{2}$，$\varphi = \ln s - \pi/4$，所以$r = (e^{\pi/4}/\sqrt{2})\,e^{\varphi}$。由@thm:scv-fundamental和$\tau = 0$可知，这是平面内唯一的此类曲线。
:::

::: solution exr:scv-sphere-curvature
设 $\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$。如同证明 @thm:scv-spherical一样，$\mathbf{T} \cdot \mathbf{y} = 0$ 和 $\mathbf{N} \cdot \mathbf{y} = -\rho$。因此 $r^2 = \rho^2 + (\mathbf{B} \cdot \mathbf{y})^2 \ge \rho^2$，且 $\kappa \ge 1/r$。若 $\kappa = 1/r$ 处处成立，则 $\mathbf{B} \cdot \mathbf{y} = 0$ 和 $\mathbf{c} = \boldsymbol{\beta} + r\mathbf{N}$。求导得 $\mathbf{0} = \mathbf{T} + r(-\kappa\mathbf{T} + \tau\mathbf{B}) = r\tau\mathbf{B}$，所以 $\tau = 0$。这条曲线是以 $r$ 为半径的圆，位于通过 $\mathbf{c}$ 的平面内，是一个大圆。大圆具有 $\kappa = 1/r$。
:::

::: solution exr:scv-exp-skew
级数的转置是$K^{\mathsf T} = -K$的级数，因此$\exp(K)^{\mathsf T} = \exp(-K)$。由于$K$和$-K$可交换，故有$\exp(K)\exp(-K) = \exp(0) = I$（@exr:dyn-exp-sum）。所以$\exp(K)$是正交的。函数$t \mapsto \det\exp(tK)$在$[0, 1]$上连续，取值为$\pm 1$，且在$t = 0$处$1$，因此在$t = 1$处$1$。该级数可以逐项求导，得到$F' = K\exp((s - s_0)K)F_0 = KF$。

对于常数$\kappa$和$\tau$，设$\omega = \sqrt{\kappa^2 + \tau^2}$。则$K^3 = -\omega^2 K$，且该级数求和为
$$ \exp(uK) = I + \frac{\sin\omega u}{\omega}K + \frac{1 - \cos\omega u}{\omega^2}K^2 . $$
$K^2$的第一行是$(-\kappa^2, 0, \kappa\tau)$。所以螺线的切线是
$$ \mathbf{T}(s) = \mathbf{T}_0 + \frac{\kappa\sin\omega u}{\omega}\mathbf{N}_0 + \frac{1 - \cos\omega u}{\omega^2}(-\kappa^2\mathbf{T}_0 + \kappa\tau\mathbf{B}_0) , \qquad u = s - s_0 , $$
而向量$\tau\mathbf{T} + \kappa\mathbf{B}$是$K$的核，是常向量：它就是轴的方向。
:::

::: solution exr:scv-cylinder
由于$(\boldsymbol{\beta} \cdot \mathbf{u})' = \cos\theta$，所以$\boldsymbol{\beta} \cdot \mathbf{u} = s\cos\theta + c_0$。于是$\boldsymbol{\beta}_\perp' = \mathbf{T} - \cos\theta\,\mathbf{u}$，长度为$\sqrt{1 - \cos^2\theta} = \sin\theta$，且$\boldsymbol{\beta}_\perp'' = \kappa\mathbf{N}$，因为$\mathbf{N} \cdot \mathbf{u} = 0$。这两个向量互相垂直，所以$\boldsymbol{\beta}_\perp$的曲率是$\kappa\sin\theta/\sin^3\theta = \kappa/\sin^2\theta$。现在$\boldsymbol{\beta} = \boldsymbol{\beta}_\perp + (s\cos\theta + c_0)\mathbf{u}$位于以方向$\mathbf{u}$经过平面曲线$\boldsymbol{\beta}_\perp$的圆柱面上。若$\kappa$为常数，则$\boldsymbol{\beta}_\perp$具有常曲率，因此它是圆，而$\boldsymbol{\beta}$是圆柱螺线。
:::

::: solution exr:scv-osculating-sphere
设$\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$。则$f' = 2\mathbf{T} \cdot \mathbf{y}$，$f'' = 2(\kappa\mathbf{N} \cdot \mathbf{y} + 1)$和$f''' = 2(\kappa'\mathbf{N} \cdot \mathbf{y} - \kappa^2\mathbf{T} \cdot \mathbf{y} + \kappa\tau\mathbf{B} \cdot \mathbf{y})$。在$s_0$处，这三个量都为$0$当且仅当$\mathbf{T} \cdot \mathbf{y} = 0$、$\mathbf{N} \cdot \mathbf{y} = -\rho$和$\mathbf{B} \cdot \mathbf{y} = \kappa'\rho/(\kappa\tau)$。由$\kappa' = -\rho'\kappa^2$，最后一个值为$-\rho'\sigma$。因此$\mathbf{y} = -\rho\mathbf{N} - \rho'\sigma\mathbf{B}$，这就证明了结论。
:::

::: solution exr:scv-bertrand
1. 设$\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$是一个伴生曲线。如同正文所述，$a$是常数，且$\bar{\boldsymbol{\beta}}' = (1 - a\kappa)\mathbf{T} + a\tau\mathbf{B}$。因此$\bar{\mathbf{T}}$位于$\mathbf{T}$和$\mathbf{B}$所张成的平面内，且$\bar{\mathbf{T}}'$平行于$\bar{\mathbf{N}} = \pm\mathbf{N}$。于是$(\mathbf{T} \cdot \bar{\mathbf{T}})' = \kappa\mathbf{N} \cdot \bar{\mathbf{T}} + \mathbf{T} \cdot \bar{\mathbf{T}}' = 0$。所以$\bar{\mathbf{T}} = \cos\varphi\,\mathbf{T} + \sin\varphi\,\mathbf{B}$，其中$\varphi$是常数，且$(1 - a\kappa)\sin\varphi = a\tau\cos\varphi$。若$\sin\varphi = 0$，则$a\tau = 0$，这是不成立的。因此$a\kappa + b\tau = 1$，其中$b = a\cot\varphi$。反之，设$a\kappa + b\tau = 1$和$\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$。则$\bar{\boldsymbol{\beta}}' = \tau(b\mathbf{T} + a\mathbf{B})$，所以$\bar{\mathbf{T}} = \pm(b\mathbf{T} + a\mathbf{B})/\sqrt{a^2 + b^2}$，且$\bar{\mathbf{T}}'$是$(b\kappa - a\tau)\mathbf{N}$的倍数。当$b\kappa \ne a\tau$时，有$\bar\kappa > 0$和$\bar{\mathbf{N}} = \pm\mathbf{N}$。
2. 对于螺线，$\kappa$和$\tau$都是常数。每个$a \ne 0$都给出$b = (1 - a\kappa)/\tau$，并且只要$a = \kappa/(\kappa^2 + \tau^2) = r$，就有$b\kappa \ne a\tau$。当$a = r$时，曲线$\boldsymbol{\beta} + r\mathbf{N}$是螺线的轴，即一条直线。其他每个$a \ne 0$都给出一个伴生曲线，即同轴螺线。
:::

::: solution exr:scv-unique-direct
根据两条曲线的 Frenet 方程，
$$ f' = \kappa\mathbf{N}_1 \cdot \mathbf{T}_2 + \kappa\mathbf{T}_1 \cdot \mathbf{N}_2 + (-\kappa\mathbf{T}_1 + \tau\mathbf{B}_1) \cdot \mathbf{N}_2 + \mathbf{N}_1 \cdot (-\kappa\mathbf{T}_2 + \tau\mathbf{B}_2) - \tau\mathbf{N}_1 \cdot \mathbf{B}_2 - \tau\mathbf{B}_1 \cdot \mathbf{N}_2 , $$
各项成对抵消。因此$f = f(s_0) = 3$。三个单位向量的点积都不超过$1$，所以每个点积都是$1$，且$\mathbf{T}_1 = \mathbf{T}_2$、$\mathbf{N}_1 = \mathbf{N}_2$、$\mathbf{B}_1 = \mathbf{B}_2$。于是$\boldsymbol{\beta}_1' = \boldsymbol{\beta}_2'$，而两条曲线在$s_0$处重合，所以它们相同。
:::

::: solution exr:scv-rebuild-compute
在$t = 0$处，点是$(1, 0, 0)$，标架是$\mathbf{T} = (0, 1, 1)/\sqrt2$、$\mathbf{N} = (1, 0, 0)$、$\mathbf{B} = (0, 1, -1)/\sqrt2$。末端$s = 5$是$t = \operatorname{arsinh}(5/\sqrt2)$，即点$(3.674235, 3.535534, 1.975437)$。检验`TestRebuildCatenaryHelix`在末端给出以下误差。

| $n$ | $h$ | 误差 |
| --- | --- | --- |
| $25$ | $0.2$ | $4.84 \times 10^{-6}$ |
| $50$ | $0.1$ | $3.16 \times 10^{-7}$ |
| $100$ | $0.05$ | $2.02 \times 10^{-8}$ |

这些比值是$15.3$和$15.7$，接近于$2^4$，因此该方法的阶数为$4$。
:::

::: solution exr:scv-lean
前两部分是@prop:cross-orthogonal的正交性，Mathlib 将其表述为`dot_self_cross`和`dot_cross_self`。第三部分使用了`cross_dot_cross`，即恒等式$(\mathbf{a} \times \mathbf{b}) \cdot (\mathbf{c} \times \mathbf{d}) = (\mathbf{a} \cdot \mathbf{c})(\mathbf{b} \cdot \mathbf{d}) - (\mathbf{a} \cdot \mathbf{d})(\mathbf{b} \cdot \mathbf{c})$：

```lean
open Matrix

example (T N : Fin 3 → ℝ) (hT : T ⬝ᵥ T = 1) (hN : N ⬝ᵥ N = 1) (hTN : T ⬝ᵥ N = 0) :
    (T ⨯₃ N) ⬝ᵥ T = 0 ∧ (T ⨯₃ N) ⬝ᵥ N = 0 ∧ (T ⨯₃ N) ⬝ᵥ (T ⨯₃ N) = 1 := by
  refine ⟨?_, ?_, ?_⟩
  · rw [dotProduct_comm]
    exact dot_self_cross T N
  · rw [dotProduct_comm]
    exact dot_cross_self T N
  · rw [cross_dot_cross, hT, hN, dotProduct_comm N T, hTN]
    ring
```

由$\mathbf{a} = \mathbf{c} = \mathbf{T}$和$\mathbf{b} = \mathbf{d} = \mathbf{N}$可知，@prop:cross-orthogonal的第二部分为：$\lVert \mathbf{T} \times \mathbf{N} \rVert^2 = 1 \cdot 1 - 0^2 = 1$。
:::

::: solution exr:scv-frenet-paper
弗雷奈写出切线方向的余弦为$a, b, c$，主法线方向的余弦为$\lambda, \mu, \nu$，曲率平面轴（即我们的副法线）方向的余弦为$\alpha, \beta, \gamma$。他的$\omega$和$u$分别是相邻切线之间的夹角以及相邻曲率平面之间的夹角。他求得$d\lambda = \alpha u - a\omega$，同样也求得$\mu, b, \beta$和$\nu, c, \gamma$。利用$\omega = ds/\rho$和$u = ds/r$，其中$\rho$和$r$分别为第一曲率和第二曲率对应的曲率半径，可得$\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$。他补充说$d\lambda^2 + d\mu^2 + d\nu^2 = \omega^2 + u^2$，这正是兰克雷以另一种方法所得出的结果。在我们的记号中，它表示为$\lVert \mathbf{N}' \rVert^2 = \kappa^2 + \tau^2$。该论文还求出了曲率球的中心和半径，如@exr:scv-osculating-sphere所示。
:::

::: solution exr:scv-serret-paper
兰兰写出$d\varepsilon$和$d\eta$表示切角与扭角，写出$\rho = ds/d\varepsilon$和$r = ds/d\eta$表示曲率半径与扭率半径。他得到$d\cos\alpha = \cos\xi\,ds/\rho$、$d\cos\lambda = \cos\xi\,ds/r$和$d\cos\xi = -(\cos\alpha\,d\varepsilon + \cos\lambda\,d\eta)$，对另外两个轴有相同的公式。因此得$\mathbf{T}' = \mathbf{N}/\rho$、$\mathbf{B}' = \mathbf{N}/r$和$\mathbf{N}' = -\mathbf{T}/\rho - \mathbf{B}/r$。这些是弗雷奈方程，带有$\tau = -1/r$：他的扭角符号与我们相反。他还证明了$d\cos\lambda/d\cos\alpha = \rho/r$，对于任意一条固定直线，第一曲率与第二曲率之比。他说，其中一些结果见于他写给刘维尔的一封信，该信大约早两年写成。刘维尔将其刊登在《蒙日〈分析在几何中的应用〉第五版的注释》中。
:::

::: solution exr:scv-bertrand-paper
生成线为无穷多条曲线的主法线的曲面是具有方向平面的螺旋面。这样的曲面是由一条与轴垂直相交、同时均匀旋转并上升的直线扫出的。其曲线是具有该轴和螺距的螺旋线，如@exr:scv-bertrand第2部分所示。伯特兰发现，当$1/\rho$与$1/R$之间存在常数系数的线性关系时，一条曲线就存在对应曲线，其中$a$是对应曲线之间的恒定距离。这就是$a\kappa + b\tau = 1$。当他的常数为$0$时，该关系变为$\rho = a$：具有恒定曲率的曲线存在对应曲线，且对应曲线是它们曲率中心的轨迹。他将此情形归功于布韦特。他还证明，一条曲线的主法线永远不会构成二次曲面。
:::
