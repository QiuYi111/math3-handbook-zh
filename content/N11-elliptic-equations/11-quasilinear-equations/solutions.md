---
title: 答案与解法
---

## 检验题的答案

::: answer chk:eql-opening
1. 我们把所有长度都除以$2$厘米。那么半径分别是$1$和$3$，最大高度是$2 \operatorname{arcosh} 3 = 3.525$厘米。
2. 长度为$c < 0$的薄膜向下垂：它是长度为$c > 0$的薄膜的$-u$。题目要求的是$h > 0$。
3. $|u'(1)| = \frac{c}{\sqrt{1 - c^2}} = 1$给出$c = \frac{1}{\sqrt2}$。
4. 对于$u = xy$，左边是$-2xy$，所以它不是解。对于$u = \arctan \frac yx$和$r^2 = x^2 + y^2$，我们有$u_x = - \frac{y}{r^2}$、$u_y = \frac{x}{r^2}$、$u_{xx} = -u_{yy} = \frac{2xy}{r^4}$和$u_{xy} = \frac{y^2 - x^2}{r^4}$。左边是$\frac{2xy}{r^8} \big( x^2 - y^2 + y^2 - x^2 \big) = 0$。这是一个解。它的图像是一段螺旋楼梯，即一个*螺旋面*的一部分。
:::

::: answer chk:eql-comparison
1. 我们把方程写成$|\nabla u|^2 \Delta u - \sum \partial_i u \, \partial_j u \, \partial_{ij} u = - \Delta u$。对于$tu$，薄膜方程的左边乘以$W^2$后是$t \, (1 - t^2) \, \Delta u$。所以$t = 0$和$t = \pm 1$总是允许的，而其他$t$只有在$u$也满足调和方程时才允许。函数$\arctan \frac yx$和仿射函数都属于这种情况。
2. $L = - \Delta$，因为$a_{ij}$的导数是$0$。
3. $b_k$含有$v$的二阶导数，这些导数在$\partial U$附近可能无界。如果梯度在那里无界，那么$L$在$U$上也不是一致椭圆的。
4. 不，由@thm:eql-comparison的第2部分可知。
:::

::: answer chk:eql-leray-schauder
1. 这一定界。方程$x = t(x + 1)$的解是$\frac{t}{1 - t}$，它在$t \to 1$时无界。该映射是连续的，并且直线上的有界集是相对紧的。
2. 如果$x = tT(x)$，那么$\lVert x \rVert \le \sup \lVert T \rVert$。这就是这个界。
3. 在第二种情形下，证明找到了一个满足$\lVert x \rVert = R$的解。对于$R = M$，这并不矛盾。
4. 在线性问题的定理@thm:esc-solvability和@thm:esc-higher中，以及在嵌入定理中。
:::

::: answer chk:eql-boundary-gradient
1. $K = |\nabla g|$，其中$l^+ = l^- = g$。
2. 不对。在一条直边的中点处，一个包含该集合且以该点在边界上的球必须与这条边相切。但这样一来，它就不能包含这条边的其余部分。对于半圆盘，这种情况出现在直径的中点。
3. 第一部分是任意点$x_0$处的定义。设$\nu$是半径为$R$的球在$x_0$处的外法向量。对于$R' > R$，以$x_0 - R' \nu$为球心、半径为$R'$的球包含它，且以$x_0$为边界点。
4. 不。在$x_0 = (0, 1)$处函数有角点，并且没有在$x_0$处取值相同、在圆上位于它上方的仿射函数（@exr:eql-slope-circle）。
:::

::: answer chk:eql-interior-gradient
1. $x \in V$，因为$x + \tau = y \in U$。
2. 平移后的函数$u_\tau$是系数为$a_{ij}(z + \tau, \nabla u_\tau)$的方程的解，因此不能与$u$比较。
3. $\nabla g = x + e_1$和$D^2 g = I$，所以$K = 2 + 1 = 3$。在球面上有$g = \frac12 + x_1$。这个仿射函数是解，其斜率为$1$。函数$g$在$U$内部对$K$很重要，而我们可以选择它。
4. 可以。解的平移仍是解。对于$m \ge 0$，函数$u + m$满足$Q(u + m) + (u + m) = m \ge 0$，而@eq:eql-linearized中的线性算子多出一项$w$，对此最大值原理仍然成立。因此$u_\tau \le u + K |\tau|$在$\partial V$上成立，再次推出$V$中也成立。
:::

::: answer chk:eql-gradient-holder
1. 他们需要系数的赫尔德范数$D^2 G(\nabla u)$。这是$\nabla u$的赫尔德范数的一个界，我们要找的就是它。
2. 对于数$a_0$和$a_1$，对于@thm:edg-holder中$v$的界，对于$P$、$F_k$和$z$的界，以及对于距离很大的点。
3. $\partial_n w$在平坦部分上不是$0$。用奇反射得到的函数在那里会出现跳跃。
4. 设$v = \partial_k u$。它在每个球$B_R$中满足方程@eq:eql-derivative，并且$|v| \le K$。由@eq:edg-holder可得$|v(x) - v(y)| \le CK \big( \frac{|x - y|}{R} \big)^\gamma$，其中$C$和$\gamma$不依赖于$R$。取$R \to \infty$，我们得到$v(x) = v(y)$。因此$\nabla u$是常数。
:::

::: answer chk:eql-existence
1. 第2步：内圆周上斜率的界。
2. 一般不是。只依赖于$x_1$的解是仿射函数，所以只有当$g$在圆周上是仿射函数时才会发生。
3. 该向量场的长度是$1$，其散度由@eq:eql-minimal-surface可知为$0$。在$u$的图像上，它是单位法向量，所以通过该图像的通量是$\mathcal{A}(u)$。由散度定理，通过$U \times \mathbb{R}$中与它具有相同边界曲线的任一曲面的通量是同一个数，且不超过该曲面的面积。如果曲面离开$U \times \mathbb{R}$，就把它投影到凸集$\bar U \times \mathbb{R}$上最近的点。这不会增大面积。
4. 不。在边$x = \frac\pi2$附近有$\tan^2 x \approx (\frac\pi2 - x)^{-2}$，而这个函数的积分是无穷大。
:::

::: answer chk:eql-nonconvex
1. 不。高度$1.8$确实会出现，而且它大于$\operatorname{arcosh} 3 = 1.763$。
2. 在点$x_1$处需要$u$的导数。所以$x_1$必须位于$U$内部，而$u$在$|x| = 1$时不必有导数。
3. $u = \frac{1}{|x|} - \frac1R$.
4. 这些点处的主曲率是$\frac1{\varrho_2}$，绕轴圆的曲率是$- \frac{1}{\varrho_1 - \varrho_2}$。当$\varrho_1 - \varrho_2 \ge \varrho_2$时，它们的和恰好是$\ge 0$。在其他点，第二个曲率更大。
:::

::: answer chk:eql-computing
1. 该仿射函数属于$V_g$，并且是离散调和的。所以$u_0$是解，第一次变化是$0$，两个算法都停止。
2. 该因子至多为$\frac{100}{101}$，而当$k = 231.4$时等于$\big( \frac{100}{101} \big)^k = \frac1{10}$。所以最多需要$232$步。
3. 由@eq:eql-area-falls可知，它在每个网格上和任意边界值下都不会增加。矩阵或右端项中的错误通常会破坏这一点。错误的边界值不会，所以需要用另一种检验。
4. 对于$h \le \operatorname{arcosh} 2 = 1.317$，薄膜在$\bar U$上存在且连续，在临界高度处也是。
:::

## 习题解答

::: solution exr:eql-constants
设$r = |p|$。矩阵$D^2 G(p)$的特征值是$(1 + r^2)^{-3/2}$和$(1 + r^2)^{-1/2}$（@ex:edg-area）。对于$r \le M$，最佳常数是$a_0 = (1 + M^2)^{-3/2}$和$a_1 = 1$。@eq:eql-minimal-surface-open中的矩阵的特征值是$\frac{1}{1 + r^2}$和$1$，所以$a_0 = \frac{1}{1 + M^2}$和$a_1 = 1$。对于$M = 1$，比值为$2.83$和$2$；对于$M = 3$，比值为$31.6$和$10$。

第二个矩阵是 $W \, D^2 G(\nabla u)$。因子 $W$ 在不同点处不同。在非散度型方程中，我们可以乘这样的因子，但在 $\operatorname{div}(A \nabla v) = 0$ 中不可以。
:::

::: solution exr:eql-linear
1. 一个仿射函数的二阶导数是 $0$。
2. $\sum a_{ij} \, \partial_{ij} u = 0$ 对每个正定矩阵 $(a_{ij})$ 成立。我们取 $I + s B$，其中对称矩阵为 $B$，$s$ 很小，再减去 $I$ 的方程。因此，$\sum b_{ij} \, \partial_{ij} u = 0$ 对每个对称 $B$ 成立，且 $D^2 u = 0$。由于 $U$ 是连通的，$u$ 是仿射的。
3. 这个方程是 $-a(u') \, u'' = 0$，其中 $a > 0$。所以 $u'' = 0$，且 $u$ 在每个区间上是仿射的。
:::

::: solution exr:eql-height
1. $10 \operatorname{arcosh} 1.5 = 9.62$ 厘米。
2. $\operatorname{arcosh} R \ge 2$表示$R \ge \cosh 2 = 3.762$。这个环的半径至少需要$37.63$厘米。
3. $h = \frac12 (\operatorname{arcosh} 4 - \operatorname{arcosh} 2) = 0.373$.
:::

::: solution exr:eql-shift
1. 没有界，因为 $x = \frac{t}{1 - t}$ 无界。没有不动点。
2. 设 $x = t (1 - x^3)$。若 $x < 0$，则右边为 $\ge 0$，矛盾。所以 $x \ge 0$ 且 $x \le t \le 1$。有界，不动点是方程 $x + x^3 = 1$ 的根 $0.682$。
3. 对于 $0 < t \le \frac12$，方程 $tx^2 - x + t = 0$ 的解为 $\frac{1 \pm \sqrt{1 - 4t^2}}{2t}$。当 $t \to 0$ 时，其中一个趋于无穷大。因此无界。没有不动点，因为 $x^2 - x + 1 > 0$。
4. 对于 $t = \frac12$，每个 $x$ 都是解。没有界，但 $x = 0$ 是不动点。所以这个界是充分条件，不是必要条件。
:::

::: solution exr:eql-annulus
对于 $0 < h \le \operatorname{arcosh} R$，取数 $c$，使得 @eq:eql-height 中的 $h(c) = h$ 成立。那么 @eq:eql-catenoid 是一张膜。它在 $U$ 上光滑，在 $\bar U$ 上连续；这对 $c = 1$ 也成立。对于 $h < 0$，取 $-u$；对于 $h = 0$，取 $u = 0$。

设 $h > \operatorname{arcosh} R$，并设 $u$ 是一张膜。由 @prop:eql-annulus 得，$u(x) \le \operatorname{arcosh} R - \operatorname{arcosh} |x|$ 在 $U$ 中成立。对于 $|x| \to 1$，这给出 $h \le \operatorname{arcosh} R$，矛盾。对于 $h < - \operatorname{arcosh} R$，我们使用 $-u$。

由 @cor:eql-unique 可知只有一张膜，所以它是径向的。若外圈导线的高度为 $h$，内圈导线的高度为 $0$，则 $u - h$ 是一张膜，高度分别为 $0$ 和 $-h$。条件相同。
:::

::: solution exr:eql-no-comparison
1. $\Delta u = - \frac n2$ 且 $|\nabla u|^2 = \frac{|x|^2}{4}$，所以 $u + |\nabla u|^2 = \frac n2 = - \Delta u$。在边界上 $|x|^2 = 2n$ 且 $u = 0$。另一个解是 $u = 0$。
2. 对于两个解，$w = u - v$ 满足 $-\Delta w - (\nabla u + \nabla v) \cdot \nabla w - w = 0$。$w$ 的系数是 $-1$；系数为负时，最大值原理可能失效。@def:eql-quasilinear 中的算子 $Q$ 不含 $u$ 本身。
3. 现在 $w$ 的系数是 $+1$。设 $-\Delta u + u - |\nabla u|^2 \le -\Delta v + v - |\nabla v|^2$，且在 $\partial U$ 上 $u \le v$。如果 $w$ 有正的最大值，它会在内部某点 $x_1$ 取到，此时 $\nabla w(x_1) = 0$ 且 $\Delta w(x_1) \le 0$。但在这里 $\Delta w \ge w > 0$。
:::

::: solution exr:eql-slope-circle
1. 设 $x, y \in \partial U$。函数 $l^+$ 在点 $y$ 给出 $g(x) - g(y) \le l^+(x) - l^+(y) \le K |x - y|$。我们交换 $x$ 和 $y$。
2. $\big| |x_1| - |y_1| \big| \le |x - y|$ 设 $x_0 = (0, 1)$ 和 $l^+(x) = \beta_1 x_1 + \beta_2 (x_2 - 1)$。在点 $x = (\sin s, \cos s)$ 处，条件给出 $|\sin s| \le \beta_1 \sin s - \beta_2 (1 - \cos s)$。两边除以 $|s|$，并让 $s \to 0$ 从两侧趋近。这得到 $1 \le \beta_1$ 和 $1 \le - \beta_1$，不可能。
3. 设 $x_0$ 是线段内一点。在线段上，$l^+ - l^-$ 是仿射函数，$\ge 0$，且在 $x_0$ 处 $0$。所以它在线段上为 $0$，且在那里 $g = l^+$。在正方形上，只有每条边上都是仿射的函数才满足该条件。所以对于正方形上的大多数光滑数据，@prop:eql-boundary-gradient 没有帮助。
:::

::: solution exr:eql-scherk
这里 $u_{xy} = 0$，方程是 $\frac{f''}{1 + (f')^2} = - \frac{g''}{1 + (g')^2}$。左边依赖于 $x$，右边依赖于 $y$，因此两者都等于常数 $a$。对于 $a = 0$，函数 $u$是仿射的。对于 $a \ne 0$，我们有 $(\arctan f')' = a$，所以 $f' = \tan(ax + b)$和$g' = - \tan(ay + b')$。因此
$$ u(x, y) = \frac1a \log \frac{\cos(ay + b')}{\cos(ax + b)} + b'' . $$
它存在于边长为$\frac{\pi}{|a|}$的开正方形内，其中两个余弦值均为正。

对于以 $0$ 为圆心、半径为 $\varrho$ 的圆盘，设 $b = b' = b'' = 0$ 和 $a = \frac1\varrho \arctan s$。则 $a \varrho < \frac\pi2$，且该圆盘位于正方形内。函数 $k(\tau) = \tan^2 (a \sqrt\tau)$ 是关于 $\tau$ 的幂级数，系数为 $\ge 0$ 和 $k(0) = 0$。因此它是凸函数，且 $|\nabla u|^2 = k(x^2) + k(y^2) \le k(x^2 + y^2) \le k(\varrho^2) = s^2$。在 $(\varrho, 0)$ 处取等号。对于另一个圆盘，我们将圆心移到 $0$，并相应取常数 $b$ 和 $b'$。
:::

::: solution exr:eql-first-variation
设 $p = \nabla u + s \nabla \varphi$ 和 $W = \sqrt{1 + |p|^2}$。被积函数关于 $s$ 光滑，其导数在有界区间上有界。因此可以在积分号下求导。

1. $a'(s) = \int_U \frac{p \cdot \nabla \varphi}{W} \, dx$，所以 $a'(0) = \int_U \frac{\nabla u \cdot \nabla \varphi}{\sqrt{1 + |\nabla u|^2}} \, dx$。对于 $u \in C^2(U)$，这是 $- \int_U \varphi \, \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} \, dx$。如果它对所有 $\varphi$ 都等于 $0$，那么 @eq:eql-minimal-surface 成立。
2. $a''(s) = \int_U \frac{W^2 |\nabla \varphi|^2 - (p \cdot \nabla \varphi)^2}{W^3} \, dx$。由于 $(p \cdot \nabla \varphi)^2 \le |p|^2 |\nabla \varphi|^2$ 且 $W^2 - |p|^2 = 1$，这至少是 $\int_U \frac{|\nabla \varphi|^2}{W^3} \, dx$。
3. 由泰勒公式，$a(1) - a(0) = a'(0) + \frac12 a''(s)$，其中 $s \in (0, 1)$；又 $a'(0) = 0$。在这里 $|p| \le M + 1$，所以 $W^{-3} \ge (1 + (M + 1)^2)^{-3/2}$。
:::

::: solution exr:eql-bounded-right
固定 $\gamma \in (0, 1)$ 和 $X = C^{1,\gamma}(\bar U)$。对于 $v \in X$，令 $Tv = u$ 是方程 $-\Delta u = f(\nabla v)$ 的解，并满足 $\partial U$ 上的 $u = 0$。由于 $f$ 光滑，$f(\nabla v) \in C^{0,\gamma}(\bar U)$，其范数在 $X$ 的有界集上有界。由 @thm:esc-solvability 可知 $u$ 存在，且 $T$ 把 $X$ 的有界集映到 $C^{2,\gamma}(\bar U)$ 的有界集。如 @thm:eql-reduction 的证明中所示，$T$ 连续，并把有界集映为相对紧集。

1. 设 $u = tTu$，其中 $t \in [0, 1]$。则 $-\Delta u = t f(\nabla u)$ 且 $|t f(\nabla u)| \le 1$。设 $p = \frac{n}{1 - \gamma}$。由 @thm:ecz-solvability 得 $\lVert u \rVert_{W^{2,p}(U)} \le C$，由 @thm:esm-embedding 得 $\lVert u \rVert_X \le M$。所以 $T$ 有不动点。
2. 设 $u$ 和 $v$ 是解，且 $w = u - v$。则 $-\Delta w = f(\nabla u) - f(\nabla v) = b \cdot \nabla w$，其中 $b = \int_0^1 \nabla f(\nabla v + s \nabla w) \, ds$。函数 $b$ 有界。由 @thm:emx-weak 应用于 $w$ 和 $-w$，得 $w = 0$。
3. 设 $u = tTu$ 和 $m = \max |\nabla u|$。则 $|t f(\nabla u)| \le C_0 (1 + m)^\beta$。如第一部分，$m \le \lVert u \rVert_X \le C (1 + m)^\beta$。对于 $\beta < 1$，这给出 $m$ 的界，进而得到 $\lVert u \rVert_X$。

对于 $\beta = 1$，论证需要 $C < 1$。$|p|^2$ 的增长在 @ex:eql-one-dimension 中远超其适用范围。
:::

::: solution exr:eql-one-plus
1. $\Delta w = e^u (\Delta u + |\nabla u|^2) = - w$。所以 $U$ 中的 $-\Delta w = w$，且在 $\partial U$ 上 $w = 1$，并有 $w > 0$。
2. 设$u \in C^2(\bar U)$为一个解，设$\varphi_1 > 0$为主特征函数。由格林公式
$$ \int_U w \varphi_1 \, dx = - \int_U \varphi_1 \Delta w \, dx = \lambda_1 \int_U w \varphi_1 \, dx + \int_{\partial U} \partial_\nu \varphi_1 \, dS . $$
由 @lem:emx-hopf 得 $\partial_\nu \varphi_1 < 0$，所以 $(\lambda_1 - 1) \int w \varphi_1 \, dx > 0$ 且 $\lambda_1 > 1$。现在设 $\lambda_1 > 1$。我们寻找 $w = 1 + z$，使得 $U$ 中 $-\Delta z - z = 1$，且在 $\partial U$ 上 $z = 0$。由于 $1$ 小于所有特征值，@thm:ewk-fredholm 给出一个解 $z \in H_0^1(U)$；由 @cor:edq-smooth 可知它在 $\bar U$ 上光滑。用 $z_- = \max(-z, 0)$ 作检验，得 $-\int |\nabla z_-|^2 + \int z_-^2 = \int z_- \ge 0$。但 $\int |\nabla z_-|^2 \ge \lambda_1 \int z_-^2$。所以 $z_- = 0$ 且 $w \ge 1$。函数 $u = \log w$ 是一个解。
3. 在 $\mathbb{R}^3$ 中，$\lambda_1 = \frac{\pi^2}{R^2}$，所以条件是 $R < \pi$。函数 $\frac{\sin r}{r}$ 满足 $-\Delta w = w$。因此 $u = \log \frac{R \sin r}{r \sin R}$。
4. 对于圆盘，$\lambda_1 = \frac{j_{0,1}^2}{R^2}$，其中 $j_{0,1} = 2.405$，所以 $R < 2.405$。对于长度为 $\ell$ 的区间，有 $\lambda_1 = \frac{\pi^2}{\ell^2}$ 和 $\ell < \pi$，如示例所示。
:::

::: solution exr:eql-curvature
1. 设 $\tau(s) = (- \sin s, \cos s)$。则 $x(\theta) - x(0) = \int_0^\theta \varrho(s) \, \tau(s) \, ds$，且 $\tau(s) \cdot e(\theta) = \sin(\theta - s)$。所以 $(x(\theta) - x(0)) \cdot e(\theta) = \int_0^\theta \varrho(s) \sin(\theta - s) \, ds$。
2. 我们旋转平面，使给定边界点为 $x(0)$，且 $\nu = e(0)$。设 $z = x(0) - R e(0)$。我们证明 $|x - z| \le R$ 对 $x \in U$ 成立。这意味着 $(x - z) \cdot e(\theta) \le R$ 对所有 $\theta \in [-\pi, \pi]$ 成立。固定 $\theta$ 时，$x \cdot e(\theta)$ 在凸集 $\bar U$ 上的最大值在 $x(\theta)$ 处取得。对于 $0 \le \theta \le \pi$，有 $\sin(\theta - s) \ge 0$ 和 $\varrho \le R$，所以
$$ (x(\theta) - z) \cdot e(\theta) = R \cos \theta + \int_0^\theta \varrho(s) \sin(\theta - s) \, ds \le R \cos \theta + R (1 - \cos \theta) = R . $$
对于$\theta < 0$，反射$\theta \to -\theta$结果相同。
3. $K = \sup |\nabla g| + \frac{1}{\kappa_{\min}} \sup |D^2 g|$.
4. 椭圆的曲率在$(0, \pm b)$处最小，值为$\frac{b}{a^2}$。因此$R = \frac{a^2}{b}$。这是最小的半径，因为一个包含$U$且在$(0, b)$处与其相切的球，其曲率不可能更大。对于$a = 2$和$b = 1$，我们有$R = 4$、$\sup |\nabla g| = 4$和$|D^2 g| = 2$。所以$K = 12$。对于单位圆盘，该上界为$4$。
:::

::: solution exr:eql-interior-bound
我们写作$u_i$、$u_{ij}$表示导数，并对出现两次的全部下标求和。

1. 我们对 $a_{ij} u_{ij} = 0$ 求导得到 $\partial_k$，乘以 $u_k$ 并求和：$a_{ij} u_k u_{ijk} = - u_k (\partial_k a_{ij}) u_{ij}$。由 $W W_i = u_k u_{ki}$ 和 $a_{ij} = \delta_{ij} - u_i u_j W^{-2}$ 计算
$$ u_k (\partial_k a_{ij}) u_{ij} = - 2 |\nabla W|^2 + 2 W^{-2} (\nabla u \cdot \nabla W)^2 = - 2 a_{ij} W_i W_j . $$
$W W_i = u_k u_{ki}$的导数是$W W_{ij} + W_i W_j = u_{kj} u_{ki} + u_k u_{kij}$。所以
$$ W a_{ij} W_{ij} = a_{ij} u_{ki} u_{kj} - a_{ij} W_i W_j + 2 a_{ij} W_i W_j = a_{ij} u_{ki} u_{kj} + a_{ij} W_i W_j . $$
设 $\nu_k = \frac{u_k}{W}$。则 $W_i = \nu_k u_{ki}$ 和 $|\nu| \le 1$。Cauchy-Schwarz 不等式对于内积 $a_{ij} \xi_i \zeta_j$ 给出 $a_{ij} W_i W_j \le a_{ij} u_{ki} u_{kj}$。这证明了第1部分。
2. 在$\eta W$的正最大值处，有$\eta W_i = - W \eta_i$，且
$$ 0 \ge a_{ij} (\eta W)_{ij} = W a_{ij} \eta_{ij} + 2 a_{ij} \eta_i W_j + \eta \, a_{ij} W_{ij} \ge W a_{ij} \eta_{ij} - \frac{2 \eta}{W} a_{ij} W_i W_j + \frac{2 \eta}{W} a_{ij} W_i W_j . $$
所以 $a_{ij} \eta_{ij} \le 0$。
3. 由于$\eta > 0$，在这一点附近也有$\varphi > 0$，以及$\eta_{ij} = \kappa e^{\kappa \varphi} (\varphi_{ij} + \kappa \varphi_i \varphi_j)$。由第2部分得$a_{ij} \varphi_{ij} + \kappa \, a_{ij} \varphi_i \varphi_j \le 0$。因为$a_{ij} u_{ij} = 0$，所以有$a_{ij} \varphi_{ij} = - \frac{2}{R^2} \sum a_{ii} \ge - \frac{2n}{R^2}$。进一步有$\varphi_i = - \frac{2 x_i}{R^2} - \frac{u_i}{2 u_0}$和$a_{ij} u_j = \frac{u_i}{W^2}$。我们忽略第一项的平方，得到
$$ a_{ij} \varphi_i \varphi_j \ge \frac{1}{4 u_0^2} \Big( 1 - \frac{1}{W^2} \Big) - \frac{2 |x| \, |\nabla u|}{u_0 R^2 W^2} \ge \frac{1}{4 u_0^2} \Big( 1 - \frac{1}{W^2} \Big) - \frac{2}{u_0 R W} . $$
假设 $W > W^*$。则第一项至少为 $\frac{1}{8 u_0^2}$，第二项至多为 $\frac{1}{16 u_0^2}$。所以 $\frac{\kappa}{16 u_0^2} \le \frac{2n}{R^2}$，即 $\kappa \le \frac{32 n u_0^2}{R^2}$。这与 $\kappa$的选取矛盾。
4. 首先，设$u$在$\bar B_R$上属于$C^3$类。则$\eta W$在$\bar B_R$上连续，在边界上属于$0$类，且取得正的最大值，因为$\varphi(0) = \frac12$。由$u > 0$，我们有$\varphi \le 1$。所以
$$ (e^{\kappa/2} - 1) \, W(0) \le \max \eta W \le (e^\kappa - 1) \, W^* , $$
并除以$e^{\kappa/2} - 1$。一般情形下，我们使用球$B_{R'}$，其中$R' < R$，并令$R' \to R$。当$s = \frac{u_0}{R}$时，该上界至多为$2 e^{1/2} e^{16 n s^2} (\sqrt2 + 32 s)$，且$32 s \le 32 e^{s^2}$。这就是@eq:eql-interior-bound，其中$C_2 = 16n + 1$。
:::

::: solution exr:eql-far-change
1. 设$\beta \in C^\infty(\mathbb{R})$，当$r \le K + 1$时$\beta(r) = 0$，当$K + 1 < r < K + 2$时$\beta'' > 0$，当$r \ge K + 2$时$\beta'' = 1$。设$H(p) = \beta(|p|)$。矩阵$D^2 H$的特征值为$\beta''(|p|)$和$\frac{\beta'(|p|)}{|p|}$。对$|p| \ge K + 2$，它们位于两个正数之间，并且处处为$\ge 0$。设$\chi \in C_c^\infty(\mathbb{R}^n)$，当$|p| \le K + 2$时$\chi = 1$，当$|p| \ge K + 3$时$\chi = 0$，并设$\tilde G = \chi G + c H$，其中$c > 0$。对$|p| \le K + 2$，有$D^2 \tilde G \ge D^2 G$，它在该处有正的下界。对$K + 2 \le |p| \le K + 3$，矩阵$D^2(\chi G)$有界，而对大的$c$，项$c D^2 H$更大。对$|p| \ge K + 3$，有$\tilde G = cH$。因此$\tilde G$满足@eq:edg-convex，并且对$|p| \le K + 1$有$\tilde G = G$。
2. 设$I(v) = \int_U \tilde G(\nabla v) \, dx$，设$m$为下确界。由@eq:edg-convex及泰勒公式可知，$I$有下界，且
$$ I \big( \tfrac{v + w}{2} \big) \le \tfrac12 I(v) + \tfrac12 I(w) - \frac{a_0}{8} \int_U |\nabla (v - w)|^2 \, dx . $$
左边至少为$m$。因此，对满足$I(v_j) \to m$的序列，其梯度在$L^2(U)$中构成柯西序列。由庞加莱不等式，$v_j - g$在$H_0^1(U)$中收敛。极限$u$是一个极小值点，因为$\tilde G$的增长至多像$|p|^2$，且$I$在$H^1(U)$上连续。它是$\operatorname{div} \nabla \tilde G(\nabla u) = 0$的弱解。由@thm:edg-smooth得$u \in C^\infty(U)$。
3. 设$l^+$属于$x_0$。我们有$0 \le (u - l^+)_+ \le (u - g)_+ + (g - l^+)_+$。右边的第一项由@prop:esb-zero-rules属于$H_0^1(U)$。第二项是利普希茨函数，且在$\partial U$上为$0$，因此由@prop:esb-zero-boundary属于$H_0^1(U)$。故$\varphi = (u - l^+)_+ \in H_0^1(U)$。$u$和$l^+$都是弱解。我们用$\varphi$检验两方程之差：
$$ 0 = \int_U \big( \nabla \tilde G(\nabla u) - \nabla \tilde G(\nabla l^+) \big) \cdot \nabla \varphi \, dx \ge a_0 \int_U |\nabla \varphi|^2 \, dx . $$
所以$\varphi = 0$和$u \le l^+$。同理，$u \ge l^-$。这就是要证明的结论。
4. 由第3部分的结论，$u$在$\bar U$上连续，且在$\partial U$上$u = g$。设$\tau \ne 0$，并设$V = \{ z \in U : z + \tau \in U \}$和$u_\tau(z) = u(z + \tau)$。如同证明@prop:eql-gradient-maximum时那样，$u_\tau \le u + K |\tau|$在$\partial V$上成立。这两个函数都是$V$中的光滑解，且在$\bar V$上连续。因此，取$\tilde G$代入@thm:eql-comparison就得到$V$中的不等式，且$u$是利普希茨函数，常数为$K$。故$|\nabla u| \le K$。又有$\nabla \tilde G = \nabla G$，且$u$解原方程。
:::

::: solution exr:eql-leray-schauder
1. 设 $(t_j, x_j) \in \Sigma$。由 @eq:eql-a-priori知 $x_j$有界，因此 $T(x_j)$的一个子列收敛。可假设 $t_j \to t$。则 $x_j = t_j T(x_j)$收敛于某 $x$，且 $x = tT(x)$，因为 $T$是连续的。
2. 在紧致度量空间中，一点的连通分支是包含该点的所有既开又闭集合的交集。设$S_0 = \{ (0, 0) \}$，它是唯一具有$t = 0$的点，设$S_1$为具有$t = 1$的点的集合。点$(0, 0)$的连通分支不与$S_1$相交。由紧致性可知，存在一个既开又闭的集合$\Sigma_0$，它包含$(0, 0)$且不与$S_1$相交。令$\Sigma_1$为其在$\Sigma$中的补集。
3. 若$S_1$为空，则与@thm:eql-leray-schauder矛盾。该映射将闭合、有界且凸集$[0, 1] \times D$映到自身，其中$D$是半径为$M + 1$的球。该映射连续，其像相对紧致。因此存在不动点：$t = \chi(t, x)$和$x = \rho(tT(x))$。若$\lVert tT(x) \rVert > M + 1$，则$x = s \, t \, T(x)$，且$s < 1$与$\lVert x \rVert = M + 1$，这与@eq:eql-a-priori矛盾。故$x = tT(x)$且$(t, x) \in \Sigma$。若$(t, x) \in \Sigma_0$，则$t = \chi = 1$。但$\Sigma_0$中不存在满足$t = 1$的点。若$(t, x) \in \Sigma_1$，则$t = \chi = 0$且$x = 0$。但$(0, 0) \in \Sigma_0$。
4. *集合$\Sigma$有一个连通分支，它含有$(0, 0)$，且含有一个满足$t = 1$的点。* 在@fig:eql-homotopy(a)中，它就是经过$(0, 0)$的曲线。在$t = 1$处的其他解（如果有的话）可以落在其他分支上。该论文用映射的度证明了更多：它对解进行带符号的计数，且这个计数不随$t$改变。
:::

::: solution exr:eql-serrin
1. 当$\kappa_i \ge 0$时，以及当$\kappa_i < 0$时，都有$\frac{\kappa_i}{1 - \kappa_i d} \ge \kappa_i$。所以$\Delta d \le - \sum \kappa_i \le 0$，因为该和是平均曲率的$n - 1$倍。
2. 设 $q = \psi'(d) \ge 1$。则 $\nabla v = \nabla g + q \nabla d$ 和 $D^2 v = D^2 g + q D^2 d + \psi'' \, \nabla d \, (\nabla d)^{\mathsf T}$。由 $|\nabla d| = 1$ 得 $D^2 d \, \nabla d = 0$。我们考察 $D^2 v$ 的三个部分。
   带有$\psi''$的部分得到$\psi'' \big( 1 + |\nabla v|^2 - (\nabla v \cdot \nabla d)^2 \big) \le \psi''$，因为$\psi'' \le 0$。
   - 含$q D^2 d$的项给出$q (1 + |\nabla v|^2) \, \Delta d - q \, D^2 d \, \nabla v \cdot \nabla v$。第一项由第1部分得$\le 0$。在第二项中，$D^2 d \, \nabla v \cdot \nabla v = D^2 d \, \nabla g \cdot \nabla g$有界。因此总和至多为$Cq$。
   - 含$D^2 g$的项至多给出$C (1 + |\nabla v|^2) \le C (1 + q)^2$。

   由于$q \ge 1$，该和至多为$\psi'' + C_1 q^2$。
3. 设$\psi(d) = \frac{1}{C_1} \log(1 + md)$，其中可设$C_1 \ge 1$。则$\psi'' = - C_1 (\psi')^2$。选取$\mu$，使$\log(1 + \mu) \ge 2 C_1 \max |g|$，并令$\delta = \frac \mu m$。则$\psi(\delta) \ge 2 \max |g|$。在$[0, \delta]$上，有$\psi' \ge \frac{m}{C_1 (1 + \mu)}$。它$\ge 1$，且当$m$足够大时$\delta \le \delta_0$。
4. 设$u \in C^2(\bar U)$，它是满足$u = tg$且在$\partial U$上成立的解，并用$tg$代替上面的$g$。同一个$\psi$适用于所有$t \in [0, 1]$。在$\{ d < \delta \}$上，第2部分说$Qv \ge 0 = Qu$。对$d = 0$，有$v = u$；对$d = \delta$，有$v \ge tg + 2 \max |g| \ge \max |g| \ge u$。由@thm:eql-comparison，对$d \le \delta$有$u \le v$。因此，对满足$x_0 \in \partial U$和$d(x) \le \delta$的情形有$u(x) - u(x_0) \le K |x - x_0|$，其中常数$K$依赖于$\frac{m}{C_1}$以及$g$的利普希茨常数。对$d(x) > \delta$，左边至多为$2 \max |g|$和$|x - x_0| > \delta$。对$-u$同样处理。@prop:eql-gradient-maximum没有用到$U$是凸的这一性质。它给出$U$中的$|\nabla u| \le K$。然后由@thm:eql-gradient-holder和@thm:eql-reduction得到解，如同证明@thm:eql-minimal-surface时那样。
:::

::: solution exr:eql-critical
每个网格在中心周围有$32$步。表中给出最内层三角形在内环最高点处的斜率，该内环的高度为$h_0$。对于倾斜的环，$h_0 = \frac32 h$。

| $h_0$ | 水准：$16$、$32$、$64$ | 商 | 倾斜：$16$、$32$、$64$ | 商 |
|--:|:--|--:|:--|--:|
| $1.2$ | $1.46$, $1.61$, $1.70$ | $1.06$ | $1.70$, $1.96$, $2.14$ | $1.09$ |
| $1.5$ | $2.34$, $2.85$, $3.29$ | $1.15$ | $2.73$, $3.55$, $4.44$ | $1.25$ |
| $1.7$ | $3.24$, $4.45$, $6.00$ | $1.35$ | $3.69$, $5.35$, $7.78$ | $1.45$ |
| $1.8$ | $3.80$, $5.56$, $8.23$ | $1.48$ | $4.25$, $6.48$, $10.07$ | $1.55$ |
| $2.0$ | $5.08$, $8.24$, $13.84$ | $1.68$ | $5.50$, $9.05$, $15.41$ | $1.70$ |
| $2.4$ | $8.01$, $14.32$, $26.30$ | $1.84$ | $8.31$, $14.85$, $27.27$ | $1.84$ |

商是$64$步的斜率除以$32$步的斜率。

1. 在临界高度以下，坡度有极限，商趋于$1$。在临界高度以上，存在跃迁，商趋于$2$。在临界高度处，$u$接近环状结构像$\sqrt{2(r - 1)}$，因此在长度为$\delta$的台阶上的坡度大小为$\delta^{-1/2}$，商为$\sqrt2 = 1.414$。数值在$1.414$处经过$h = 1.75$。精确值为$\operatorname{arcosh} 3 = 1.763$。
2. 由@prop:eql-annulus可知，不存在满足$\frac32 h > \operatorname{arcosh} 3$的薄膜，即$h > 1.175$时不存在薄膜。商在$h_0 = 1.66$时已经超过$1.414$，或在$h = 1.11$时。因此该命题是一个安全的界，但对倾斜的环来说似乎并不最优。在三个网格上的计算不能证明这一点。
:::

::: solution exr:eql-lean-catenary
导数是 $r'(s) = \sinh \frac sc$，且 $1 + \sinh^2 = \cosh^2$。由于 $\cosh > 0$，根是 $\cosh \frac sc$。

```lean
import Mathlib

open Real

/-- The derivative of the catenary `s ↦ c * cosh (s / c)` is `sinh (s / c)`. -/
theorem catenary_hasDerivAt {c : ℝ} (hc : 0 < c) (s : ℝ) :
    HasDerivAt (fun s => c * cosh (s / c)) (sinh (s / c)) s := by
  have h := (((hasDerivAt_id' s).div_const c).cosh).const_mul c
  have e : c * (sinh (s / c) * (1 / c)) = sinh (s / c) := by
    have := hc.ne'
    field_simp
  rw [e] at h
  exact h

/-- The first integral of the catenary. -/
theorem catenary_first_integral {c : ℝ} (hc : 0 < c) (s : ℝ) :
    c * cosh (s / c) / √(1 + deriv (fun s => c * cosh (s / c)) s ^ 2) = c := by
  rw [(catenary_hasDerivAt hc s).deriv]
  have h : 1 + sinh (s / c) ^ 2 = cosh (s / c) ^ 2 := by
    rw [cosh_sq]; ring
  rw [h, sqrt_sq (cosh_pos _).le]
  have := (cosh_pos (s / c)).ne'
  field_simp
```
:::
