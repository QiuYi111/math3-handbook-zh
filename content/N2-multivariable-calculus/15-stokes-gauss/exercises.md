---
title: 练习
---

::: exercise exr:sg-compute {level=1}
计算每个场的旋度和散度。

1. $\mathbf{F} = (xy, \ yz, \ zx)$.
2. $\mathbf{F} = (e^x \sin y, \ e^x \cos y, \ z)$.
3. $\mathbf{F} = \boldsymbol{\omega} \times \mathbf{x}$，其中 $\boldsymbol{\omega} = (\omega_1, \omega_2, \omega_3)$是常数向量。
4. $\mathbf{F} = f(\rho) \, \mathbf{x}$，其中$\rho = \lVert \mathbf{x} \rVert$和$f$在$(0, \infty)$上属于类$C^1$。对于哪些$f$，散度为0？
:::

::: exercise exr:sg-gauss-flux {level=1}
用高斯定理计算从立体流出的通量，法向量取向外方向。

1. $\mathbf{F} = (x^3, \ y^3, \ z^3)$从单位球流出的通量。
2. $\mathbf{F} = (x + y, \ y + z, \ z + x)$从长方体$[0, 1] \times [0, 2] \times [0, 3]$流出的通量。
3. $\mathbf{F} = (e^y, \ z \sin x, \ x^2)$从任意基本立体流出的通量。
4. $\mathbf{F} = (x, y, z)$从实心圆柱体$x^2 + y^2 \le 1$、$0 \le z \le 2$流出的通量。
:::

::: exercise exr:sg-stokes-plane {level=1}
设三角形$T$的三个顶点为$\mathbf{e}_1$、$\mathbf{e}_2$和$\mathbf{e}_3$，其边从$\mathbf{e}_1$到$\mathbf{e}_2$到$\mathbf{e}_3$再回到$\mathbf{e}_1$。设$\mathbf{F} = (z, x, y)$。

1. 求$T$的单位法向量，使该方向成为诱导的定向。
2. 用斯托克斯定理计算$\mathbf{F}$沿边界的环流。
3. 直接计算从$\mathbf{e}_1$到$\mathbf{e}_2$的线积分，利用$\mathbf{F}$的对称性验证第2部分的答案。
:::

::: exercise exr:sg-orientation {level=1}
求每个定向曲面的边界上的诱导定向。从上方看，说明它是顺时针还是逆时针。

1. 单位球的下半部分，法向量取向外方向。
2. $xy$平面上的单位圆盘，法向量为$-\mathbf{e}_3$。
3. 在$xy$平面内的环形区域$1 \le x^2 + y^2 \le 4$，具有法向量$\mathbf{e}_3$。
4. 抛物面$z = x^2 + y^2$满足$z \le 1$的部分，法向量取曲面的法向量$(-2x, -2y, 1)$。
:::

::: exercise exr:sg-inverse-square {level=2}
设$\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$为反平方场。

1. 计算$\mathbf{E}$从以点$(3, 0, 0)$为中心、半径为1的球面流出的通量。
2. 计算$\mathbf{E}$从立方体$[-1, 1]^3$流出的通量，以及通过立方体一个面的通量。
3. 将通过面$z = 1$的通量表示为对$[-1, 1]^2$的二重积分。这个积分的值是多少？
4. 计算$\mathbf{E}$从椭球面$x^2/4 + y^2 + z^2 = 1$流出的通量。
:::

::: exercise exr:sg-hemisphere {level=2}
设$\mathbf{F} = (yz, \ xz + x, \ xy)$，如@ex:sg-hemisphere-disc所示。

1. 计算$\operatorname{curl} \mathbf{F} = (0, 0, 1)$通过单位球上半部分的通量，法向量取向外方向，利用球坐标中的参数面片和@eq:surf-sphere-normal。
2. 根据线积分的定义，计算$\mathbf{F}$沿$xy$平面中单位圆、逆时针方向的环量。
3. 对球的下半部分做同样计算，法向量取向外方向，并解释为什么两个通量之和为0。
:::

::: exercise exr:sg-product-rules {level=2}
设$f$和$g$为函数，$\mathbf{F}$为向量场，它们在$\mathbb{R}^3$的一个开集上均为$C^2$类。

1. 证明@eq:sg-product-rules中的两个乘积法则。
2. 利用第一条法则，取$\rho = \lVert \mathbf{x} \rVert$，再次计算$\operatorname{div}(\mathbf{x}/\rho^3)$。
3. 证明 $\operatorname{div}(f \nabla g) = \nabla f \cdot \nabla g + f \Delta g$。
:::

::: exercise exr:sg-volume-flux {level=2}
使用公式@eq:sg-volume-flux。

1. 设$E$为实心椭球体$x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$，在$[0, \pi] \times [0, 2\pi]$上取参数面片$\mathbf{r}(\varphi, \theta) = (a \sin\varphi \cos\theta, \ b \sin\varphi \sin\theta, \ c \cos\varphi)$。证明$\mathbf{r} \cdot (\mathbf{r}_\varphi \times \mathbf{r}_\theta) = abc \sin\varphi$，并推出$\operatorname{vol}(E) = \frac{4}{3} \pi abc$。
2. 用同样的方法计算实心锥体$\sqrt{x^2 + y^2} \le z \le h$的体积，使用@thm:gauss-general。为什么在曲面上有$\mathbf{x} \cdot \mathbf{n} = 0$？
:::

::: exercise exr:sg-box-compute {level=2 compute=true}
使用示例中的函数`FluxOut`和`DivIntegral`，或者自己写函数。

1. 对于盒子$[0, 1] \times [0, 2] \times [0, 3]$上的$\mathbf{F} = (x^3, \ y^3, \ z^2)$，用$m = 5, 10, 20, 40$计算@thm:gauss-box的两边。一边对每个$m$都是精确的。哪一边？为什么？另一边的误差如何依赖于$m$？
2. 对$[-1, 1] \times [0, 1.5] \times [0.5, 2]$上的$\mathbf{F} = (\sin(xy) + z, \ e^x \cos(y + z), \ x y z^2)$重复上述计算。
3. 对$[-1, 1]^3$上的反平方场计算两边，取偶数$m$。解释为什么两边不一致。
:::

::: exercise exr:sg-stokes-graph {level=3}
本题沿汉克尔路线证明@thm:stokes-patch。设$f$在矩形$R$附近属于$C^2$类，设$S$为$f$在$R$上的图像，法向量向上，设$\mathbf{F} = (P, Q, R_3)$在$S$附近属于$C^1$类。

1. 在$S$的边上，有$dz = f_x \, dx + f_y \, dy$。证明
$$ \oint_{\partial S} P \, dx + Q \, dy + R_3 \, dz = \int_{\partial R} (P + R_3 f_x) \, dx + (Q + R_3 f_y) \, dy , $$
其中$P$、$Q$和$R_3$在$(x, y, f(x, y))$处求值。
2. 应用格林定理，并利用链式法则展开标量旋度。证明包含$f_{xy}$的项相互抵消。
3. 将结果与由@eq:surf-graph-flux给出的$\operatorname{curl} \mathbf{F}$的通量进行比较。
:::

::: exercise exr:sg-gauss-graphs {level=3}
设$D$为初等区域，设$\varphi \le \psi$在$D$附近属于$C^1$类，设$E$为它们在$D$上的图像之间的立体。不要假设$E$沿$x$方向和$y$方向有描述。

1. 设$\boldsymbol{\gamma}(s) = (\gamma_1(s), \gamma_2(s))$，让$\alpha \le s \le \beta$沿$\partial D$运动。用$(s, z) \mapsto (\gamma_1(s), \gamma_2(s), z)$参数化侧壁，并证明其法向量是水平的。
2. 完整证明@eq:sg-gauss-third对$E$成立。
3. 设$E$为介于$z = x^2 + y^2$和$z = 2 - x^2 - y^2$之间的立体。计算$R = z$下@eq:sg-gauss-third的两边。
:::

::: exercise exr:sg-green-identities {level=3}
设$E$为如@thm:gauss-general所述的立体，设$f$和$g$在包含$E$的开集上属于$C^2$类。记$\partial g / \partial n = \nabla g \cdot \mathbf{n}$为沿向外法向的导数。

1. 证明格林第一恒等式，$\iint_{\partial E} f \, \partial g / \partial n \, dS = \iiint_E (\nabla f \cdot \nabla g + f \Delta g) \, dV$。
2. 证明格林第二恒等式，$\iint_{\partial E} (f \, \partial g / \partial n - g \, \partial f / \partial n) \, dS = \iiint_E (f \Delta g - g \Delta f) \, dV$。
3. 设$E$连通，$f$为调和函数，在$\partial E$上有$f = 0$。证明在$E$上有$f = 0$。由此推出：若两个调和函数在$\partial E$上取值相同，则它们相等。
:::

::: exercise exr:sg-wire {level=3}
一条沿$z$轴的无限长直导线通有电流。差一个常数因子，它在不含$z$轴的空间中的磁场是$\mathbf{B} = (-y, \ x, \ 0)/(x^2 + y^2)$。

1. 证明$\operatorname{curl} \mathbf{B} = \mathbf{0}$，且向量场$\mathbf{B}$沿$xy$平面中的单位圆、逆时针方向的环流为$2\pi$。
2. 设$C$为闭合曲线$t \mapsto \big( (2 + \cos 3t) \cos t, \ (2 + \cos 3t) \sin t, \ \sin 3t \big)$，$0 \le t \le 2\pi$。求一个映射$\mathbf{r}(s, t)$在$[0, 1] \times [0, 2\pi]$上的定义，其像避开$z$轴，且$\mathbf{r}(0, t)$位于单位圆上，$\mathbf{r}(1, t) = C(t)$。
3. 使用@thm:stokes-patch证明$\mathbf{B}$绕$C$的环流为$2\pi$。这是直导线的安培定律。
:::

::: exercise exr:sg-gauss-lean {level=3 lean=true}
Mathlib 在$\mathbb{R}^{n+1}$中证明了长方体上的散度定理，形式为`MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable`[@mathlib2026]。在这个陈述中，空间是`Fin (n + 1) → ℝ`，长方体是`Set.Icc a b`，场是一个取值于`Fin (n + 1) → E`的函数`f`，以及它的导数`f'`。边界项是对坐标`i`的求和，表示与坐标`i`垂直的两个面上的积分之差，用`Fin.insertNth`和`Fin.succAbove`表示。带撇号的变体则对每个坐标各取一个函数。假设允许场在可数个点上没有导数。使用$n = 2$和空的坏点集合，在 Lean 中陈述并证明@thm:gauss-box，其中场在整个$\mathbb{R}^3$上属于$C^1$类。
:::

::: lean exr:sg-gauss-lean
:::

::: exercise exr:sg-gauss-charge {level=4 source=gauss1813}
1813年，高斯用其边界曲面上的积分计算了实心椭球体的引力，并为此证明了散度定理的特例@gauss1813。本练习证明连续电荷情形下的高斯定律，并由此得出牛顿定理：球体对球外点的引力，等同于其质量集中于球心时的引力。

设$\rho$在$\mathbb{R}^3$上连续，且在球$B$外为零，且
$$ \mathbf{E}(\mathbf{x}) = \iiint_B \rho(\mathbf{y}) \, \frac{\mathbf{x} - \mathbf{y}}{\lVert \mathbf{x} - \mathbf{y} \rVert^3} \, dV(\mathbf{y}) \quad \text{for } \mathbf{x} \notin B . $$

1. 设$W$为如@thm:gauss-general所示的立体，其中包含$B$，且$\partial W$位于$B$之外。交换积分顺序，并利用@prop:sg-gauss-law证明$\iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \iiint_B \rho \, dV$。
2. 设$B$为以原点为中心、半径为$a$的球，且$\rho$只依赖于$\lVert \mathbf{y} \rVert$。证明：绕原点的旋转$T$将$\mathbf{E}(\mathbf{x})$映射为$\mathbf{E}(T\mathbf{x})$。由此推出，对函数$g$有$\mathbf{E}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$。
3. 取$W$为半径为$r > a$的球，利用第1、2部分证明：对$\lVert \mathbf{x} \rVert > a$有$\mathbf{E}(\mathbf{x}) = q \, \mathbf{x}/\lVert \mathbf{x} \rVert^3$，其中$q = \iiint_B \rho \, dV$是总电荷。
:::
