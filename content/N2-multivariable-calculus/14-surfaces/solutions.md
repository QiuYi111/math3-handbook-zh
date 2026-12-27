---
title: 答案与解法
---

## 自我检测

::: answer chk:surf-parametrized
1. 在三角形$\mathbf{r}(x, y) = (x, \ y, \ 1 - x - y)$上，其中$x \ge 0$，$y \ge 0$，$x + y \le 1$。
2. 轮廓为$g(t) = t$和$h(t) = t^2$，其中$0 \le t \le 2$，所以在$[0, 2] \times [0, 2\pi]$上$\mathbf{r}(t, \theta) = (t \cos\theta, \ t \sin\theta, \ t^2)$。
:::

::: answer chk:surf-normal
1. $\mathbf{r}_u = (1, 0, 2u)$和$\mathbf{r}_v = (0, 1, -2v)$，所以$\mathbf{N} = (-2u, 2v, 1)$，在$(1, 1)$处为$(-2, 2, 1)$。该点是$(1, 1, 0)$，切平面是$-2(x - 1) + 2(y - 1) + z = 0$，即$z = 2x - 2y$。
2. $\mathbf{r}_\theta = (-a \sin\theta, a \cos\theta, 0)$和$\mathbf{r}_z = (0, 0, 1)$得到$\mathbf{N} = (a \cos\theta, a \sin\theta, 0)$。它是该点的位置向量去掉$z$坐标后的部分，因此指向圆柱外。
:::

::: answer chk:surf-area
1. 该平面是$1 - x - y$的图像，且$\sqrt{1 + 1 + 1} = \sqrt{3}$。它下方的三角形面积为$1/2$，所以面积是$\sqrt{3}/2$。
2. $A(4, 1) = 8 \sin(\pi/4) \sqrt{1 + (1 - \cos(\pi/4))^2} \approx 5.6569 \cdot 1.0420 \approx 5.8945$。这小于$2\pi \approx 6.2832$。粗灯笼比圆柱小，就像内接多边形比圆短。
:::

::: answer chk:surf-integral
1. 由对称性 $\iint_S x^2 \, dS = \iint_S y^2 \, dS = 4\pi a^4/3$，因此积分值为 $8\pi a^4/3$。
2. 在侧面上，$dS = d\theta \, dz$和$\int_0^{2\pi} \int_0^2 z \, dz \, d\theta = 4\pi$。顶部圆盘的$z = 2$，面积为$\pi$，因此贡献为$2\pi$。底部圆盘的$z = 0$。总计是$6\pi$。
:::

::: answer chk:surf-flux
1. 在球面上 $\mathbf{F} \cdot \mathbf{n} = z \cdot z/a$，所以通量是 $\frac{1}{a} \iint_S z^2 \, dS = \frac{1}{a} \cdot \frac{4\pi a^4}{3} = \frac{4\pi a^3}{3}$。
2. $\mathbf{F} \cdot \mathbf{x} = yx - xy = 0$，所以$\mathbf{F}$在每一点都与球面相切，通量为0。该场绕$z$轴旋转，没有流体穿过球面。
:::

::: answer chk:surf-reparametrization
1. $\tilde{\mathbf{r}}(r, \theta) = (r\cos\theta, \ r\sin\theta, \ r^2)$，所以$\tilde{\mathbf{r}}_r = (\cos\theta, \sin\theta, 2r)$和$\tilde{\mathbf{r}}_\theta = (-r\sin\theta, r\cos\theta, 0)$。它们的叉积是$(-2r^2 \cos\theta, \ -2r^2 \sin\theta, \ r)$。图形片有$\mathbf{N} = (-2x, -2y, 1)$，在$(r\cos\theta, r\sin\theta)$处为$(-2r\cos\theta, -2r\sin\theta, 1)$。与$\det D\boldsymbol{\phi} = r$的乘积是同一个向量。
2. 第三个分量$r$对$r > 0$为正，所以$\tilde{\mathbf{r}}$诱导向上的定向。
:::

## 习题

::: solution exr:surf-normal-compute
1. $\mathbf{r}_u = (1, 0, 2)$和$\mathbf{r}_v = (0, 1, 3)$，所以$\mathbf{N} = (-2, -3, 1)$和$\lVert \mathbf{N} \rVert = \sqrt{14}$。平面是$2x + 3y$的图像，结果与@eq:surf-graph-normal一致。
2. $\mathbf{r}_u = (\cos v, \sin v, 2u)$和$\mathbf{r}_v = (-u \sin v, u \cos v, 0)$，所以$\mathbf{N} = (-2u^2 \cos v, \ -2u^2 \sin v, \ u)$和$\lVert \mathbf{N} \rVert = |u| \sqrt{1 + 4u^2}$。
3. $\mathbf{r}_u = (\cos v, \sin v, 0)$ 和 $\mathbf{r}_v = (-u \sin v, u \cos v, 1)$，所以 $\mathbf{N} = (\sin v, \ -\cos v, \ u)$ 和 $\lVert \mathbf{N} \rVert = \sqrt{1 + u^2}$。
:::

::: solution exr:surf-cone-area
1. 由@ex:surf-revolution-normal，$\lVert \mathbf{N} \rVert = \sqrt{2} \, s$，所以面积是$\int_0^{2\pi} \int_0^h \sqrt{2} \, s \, ds \, d\theta = \sqrt{2} \pi h^2$。
2. 该扇形的半径为$\ell$，弧长为$2\pi\rho$，即底圆的长度。圆盘扇形的面积等于$\tfrac{1}{2}$乘以半径乘以弧长，因此面积为$\pi\rho\ell$。对于第1部分中的圆锥，$\rho = h$和$\ell = \sqrt{2} h$，由此再次得到$\sqrt{2}\pi h^2$。
3. 轮廓$g(t) = a \sin t$、$h(t) = a \cos t$满足$\sqrt{g'^2 + h'^2} = a$，所以面积是$2\pi \int_0^\pi a \sin t \cdot a \, dt = 4\pi a^2$。
:::

::: solution exr:surf-graph-area
1. $\sqrt{1 + 4 + 4} = 3$，且正方形的面积为1，所以面积是3。
2. $\sqrt{1 + y^2 + x^2}$，而在极坐标中$\int_0^{2\pi} \int_0^1 \sqrt{1 + r^2} \, r \, dr \, d\theta = 2\pi \cdot \tfrac{1}{3} \big( 2^{3/2} - 1 \big) = \tfrac{2\pi}{3} \big( 2\sqrt{2} - 1 \big) \approx 3.829$。
3. $f_x = \sqrt{x}$和$f_y = \sqrt{y}$，所以面积是$\int_0^1 \int_0^1 \sqrt{1 + x + y} \, dx \, dy$。内层积分是$\tfrac{2}{3} \big( (2 + y)^{3/2} - (1 + y)^{3/2} \big)$，外层积分得到
$$ \tfrac{2}{3} \cdot \tfrac{2}{5} \Big( \big( 3^{5/2} - 2^{5/2} \big) - \big( 2^{5/2} - 1 \big) \Big) = \tfrac{4}{15} \big( 9\sqrt{3} - 8\sqrt{2} + 1 \big) \approx 1.4066 . $$
:::

::: solution exr:surf-regular
1. $\mathbf{r}_u = (1, 1, v)$和$\mathbf{r}_v = (1, -1, u)$给出$\mathbf{N} = (u + v, \ v - u, \ -2)$，它从不等于$\mathbf{0}$。前两个坐标$u + v$和$u - v$决定$u$和$v$，因此该映射是一一对应的。它是一个正则曲面片。
2. $\mathbf{N} = (\cos u, \sin u, 0) \ne \mathbf{0}$，但映射在定义域内不是一对一的：$\mathbf{r}(\pi/2, 1/2) = \mathbf{r}(5\pi/2, 1/2)$。它将圆柱面覆盖了两次。
3. $\mathbf{r}_u = (2u, 0, 0)$和$\mathbf{r}_v = (0, 1, 0)$给出$\mathbf{N} = (0, 0, 2u)$，它在定义域内线段$u = 0$上为$\mathbf{0}$。该映射也不是一一对应的，因为$\mathbf{r}(u, v) = \mathbf{r}(-u, v)$。
:::

::: solution exr:surf-torus-area
由@ex:surf-torus-normal，外侧部分的面积为
$$ \int_0^{2\pi} \int_{-\pi/2}^{\pi/2} a (R + a \cos v) \, dv \, du = 2\pi a (\pi R + 2a) , $$
内侧部分的面积是$2\pi a (\pi R - 2a)$，因为$\int_{\pi/2}^{3\pi/2} \cos v \, dv = -2$。外侧部分比它大$8\pi a^2$。外侧部分的点离轴更远，因此通过这些点绕轴所作的圆周更长。总和为$4\pi^2 a R$。
:::

::: solution exr:surf-radial-flux
1. 在球面上，$\mathbf{F} \cdot \mathbf{n} = (\mathbf{x}/a^p) \cdot (\mathbf{x}/a) = a^{1 - p}$，所以通量是$a^{1 - p} \cdot 4\pi a^2 = 4\pi a^{3 - p}$。它不依赖于$a$当且仅当$p = 3$，即@ex:surf-inverse-square的反平方场。
2. 在侧面上，$\mathbf{n} = (x, y, 0)/a$和$\mathbf{F} \cdot \mathbf{n} = a$，所以侧面的贡献是$a \cdot 2\pi a h = 2\pi a^2 h$。在顶部，$\mathbf{n} = \mathbf{e}_3$和$\mathbf{F} \cdot \mathbf{n} = h$，由此得到$\pi a^2 h$。在底部，$\mathbf{n} = -\mathbf{e}_3$和$\mathbf{F} \cdot \mathbf{n} = -z = 0$。总计为$3\pi a^2 h$，是体积的三倍，与@ex:surf-cube-flux中正方体情形相同。
:::

::: solution exr:surf-integral-practice
1. $x^2 + y^2 = a^2 \sin^2\varphi$，所以积分是$\int_0^{2\pi} \int_0^\pi a^2 \sin^2\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^4 \cdot \tfrac{4}{3} = \tfrac{8\pi a^4}{3}$，与@chk:surf-integral相同。
2. 用@ex:surf-cylinder-cone中的曲面片，$z = s$和$dS = \sqrt{2} \, s \, ds \, d\theta$，所以积分是$2\pi \sqrt{2} \int_0^1 s^2 \, ds = \tfrac{2\sqrt{2}\pi}{3}$。
3. $\sqrt{x^2 + y^2} = u$和$dS = \sqrt{1 + u^2} \, du \, dv$，所以积分是$2\pi \int_0^1 u \sqrt{1 + u^2} \, du = \tfrac{2\pi}{3} \big( 2\sqrt{2} - 1 \big)$。
:::

::: solution exr:surf-flux-graph
1. 这里$f_x = -2x$和$f_y = -2y$，所以$-P f_x - Q f_y + R = 2x^2 + 2y^2 + (1 - x^2 - y^2) = 1 + x^2 + y^2$。在单位圆盘上，$\int_0^{2\pi} \int_0^1 (1 + r^2) \, r \, dr \, d\theta = 2\pi \big( \tfrac{1}{2} + \tfrac{1}{4} \big) = \tfrac{3\pi}{2}$。
2. 在圆盘上，$\mathbf{n} = -\mathbf{e}_3$和$\mathbf{F} \cdot \mathbf{n} = -z = 0$，所以通量为0。
3. 总向外通量是$3\pi/2$，是立体体积$\pi/2$的三倍。
:::

::: solution exr:surf-helicoid-area
由@exr:surf-normal-compute，$\lVert \mathbf{N} \rVert = \sqrt{1 + u^2}$，所以面积为
$$ 2\pi \int_0^1 \sqrt{1 + u^2} \, du = \pi \big( \sqrt{2} + \ln(1 + \sqrt{2}) \big) \approx 7.2118 . $$
:::

::: solution exr:surf-area-compute
1. `Area`的测试针对$m = 10, 20, 40, 80$打印出错差$2.09 \cdot 10^{-1}$、$5.18 \cdot 10^{-2}$、$1.29 \cdot 10^{-2}$和$3.23 \cdot 10^{-3}$。每将$m$加倍一次，误差约除以4，因此误差接近$21/m^2$。
2. 函数$\sqrt{1 + \cos^2 x \sin^2 y + \sin^2 x \cos^2 y}$在$[0, \pi]^2$上给出面积$12.045$，精确到小数点后三位，每边有几百个小格。正方形的面积是$\pi^2 \approx 9.870$。
:::

::: hint exr:surf-schwarz-lantern
1. 使用$\sqrt{1 + k^2} \ge k$。对$n = m^3$，写出$1 - \cos(\pi/m) = 2 \sin^2(\pi/(2m))$。于是$m^2 (1 - \cos(\pi/m)) \to \pi^2/2$，因此$n (1 - \cos(\pi/m))$接近$\pi^2 m/2$，后者趋于$\infty$；同时$2m \sin(\pi/m) \to 2\pi$。
2. $n_m / m^2 \to c$，所以 $n_m (1 - \cos(\pi/m)) \to c \pi^2/2$。函数 $c \mapsto 2\pi\sqrt{1 + c^2\pi^4/4}$在 $[0, \infty)$上连续且单调递增，当自变量为 $c = 0$时，函数值为 $2\pi$，且当自变量趋近于无穷大时，函数值趋近于 $\infty$。对于值 $2\pi$本身，取 $n = m$。
3. 在证明@prop:schwarz-lantern时，底面的水平方向是$\mathbf{t}$，高向量是$(1 - \cos(\pi/m)) \mathbf{e} + \tfrac{1}{n} \mathbf{e}_3$，其中$\mathbf{e}$是从轴指向底面中点的水平单位向量。该面的法向量是$\tfrac{1}{n} \mathbf{e} - (1 - \cos(\pi/m)) \mathbf{e}_3$的倍数，圆柱在该处的法向量是$\mathbf{e}$。因此$\cos\alpha_m = 1 / \sqrt{1 + n^2 (1 - \cos(\pi/m))^2}$，当$n = m^3$时它趋于0。
:::

::: hint exr:surf-pappus
1. 由@eq:surf-revolution-area，面积为$2\pi \int_c^d g \sqrt{g'^2 + h'^2} \, dt = 2\pi \ell \bar{g}$。
2. 以$(R, 0)$为圆心、半径为$a$的圆周长为$2\pi a$。由对称性，圆心到轴的距离为$\bar{g} = R$。面积为$2\pi R \cdot 2\pi a$。
3. 轮廓是一段长度为$\ell$的线段，其中点到轴的距离为$(\rho_1 + \rho_2)/2$。面积为$\pi (\rho_1 + \rho_2) \ell$。
:::

::: hint exr:surf-level-set-normal
1. 由链式法则，$G(x, y, f(x, y))$对$x$的导数为$G_x + G_z f_x = 0$。
2. 由第1部分可知，$(-f_x, -f_y, 1) = (G_x, G_y, G_z)/G_z$。它的长度是$\lVert \nabla G \rVert / |G_z|$，而@prop:graph-surface-area给出了面积元素。
3. $\nabla G = 2(x, y, z)$的长度为$2a$，且$G_z = 2z$。因此在上半球上有$dS = (a/z) \, dx \, dy = a / \sqrt{a^2 - x^2 - y^2} \, dx \, dy$，如@ex:surf-hemisphere-graph所示。
:::

::: hint exr:surf-full-twist
1. $\cos 2\pi = 1$ 和 $\sin 2\pi = 0$。
2. 在$v = 0$处，$\mathbf{r}_u = (-2\sin u, 2\cos u, 0)$和$\mathbf{r}_v = (\cos^2 u, \ \cos u \sin u, \ \sin u)$成立。于是$\mathbf{N}(u, 0) = 2 \big( \sin u \cos u, \ \sin^2 u, \ -\cos u \big)$，它在$u = 0$和$u = 2\pi$处都等于$(0, 0, -2)$。
3. $\mathbf{r}$的公式关于$u$的周期是$2\pi$，其偏导数也有同样的周期。因此$\mathbf{N}(2\pi, v) = \mathbf{N}(0, v)$，接缝处的两个参数点给出相同的单位法向量。在@prop:mobius-not-orientable的证明中，步骤$\mathbf{N}(2\pi, 0) = -\mathbf{N}(0, 0)$不成立。
:::

::: hint exr:surf-cross-lean
第一部分：由`cross_anticomm u v`得`-(u ⨯₃ v) = v ⨯₃ u`；使用它的对称形式。`dot_self_cross`按原样给出第二个命题。第二部分：由`cross_dot_cross u v u v`得$(\mathbf{u} \cdot \mathbf{u})(\mathbf{v} \cdot \mathbf{v}) - (\mathbf{u} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{u})$；用`dotProduct_comm`改写$\mathbf{v} \cdot \mathbf{u}$，最后用`ring`完成。第三部分是在域`ℝ`上的`crossProduct_ne_zero_iff_linearIndependent`，其中两个向量的张成集是`![u, v]`。
:::

::: hint exr:surf-hat-box
用角度$\theta$和高度$z$对去掉两极的球面作参数化：$\mathbf{r}(\theta, z) = \big( \sqrt{a^2 - z^2} \cos\theta, \ \sqrt{a^2 - z^2} \sin\theta, \ z \big)$，其中$-a < z < a$。这是旋转曲面，$g(z) = \sqrt{a^2 - z^2}$、$h(z) = z$。由@eq:surf-revolution-normal得$\lVert \mathbf{N} \rVert = g \sqrt{g'^2 + 1} = a$。圆柱也有参数片$(a\cos\theta, a\sin\theta, z)$，且同样有$\lVert \mathbf{N} \rVert = a$。映射$T$把球面上参数为$(\theta, z)$的点映为$Z$上同参数的点。因此，球面上参数集为$E$的区域与其像的面积都是$\iint_E a \, dA$。对纬带，有$E = [0, 2\pi] \times [c, d]$。当$c = -a$或$d = a$时，参数片在两极处不是$C^1$类，需要像@ex:surf-hemisphere-graph那样取极限。
:::
