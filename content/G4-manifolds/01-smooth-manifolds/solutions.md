---
title: 答案与解法
---

## 自我检测

::: answer chk:smf-four-examples
1. 由$(x, y, z) = (2, -4, 2)$可得$(x/z, y/z) = (1, -2)$和$(y/x, z/x) = (-2, 1)$。直线上的另一点，例如$(-1, 2, -1)$，给出相同的数值。
2. 值$u = \pi$被遗漏，因此映射遗漏了圆$u = \pi$，即点$\big( -(a + b\cos v), 0, b\sin v \big)$。值$v = 0$被遗漏，因此也遗漏了外圆$v = 0$，即点$\big( (a + b)\cos u, (a + b)\sin u, 0 \big)$。这两个圆相交于唯一一点$(-(a + b), 0, 0)$。
3. 环面是紧致的，因此同胚的像会是$\mathbb{R}^2$中的一个非空紧开集。$\mathbb{R}^2$中的紧集是闭且有界的。在连通空间$\mathbb{R}^2$中，一个非空的既开又闭的集合就是整个$\mathbb{R}^2$，而它并非有界。
:::

::: answer chk:smf-charts
1. 这里$1 - z = 0.2$和$1 + z = 1.8$。所以$\varphi_N(0, 0.6, 0.8) = (0, 3)$和$\varphi_S(0, 0.6, 0.8) = (0, 1/3)$。第一个点的长度平方是$9$，且$(0, 3)/9 = (0, 1/3)$。
2. 由@eq:smf-stereo-inverse与$\lVert \mathbf{u} \rVert^2 = 1$、$\varphi_N^{-1}(1, 0) = (2, 0, 0)/2 = (1, 0, 0)$，得赤道上一点。由$\mathbf{u} = \mathbf{0}$、$\varphi_N^{-1}(0, 0) = (0, 0, -1)$，得南极点。
3. 不成立。假设原点的一个邻域与$\mathbb{R}$的一个开集同胚。原点像的邻域的原像是一个邻域$U$，它同胚于一个开区间。因此，去掉原点后的$U$恰好有两个连通分支。但$U$包含四条半轴各自的一小段，所以去掉原点后的$U$至少分成四个不相交的开部分。
:::

::: answer chk:smf-atlases
1. 由@eq:smf-inversion，$\varphi_S \circ \varphi_N^{-1}(3, 4) = (3, 4)/25 = (0.12, 0.16)$。雅可比行列式为$-1/\lVert \mathbf{u} \rVert^4 = -1/625$。
2. 是的，映射$\psi$是光滑的，且$\psi'(t) = 3t^2 + 1 > 0$。因此$\psi$是$\mathbb{R}$到$\mathbb{R}$的双射，其逆映射是一元情形下的反函数定理所给出的，是光滑的。两个过渡映射$\psi \circ \mathrm{id}^{-1} = \psi$和$\mathrm{id} \circ \psi^{-1} = \psi^{-1}$都是光滑的。
3. 是的，与恒等坐标图的过渡映射在$(0, \infty)$上是$\log$，在$\mathbb{R}$上是$\exp$，且两者都是光滑的。与$\mathcal{A}$中每个坐标图相容的坐标图都在最大图册中。
:::

::: answer chk:smf-examples
1. 不对。矩阵$\mathrm{diag}(1, 0)$的秩为$1$，而$\mathrm{diag}(1, \varepsilon)$对每个$\varepsilon \ne 0$的秩为$2$。因此，关于$\mathrm{diag}(1, 0)$的任意邻域都不在该集合内。
2. 两个角度坐标图的三重乘积$\alpha \times \beta \times \gamma$给出$2^3 = 8$个坐标图。维数是$1 + 1 + 1 = 3$。
3. 由@eq:smf-stereographic中将$z$替换为$-z$，得$\varphi_S^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, 1 - \lVert \mathbf{u} \rVert^2 \big)/(1 + \lVert \mathbf{u} \rVert^2)$。其第三坐标为正当且仅当$\lVert \mathbf{u} \rVert < 1$。在此集合上$\gamma_3^+ \circ \varphi_S^{-1}(\mathbf{u}) = 2\mathbf{u}/(1 + \lVert \mathbf{u} \rVert^2)$。
:::

::: answer chk:smf-projective
1. 过点$(2, -4, 2)$的直线：$\varphi_1 = (-4/2, 2/2) = (-2, 1)$，$\varphi_2 = (2/(-4), 2/(-4)) = (-1/2, -1/2)$和$\varphi_3 = (2/2, -4/2) = (1, -2)$。
2. 点$[x : y : z]$在$x = 0$和$y = 0$时不属于任一坐标图。因此它是唯一一点$[0 : 0 : 1]$。
3. 矩阵$X$的行是$(1, 0)$、$(1, 1)$、$(0, 1)$和$(1, 0)$。这里$X_I$的行是$(1, 0)$和$(1, 1)$，并包含行$(1, 0)$和$(-1, 1)$的逆。矩阵$X X_I^{-1}$的行$3$和$4$是$(-1, 1)$和$(1, 0)$。因此坐标图值为$\begin{pmatrix} -1 & 1 \\ 1 & 0 \end{pmatrix}$。
:::

::: answer chk:smf-rotations
1. 该矩阵将$\mathbf{e}_1 \mapsto \mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$，因此它固定$(1, 1, 1)$。它的迹为$0 = 1 + 2\cos\theta$，因此$\theta = 2\pi/3$。反对称部分$(A - A^{\mathsf T})/2$是$\sin\theta \, K$，其中$K$是$\mathbf{n} = (1, 1, 1)/\sqrt{3}$的叉积矩阵。因此$A$是绕$(1, 1, 1)/\sqrt{3}$旋转$2\pi/3$。
2. 它是绕$\mathbf{e}_3$旋转$\pi$。在球中，它是边界球面上的两个对径点$\pm \pi \mathbf{e}_3$，商映射将它们粘合在一起。@alg:smf-axis-angle返回$\pi \mathbf{e}_3$。
3. 由@eq:smf-cayley及$\theta = \pi/2$与$\mathbf{n} = \mathbf{e}_1$，Cayley 向量为$-\tan(\pi/4) \, \mathbf{e}_1 = (-1, 0, 0)$。
:::

::: answer chk:smf-boundary
1. 是的，$[0, 1)$的恒等映射是一个映到$\mathbb{H}^1 = [0, \infty)$的开集$[0, 1)$的坐标图。它将$0$映射到$\partial \mathbb{H}^1$，并将其它点映射到$x > 0$。因此边界是$\{ 0 \}$。
2. 两个圆$\lVert \mathbf{x} \rVert = 1$和$\lVert \mathbf{x} \rVert = 2$。靠近外圆时使用@ex:smf-closed-ball的坐标图，以$2 - \lVert \mathbf{x} \rVert$为最后一个坐标；靠近内圆时使用$\lVert \mathbf{x} \rVert - 1$。
3. 开球$\lVert \mathbf{x} \rVert < 1$的点是内点，由恒等坐标图可知。球面$S^2$的点是边界点，由@ex:smf-closed-ball可知。
:::

::: answer chk:smf-link-g3
1. 参数化是开上半球面$z > 0$上图形坐标图$\gamma_3^+(x, y, z) = (x, y)$的逆。
2. 是的，去掉顶点后，该圆锥是两个不相交集合$z = \sqrt{x^2 + y^2}$和$z = -\sqrt{x^2 + y^2}$在$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$上的并集。函数$\sqrt{x^2 + y^2}$在此处是光滑的。因此，依据@prop:smf-graph-charts，这两个图形坐标图构成一个光滑图册，去掉顶点的圆锥是一个有两个连通分支的光滑$2$维流形。
:::

## 练习题

::: solution exr:smf-circle-graph
$\gamma_2^+$的反函数是$x \mapsto (x, \sqrt{1 - x^2})$，定义在$(-1, 1)$上。定义域的重叠部分是满足$x > 0$和$y > 0$的弧，且$\gamma_2^+$将其映到$(0, 1)$上。因此
$$ \gamma_1^+ \circ (\gamma_2^+)^{-1}(x) = \sqrt{1 - x^2} , \qquad 0 < x < 1 . $$
它的导数是 $-x/\sqrt{1 - x^2}$，在 $(0, 1)$上为负。该映射是 $(0, 1)$到 $(0, 1)$的双射，其反函数 $y \mapsto \sqrt{1 - y^2}$具有相同的形式。因此它是一个微分同胚。其他的坐标变换映射也具有相同的形式，只是符号有所改变。
:::

::: solution exr:smf-circle-one-chart
设 $\varphi$ 是从 $S^1$ 到 $\mathbb{R}$ 的开集 $W$ 上的同胚。

在紧致性方面：$W$是紧致的，因此它是闭集且有界。它非空，并且在连通空间$\mathbb{R}$中既是开集又是闭集。所以$W = \mathbb{R}$，而它并非有界。

在连通性方面：$W$是连通的，因此是一个开区间$(a, b)$。取一点$p \in S^1$。则$S^1 \setminus \{ p \}$是连通的，因为它是一个角度开区间的像。但它的像$(a, b) \setminus \{ \varphi(p) \}$有两个连通分支。
:::

::: solution exr:smf-gr-small
$\mathrm{Gr}(k, \mathbb{R}^n)$的维数是$k(n - k)$，对于每组$I$个$k$索引，有一个坐标图，因此共有$\binom{n}{k}$个坐标图。对于$\mathrm{Gr}(2, \mathbb{R}^4)$：维数为$4$，有$6$个坐标图。对于$\mathrm{Gr}(3, \mathbb{R}^5)$：维数为$6$，有$10$个坐标图。对于$k = n - 1$：维数为$n - 1$，有$n$个坐标图。每个超平面由其法线确定，因此$\mathrm{Gr}(n - 1, \mathbb{R}^n)$等于$\mathbb{R}P^{n-1}$，如@exr:smf-gr-dual所示的$n = 3$情形。
:::

::: solution exr:smf-odd-powers
$\psi_k$的逆映射是实数$k$次方根$t \mapsto t^{1/k}$，其符号由$t$的符号决定。因此$\psi_m \circ \psi_k^{-1}(t) = t^{m/k}$，其符号由$t$的符号决定。如果$m/k$不是整数，那么这个映射在$0$处不光滑：某个阶数不超过$\lceil m/k \rceil$的导数在$0$附近无界。如果$m/k$是大于$1$的整数，那么该映射是光滑的，但它的逆映射$t^{k/m}$不是。所以，$\psi_k$和$\psi_m$相容当且仅当$k = m$。

所以，这些坐标图给出了无穷多个光滑结构：每个奇数$k$对应一个极大图册，而且它们彼此不同。第二章表明，通过映射$\psi_k$，每一个结构都与$\mathbb{R}$的标准结构微分同胚。
:::

::: solution exr:smf-stereo-sn
写$s = \lVert \mathbf{u} \rVert^2$。如同@eq:smf-stereo-inverse，$\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$。然后$1 + x^{n+1} = 2s/(s + 1)$，以及
$$ \varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \frac{2\mathbf{u}}{s + 1} \cdot \frac{s + 1}{2s} = \frac{\mathbf{u}}{s} . $$
$u^i/s$的偏导数是$\delta^i_j/s - 2u^i u^j/s^2$。因此雅可比矩阵是$s^{-1}(I - 2\mathbf{v}\mathbf{v}^{\mathsf T})$，对应的单位向量是$\mathbf{v} = \mathbf{u}/\lVert \mathbf{u} \rVert$。矩阵$I - 2\mathbf{v}\mathbf{v}^{\mathsf T}$是垂直于$\mathbf{v}$的超平面的反射，其行列式为$-1$。所以雅可比行列式是$-s^{-n} = -\lVert \mathbf{u} \rVert^{-2n}$。
:::

::: solution exr:smf-circle-charts
先证明一个恒等式。设$h = \theta/2$，
$$ \tan\Big( \frac{\pi}{4} + h \Big) = \frac{\cos h + \sin h}{\cos h - \sin h} = \frac{(\cos h + \sin h)^2}{\cos^2 h - \sin^2 h} = \frac{1 + \sin\theta}{\cos\theta} = \frac{\cos\theta}{1 - \sin\theta} , $$
其中最后一步使用了$(1 + \sin\theta)(1 - \sin\theta) = \cos^2\theta$。

$\alpha_\pi$的定义域是$S^1 \setminus \{ (-1, 0) \}$，$\varphi_N$的定义域是$S^1 \setminus \{ (0, 1) \}$。因此，重叠部分的角度为$\theta \in (-\pi, \pi/2) \cup (\pi/2, \pi)$，过渡映射在该处为$\theta \mapsto \tan(\pi/4 + \theta/2)$。在$(-\pi, \pi/2)$上，角$\pi/4 + \theta/2$取遍$(-\pi/4, \pi/2)$，在$(\pi/2, \pi)$上取遍$(\pi/2, 3\pi/4)$。在每一块上，$\tan$光滑，且导数为正，等于$\frac12 \sec^2$。其逆映射为$s \mapsto 2\arctan s - \pi/2$加上$0$或$2\pi$，这也是光滑的。两个像分别是$(-1, \infty)$和$(-\infty, -1)$，所以该过渡映射是到$\mathbb{R} \setminus \{ -1 \} = \varphi_N(\text{overlap})$上的微分同胚。
:::

::: solution exr:smf-rp1
1. 将$(x, y)$乘以$\lambda \ne 0$，$Q$的分子和分母都会乘以$\lambda^2$。所以$Q$是良定义的。由$x + iy = re^{i\theta}$，分子是$(x + iy)^2 = r^2 e^{2i\theta}$的实部与虚部组成的数对。所以$Q[x : y]$是$S^1$上的点$e^{2i\theta}$。$\mathbb{R}^2$中的一条直线在乘上$\pi$的倍数之前只能确定$\theta$，因此$2\theta$在乘上$2\pi$的倍数之前只能确定。$S^1$上的每个点$e^{i\beta}$都恰好来自一条直线，且满足$\theta = \beta/2$。所以$Q$是双射。
2. 这里 $\varphi_1^{-1}(s) = [1 : s]$，和 $Q[1 : s] = (1 - s^2, 2s)/(1 + s^2)$。它的第一个坐标大于 $-1$，所以位于 $\sigma_-$的定义域内。然后 $1 + x = 2/(1 + s^2)$，和 $\sigma_-(Q[1 : s]) = 2s/2 = s$。同样地，$Q[s : 1] = (s^2 - 1, 2s)/(s^2 + 1)$ 和 $1 - x = 2/(s^2 + 1)$，因此 $\sigma_+(Q[s : 1]) = s$。
3. 第二部分说明$\sigma_- \circ Q = \varphi_1$在$U_1$上成立，$\sigma_+ \circ Q = \varphi_2$在$U_2$上成立。又有$Q[0 : 1] = (-1, 0)$和$Q[1 : 0] = (1, 0)$，所以$Q(U_1)$和$Q(U_2)$分别是$\sigma_-$和$\sigma_+$的定义域。因此$Q$是同胚，并且它把图册$\{ \varphi_1, \varphi_2 \}$变成$S^1$的图册$\{ \sigma_-, \sigma_+ \}$。坐标图$\sigma_\pm$是以$(\pm 1, 0)$为中心的球极投影坐标图，它们与$\varphi_N$和$\varphi_S$相容。例如，当$t \ne 1$时，$\sigma_+ \circ \varphi_N^{-1}(t) = (t + 1)/(t - 1)$是光滑映射，逆映射的形式相同。第二章把这样的映射称为$Q$的微分同胚。
:::

::: solution exr:smf-torus-quotient
1. 边长为$1$的开正方形中，任意两点的差向量，其两个坐标都在$(-1, 1)$中。所以它们不可能相差一个$\mathbb{Z}^2$中的非零向量，并且$q$在$W_{\mathbf{a}}$上是单射。映射$q$是开映射，因为$q^{-1}(q(O))$是平移集$O + \mathbf{n}$（$\mathbf{n} \in \mathbb{Z}^2$）的并。所以$q|_{W_{\mathbf{a}}}$是到开集$q(W_{\mathbf{a}})$上的同胚，$\chi_{\mathbf{a}}$是到$W_{\mathbf{a}}$上的同胚。以$(0, 0)$、$(\frac12, 0)$、$(0, \frac12)$和$(\frac12, \frac12)$为中心的四个正方形已经覆盖$T$。对于两个坐标图，$\chi_{\mathbf{b}} \circ \chi_{\mathbf{a}}^{-1}(\mathbf{x})$是$W_{\mathbf{b}}$中与$\mathbf{x}$相差一个$\mathbb{Z}^2$向量的点。所以在每个互不相交的开集$W_{\mathbf{a}} \cap (W_{\mathbf{b}} - \mathbf{n})$上，它是$\mathbf{x} \mapsto \mathbf{x} + \mathbf{n}$，因而是光滑的。
2. $E$是良定义的，因为$e^{2\pi i(s + n)} = e^{2\pi i s}$；它是双射，因为$e^{2\pi i s}$在相差一个整数的意义下确定$s$。它是连续的，因为$E \circ q$连续。$S^1 \times S^1$的每个点附近都有一个角度坐标图的乘积$\alpha \times \beta$。在这样的坐标图中，在每个点附近都有$(\alpha \times \beta) \circ E \circ \chi_{\mathbf{a}}^{-1}(s, t) = (2\pi s + c_1, 2\pi t + c_2)$，其中常数$c_1, c_2$是$2\pi$的倍数。这个映射光滑，逆映射也光滑。所以$E$是同胚，因为它在每个坐标图中都是同胚；而$T$是豪斯多夫空间，因为$S^1 \times S^1$是。坐标图$\chi_{\mathbf{a}} \circ E^{-1}$与角度坐标图的乘积相容。
:::

::: solution exr:smf-hemisphere
在赤道上满足$x > 0$的一点附近，在$H \cap \{ x > 0 \}$上设$\varphi(x, y, z) = (y, z)$。它把这个集合映到半圆盘$\{ y^2 + z^2 < 1, z \ge 0 \}$，这是$\mathbb{H}^2$的开集，逆映射为$(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, y, z)$。逆映射可以延拓为开圆盘上的光滑映射，所以它在@sec:smf-boundary的意义下是光滑的。同样，$(x, y, z) \mapsto (y, z)$在$x < 0$上、$(x, y, z) \mapsto (x, z)$在$y > 0$上和$y < 0$上都是坐标图。再加上$z > 0$上的$\gamma_3^+$，它们覆盖了$H$。

过渡映射是光滑的。从$x > 0$上的图表到$\gamma_3^+$上的图表，在$z > 0$上是$(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, y)$。从$x > 0$上的图表到$y > 0$上的图表，在$y > 0$上是$(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, z)$。其余情况形式相同。这些图表将具有$z = 0$的点映射到$\partial \mathbb{H}^2$，将具有$z > 0$的点映射到开半平面。因此$\partial H$是赤道。
:::

::: solution exr:smf-two-subspaces
取$\mathbf{a} \notin A$。若$\mathbf{a} \notin B$，则$\mathbf{a} \notin A \cup B$。否则$\mathbf{a} \in B$。取$\mathbf{b} \notin B$。若$\mathbf{b} \notin A$，也证完了。否则$\mathbf{b} \in A$。现在看$\mathbf{a} + \mathbf{b}$。如果它在$A$中，那么$\mathbf{a} = (\mathbf{a} + \mathbf{b}) - \mathbf{b} \in A$。如果它在$B$中，那么$\mathbf{b} = (\mathbf{a} + \mathbf{b}) - \mathbf{a} \in B$。两者都矛盾，所以$\mathbf{a} + \mathbf{b} \notin A \cup B$。
:::

::: solution exr:smf-gr-dual
$\mathbb{R}^3$中过$0$的平面的正交补是过$0$的直线，而直线的正交补是平面。由于$(S^\perp)^\perp = S$，映射$D$是双射，其逆映射为$L \mapsto L^\perp$。

平面$z = ax + by$是与$(a, b, -1)$正交的点的集合。所以$D$把它映到$[a : b : -1]$，并且$\varphi_3[a : b : -1] = (-a, -b)$。坐标图的定义域是不包含$z$轴的平面，而$D$把它映到集合$U_3$，即第三坐标非零的直线。在两个坐标图中，$D$是$(a, b) \mapsto (-a, -b)$，这是线性映射，逆映射也是线性的。其他坐标图交换坐标后得到相同结果，所以$D$光滑，逆映射也光滑。
:::

::: solution exr:smf-chart-lemma-conditions
1. 设$M$是具有两个原点的直线，坐标图$\varphi_1, \varphi_2$是从两个副本到$\mathbb{R}$的映射。每个坐标图都是到$\mathbb{R}$的双射，且$\varphi_1(U_1 \cap U_2) = \mathbb{R} \setminus \{ 0 \}$是开集。过渡映射是$\mathbb{R} \setminus \{ 0 \}$上的恒等映射，两个坐标图覆盖整个空间。所以条件1至4成立。对于两个原点$0_1$和$0_2$，没有坐标图同时包含它们，包含它们的坐标图域只有$U_1$和$U_2$，而这两者相交。所以条件5不成立。由@prop:smf-two-origins，该拓扑不是豪斯多夫的。
2. 现在，第一个副本的点$t \ne 0$就是第二个副本的点$1/t$。条件1至4和以前一样成立，且过渡映射$t \mapsto 1/t$在$\mathbb{R} \setminus \{ 0 \}$上光滑。点$0_1$和$0_2$仍然不在同一个坐标图中，而$U_1, U_2$相交。所以这两个坐标图不满足条件5。再添加$\varphi_1$和$\varphi_2$在集合$U'_1 = \varphi_1^{-1}(-1, 1)$和$U'_2 = \varphi_2^{-1}(-1, 1)$上的限制。除$0_1$外，$U'_1$中的每一点都是第二个副本中的点$1/t$，且满足$\lvert 1/t \rvert > 1$。所以$U'_1$和$U'_2$不相交，它们把$0_1$和$0_2$分开。不等于$0_2$的两个点同属$U_1$，不等于$0_1$的两个点同属$U_2$。新坐标图的条件2和3成立，因为$\varphi_1(U_1 \cap U'_2) = \{ \lvert t \rvert > 1 \}$等等。由$\varphi_N^{-1}$把$S^1$映射，以及由$\varphi_S^{-1}$把第二个副本映射，得到的映射是到$S^1$的双射，因为$\varphi_S \circ \varphi_N^{-1}(t) = 1/t$。它把坐标图变为球极投影坐标图。
3. 把$M = \mathbb{R} \times \mathbb{R}$看作一个集合；对每个$a \in \mathbb{R}$，对应图表$U_a = \mathbb{R} \times \{ a \}$，$\varphi_a(t, a) = t$。这些图表是到$\mathbb{R}$的双射，不同图表的定义域互不相交，任一图表与自身的过渡映射都是恒等映射。因此条件1、2、3和5成立。没有可数多个$U_a$能覆盖$M$，所以条件4不成立。在引理所定义的拓扑下，$M$是不可数个两两不相交的开直线的并集。它不是第二可数的。
:::

::: solution exr:smf-gr-atlas
$X$中索引属于$J = \{ 1, 3 \}$的行构成$X_J = \begin{pmatrix} 1 & 0 \\ a & b \end{pmatrix}$，且$\det X_J = b$。因此定义域是集合$b \ne 0$。在该集合上有$X_J^{-1} = \begin{pmatrix} 1 & 0 \\ -a/b & 1/b \end{pmatrix}$。$X X_J^{-1}$的第$2$行和第$4$行是$(0, 1) X_J^{-1} = (-a/b, 1/b)$和$(c, d) X_J^{-1} = (c - ad/b, d/b)$。因此过渡映射为
$$ \begin{pmatrix} a & b \\ c & d \end{pmatrix} \mapsto \begin{pmatrix} -a/b & 1/b \\ c - ad/b & d/b \end{pmatrix} , \qquad b \ne 0 . $$
这是一个分母为$b$的有理映射，因此在其定义域上是光滑的，正如@prop:smf-grassmannian-dimension所述。
:::

::: solution exr:smf-gr-compact
集合$\mathcal{V}$在$\mathbb{R}^{nk}$中是闭集，因为它是连续映射$X \mapsto X^{\mathsf T} X$取值为$I$的点的集合。它是有界的，因为$X$的每一列都是单位向量。所以$\mathcal{V}$是紧集。由格拉姆–施密特过程，每个$k$维子空间都有正交归一基，且由该基的列向量构成的矩阵属于$\mathcal{V}$。因此$\pi$是满射。

设$I$为索引集。对应的坐标图满足：集合$\mathcal{V}_I = \{ X \in \mathcal{V} : \det X_I \ne 0 \}$在$\mathcal{V}$中是开集，且$\pi(X) \in U_I$当且仅当$X \in \mathcal{V}_I$。在$\mathcal{V}_I$上，坐标图值$\varphi_I(\pi(X))$是由$X X_I^{-1}$中不属于$I$的行构成的矩阵。其元素是$X$的元素的有理函数，因此该坐标图是连续的。由于$\varphi_I$是开集$U_I$上的同胚映射，映射$\pi$在每个$\mathcal{V}_I$上都是连续的，而这些集合覆盖了$\mathcal{V}$。所以$\pi$是连续的，且$\mathrm{Gr}(k, \mathbb{R}^n) = \pi(\mathcal{V})$是紧致的。
:::

::: solution exr:smf-log-chart
由@prop:smf-so3-ball可知，$F$在$B$上连续，且是一一映射。绕$\mathbf{n}$旋转角度$\theta < \pi$的旋转为$F(\theta\mathbf{n})$，因此$F(B) = V$。由@eq:smf-cayley可知，取$\theta = \lVert \mathbf{v} \rVert$和$\mathbf{n} = \mathbf{v}/\lVert \mathbf{v} \rVert$，
$$ h(\mathbf{v}) = c \circ F(\mathbf{v}) = -\tan(\lVert \mathbf{v} \rVert/2) \, \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert} , \qquad h(\mathbf{0}) = \mathbf{0} . $$
函数$r \mapsto \tan(r/2)$在$[0, \pi)$上从$0$递增到$\infty$。因此$h$是$B$到$\mathbb{R}^3$的双射，其反函数为$\mathbf{w} \mapsto -2\arctan(\lVert \mathbf{w} \rVert) \, \mathbf{w}/\lVert \mathbf{w} \rVert$。在$\mathbf{0}$之外，这两个映射都是光滑的。在$\mathbf{0}$处，写成$h(\mathbf{v}) = -g(\lVert \mathbf{v} \rVert^2) \, \mathbf{v}$，其中$g(r^2) = \tan(r/2)/r$。函数$\tan(r/2)/r$的幂级数只含$r$的偶次幂，所以$g$在$0$附近是光滑的，而$h$也是光滑的。同理，反函数在$\mathbf{0}$处也是光滑的，因为$\arctan(r)/r$也只含偶次幂。

所以$h$是$B$到$\mathbb{R}^3$的微分同胚。由@prop:smf-cayley可知，$c$是$V$到$\mathbb{R}^3$的同胚，因此$F = c^{-1} \circ h$是$B$到$V$的同胚。$(V, F^{-1})$与凯莱坐标图$(V, c)$之间的过渡映射$h$和$h^{-1}$都是光滑的。对于另一个凯莱坐标图$c_B$，过渡映射是$(c_B \circ c^{-1}) \circ h$，由@thm:smf-so3可知它是光滑的，其逆映射也是光滑的。因此$(V, F^{-1})$与@thm:smf-so3相容，并属于最大坐标图册。
:::

::: solution exr:smf-product-boundary
设$(U, \varphi)$是$M$的一个坐标图，
$$ \Phi_0(p, t) = (\varphi(p), t) \text{ on } U \times [0, 1) , \qquad \Phi_1(p, t) = (\varphi(p), 1 - t) \text{ on } U \times (0, 1] . $$
这两个映射都把各自的定义域同胚地映到 $\mathbb{R}^n \times [0, \infty) = \mathbb{H}^{n+1}$ 的开集上。两个定义域覆盖 $M \times [0, 1]$，这个乘积空间是豪斯多夫空间，并且满足第二可数性。坐标变换是 $(\mathbf{x}, t) \mapsto (\psi \circ \varphi^{-1}(\mathbf{x}), t)$ 或 $(\psi \circ \varphi^{-1}(\mathbf{x}), 1 - t)$，都光滑，而且都能光滑地延拓到 $\mathbb{R}^{n+1}$ 中的一个开集上。因此这些坐标卡组成一个光滑图册。它们将满足 $t = 0$ 或 $t = 1$ 的点映到 $\partial \mathbb{H}^{n+1}$，把其他点映到开半空间。所以 $\partial(M \times [0, 1]) = M \times \{ 0, 1 \}$。

对于正方形，第一个因子$[0, 1]$也有边界。角点$(0, 0)$处的乘积坐标图把一个邻域映到四分之一平面的一部分$\{ x \ge 0, y \ge 0 \}$，它不是$\mathbb{H}^2$的开集。因此乘积坐标图不是@def:smf-manifold-with-boundary意义下的坐标图。存在把角点的一个邻域同胚映到$\mathbb{H}^2$的开集上的映射，但由@sec:smf-boundary的陷阱可知，这些映射在乘积坐标下没有一个既是光滑的又有光滑的逆。
:::

::: solution exr:smf-riemann
在第一部分第1节中，黎曼区分了离散流形和连续流形，并把连续流形的特例称为它的点。在第2节中，他逐步构造扩展流形。一个点若以确定的方式在连续流形中运动，就形成一个一重扩展流形。一个一重扩展流形若以确定的方式过渡到另一个一重扩展流形，就形成一个二重扩展流形。一般地，一个$n$重扩展流形就是以这种方式从一个$(n - 1)$重扩展流形得到的。

在第3节中，他采取了相反的方式。一个位置的连续函数，其等值面是比流形低一维的流形，会将流形切割成这些等值面。重复这一步骤，将位置的确定化为$n$个数量的确定，即$n$坐标。

缺乏拓扑结构，没有豪斯多夫性质和第二可数性，也没有将坐标图视为开集上的同胚，更没有对坐标变换（如光滑性）的任何条件。兰兰每次只使用一个坐标系，系统之间的转换并非第一部分的研究内容。

第 3 节末尾，他提到这样一类流形：确定一个位置不需要有限次数量确定，而需要无限多次确定，或需要连续多次确定。他的例子是：函数在给定区域上的所有可能取值，以及空间图形的所有可能形状。德文原文为："Solche Mannigfaltigkeiten bilden z. B. die möglichen Bestimmungen einer Function für ein gegebenes Gebiet, die möglichen Gestalten einer räumlichen Figur u. s. w."
:::

::: solution exr:smf-whitney
Whitney 的映射 $\phi_i \colon Q \to M$ 是一一的，像为 $U_i$。它们的逆映射 $\phi_i^{-1} \colon U_i \to Q$ 是到开球 $Q$ 上的坐标卡，如条件 1 所述。假设 $(\alpha)$ 说 $U_i$ 以有限或可数个映射覆盖 $M$，这就是条件 4。假设 $(\beta)$ 说每个 $Q_{ij} = \phi_i^{-1}(U_j)$ 是开集，这就是条件 2。假设 $(\delta)$ 说 $h_{ij} = \phi_j^{-1}\phi_i$ 是 $C^r$ 类且其雅可比永不为 $0$，这就是条件 3，其中用 $C^r$ 代替了光滑。对于光滑的 $h_{ij}$ 及其光滑的逆 $h_{ji}$，雅可比条件由链式法则推出。

假设$(\gamma)$排除了这样的情形：$Q_{ij}$中的序列$x_k$满足$x_k \to x \in Q - Q_{ij}$和$h_{ij}(x_k) \to x' \in Q - Q_{ji}$。否则，点$\phi_i(x)$和$\phi_j(x')$就是同一序列$\phi_i(x_k)$的两个不同极限点。因此，$(\gamma)$使$M$成为豪斯多夫空间，正如条件5的作用一样。在有两个原点的直线上，当$x_k = 1/k$时，序列$h_{12}(x_k) = 1/k$趋于$0 \notin Q_{21}$，而$(\gamma)$排除了这种情形。随后，怀特尼像引理定义拓扑那样，从这些映射出发定义了$M$中的极限点。

在引言中，“第一个基本定理”是说：第一个定义（用邻域和可微坐标变换给出）并不比第二个定义（用欧几里得空间的子集给出）更一般。每个可微流形都能嵌入欧几里得空间，而且事实上可使它在某个$E_n$上成为解析流形。第四章证明了嵌入部分。他在一条脚注中提到“$n$空间中过一点的$k$维平面的流形”，即@def:smf-grassmannian的格拉斯曼流形。
:::

::: solution exr:smf-compute
1. 由@eq:smf-stereo-inverse，$\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$，其中$s = \lVert \mathbf{u} \rVert^2$。其第三个坐标为正，当且仅当$s > 1$，而此时$\gamma_3^+ \circ \varphi_N^{-1}(\mathbf{u}) = 2\mathbf{u}/(s + 1)$。雅可比矩阵为$\frac{2}{s + 1} \big( I - \frac{2\mathbf{u}\mathbf{u}^{\mathsf T}}{s + 1} \big)$。当维度为$2$时，其行列式为$\frac{4}{(s + 1)^2} \big( 1 - \frac{2s}{s + 1} \big) = \frac{4(1 - s)}{(1 + s)^3}$。
2. 测试`TestNorthToUpperGraph`在$[-3, 3]^2$中的$1000$个随机点上比较闭式与`Transition`和`Jacobian`，并检查：当且仅当$s > 1$时，`Transition`才报告重叠。在$\mathbf{u} = (2, 0)$处，行列式为$4(1 - 4)/125 = -12/125 = -0.096$。
3. `TestGraphAtlas`对$56$个有序的不同坐标图对运行`Check`。除$\gamma_i^+$和$\gamma_i^-$（$i = 1, 2, 3$）这$6$对相反图的坐标图对外，所有对都重叠；这两类图表的定义域是相反的开半球。因此有$50$对重叠，且每一对都通过。
:::

::: solution exr:smf-lean
Mathlib 有实例`EuclideanSpace.instIsManifoldSphere`，它利用球极投影坐标图，使欧几里得空间中的每个球面都成为光滑流形。因此`inferInstance`能找到它。第二个证明是引理`mem_chart_source`，该引理在每个带坐标图的空间中成立：

```lean
open Manifold in
example : IsManifold (𝓡 2) ⊤ (Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) := by
  exact inferInstance

example (p : Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) :
    p ∈ (chartAt (EuclideanSpace ℝ (Fin 2)) p).source := by
  exact mem_chart_source _ p
```
:::
