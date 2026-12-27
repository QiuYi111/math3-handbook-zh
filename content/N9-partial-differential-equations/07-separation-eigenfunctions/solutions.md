---
title: 答案与解法
---

## 自我检查

::: answer chk:psv-rod
1. $X T' = X'' T - XT$给出$X = \sin kx$和$T' = -(k^2 + 1) T$。因此，这些乘积为$e^{-(k^2 + 1)t} \sin kx$、$k \ge 1$，至多相差一个因子。
2. 时间 $4\tau$。函数 $u(\frac x2, \frac t4)$ 是较长杆上的方程的解。
3. 在第二部分中：奇延拓 $G$ 只在这些值处连续，而费耶尔定理需要连续的 $G$ 才能保证一致收敛。
4. 不对。角点条件 $g'' = 0$ 不成立，因为两端都有 $g'' = -2$。
:::

::: answer chk:psv-rectangles
1. $50$，其中 $(m, k) = (1, 7)$、$(5, 5)$ 和 $(7, 1)$。没有更小的数能以三种顺序写成两个正平方数之和。
2. 特征值是 $\pi^2 \big( \frac{m^2}{4} + k^2 \big)$。前三个分别是 $\frac{5\pi^2}{4} = 12.34$、$2\pi^2 = 19.74$ 和 $\frac{13\pi^2}{4} = 32.08$。
3. 对每个 $p$，都可去掉一个由点 $x_n$ 组成的零测集。可数个零测集的并仍是零测集。
:::

::: answer chk:psv-disc
1. $\frac{j_{m,k}^2}{4}$ 给出 $1.4458$（单重）、$3.6705$（二重）和 $6.5937$（二重）。
2. 该方程对每个$\lambda$有两个独立解，它们的组合在$r = 1$处为$0$。因此，在没有条件的情况下，每一个$\lambda$都是允许的。证明在第3步中使用该条件，以排除$f_2$。
3. 系数是 $\int_0^1 J_0(jr) \, r \, dr = \frac{J_1(j)}{j}$ 除以 $\frac12 J_1(j)^2$。所以在 $L^2$ 中，$1 = \sum_k \frac{2}{j_{0,k} J_1(j_{0,k})} J_0(j_{0,k} r)$ 成立。
4. 频率与 $\frac1a$ 成正比。所以它们是 $50$ Hz 和 $1.5933 \cdot 50 = 79.7$ Hz。
:::

::: answer chk:psv-sphere
1. $1 + 3 + 5 + 7 = 16$.
2. $x_3^2 = \frac13 + \big( x_3^2 - \frac13 \big)$。在 $S$ 上，第二部分是 $\frac13 (2x_3^2 - x_1^2 - x_2^2)$，次数为 $2$。
3. 多项式$x_1 x_2$是调和的，所以$u(x) = x_1 x_2$。
4. 函数 $g - \frac12$ 关于高度是奇函数，而 $P_l$ 当 $l$ 为偶数时是偶函数。所以乘积的积分是 $0$。
:::

::: answer chk:psv-general
1. 不对。由@eq:psv-gradient]，它的梯度为 $0$，所以 $D(u, u) = 0$，与 @eq:psv-poincare 矛盾。
2. 只对平移成立。函数 $R^{1 - n/2} v(x/R)$ 都有相同的 $D$，它们的范数增长约为 $R$。同一函数的平移副本在尾部没有共同的界。
3. $\lambda_1 = \lambda_2 = j_{0,1}^2 = 5.7832$，每个圆盘一个。所以 @prop:psv-first 需要集合连通。
4. 它是调和的。所以韦伊引理、平均值性质和强最大值原理都适用于它。
:::

::: answer chk:psv-evolution
1. 第一个 $c_k \ne 0$ 的项。
2. 是。当 $g = \varphi_1$ 时取等号。
3. 当 $\tau = 0$ 时，因子 $\lambda_k^{2j} e^{2\varepsilon\sqrt{\lambda_k}}$ 无界。初始函数 $g$ 不必光滑。
:::

::: answer chk:psv-minmax
1. $\frac{2\pi^2}{4} = 4.93 \le \lambda_1 \le \frac{5\pi^2}{4} = 12.34$.
2. 由 $\varphi_i$ 张成的空间在 $i$ 很大时，其最小值也很大，所以在 $E$ 上取最小值的最大值会是 $\infty$。
3. 不，每个商都至少为 $\lambda_1$。下界可以来自更大的集合，也可以来自庞加莱不等式。
:::

::: answer chk:psv-weyl
1. $\frac{\omega_3^2}{(2\pi)^3} \lambda^{3/2} = \frac{2}{9\pi} \lambda^{3/2} \approx 0.0707 \, \lambda^{3/2}$.
2. 函数 $u$ 在外部立方体的侧面上不必为 $0$。分部积分@eq:psv-by-parts中正弦在 $\nabla u$ 的一侧，所以没有边界项，并由此得到 $u$ 的余弦系数。
3. 在第4步中，当 $|\overline U| = |U|$ 时。
4. 首先 $\lambda \to \infty$。固定 $\lambda$，当 $a$ 很小时，没有立方体的特征值低于 $\lambda$，下界是 $0$。
:::

::: answer chk:psv-computing
1. $0.16^s \le 10^{-6}$对$s \ge 7.54$成立，因此有$8$步。
2. $\frac{4 \cdot 19.69866 - 19.57739}{3} = 19.73908$，与 $2\pi^2 = 19.73921$ 对照。
:::

## 练习题

::: solution exr:psv-rod-two
初始值是若干波的有限和，所以 $u = e^{-t} \sin x + 3 e^{-4t} \sin 2x$。大小之比为 $3e^{-3t}$。当 $t = \frac13 \ln 300 = 1.901$ 时为 $0.01$。
:::

::: solution exr:psv-square-five
特征值是 $\pi^2 (m^2 + k^2)$。各项之和为 $2$、$5$、$8$、$10$、$13$，其重数分别为 $1$、$2$、$1$、$2$、$2$，来自 $(1,1)$；$(1,2)$、$(2,1)$；$(2,2)$；$(1,3)$、$(3,1)$；$(2,3)$、$(3,2)$。取值为 $19.74$、$49.35$、$78.96$、$98.70$、$128.30$。它们都是，因为 $(1, 4)$得出 $17$，而 $(3, 3)$得出 $18$。
:::

::: solution exr:psv-disc-data
我们有$\cos^2\theta = \frac12 + \frac12 \cos 2\theta$，所以$u = \frac12 + \frac12 r^2 \cos 2\theta = \frac12 (1 + x^2 - y^2)$。

设$a_m = \frac1\pi \int_0^{2\pi} g \cos m\theta \, d\theta$和$b_m = \frac1\pi \int_0^{2\pi} g \sin m\theta \, d\theta$。解为
$$ u = \frac{a_0}{2} + \sum_{m=1}^\infty r^m (a_m \cos m\theta + b_m \sin m\theta) . $$
系数至多为 $2 \max |g|$，因此当 $r \le \rho < 1$ 时，级数及其逐项求导得到的级数按 $\sum m^j \rho^m$ 的方式收敛，且 $u$ 是调和函数。代入积分，并对几何级数 $1 + 2 \sum r^m \cos m(\theta - \varphi) = \frac{1 - r^2}{1 - 2r\cos(\theta - \varphi) + r^2}$ 求和。这是泊松公式，所以 @thm:pgn-dirichlet-ball 给出边界值。
:::

::: solution exr:psv-p2
由$P_2(c) = \frac12 (3c^2 - 1)$得$r^2 P_2 = \frac12 (3z^2 - r^2) = \frac12 (2z^2 - x^2 - y^2)$。拉普拉斯算子是$\frac12 (4 - 2 - 2) = 0$。由$P_3(c) = \frac12 (5c^3 - 3c)$得$r^3 P_3 = \frac12 (5z^3 - 3z r^2) = \frac12 (2z^3 - 3zx^2 - 3zy^2)$。

在球面上 $z^2 = \frac13 + \frac23 P_2$。所以 $u = \frac13 + \frac23 r^2 P_2 = \frac13 + z^2 - \frac{r^2}{3}$。
:::

::: solution exr:psv-insulated
设$G$是$g$的偶延拓，周期为$2L$。它连续。设$a_k = \frac2L \int_0^L g \cos \frac{k\pi x}{L} \, dx$和
$$ u(x, t) = \frac{a_0}{2} + \sum_{k=1}^\infty a_k e^{-(k\pi/L)^2 t} \cos \frac{k\pi x}{L} \quad (t > 0) , \qquad u(x, 0) = g(x) . $$
对于$t \ge \tau > 0$所有导出级数均一致收敛，如同@thm:psv-rod的第一部分所述。所以$u_t = u_{xx}$，且在两端$u_x = 0$，因为每个正弦函数在这些位置都是$0$。

*在 $t = 0$ 处的连续性。* 设 $G_N$ 是 $G$ 的 Fejér 平均，它们是余弦的有限和；再设 $v_N$ 是加上因子 $e^{-(k\pi/L)^2 t}$ 后的相同和式。由 @ex:pht-gaussian，$v_N(\cdot, t) = K_t * G_N$。该核是正的，其积分为 $1$，所以对所有 $x$ 和 $t \ge 0$ 都有 $|v_N - v_M| \le \max |G_N - G_M|$。按 Fejér 定理，右端趋于 $0$。所以 $v_N$ 一致收敛到一个连续函数，它在 $t = 0$ 处等于 $g$，对 $t > 0$ 有 $u$，正如定理所述。

*极限。* 这里 $\frac{a_0}{2} = \frac1L \int_0^L g \, dx$ 是平均值。利用 $\kappa = \frac\pi L$、$|a_k| \le 2 \max |g|$ 和 $t \ge 1$，我们有
$$ \Big| u - \frac{a_0}{2} \Big| \le e^{-\kappa^2 t} \cdot 2 \max |g| \sum_{k=1}^\infty e^{-(k^2 - 1)\kappa^2} . $$
所以速率是$\big( \frac\pi L \big)^2$。总热量$\int_0^L u \, dx$保持不变。
:::

::: solution exr:psv-rectangle-ab
由 @eq:psv-box 和 @prop:psv-rectangle 可知，特征值为 $\pi^2 \big( \frac{m^2}{a^2} + \frac{k^2}{b^2} \big)$，其中 $m, k \ge 1$。当 $ab = 1$ 时，有 $\lambda_1 = \pi^2 \big( \frac{1}{a^2} + \frac{1}{b^2} \big) \ge \frac{2\pi^2}{ab} = 2\pi^2$，等号成立当且仅当 $a = b$。因此，正方形有最小的 $\lambda_1$。

下一个特征值由 $(2, 1)$ 或 $(1, 2)$ 给出。前者给出 $\frac{4}{a^2} + \frac{1}{b^2}$，它至多为 $\frac{1}{a^2} + \frac{4}{b^2}$，因为 $a \ge b$。两者仅在 $a = b$ 时相等。当 $a > b$ 时，值 $\lambda_2$ 只属于 $(2, 1)$，因为 $(3, 1)$ 给出的值更大。所以 $\lambda_2$ 恰好只在正方形时为二重特征值。

当 $a > b$ 时，第三个值是 $(3, 1)$ 或 $(1, 2)$。恰好当 $\frac{8}{a^2} < \frac{3}{b^2}$（即 $\frac ab > \sqrt{8/3} = 1.633$）时，有 $\frac{9}{a^2} + \frac{1}{b^2} < \frac{1}{a^2} + \frac{4}{b^2}$。此时它是 $(3, 1)$。当 $\frac ab < 1.633$ 时，它是 $(1, 2)$；在极限情形下 $\lambda_3 = \lambda_4$ 同时取到两者。
:::

::: solution exr:psv-ball
对 $r$ 的函数有 @eq:psv-axial 给出 $\Delta u = u_{rr} + \frac2r u_r = \frac1r (ru)_{rr}$。这里 $ru = \sin \pi r$，所以当 $r > 0$ 时 $\Delta u = -\pi^2 u$ 成立。该函数是 $r^2$ 的幂级数，因此是光滑的，方程在 $0$ 处也成立。当 $r = 1$ 时它为 $0$。由 @prop:psv-classical 可知，$\pi^2$ 是狄利克雷特征值。

对于$r < 1$函数为正。由@prop:psv-first可知，对于任何其他特征值$\lambda_1$，其特征函数既取正值也取负值。因此$\pi^2 = \lambda_1$。
:::

::: solution exr:psv-plucked
在每一半上作两次分部积分，得到 $a_k = \frac{8h}{k^2\pi^2} \sin \frac{k\pi}{2}$ 和 $b_k = 0$。所以 $u = \sum a_k \cos \omega_k t \, \sin \frac{k\pi x}{L}$ 成立。由于 $\sum |a_k| < \infty$，它在 $[0, L] \times \mathbb{R}$ 上一致收敛，且 $\sum a_k \sin \frac{k\pi x}{L}$ 是 $g$ 的奇延拓 $G$。由 $2 \sin A \cos B$ 的公式得到 $u = \frac12 (G(x + ct) + G(x - ct))$。

函数$G$在点$\frac L2 + iL$、$i \in \mathbb{Z}$处有角点，在它们之间是线性的。因此$u$在$(x, t)$上是线性的，除了在直线$x \pm ct = \frac L2 + iL$上。在这些线上它不可导。弦的形状如同多边形：中间部分平坦，并向下移动。

部分和$u_N$是光滑解，并且一致收敛到$u$。对于$\psi \in C_c^\infty((0, L) \times \mathbb{R})$，进行两次分部积分得到$\iint u_N (\psi_{tt} - c^2 \psi_{xx}) \, dx \, dt = 0$，由一致收敛性可知同样成立于$u$。因此$u$在积分形式下满足方程，其中导数作用于检验函数上。
:::

::: solution exr:psv-trial-square
设 $p(x) = x(1 - x)$。则 $\int_0^1 p^2 = \frac{1}{30}$，且 $\int_0^1 p'^2 = \int_0^1 (1 - 2x)^2 = \frac13$。取 $u = p(x)p(y)$ 时，得到 $D(u, u) = 2 \cdot \frac13 \cdot \frac{1}{30}$ 和 $\lVert u \rVert^2 = \frac{1}{30^2}$。商是 $20$，与 $2\pi^2 = 19.739$ 相比，偏大了 $1.3$%。由 $2\pi^2 \le 20$ 推出 $\pi \le \sqrt{10} = 3.1623$。
:::

::: solution exr:psv-poincare
旋转并平移坐标，使得 $0 < x_1 < d$ 落在 $U$ 上。设 $v \in C_c^\infty(U)$，并令其在外部为 $0$。固定 $x_2, \dots, x_n$，令 $w(s) = v(s, x_2, \dots, x_n)$ 定义在 $[0, d]$ 上。该函数光滑，并且在两端附近都满足 $0$。设 $b_k$ 是它的正弦系数。分部积分表明，$w'$ 的余弦系数为 $\frac{k\pi}{d} b_k$，其平均值为 $0$。对两个系统应用帕塞瓦尔恒等式，其中 @prop:psv-rectangle 由 $n = 1$ 给出，得到
$$ \int_0^d w'^2 \, ds = \frac d2 \sum_{k=1}^\infty \Big( \frac{k\pi}{d} \Big)^2 b_k^2 \ge \Big( \frac\pi d \Big)^2 \frac d2 \sum_{k=1}^\infty b_k^2 = \Big( \frac\pi d \Big)^2 \int_0^d w^2 \, ds . $$
对其他变量积分。得到$\int v^2 \le \big( \frac d\pi \big)^2 \int (\partial_1 v)^2 \le \big( \frac d\pi \big)^2 D(v, v)$。对于$u \in V(U)$，取$v_j \to u$如@def:psv-energy所示。两边均收敛，因此@eq:psv-poincare成立。

*希尔伯特空间。* 集合 $V(U)$ 是向量空间，$D$ 是双线性且对称的，由不等式 $D(u, u) = 0$ 推出 $u = 0$。设 $(u_j)$ 是关于 $D$ 的柯西序列。由该不等式，它也是 $L^2(U)$ 中的柯西序列。所以存在 $u$ 和 $F$，使得在 $L^2(U)$ 中有 $u_j \to u$ 和 $\nabla u_j \to F$。对每个 $j$，选取检验函数 $v_j$，使 $\lVert v_j - u_j \rVert + \lVert \nabla v_j - \nabla u_j \rVert \le \frac1j$。于是 $v_j \to u$ 和 $\nabla v_j \to F$。所以 $u \in V(U)$，$\nabla u = F$，且 $D(u_j - u, u_j - u) \to 0$。
:::

::: solution exr:psv-dimension
*第一部分.* 对于次数为$l$的单项式，$[x^\alpha, x^\beta]$是$\alpha_1! \, \alpha_2! \, \alpha_3!$当$\alpha = \beta$成立，否则是$0$。因此，$[p, q]$是$\mathcal{P}_l$上的一个内积，以单项式为正交基。属于$r^2 s$的算子是$s(\partial) \Delta$，所以对$s \in \mathcal{P}_{l-2}$和$q \in \mathcal{P}_l$有$[r^2 s, q] = [s, \Delta q]$。因此，$q$与$r^2 \mathcal{P}_{l-2}$正交当且仅当$\Delta q \in \mathcal{P}_{l-2}$与$\mathcal{P}_{l-2}$中的每一个都正交，即$\Delta q = 0$。所以$\mathcal{H}_l$是$r^2 \mathcal{P}_{l-2}$的正交补空间，每个$p$恰好有一个形式$q + r^2 s$。

空间 $\mathcal{P}_l$ 的维数是 $\frac{(l+1)(l+2)}{2}$，且 $s \mapsto r^2 s$ 是单射。因此 $\dim \mathcal{H}_l = \frac{(l+1)(l+2)}{2} - \frac{(l-1)l}{2} = 2l + 1$。这对 $l = 0$ 和 $l = 1$ 也成立。

*第二部分.* 这里 $Y = r^{-l} p$。我们有 $\Delta r^{-l} = l(l-1) r^{-l-2}$ 和 $\nabla r^{-l} = -l r^{-l-2} x$，以及 $x \cdot \nabla p = lp$，由欧拉恒等式得出。结合 $\Delta p = 0$，可得
$$ \Delta Y = \big( l(l-1) - 2l^2 \big) r^{-l-2} p = -l(l+1) \, r^{-2} Y . $$
在$S$上我们有$r = 1$。

*第三部分。* 设 $p \in \mathcal{H}_l$，$q \in \mathcal{H}_k$。在 $S$ 上，沿法向的导数为 $x \cdot \nabla p = lp$，且当 $q$ 时 $kq$ 成立。在单位球上由 @eq:pgn-green-second 得 $0 = \int_S (p \cdot kq - q \cdot lp) \, dS = (k - l) \int_S pq \, dS$。所以当 $k \ne l$ 时，积分等于 $0$。
:::

::: solution exr:psv-addition
*情形 $l = 1$。* 由对称性，当 $i \ne j$ 时 $\int_S x_i x_j \, dS = 0$，且 $\int_S x_i^2 \, dS = \frac13 \int_S 1 \, dS = \frac{4\pi}{3}$。所以函数 $\sqrt{3/(4\pi)} \, x_i$ 构成一组正交归一基。其和为 $\frac{3}{4\pi} \, \omega \cdot y$，且 $P_1(c) = c$。由这组基经一个正交矩阵变换，可得到另一组正交归一基，和不变。

*所有 $l$。* 固定 $\omega \in S$。对 $S$ 上每个连续函数 $g$，$g$ 到 $l$ 次调和函数的投影在 $\omega$ 处的值为
$$ \int_S \Big( \sum_j Y_j(\omega) Y_j(y) \Big) g(y) \, dS(y) = \int_S \frac{2l+1}{4\pi} P_l(\omega \cdot y) \, g(y) \, dS(y) . $$
左边是正交归一基下的展开，右边是 @eq:psv-laplace-series。设 $g$ 为两个核之差，它关于 $y$ 连续。则 $\int_S g^2 \, dS = 0$，所以 $g = 0$。
:::

::: solution exr:psv-monotone
*第一部分。* $U$ 上的检验函数经 $0$ 延拓后，是 $U'$ 上的检验函数。按 @def:psv-energy 取 $v_j \to u$。延拓后的 $v_j$ 及其梯度在 $L^2(U')$ 中收敛到延拓后的 $u$ 和 $\nabla u$。所以 $u \in V(U')$，其中 $D(u, u)$ 和 $\lVert u \rVert$ 不变。因此，$V(U)$ 的每个子空间 $E$ 也是 $V(U')$ 的子空间，而 $U'$ 在 @eq:psv-minmax 中的最小值是在更大的函数族上取的。

*第二部分。* 设 $E_i$ 是 $U_i$ 的特征函数在特征值 $\le \lambda$ 处的张成空间，并用 $0$ 延拓。其维数为 $N_{U_i}(\lambda)$。不同 $E_i$ 中的函数不可能仅在互不相交的集合上非 $0$。所以和 $E = E_1 + \dots + E_p$ 是直和，且对 $u = \sum u_i$
$$ D(u, u) = \sum_{i=1}^p D(u_i, u_i) \le \lambda \sum_{i=1}^p \lVert u_i \rVert^2 = \lambda \lVert u \rVert^2 . $$
所以$V(U)$有一个维度为$\sum N_{U_i}(\lambda)$的子空间，使得$D(u, u) \le \lambda \lVert u \rVert^2$成立。由@thm:psv-minmax可知，$N_U(\lambda)$至少为这个数值。

*绝缘边。* 正方形的第二个特征值是$\pi^2$。取一个沿对角线的矩形，长为$1.3$、宽为$0.1$，与正方形同中心。它能装进去，因为$1.3 + 0.1 < \sqrt2$。它的特征值是$\pi^2 \big( \frac{m^2}{1.69} + 100 k^2 \big)$，其中$m, k \ge 0$。第二个特征值是$\frac{\pi^2}{1.69} = 5.84 < \pi^2 = 9.87$。第1部分的证明在这里失效，因为一个在边界上不满足$0$的函数，按$0$延拓时会出现跳跃。
:::

::: solution exr:psv-neumann-cube
1. 将@eq:psv-cube除以$\lambda^{n/2}$，并令$\lambda \to \infty$。由于$R = \frac{a\sqrt\lambda}{\pi}$，两个商都趋近于$\frac{\omega_n}{2^n} \cdot \frac{a^n}{\pi^n} = \frac{\omega_n a^n}{(2\pi)^n}$。
2. $N_1$ 还计算了满足$m_1 = 0$或$m_2 = 0$的点。这些是每条半轴上的$(0, 0)$和$\lfloor R \rfloor$点，因此$N_1 - N_0 = 2\lfloor R \rfloor + 1$。整个圆盘有四个开象限，每个含$N_0$个点，四条半轴以及中心点。所以$L(R) = 4N_0 + 4\lfloor R \rfloor + 1$。
3. $N_0 = \frac{L(R) - 4\lfloor R \rfloor - 1}{4} = \frac{\pi R^2}{4} - R + o(R)$，以及$N_1 = \frac{\pi R^2}{4} + R + o(R)$。利用$R = \frac{a\sqrt\lambda}{\pi}$和周长$4a$，得到
$$ N = \frac{a^2 \lambda}{4\pi} \mp \frac{4a\sqrt\lambda}{4\pi} + o(\sqrt\lambda) , $$
零值边取负，绝缘边取正。边界上为零，会使波变短，并去掉一部分波。
:::

::: solution exr:psv-weyl-courant
*第 1 部分。* 若$\mu = \mu_{i+j-1}(T_1 + T_2) = 0$，则右侧至少与左侧一样大。令$\mu > 0$，并令$E$为$T_1 + T_2$前$i + j - 1$个特征向量张成的空间。在$E$上有$\langle (T_1 + T_2) u, u \rangle \ge \mu \lVert u \rVert^2$。由谱定理，若$u$与$T_1$的具正特征值的前$i - 1$个特征向量正交（若不足，则与全部它们正交），则$\langle T_1 u, u \rangle \le \mu_i(T_1) \lVert u \rVert^2$。对$T_2$及$j - 1$个向量也成立。这些是对$E$的至多$i + j - 2$个线性条件，故存在单位向量$u \in E$满足全部条件。对此$u$，$\mu \le \langle T_1 u, u \rangle + \langle T_2 u, u \rangle \le \mu_i(T_1) + \mu_j(T_2)$。

*第二部分.* 设 $0 < \delta < 1$。当 $k$ 很大时，令 $i = \lceil (1 - \delta) k \rceil$ 和 $j = \lfloor \delta k \rfloor$。则 $i + j - 1 \le k$，所以
$$ k \mu_k(T_1 + T_2) \le \frac ki \, i \mu_i(T_1) + \frac kj \, j \mu_j(T_2) \to \frac{A}{1 - \delta} . $$
反之 $T_1 = (T_1 + T_2) + (-T_2)$。 有了 $j = \lceil \delta i \rceil$，这就得到
$$ i \mu_i(T_1 + T_2) \ge i \mu_{i+j-1}(T_1) - i \mu_j(-T_2) \to \frac{A}{1 + \delta} . $$
令$\delta \to 0$。

*第3部分，正方形。* 本部分中$C$表示只依赖于$U$的常数。与$\partial U$距离不超过$\rho$的点集面积至多为$C\rho$，对$\rho \le 3$也成立。令$2^J \le \sqrt\lambda < 2^{J+1}$。对$0 \le i \le J$，考虑边长为$2^{-i}$、顶点在$2^{-i}\mathbb{Z}^2$的闭正方形。取所有位于$U$内的单位正方形，然后对$i = 1, \dots, J$，取所有位于$U$内、但不包含在之前所取的更大正方形中的边长$2^{-i}$的正方形。设$m_i$为它们的个数。

对$i \ge 1$，围绕一个已取正方形的边长$2^{1-i}$正方形与$U$相交，且不在$U$内。所以它包含$\partial U$中的一点，而这个正方形与$\partial U$的距离不超过$2\sqrt2 \cdot 2^{-i}$。比较面积得$m_i 4^{-i} \le C 2^{-i}$，所以$m_i \le C 2^i$。设$m_*$为这与$U$相交、且不在$U$内的边长$2^{-J}$正方形的个数。同样可得$m_* \le C 2^J$。这些正方形内部互不相交，共同覆盖$U$，且这$m_*$个正方形的总面积至多为$C 2^{-J}$。

*第3部分，计数。* 对边长为$s = 2^{-i}$的正方形，取$R = \frac{s\sqrt\lambda}{\pi}$，由$s\sqrt\lambda \ge 1$，不等式@eq:psv-cube给出
$$ N_0 \ge \frac\pi4 R^2 - \frac{\pi}{\sqrt2} R \ge \frac{s^2\lambda}{4\pi} - C s\sqrt\lambda , \qquad N_1 \le \frac\pi4 (R + \sqrt2)^2 \le \frac{s^2\lambda}{4\pi} + C s\sqrt\lambda . $$
由@cor:psv-monotone的第2部分，$N(\lambda)$至少是在$U$中各正方形的$N_0$之和。证明@thm:psv-weyl的第3步适用于任意由内部互不相交的闭正方形构成的有限覆盖。所以$N(\lambda)$至多是在所有正方形上的$N_1$之和。由面积可得$\frac{|U|\lambda}{4\pi}$，误差不超过$C 2^{-J} \lambda \le 2C\sqrt\lambda$。其余各项至多为
$$ C\sqrt\lambda \Big( \sum_{i=0}^J m_i 2^{-i} + m_* 2^{-J} \Big) \le C\sqrt\lambda \, (J + 2) \le C\sqrt\lambda \log\lambda \qquad (\lambda \ge 2) , $$
因为 $J \le \log_2 \sqrt\lambda$。同一行中的常数 $C$可能不同。
:::

::: solution exr:psv-isospectral
*第一部分.* 由@thm:psv-weyl可知，函数$N(\lambda)$决定$|U|$。

*第2部分，映射。* 记$f_i$为三角形$i$上的函数，经反射折叠成$T$。设$f'$为$U'$上的函数，满足
$$ \begin{aligned} f_0' &= f_1 + f_2 + f_4 , & f_1' &= f_0 + f_5 - f_4 , & f_2' &= f_0 + f_3 - f_1 , & f_4' &= f_0 + f_6 - f_2 , \\ f_6' &= f_2 - f_5 - f_3 , & f_5' &= f_4 - f_3 - f_6 , & f_3' &= f_1 - f_6 - f_5 . \end{aligned} $$
设$f$为$U$上的测试函数。两个函数$f_i$和$f_j$在三角形$i$与$j$粘合的边上相等；在$i$中位于$\partial U$上的每条边上，有$f_i = 0$。所以在$T$的边上
$$ \begin{aligned} a&: & f_0 &= f_1 , & f_2 &= f_5 , & f_3 &= f_4 = f_6 = 0 , \\ b&: & f_0 &= f_2 , & f_4 &= f_3 , & f_1 &= f_5 = f_6 = 0 , \\ c&: & f_0 &= f_4 , & f_1 &= f_6 , & f_2 &= f_3 = f_5 = 0 . \end{aligned} $$
我们检查$U'$的$a$边。三角形$0'$和$1'$粘合在这条边上，且$f_0' = f_0 + f_2 = f_0 + f_5 = f_1'$。另外$4'$和$3'$粘合，且$f_4' = f_0 - f_2 = f_1 - f_5 = f_3'$。其余三个在$\partial U'$上，且$f_2' = f_0 - f_1 = 0$、$f_6' = f_2 - f_5 = 0$、$f_5' = 0$。在$b$和$c$上检查相同，因为变换$a \to b \to c \to a$、$1 \to 2 \to 4 \to 1$、$5 \to 3 \to 6 \to 5$及其带撇形式都把各条规则映到自身。所以$f'$连续，在每个闭三角形上光滑，且在$\partial U'$上为$0$。因此$f' \in V(U')$，如同@prop:psv-classical的证明中那样，只是现在磨光后的梯度在$L^2$中收敛。取极限，$f \mapsto f'$是从$V(U)$到$V(U')$的有界映射$M$。

*第2部分，返回。* 对$v \in V(U')$，令$M^* v$为$U$上的函数，用转置矩阵给出：
$$ \begin{aligned} & v_1' + v_2' + v_4' , \quad v_0' - v_2' + v_3' , \quad v_0' - v_4' + v_6' , \quad v_2' - v_6' - v_5' , \\ & v_0' - v_1' + v_5' , \quad v_1' - v_6' - v_3' , \quad v_4' - v_5' - v_3' \end{aligned} $$
在三角形$0, 1, \dots, 6$上。同样检查可得$M^* v \in V(U)$。例如，在$a$处，三角形$0$和$1$粘合，且$v_1' + v_4' = v_0' + v_3'$在那里成立。反射保持$uv$和$\nabla u \cdot \nabla v$的积分不变。所以转置矩阵的规则给出$\langle Mf, v \rangle = \langle f, M^* v \rangle$和$D(Mf, v) = D(f, M^* v)$。如果$f$是$U$对应于$\lambda$的特征函数，那么对所有$v \in V(U')$，
$$ D(Mf, v) = D(f, M^* v) = \lambda \langle f, M^* v \rangle = \lambda \langle Mf, v \rangle . $$

*第2部分，不丢失任何特征函数。* 设$Mf = 0$。令$s = f_3 + f_5 + f_6$。方程$f_0' = 0$与$f_1' = f_2' = f_4' = 0$之和给出$3f_0 + s = 0$。后三个方程之和给出$-2s = 0$。所以$s = 0$且$f_0 = 0$，进而$f_5 = f_4$、$f_3 = f_1$、$f_6 = f_2$。现在$f_6' = f_2 - f_4 - f_1 = 2f_2$，同样地$f_4 = f_1 = 0$。所以$M$是单射，转置矩阵也是单射。因此，$\lambda$在$U$和$U'$中对应的特征子空间维数相同。

*第3部分。* 设$\alpha$、$\beta$、$\gamma$为$T$中分别与$a$、$b$、$c$相对的角，都接近$60$度。在两个区域中，三角形$0$或$0'$的每个角点处都有四个三角形相交。所以大于$180$度的角只有$4\alpha$、$4\beta$和$4\gamma$，且它们互不相同。全等变换会把含$4\beta$的角点映到含$4\beta$的角点。在$U$中，该处的三角形是$6, 1, 0, 4$，终止于该点的两条边界边长度都是$a$。在$U'$中，它们是$1', 0', 4', 3'$，两条边长都是$c$。由于$a \ne c$，不存在全等变换。
:::

::: solution exr:psv-count-disc
函数`CountDisc`在`examples/N9/eigen`中将$J_m$在$(0, \sqrt\lambda]$中的零点个数相加，对$m = 0$计一次，对$m \ge 1$计两次。

| $\lambda$ | $N(\lambda)$ | $\frac\lambda4$ | $\frac\lambda4 - \frac{\sqrt\lambda}{2}$ |
|---|---|---|---|
| $100$ | $21$ | $25$ | $20$ |
| $400$ | $92$ | $100$ | $90$ |
| $1000$ | $232$ | $250$ | $234.2$ |
| $2500$ | $604$ | $625$ | $600$ |
| $10000$ | $2456$ | $2500$ | $2450$ |

$N$与$\frac\lambda4$的商从$0.84$变到$0.98$。加上第二项$\frac{2\pi\sqrt\lambda}{4\pi} = \frac{\sqrt\lambda}{2}$后，整个表中的误差至多为$6$。可以在第一个没有零点的$m$处停止，因为$j_{m,1}$随$m$（@ex:frob-interlace）增长。
:::

::: solution exr:psv-lean
先求出$x$中波作为函数的导数，再在某一点求导一次。

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

open Real

theorem rod_mode (n : ℕ) (x t : ℝ) :
    deriv (fun s => exp (-(n : ℝ) ^ 2 * s) * sin (n * x)) t =
      deriv (deriv fun y => exp (-(n : ℝ) ^ 2 * t) * sin (n * y)) x ∧
    exp (-(n : ℝ) ^ 2 * t) * sin (n * 0) = 0 ∧
    exp (-(n : ℝ) ^ 2 * t) * sin (n * π) = 0 := by
  have h1 : deriv (fun y : ℝ => exp (-(n : ℝ) ^ 2 * t) * sin (n * y)) =
      fun y => exp (-(n : ℝ) ^ 2 * t) * (cos (n * y) * n) := by
    funext y
    have h := ((hasDerivAt_id y).const_mul (n : ℝ)).sin.const_mul (exp (-(n : ℝ) ^ 2 * t))
    simpa using h.deriv
  have h2 := ((hasDerivAt_id x).const_mul (n : ℝ)).cos.mul_const (n : ℝ)
  have h3 := h2.const_mul (exp (-(n : ℝ) ^ 2 * t))
  have h4 := ((hasDerivAt_id t).const_mul (-(n : ℝ) ^ 2)).exp.mul_const (sin (n * x))
  refine ⟨?_, by simp, by simp⟩
  rw [h1]
  have h3' := h3.deriv
  have h4' := h4.deriv
  simp only [id, mul_one] at h3' h4'
  rw [h3', h4']
  ring
```
:::
