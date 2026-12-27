---
title: 答案与解法
---

## 自我检测

::: answer chk:pdh-inversion
1. $1/(2 - 2i) = (1 + i)/4$.
2. 三元组$(1, -2, 3)$映到$(3, -2, 1)$，即$|z - 2/3|^2 = 1/9$：以$2/3$为圆心、$1/3$为半径的圆。点$1$和$3$分别映到$1$和$1/3$。
3. 是的：两圆心的距离平方是$4 = 1 + 3$。
:::

::: answer chk:pdh-inversive-group
1. 三元组是$(1, -1, 0)$，因此$M$的各行是$(1, 0)$和$(1, -1)$，反演为$z \mapsto \overline{z}/(\overline{z} - 1)$。
2. $T(z) = (iz + 1)/(-iz + 1)$。它把$0$映到$1$，把$\infty$映到$i/(-i) = -1$，把$1$映到$(1 + i)/(1 - i) = i$。
3. 不对。交叉比$(2i, 1; i, -1) = 2i/(3 + i) = (1 + 3i)/5$不是实数。经过$1$、$i$和$-1$的唯一圆是单位圆。
:::

::: answer chk:pdh-disc
1. $\ln(1.9/0.1) = \ln 19 \approx 2.944$和$\ln 199 \approx 5.293$。
2. $\langle n, n \rangle = 2 - 1 = 1$。三元组是$(-1, \sqrt{2}, -1)$，即$|z - \sqrt{2}|^2 = 1$：圆心为$\sqrt{2}$，半径为$1$。它与单位圆正交，因为$2 = 1 + 1$。
3. $z \mapsto (z - 1/2)/(1 - z/2) = (2z - 1)/(2 - z)$，其中$\theta = 0$，因为$1$必须映到$1$。
:::

::: answer chk:pdh-half-plane
1. $\cosh d = 1 + 1/2 = 3/2$，所以 $d = \ln((3 + \sqrt{5})/2) \approx 0.962$。
2. 半圆$|z| = \sqrt{2}$，两端点是$\pm \sqrt{2}$。
3. 该矩阵的各行是$(0, -1)$和$(1, 0)$，是实矩阵，行列式为$1$。不动点满足$z^2 = -1$，落在$\mathbb{U}$中的那个是$i$。
:::

::: answer chk:pdh-metric
1. 长度是$\int_0^1 dt = 1$，而$d(i, 1 + i) \approx 0.962$，由前面的检验可知。这条水平线段不是（双曲）直线。
2. $\pi - \pi/2 - \pi/4 - \pi/8 = \pi/8$.
3. 圆心$i \cosh(\ln 2) = 5i/4$，半径$\sinh(\ln 2) = 3/4$。
:::

::: answer chk:pdh-tilings
1. 圆$|z - i/2| = 1/2$去掉点$0$。
2. $\{3, 7\}$和$\{5, 4\}$是双曲的，瓦片面积分别为$\pi - 6\pi/7 = \pi/7$和$3\pi - 10\pi/4 = \pi/2$。$\{4, 4\}$和$\{3, 6\}$满足$1/p + 1/q = 1/2$，并铺满欧几里得平面。
3. $s_3 s_2 (z) = 1/\overline{(1 - \overline{z})} = 1/(1 - z)$。连续使用三次得到$z \mapsto 1/(1 - z) \mapsto (z - 1)/z \mapsto z$。它是绕$\omega$旋转$2\pi/3$。
:::

::: answer chk:pdh-compute
1. $\lambda(0) = (1, 0, 0)$和$\lambda(1/2) = (5/4, 1, 0)$，叉积为$(0, 0, 1)$。三元组$(0, i, 0)$表示直线$2 \operatorname{Im} z = 0$，即实直径。
2. $\lambda(1/2) = (5/4, 1, 0)$和$\lambda(i/2) = (5/4, 0, 1)$，叉积为$(1, -5/4, -5/4)$。三元组$(1, -5(1 + i)/4, 1)$的圆心是$5(1 + i)/4$，半径是$\sqrt{50/16 - 1} = \sqrt{34}/4 \approx 1.458$。
:::

## 练习题

::: solution exr:pdh-invert-line
直线$z + \overline{z} - 2 = 0$的三元组是$(0, 1, -2)$，其像是$(-2, 1, 0)$，即$|z|^2 = \operatorname{Re} z$，也可写成$|z - 1/2| = 1/2$。它是以$1/2$为圆心、半径为$1/2$的圆，并且经过$0$，即$\infty$的像。
:::

::: solution exr:pdh-distance-disc
$d(0, 1/2) = \ln((1 + 1/2)/(1 - 1/2)) = \ln 3$。对于第二个，$\cosh d = 1 + 2 \cdot 1 / (9/16) = 41/9$，且$\cosh(2 \ln 3) = (9 + 1/9)/2 = 41/9$，因此$d = 2 \ln 3$。点$0$位于从$-1/2$到$1/2$的线段上，而旋转$\pi$表明它是中点。
:::

::: solution exr:pdh-distance-half
$d(i, 2i) = \ln 2$。对于第二个，$\cosh d = 1 + 4/2 = 3$，因此$d = \ln(3 + 2\sqrt{2}) \approx 1.763$。
:::

::: solution exr:pdh-cross-ratio-conjugate
把$M$写成莫比乌斯变换$\iota(z) = M(\overline{z})$。交叉比是若干差值的乘积之商，所以共轭$z \mapsto \overline{z}$把它变成自己的共轭，而$M$使它保持不变（@thm:pmap-cross-ratio-invariant）。若某一点是$\infty$，则使用@lem:pmap-cross-ratio-coordinates的公式，去掉$\infty$中的相应因子，同样的论证成立。
:::

::: solution exr:pdh-half-turn
$h = e^{i\pi} \varphi_a$，因此$h$是第一类等距变换，依据@thm:pdh-disc-isometries，并且$h(0) = a$、$h(a) = 0$。接下来，
$$h(h(z)) = \frac{a - (a - z)/(1 - \overline{a} z)}{1 - \overline{a}(a - z)/(1 - \overline{a} z)} = \frac{(1 - |a|^2) z}{1 - |a|^2} = z.$$
映射$h$保持过$0$和$a$的直线，并交换这两点，因此固定线段的中点$m$。它是绕$m$旋转$\pi$，即半周旋转。
:::

::: solution exr:pdh-orthogonal-through-two
若过$z$的圆$K$与单位圆正交，则反演$\iota_{0,1}$把$K$映到自身（@thm:pdh-orthogonal-fixed），因此$1/\overline{z}$在$K$上。反之，若$K$经过$z$和$1/\overline{z} \ne z$，@thm:pdh-orthogonal-fixed的第2部分表明$K$与单位圆正交。对于$1/2$和$(1 + i)/2$，该圆也经过$2$。其圆心在$\operatorname{Re} z = 5/4$上，且到$1/2$和$(1 + i)/2$的距离相等，由此得圆心$5/4 + i/4$和半径$\sqrt{10}/4$。它的三元组$(1, -(5 + i)/4, 1)$满足$A = C$，与预期相符。
:::

::: solution exr:pdh-circumference-half
$|z'(t)| = \sinh r$和$\operatorname{Im} z = \cosh r + \sinh r \sin t$，因此
$$L = \int_0^{2\pi} \frac{\sinh r \, dt}{\cosh r + \sinh r \sin t} = \frac{2 \pi \sinh r}{\sqrt{\cosh^2 r - \sinh^2 r}} = 2\pi \sinh r.$$
:::

::: solution exr:pdh-triangle-area
面积是$\pi - \pi/2 - \pi/4 - \pi/6 = \pi/12$。最长的边是斜边$c$，因为$\cosh c = \cosh a \cosh b$。在@thm:hyb-dual-law-cosines中取直角为$\gamma$，得$\cosh c = \cot(\pi/4) \cot(\pi/6) = \sqrt{3}$，因此$c \approx 1.146$。
:::

::: solution exr:pdh-classify-half
三个矩阵的行列式都是$1$。映射$(2z + 1)/(z + 1)$的不动点满足$z^2 - z - 1 = 0$，因此它们在边界上是$(1 \pm \sqrt{5})/2$。它是沿连接这两个点的半圆的平移，其迹$3$大于$2$。映射$(z - 1)/z$满足$z^2 - z + 1 = 0$，因此$\omega = (1 + i\sqrt{3})/2$位于$\mathbb{U}$中。它是椭圆型的，是绕$\omega$旋转、阶为$3$的变换，来自@ex:pdh-two-inversions。映射$z/(z + 1)$满足$z^2 = 0$，因此只有理想不动点$0$。它是抛物型的，迹为$2$。
:::

::: solution exr:pdh-horocycle-length
在弧$\operatorname{Im} z = 1$上，因此长度是$\int |dx| = |t|$。由@thm:pdh-distance-half-plane，得$\cosh d = 1 + t^2/2$，因此$2 \sinh^2(d/2) = t^2/2$和$\sinh(d/2) = |t|/2$。当$t$很大时，$d \approx 2 \ln |t|$，这远小于$|t|$。
:::

::: solution exr:pdh-inversion-circles-proof
设$C$的圆心为$O$，半径为$r$，并设$k \ne 0$是$O$关于$K$的幂。对$K$上的点$P$，设$P^*$是直线$OP$与$K$的另一个交点（相切时$P^* = P$）。由@prop:cir-power，有$\overrightarrow{OP^*} = (k / OP^2) \, \overrightarrow{OP}$，其符号与$k$相同。反演给出$\overrightarrow{O \iota(P)} = (r^2/OP^2) \, \overrightarrow{OP} = (r^2/k) \, \overrightarrow{OP^*}$。当$P$在$K$上变动时，$P^*$也随之变动，所以$\iota(K)$是$K$经$O$位似、比例为$r^2/k$的像，即一个圆。
:::

::: solution exr:pdh-disc-isometric-proof
由$x = \sigma^{-1}(z)$，得$k = 2 \operatorname{Re}(\overline{B} z) - n_3 (1 + |z|^2)$。把$r_n x = x - 2 \langle x, n \rangle n$的坐标乘以$1 - |z|^2$：前两个分量给出复数形式的$2z - 2kB$，而由$1 + x_3$得$2 - 2k n_3$。因此$\sigma(r_n x) = (z - kB)/(1 - k n_3)$。$C_n = (-n_3, B, -n_3)$中的反演是$(n_3 - B \overline{z})/(\overline{B} - n_3 \overline{z})$。交叉相乘：
$$(z - kB)(\overline{B} - n_3 \overline{z}) - (n_3 - B \overline{z})(1 - k n_3) = 2 \operatorname{Re}(\overline{B} z) - n_3(1 + |z|^2) - k(|B|^2 - n_3^2) = k - k = 0.$$
:::

::: solution exr:pdh-area-gauss
从$P$到三个顶点的线段把理想三角形分成三个三角形，每个都有两个理想顶点。它们在$P$处的角之和为$2\pi$，用$\pi - \theta_i$表示这些角，则$\theta_1 + \theta_2 + \theta_3 = \pi$，面积之和为$\pi$（@prop:pdh-ideal-area）。移动$P$即可得到每一组这样的三元组。令$\theta_3 \to 0$：则$f(\theta) + f(\pi - \theta) = \pi$。代入得$f(\theta_1) + f(\theta_2) = \pi - f(\pi - \theta_1 - \theta_2) = f(\theta_1 + \theta_2)$。连续的可加函数是$c\theta$，而由$f(\theta) + f(\pi - \theta) = \pi$得$c = 1$。
:::

::: solution exr:pdh-tiling-angles
顶点角$\alpha(s)$是$\mathbb{D}$中的欧几里得角，并连续依赖于$s$。当$s$很小时，各边的圆半径趋于$\infty$，因此多边形趋于欧几里得正$p$边形，其角为$(p - 2)\pi/p$。当$s \to 1$时，顶点趋于理想点，两条有公共端点的直线在此处的夹角为$0$，因此$\alpha(s) \to 0$。若$1/p + 1/q < 1/2$，则$0 < 2\pi/q < (p - 2)\pi/p$，由介值定理可知存在某个$s$使$\alpha(s) = 2\pi/q$。
:::

::: solution exr:pdh-tiling-count
对于$\{7, 3\}$，深度$0$至$5$的计数为$1, 8, 29, 85, 232, 617$。对于$\{5, 4\}$，计数为$1, 6, 21, 61, 166, 441$；对于$\{4, 5\}$，计数为$1, 5, 17, 45, 109, 257$。对于$\{7, 3\}$和$\{5, 4\}$，每层的增长因子接近$2.6$；对于$\{4, 5\}$，接近$2.3$。深度像到$0$的距离一样增长，所以计数像面积$4\pi \sinh^2(r/2) \approx \pi e^r$那样指数增长。在欧几里得平面中，深度到$k$时的计数增长像$k^2$。
:::

::: solution exr:pdh-fuchsian
将公共顶点移到$\mathbb{D}$中的$0$。两条边是夹角为$\pi/l$的直径，关于它们的反射是欧几里得反射，二者的乘积是旋转$2\pi/l$（@prop:ipl-two-reflections），阶为$l$。$(2, 3, 7)$三角形的面积是$\pi - \pi/2 - \pi/3 - \pi/7 = \pi/42$。一块$\{7, 3\}$砖的面积为$\pi/3 = 14 \cdot \pi/42$，它由@thm:pdh-tilings的证明中的$14$个$O M V$三角形拼成，这些三角形的角为$\pi/7$、$\pi/2$和$\pi/3$。
:::

::: solution exr:pdh-beltrami
直线$L_n$位于经过$0$的平面$n^{\perp}$内，从$0$出发的投影将它映到$n^{\perp}$与平面$x_3 = 1$的交线上。由于$x_1^2 + x_2^2 < x_3^2$，其像落在单位圆盘内，且$L_n$的两端映到单位圆上的两点。因此，像是一条弦。在$\mathbb{D}$中，当$x = \sigma^{-1}(z)$时，$(x_1 + i x_2)/x_3 = 2z/(1 + |z|^2)$。这就是第12章的克莱因模型。
:::

::: solution exr:pdh-circle-limit
将直线移动到$\mathbb{U}$的虚轴上。等距曲线是射线$\arg z = \varphi$，它们与实轴成角度$\varphi$，以及$\cosh h = 1/\sin \varphi$。莫比乌斯变换保持角度，因此在$\mathbb{D}$中同样成立。这里$\cos \omega \approx 0.1742$，所以$\omega \approx 79.97^\circ$，且$\cosh h = 1/\sin \omega \approx 1.0155$，所以$h \approx 0.176$。
:::
