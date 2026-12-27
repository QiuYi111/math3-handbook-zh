---
title: 凯莱–克莱因几何
---

在第10章中，中心投影$\kappa(x) = (x_1 / x_3, x_2 / x_3)$把$\mathbf{H}^2$映到开单位圆盘上，并把其中的直线映到弦上（@sec:hyb-parallels）。现在我们在$\mathbb{RP}^2$中来看这幅图，其距离由交比给出。凯莱于1859年发现了这个距离[@cayley1859]，克莱因在1871年看出它给出了双曲平面@klein1871。

这里，$\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3$是洛伦兹型，$J = \operatorname{diag}(1, 1, -1)$是它的矩阵。@def:pmap-projective-conic的二次曲线$C = \{[x] : \langle x, x \rangle = 0\}$是坐标图$z \ne 0$中的单位圆。这条曲线上没有直线$z = 0$上的点，因为$x_3 = 0$和$x_1^2 + x_2^2 = 0$推出$x = 0$。

::: definition def:erl-klein-model (克莱因模型)
双曲平面的**克莱因模型**是开单位圆盘$D = \{[x] \in \mathbb{RP}^2 : \langle x, x \rangle < 0\}$，它在坐标图中是$\{u \in \mathbb{R}^2 : |u| < 1\}$。它的直线是弦，即对$\mathbb{RP}^2$中的直线$\ell$得到的非空集合$D \cap \ell$。它的运动是$\mathbb{RP}^2$中把$C$映到自身的射影变换。
:::

::: lean def:erl-klein-model
:::

过$D$中点$P$的直线与圆$C$恰好交于两点，即端点。两点间的距离用它们所在弦的两个端点计算，如@fig:erl-klein-model所示。

::: definition def:erl-cayley-klein-distance (凯利-克莱因距离) {lean="none: the definition uses the cross ratio of four points of a line in the projective plane, which this library has not defined yet"}
设$P \ne Q$是$D$中的点，$A$和$B$是直线$PQ$与$C$的两个交点。$P$与$Q$的**凯莱–克莱因距离**是
$$d_K(P, Q) = \tfrac12 \left| \log (A, B; P, Q) \right|,$$
且$d_K(P, P) = 0$。
:::

交换$A$和$B$会使交叉比取倒数（@thm:pmap-six-values），这只改变对数的符号，所以$d_K$与端点的命名无关。若$A, P, Q, B$按这个顺序排列，直线上相应的坐标为$a < p < q < b$，则由@lem:pmap-cross-ratio-coordinates得
$$(A, B; P, Q) = \frac{(p - a)(b - q)}{(b - p)(q - a)},$$
一个介于$0$与$1$之间的数。当$Q$趋近$B$时，因式$b - q$趋于$0$，距离无界增大。

::: figure fig:erl-klein-model {fig=g2-erl-klein-model width=0.55}
克莱因模型。过$P = (-0.2, 0.1)$和$Q = (0.5, 0.3)$的弦在圆$C$上的端点是$A$和$B$。交叉比$(A, B; P, Q)$等于$0.196$，所以$d_K(P, Q) = \tfrac12 \left| \log 0.196 \right| = 0.815$。
:::

::: theorem thm:erl-klein-distance (克莱因距离是双曲距离。) {lean="none: the statement uses the Cayley-Klein distance, which this library has not defined yet"}
对$\mathbf{H}^2$中的所有$x$和$y$，都有$d(x, y) = d_K(\kappa(x), \kappa(y))$。
:::

::: proof
点$\kappa(x)$在坐标图中对应$\mathbb{RP}^2$的点$[x]$。因此，对$\mathrm{O}^+(2,1)$中的$A$，有$\kappa(A x) = f_A(\kappa(x))$，其中$f_A$是$A$对应的射影变换。由于$\langle A x, A x \rangle = \langle x, x \rangle$，$f_A$把$C$映到$C$。所以它把$\kappa(x)$和$\kappa(y)$所在的直线及其两个端点，映到$\kappa(A x)$和$\kappa(A y)$所在的直线及其两个端点。由@thm:pmap-cross-ratio-invariant，
$$d_K(\kappa(A x), \kappa(A y)) = d_K(\kappa(x), \kappa(y)).$$
左边$d(x, y)$也不变。由@prop:erl-invariants-pairs的第1部分，可不妨设$x = e_3$和$y = (\sinh t, 0, \cosh t)$成立，且$t = d(x, y) > 0$成立。于是$\kappa(x) = (0, 0)$和$\kappa(y) = (\tanh t, 0)$。这条弦就是第一坐标轴，两个端点的坐标是$a = -1$和$b = 1$，并且
$$(A, B; P, Q) = \frac{(0 + 1)(1 - \tanh t)}{(1 - 0)(\tanh t + 1)} = \frac{\cosh t - \sinh t}{\cosh t + \sinh t} = e^{-2t}.$$
所以 $d_K(\kappa(x), \kappa(y)) = \tfrac12 \cdot 2t = t$。
:::

从基点出发，公式表示为$d_K(0, u) = \operatorname{artanh} |u|$。因此，点$(\tfrac12, 0)$到中心的距离为$\operatorname{artanh} \tfrac12 = \tfrac12 \log 3 \approx 0.549$。

::: theorem thm:erl-klein-isometric (克莱因模型是双曲平面) {lean="none: the statement uses the Cayley-Klein distance, which this library has not defined yet"}
1. 映射$\kappa$是从$\mathbf{H}^2$到$D$的双射。它将$\mathbf{H}^2$中的每条直线映射为一条弦，每条弦都是某条直线的像。
2. 射影变换$f$把$\mathbb{RP}^2$中的$C$映到自身，当且仅当$f = f_A$对某个$\mathrm{O}^+(2,1)$中的$A$成立，并且这样的$A$是唯一的。
3. 所以$\kappa$是从$\mathbf{H}^2$到$(D, d_K)$的等距映射，并将$\mathbf{H}^2$的等距变换映射为克莱因模型中的运动。
:::

::: proof
1. $\kappa$的逆是$u \mapsto (u_1, u_2, 1) / \sqrt{1 - |u|^2}$。以类空向量$n$（@prop:hyb-line-normal）为法向量的直线$L_n$是满足$\langle x, n \rangle = 0$的点集；对坐标满足$n_1 x_1 + n_2 x_2 - n_3 x_3 = 0$的点$[x]$所在的直线$\ell$，它映到$D \cap \ell$。反过来，设$\ell$是坐标图中与$D$相交的直线$\alpha u + \beta v = \gamma$。它到$0$的距离$|\gamma| / \sqrt{\alpha^2 + \beta^2}$小于$1$，所以$n = (\alpha, \beta, \gamma)$是类空的，且$D \cap \ell = \kappa(L_n)$。直线$z = 0$不与$D$相交。
2. 我们已看到，对每个$\mathrm{O}(2,1)$中的$A$，$f_A$都保持$C$不变。反过来，设$f = f_M$保持$C$不变，并令$S = M^{\mathsf T} J M$。则对$x = (\cos \theta, \sin \theta, 1)$和每个$\theta$，都有$x^{\mathsf T} S x = \langle M x, M x \rangle = 0$。利用$\cos^2 \theta = (1 + \cos 2\theta)/2$和$\sin^2 \theta = (1 - \cos 2\theta)/2$，这可写成
$$\tfrac12 (s_{11} + s_{22}) + s_{33} + \tfrac12 (s_{11} - s_{22}) \cos 2\theta + s_{12} \sin 2\theta + 2 s_{13} \cos \theta + 2 s_{23} \sin \theta = 0.$$
函数$1$、$\cos \theta$、$\sin \theta$、$\cos 2\theta$和$\sin 2\theta$线性无关，所以$s_{12} = s_{13} = s_{23} = 0$和$s_{11} = s_{22} = -s_{33} = \lambda$，即$S = \lambda J$。这里$\lambda \ne 0$，因为$M$可逆。型$S$与$J$合同，所以由@thm:form-sylvester知它有一个负平方项；而$\lambda J$在$\lambda < 0$时有两个负平方项。因此$\lambda > 0$，且$A = \pm M / \sqrt{\lambda}$满足$A^{\mathsf T} J A = J$和$f_A = f_M$。选取使$a_{33} > 0$成立的符号；于是由@lem:hyb-keep-sheet知$A$属于$\mathrm{O}^+(2,1)$。若还有$f_{A'} = f_A$，其中$A'$属于$\mathrm{O}^+(2,1)$，则$A' = c A$，$c^2 = 1$，而$a_{33}$的符号给出$c = 1$。
3. 这由@thm:erl-klein-distance的第2部分和@thm:hyb-isometries得出。
:::

所以，双曲几何是射影平面带有固定二次曲线时的几何，凯莱把这条二次曲线叫作绝对形。在克莱因模型中，直线是直的，但角不是：两条弦只有在中心处才以真实的角相交。第11章把同一平面画在庞加莱圆盘中，在那里角是真实的，而直线是圆弧。从克莱因模型到庞加莱圆盘的映射是$u \mapsto u / (1 + \sqrt{1 - |u|^2})$，如@exr:erl-klein-to-poincare所示。@fig:erl-klein-disc比较了这两幅图。

::: figure fig:erl-klein-disc {fig=g2-erl-klein-disc width=0.9}
$\mathbf{H}^2$中经过同一点$P$的三条直线，以及一条不与它们相交的直线，在克莱因模型（左）和第11章的庞加莱圆盘（右）中的样子。在圆盘中，这些直线是与边界正交的圆弧。两种模型中边界圆上的端点相同。
:::

## 椭圆平面与欧几里得平面

凯莱的构造也适用于其他二次曲线。二次曲线$x_1^2 + x_2^2 + x_3^2 = 0$没有实点，但每条实直线都与它交于两个复点。此时交叉比是复数，它的辐角给出椭圆平面中的距离（@def:sph-elliptic-plane）。

::: proposition prop:erl-elliptic-cayley-klein (椭圆距离作为交叉比) {lean="none: the statement uses the cross ratio of complex points, which this library has not defined yet"}
设$P = [x]$和$Q = [y]$是$\mathbb{RP}^2$中两个不同的点，椭圆距离为$\theta = \arccos \left( |x \cdot y| / (|x|\,|y|) \right)$。直线$PQ$与二次曲线$x_1^2 + x_2^2 + x_3^2 = 0$交于两个复点$A$和$B$，且$(A, B; P, Q) = e^{\pm 2 i \theta}$。所以$\theta = \tfrac12 \left| \arg (A, B; P, Q) \right|$，辐角的取值范围是$(-\pi, \pi]$。
:::

::: proof
将$x$和$y$缩放为单位向量，使用$x \cdot y \ge 0$。设$e = x$和$f$是它们张成空间的一组正交归一基，满足$y = \cos \theta \, e + \sin \theta \, f$，其中$0 < \theta \le \pi/2$。过$\mathbb{C}$的直线上的点为$[e + w f]$，其中$w$属于$\mathbb{C}$，且$[f]$。则$P$的坐标为$w = 0$，而$Q$的坐标为$w = \tan \theta$，或在$\theta = \pi/2$成立时为$\infty$。点$[e + w f]$位于二次曲线当且仅当$(e + w f) \cdot (e + w f) = 1 + w^2 = 0$，即$w = \pm i$，而$[f]$不在其上。由$a = i$和$b = -i$，得@lem:pmap-cross-ratio-coordinates，该式在每个域上成立。
$$(A, B; P, Q) = \frac{(0 - i)(\tan \theta + i)}{(0 + i)(\tan \theta - i)} = -\frac{\sin \theta + i \cos \theta}{\sin \theta - i \cos \theta} = -\frac{i e^{-i\theta}}{-i e^{i\theta}} = e^{-2 i \theta}.$$
当$\theta = \pi/2$时，含$\infty$的因式被约去，其值为$(0 - i)/(0 + i) = -1 = e^{-i\pi}$。交换$A$和$B$得到$e^{2 i \theta}$。
:::

凯利把这两种情况写成一个公式。距离等于一个常数乘以含绝对形的交比的对数，双曲平面用因子$\tfrac12$，椭圆平面用因子$\tfrac{1}{2i}$。欧几里得平面是这一方案的极限情形，此时绝对形移到无穷远处。

::: proposition prop:erl-euclidean-limit (欧几里得平面作为极限) {lean="none: this library has not stated it yet"}
对于$R > 0$，设$d_R(P, Q) = \tfrac{R}{2} \left| \log (A, B; P, Q) \right|$，其中$A$和$B$是圆$|u| = R$上弦$PQ$的两个端点。对于$\mathbb{R}^2$中的固定点$P$和$Q$，当$R \to \infty$时，$d_R(P, Q) \to |PQ|$。
:::

::: proof
设$R > c = \max(|P|, |Q|)$，并使用直线上的弧长坐标，其中$a < p < q < b$和$\delta = q - p = |PQ|$。于是
$$-\log (A, B; P, Q) = \log \frac{q - a}{p - a} + \log \frac{b - p}{b - q} = \log \Big(1 + \frac{\delta}{p - a}\Big) + \log \Big(1 + \frac{\delta}{b - q}\Big).$$
这里$p - a = |PA|$和$b - q = |QB|$位于$R - c$与$R + c$之间，因为$A$和$B$落在半径为$R$的圆上。所以$R / (p - a) \to 1$。又因为当$s \to 0$时$\log(1 + s) / s \to 1$，所以第一项乘以$R/2$趋于$\delta / 2$。第二项也一样，两项之和趋于$\delta$。
:::

映射$u \mapsto u / R$保持交比，所以半径为$R$、$d_R$定义的圆盘就是所有距离都乘以$R$的双曲平面。由@thm:pdh-area-defect，$\mathbf{H}^2$中三角形的面积等于它的角亏，因此在缩放后的平面中，三角形的内角和为$\pi - \text{area} / R^2$。当$R$增大时，角亏趋于$0$，固定区域的几何趋于欧几里得几何。同样，半径为$R$的球面也趋于平面。

::: check chk:erl-cayley-klein
1. 在克莱因模型中找出$d_K(0, (0.6, 0))$。
2. 圆盘上的映射$u \mapsto -u$是克莱因模型中的运动吗？是$\mathrm{O}^+(2,1)$中的哪个矩阵给出了它？
3. 求$[1 : 0 : 0]$与$[1 : 1 : 0]$的椭圆距离，以及@prop:erl-elliptic-cayley-klein的交叉比。
:::
