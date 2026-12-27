---
title: 答案与解法
---

## 自我检测

::: answer chk:rcur-opening
1. 有$9$个二阶导数和$8$个系数$c$，它们的差是$1$。
2. 系数$c$加$c^j_{ikl} + c^i_{jkl}$到$\partial_k \partial_l g_{ij}(0)$。因此三个项分别变化了$c^2_{112} + c^1_{122}$、$-c^2_{112}$和$-c^1_{122}$，总和为$0$。
:::

::: answer chk:rcur-tensor
1. $R_{1122} = 0$和$R_{1123} = 0$，因为该形式在前两个指标中是反对称的。其余两个是$\mp K$乘以一个平面面积的平方。注：原文"form"在曲率上下文中指曲率张量；"an area squared"指面积平方，即"一个平面的面积平方"。
2. $R$是定义在$\Lambda^2$上的对称形式，其基为$e_1 \wedge e_2$、$e_1 \wedge e_3$、$e_2 \wedge e_3$。因此$R_{1212}, R_{1313}, R_{2323}, R_{1213}, R_{1223}, R_{1323}$已足够。
3. 不对。在平面上的一个开集中，沿每条闭曲线的平行移动是恒等变换。在圆锥顶点附近，平行移动是非恒等的旋转。
:::

::: answer chk:rcur-sectional
1. 取$f = e^r$，得$K = -f''/f = -1$。
2. 从$0$到$1/r^2$的所有值。
3. 取$\beta = 90^\circ - \alpha$。则$K = 2 \sin^2\alpha \cos^2\alpha = \frac{1}{2} \sin^2 2\alpha$，当$\alpha = 22.5^\circ$时它等于$\frac{1}{4}$。
:::

::: answer chk:rcur-ricci
1. $\operatorname{Ric}$在第一个因子上为$S^2$的度量，在$\mathbb{R}$上为$0$的度量，且$\operatorname{scal} = 2$。它不是爱因斯坦度量。
2. $\operatorname{Ric} = \frac{3}{r^2} g$，所以$r = \sqrt{3}$。
3. 从$d\lambda = \frac{n}{2} d\lambda$到$d\lambda = 0$这一步。
:::

::: answer chk:rcur-small
1. 它更长。由@eq:rcur-circle可知长度约为$0.2\pi (1 + \frac{0.01}{6})$，所以差值约为$0.00105$。
2. 它们的体积是 $\omega_4 r^4 (1 + O(r^4))$。第一项修正为零，尽管流形不平坦。
3. $g_{ij} = \delta_{ij} - \frac{k}{3} \big( |x|^2 \delta_{ij} - x^i x^j \big) + O(|x|^3)$.
:::

::: answer chk:rcur-submanifolds
1. 设$\nu = (x, y, 0)$，且设$\partial_\theta$为圆周上的单位场。则$\mathrm{II}(\partial_\theta, \partial_\theta) = -\nu$，且$\mathrm{II}(\partial_\theta, \partial_z) = \mathrm{II}(\partial_z, \partial_z) = 0$。所以$K = \langle -\nu, 0 \rangle - 0 = 0$。
2. 它等于$1$，由@eq:rcur-gauss-sectional且取$\mathrm{II} = 0$得到。
3. 对于标准正交基，有$\mathrm{II}(e_2, e_2) = -\mathrm{II}(e_1, e_1)$。所以$K = -|\mathrm{II}(e_1, e_1)|^2 - |\mathrm{II}(e_1, e_2)|^2 \le 0$。
:::

::: answer chk:rcur-computing
1. 对于$f'' = 0$，所以$f(r) = ar + b$。
2. $\Delta u = 4$，而平面的$K = 0$。所以$K' = -4 e^{-2(x^2 + y^2)}$。
3. 在这样的坐标卡中，$W = 0$。度量是爱因斯坦度量，所以$R$将是$g \odot g$的倍数，且$K$将是常数。但$K$取值为$0$和$1$。
:::

::: answer chk:rcur-groups
1. $X = (X_1, X_2)$和$Y = (Y_1, Y_2)$张成的平面是平坦的，当且仅当$[X_1, Y_1] = 0$且$[X_2, Y_2] = 0$。在$SU(2)$的李代数中，这意味着$X_i$和$Y_i$成比例。所以平坦平面是由某个$(A, 0)$和某个$(0, B)$张成的。
2. 在它们上$K_M \le K_N \le 0$。
3. $\operatorname{Ric}(e_1, e_1) = \operatorname{Ric}(e_2, e_2) = 4 - 2\varepsilon^2$且$\operatorname{Ric}(e_3, e_3) = 2\varepsilon^2$。所以当$\varepsilon < \sqrt{2}$时成立。
:::

::: answer chk:rcur-gauss-bonnet
1. $\chi(\mathbb{R}P^2) = 1$，所以积分是$2\pi$。
2. $\chi < 0$的那些。这排除了球面、$\mathbb{R}P^2$、环面和克莱因瓶。
3. 顶点处有$4$个指标为$1$的零点，边上有$6$个指标为$-1$的零点，面上有$4$个指标为$1$的零点。总和是$2$。
:::

## 练习题

::: solution exr:rcur-sphere-line
设$w$为沿$\mathbb{R}$的单位向量，设$u, v$为平面的一组正交归一基。如同@eq:rcur-product、$K = |u_1 \wedge v_1|^2$所述，投影到$T S^2$的面积的平方为$\langle \nu, w \rangle^2$。从$0$到$1$的所有值均会出现。
:::

::: solution exr:rcur-sphere-ricci
$K = 1/r^2$，所以$\operatorname{Ric} = \frac{n-1}{r^2} g$和$\operatorname{scal} = \frac{n(n-1)}{r^2}$。当$r = \sqrt{n-1}$时，有$\operatorname{Ric} = g$。
:::

::: solution exr:rcur-r-fourth
取$f = r^2$，得$K = -f''/f = -2/r^2$。它在$r \to 0$时无极限，因此度量不能延拓。第1.3节的条件$f'(0) = 1$也不成立。
:::

::: solution exr:rcur-ball-scal
$\sin r \cos r = \frac{1}{2} \sin 2r = r - \frac{2}{3} r^3 + \frac{2}{15} r^5 - \frac{4}{315} r^7 + \dots$。所以比值为$1 - \frac{1}{5} r^2 + \frac{2}{105} r^4 - \dots$。由@eq:rcur-ball得$\frac{\operatorname{scal}}{6 \cdot 5} = \frac{1}{5}$，且$\operatorname{scal} = 6$。
:::

::: solution exr:rcur-pair-symmetry
记$xyzw$为$R(x, y, z, w)$。对$x, y, z, w$的四个循环排列，性质2给出
$$ \begin{aligned} xyzw + yzxw + zxyw &= 0 , & \quad yzwx + zwyx + wyzx &= 0 , \\ zwxy + wxzy + xzwy &= 0 , & \quad wxyz + xywz + ywxz &= 0 . \end{aligned} $$
将四项相加。由于该形式在最后两个参数上是反对称的，$xyzw + xywz = 0$，同样地，以$yz$、$zw$、$wx$开头的项也相互抵消。剩下的是$zxyw + xzwy + wyzx + ywxz = 0$。由性质1，$xzwy = zxyw$和$wyzx = ywxz = -ywzx$。所以$2 \, zxyw - 2 \, ywzx = 0$，这正是关于$z, x, y, w$的性质3。
:::

::: solution exr:rcur-einstein-three
设$\operatorname{Ric} = \lambda g$，并对一个正交归一基设$K_{ij} = K(e_i, e_j)$。则$K_{12} + K_{13} = K_{12} + K_{23} = K_{13} + K_{23} = \lambda$。所以$K_{12} = K_{13} = K_{23} = \frac{\lambda}{2}$。每个平面都由这样一个基的前两个向量张成，所以它的曲率为$K = \frac{\lambda}{2}$。由定义，$\lambda$是常数。
:::

::: solution exr:rcur-product
1. 由@exr:lcc-product得$R(X, Y)Z = R_1(X_1, Y_1)Z_1 + R_2(X_2, Y_2) Z_2$。所以$\operatorname{Ric}(Y, Z) = \operatorname{Ric}_1(Y_1, Z_1) + \operatorname{Ric}_2(Y_2, Z_2)$且$\operatorname{scal} = \operatorname{scal}_1 + \operatorname{scal}_2$。
2. 当且仅当$\operatorname{Ric}_1 = \lambda g_1$和$\operatorname{Ric}_2 = \lambda g_2$具有相同的常数$\lambda$时成立。
3. 乘积度量则不行：对与$M_1$相切的$X$和与$M_2$相切的$Y$，有$R(X, Y)Y = 0$，因此$K(X, Y) = 0$。
:::

::: solution exr:rcur-torus-four
场$x_s = (-\sin s, \cos s, 0, 0)$和$x_t = (0, 0, -\sin t, \cos t)$是正交归一的。二阶导数$x_{ss} = -(\cos s, \sin s, 0, 0)$和$x_{tt} = -(0, 0, \cos t, \sin t)$垂直于环面，且$x_{st} = 0$。所以$\mathrm{II}(x_s, x_s) = x_{ss}$、$\mathrm{II}(x_t, x_t) = x_{tt}$、$\mathrm{II}(x_s, x_t) = 0$、$\vec{H} = -x$。因此$K = \langle x_{ss}, x_{tt} \rangle - 0 = 0$。
:::

::: solution exr:rcur-so-three
1. 单位元处的度量是李代数上的内积，该空间维数为$3$，且所有$\operatorname{Ad}(h)$都保持它。由@thm:lgp-su2-so3，这些映射都是关于@ex:rmet-su2的内积的旋转。它们在单位球面上是传递的。所以新范数在该球面上是常数，并且度量是单位球面$S^3$的度量的常数倍$c^2$。其曲率为$K = 1/c^2$。
2. 绕各轴旋转的三个矩阵$E_i$，满足$E_i v = e_i \times v$，它们是正交归一的，且$[E_1, E_2] = E_3$及其循环形式成立。对正交归一的$X, Y$，括号就是叉积，长度为$1$。所以$K = \frac{1}{4}$。因此，带有拉回度量的$SU(2)$是半径为$2$的球面，体积为$2\pi^2 \cdot 8$。它二重覆盖$SO(3)$，所以$SO(3)$的体积为$8\pi^2$。
:::

::: solution exr:rcur-zero-weyl
对常曲率$k$，有$R = \frac{k}{2} g \odot g$。这是取$P = \frac{k}{2} g$时的$P \odot g$，所以由@prop:rcur-decomposition中的唯一性得$W = 0$。

$\mathbb{R}^n \setminus \{ 0 \}$的度量是$dr^2 + r^2 ds^2 = r^2 (dt^2 + ds^2)$，其中$t = \log r$。所以$\mathbb{R} \times S^{n-1}$的度量$dt^2 + ds^2$是平直度量乘以因子$e^{-2t}$，并且由@prop:rcur-conformal得$W = 0$。乘积$S^1 \times S^{n-1}$局部等距于$\mathbb{R} \times S^{n-1}$。

对$S^2 \times \mathbb{H}^2$，设$g_1$和$g_2$为各因子的度量，视为乘积上的形式。则$R = \frac{1}{2} g_1 \odot g_1 - \frac{1}{2} g_2 \odot g_2 = \frac{1}{2} (g_1 - g_2) \odot (g_1 + g_2)$。所以取$P = \frac{1}{2}(g_1 - g_2)$时有$R = P \odot g$，且$W = 0$。

对于$S^2 \times S^2$我们有$\operatorname{Ric} = g$，所以$P$是$g$的倍数。如果$W$是$0$，那么$K$将是常数。但它取值为$0$和$1$。
:::

::: solution exr:rcur-motions
1. 由$(z_0, \varphi_0)$作左平移是$(z, \varphi) \mapsto (e^{i\varphi_0} z + z_0, \varphi + \varphi_0)$。作为复数，$E_1 = e^{i\varphi}$和$E_2 = i e^{i\varphi}$，微分将它们乘以$e^{i\varphi_0}$。所以它们在像点变为相同的场，$E_3$也是如此。度量是$dx^2 + dy^2 + d\varphi^2$，因为$E_1, E_2$是旋转后的基。这是平坦的。
2. 有$[E_1, E_2] = 0$、$[E_3, E_1] = E_2$和$[E_2, E_3] = E_1$。对$e_1 = E_1$、$e_2 = \frac{1}{c} E_2$、$e_3 = E_3$，这分别为$[e_2, e_3] = \frac{1}{c} e_1$、$[e_3, e_1] = c \, e_2$、$[e_1, e_2] = 0$。用@exr:rcur-milnor的记号，有$\mu_1 = \frac{1}{2}(c - \frac{1}{c}) = -\mu_2$和$\mu_3 = \frac{1}{2}(c + \frac{1}{c})$。所以$\operatorname{Ric}$的矩阵是对角矩阵，对角元为$-\frac{1}{2}(c^2 - c^{-2})$、$\frac{1}{2}(c^2 - c^{-2})$、$-\frac{1}{2}(c - \frac{1}{c})^2$。度量仅在$c = 1$时平坦。
:::

::: solution exr:rcur-heisenberg
1. 设$\theta^3 = dz - \frac{1}{2}(x \, dy - y \, dx)$。在由$(a, b, c)$作左平移下，形式$dz$变为$dz + \frac{1}{2}(a \, dy - b \, dx)$，$\frac{1}{2}(x \, dy - y \, dx)$变为$\frac{1}{2}((a + x) dy - (b + y) dx)$。所以$\theta^3$不变，$dx$和$dy$也不变。与$dx, dy, \theta^3$对偶的标架是$E_1 = \partial_x - \frac{y}{2} \partial_z$、$E_2 = \partial_y + \frac{x}{2} \partial_z$、$E_3 = \partial_z$。它唯一的非零括号是$[E_1, E_2] = \frac{1}{2} \partial_z + \frac{1}{2} \partial_z = E_3$。
2. 这是@exr:rcur-milnor中取$\lambda_1 = \lambda_2 = 0$、$\lambda_3 = 1$的情形，其中$\mu_1 = \mu_2 = \frac{1}{2}$、 $\mu_3 = -\frac{1}{2}$。所以$K(E_1, E_2) = -\frac{3}{4}$且$K(E_1, E_3) = K(E_2, E_3) = \frac{1}{4}$。$\operatorname{Ric}$是对角矩阵，对角元为$-\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}$。两种符号都出现。
3. 在$(at, bt, 0)$处，速度为$a \partial_x + b \partial_y = aE_1 + bE_2$，因为含$\partial_z$的项相互抵消。由科祖尔公式，$\nabla_{E_1} E_1 = \nabla_{E_2} E_2 = 0$且$\nabla_{E_1} E_2 = \frac{1}{2} E_3 = -\nabla_{E_2} E_1$。所以$aE_1 + bE_2$沿自身的导数为$\frac{1}{2} ab E_3 - \frac{1}{2} ab E_3 = 0$。
:::

::: solution exr:rcur-flat-hypersurface
设$M \subseteq \mathbb{R}^{n+1}$是紧的，设$p \in M$是使$|x|$最大的点。则$p \ne 0$，因为$M$不止一个点。设$v \in T_pM$是单位向量，$\gamma$是$M$中的曲线，满足$\gamma(0) = p$、$\gamma'(0) = v$。函数$|\gamma|^2$在$0$处取得最大值。所以$\langle p, v \rangle = 0$，且$0 \ge \frac{1}{2} (|\gamma|^2)''(0) = |v|^2 + \langle \gamma''(0), p \rangle$。第一个等式说明$\nu = -p/|p|$是单位法向量。第二个等式说明$\langle \mathrm{II}(v, v), \nu \rangle \ge \frac{1}{|p|}$，因为$\langle \gamma''(0), \nu \rangle = \langle \mathrm{II}(v, v), \nu \rangle$。所以$S_\nu$在$p$处的所有特征值$\kappa_i$都是正的。由@eq:rcur-hypersurface得$K(e_1, e_2) = \kappa_1 \kappa_2 > 0$，且$M$不是平坦的。
:::

::: solution exr:rcur-warped-einstein
1. $f'^2 + kf^2$的导数是$2f'(f'' + kf) = 0$。由@eq:rcur-warped-ricci得$\operatorname{Ric}(\partial_r, \partial_r) = (n-1)k$和$\operatorname{Ric}(\partial_r, X) = 0$。在$TN$上得到
$$ \operatorname{Ric} = \big( (n-2)(f'^2 + kf^2) + kf^2 - (n-2) f'^2 \big) g_N = (n-1) k f^2 g_N . $$
所以 $\operatorname{Ric} = (n-1) k \, g$。
2. 取$n = 5$、$k = 1$和$f = \sin r$，其中$0 < r < \pi$。条件是$\operatorname{Ric}_N = 3 g_N$。乘积$N = S^2(\frac{1}{\sqrt{3}}) \times S^2(\frac{1}{\sqrt{3}})$满足该条件，因为每个因子的曲率都是$K = 3$。于是$\operatorname{Ric} = 4g$。由一个方向取自每个因子的平面，其截面曲率为$K_N = 0$，所以由@eq:rcur-warped知它有$K = -\cot^2 r \ne 1$。但包含$\partial_r$的平面有$K = 1$。
:::

::: solution exr:rcur-milnor
1. 对偶形式有 $d\theta^1 = -\lambda_1 \theta^2 \wedge \theta^3$ 和循环形式。我们有 $\mu_1 + \mu_2 = \lambda_3$，依此类推。形式 $\omega^1_2 = -\mu_3 \theta^3$、$\omega^2_3 = -\mu_1 \theta^1$、$\omega^3_1 = -\mu_2 \theta^2$ 满足第一个结构方程：
$$ -\omega^1_2 \wedge \theta^2 - \omega^1_3 \wedge \theta^3 = \mu_3 \, \theta^3 \wedge \theta^2 - \mu_2 \, \theta^2 \wedge \theta^3 = -\lambda_1 \, \theta^2 \wedge \theta^3 . $$
于是$\Omega^1_2 = d\omega^1_2 + \omega^1_3 \wedge \omega^3_2 = \mu_3 \lambda_3 \, \theta^1 \wedge \theta^2 + \mu_2 \mu_1 \, \theta^2 \wedge \theta^1$。所以$K(e_1, e_2) = \mu_3(\mu_1 + \mu_2) - \mu_1 \mu_2$。同样，$K(e_1, e_3) = \mu_2 (\mu_1 + \mu_3) - \mu_1 \mu_3$。三者之和为$\operatorname{Ric}(e_1, e_1) = 2\mu_2 \mu_3$。每个$\Omega^i_j$只含$\theta^i \wedge \theta^j$，所以当$i \ne j$时$\operatorname{Ric}(e_i, e_j) = 0$。
2. 这三个数的乘积是$8 (\mu_1 \mu_2 \mu_3)^2 \ge 0$。如果没有$\mu_i$等于$0$，那么有偶数个为负：$(+, +, +)$或$(+, -, -)$。如果只有$\mu_3 = 0$，那么$2\mu_1 \mu_2 \ne 0$，而另外两个为零。如果两个$\mu_i$都等于$0$，那么三个数都为零。
3. 两个$\mu_i$之和等于某个$\lambda_k > 0$，所以至多有一个$\mu_i$满足$\le 0$。若全为正，得到$(+, +, +)$，例如$\lambda = (1, 1, 1)$。若有一个为负，得到$(+, -, -)$，例如$\lambda = (1, 1, 3)$。若有一个为$0$，得到$(+, 0, 0)$，例如$\lambda = (1, 1, 2)$。其他两种情况不会出现。
4. $\mu = (1, -1, 0)$，所以$\lambda = (-1, 1, 0)$，得$(-, 0, 0)$。$\mu = (1, 0, 0)$，所以$\lambda = (0, 1, 1)$，得$(0, 0, 0)$。除顺序外，这就是@exr:rcur-motions的平直度量。雅可比恒等式对所有$\lambda_i$成立，因为$[[e_1, e_2], e_3] = \lambda_3 [e_3, e_3] = 0$及其循环形式也为零。
:::

::: solution exr:rcur-chern
1. 设$(f_1, f_2)$是$U \subseteq M$和$\beta = \langle \nabla f_1, f_2 \rangle$上的正向正交归一标架。如果$U$上的每个单位向量都是$e = \cos\psi \, f_1 + \sin\psi \, f_2$，那么$\pi^{-1}(U)$的坐标为$U$，夹角为$\psi$。沿曲线有$D_t e = (\psi' + \beta(\pi \circ e)') Je$。所以$\alpha = d\psi + \pi^* \beta$。这个结果是光滑的，且$d\alpha = \pi^* d\beta = -\pi^*(K \, dA)$，证明与@lem:rcur-index-sum相同。在纤维$\alpha = d\psi$上，积分$2\pi$。
2. 取$U$绕$p_j$若干圈，并设$C_r$是局部坐标系中绕$p_j$、半径为$r$的正向圆周。则$X^* \alpha = d(\psi \circ X) + \beta$。对所有足够小的$r$，第一项的积分是$2\pi$乘以$X$在$p_j$处的指标。当$C_r$上积分时，$\beta$的积分趋于$0$。
3. 设$M_r$为$M$去掉半径为$r$的开圆盘。由于$\pi \circ X$是恒等映射，有$d(X^* \alpha) = X^* d\alpha = -K \, dA$。由斯托克斯定理得$\int_{M_r} K \, dA = \sum_j \int_{C_r} X^* \alpha$，其中各圆周的定向与圆盘的定向一致。当$r \to 0$时，左边趋于$\int_M K \, dA$，右边趋于$2\pi \sum_j \operatorname{ind}_{p_j}(X)$。如果$X$是只有孤立零点的光滑向量场，就把这一结果用于$X/|X|$。
:::

::: solution exr:rcur-schwarzschild
1. 该程序计算出$\operatorname{scal} = 0$，精确到$10^{-12}$。对于单位向量，$\operatorname{Ric}$在$\partial_r$方向上的值为$-\frac{2}{r^3}$，在球面的切方向上为$\frac{1}{r^3}$。对于所有$m$，猜测值为$-\frac{2m}{r^3}$和$\frac{m}{r^3}$。
2. 设$\rho$为弧长，满足$d\rho = (1 - \frac{2m}{r})^{-1/2} dr$，并设$f(\rho) = r$。则$f' = (1 - \frac{2m}{r})^{1/2}$和$f'' = \frac{m}{r^2}$，因为$(f'^2)' = \frac{2m}{r^2} f'$。由@eq:rcur-warped取$K_N = 1$可得：含$\partial_\rho$的平面有$K = -\frac{m}{r^3}$，与球面相切的平面有$K = \frac{1 - f'^2}{f^2} = \frac{2m}{r^3}$。两和分别为$-\frac{2m}{r^3}$和$-\frac{m}{r^3} + \frac{2m}{r^3} = \frac{m}{r^3}$，且$\operatorname{scal} = 0$。
:::

::: solution exr:rcur-lean
@exr:rcur-pair-symmetry关于向量$y, z, x, w$的解，增加了四条性质 2 和八条性质 1。策略`linarith`能求出系数。

```lean
example {V : Type*} (R : V → V → V → V → ℝ)
    (h₁ : ∀ x y z w, R x y z w = -R y x z w) (h₂ : ∀ x y z w, R x y z w = -R x y w z)
    (h₃ : ∀ x y z w, R x y z w + R y z x w + R z x y w = 0) (x y z w : V) :
    R x y z w = R z w x y := by
  linarith [h₃ y z x w, h₃ z x w y, h₃ x w y z, h₃ w y z x, h₂ z x y w, h₂ x w y z,
    h₂ w y z x, h₂ y z x w, h₁ x y z w, h₂ y x z w, h₁ w z x y, h₂ z w x y]
```
:::
