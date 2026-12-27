---
title: 答案与解法
---

## 自我检测

::: answer chk:tgt-smooth-maps
1. 这里$\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$，所以$h \circ \varphi_S^{-1}(\mathbf{u}) = (1 - s)/(1 + s)$。它的梯度是$-4\mathbf{u}/(1 + s)^2$，只在$\mathbf{u} = \mathbf{0}$（北极）处为零。坐标图$\varphi_N$把南极作为第二个这样的点。
2. 是的。它在坐标图中的表示是$s \mapsto \psi\big( 2\psi^{-1}(s) \big) = (2s^{1/3})^3 = 8s$，是光滑的。
3. 由@def:smf-real-projective-space可知，$\mathbb{R}P^2$的拓扑是轨道空间$S^2/\{ \pm 1 \}$的拓扑。映射$S^2 \to \mathbb{R}P^2$是轨道映射，根据商拓扑的定义，它是连续的。
:::

::: answer chk:tgt-velocities
1. $x^2 + y^2$在$(0, 1)$处的梯度是$(0, 2)$，所以切空间是它的核，即由向量$(a, 0)$组成的直线。曲线$t \mapsto (\sin 3t, \cos 3t)$在$t = 0$处的速度是$(3, 0)$。
2. $xy$的梯度是$(y, x, 0)$，在$\mathbf{p}$处为$\mathbf{0}$，因此$D_{\mathbf{v}} f(\mathbf{p}) = 0$。$xyz$的梯度是$(yz, xz, xy)$，也在$\mathbf{p}$处为$\mathbf{0}$，所以答案再次是$0$。
3. 这条曲线是$\cos t \, \mathbf{p} + \sin t \, \mathbf{v}$，所以它的二阶导数是$-\cos t \, \mathbf{p} - \sin t \, \mathbf{v}$。在$t = 0$处它是$-\mathbf{p}$，指向球心。
:::

::: answer chk:tgt-derivations
1. 只有第一个。第二个把常数$1$映到$1$，违背了@prop:tgt-constants。对于第三个，取$f = x$和$g = y$：这时$\partial_1 \partial_2 (xy)(\mathbf{0}) = 1$，而$f(\mathbf{0}) v(g) + g(\mathbf{0}) v(f) = 0$。
2. 由@thm:tgt-basis，$v = 2 \, \partial/\partial x|_{\mathbf{0}} - \partial/\partial y|_{\mathbf{0}}$。函数$e^x \cos y$在$\mathbf{0}$处的偏导数分别为$1$和$0$。所以$v(e^x \cos y) = 2$。
3. 令$h = x - 1$和$k = y - 1$。证明中的公式给出$g_1 = \int_0^1 2(1 + th)(1 + tk) \, dt = 2 + h + k + 2hk/3$和$g_2 = \int_0^1 (1 + th)^2 \, dt = 1 + h + h^2/3$。利用因式分解$x^2 y - 1 = (x - 1)(x + 1)y + (y - 1)$得到第二种答案，$g_1 = (x + 1)y$和$g_2 = 1$。这两对都满足$g_1(\mathbf{a}) = 2$和$g_2(\mathbf{a}) = 1$。
:::

::: answer chk:tgt-differential
1. $F$的雅可比矩阵是$\begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$，它在$(1, 1)$处为$\begin{pmatrix} 2 & -2 \\ 2 & 2 \end{pmatrix}$。它的第一列给出$F(1, 1) = (0, 2)$处的$dF_{(1, 1)}(\partial/\partial x) = 2 \, \partial/\partial x + 2 \, \partial/\partial y$。
2. 由@eq:tgt-change-basis，取$r = \sqrt{x^2 + y^2}$，$\theta$为角，得到$\partial r/\partial x = \cos\theta$和$\partial\theta/\partial x = -\sin\theta/r$。所以$\partial/\partial x = \cos\theta \, \partial/\partial r - (\sin\theta/r) \, \partial/\partial\theta$。
3. 这条曲线是$\gamma(t) = (2t, 0, t^2 - 1)/(t^2 + 1)$，其中$\gamma(0) = (0, 0, -1)$是南极。它在$0$处的导数是$(2, 0, 0)$。
:::

::: answer chk:tgt-tangent-bundle
1. 设$\tau(x, y) = (r, \theta)$为从直角坐标图到极坐标图的转移映射。在$(x, y) = (2, 0)$处，$D\tau = \begin{pmatrix} x/r & y/r \\ -y/r^2 & x/r^2 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1/2 \end{pmatrix}$。所以@eq:tgt-bundle-transition把$(2, 0, v^1, v^2)$映到$(2, 0, v^1, v^2/2)$。
2. 是的。在$M$的某个坐标图和$TM$的自然坐标图中，零截面在坐标图中的表示是$\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$，它是光滑的。
3. $TM$的维数是$2n$，所以$T(TM)$的维数是$4n$。
:::

::: answer chk:tgt-inverse
1. 雅可比行列式是$e^{2x} > 0$，所以由@thm:tgt-inverse-function，$F$在$\mathbb{R}^2$的每一点处都是局部微分同胚。它不是一一映射，因为$F(x, y + 2\pi) = F(x, y)$。因此，它不是到其像$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$上的微分同胚。
2. 在源空间的一个坐标图和目标空间的一个合适的坐标图中，该映射是$\theta \mapsto 2\theta$，其导数是$2 \ne 0$。所以它是局部微分同胚。每个点$e^{i\alpha}$都有两个原像$e^{i\alpha/2}$和$-e^{i\alpha/2}$。
3. 一个同胚不一定在任何点有导数，因此链式法则对其不适用。关于同胚的命题是布劳威尔[@brouwer1911b]的维数不变性，其证明需要代数拓扑。
:::

::: answer chk:tgt-cotangent
1. $df = 2xy \, dx + x^2 \, dy$，所以$df_{(1, 2)} = 4 \, dx + dy$。在$\mathbf{v} = (1, -1)$上它给出$4 - 1 = 3$。
2. 由$x = r\cos\theta$和@eq:tgt-covector-change得$dx = \cos\theta \, dr - r\sin\theta \, d\theta$。
3. $SO(3)$具有维度$3$，所以$T^*_pSO(3)$具有维度$3$。$T^*S^2$具有维度$4$，因此其每一个余切空间具有维度$4$。
:::

::: answer chk:tgt-link-g3
1. 点$(1, 0, 0)$有$u = v = 0$。偏导数是$\mathbf{x}_u = (-\sin u\cos v, \cos u\cos v, 0) = (0, 1, 0)$和$\mathbf{x}_v = (-\cos u\sin v, -\sin u\sin v, \cos v) = (0, 0, 1)$。它们分别是$d\iota(\partial/\partial u)$和$d\iota(\partial/\partial v)$。
2. 旋转是线性映射$(x, y, z) \mapsto (-y, x, z)$，因此它在$\mathbf{p}$处的微分就是平面上的同一线性映射$\mathbf{p}^\perp$，即$yz$平面。该映射将这个平面映射到$xz$平面，即点$(0, 1, 0)$处的切平面，具有$\mathbf{e}_2 \mapsto -\mathbf{e}_1$和$\mathbf{e}_3 \mapsto \mathbf{e}_3$。
:::

## 练习题

::: solution exr:tgt-height-south
在图表$\varphi_S$中，$\hat{h}(\mathbf{u}) = (1 - s)/(1 + s)$与$s = \lVert \mathbf{u} \rVert^2$。所以
$$ \frac{\partial \hat{h}}{\partial u^i} = \frac{-2u^i (1 + s) - 2u^i (1 - s)}{(1 + s)^2} = -\frac{4u^i}{(1 + s)^2} . $$
由@eq:tgt-differential-coordinates可知，$dh_p$的矩阵是行$-4(u^1, u^2)/(1 + s)^2$。它仅在$\mathbf{u} = \mathbf{0}$，即北极处消失。在$u^1$轴上，$\lvert dh_p(\partial/\partial u^1|_p) \rvert = 4\lvert u \rvert/(1 + u^2)^2$。$u/(1 + u^2)^2$的导数为$(1 - 3u^2)/(1 + u^2)^3$，因此最大值出现在$u = \pm 1/\sqrt{3}$。该值为$3\sqrt{3}/4$，出现在纬度$\pi/6$的$(\pm\sqrt{3}/2, 0, 1/2)$点。
:::

::: solution exr:tgt-spherical
坐标向量是雅可比矩阵$(\rho, \theta, \phi) \mapsto (x, y, z)$的列，由@eq:tgt-change-basis得：
$$ \frac{\partial}{\partial\rho} = \cos\phi\cos\theta \, \frac{\partial}{\partial x} + \cos\phi\sin\theta \, \frac{\partial}{\partial y} + \sin\phi \, \frac{\partial}{\partial z} , \qquad \frac{\partial}{\partial\theta} = -\rho\cos\phi\sin\theta \, \frac{\partial}{\partial x} + \rho\cos\phi\cos\theta \, \frac{\partial}{\partial y} , $$
$$ \frac{\partial}{\partial\phi} = -\rho\sin\phi\cos\theta \, \frac{\partial}{\partial x} - \rho\sin\phi\sin\theta \, \frac{\partial}{\partial y} + \rho\cos\phi \, \frac{\partial}{\partial z} . $$
以$\mathbb{R}^3$中的各分量作为向量，点积为$-\rho\cos^2\phi \sin\theta\cos\theta + \rho\cos^2\phi\sin\theta\cos\theta = 0$，然后是$-\rho\sin\phi\cos\phi(\cos^2\theta + \sin^2\theta) + \rho\sin\phi\cos\phi = 0$，再是$\rho^2\cos\phi\sin\phi(\sin\theta\cos\theta - \sin\theta\cos\theta) = 0$。长度的平方分别为$1$、$\rho^2\cos^2\phi$和$\rho^2$。
:::

::: solution exr:tgt-powers
对于$k = 1$，公式写成$v(f) = v(f)$。如果它对$k - 1$成立，则@eq:tgt-leibniz给出
$$ v(f^k) = v(f \cdot f^{k-1}) = f(p) \, (k - 1) f(p)^{k-2} v(f) + f(p)^{k-1} v(f) = k f(p)^{k-1} v(f) . $$
若$f(p) \ne 0$，则$f \ne 0$在开集$U \ni p$上成立，且$1/f$在$U$上光滑。由@prop:tgt-local和@prop:tgt-open-subset，$v$作用于$U$上的光滑函数。由$f \cdot (1/f) = 1$在$U$及@prop:tgt-constants上，得$0 = f(p) \, v(1/f) + v(f)/f(p)$。因此$v(1/f) = -v(f)/f(p)^2$。
:::

::: solution exr:tgt-equator
在赤道上 $z = 0$，因此 $\varphi_N(\gamma(t)) = (\cos t, \sin t)/(1 - 0) = (\cos t, \sin t)$。其导数为
$$ \gamma'(t) = -\sin t \, \frac{\partial}{\partial u^1}\Big|_{\gamma(t)} + \cos t \, \frac{\partial}{\partial u^2}\Big|_{\gamma(t)} . $$
逆图册是$\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$。在满足$s = 1$的点处，它的偏导数给出矩阵，各行分别是$(1 - (u^1)^2, \, -u^1 u^2)$、$(-u^1 u^2, \, 1 - (u^2)^2)$和$(u^1, u^2)$。所以$d\iota(\mathbf{w}) = \big( \mathbf{w} - (\mathbf{u} \cdot \mathbf{w})\mathbf{u}, \, \mathbf{u} \cdot \mathbf{w} \big)$。取$\mathbf{u} = (\cos t, \sin t)$和$\mathbf{w} = (-\sin t, \cos t)$时，$\mathbf{u} \cdot \mathbf{w} = 0$，且$d\iota\big( \gamma'(t) \big) = (-\sin t, \cos t, 0)$。这是$\iota \circ \gamma$的导数，正如@prop:tgt-level-set所说。
:::

::: solution exr:tgt-antipodal
映射$a$把$\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$送到$(-2\mathbf{u}, 1 - s)/(s + 1)$。这个点满足$1 + z = 2/(1 + s)$，且$\varphi_S(x, y, z) = (x, y)/(1 + z)$。所以$\varphi_S \circ a \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$。在这些图册中，$da_p$的矩阵是$-I$，行列式为$1$。映射$a$是$\mathbb{R}^3$的线性映射$-I$的限制。所以$da_{\mathbf{p}}$是$\mathbf{v} \mapsto -\mathbf{v}$，从$\mathbf{p}^\perp$映满到$(-\mathbf{p})^\perp = \mathbf{p}^\perp$。第9章表明$a$反转了$S^2$的定向；这里的行列式$1$来自这两个图册，它们具有相反的定向。
:::

::: solution exr:tgt-odd-powers
设$F = \psi_l^{-1} \circ \psi_k \colon \mathbb{R}_k \to \mathbb{R}_l$，映射$t \mapsto (t^k)^{1/l}$具有实奇次根。它在图表$\psi_k$和$\psi_l$中的局部表示为$\psi_l \circ F \circ \psi_k^{-1} = \mathrm{id}$，而$F^{-1}$的局部表示也为恒等映射。因此$F$是微同胚。恒等映射$\mathbb{R}_k \to \mathbb{R}_l$的局部表示为$s \mapsto (s^{1/k})^l = s^{l/k}$。若$k$整除$l$，则这是幂函数$s^m$，其指数为$m = l/k$，该函数光滑。若$l$整除$k$和$l < k$，则它是$s^{1/m}$，其指数为奇整数$m = k/l > 1$，在$0$处不可导。因此在第二种情形下，恒等映射仅当$k = l$时才光滑。
:::

::: solution exr:tgt-rp1
在$(-\pi/2, \pi/2)$上，角度图是$\theta \mapsto (\cos\theta, \sin\theta)$的逆映射，将其映射到具有$x > 0$的点上。则$\pi(\cos\theta, \sin\theta) = [\cos\theta : \sin\theta]$具有仿射坐标$\sin\theta/\cos\theta = \tan\theta$。其导数为$\sec^2\theta \ge 1$，因此$\pi$在每个具有$x > 0$的点处是局部微分同胚。在$(\pi/2, 3\pi/2)$上，代表元再次是$\tan$，对应具有$x < 0$的点。在$(0, \pm 1)$处，使用$(0, \pi)$或$(\pi, 2\pi)$上的角度图以及图$[x : y] \mapsto x/y$。代表元为$\cot$，其导数为$-\csc^2\theta \ne 0$。由@exr:smf-rp1可知，第一章中的映射$Q$将$[\cos\theta : \sin\theta]$映射到$(\cos 2\theta, \sin 2\theta)$。因此，$Q \circ \pi$是$S^1$中以复数表示的映射$z \mapsto z^2$。
:::

::: solution exr:tgt-circle-bundle
1. 对于$\mathbf{p} = (\cos\theta, \sin\theta)$，向量$\mathbf{v}$与$\mathbf{p}$正交当且仅当$\mathbf{v} = t(-\sin\theta, \cos\theta)$，此时$t = -p^2 v^1 + p^1 v^2$成立。因此$\chi$是映射到$\theta(W) \times \mathbb{R}$的双射，其逆为$(\theta, t) \mapsto \big( (\cos\theta, \sin\theta), \, t(-\sin\theta, \cos\theta) \big)$。该逆映射在$\mathbb{R}^4$中是光滑的。角度函数在$W$的开锥面上$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$上是光滑的，因此$\chi$是定义在$\mathbb{R}^4$某个开集上的光滑映射的限制。于是每个$\chi$都是同胚，这些坐标图覆盖了$E$，且$E$作为$\mathbb{R}^4$的子集是豪斯多夫且可数可分的。由@lem:smf-ambient-charts可知，这些坐标图中的任意两个都是光滑相容的。
2. 在角度图的自然坐标系中，点$TS^1$对应$(\theta, a)$，是向量$a \, \partial/\partial\theta$。它在第一个映射下的像为$\big( \mathbf{p}, a(-\sin\theta, \cos\theta) \big)$，其图表$\chi$给出$(\theta, a)$。因此局部代表是恒等映射，该映射是微分同胚。第二个映射在角度图中的代表为$(\theta, t) \mapsto (\theta, t)$和$\chi$，因此它也是微分同胚。
:::

::: solution exr:tgt-column-e1
对于较小的 $\mathbf{w}$、$c^{-1}(\mathbf{w}) = I - 2\hat{\mathbf{w}} + O(\lVert \mathbf{w} \rVert^2)$，如同 @ex:tgt-column-differential。由于 $\hat{\mathbf{w}}\mathbf{e}_1 = \mathbf{w} \times \mathbf{e}_1 = (0, w^3, -w^2)$，当地代表是
$$ \mathbf{w} \mapsto (y, z) = (-2w^3, \, 2w^2) + O(\lVert \mathbf{w} \rVert^2) . $$
所以矩阵$dG_I$是$\begin{pmatrix} 0 & 0 & -2 \\ 0 & 2 & 0 \end{pmatrix}$。它的秩为$2$，其核由$\partial/\partial w^1|_I$张成。这些是关于$x$轴旋转在$I$处的速度，这些旋转固定了$\mathbf{e}_1$。
:::

::: solution exr:tgt-integral
由微积分基本定理，$L(f) = f(1) - f(0)$，所以$L$是线性的。设$L$是$p$处的一个导子。取$f = g = x$，@eq:tgt-leibniz给出$L(x^2) = 1 = 2p \cdot L(x) = 2p$，所以$p = 1/2$。取$f = x$和$g = x^2$，它给出$L(x^3) = 1 = p \cdot L(x^2) + p^2 L(x) = 1/2 + 1/4$，矛盾。

现在设$v$在$p$和$q$处是导数，且满足$p \ne q$。对每一个$f$，带有$g = f$的莱布尼茨法则给出$2f(p) v(f) = v(f^2) = 2f(q) v(f)$。因此当$f(p) \ne f(q)$时，有$v(f) = 0$。特别地，$v(x) = 0$成立。若$f(p) = f(q)$，则$f + x$在$p$和$q$处取不同的值，所以$v(f) = v(f + x) - v(x) = 0$。
:::

::: solution exr:tgt-dtheta
在$\mathbf{p} = (\cos\theta, \sin\theta)$处，$\omega_{\mathbf{p}}(\mathbf{v}) = -p^2 v^1 + p^1 v^2$是$\mathbb{R}^2$上的线性形式。映射$\omega_{\mathbf{p}} \circ d\iota_p$是$T_pS^1$上的线性形式，即该命题的余向量。由@ex:tgt-circle-bundle，得$d\iota(\partial_\theta|_p) = (-\sin\theta, \cos\theta)$，因此$\omega_p(\partial_\theta|_p) = \sin^2\theta + \cos^2\theta = 1$成立。对于角度图$\theta$，$d\theta_p(\partial_\theta|_p) = 1$也成立，且$T^*_pS^1$的维数为$1$。因此，对每个角度图在$p$处，都有$\omega_p = d\theta_p$。在角度图的自然坐标系中，映射$S^1 \times \mathbb{R} \to T^*S^1$、$(p, t) \mapsto (p, t\omega_p)$的代表元为$(\theta, t) \mapsto (\theta, t)$。因此，它是一个微分同胚。余向量场$\omega$在整个$S^1$上定义，但没有函数$\theta$是如此定义的，第10章对此作了精确说明。
:::

::: solution exr:tgt-hadamard-star
1. 对于线段$\mathbf{x} \in U$，线段$\mathbf{a} + t(\mathbf{x} - \mathbf{a})$、$0 \le t \le 1$位于$U$内。设
$$ g_i(\mathbf{x}) = \int_0^1 \frac{\partial f}{\partial x^i}\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt . $$
被积函数在$(t, \mathbf{x})$处光滑，因此$g_i$由@lem:tech-differentiate-under及$g_i(\mathbf{a}) = \partial f/\partial x^i(\mathbf{a})$可知是光滑的。由微积分基本定理和链式法则，得$f(\mathbf{x}) - f(\mathbf{a}) = \int_0^1 \frac{d}{dt} f\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt = \sum_i (x^i - a^i) g_i(\mathbf{x})$。
2. 对于$n = 1$和$x \ne a$，$g(x) = (f(x) - f(a))/(x - a)$被强制得出，且$g(a)$由连续性得出。对于$f(x, y) = xy$，$(g_1, g_2) = (y, 0)$和$(g_1, g_2) = (0, x)$均成立。第一部分的积分给出第三组解，即$(y/2, x/2)$。
3. 若$x\lvert x \rvert = x g(x)$，则$g(x) = \lvert x \rvert$对$x \ne 0$成立，且连续性给出$g(0) = 0$。因此$g = \lvert x \rvert$在$0$处不可导。函数$f$是$C^1$但不是$C^2$，所以该引理不适用。
:::

::: solution exr:tgt-curve-classes
1. 设$\psi$为$p$处的第二个坐标图，且$\tau = \psi \circ \varphi^{-1}$在$\varphi(p)$附近。由$\mathbb{R}^n$中的链式法则，得$(\psi \circ \gamma)'(0) = D\tau\big( \varphi(p) \big) (\varphi \circ \gamma)'(0)$，以及$\sigma$的相同结论。因此，在$\varphi$中导数相等，则在$\psi$中导数也相等。
2. 由@prop:tgt-velocity-derivation可知，$\gamma'(0)$在基$\partial/\partial x^i|_p$下的分量是$(\varphi \circ \gamma)'(0)$的元素。因此，等价曲线具有相同的切向量，且该映射是良定义的。由于同样的原因，该映射是一一对应的。对于$v = \sum_i v^i \, \partial/\partial x^i|_p$，当$\lvert t \rvert$较小时，曲线$\gamma(t) = \varphi^{-1}\big( \varphi(p) + t\mathbf{v} \big)$的切向量为$v$。因此，该映射是满射的。
3. 在图表$\varphi$中，当$\lvert t \rvert$较小时，总和是曲线$t \mapsto \varphi^{-1}\big( \varphi(\gamma(t)) + \varphi(\sigma(t)) - \varphi(p) \big)$的类。该图中的导数是两个导数之和。
:::

::: solution exr:tgt-product
设$(U, \varphi)$和$(V, \psi)$分别为$p$和$q$处的坐标图。则$\varphi \times \psi$是$(p, q)$处的坐标图，其坐标为$(x^1, \dots, x^m, y^1, \dots, y^n)$。在这些坐标图中，$\pi_1$和$\pi_2$的坐标表示分别为$(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{x}$和$(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{y}$。它们的雅可比矩阵分别为$(I_m \ 0)$和$(0 \ I_n)$。因此，该映射在坐标向量基下的表示为单位矩阵$I_{m+n}$，且为同构。

对于环面，$T_{(p, q)}(S^1 \times S^1) \cong T_pS^1 \oplus T_qS^1$，以两个角度的基$\partial_\theta|_p$、$\partial_\phi|_q$。相同的图表计算表明，$T(M \times N) \to TM \times TN$、$v \mapsto (d\pi_1(v), d\pi_2(v))$在自然图表中具有代表$(\mathbf{x}, \mathbf{y}, \mathbf{v}, \mathbf{w}) \mapsto (\mathbf{x}, \mathbf{v}, \mathbf{y}, \mathbf{w})$。因此它是一个微分同胚。具有@ex:tgt-circle-bundle、$T(S^1 \times S^1) \cong (S^1 \times \mathbb{R}) \times (S^1 \times \mathbb{R}) \cong S^1 \times S^1 \times \mathbb{R}^2$。
:::

::: solution exr:tgt-boundary-diffeo
设 $p \in \operatorname{Int} M$，其坐标图 $\varphi$将 $p$的一个邻域映射到 $\{ x^m > 0 \}$。假设 $F(p) \in \partial N$，其坐标图 $\psi$满足 $\psi(F(p)) \in \partial\mathbb{H}^n$。设 $\tau = \psi \circ F \circ \varphi^{-1}$在 $\varphi(p)$附近，且 $\sigma = \varphi \circ F^{-1} \circ \psi^{-1}$在 $\psi(F(p))$附近。两者均为光滑函数，且 $\sigma$可延拓为定义在 $\mathbb{R}^n$一个开集上的光滑映射 $\tilde{\sigma}$。由 $\tilde{\sigma} \circ \tau = \mathrm{id}$与 $\tau \circ \sigma = \mathrm{id}$，链式法则给出 $D\tilde{\sigma} \, D\tau = I_m$和 $D\tau \, D\tilde{\sigma} = I_n$在两个点处的表达式。因此 $m = n$和 $D\tau(\varphi(p))$可逆。部分2中@thm:tgt-invariance的证明现在完全相同。映射 $\tau$将 $\varphi(p)$的一个邻域映射到 $\mathbb{R}^n$的一个开集，该开集包含 $\partial\mathbb{H}^n$中的某一点，但其值落在 $\mathbb{H}^n$中。

所以 $F(\operatorname{Int} M) \subseteq \operatorname{Int} N$，同样的论证适用于 $F^{-1}$可得 $F^{-1}(\operatorname{Int} N) \subseteq \operatorname{Int} M$。因此 $F(\operatorname{Int} M) = \operatorname{Int} N$。由 @thm:tgt-invariance知，$\partial M$与$\partial N$互为补集，故得 $F(\partial M) = \partial N$。由 @ex:smf-closed-ball可知，$\bar B^n$的边界是 $S^{n-1}$，因此$\bar B^n$上的每一个微分同胚都将$S^{n-1}$映射到自身。
:::

::: solution exr:tgt-sphere-bundle
1. 由@prop:tgt-level-set可知，$d\iota_p$是一一对应的，其像为$\mathbf{p}^\perp$。因此，$\Phi$将纤维$T_pS^2$一一对应地映射到$(\mathbf{p}, \mathbf{v}) \in E$的集合上，且$\Phi$是双射。
2. $\varphi_N$的自然坐标图移至$E$，其逆为$(\mathbf{u}, \mathbf{w}) \mapsto \big( \varphi_N^{-1}(\mathbf{u}), \, D\varphi_N^{-1}(\mathbf{u}) \mathbf{w} \big)$，光滑地映射到$\mathbb{R}^6$。坐标图$\varphi_N$是$\Phi_N(x, y, z) = (x, y)/(1 - z)$的限制，光滑于$z < 1$。由$\Phi_N \circ \varphi_N^{-1} = \mathrm{id}$得$\mathbf{w} = D\Phi_N(\mathbf{p}) \mathbf{v}$。因此，移动后的坐标图是$(\mathbf{p}, \mathbf{v}) \mapsto \big( \Phi_N(\mathbf{p}), D\Phi_N(\mathbf{p})\mathbf{v} \big)$的限制，光滑于$\{ z < 1 \} \times \mathbb{R}^3$。坐标图$\varphi_S$与$z$相同，只是将$-z$代入。
3. 变换映射为$\tau(\mathbf{u}) = \mathbf{u}/s$，以$s = \lVert \mathbf{u} \rVert^2$表示，依据@eq:smf-inversion。其偏导数为$\partial(u^i/s)/\partial u^j = \delta_{ij}/s - 2u^i u^j/s^2$。因此@eq:tgt-bundle-transition可写为
$$ (\mathbf{u}, \mathbf{v}) \mapsto \Big( \frac{\mathbf{u}}{s}, \ \frac{1}{s}\Big( \mathbf{v} - \frac{2(\mathbf{u} \cdot \mathbf{v})}{s} \mathbf{u} \Big) \Big) , \qquad \mathbf{u} \ne \mathbf{0} . $$
向量部分是$\mathbf{v}$关于垂直于$\mathbf{u}$的直线的反射，再乘以$1/s$。
:::

::: solution exr:tgt-milnor
兰兰考虑了$3$-球面丛在$S^4$上的结构，其群为$SO(4)$，这些结构由一对整数$(h, j)$分类。对于$h + j = 1$，总空间$M_k$带有$k = h - j$，存在一个光滑函数，恰好有两个临界点，且这两个临界点是非退化的。根据雷布（Reeb）定理，$M_k$与$S^7$同胚。每一条闭合的光滑$7$-流形$M$都边界为一个光滑$8$-流形$W$。该不变量是$\lambda(M) \equiv 2p_1^2[W] - \sigma(W) \pmod 7$，其中$p_1$是第一庞特里亚金类，$\sigma$是签名。希策布鲁克（Hirzebruch）的签名定理表明$\lambda$与$W$无关，且$\lambda(S^7) = 0$。对于$M_k$，得到$\lambda(M_k) \equiv k^2 - 1 \pmod 7$。因此，例如$M_3$与$S^7$同胚，但不微分同胚。
:::

::: solution exr:tgt-kervaire
Kervaire 构造了一个闭的$10$维流形。他把$S^5$的切丛的圆盘丛的两份副本沿管道连接，得到一个光滑流形，其边界是同伦$9$维球面。然后他用该边界上的锥把这个边界封住。得到的结果有组合三角剖分，但没有光滑结构，甚至不同伦等价于任何光滑流形。这个不变量是$\Phi(M) \in \mathbb{Z}/2$，对每个闭的$4$连通的$10$维流形，由一个定义在$H^5(M; \mathbb{Z}/2)$上的二次型来定义。他的流形满足$\Phi = 1$。需要光滑性的一步是证明：对每个光滑的这种流形，$\Phi(M) = 0$。这一证明用到了$M$的切丛及其示性类，而拓扑流形未必有这种意义下的切丛。
:::

::: solution exr:tgt-compute
1. 利用$c = 2/(s - 1)$和$\partial s/\partial u^j = 2u^j$，
$$ \frac{\partial}{\partial u^j} \frac{2u^i}{s - 1} = \frac{2\delta_{ij}}{s - 1} - \frac{4u^i u^j}{(s - 1)^2} , $$
这就是所给的矩阵。由于$\det(I - a\mathbf{u}\mathbf{u}^{\mathsf T}) = 1 - as$是$2 \times 2$矩阵，其行列式为$\frac{4}{(s - 1)^2}\big( 1 - \frac{2s}{s - 1} \big) = -\frac{4(s + 1)}{(s - 1)^3}$，即@eq:tgt-double-cover-det。
2. 测试`TestQuotient`在$1000$个随机点上比较$[-3, 3]^2$，对元素的相对容差为$10^{-5}$，对行列式的相对容差为$10^{-4}$。在$\mathbf{u} = (2, 0)$处，$s = 4$，行列式为$-20/27 \approx -0.740741$。在$\mathbf{u} = (0.5, 0)$处，$s = 1/4$，它为$320/27 \approx 11.851852$。相反的符号来自两个半球：$s > 1$是上半球，$s < 1$是下半球。
3. 在$\mathbf{u} = (2, 0)$处，矩阵是$\frac{2}{3}\begin{pmatrix} 1 - 8/3 & 0 \\ 0 & 1 \end{pmatrix}$，所以$d\pi(\partial/\partial u^1)$是$-10/9$倍的图表$\varphi_3$的第一个坐标向量。该测试通过`Pushforward`来验证这一点。该映射与反射$u^2 \mapsto -u^2$相容，该反射固定点$(2, 0)$和向量$\mathbf{e}_1$。因此，$\mathbf{e}_1$的像也被该反射所固定，其第二个分量是$0$。
:::

::: solution exr:tgt-lean
Mathlib 中的引理 `mfderiv_id`指出，在每个点处，恒等映射的微分是恒等映射。

```lean
open Manifold in
example : mfderiv 𝓘(ℝ, ℝ) 𝓘(ℝ, ℝ) (id : ℝ → ℝ) 0 = ContinuousLinearMap.id ℝ ℝ :=
  mfderiv_id
```

这是$F = \mathrm{id}$中的@thm:tgt-chain-rule情形。在Mathlib中，$\mathbb{R}$在$0$处的切空间就是$\mathbb{R}$本身，因此两边类型相同。
:::
