---
title: 答案与解法
---

## 自我检测

::: answer chk:mult-boxes
1. 四个小盒子是$[0, \tfrac12] \times [0, 1]$、$[\tfrac12, 1] \times [0, 1]$、$[0, \tfrac12] \times [1, 2]$和$[\tfrac12, 1] \times [1, 2]$，每个的面积都是$\tfrac12$。该函数在$x$和$y$两个方向上都递增，所以它在每个小盒子上的最小值在左下角，最大值在右上角。最小的值是$0, \tfrac12, 1, \tfrac32$，因此$L(f, P) = \tfrac12 \cdot 3 = \tfrac32$。最大的值是$\tfrac32, 2, \tfrac52, 3$，因此$U(f, P) = \tfrac12 \cdot 9 = \tfrac92$。积分值3介于两者之间。
2. 对于$Q$的每个划分$P$，每个$m_R$和每个$M_R$都等于$c$，所以由@lem:mult-volume-sum得$L(c, P) = U(c, P) = c \sum_R v(R) = c \, v(Q)$。因此下积分和上积分都等于$c \, v(Q)$。
:::

::: answer chk:mult-continuous
1. 设$\eta = f(\mathbf{a})/2 > 0$。由连续性，存在盒子$R \subseteq Q$，满足$v(R) > 0$，且包含$\mathbf{a}$，在它上面$f \ge \eta$。取$Q$的划分$P$，使$R$是其中一个子盒子。那么$\int_Q f \ge L(f, P) \ge \eta \, v(R) > 0$，因为在其他子盒子上$f \ge 0$。
2. 在直径为$\delta$的子盒子上，$f$的最大值和最小值之差至多为$2\sqrt2 \, \delta$。因此$U(f, P) - L(f, P) \le 2\sqrt2 \, \delta \, v(Q) = 2\sqrt2 \, \delta$，只要$\delta \le 0.01/(2\sqrt2) \approx 0.0035$就够了。对于边长为$h$的正方形，直径是$h\sqrt2$，所以只要$h \le 0.0025$就够了，也就是每边400个区间。
:::

::: answer chk:mult-content
1. 边界是三条线段的并集。每条线段都是某个区间上连续函数的图像：在$x \in [0, 1]$上$y = 0$和$y = 1 - x$，或者在$y \in [0, 1]$上$x = 0$。由@prop:content-zero-graph，每条线段的内容为零，三个内容为零的集合的并集的内容也为零。
2. 该函数有界，并且除圆周外连续，而圆周的内容为零。所以由@thm:mult-integrable-content-zero，它在$D$上可积。函数$f - 1$在圆周外为零，所以它的积分是0，因此$\int_D f = \int_D 1 = v(D)$。数值5不改变积分，积分就是圆盘的面积$\pi$。
:::

::: answer chk:mult-fubini
1. 先对$y$积分：$\int_0^1 \int_1^2 (x^2 + y) \, dy \, dx = \int_0^1 (x^2 + \tfrac32) \, dx = \tfrac13 + \tfrac32 = \tfrac{11}{6}$。先对$x$积分：$\int_1^2 \int_0^1 (x^2 + y) \, dx \, dy = \int_1^2 (\tfrac13 + y) \, dy = \tfrac13 + \tfrac32 = \tfrac{11}{6}$。
2. 由@ex:mult-product，$\iiint_{[0,1]^3} xyz \, dV = (\tfrac12)^3 = \tfrac18$。接着，$\iiint x \, dV = \tfrac12$和$\iiint yz \, dV = \tfrac14$，所以第二个积分是$\tfrac34$。
:::

::: answer chk:mult-regions
1. 两条曲线在$x = 0$和$x = 1$处相交，在它们之间$x^2 \le x$。作为第一类区域，面积是$\int_0^1 (x - x^2) \, dx = \tfrac12 - \tfrac13 = \tfrac16$。作为第二类区域，当$0 \le y \le 1$时$y \le x \le \sqrt y$，面积是$\int_0^1 (\sqrt y - y) \, dy = \tfrac23 - \tfrac12 = \tfrac16$。
2. 该区域是三角形$0 \le y \le x \le 1$。换一种顺序，
$$ \int_0^1 \int_0^x \sin(x^2) \, dy \, dx = \int_0^1 x \sin(x^2) \, dx = \Big[ -\tfrac12 \cos(x^2) \Big]_0^1 = \frac{1 - \cos 1}{2} \approx 0.2298 . $$
:::

::: answer chk:mult-mass
1. 面积是$\tfrac12$，且$\iint x \, dA = \int_0^1 x (1 - x) \, dx = \tfrac16$。所以$\bar x = \tfrac13$，由对称性$x \leftrightarrow y$，也有$\bar y = \tfrac13$。质心是$(\tfrac13, \tfrac13)$，即三个顶点的平均值。
2. 质量是$\iint (x + y) \, dA = \tfrac12 + \tfrac12 = 1$。接着，$\iint x (x + y) \, dA = \tfrac13 + \tfrac14 = \tfrac{7}{12}$，所以$\bar x = \tfrac{7}{12}$，由对称性得$\bar y = \tfrac{7}{12}$。质心从$(\tfrac12, \tfrac12)$移向较重的角$(1, 1)$。
:::

::: answer chk:mult-cubature
1. 当$k = 1$时，唯一的点是$(\tfrac12, \tfrac12)$，规则给出$\tfrac12$，误差是$\tfrac23 - \tfrac12 = \tfrac16$。当$k = 2$时，点是$(\tfrac14, \tfrac14)$、$(\tfrac34, \tfrac14)$、$(\tfrac14, \tfrac34)$和$(\tfrac34, \tfrac34)$，对应的函数值是$\tfrac18, \tfrac58, \tfrac58, \tfrac98$。它们的平均值是$\tfrac58 = 0.625$，误差是$\tfrac{1}{24}$。边长减半，误差变为原来的四分之一，正如@prop:mult-midpoint-error所预测的。
2. 该规则使用$2^{20} = 1\,048\,576$个点。蒙特卡洛方法的标准误差是$\sigma \, v(Q)/\sqrt N = 1/\sqrt N$，在每个维度上$0.01$对应$N = 10^4$。
:::

::: answer chk:mult-improper
1. 在正方形$Q_a$上，@ex:mult-product给出$\int_{-a}^a e^{-x^2} \, dx \cdot \int_{-a}^a e^{-4y^2} \, dy$。令$u = 2y$，则第二个因子是$\tfrac12 \int_{-2a}^{2a} e^{-u^2} \, du$。当$a \to \infty$时，乘积趋于$\sqrt\pi \cdot \tfrac12 \sqrt\pi = \tfrac{\pi}{2}$。
2. 在$[1, a]^2$上，积分等于$\big( \int_1^a x^{-2} \, dx \big)^2 = (1 - 1/a)^2$，它增大到1。所以积分有限且等于1。
:::

## 练习题

::: solution exr:mult-box-practice
1. $\int_0^2 \int_0^1 (x^2 y + 3y^2) \, dy \, dx = \int_0^2 (\tfrac12 x^2 + 1) \, dx = \tfrac43 + 2 = \tfrac{10}{3}$.
2. 由@ex:mult-product可知，该积分等于$\int_0^\pi \sin x \, dx \cdot \int_0^{\pi/2} \cos y \, dy = 2 \cdot 1 = 2$。
3. 盒子的体积是6，$\iiint x \, dV = 6 \cdot \tfrac12$，$\iiint y \, dV = 6 \cdot 1$，$\iiint z \, dV = 6 \cdot \tfrac32$。所以积分是$3 + 6 + 9 = 18$。
:::

::: solution exr:mult-region-practice
1. 三角形由$0 \le x \le 2$，$0 \le y \le 2 - x$给出。由对称性$x \leftrightarrow y$，积分是$2 \iint_D x \, dA = 2 \int_0^2 x (2 - x) \, dx = 2 \cdot \tfrac43 = \tfrac83$。
2. $\int_0^4 \int_0^{\sqrt x} y \, dy \, dx = \int_0^4 \tfrac12 x \, dx = 4$.
3. 两条抛物线在$x^2 = 2 - x^2$处相交，交点$x = \pm 1$。面积为$\int_{-1}^1 (2 - 2x^2) \, dx = 4 - \tfrac43 = \tfrac83$。
:::

::: solution exr:mult-sums-practice
1. 该函数对两个变量都递增，所以在每个单位正方形上，最小值在左下角，最大值在右上角。在正方形$[0,1] \times [0,1]$、$[1,2] \times [0,1]$、$[0,1] \times [1,2]$和$[1,2] \times [1,2]$上，最小值分别为$0, 1, 2, 3$，最大值分别为$3, 4, 5, 6$。每个正方形的面积为1，所以$L(f, P) = 6$和$U(f, P) = 18$。
2. 中心点是$(\tfrac12, \tfrac12)$、$(\tfrac32, \tfrac12)$、$(\tfrac12, \tfrac32)$和$(\tfrac32, \tfrac32)$，对应值为$\tfrac32, \tfrac52, \tfrac72, \tfrac92$。中点和为$12$。
3. $\int_0^2 \int_0^2 (x + 2y) \, dy \, dx = \int_0^2 (2x + 4) \, dx = 4 + 8 = 12$，且$6 \le 12 \le 18$。该函数次数为1，所以对正方形中心$\mathbf{c}$有$f(\mathbf{c} + \mathbf{v}) - f(\mathbf{c}) = -\big( f(\mathbf{c} - \mathbf{v}) - f(\mathbf{c}) \big)$。点$\mathbf{c} + \mathbf{v}$和$\mathbf{c} - \mathbf{v}$都在正方形内，所以正方形上的积分等于它的面积乘以$f(\mathbf{c})$。这等于@prop:mult-midpoint-error，取$M = 0$。
:::

::: solution exr:mult-mass-practice
1. $m = \int_0^1 \int_0^1 (1 + x) \, dy \, dx = 1 + \tfrac12 = \tfrac32$.
2. $\iint x (1 + x) \, dA = \tfrac12 + \tfrac13 = \tfrac56$，所以$\bar x = \tfrac56 / \tfrac32 = \tfrac59$。由@ex:mult-product，$\iint y (1 + x) \, dA = \tfrac12 \cdot \tfrac32 = \tfrac34$，所以$\bar y = \tfrac12$。质心$(\tfrac59, \tfrac12)$在正方形中心$(\tfrac12, \tfrac12)$的右边，因为密度随$x$增大，右半边更重。密度与$y$无关，所以$\bar y$是该方向上的中心。
3. 到$z$轴距离的平方是$x^2 + y^2$。所以
$$ I = \iint (x^2 + y^2)(1 + x) \, dA = \int_0^1 (x^2 + x^3) \, dx + \int_0^1 (1 + x) \, dx \int_0^1 y^2 \, dy = \frac{7}{12} + \frac32 \cdot \frac13 = \frac{13}{12} . $$
:::

::: solution exr:mult-order-practice
1. 该区域是$0 \le y \le 1$，$\sqrt y \le x \le 1$，也即$0 \le x \le 1$，$0 \le y \le x^2$。所以积分是$\int_0^1 x^2 \sqrt{1 + x^3} \, dx = \big[ \tfrac29 (1 + x^3)^{3/2} \big]_0^1 = \tfrac29 (2\sqrt2 - 1) \approx 0.4063$。
2. 该区域是 $0 \le x \le 1$，$0 \le y \le 2x$。因此，积分是 $\int_0^1 2x \, e^{x^2} \, dx = e - 1$。
3. 该区域为$0 \le x \le y \le 1$。因此积分是$\int_0^1 \frac{\sin y}{y} \cdot y \, dy = 1 - \cos 1 \approx 0.4597$。函数$\frac{\sin y}{y}$没有初等原函数，所以无法手动求解一阶积分。
:::

::: solution exr:mult-cone
1. $\int_0^1 \int_0^{1-x} \int_0^{1-x-y} dz \, dy \, dx = \int_0^1 \int_0^{1-x} (1 - x - y) \, dy \, dx = \int_0^1 \tfrac12 (1 - x)^2 \, dx = \tfrac16$，如例@ex:mult-tetrahedron中取$a = b = c = 1$。
2. 将顶点放在原点，轴放在$z$轴上。在高度$z$处的截面是一个半径为$rz/h$的圆盘，其面积为$\pi r^2 z^2/h^2$。由@eq:mult-slices可知，体积为$\int_0^h \pi r^2 z^2/h^2 \, dz = \tfrac13 \pi r^2 h$。
3. 高度为$z$的切片是边长为$sz/h$的正方形，所以体积是$\int_0^h s^2 z^2/h^2 \, dz = \tfrac13 s^2 h$。两种情况下，体积都是底面积乘高再除以三。
:::

::: solution exr:mult-centroid
1. 面积是 $\int_0^\pi \sin x \, dx = 2$。该区域关于直线 $x = \pi/2$对称，因此 $\bar x = \pi/2$。接下来，
$$ \iint_D y \, dA = \int_0^\pi \int_0^{\sin x} y \, dy \, dx = \int_0^\pi \tfrac12 \sin^2 x \, dx = \frac{\pi}{4} , $$
所以 $\bar y = \pi/8 \approx 0.39$。
2. 由对称性 $\bar x = \bar y = 0$。在高度 $z$ 处的切片是一个半径为 $\sqrt{1 - z^2}$ 的圆盘，所以
$$ \iiint z \, dV = \int_0^1 z \, \pi (1 - z^2) \, dz = \pi \Big( \frac12 - \frac14 \Big) = \frac{\pi}{4} , $$
和 $\bar z = \frac{\pi/4}{2\pi/3} = \frac38$。
:::

::: solution exr:mult-parallel-axis
1. 从$\mathbf{x} = (x, y, z)$到$L_0$的距离是$\sqrt{x^2 + y^2}$，到$L$的距离是$\sqrt{(x - s)^2 + y^2}$。所以
$$ I_L = \int_D \big( (x - s)^2 + y^2 \big) \rho = \int_D (x^2 + y^2) \rho - 2s \int_D x \rho + s^2 \int_D \rho = I_{L_0} - 0 + m s^2 , $$
因为当质心在$z$轴上时，$\int_D x \rho = m \bar x = 0$。
2. 关于棱，$I = \iiint (x^2 + y^2) \, dV = \tfrac13 + \tfrac13 = \tfrac23$。关于过中心的平行轴，$I_0 = \iiint \big( (x - \tfrac12)^2 + (y - \tfrac12)^2 \big) dV = \tfrac{1}{12} + \tfrac{1}{12} = \tfrac16$。两轴距离是$s = \sqrt2/2$，且$\tfrac16 + 1 \cdot \tfrac12 = \tfrac23$，如第1部分所述。
:::

::: solution exr:mult-improper-practice
1. 由@ex:mult-product，$\iint_{[1,a]^2} (xy)^{-p} \, dA = \big( \int_1^a x^{-p} \, dx \big)^2$。当$p > 1$时，内层积分是$\frac{1 - a^{1-p}}{p - 1} \to \frac{1}{p - 1}$，所以积分是$\frac{1}{(p - 1)^2}$。当$p = 1$时，内层积分是$(\ln a)^2$；当$p < 1$时，内层积分是$\big( \frac{a^{1-p} - 1}{1 - p} \big)^2$。两者都趋于无穷大。
2. 设 $p > 2$。对于固定的 $x$，
$$ \int_1^a (x + y)^{-p} \, dy = \frac{(x + 1)^{1-p} - (x + a)^{1-p}}{p - 1} . $$
第二项在$1 \le x \le a$上的积分至多为$(a - 1)(a + 1)^{1-p}$，由于$p > 2$，它趋于0。所以
$$ \iint_{[1,\infty)^2} (x + y)^{-p} \, dA = \frac{1}{p - 1} \int_1^\infty (x + 1)^{1-p} \, dx = \frac{2^{2-p}}{(p - 1)(p - 2)} . $$
当$p = 3$时，这等于$\frac{1/2}{2 \cdot 1} = \frac14$。
3. 当$p = 2$时，内层积分是$\frac{1}{x + 1} - \frac{1}{x + a}$，且
$$ \int_1^a \Big( \frac{1}{x + 1} - \frac{1}{x + a} \Big) dx = \ln \frac{a + 1}{2} - \ln \frac{2a}{a + 1} = \ln \frac{(a + 1)^2}{4a} \to \infty . $$
对于$p < 2$我们有$(x + y)^{-p} \ge (x + y)^{-2}$，因为$x + y \ge 2 > 1$，所以积分值更大，并趋于无穷大。在比较中，$xy + 1 - x - y = (x - 1)(y - 1) \ge 0$和$1 \le xy$在该区域成立，因此$x + y \le 2xy$和$(x + y)^{-p} \ge 2^{-p} (xy)^{-p}$成立。第二部分的被积函数是较大的一项，最多相差因子$2^{-p}$，因此需要更高的幂次才能使积分收敛。在图中：$x + y$大约是两个坐标中的较大者，而$xy$一旦两个坐标都达到一定大小就会变得很大。在正方形$[1, a]^2$上，函数$(x + y)^{-p}$在整个区域$(a - 1)^2$上至少为$(2a)^{-p}$。
:::

::: solution exr:mult-differentiate-under
函数$\partial f/\partial x$在紧致盒域上连续，所以一致连续（@thm:uniform-continuity-rn）。设$\varepsilon > 0$，取$\delta$，使当$|s - t| < \delta$时$|\partial_x f(s, y) - \partial_x f(t, y)| < \varepsilon$。则当$|s - t| < \delta$时$|G(s) - G(t)| \le \varepsilon (d - c)$，所以$G$连续。

固定$x$在$[a, b]$中。函数$\partial_x f$在$[a, x] \times [c, d]$上连续，所以由@thm:fubini-box可以交换积分次序：
$$ \int_a^x G(t) \, dt = \int_c^d \int_a^x \frac{\partial f}{\partial x}(t, y) \, dt \, dy = \int_c^d \big( f(x, y) - f(a, y) \big) \, dy = F(x) - F(a) . $$
中间一步是对函数$t \mapsto f(t, y)$用微积分基本定理（@thm:ftc-second）。所以$F(x) = F(a) + \int_a^x G(t) \, dt$。由于$G$连续，微积分基本定理的第一种形式（@thm:ftc-first）说明$F$可导，且$F' = G$。

这是@lem:tech-differentiate-under的结果。这里的证明通过改变求和顺序，将估计替换为中值定理。
:::

::: solution exr:mult-graph-content-zero
1. 设$\varepsilon > 0$，取$[a, b]$的划分$P$，使$U(f, P) - L(f, P) < \varepsilon$。在区间$[x_{i-1}, x_i]$上，图形位于矩形$[x_{i-1}, x_i] \times [m_i, M_i]$内，矩形面积是$(M_i - m_i)(x_i - x_{i-1})$。这些面积之和$U(f, P) - L(f, P) < \varepsilon$。（$m_i = M_i$的矩形是扁的；把它稍微放大。）所以图形的内容为零。
2. 将 $[0, 1]$ 切分为 $k$ 个区间 $[\frac{j-1}{k}, \frac{j}{k}]$。对于 $t$ 在第 $j$ 个区间的情况，$\lVert \boldsymbol{\gamma}(t) - \boldsymbol{\gamma}(\tfrac{j}{k}) \rVert \le K/k$，因此该区间的像位于边长为 $2K/k$ 的正方形内，其中心为 $\boldsymbol{\gamma}(\tfrac jk)$。这 $k$ 个正方形的总面积为 $k \cdot 4K^2/k^2 = 4K^2/k$，当 $k$ 足够大时，该面积小于 $\varepsilon$。
3. 两个集合都有界。我们证明$\partial (D_1 \cap D_2) \subseteq \partial D_1 \cup \partial D_2$。设$\mathbf{x}$既不在$\partial D_1$中，也不在$\partial D_2$中。则$\mathbf{x}$对每个$D_i$都是内点或外点。若它同时是两个集合的内点，则以$\mathbf{x}$为中心的小球包含在$D_1 \cap D_2$中。若它是一个集合的外点，则以$\mathbf{x}$为中心的小球不与$D_1 \cap D_2$相交。两种情况下，$\mathbf{x}$都不是$D_1 \cap D_2$的边界点。两个内容为零的集合的并集，内容也为零，所以$D_1 \cap D_2$是若尔当可测的。对于$D_1 \setminus D_2 = D_1 \cap (\mathbb{R}^n \setminus D_2)$，用同样的论证，并利用$\mathbb{R}^n \setminus D_2$与$D_2$有相同的边界。
:::

::: solution exr:mult-iterated-differ
1. 由商数法则，
$$ \frac{\partial}{\partial y} \frac{y}{(x + y)^2} = \frac{(x + y) - 2y}{(x + y)^3} = \frac{x - y}{(x + y)^3} . $$
当$x > 0$时，$\int_0^1 f(x, y) \, dy = \frac{1}{(x + 1)^2}$，且$\int_0^1 \frac{dx}{(1 + x)^2} = 1 - \frac12 = \frac12$。
2. 由于$f(y, x) = -f(x, y)$，另一种顺序得到$-\frac12$。不存在矛盾。该函数在原点附近无界：$f(x, 0) = 1/x^2$。因此它在$[0, 1]^2$上不满足本章所定义的可积性，且@thm:fubini-box不适用。
3. 正方形$[\delta, 1]^2$在反射$(x, y) \mapsto (y, x)$下不变，而$f$在该反射下变号。所以一个点和它的镜像点的贡献相互抵消，积分为0。正方形$[\delta, 1]^2$和两个累次积分给出三个不同的结果。这是@pit:mult-improper-sign在起作用：在原点附近$\iint |f| = \infty$。
:::

::: solution exr:mult-cubature-compute
文件`examples/N2/cubature/exercise_test.go`计算这两部分。其输出粘贴在下面。

1. 各列是$N$、中点法则的误差、蒙特卡洛法的误差和蒙特卡洛法的标准误差。准确值是$\pi(1 - e^{-1}) \approx 1.98587$。
```text
N=100      +0.02273  +0.04705  0.12548
N=900      +0.01498  +0.06236  0.04192
N=10000    +0.00089  +0.00793  0.01217
N=90000    +0.00004  -0.00251  0.00407
N=1000000  +0.00009  +0.00084  0.00122
```
在平面上，中点法则在每个$N$处都占优势。其误差并不规则，因为函数在圆上发生跳跃，但远小于蒙特卡洛方法的误差。蒙特卡洛方法的误差始终在大约两个标准误差范围内，这些误差随$1/\sqrt N$衰减。

2. 列分别为$k$、$N = k^6$，中点法的相对误差，蒙特卡洛法的相对误差及其相对标准误差。
```text
k=2  N=64      -0.0605  -0.0735  0.0820
k=3  N=729     -0.0274  +0.0181  0.0291
k=4  N=4096    -0.0155  +0.0000  0.0119
k=5  N=15625   -0.0099  -0.0013  0.0061
k=6  N=46656   -0.0069  +0.0024  0.0036
```
从$N = 64$到$N = 46\,656$，缩放因子为$729 = 3^6$，中点误差缩小到原来的$8.8$，因此斜率为$\ln 8.8/\ln 729 \approx 0.33$。这是$k^{-2} = N^{-2/6} = N^{-1/3}$关于@prop:mult-midpoint-error的速率。标准误差缩小到原来的$23$，斜率约为$0.48$，接近$\frac12$。从约$N = 4000$起，蒙特卡洛的标准误差低于中点误差。在维度6时，蒙特卡洛方法已经更好，且随着维度增加，差距逐渐扩大。
:::

::: solution exr:mult-fubini-lean
```lean
import Mathlib.MeasureTheory.Integral.Prod
import Mathlib.MeasureTheory.Function.LocallyIntegrable

open MeasureTheory

example (f : ℝ × ℝ → ℝ) (hf : Continuous f) (a b c d : ℝ) :
    ∫ p in Set.Icc a b ×ˢ Set.Icc c d, f p
      = ∫ x in Set.Icc a b, ∫ y in Set.Icc c d, f (x, y) := by
  have hi : IntegrableOn f (Set.Icc a b ×ˢ Set.Icc c d) (volume.prod volume) :=
    hf.continuousOn.integrableOn_compact (isCompact_Icc.prod isCompact_Icc)
  exact setIntegral_prod f hi

example (f : ℝ × ℝ → ℝ) (hf : Continuous f) (a b c d : ℝ) :
    ∫ x in Set.Icc a b, ∫ y in Set.Icc c d, f (x, y)
      = ∫ y in Set.Icc c d, ∫ x in Set.Icc a b, f (x, y) := by
  have hi : IntegrableOn f (Set.Icc a b ×ˢ Set.Icc c d) (volume.prod volume) :=
    hf.continuousOn.integrableOn_compact (isCompact_Icc.prod isCompact_Icc)
  rw [IntegrableOn, ← Measure.prod_restrict] at hi
  exact integral_integral_swap hi
```
在两个证明中，第一步都是可积性：在紧集上的连续函数是可积的。引理`Measure.prod_restrict`将矩形上的测度重写为两边测度的乘积，这种形式正是`integral_integral_swap`所需要的。
:::

::: solution exr:mult-basel
1. 对于$0 \le x, y \le a$我们有$0 \le xy \le a^2 < 1$，所以$\frac{1}{1 - xy} = \sum_{n \ge 1} (xy)^{n-1}$，且该级数在$[0, a]^2$上一致收敛。因此可以逐项积分，由@ex:mult-product得
$$ \iint_{[0,a]^2} (xy)^{n-1} \, dA = \Big( \frac{a^n}{n} \Big)^2 = \frac{a^{2n}}{n^2} . $$
由于$a \to 1$，左边趋向于广义积分，因为被积函数为正。每一项$a^{2n}/n^2$趋向于$1/n^2$，且不超过$1/n^2$，因此总和趋向于$\sum 1/n^2$。（固定$N$：该和至少为$\sum_{n \le N} a^{2n}/n^2$，其趋向于$\sum_{n \le N} 1/n^2$，且不超过$\sum 1/n^2$。）
2. 同样地，$\frac{1}{1 - x^2 y^2} = \sum_{k \ge 0} (xy)^{2k}$，且$\iint_{[0,a]^2} (xy)^{2k} \, dA = \frac{a^{4k+2}}{(2k + 1)^2}$。
3. 设$S = \sum 1/n^2$，设$O$为奇数$n$的和。偶数$n = 2m$的和为$\sum 1/(4m^2) = S/4$。因此$S = O + S/4$且$S = \frac43 O$。
4. 设$(u, v)$在$T$中。则$0 < v < \frac{\pi}{2} - u$，所以$\cos v > \cos(\frac{\pi}{2} - u) = \sin u > 0$，且$0 < x < 1$。同样地，$0 < y < 1$。为求$\Phi$的逆，将$x \cos v = \sin u$和$y \cos u = \sin v$平方。由$p = \sin^2 u$和$q = \sin^2 v$可得$x^2 (1 - q) = p$和$y^2 (1 - p) = q$，所以
$$ p = \frac{x^2 (1 - y^2)}{1 - x^2 y^2} , \qquad q = \frac{y^2 (1 - x^2)}{1 - x^2 y^2} . $$
它们都位于$(0, 1)$中，且在$(0, \frac{\pi}{2})$中确定了$u$和$v$的值。因此，$\Phi$是一一对应的。对于$(0, 1)^2$中的$(x, y)$，这些$u$和$v$满足$\cos v = \sin u / x > \sin u$，所以$u + v < \frac{\pi}{2}$，且$\Phi$将$T$映射到正方形上。雅可比矩阵为
$$ \begin{pmatrix} \frac{\cos u}{\cos v} & \frac{\sin u \sin v}{\cos^2 v} \\[2pt] \frac{\sin u \sin v}{\cos^2 u} & \frac{\cos v}{\cos u} \end{pmatrix} , $$
其行列式为$1 - \frac{\sin^2 u \sin^2 v}{\cos^2 u \cos^2 v} = 1 - x^2 y^2$。由@thm:change-of-variables可知，在$T$的紧致部分上，$\Phi$映射到正方形$[0, a]^2$，且极限为$a \to 1$，
$$ \iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2} = \iint_T \frac{1 - x^2 y^2}{1 - x^2 y^2} \, du \, dv = v(T) = \frac12 \Big( \frac{\pi}{2} \Big)^2 = \frac{\pi^2}{8} . $$
5. 由第2和第4部分，$O = \pi^2/8$；由第3部分，$S = \frac43 \cdot \frac{\pi^2}{8} = \frac{\pi^2}{6}$。
:::

::: hint exr:mult-differentiate-under
将$f(x, y) - f(a, y)$表示为$\partial f/\partial x$在第一个变量上的积分，然后交换积分次序。
:::

::: hint exr:mult-graph-content-zero
在第1部分中，$P$的一个区间上矩形的面积就是该区间对$U - L$的贡献。在第3部分中，同时在两个集合内部或同时在两个集合外部的点，不可能是它们交集的边界点。
:::

::: hint exr:mult-iterated-differ
当$x$和$y$互换时，函数改变符号。
:::

::: hint exr:mult-basel
在第4部分中，对于$(0, \frac{\pi}{2})$中的角，不等式$\cos v > \sin u$与$v < \frac{\pi}{2} - u$相同。对于行列式，将非对角线元素写成$x$和$y$：它们的乘积为$x^2 y^2$乘以$\frac{\cos u \cos v}{\cos u \cos v}$。
:::
