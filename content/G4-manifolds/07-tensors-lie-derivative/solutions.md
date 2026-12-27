---
title: 答案与解法
---

## 自我检测

::: answer chk:tlie-covectors
1. $F^*(x \, dy) = (s + t) \, d(st) = (s + t)(t \, ds + s \, dt)$。所以分量是$(s + t)t$和$(s + t)s$。
2. $\int_c x \, dy = \int_0^{2\pi} \cos t \cdot \cos t \, dt = \pi$。由规则 2，微分$df$沿每条闭曲线的积分为$0$。所以$x \, dy$在那里不是微分。
3. 是的。$\partial(2xy)/\partial y = 2x = \partial(x^2)/\partial x$，所以@eq:tlie-closed成立，而且事实上$\omega = d(x^2 y)$。
:::

::: answer chk:tlie-tensor-bundles
1. $\dim T^3(V^*) = 2^3 = 8$。$\mathbb{R}^3$上的对称$2$-张量的维数是$3 \cdot 4/2 = 6$。
2. 不是：$(dx \otimes dy)(\partial_x, \partial_y) = 1$和$(dx \otimes dy)(\partial_y, \partial_x) = 0$。由@eq:tlie-symmetric-product，$dx \otimes dy = dx \, dy + \frac12 (dx \otimes dy - dy \otimes dx)$。
3. $c^* dx = -\sin s \, ds$，$c^* dy = \cos s \, ds$。所以$c^*(dx^2 + dy^2) = (\sin^2 s + \cos^2 s) \, ds^2 = ds^2$，并且$c^*(x \, dx + y \, dy) = (-\cos s \sin s + \sin s \cos s) \, ds = 0$。
:::

::: answer chk:tlie-metrics
1. 第一个是$(du + dv)^2$，和$g(\partial_u - \partial_v, \partial_u - \partial_v) = 0$。所以它不是正定的，也不是一个度量。第二个的矩阵是$\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}$，行列式为$3/4 > 0$，元素为$1 > 0$。它是一个度量。
2. $\psi(x, y) = (x, y, x^2 + y^2)$有$\psi_x = (1, 0, 2x)$和$\psi_y = (0, 1, 2y)$。所以$g = (1 + 4x^2) \, dx^2 + 8xy \, dx \, dy + (1 + 4y^2) \, dy^2$。
3. 长度是 $\int_0^1 2/(1 + t^2) \, dt = 2\arctan 1 = \pi/2$。曲线 $\varphi_N^{-1}(t, 0) = (2t/(1 + t^2), 0, (t^2 - 1)/(t^2 + 1))$ 沿经线从南极延伸到赤道，是四分之一的大圆弧。
:::

::: answer chk:tlie-gradient
1. $(\partial_x)^\flat = 4 \, dx$和$(dx)^\sharp = \frac14 \partial_x$。逆矩阵是$\operatorname{diag}(\frac14, 1)$，所以$\operatorname{grad}(x + y) = \frac14 \partial_x + \partial_y$。
2. $\operatorname{grad} h = \mathbf{e}_3 - 0.8 \, p = (-0.48, 0, 0.36)$。它与$p$的点积是$-0.288 + 0.288 = 0$，所以它是切向量。
3. $df = -\sin v \, dv$ 和 $g^{vv} = 1/b^2$，所以 $\operatorname{grad} f = -(\sin v/b^2) \, \partial_v$。
:::

::: answer chk:tlie-lie-derivative
1. $\theta_t^* f = (e^t x)^2 = e^{2t} x^2$，在$t = 0$处的导数为$2x^2$。还有$Xf = x \cdot 2x = 2x^2$。
2. $\theta_t^* dx = d(x) = dx$ 和 $\theta_t^* dy = d(y + tx) = dy + t \, dx$。所以 $\mathcal{L}_X dx = 0$ 和 $\mathcal{L}_X dy = dx$。
3. 流是$\theta_t(\mathbf{x}) = e^t \mathbf{x}$。于是$\theta_t^*(dx^2 + dy^2) = e^{2t}(dx^2 + dy^2)$，并且$\mathcal{L}_S(dx^2 + dy^2) = 2(dx^2 + dy^2)$。
:::

::: answer chk:tlie-formulas
1. $Xx = -y$和$Xy = x$。由乘积法则及@prop:tlie-lie-d，得$\mathcal{L}_X(x \, dy) = (Xx) \, dy + x \, d(Xy) = -y \, dy + x \, dx$。
2. $\mathcal{L}_X(df) = d(Xf) = d0 = 0$。反之不成立：取$X = \partial_x$和$f = x$，有$\mathcal{L}_X dx = d(1) = 0$，但$Xf = 1$。一般地，$\mathcal{L}_X df = 0$说明$Xf$是局部常数。
3. 这里$X^1 = x$，$X^2 = 0$，且$\bar{g}$具有常数分量。@eq:tlie-lie-2-tensor给出$(\mathcal{L}_X \bar{g})_{ij} = \partial_i X^j + \partial_j X^i$，所以$\mathcal{L}_X \bar{g} = 2 \, dx^2$。由@thm:tlie-invariance可知，这并不意味着$0$，因此流$(x, y) \mapsto (e^t x, y)$不是由等距变换构成的。它拉伸了$x$方向。
:::

::: answer chk:tlie-killing
1. $\partial_x$和$-y \, \partial_x + x \, \partial_y$是 Killing 向量场：它们的矩阵$DX$分别是$0$和$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，二者都是反对称的。对于$x \, \partial_x$，$\mathcal{L}_X \bar{g} = 2 \, dx^2$。对于$y \, \partial_x + x \, \partial_y$，矩阵$DX$是对称的，且$\mathcal{L}_X \bar{g} = 2(dx \otimes dy + dy \otimes dx)$。
2. 由@thm:tlie-killing-sphere，Killing 向量场是$V_{\mathbf{a}}$，并且$V_{\mathbf{a}}(\mathbf{e}_3) = \mathbf{a} \times \mathbf{e}_3 = \mathbf{0}$当且仅当$\mathbf{a}$是$\mathbf{e}_3$的倍数。因此这些向量场是$c \, L_z$。
3. $4 \cdot 5/2 = 10$：由@prop:tlie-killing-plane，有$6$个旋转和$4$个平移。
:::

## 练习题

::: solution exr:tlie-dtheta-components
取$dx = \cos t \, dr - r\sin t \, dt$和$dy = \sin t \, dr + r\cos t \, dt$，
$$ x \, dy - y \, dx = r\cos t \, (\sin t \, dr + r\cos t \, dt) - r\sin t \, (\cos t \, dr - r\sin t \, dt) = r^2 \, dt . $$
所以分量是$0$和$r^2$。对于旋转向量场，$\eta(X) = x \cdot x - y \cdot (-y) = x^2 + y^2$。对于缩放向量场，$\eta(S) = x \cdot y - y \cdot x = 0$。检验@eq:tlie-closed不通过，因为$\partial(-y)/\partial y = -1$且$\partial x/\partial x = 1$。所以$\eta$不是任何开集上的微分。注意$\eta/(x^2 + y^2)$就是角度形式$\omega$。
:::

::: solution exr:tlie-equator-length
曲线$c$的速度是$|c'| = 1$，长度为$D = 2$，所以总长度为$\int_0^{2\pi} 2 \cdot 1/2 \, dt = 2\pi$。满足$u^2 + v^2 = 1$的点有$z = 1 - 2/D = 0$，所以$c$绕赤道一圈。对于$c_\rho$，速度为$\rho$，且$D = 1 + \rho^2$，所以长度为$4\pi\rho/(1 + \rho^2)$。它关于$\rho$的导数是$4\pi(1 - \rho^2)/(1 + \rho^2)^2$，所以最大长度$2\pi$在$\rho = 1$处取得，即赤道上。
:::

::: solution exr:tlie-lie-function
该流是$\theta_t(x, y) = (e^t x, e^{2t} y)$。于是$\theta_t^* f = (e^t x)^2 e^{2t} y = e^{4t} x^2 y$，在$t = 0$处的导数为$4x^2 y$。又有$Xf = x \cdot 2xy + 2y \cdot x^2 = 4x^2 y$。接着，$\theta_t^* dx = e^t \, dx$和$\theta_t^* dy = e^{2t} \, dy$。所以$\theta_t^*(dx \otimes dy) = e^{3t} \, dx \otimes dy$，且$\mathcal{L}_X(dx \otimes dy) = 3 \, dx \otimes dy$。
:::

::: solution exr:tlie-polar-metric
1. 矩阵是 $\operatorname{diag}(1, r^2)$。所以 $(\partial_r)^\flat = dr$、$(\partial_t)^\flat = r^2 \, dt$、$(dr)^\sharp = \partial_r$ 和 $(dt)^\sharp = r^{-2} \, \partial_t$。
2. $df = f_r \, dr + f_t \, dt$，其逆矩阵是$\operatorname{diag}(1, r^{-2})$。所以$\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$。
3. $\operatorname{grad} t = r^{-2} \, \partial_t$。在直角坐标中$\partial_t = -y \, \partial_x + x \, \partial_y$，所以$\operatorname{grad} t = (-y \, \partial_x + x \, \partial_y)/(x^2 + y^2)$。这就是角度的欧几里得梯度。其长度是$1/r$。
:::

::: solution exr:tlie-round-stereo
1. 设$\sigma(x, y, z) = (x, y, -z)$。它正交，所以由@ex:tlie-sphere-isometries，它是圆度量的等距变换。又有$\varphi_N(\sigma(x, y, z)) = (x, y)/(1 + z) = \varphi_S(x, y, z)$。所以$\varphi_S^{-1} = \sigma \circ \varphi_N^{-1}$，且$(\varphi_S^{-1})^* g = (\varphi_N^{-1})^* \sigma^* g = (\varphi_N^{-1})^* g$。这就是坐标$\mathbf{w}$下的@eq:tlie-round-metric。
2. 设$\mathbf{w} = \mathbf{u}/|\mathbf{u}|^2$。其偏导数矩阵是$J = |\mathbf{u}|^{-2} (I - 2\mathbf{u}\mathbf{u}^{\mathsf T}/|\mathbf{u}|^2)$。括号中的矩阵是反射，所以$J^{\mathsf T} J = |\mathbf{u}|^{-4} I$。$\mathbf{w}$中的度量矩阵是$4(1 + |\mathbf{w}|^2)^{-2} I$，且$1 + |\mathbf{w}|^2 = (1 + |\mathbf{u}|^2)/|\mathbf{u}|^2$。所以@eq:tlie-change-of-components给出
$$ J^{\mathsf T} \, \frac{4 |\mathbf{u}|^4}{(1 + |\mathbf{u}|^2)^2} \, J = \frac{4}{(1 + |\mathbf{u}|^2)^2} \, I , $$
即圆度量在北图中的矩阵。两个图在重叠部分给出相同的度量，这是必然的。
:::

::: solution exr:tlie-torus-metric
1. $\mathbf{x}_u = (-(a + b\cos v)\sin u, (a + b\cos v)\cos u, 0)$和$\mathbf{x}_v = (-b\sin v\cos u, -b\sin v\sin u, b\cos v)$。所以由@eq:tlie-induced-components，有$g_{uu} = (a + b\cos v)^2$，$g_{uv} = 0$，$g_{vv} = b^2$。
2. $\sqrt{\det(g_{ij})} = b(a + b\cos v)$，且$\int_0^{2\pi}\int_0^{2\pi} b(a + b\cos v) \, du \, dv = 2\pi \cdot b \cdot 2\pi a = 4\pi^2 ab$。
3. 圆$v = v_0$在$u$中的速度是$a + b\cos v_0$，所以长度是$2\pi(a + b\cos v_0)$。在外部这是$2\pi(a + b)$，在内部这是$2\pi(a - b)$。圆$u = \text{const}$的速度是$b$，长度是$2\pi b$。
:::

::: solution exr:tlie-angle-closed
1. 向量场$T = -y \, \partial_x + x \, \partial_y$与$S^1$相切，且满足$(\iota^*\omega)(T) = 1$。$S^1$的每个切空间维数为$1$，所以$\eta = h \, \iota^*\omega$，其中$h = \eta(T)$。这个$h$是光滑的。
2. 令$\tilde{h}(t) = h(c(t))$，它是一个周期为$2\pi$的光滑函数。由于$(\iota^*\omega)(c'(t)) = 1$，有$\int_c \eta = \int_0^{2\pi} \tilde{h}(t) \, dt$。令$F(t) = \int_0^t (\tilde{h}(s) - k) \, ds$。由$k$的选取，得$F(2\pi) = 0$，所以$F$的周期为$2\pi$。因此$f(c(t)) = F(t)$在$S^1$上定义了一个函数；它是光滑的，因为$t$在每段短于整圆的弧上都是坐标。在$c$上有$\frac{d}{dt} f(c(t)) = \tilde{h}(t) - k$，即$(\eta - k \, \iota^*\omega)(c'(t))$。所以$df = \eta - k \, \iota^*\omega$。
3. 若$\eta = df$，则$\int_c \eta = f(c(2\pi)) - f(c(0)) = 0$。反之，若积分为$0$，则由第2项得$k = 0$和$\eta = df$。
:::

::: solution exr:tlie-bracket-translation
1. $\theta_{-t}$的微分是恒等映射，所以$(\theta_t^* Y)(\mathbf{x}) = Y(\mathbf{x} + t\mathbf{e}_1)$。在$t = 0$处的导数是$\partial Y/\partial x$。又因$DX = 0$，所以$[X, Y] = DY \cdot \mathbf{e}_1 = \partial Y/\partial x$。
2. 该流是旋转$R_t$，转角为$t$。于是$(\theta_t^* Y)(\mathbf{x}) = R_{-t} \mathbf{e}_1 = (\cos t, -\sin t)$，所以每一点都有$\theta_t^* Y = \cos t \, \partial_x - \sin t \, \partial_y$。在$t = 0$处的导数是$-\partial_y$。由公式，$[X, Y] = DY \cdot X - DX \cdot Y = -DX \, \mathbf{e}_1 = -(0, 1)$，所以同样有$[X, Y] = -\partial_y$。
:::

::: solution exr:tlie-sphere-gradient
在图中，$h = 1 - 2/D$，其中$D = 1 + u^2 + v^2$。所以$dh = (4u/D^2) \, du + (4v/D^2) \, dv$。圆度量的逆矩阵是$(D^2/4) I$，所以由@eq:tlie-gradient-coordinates得$\operatorname{grad} h = u \, \partial_u + v \, \partial_v$。在南极处，$u = v = 0$，梯度为$0$。这与@eq:tlie-gradient-height一致，因为$\mathbf{e}_3 - (-1)(-\mathbf{e}_3) = \mathbf{0}$。
:::

::: solution exr:tlie-metric-exists
1. 由@thm:pou-whitney，存在嵌入$F \colon M \to \mathbb{R}^{2n+1}$。嵌入是浸入，所以由@prop:tlie-induced-metric，$F^*\bar{g}$是黎曼度量。
2. $s g_1 + t g_2$是光滑的对称$2$-张量场。对于$v \ne 0$，$s g_1(v, v) + t g_2(v, v) > 0$，因为两项都$\ge 0$，且其中一项$> 0$。
3. 是：两个$\ge 0$的值之和也$\ge 0$。否：$dx^2 - dy^2$和$dy^2 - dx^2$在$\mathbb{R}^2$上非退化，但它们的和是$0$。这就是为什么@thm:tlie-metric-exists中的单位分解对度量有效，却不能给出其他签名的度量。
:::

::: solution exr:tlie-sphere-distance
1. 设 $\alpha = \arccos(\mathbf{p} \cdot \mathbf{q})$。若 $\mathbf{q} \ne \pm\mathbf{p}$，令 $\mathbf{e}$为方向指向 $\mathbf{q} - (\mathbf{p} \cdot \mathbf{q})\mathbf{p}$的单位向量。曲线 $\gamma(s) = \cos s \, \mathbf{p} + \sin s \, \mathbf{e}$、$0 \le s \le \alpha$的速度为 $1$，终点为 $\mathbf{q}$。若 $\mathbf{q} = -\mathbf{p}$，取任意一个半大圆。若 $\mathbf{q} = \mathbf{p}$，则无需证明。
2. $F(\mathbf{x}) = \arccos(\mathbf{p} \cdot \mathbf{x})$有$\nabla F = -\mathbf{p}/\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$，其中$|\mathbf{p} \cdot \mathbf{x}| < 1$。由@prop:tlie-gradient-height，$\operatorname{grad} f$是投影，$-(\mathbf{p} - (\mathbf{p} \cdot \mathbf{x})\mathbf{x})/\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$。对于$|\mathbf{x}| = 1$，分子的长度是$\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$，所以长度是$1$。
3. 函数$f$在$S^2$上连续，且$f(\mathbf{p}) = 0$，$f(-\mathbf{p}) = \pi$。令$s$为最后一个满足$\gamma(s) = \mathbf{p}$的时刻。令$r$为$s$之后第一个满足$\gamma(r) = -\mathbf{p}$的时刻，若不存在则取$r = b$。在$(s, r)$上，曲线不经过$\pm\mathbf{p}$，且$|(f \circ \gamma)'| = |\langle \operatorname{grad} f, \gamma' \rangle_g| \le \lvert \gamma' \rvert_g$。在$[s + \varepsilon, r - \varepsilon]$上积分，再令$\varepsilon \to 0$：$f(\gamma(r)) \le L_g(\gamma)$。若$\gamma(r) = -\mathbf{p}$，则$f(\gamma(r)) = \pi \ge f(\mathbf{q})$。否则$\gamma(r) = \mathbf{q}$。两种情形都有$L_g(\gamma) \ge \arccos(\mathbf{p} \cdot \mathbf{q})$。
:::

::: solution exr:tlie-killing-stereo
1. $DX$的各行是$X^1 = uv$和$X^2 = \frac12(1 - u^2 + v^2)$的导数，即$(v, u)$和$(-u, v)$。接着，$\partial_u \lambda = -16u/D^3$和$\partial_v \lambda = -16v/D^3$。所以$X\lambda = -16(u^2 v + \frac12 v(1 - u^2 + v^2))/D^3 = -8v(1 + u^2 + v^2)/D^3 = -8v/D^2$。
2. 在$g_{ij} = \lambda \delta_{ij}$下，@eq:tlie-killing-equation的第一项是$(X\lambda)\delta_{ij}$。另外两项是$\lambda \, \partial_i X^j$和$\lambda \, \partial_j X^i$。
3. $DX + DX^{\mathsf T} = 2v \, I$。所以左边是$(-8v/D^2 + (4/D^2) \cdot 2v) \, \delta_{ij} = 0$。
:::

::: solution exr:tlie-tori-not-isometric
1. 由角度给出的参数化把$\mathbb{R}^2$中的一个小开方格映成平坦环面上的一个开集，度量被拉回为$du^2 + dv^2$。所以它是平面开集（带欧几里得度量）的一个等距映射。
2. 假设$F$是从平直环面到旋转环面的等距变换。设$q$位于外圆上，且$p = F^{-1}(q)$。由第1项可知，$p$的邻域$U$与平面的一个开集等距。则$F(U)$是$q$的邻域，且$F$将$U$等距地映射到该邻域，因此$F(U)$也与平面的一个开集等距。平面具有$K = 0$。由@thm:egr-theorema-egregium知，局部等距保持$K$，故$K(q) = 0$。但$K(q) = 1/(b(a + b)) > 0$。
3. 在圆$v = \pm\pi/2$、$K = \cos v/(b(a + b\cos v)) = 0$上。因此，在某点处的$K$值不会产生矛盾。任何满足$\cos v \ne 0$的点都成立。
:::

::: solution exr:tlie-killing-bracket
1. 对于一个函数，$\mathcal{L}_{[X, Y]} f = X(Yf) - Y(Xf)$，这就是括号的定义。对于一个余向量场$A$，把@eq:tlie-lie-formula应用两次：
$$ (\mathcal{L}_X \mathcal{L}_Y A)(Z) = X(Y(A(Z))) - X(A([Y, Z])) - Y(A([X, Z])) + A([Y, [X, Z]]) . $$
交换$X$和$Y$并相减。中间项抵消，剩下的结果是$[X, Y](A(Z)) - A([X, [Y, Z]] - [Y, [X, Z]])$。由雅可比恒等式，得$[X, [Y, Z]] - [Y, [X, Z]] = [[X, Y], Z]$。因此差值为$(\mathcal{L}_{[X, Y]} A)(Z)$，再次由@eq:tlie-lie-formula得出。对$k$个变量的情形，逐个变量进行同样的计算也成立。
2. 如果$\mathcal{L}_X g = 0$和$\mathcal{L}_Y g = 0$，那么$\mathcal{L}_{[X, Y]} g = \mathcal{L}_X 0 - \mathcal{L}_Y 0 = 0$。
3. 由@exr:tlie-bracket-translation得$[-y \, \partial_x + x \, \partial_y, \partial_x] = -\partial_y$，它是一个基灵场。
:::

::: solution exr:tlie-riemann
黎曼通过移动一个$n - 1$维流形，构建了一个$n$重扩展流形，使得一个点由$n$个数固定。对于线元，他要求$ds$关于$dx$是齐次一次的，并且在所有$dx$符号改变时保持不变。最简单的此类表达式是处处为正的二次型$\sum g_{ij} \, dx^i \, dx^j$的平方根，即黎曼度量。他把四次型的四次方根称为下一个情形，并将其搁置。该形式包含$n(n + 1)/2$个函数，坐标变换可以选择$n$个函数。因此，在每一点上仍保留$n(n - 1)/2$个数。黎曼证明，这些数就是该点在$n(n - 1)/2$个曲面方向上的曲率。某个曲面方向上的曲率，是沿该方向出发的测地线所构成曲面的高斯曲率。
:::

::: solution exr:tlie-killing
基灵把线元写成微分形式的二次型，并要求其保持不变的无穷小变换$\delta x_i = \xi_i \, \delta t$。该条件是关于$\xi_i$的一阶线性方程组，共$n(n + 1)/2$个方程，每对$(i, j)$对应一个方程。这就是@eq:tlie-killing-equation，现称为基灵方程。

为求界，代入$Y_j = \sum_l g_{jl} X^l$。由乘积法则，@eq:tlie-killing-equation变为$\partial_i Y_j + \partial_j Y_i = 2\sum_l \Gamma^l_{ij} Y_l$，其中$\Gamma^l_{ij}$是由$g$及其一阶导数构成的函数。代入$T_{ijk} = \partial_i \partial_j Y_k$，得$T_{ijk} = T_{jik}$。对$(j, k)$的方程求导得到$\partial_i$，结果为$T_{ijk} + T_{ikj} = R_{ijk}$，其中$R_{ijk}$关于$Y$和$DY$是线性的。如同@prop:tlie-killing-plane中那样，$2T_{ijk} = R_{ijk} + R_{jki} - R_{kij}$成立。因此，二阶导数关于$(Y, DY)$是线性的。

沿坐标图中的光滑曲线$c$，$z(s) = (Y(c(s)), DY(c(s)))$满足线性方程组$z' = M(s) z$。若$z(0) = 0$，则由解的唯一性知$z = 0$。每个以$p$为中心的坐标图球内的点都可通过一条线段到达，因此$X = 0$在整个球上成立。所以，使$X = 0$成立的点集是开集。它也是闭集：在极限点$q$处，由连续性可知$X(q) = 0$且$DX(q) = 0$，该论证也适用于$q$。由于$M$是连通的，因此在$M$上$X = 0$。

所以线性映射$X \mapsto (Y(p), DY(p))$在基灵场上为单射。该方程说明，$DY(p)$的对称部分由$Y(p)$决定。因此，像包含在维数为$n + n(n - 1)/2 = n(n + 1)/2$的空间中。
:::

::: solution exr:tlie-compute
1. 检验`TestEllipseOnSphere`用`Length`经$4096$步算出长度$6.3544750680$。具有$200000$条边的像多边形，其长度为$6.3544750676$。两者一致到$4 \times 10^{-10}$，这是应该的：曲线在$S^2$上的长度与坐标图无关。
2. 在$[0, 1]$上，辛普森法则取$n = 4$、$8$、$16$和$32$时的误差为$-9.822 \times 10^{-5}$、$-6.917 \times 10^{-6}$、$-4.316 \times 10^{-7}$和$-2.696 \times 10^{-8}$。每次将分段数加倍，误差约除以$16$，所以该方法的阶为$4$。边数为$100$、$200$和$400$的多边形，其误差为$-1.843 \times 10^{-3}$、$-4.609 \times 10^{-4}$和$-1.152 \times 10^{-4}$，每次约缩小为原来的$4$分之一。弦比它所对的弧短一个与弦长立方同阶的项，因此误差为$O(n^{-2})$。在整个周期上，由于被积函数光滑且具有周期性，辛普森法则的收敛速度远快于$4$阶。这就是检验采用区间$[0, 1]$的原因。
3. 对于$L_x$，网格上的最大元素按公式计算为$2.8 \times 10^{-10}$，按流计算为$1.9 \times 10^{-8}$。这些是舍入误差，并且$L_x$是基灵场。对于缩放场，两种方法给出的最大元素都是$8.000$，出现在原点。这是$8(1 - u^2 - v^2)/D^3$在$0$处的值，而缩放场不是基灵场。
:::

::: solution exr:tlie-lean
把新的内积定义为$2 \cdot g$，并检验其结构的五个方面。

```lean
example {B : Type*} [TopologicalSpace B] {F : Type*} [NormedAddCommGroup F] [NormedSpace ℝ F]
    {E : B → Type*} [TopologicalSpace (Bundle.TotalSpace F E)]
    [∀ b, TopologicalSpace (E b)] [∀ b, AddCommGroup (E b)] [∀ b, Module ℝ (E b)]
    [∀ b, IsTopologicalAddGroup (E b)] [∀ b, ContinuousConstSMul ℝ (E b)]
    [FiberBundle F E] [VectorBundle ℝ F E] (g : Bundle.RiemannianMetric E) :
    ∃ g' : Bundle.RiemannianMetric E, ∀ b (v w : E b), g'.inner b v w = 2 * g.inner b v w := by
  refine ⟨{ inner := fun b => (2 : ℝ) • g.inner b
            symm := fun b v w => by simp [g.symm b v w]
            pos := fun b v hv => by
              have := g.pos b v hv
              simp only [smul_apply, smul_eq_mul]
              positivity
            continuousAt := fun b => by
              simpa [smul_apply, smul_eq_mul] using
                (g.continuousAt b).const_mul (2 : ℝ)
            isVonNBounded := fun b => by
              refine (g.isVonNBounded b).subset ?_
              intro v hv
              simp only [Set.mem_ofPred_eq, smul_apply, smul_eq_mul] at hv ⊢
              by_contra h
              push Not at h
              linarith }, ?_⟩
  intro b v w
  simp
```

`symm`和`pos`是度量的对称性和正定性。`continuousAt`要求$v \mapsto 2g(v, v)$在$0$处连续。`isVonNBounded`要求新内积的单位球在纤维的拓扑中是有界的。这个球包含在$g$的单位球内，因为$2g(v, v) < 1$蕴含$g(v, v) < 1$。
:::
