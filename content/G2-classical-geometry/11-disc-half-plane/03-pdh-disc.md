---
title: 庞加莱圆盘
---

球极投影把球面映到平面上并保持角度（@thm:sph-stereographic-conformal）。同样的想法，用双曲面代替球面，就得到$\mathbf{H}^2$的一幅角度真实的平面图像。

::: definition def:pdh-disc (庞加莱圆盘)
设 $\mathbb{D} = \{ z \in \mathbb{C} : |z| < 1 \}$。映射 $\sigma \colon \mathbf{H}^2 \to \mathbb{D}$ 是
$$\sigma(x) = \frac{x_1 + i x_2}{1 + x_3}.$$
**庞加莱圆盘**是$\mathbb{D}$，其距离由$d(\sigma x, \sigma y) = d(x, y)$给出，其中距离的定义见@def:hyb-distance；它的直线是双曲直线的像。
:::

::: lean def:pdh-disc
:::

点$\sigma(x)$是从$(0, 0, -1)$到$x$的线段与平面$x_3 = 0$的交点，如图@fig:pdh-projection所示。因为$x_3 \ge 1$且$x_1^2 + x_2^2 = x_3^2 - 1$，所以有$|\sigma(x)|^2 = (x_3 - 1)/(x_3 + 1) < 1$。该映射是到$\mathbb{D}$的双射，其逆为
$$\sigma^{-1}(z) = \frac{1}{1 - |z|^2} \big( 2 \operatorname{Re} z, \ 2 \operatorname{Im} z, \ 1 + |z|^2 \big).$$
为验证这一点，注意右边的向量具有形式$\langle x, x \rangle = (4|z|^2 - (1 + |z|^2)^2)/(1 - |z|^2)^2 = -1$，且$x_3 > 0$，同时$1 + x_3 = 2/(1 - |z|^2)$。

::: figure fig:pdh-projection {fig=g2-pdh-projection width=0.62}
双曲面的截面$x_2 = 0$。从$(0, 0, -1)$到$\mathbf{H}^2$上一点$x$的线段与平面$x_3 = 0$交于$\sigma(x)$，该点在单位圆盘内。双曲面上远处的点趋近于单位圆，渐近线则趋向于单位圆上的两个点$\pm 1$。
:::

原点$e_3$映到$0$，点$p(t) = (\sinh t, 0, \cosh t)$映到$\sinh t / (1 + \cosh t) = \tanh(t/2)$。所以
$$d(0, r) = 2 \operatorname{artanh} r = \ln \frac{1 + r}{1 - r} \qquad (0 \le r < 1),$$
并且单位圆与$0$相距无穷远。当$x$沿光状向量$\ell$的射线趋于无穷时，点$\sigma(x)$趋于$(\ell_1 + i \ell_2)/\ell_3$。于是@def:hyb-ideal-point的理想点变成单位圆上的点，正如第10章的映射$\kappa$所示。

## 距离与直线

::: proposition prop:pdh-distance-disc (圆盘中的距离) {lean="none: this library has not stated it yet"}
对于$\mathbb{D}$中的$z$和$w$，
$$\cosh d(z, w) = 1 + \frac{2 |z - w|^2}{(1 - |z|^2)(1 - |w|^2)}.$$
:::

::: proof
设$x = \sigma^{-1} z$，$y = \sigma^{-1} w$，
$$-\langle x, y \rangle = \frac{(1 + |z|^2)(1 + |w|^2) - 4 \operatorname{Re}(z \overline{w})}{(1 - |z|^2)(1 - |w|^2)}.$$
分子减去$(1 - |z|^2)(1 - |w|^2)$等于$2|z|^2 + 2|w|^2 - 4 \operatorname{Re}(z \overline{w}) = 2 |z - w|^2$。
:::

由于$\cosh d - 1 = 2 \sinh^2(d/2)$，该公式也等于$\sinh(d/2) = |z - w| / \sqrt{(1 - |z|^2)(1 - |w|^2)}$。

设$n$为单位类空向量，因此$L_n = \mathbf{H}^2 \cap n^{\perp}$是一条直线（@prop:hyb-line-normal）。对于$x = \sigma^{-1}(z)$，
$$(1 - |z|^2) \langle x, n \rangle = 2 n_1 \operatorname{Re} z + 2 n_2 \operatorname{Im} z - n_3 (1 + |z|^2).$$
设$B = n_1 + i n_2$，则有$2 n_1 \operatorname{Re} z + 2 n_2 \operatorname{Im} z = \overline{B} z + B \overline{z}$。所以$\sigma(L_n)$是三元组对应的广义圆落在$\mathbb{D}$中的部分。
$$C_n = (-n_3, \ n_1 + i n_2, \ -n_3), \qquad |B|^2 - AC = n_1^2 + n_2^2 - n_3^2 = 1.$$
这里$A = C$，所以由@lem:pdh-power-of-point可知，$C_n$与单位圆正交。反过来，与单位圆正交的广义圆有三元组$(A, B, A)$；可以适当缩放，使$|B|^2 - A^2 = 1$，这时$n = (\operatorname{Re} B, \operatorname{Im} B, -A)$就能把它还原。所以$\mathbb{D}$的直线是：当$n_3 = 0$时的直径；以及与单位圆成直角相交的圆弧，如图@fig:pdh-disc-lines所示。

::: figure fig:pdh-disc-lines {fig=g2-pdh-disc-lines width=0.5}
$\mathbb{D}$的直线。过点$P$有两条与直线$\ell$（带重音记号）的极限平行线，它们与该直线共享一个端点，还有许多直线完全不与$\ell$相交。
:::

## 反射与等距变换

::: theorem thm:pdh-disc-isometric (反射是反向。) {lean="none: the proof is long and is left to a later pass"}
在广义圆$\iota$上的反演$C_n$将$\mathbb{D}$映射到自身，并保持@prop:pdh-distance-disc的距离。它对应于$L_n$中的双曲反射：$\sigma(r_n(x)) = \iota(\sigma(x))$对所有$x$∈$\mathbf{H}^2$成立。
:::

::: proof
如果$C_n$是通过$0$的一条直线，则$\iota$是欧几里得反射，它保持$|z|$和$|z - w|$。否则$C_n$是以$a$为圆心、半径为$\rho$的圆，并且$|a|^2 = 1 + \rho^2$，因为它与单位圆正交。由@prop:pdh-inversion-complex知，$\iota(z) = a + \rho^2 u / |u|^2$与$u = z - a$。将$|z|^2 = |a|^2 + 2 \operatorname{Re}(\overline{a} u) + |u|^2$和$|\iota z|^2$以相同方式展开，并使用$1 - |a|^2 = -\rho^2$。这得到
$$1 - |\iota z|^2 = \frac{\rho^2 (1 - |z|^2)}{|z - a|^2}, \qquad |\iota z - \iota w| = \frac{\rho^2 |z - w|}{|z - a| \, |w - a|}.$$
第二个恒等式成立是因为$\iota z - \iota w = \rho^2 (\overline{w} - \overline{z}) / ((\overline{z} - \overline{a})(\overline{w} - \overline{a}))$。第一个表明$\iota$将$\mathbb{D}$映射到自身。将两者代入@prop:pdh-distance-disc：因子$\rho^2$、$|z - a|$和$|w - a|$相互抵消，因此$\iota$保持距离。

所以$f = \sigma^{-1} \iota \sigma$是一个双曲等距变换，且由@thm:hyb-isometries可知它是$A$形式的矩阵，属于$\mathrm{O}^+(2,1)$。它固定$L_n$上的每一个点，因为$\iota$固定$C_n$上的每一个点。直线$L_n$张成平面$n^{\perp}$，因此$A$在$n^{\perp}$上逐点固定，并将$n$映射为一个与$n^{\perp}$正交的单位向量，该向量是$n$或$-n$。在第一种情形下$A = I$，但$\iota$在$\mathbb{D}$上不是恒等变换。因此$A n = -n$，且$A = r_n$。
:::

由@thm:hyb-three-reflections，$\mathbb{D}$的每个等距变换都是至多三个关于与单位圆正交的圆的反演的乘积，因此它是莫比乌斯映射或反莫比乌斯映射（@thm:pdh-inversive-mobius）。这些映射保持欧几里得角，因此也给出@def:hyb-angle的双曲角。在$e_3$处，方向为$u$的线段是$\cosh t \, e_3 + \sinh t \, u$，且$\sigma$把它映射到半径$\tanh(t/2) (u_1 + i u_2)$。所以在$0$处，两条线段之间的双曲角就是它们的欧几里得角。等距变换把每个点送到保持这两种角的点（$0$）（@lem:hyb-transitive），因此$\mathbb{D}$的每一点处双曲角都等于欧几里得角。

::: theorem thm:pdh-disc-isometries (圆盘的等距变换) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{D}$的等距变换是这些映射
$$z \mapsto e^{i\theta} \frac{z - a}{1 - \overline{a} z} \qquad \text{and} \qquad z \mapsto e^{i\theta} \frac{\overline{z} - a}{1 - \overline{a} \, \overline{z}},$$
$\theta$为实数且$|a| < 1$。第一类保持方向。
:::

::: proof
设 $\varphi_a(z) = (z - a)/(1 - \overline{a} z)$。稍作计算可得
$$|1 - \overline{a} z|^2 - |z - a|^2 = (1 - |a|^2)(1 - |z|^2), \qquad \varphi_a(z) - \varphi_a(w) = \frac{(1 - |a|^2)(z - w)}{(1 - \overline{a} z)(1 - \overline{a} w)}.$$
第一个恒等式给出$1 - |\varphi_a(z)|^2 = (1 - |a|^2)(1 - |z|^2)/|1 - \overline{a} z|^2$，因此$\varphi_a$将$\mathbb{D}$映射到自身。由第二个恒等式，因子在@prop:pdh-distance-disc中抵消，如同在@thm:pdh-disc-isometric的证明中一样，所以$\varphi_a$是等距变换。旋转$z \mapsto e^{i\theta} z$和反射$z \mapsto \overline{z}$保持$|z|$和$|z - w|$不变，因此列表中的所有变换都是等距变换。

反过来，设$f$是一个等距变换且$b = f(0)$。则$g = \varphi_b \circ f$固定$0$。在$\sigma$下，它是一个固定$e_3$的矩阵，因此$g = \operatorname{diag}(Q, 1)$在$Q$中满足$\mathrm{O}(2)$（@lem:hyb-transitive）。由于$\sigma$与$\operatorname{diag}(Q, 1)$可交换，$g$是$z \mapsto e^{i\theta} z$或$z \mapsto e^{i\theta} \overline{z}$。现在$\varphi_b^{-1} = \varphi_{-b}$，且结合$a = -e^{-i\theta} b$，
$$\varphi_{-b}(e^{i\theta} z) = \frac{e^{i\theta} z + b}{1 + \overline{b} e^{i\theta} z} = e^{i\theta} \frac{z - a}{1 - \overline{a} z}.$$
$g(z) = e^{i\theta} \overline{z}$的情形给出第二种形式。第一类的映射是莫比乌斯映射，第二类的映射是反莫比乌斯映射。
:::

::: example ex:pdh-disc-distance (圆盘内的距离)
对于$z = 1/2$和$w = i/2$，$|z - w|^2 = 1/2$和$1 - |z|^2 = 1 - |w|^2 = 3/4$。所以$\cosh d = 1 + 1/(9/16) = 25/9$，以及$d \approx 1.681$。我们可以用第十章来验证这一点。这两个点分别距离$\ln 3$到$0$，且在$0$处的角度为$\pi/2$，因为$0$处的双曲角等于欧几里得角。因此，双曲勾股定理（@thm:hyb-pythagoras）也给出$\cosh d = \cosh^2(\ln 3) = (5/3)^2 = 25/9$。
:::

::: check chk:pdh-disc
1. 求$\mathbb{D}$中从$0$到$0.9$以及从$0$到$0.99$的距离。
2. 求直线$\mathbb{D}$的三元组，其法向量为$n = (\sqrt{2}, 0, 1)$，并求它的中心和半径。
3. 给出$\mathbb{D}$的一个保持定向的等距变换，它把$1/2$映到$0$，并固定单位圆上的点$1$。
:::
