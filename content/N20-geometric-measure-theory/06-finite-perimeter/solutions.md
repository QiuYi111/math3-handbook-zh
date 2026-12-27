---
title: 答案与解法
---

## 自我检测

::: answer chk:fper-opening
1. 对于与像素平行的边，它就是正方形的边长。转过之后，每条边在网格的两个方向上各占等长的一段。长为$\ell$的边对应一些步，总长为$\sqrt2 \, \ell$。所以极限是$\sqrt2$乘边长。
2. 这个界说明，长度至少达到下界$2\pi r$。数$8r$大于$2\pi r$，所以是允许的。
3. 边界上有界$|X| \le 1$给出$X \cdot \nu \le 1$。固定的$X$散度有界，且与$h$无关。所以$\int_{E_h} \operatorname{div} X \to \int_D \operatorname{div} X$。
:::

::: answer chk:fper-definition
1. 除去零测集后，$E$为$(0, 2)$。所以$D1_E = \delta_0 - \delta_2$，其中$\delta_a$是位于$a$的点质量，且$P(E) = 2$。点$1$不计。
2. 我们有$\int u \operatorname{div} X = -\int X \cdot \nabla u$。所以$X$在$\nabla u \ne 0$处必须接近$-\frac{\nabla u}{|\nabla u|}$。它指向$u$的较小值。
3. 在平面中的单位圆盘$E$上添加$h^3$个半径为$\frac{1}{h^2}$的互不相交的圆盘，它们远离$E$。这些圆盘的面积为$\frac{\pi}{h} \to 0$，总长度为$2\pi h \to \infty$。
:::

::: answer chk:fper-compactness
1. 不等式$\sum_{j \ge 2} |Du|(V_j) \le 2 |Du|(U \setminus \overline{U_1})$成立。
2. 它等于$P(E; B(0, 1))$，即平面曲线$\partial E$位于单位球内的部分的面积。如果该平面过$0$，则它等于$\omega_{n-1}$。
3. 这些函数是$1_{E_h}$，且对每个$V \Subset U$都有$\int_V 1_{E_h} \le |V| < \infty$。
:::

::: answer chk:fper-coarea
1. 对$u = 1_E$，集合$\{u > t\}$在$0 \le t < 1$时为$E$，在$t < 0$时为整个$U$，在$t \ge 1$时为空集。所以积分为$P(E; U)$。对$3 \cdot 1_E$，区间为$[0, 3)$，积分为$3 P(E; U)$。
2. 在$E_h \Delta E$的点处，我们需要$|w_h - 1_E|$的下界。这个下界是$\min(t_h, 1 - t_h)$。如果这个数趋于$0$过快，则$|E_h \Delta E|$的界不再成立。
3. 它说明$1 \le \frac12 P(E)$，所以$P(E) \ge 2$。这是正确的。由@prop:fper-line可知，若$P(E) < \infty$，则$E$是若干区间的并，其中有一个长度为有限正数，它有两个端点。
:::

::: answer chk:fper-poincare
1. 这两个集合$E \cap B$和$B \setminus E$中有一个是零测集。
2. 不。取$E$为两个球之一。则$P(E; B) = 0$，但两部分测度都为正。
3. 对于$B$内半径为$\rho$的圆盘，对每个满足$\pi\rho^2 \le \frac12 |B|$的$\rho$，它等于$\frac{\sqrt\pi \rho}{2\pi\rho} = \frac{1}{2\sqrt\pi} = 0.2821$。
:::

::: answer chk:fper-reduced
1. 在圆盘中，两条边长度相同。外法线之间的夹角是$180° - \beta$。所以平均法向量的长度是$\cos \frac{180° - \beta}{2} = \sin \frac\beta2$。当$\beta = 90°$时，它为$\frac{\sqrt2}{2}$。
2. 不。此时$B(x, 1)$中$D1_E = 0$，所以小球测度为$0$，而定义要求它是正数。
3. 在@eq:fper-half中。在尖点处，平均法向量趋于$0$，而那里的密度界不成立。
:::

::: answer chk:fper-degiorgi
1. 第2步：@eq:fper-normal-limit中的商趋于一个长度为$\frac{\sqrt2}{2}$的向量，所以$\lambda$不等于$-\nu \cdot D1_F$。集合$E_{x,r}$仍有极限，它是四分之一平面。
2. 它是$\frac12$，因为极限是一个半空间，其边界上$0$。
3. 它是$\mathcal{H}^1(\partial^*E \cap B(0, 1))$。这是圆盘中抛物线的长度，加上所有圆$\partial D_j$的长度之和$\sum_{j \ge 1} \pi 4^{-j} = \frac\pi3$。
:::

::: answer chk:fper-gauss-green
1. 只考虑本质边界。角点处的密度为$\frac{\beta}{2\pi}$，其中内角为$\beta < \pi$，它既不是$0$，也不是$\frac12$，也不是$1$。
2. 并集为$\mathbb{R}^n$，交集除去零测集后为空，所以左边是$0$。右边是$2P(E)$。
3. 几乎每一个位于$E$外部的点，其密度为$0$由@thm:ldiff-density决定，且每一个位于$E$外部的点都在拓扑边界上。因此，这些点几乎全部位于$E$外部，构成一个无限面积的集合。
:::

::: answer chk:fper-existence
1. 跳$E$到$\partial A$是免费的。集合$E_0 \setminus A$始终以值$0$获胜。
2. 集合$E_0$本身。取常向量场$X = \nu$，它是半平面的外法向量。与@eq:fper-calibration一样，每个$E \in \mathcal{A}$都满足$P(E; \overline{A}) \ge \int X \cdot \nu_{E_0} \, d|D1_{E_0}| = P(E_0; \overline{A})$。
3. 由$\sqrt2$。沿轴向的边在$\varphi_4 = 1$处，于$45°$时为$\sqrt2$。
:::

## 练习题

::: solution exr:fper-polygon
每条边长$2 \sin \frac\pi k$。由@prop:fper-lipschitz，$P(E_k) = 2k \sin \frac\pi k$，极限为$2\pi$。多边形的法向量一致趋于圆的法向量。若$X$在圆附近等于$\frac{x}{|x|}$，则$X \cdot \nu_{E_k} \to 1$在边界上一致成立，且在@eq:fper-field-bound中没有损失。在像素集合上，法向量只有四个方向，且在大多数边上，$X \cdot \nu$小于$1$。
:::

::: solution exr:fper-null-set
有理坐标的点集是可数的。所以$E$在零测集意义下等于圆盘$D$，且$P(E) = P(D) = 2\pi$。集合$E$没有内点，其闭包是闭圆盘。所以它的拓扑边界是闭圆盘，面积为$\pi$。约化边界只依赖于$D1_E = D1_D$。在圆周的每一点处，平均法向量都趋于圆的法向量。所以$\partial^*E$是单位圆。
:::

::: solution exr:fper-annulus
由@prop:fper-lipschitz，周长为两个圆的长度之和，即$2\pi + 4\pi = 6\pi$。外法向量对$|x| = 2$是$\nu_E(x) = \frac{x}{|x|}$，对$|x| = 1$是$\nu_E(x) = -\frac{x}{|x|}$。它指向孔洞。在$\mathbb{R}^n$中得到$n \omega_n (1 + 2^{n-1})$，这也适用于$n = 1$：它为$4$，即两个区间的端点数。
:::

::: solution exr:fper-corner-density
在小圆盘中，多边形是角为$\beta$的扇形。所以密度为$\frac{\beta}{2\pi}$，其中$\beta$以弧度计。它介于$0$和$1$之间，所以$x \in \partial^eE$。它不等于$\frac12$，所以由@thm:fper-federer中的第一个包含关系得$x \notin \partial^*E$。
:::

::: solution exr:fper-complement
对$X \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$，有$\int_{\mathbb{R}^n} \operatorname{div} X = 0$。所以$\int_{\mathbb{R}^n \setminus E} \operatorname{div} X = \int_E \operatorname{div}(-X)$。场$X$和$-X$可以同时取，所以它们的上确界相等。当二者为$\infty$时也成立。

设 $n \ge 2$ 和 $P(E) < \infty$。由 @cor:fper-one-finite 可知，这两个数中至少有一个是有限的。它们不能同时为有限数，因为它们的和是 $|\mathbb{R}^n| = \infty$。
:::

::: solution exr:fper-scaling
对于$X \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$设$Y(x) = X(\lambda x)$。则$\operatorname{div} Y(x) = \lambda (\operatorname{div} X)(\lambda x)$，且结合$y = \lambda x$
$$ \int_{\lambda E} \operatorname{div} X \, dy = \lambda^n \int_E (\operatorname{div} X)(\lambda x) \, dx = \lambda^{n-1} \int_E \operatorname{div} Y \, dx . $$
映射$X \mapsto Y$是长度不超过$1$的向量场之间的一一对应。取上确界。由于$|\lambda E| = \lambda^n |E|$，商在$q = \frac{n-1}{n}$时保持不变。在平面中，$q = \frac12$。边长为$s$的正方形的商为$\frac{4s}{s} = 4$。圆盘的商为$\frac{2\pi r}{\sqrt\pi r} = 2\sqrt\pi = 3.545$。
:::

::: solution exr:fper-infinite
设$D_j$为以$(4j, 0)$为圆心、半径为$\frac1j$的开圆盘，且设$E = \bigcup_{j \ge 1} D_j$。这些圆盘的闭包互不相交，且$|E| = \pi \sum_j \frac{1}{j^2} = \frac{\pi^3}{6}$。有界开集只与有限多个圆盘相交，所以其周长局部有限。对开集$U_m = \{ x_1 < 4m + 2 \}$，有$P(E) \ge P(E; U_m) = 2\pi \sum_{j \le m} \frac1j \to \infty$。

对第二个集合，取趋于$0$的圆。对$k \ge 1$，设开环$R_k = \{ 2^{-k-1} < |x| < 2^{-k} \}$包含$m_k$个互不相交的闭圆盘，半径都为$\rho_k$，且满足$m_k \rho_k \ge 1$。这样的圆盘是放得下的。$R_k$中边长为$s$的正方形能容纳$M^2$个半径为$\frac{s}{4M}$的这样的圆盘，且当$M$足够大时，$M^2 \cdot \frac{s}{4M} \ge 1$。令$E$为所有这些圆盘内部的并。则对每个$k$，$P(E; R_k) \ge 2\pi$。所以对每个$r > 0$，$P(E; B(0, r)) = \infty$。
:::

::: solution exr:fper-half-space
设$P(E) < \infty$。由@cor:fper-smooth-sets的证明，存在$w_h \in C_c^\infty(\mathbb{R}^n)$，满足$0 \le w_h \le 1$、$\int |w_h - 1_E| \to 0$和$\limsup_h \int |\nabla w_h| \le P(E)$。设$v = w_h 1_H$和$X \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$，满足$|X| \le 1$。在$H$上应用散度定理（其外法向量为$\nu$），得
$$ \int v \operatorname{div} X \, dx = \int_{\partial H} w_h X \cdot \nu \, d\mathcal{H}^{n-1} - \int_H \nabla w_h \cdot X \, dx \le \int_{\partial H} w_h \, d\mathcal{H}^{n-1} + \int_H |\nabla w_h| \, dx . $$
函数$w_h$有紧支集。所以在方向$\nu$的直线上用微积分基本定理，得
$$ \int_{\partial H} w_h \, d\mathcal{H}^{n-1} = - \int_{\mathbb{R}^n \setminus H} \nabla w_h \cdot \nu \, dx \le \int_{\mathbb{R}^n \setminus H} |\nabla w_h| \, dx . $$
合起来得$|D(w_h 1_H)|(\mathbb{R}^n) \le \int |\nabla w_h|$。此外，在$L^1(\mathbb{R}^n)$中$w_h 1_H \to 1_{E \cap H}$。由@prop:fper-semicontinuous可知$P(E \cap H) \le P(E)$。

当$E = \mathbb{R}^n$且$n \ge 2$时，有$P(E) = 0$和$P(E \cap H) = P(H) = \infty$。当$n = 1$时，它们分别为$0$和$1$。
:::

::: solution exr:fper-rof
设$F(u)$，$u \in BV(\mathbb{R})$且$F(u) < \infty$，并设$m = \frac1L \int_0^L u$。均值使到常数的平方距离最小，所以$\int_0^L (u - c)^2 \ge L(m - c)^2$。我们断言$|Du|(\mathbb{R}) \ge 2|m|$。设$m > 0$；$m < 0$的情形在把$-u$替换后同理。在$(0, L)$中，取值$u \ge m$的点集具有正测度。由于$u \in L^1(\mathbb{R})$，对每个$\varepsilon > 0$，在$0$左侧和$L$右侧各有一个正测度集，在其上$|u| < \varepsilon$。如同@prop:fper-line的证明中那样，对几乎所有$x < y$有$u(y) - u(x) = Du((x, y])$。因此，对这三个集合中的几乎所有点$x < y < z$有$|Du|(\mathbb{R}) \ge |u(y) - u(x)| + |u(z) - u(y)| \ge 2(m - \varepsilon)$。这说明断言成立。所以
$$ F(u) \ge L(m - c)^2 + 2|m| . $$
作为$m$的函数，右边是凸函数。当$m > 0$时，其导数为$2L(m - c) + 2$。因此，若$cL > 1$，最小值在$m = c - \frac1L$处取得；若$cL \le 1$，最小值在$m = 0$处取得。具有此$m \ge 0$的函数$u = m \, 1_{(0, L)}$满足$|Du|(\mathbb{R}) = 2m$，且处处取等号。所以
$$ u = \max \big( c - \tfrac1L , 0 \big) \, 1_{(0, L)} $$
取得最小值。它是唯一的此类函数，因为$F$是严格凸的。跳跃保持在原位，高度减少$\frac1L$。当$cL \le 1$时，因此对于低矮或狭窄的台阶，有$u = 0$。
:::

::: solution exr:fper-unbounded
在极坐标下 $\int u \le \int_{|x| < 1} |x|^{-a} \, dx = 2\pi \int_0^1 r^{1-a} \, dr < \infty$。对于 $0 < |x| < 1$，我们有 $|\nabla u| = a |x|^{-a-1}$，其中的积分
$$ \int_{|x| < 1} |\nabla u| \, dx = 2\pi a \int_0^1 r^{-a} \, dr = \frac{2\pi a}{1 - a} . $$
这是一个关于$\mathbb{R}^2$的弱梯度。函数$u$在每个圆盘$B(0, \varepsilon)$外是利普希茨连续的。如果我们对$u \operatorname{div} X$在该区域分部积分，圆周上的边界项至多为$2\pi \varepsilon \cdot \varepsilon^{-a} \sup |X| \to 0$。因此，@eq:fper-gradient给出$|Du|(\mathbb{R}^2) = \frac{2\pi a}{1 - a}$。

对于$t \ge 0$，集合$\{u > t\}$是半径为$(1 + t)^{-1/a}$的圆盘，但要去掉点$0$。因此@thm:fper-coarea给出
$$ |Du|(\mathbb{R}^2) = \int_0^\infty 2\pi (1 + t)^{-1/a} \, dt = \frac{2\pi}{\frac1a - 1} = \frac{2\pi a}{1 - a} . $$
在直线上，每个$u \in BV(\mathbb{R})$除一个零测集外都有界。如同@exr:fper-rof的解答中那样，对几乎所有$x$和$y$有$|u(y) - u(x)| \le |Du|(\mathbb{R})$，且对其中某些$x$，$|u(x)|$很小。因此$|u| \le |Du|(\mathbb{R})$几乎处处成立。
:::

::: solution exr:fper-max
对每个$t$，有$\{ \max(u, v) > t \} = \{u > t\} \cup \{v > t\}$和$\{ \min(u, v) > t \} = \{u > t\} \cap \{v > t\}$。由@prop:fper-union
$$ P(\{ \max(u, v) > t \}; U) + P(\{ \min(u, v) > t \}; U) \le P(\{u > t\}; U) + P(\{v > t\}; U) . $$
对$t$积分，并四次使用@thm:fper-coarea。这些函数属于$L^1_{\mathrm{loc}}(U)$，所以定理适用，且允许取值$\infty$。

在直线上设$u = 1_{(0, 1)}$和$v = 1_{(1, 2)}$。除一个零测集外，最大值是$1_{(0, 2)}$，其变差为$2$，最小值是$0$。右边是$4$。
:::

::: solution exr:fper-graph
集合$E$在$D \times \mathbb{R}$中是开集，因为$\psi$连续。它在$D \times \mathbb{R}$中的边界是$\psi$的图像$G$。将$y$轴反向，并改变$x'$的一个坐标的符号。这是一个旋转；旋转后$E$位于一个利普希茨图形的上方。因此@prop:fper-lipschitz适用于$U = D \times \mathbb{R}$。它给出$P(E; U) = \mathcal{H}^{n-1}(G)$，由@eq:arco-graph可知这是$\int_D \sqrt{1 + |\nabla \psi|^2} \, dx'$。外法向量是
$$ \nu_E(x', \psi(x')) = \frac{(-\nabla \psi(x'), 1)}{\sqrt{1 + |\nabla \psi(x')|^2}} \qquad \text{for almost every } x' \in D . $$
对于$(-1, 1)$上的$\psi(x) = |x|$，$|\psi'| = 1$几乎处处成立，因此该数为$2\sqrt2$。
:::

::: solution exr:fper-grid-directions
对于斜率$m$，有$\cos \theta = \frac{1}{\sqrt{1 + m^2}}$和$\sin \theta = \frac{m}{\sqrt{1 + m^2}}$，程序使用数据$y < mx$。成本见表。最后一行是$2 \varphi_4$和$2 \varphi_8$。

| $h$ | $\frac12$，四 | $\frac12$，八 | $\frac13$，四 | $\frac13$，八 |
| --- | --- | --- | --- | --- |
| $1/8$ | $2.7500$ | $2.2374$ | $2.7500$ | $2.3106$ |
| $1/16$ | $2.7500$ | $2.2008$ | $2.5000$ | $2.1705$ |
| $1/32$ | $2.7500$ | $2.2008$ | $2.5625$ | $2.1872$ |
| $2 \varphi$ | $2.6833$ | $2.1593$ | $2.5298$ | $2.1593$ |

这些数$2 \varphi_4$是$\frac{6}{\sqrt5}$和$\frac{8}{\sqrt{10}}$。$2 \varphi_8$的两个值相等。两个斜率对应的角之和为$45°$，且$\varphi_8 = \frac{\cos(\theta - 22.5°)}{\cos 22.5°}$对所有$0 \le \theta \le 45°$成立。当$h = \frac1{32}$时，成本与$2 \varphi$的差至多为$3$个百分点，但与弦长$2$的差至少为$9$个百分点。

最小割不唯一。在全部十二种情形中，最小割中最小和最大的两个都不同。
:::

::: solution exr:fper-support
1. 对所有$X$，$\operatorname{div} X$在$E$和$E'$上的积分相等。所以$D1_E = D1_{E'}$，而@def:fper-reduced-boundary只用这个测度。拓扑边界可以改变。在@exr:fper-null-set中，它从圆变成闭圆盘。

2. 设$S$为所有满足$|D1_E|(B(x, r)) > 0$的$x \in U$的集合，对任意$r > 0$均满足$B(x, r) \subset U$。首先我们证明$S$是$\partial^*E$在$U$中的闭包。集合$S$在$U$中是闭集，并且包含$\partial^*E$。若$x \in U$不在闭包中，则存在一个球$B(x, r) \subset U$不包含$\partial^*E$的任何点。由@prop:fper-reduced-full得$|D1_E|(B(x, r)) = 0$，因此$x \notin S$。

现在设$B = B(x, r) \subset U$。若$|D1_E|(B) = 0$，则$1_E$在$B$中有弱导数$0$。由@prop:esb-constant，它在$B$上几乎处处为常数，所以$|E \cap B|$等于$0$或$|B|$。反之，若$|E \cap B|$等于$0$或$|B|$，则对所有$X \in C_c^\infty(B; \mathbb{R}^n)$有$\int_B 1_E \operatorname{div} X = 0$，所以$|D1_E|(B) = 0$。因此$x \in S$当且仅当$0 < |E \cap B(x, r)| < |B(x, r)|$对所有这样的$r$成立。若这对所有小的$r$成立，则对所有更大的$r$也成立。
:::

::: solution exr:fper-convex
我们可以设$P(E) < \infty$。若$K = \emptyset$或$K = \mathbb{R}^n$，则无须证明。否则设$x \notin K$，并设$p$是$K$中离$x$最近的点。开半空间$\{ y : (y - p) \cdot (x - p) > 0 \}$包含$x$，且与$K$不相交。因此，开集$\mathbb{R}^n \setminus K$是若干开半空间的并。可数个这样的半空间就有相同的并，因为$\mathbb{R}^n$的拓扑有可数基。

所以$K$是闭半空间$H_1, H_2, \dots$的交。闭半空间与开半空间只差一个零测集。设$E_k = E \cap H_1 \cap \dots \cap H_k$。使用@exr:fper-half-space共$k$次，得$P(E_k) \le P(E)$。集合$E_k$递减到$E \cap K$。由于$|E| < \infty$，得$|E_k \setminus (E \cap K)| \to 0$。由@prop:fper-semicontinuous，$P(E \cap K) \le P(E)$。

若$K \subset E$，则$E \cap K = K$。当$K = \emptyset$时，结论显然成立。对于开凸集$K \ne \emptyset$，可设$0 \in K$。于是对每个$\varepsilon > 0$都有$\overline{K} \subset (1 + \varepsilon) K$。因此对每个$R$有$|(\overline{K} \setminus K) \cap B(0, R)| \le \big( (1 + \varepsilon)^n - 1 \big) |B(0, R)|$，且$\overline{K} \setminus K$是零测集。所以$P(E \cap K) = P(E \cap \overline{K}) \le P(E)$。
:::

::: solution exr:fper-half-density
设$E_m$为前$m$个圆盘的并，$T_m$为其余圆盘的并。如同@ex:fper-dense中那样，$P(T_m) \le \sum_{j > m} 2\pi 2^{-j} = 2\pi 2^{-m}$。对每个开集$V$，由@prop:fper-union得$P(E; V) \le P(E_m; V) + P(T_m; V)$。这些测度都是有限 Radon 测度，且对博雷尔集$B$，存在开集$V \supset B$在测度意义下逼近它。因此，把$V$换成任意博雷尔集$B$，不等式仍成立。

取$B = \mathbb{R}^2 \setminus Z$。它是博雷尔集，因为$Z$是可数个圆的并。$E_m$的拓扑边界包含在$Z$中。其外的每一点都有一个邻域，在其中$1_{E_m}$为常数。所以$P(E_m; \mathbb{R}^2 \setminus Z) = 0$，且
$$ P(E; \mathbb{R}^2 \setminus Z) \le P(T_m) \le 2\pi 2^{-m} \to 0 . $$
由@thm:fper-degiorgi得$\mathcal{H}^1(\partial^*E \setminus Z) = 0$。由@thm:fper-federer，集合$E^{(1/2)}$与$\partial^*E$只差一个零测集。所以$\mathcal{H}^1(E^{(1/2)} \setminus Z) = 0$和$\mathcal{H}^1(E^{(1/2)}) = P(E) \le 2\pi$。由于$0 < |E| < \infty$，由@eq:fper-isoperimetric得$P(E) > 0$。
:::

::: solution exr:fper-lean
我们有$\int_{a_i}^{b_i} \varphi' = \varphi(b_i) - \varphi(a_i)$，且此数的绝对值至多为$2$。$k$个这样的数之和至多为$2k$。这就是$P(E) = 2k$中的上界。

对于区间$a_1 < b_1 < a_2 < b_2 < \dots < b_k$，设$\varphi(a_i) = -1$和$\varphi(b_i) = 1$。在这$2k$个点的每两个相邻点之间，用单调$C^1$函数连接两端的值；该函数在两端导数均为$0$。在$a_1$左侧和$b_k$右侧，令$\varphi$为常数。则$|\varphi| \le 1$，且$\int_E \varphi' = 2k$。

Lean 的陈述是上界。这些区间是半开区间，因此可能有共同的端点，且某个区间可能是空集。

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open MeasureTheory Set

theorem flux_le_two_card {ι : Type*} (s : Finset ι) (a b : ι → ℝ)
    (hab : ∀ i ∈ s, a i ≤ b i)
    (hd : (s : Set ι).PairwiseDisjoint fun i => Ioc (a i) (b i))
    {φ : ℝ → ℝ} (hφ : ContDiff ℝ 1 φ) (h1 : ∀ x, |φ x| ≤ 1) :
    |∫ x in ⋃ i ∈ s, Ioc (a i) (b i), deriv φ x| ≤ 2 * s.card := by
  have hc : Continuous (deriv φ) := hφ.continuous_deriv le_rfl
  have hi : ∀ i ∈ s, IntegrableOn (deriv φ) (Ioc (a i) (b i)) :=
    fun i _ => hc.integrableOn_Icc.mono_set Ioc_subset_Icc_self
  rw [integral_biUnion_finset s (fun i _ => measurableSet_Ioc) hd hi]
  calc |∑ i ∈ s, ∫ x in Ioc (a i) (b i), deriv φ x|
      ≤ ∑ i ∈ s, |∫ x in Ioc (a i) (b i), deriv φ x| :=
        Finset.abs_sum_le_sum_abs _ _
    _ ≤ ∑ _i ∈ s, (2 : ℝ) := by
        refine Finset.sum_le_sum fun i hs => ?_
        rw [← intervalIntegral.integral_of_le (hab i hs),
          intervalIntegral.integral_deriv_eq_sub
            (fun x _ => hφ.differentiable one_ne_zero x)
            (hc.intervalIntegrable _ _)]
        have h2 := abs_le.1 (h1 (a i))
        have h3 := abs_le.1 (h1 (b i))
        exact abs_le.2 ⟨by linarith [h2.2, h3.1], by linarith [h2.1, h3.2]⟩
    _ = 2 * s.card := by rw [Finset.sum_const, nsmul_eq_mul, mul_comm]
```
:::

::: solution exr:fper-discs
1. 设$E_m = D_1 \cup \dots \cup D_m$。各闭集互不相交，所以由@prop:fper-lipschitz得$D1_{E_m} = -\sum_{j \le m} \nu_j \, \mathcal{H}^1 \llcorner \partial D_j$，其中$\nu_j$是$D_j$的外法向量。设$\mu = \mathcal{H}^1 \llcorner Z$。圆周互不相交，所以$\mu(\mathbb{R}^2) = 2\pi \sum_j r_j < \infty$。在$\partial D_j$上设$\nu = \nu_j$。对$X \in C_c^1(\mathbb{R}^2; \mathbb{R}^2)$，有
$$ \int_E \operatorname{div} X \, dx = \lim_{m \to \infty} \int_{E_m} \operatorname{div} X \, dx = \lim_{m \to \infty} \sum_{j \le m} \int_{\partial D_j} X \cdot \nu_j \, d\mathcal{H}^1 = \int X \cdot \nu \, d\mu . $$
第一个等式成立，是因为$|E \setminus E_m| \le \pi \sum_{j > m} r_j^2 \to 0$；最后一个等式成立，是因为$\mu$有限。所以$D1_E = -\nu \mu$和$|D1_E| = \mu$。特别地，$P(E) = 2\pi \sum_j r_j$。

由@thm:fper-degiorgi还有$|D1_E| = \mathcal{H}^1 \llcorner \partial^*E$。所以$\mathcal{H}^1(Z \setminus \partial^*E) = |D1_E|(Z \setminus \partial^*E) = 0$，且$\mathcal{H}^1(\partial^*E \setminus Z) = |D1_E|(\partial^*E \setminus Z) = \mu(\partial^*E \setminus Z) = 0$。

2. 设$q_1, q_2, \dots$为开单位正方形$Q$中坐标均为有理数的点集。假定$D_1, \dots, D_{j-1}$在$Q$内互不相交的闭包。它们的闭包并不覆盖整个$q_i$。取第一个位于这些闭包之外的$q_i$。令$D_j$为以$q_i$为中心、半径为$r_j \le 2^{-j-1}$的圆盘。选择$r_j$足够小，使得其闭包包含于$Q$且不与其他闭包相交。每个$q_i$经过至多$i$步后，属于某个集合$\overline{D_j}$。因此，$E = \bigcup_j D_j$的闭包包含$\overline{Q}$，且等于$\overline{Q}$。由于$E$是开集，其拓扑边界为$\overline{Q} \setminus E$。我们有$|E| \le \sum_j \pi 4^{-j-1} = \frac{\pi}{12} < 1$。所以边界至少具有面积$1 - \frac{\pi}{12} = 0.738$，且$P(E) \le 2\pi \sum_j 2^{-j-1} = \pi$。

集合$\partial^*E$在这里是至多一个零测集的可数个闭曲线的并。该研究一般探讨有限周长集合的连通分支。
:::
