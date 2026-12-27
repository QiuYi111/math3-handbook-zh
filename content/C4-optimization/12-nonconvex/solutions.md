---
title: 答案与解法
---

## 自我检测

::: answer chk:ncvx-stationary
这里$f'(x) = 1/(1 + x^2)$和$f''(x) = -2x/(1 + x^2)^2$。$2x/(1 + x^2)^2$的导数是$2(1 - 3x^2)/(1 + x^2)^3$，所以$\lvert f'' \rvert$在$x = \pm 1/\sqrt3$处最大，最大值为$(2/\sqrt3)(\frac34)^2 = 3\sqrt3/8 \approx 0.650$。因此$L = 3\sqrt3/8$，且$t = 1 < 2/L \approx 3.08$。步长为$x_{k+1} = x_k - 1/(1 + x_k^2) < x_k$，所以迭代值递减：$0$，$-1$，$-1.5$，$-1.808$，$-2.042$，依此类推。递减且有下界的序列收敛，由@prop:ncvx-limit-points，其极限是一个临界点。这样的临界点不存在，所以$x_k \to -\infty$，没有极限点。由$f(x_0) - f_{\inf} = \pi/2$和$t(1 - Lt/2) = 1 - 3\sqrt3/16 \approx 0.675$，@eq:ncvx-gd-stationary给出$\min_{j < k} f'(x_j)^2 \le 2.33/k$，因此存在某个$\lvert f'(x_j) \rvert \le 1.53/\sqrt{k}$。梯度确实变小了，但迭代点却在不断远离。
:::

::: answer chk:ncvx-pl
极小值点是直线$x_1 + x_2 = 2$上的点，满足$f = 0$。Hessian矩阵的行是$(1, 1)$和$(1, 1)$，其特征值为$2$和$0$，且$f$在方向$(1, -1)$上保持不变，因此$f$不是强凸的。这里$f(x) = \frac12 \lVert Ax - b \rVert^2$满足$A = (1 \;\; 1)$和$b = 2$。唯一的奇异值是$\sigma_1 = \sqrt2$，所以$L = \mu = 2$由@prop:ncvx-least-squares-pl得出。在$(3, 0)$处的梯度是$(x_1 + x_2 - 2)(1, 1) = (1, 1)$，步长$\frac12$沿直线得到$x_1 = (2.5, -0.5)$。直线上的点到$(3, 0)$最近的点是$(3, 0) - \frac{3 + 0 - 2}{2} (1, 1) = (2.5, -0.5)$，与该点相同。因子$1 - \mu/L$为$0$，因此一步即可到达最小值。
:::

::: answer chk:ncvx-saddles
梯度是 $(2x, 3y^2)$，Hessian 是 $\operatorname{diag}(2, 6y)$。在 $0$ 处，梯度为零，且 Hessian $\operatorname{diag}(2, 0)$ 半正定，因此 $0$ 是二阶驻点。由于对 $y < 0$ 有 $f(0, y) = y^3 < 0$，它不是局部极小值点。在带状区域上，Hessian 的特征值都在 $[-1, 2]$ 内，所以 $L = 2$，且 $t = \frac14 < 1/L$。走一步将 $(x, y)$ 映射到 $(\frac12 x, y - \frac34 y^2)$。对 $0 < y \le \frac16$，$y^+ = y(1 - \frac34 y)$ 在 $(0, y)$ 内，因此 $y_k$ 递减到唯一的不动点 $0$，迭代序列收敛到 $0$。因此，每个满足 $0 \le y_0 \le \frac16$ 的起点都收敛到 $0$，这是一个面积为正的集合。（若起点满足 $y_0 < 0$，则 $y^+ < y$，迭代序列会向下离开带状区域。）不成立的假设是 $\lambda_{\min}(\nabla^2 f(0)) < 0$。最小特征值是 $0$，所以 $0$ 不是严格鞍点，@thm:ncvx-saddle-measure-zero 不适用。
:::

::: answer chk:ncvx-escape
这个映射是 $g(x, y) = (x - \frac18 x, y - \frac18 (y^3 - y))$，其中 $Dg = I - \frac18 \nabla^2 f = \operatorname{diag}(\frac78, 1 - \frac18 (3y^2 - 1))$。在鞍点 $Dg = \operatorname{diag}(\frac78, \frac98)$，有一个特征值大于 $1$。在 $(0, 1)$ 处，$Dg = \operatorname{diag}(\frac78, \frac34)$，两个特征值都在 $(0, 1)$ 内，所以极小值点吸引迭代趋于它。从 $(1, 0.1)$ 出发的牛顿法一步后得到 $x = 0$，下一步得到 $y^+ = 2y^3/(3y^2 - 1)$：先 $y_1 = 0.002/(-0.97) = -0.0020618557$，然后 $y_2 = 1.7531 \times 10^{-8}$。迭代序列迅速靠近鞍点，每一步误差以立方速度缩小。改进的方法取 $y^+ = y + (y - y^3)/(1 - 3y^2)$：先 $y_1 = 0.1 + 0.099/0.97 = 0.2020618557$，然后 $y_2 = 0.4229268106$。它远离鞍点，向极小值点 $(0, 1)$ 移动。
:::

::: answer chk:ncvx-hard
第一个矩阵对所有 $x$ 都给出 $x^{\mathsf T} D x = (x_1 - x_2)^2 \ge 0$，所以它是半正定且共正的。第二个矩阵给出 $x_1^2 - 6x_1x_2 + x_2^2$，在 $x = (1, 1)$ 处等于 $-4$，所以它不是共正的。对于皮亚瓦斯基算法，$f(0) = f(1) = \frac12$，两次求值后的锯齿形函数是 $\ell_2(x) = \max(\frac12 - 2x, \frac12 - 2(1 - x))$。由 @eq:ncvx-sawtooth-min，它的最小点是 $x = \frac12$，且 $\ell_2 = \frac12 - 1 = -\frac12$。第三个点是 $\frac12$，那里 $f = 0$。现在两个间隙的最小值都是 $\frac14 - \frac12 = -\frac14$；由 @eq:ncvx-sawtooth-min 可知，间隙 $0 - (-\frac14)$ 对任意小的 $\varepsilon$ 都大于 $\varepsilon$。即使已经找到极小值点，方法仍在继续：当 $L = 2$ 是 $f$ 的两倍斜率时，锥体位于图形下方。
:::

::: answer chk:ncvx-benign
特征值 $3$、$2$ 和 $1$ 互不相同，因此由 @thm:ncvx-rayleigh-landscape，临界点是 $\pm e_1$、$\pm e_2$ 和 $\pm e_3$，它们分别给出 $R = 3$、$2$ 和 $1$。沿大圆 $\cos \theta \, e_2 + \sin \theta \, e_1$，$R = 2 + \sin^2 \theta$，在 $0$ 处二阶导数为 $2$。沿 $e_3$ 方向，$R = 2 - \sin^2 \theta$，二阶导数为 $-2$。所以 $e_2$ 是鞍点：沿 $R$ 向 $e_1$ 上升，向 $e_3$ 下降。幂法迭代一步得到 $Ax_0 = (3, 2, 1)/\sqrt3$，归一化后得到 $x_1 = (3, 2, 1)/\sqrt{14}$。沿 $e_2$ 和 $e_1$ 方向的分量之比的分子从 $1$ 变到 $\frac23$，其中比例系数是 $\lambda_2/\lambda_1 = \frac23$。
:::

## 练习题

::: solution exr:ncvx-quartic-critical
这里$f'(x) = 4x^3 - 4x = 4x(x^2 - 1)$，零点为$0$和$\pm 1$，以及$f''(x) = 12x^2 - 4$。在$0$处，$f = 0$和$f'' = -4$为局部极大值。在$\pm 1$处，$f = -1$和$f'' = 8$。由于$f(x) = (x^2 - 1)^2 - 1 \ge -1$，点$\pm 1$是全局极小点。对于$g$，$g'(x) = 12x^3 - 12x^2 = 12x^2(x - 1)$，其零点为$0$和$1$，以及$g''(x) = 36x^2 - 24x$。在$1$处，$g = -1$和$g'' = 12$。$g'$的符号在$x < 1$中当$x \ne 0$时为负，在$x > 1$中为正，因此$g$在$(-\infty, 1]$上递减，在$[1, \infty)$上递增，且$1$是全局极小点。在$0$处，$g'' = 0$，且$g$穿过$0$：$g(x) = x^3(3x - 4)$在小的$x < 0$时为正，在小的$x > 0$时为负。因此$0$是一个二阶驻点，既不是极小点也不是极大点。
:::

::: solution exr:ncvx-saddle-critical
1. 梯度 $(x, y^3 - y)$ 在 $(0, 0)$ 和 $(0, \pm 1)$ 处为零。Hessian $\operatorname{diag}(1, 3y^2 - 1)$ 在原点处是 $\operatorname{diag}(1, -1)$，在 $(0, \pm 1)$ 处是 $\operatorname{diag}(1, 2)$。由于 $f = \frac12 x^2 + \frac14 (y^2 - 1)^2 - \frac14$，$f \ge -\frac14$，在 $(0, \pm 1)$ 处取等号。
2. 海森矩阵在$3y^2 - 1 < 0$处及条带$\lvert y \rvert < 1/\sqrt3$内未能保持半正定。
3. $(0, 1)$与$(0, -1)$的中点是原点，且具有$f = 0$。一个凸的$f$将具有$f(0) \le \frac12 (-\frac14) + \frac12 (-\frac14) = -\frac14$。因此$f$不是凸的，其最小值点集合（两个点）也不是凸的。
:::

::: solution exr:ncvx-pl-not-convex
1. $f''(x) = 2 + 6 \cos 2x < 0$ 当且仅当 $\cos 2x < -\frac13$。在 $\alpha = \arccos(-\frac13) \approx 1.9106$ 的情况下，这意味着 $2x \in (\alpha, 2\pi - \alpha)$ 直到 $2\pi$ 的倍数。因此，在区间 $(0.9553 + k\pi, 2.1863 + k\pi)$、$k \in \mathbb{Z}$ 上，$f'' < 0$ 会出现在每个点 $\pi/2 + k\pi$ 附近。
2. 对于$x \ne 0$，$f(x) \ge x^2 > 0 = f(0)$。
3. 若$\nabla f(x) = 0$，则PL不等式给出$0 \ge \mu (f(x) - f_{\inf})$，因此$f(x) = f_{\inf}$。函数$x^4 - 2x^2$在$0$处有临界点，其函数值为$0$，而其下确界为$-1$。因此，它对每一个$\mu > 0$都违反PL不等式。
:::

::: solution exr:ncvx-strongly-convex-pl
固定 $x$，并放置 $g = \nabla f(x)$。式子 @eq:cvxf-strong-lower、$q(y) = f(x) + \langle g, y - x \rangle + \frac{\mu}{2} \lVert y - x \rVert^2$右边的梯度为 $g + \mu (y - x)$，在 $y = x - g/\mu$处为零。因此 $q = f(x) - \lVert g \rVert^2/\mu + \lVert g \rVert^2/(2\mu) = f(x) - \lVert g \rVert^2/(2\mu)$。于是对每一个 $y$都有 $f(y) \ge q(y) \ge f(x) - \lVert g \rVert^2/(2\mu)$，对 $y$取下确界得到 $f_{\inf} \ge f(x) - \lVert g \rVert^2/(2\mu)$，其为 @eq:ncvx-pl。对于 $\mu$的上界，由 @eq:cvxf-sufficient-decrease可得 $f_{\inf} \le f(x - \nabla f(x)/L) \le f(x) - \lVert \nabla f(x) \rVert^2/(2L)$。结合PL不等式，
$$ \frac{1}{2L} \lVert \nabla f(x) \rVert^2 \le f(x) - f_{\inf} \le \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2 . $$
任何非常数函数都有某点使 $\nabla f(x) \ne 0$，且在该点 $\mu \le L$。两个不是强凸的例子：$x^2 + 3 \sin^2 x$ 不是凸函数（@prop:ncvx-pl-example）；$\frac12 (x_1 + x_2 - 2)^2$ 沿其极小值点所在直线是平坦的（@prop:ncvx-least-squares-pl）。
:::

::: solution exr:ncvx-pl-example
由于 $\lvert \sin x \rvert \le \lvert x \rvert$，$f(x) \le x^2 + 3x^2 = 4x^2$。导数 $f'(x) = 2x + 3 \sin 2x$是奇函数，因此设 $x \ge 0$。

1. 对于$0 \le x \le \pi/2$，$\sin 2x \ge 0$，所以$f'(x) \ge 2x \ge x/2$。
2. 对于 $\pi/2 \le x \le 2$，令 $u = 2x - \pi \in [0, 4 - \pi]$。则 $\sin 2x = -\sin u \ge -u$，所以 $f'(x) \ge 2x - 3(2x - \pi) = 3\pi - 4x$。另外，$3\pi - 4x \ge x/2$ 对满足 $x \le 2\pi/3 \approx 2.094$ 的 x 成立，所以该不等式在整个区间上成立。
3. 对于 $x \ge 2$，$f'(x) \ge 2x - 3 \ge x/2$，因为 $\frac32 x \ge 3$。

所以 $\frac12 f'(x)^2 \ge \frac12 (x/2)^2 = x^2/8 \ge f(x)/32$，且 $f_{\inf} = f(0) = 0$。这就是 $\mu = \frac{1}{32}$ 的 PL 不等式。
:::

::: solution exr:ncvx-rayleigh-critical
1. 函数 $R$ 沿切向量 $d$ 的导数是 $\langle 2Ax, d \rangle$，而 $x$ 处的切向量都是满足 $\langle d, x \rangle = 0$ 的 $d$。当 $2Ax$ 与平面 $x^\perp$ 正交时，这个导数对所有切向量都为零，也就是存在数 $\lambda$ 使 $Ax = \lambda x$。于是 $R(x) = x^{\mathsf T} A x = \lambda x^{\mathsf T} x = \lambda$。约束 $h(x) = x^{\mathsf T} x - 1 = 0$ 的梯度是 $2x \ne 0$，所以在极小值点处 @thm:kkt-licq 适用，并给出 $2Ax + \nu \cdot 2x = 0$，其中 $\nu$ 是乘子。这与 $\lambda = -\nu$ 的条件相同。原文的条件涵盖所有临界点，不只是极小值点。
2. $R = 2\cos^2 \theta + 2 \sin \theta \cos \theta + 2 \sin^2 \theta = 2 + \sin 2\theta$。它的导数 $2\cos 2\theta$ 在 $\theta = \pi/4 + k\pi/2$ 处为零。在 $\theta = \pi/4$ 和 $5\pi/4$ 处，$R = 3$，对应极大值，位于 $\pm (1, 1)/\sqrt2$。在 $\theta = 3\pi/4$ 和 $7\pi/4$ 处，$R = 1$，对应极小值，位于 $\pm (1, -1)/\sqrt2$。这些就是单位特征向量：$A(1, 1) = 3(1, 1)$ 和 $A(1, -1) = (1, -1)$。两个变量时没有余地产生鞍点。
:::

::: solution exr:ncvx-factorization
1. $\nabla f = 2(uv - 1)(v, u)$。当 $uv = 1$ 或 $u = v = 0$ 时，它为零。双曲线上的点满足 $f = 0$，且是全局极小点。在原点处 $f = 1$，而对小的 $s \ne 0$，$f(s, s) = (s^2 - 1)^2 < 1$，所以原点不是局部极小点。因此每个局部极小点都是全局极小点。
2. 二阶导数是 $f_{uu} = 2v^2$、$f_{vv} = 2u^2$ 和 $f_{uv} = 4uv - 2$。在 $uv = 1$ 处，Hessian 的行是 $(2v^2, 2)$ 和 $(2, 2u^2)$，其值为 $2 (v, u)(v, u)^{\mathsf T}$，秩为 $1$。它退化是因为 $f$ 沿双曲线恒定：曲线 $(u e^s, v e^{-s})$ 的切线为 $(u, -v)$，Hessian 将其映射到 $2(v, u)(vu - uv) = 0$。在原点处，Hessian 的行是 $(0, -2)$ 和 $(-2, 0)$，与文中所述一致。
3. 在$(s, -s)$、$uv - 1 = -(s^2 + 1)$和$\nabla f = 2(s^2 + 1)(s, -s)$处。因此这一步得到$(s, -s)(1 - 2t(1 + s^2))$，它仍在这条直线上，且$s^+ = s (1 - 2t(1 + s^2))$。若$0 < t < 1/(1 + s_0^2)$，则该因子在$s_0$处位于$(-1, 1)$内。于是$\lvert s_1 \rvert \le \lvert s_0 \rvert$，条件在$s_1$处再次成立，且该因子的绝对值始终不超过$c = \max(\lvert 1 - 2t(1 + s_0^2) \rvert, \lvert 1 - 2t \rvert) < 1$。所以$s_k \to 0$在几何上成立。若$s_0 \ne 0$且$t = 1/(1 + s_0^2)$，则该因子为$-1$，迭代点会在$(s_0, -s_0)$与$(-s_0, s_0)$之间交替。若$s_0 \ne 0$且$t > 1/(1 + s_0^2)$，则该因子小于$-1$，$\lvert s \rvert$增大，该因子离$0$越来越远，迭代点发散。若$s_0 = 0$，则对每个$t$，迭代点都留在原点。
4. $(cu)(v/c) = uv$。当 $r = 1$ 时，矩阵 $G$ 就是数 $c$，且 $V G^{-\mathsf T} = v/c$。
:::

::: solution exr:ncvx-piyavskii-hand
1. $f(0) = 0.3$ 和 $f(1) = 0.7$。由 @eq:ncvx-sawtooth-min 可知，间隙 $[0, 1]$ 的最小点为 $0.5 + (0.3 - 0.7)/2 = 0.3$，对应最小值为 $0.5 - 0.5 = 0$。最优值 $0.3$ 超过 $\varepsilon$ 的量大于 $0$，因此该方法评估 $f(0.3) = 0$。现在间隙 $[0, 0.3]$ 和 $[0.3, 1]$ 的值分别为 $0.15 - 0.15 = 0$ 和 $0.35 - 0.35 = 0$。最优值为 $0$，因此该方法在三次评估后停止，并得到精确的最小点（`TestPiyavskiiAbs`）。当 $L$ 等于 $f$ 的斜率（取负号）时，锥与图像吻合。
2. 当 $L = 2$ 时，第一个间隙在 $0.5 - 1 = -0.5$ 水平上给出 $0.5 + (0.3 - 0.7)/4 = 0.4$，且 $f(0.4) = 0.1$。间隙 $[0, 0.4]$ 和 $[0.4, 1]$ 的值分别为 $0.2 - 0.4 = -0.2$ 和 $0.4 - 0.6 = -0.2$。左边的间隙给出 $0.2 + (0.3 - 0.1)/4 = 0.25$，且 $f(0.25) = 0.05$。在对 $0$、$1$、$0.4$ 和 $0.25$ 进行四次评估后，最优值为 $0.05$，出现在 $0.25$。间隙 $[0, 0.25]$ 和 $[0.25, 0.4]$ 的值分别为 $0.175 - 0.25 = -0.075$ 和 $0.075 - 0.15 = -0.075$，而 $[0.4, 1]$ 的值仍为 $-0.2$。因此锯齿函数的最小值为 $-0.2$，下一个点为 $0.7 + (0.1 - 0.7)/4 = 0.55$。
:::

::: solution exr:ncvx-branch-bound-hand
松弛根的顶点为 $(0, 0)$、$(3, 0)$、$(\frac94, \frac94)$ 和 $(0, \frac92)$，对应的值分别为 $0$、$9$、$\frac{45}{4}$ 和 $9$。因此它的解为 $(\frac94, \frac94)$，值为 $\frac{45}{4}$，该方法在 $x_1$ 上分支。该树共有七个节点：

1. $x_1 \le 2$：解为 $(2, \frac52)$，值为 $11$；在 $x_2$ 上分支。
2. $x_1 \le 2$，$x_2 \le 2$：整数点 $(2, 2)$ 的值为 $10$，因此 $v^* = 10$。
3. $x_1 \le 2$，$x_2 \ge 3$：解为 $(\frac32, 3)$，值为 $\frac{21}{2} > 10$；在 $x_1$ 上分支。
4. $x_1 \le 1$，$x_2 \ge 3$：解为 $(1, \frac72)$，值为 $10 \le v^*$；因超过界而被舍去。
5. $x_1 \ge 2$，$x_1 \le 2$，$x_2 \ge 3$：于是 $2x_1 + 2x_2 \ge 10 > 9$，不可行。
6. $x_1 \ge 3$：唯一的可行点是 $(3, 0)$，值为 $9 \le v^*$；因不超过界而被舍去。

在边 $2x_1 + 2x_2 = 9$ 上，目标函数为 $9 + x_1$，这解释了节点3和4的解。最优解是 $(2, 2)$，值为 $10$。这里根节点的取整解 $(2, 2)$ 就是最优解，不像 @eq:ncvx-integer-program 的情形；但只有整棵树才能证明这一点。函数 `BranchBound` 给出同样的七个节点。
:::

::: solution exr:ncvx-gd-stationary-proof
取 $c = t(1 - Lt/2)$，它对 $0 < t < 2/L$ 为正。由 @eq:gdes-one-step 在 $x_j$ 处得 $f(x_{j+1}) \le f(x_j) - c \lVert \nabla f(x_j) \rVert^2$。把这些不等式对 $j = 0, \dots, k - 1$ 相加。这些值逐项相消（望远镜式）：
$$ c \sum_{j < k} \lVert \nabla f(x_j) \rVert^2 \le f(x_0) - f(x_k) \le f(x_0) - f_{\inf} . $$
$k$ 项中的最小值不超过它们的平均值，由此得 @eq:ncvx-gd-stationary。取 $t = 1/L$，有 $c = 1/(2L)$。若对所有 $j < k$ 都有 $\lVert \nabla f(x_j) \rVert > \varepsilon$，则和超过 $k \varepsilon^2$，所以 $k < 2L(f(x_0) - f_{\inf})/\varepsilon^2$。取 $k$ 为大于该界的最小整数。于是有某个 $j < k$，因而某个 $j \le 2L(f(x_0) - f_{\inf})/\varepsilon^2$，使 $\lVert \nabla f(x_j) \rVert \le \varepsilon$ 成立。$\sum_j \lVert \nabla f(x_j) \rVert^2$ 的部分和对每个 $k$ 都不超过 $(f(x_0) - f_{\inf})/c$，所以级数收敛，且其项趋于 $0$。
:::

::: solution exr:ncvx-pl-linear-proof
令 $\Delta_k = f(x_k) - f_{\inf}$。由 @eq:cvxf-sufficient-decrease 及 PL 不等式，
$$ \Delta_{k+1} \le \Delta_k - \frac{1}{2L} \lVert \nabla f(x_k) \rVert^2 \le \Delta_k - \frac{\mu}{L} \Delta_k . $$
由 @exr:ncvx-strongly-convex-pl，$\mu \le L$，所以 $1 - \mu/L = q^2 \in [0, 1)$，且 $\Delta_k \le q^{2k} \Delta_0$。这就是 @eq:ncvx-pl-linear。接着，由 $f_{\inf} \le f(x_{k+1}) \le f(x_k) - \lVert \nabla f(x_k) \rVert^2/(2L)$ 得 $\lVert \nabla f(x_k) \rVert^2 \le 2L \Delta_k$。因此该步的长度为
$$ \lVert x_{k+1} - x_k \rVert = \frac{\lVert \nabla f(x_k) \rVert}{L} \le \sqrt{\frac{2 \Delta_k}{L}} \le \sqrt{\frac{2 \Delta_0}{L}} \, q^k . $$
对 $m > k$，三角不等式给出 $\lVert x_m - x_k \rVert \le \sqrt{2\Delta_0/L} \sum_{j \ge k} q^j = C q^k$，其中 $C = \sqrt{2\Delta_0/L}/(1 - q)$。因此 $(x_k)$ 是柯西序列，极限为 $\bar x$。由于 $f$ 连续，$f(\bar x) = \lim f(x_k) = f_{\inf}$，所以 $\bar x$ 是全局最小值点。$m \to \infty$ 时：$\lVert x_k - \bar x \rVert \le C q^k$。
:::

::: solution exr:ncvx-rayleigh-landscape-proof
1. 由 @exr:ncvx-rayleigh-critical，临界点是单位特征向量。特征值互不相同，所以每个特征子空间是一条直线 $\mathbb{R} v_i$，它与球面交于两点 $\pm v_i$。这样得到 $2n$ 个点。
2. 由 @thm:rayleigh，在球面上有 $\lambda_n \le R(x) \le \lambda_1$，且在 $v_n$ 和 $v_1$ 处取等号。由于 $R(-x) = R(x)$，所以 $-v_1$ 和 $-v_n$ 也达到界。没有其他点能达到这些界：最大值点必为临界点，因此是某个 $\pm v_i$，且当 $i > 1$ 时 $R = \lambda_i < \lambda_1$。
3. 设 $u$ 是与 $v_i$ 正交的单位向量。则 $\lVert \gamma(\theta) \rVert^2 = \cos^2 \theta + \sin^2 \theta = 1$，所以 $\gamma$ 在球面上，且 $\gamma(0) = v_i$。由于 $v_i^{\mathsf T} A u = (A v_i)^{\mathsf T} u = \lambda_i v_i^{\mathsf T} u = 0$，交叉项消失，故 $R(\gamma(\theta)) = \lambda_i + (u^{\mathsf T} A u - \lambda_i) \sin^2 \theta$。函数 $\sin^2 \theta$ 在 $0$ 处的二阶导数为 $2$。当 $u = v_1$ 且 $i > 1$ 时，对小的 $\theta \ne 0$ 有 $R(\gamma(\theta)) = \lambda_i + (\lambda_1 - \lambda_i) \sin^2 \theta > R(v_i)$。因此 $v_i$ 不是局部最大值点；同理，$-v_i$ 也不是，取经过 $-v_i$ 和 $-v_1$ 的圆即可。

关于最后的结论，$\pm v_1$ 是全局最大值点，因而也是局部最大值点，而第3部分排除了 $i > 1$。取 $u = v_n$ 和 $i < n$，对小的 $\theta \ne 0$ 有 $R(\gamma(\theta)) = \lambda_i - (\lambda_i - \lambda_n) \sin^2 \theta < R(v_i)$。所以 $\pm v_i$ 不是函数 $i < n$ 的局部最小值点，而 $\pm v_n$ 是全局最小值点。
:::

::: solution exr:ncvx-piyavskii-count-proof
首先，有公式 @eq:ncvx-sawtooth-min。设 $x_i < x_{i+1}$ 是两个相邻点，值为 $f_i$ 和 $f_{i+1}$。对点 $x_j < x_i$ 且 $x \ge x_i$，利普希茨条件给出 $f_j \le f_i + L(x_i - x_j)$，所以 $f_j - L(x - x_j) \le f_i - L(x - x_i)$。右边的点同理，所以 $\ell_k$ 是 $x_i$ 和 $x_{i+1}$ 的两个锥在间隙上的较大者。$x_i$ 的下降锥与 $x_{i+1}$ 的上升锥交于满足 $f_i - L(x - x_i) = f_{i+1} - L(x_{i+1} - x)$ 的点，即 @eq:ncvx-sawtooth-min。该点在间隙内，因为 $\lvert f_i - f_{i+1} \rvert \le L(x_{i+1} - x_i)$。所以 $\ell_k$ 的最小值是各间隙值中的最小值，且至多为 $\min f$，因为每个锥都在 $f$ 的图形下方。

1. 设该方法在点 $x$ 处以水平 $\ell$ 分割间隙 $[x_i, x_{i+1}]$。它没有停止，所以 $\ell < f_{\mathrm{best}} - \varepsilon \le f_i - \varepsilon$。在 $x$ 处，$x_i$ 的锥值为 $\ell$，所以 $L(x - x_i) = f_i - \ell > \varepsilon$，同理 $L(x_{i+1} - x) > \varepsilon$。由归纳法，每次加入新点后，所有相邻点的距离都大于 $\varepsilon/L$。若该方法使用 $m \ge 3$ 个点，则 $m - 1$ 个间隙给出 $(m - 1) \varepsilon/L < b - a$，所以 $m < L(b - a)/\varepsilon + 1$。若 $m = 2$，则界成立，因为 $\varepsilon < L(b - a)$。点的个数有限，所以该方法会停止，此时 $f_{\mathrm{best}} - \varepsilon \le \ell \le \min f \le f_{\mathrm{best}}$。
2. 对 $f = 0$ 运行该方法，设其点为 $z_1 < \dots < z_m$。假设 $z_{i+1} - z_i > 2\varepsilon/L$。令 $c = (z_i + z_{i+1})/2$，$h = (z_{i+1} - z_i)/2 > \varepsilon/L$，则
$$ g(x) = \min \big( 0, L \lvert x - c \rvert - Lh \big) . $$
函数 $L \lvert x - c \rvert - Lh$ 是 L-利普希茨的，它与 $0$ 的较小者也是 L-利普希茨的。它在 $(z_i, z_{i+1})$ 之外为零，所以对每个 $z_j$ 都为零。该方法根据已见到的值选点，因此在 $g$ 上，它选取同样的点，看到同样的零值，并返回 $0$。但 $\min g = -Lh < -\varepsilon$。所以所有内部间隙都不超过 $2\varepsilon/L$。对端点间隙，若 $z_1 - a > \varepsilon/L$，则函数 $\min(0, L(x - z_1))$ 在每个 $z_j$ 处为零，最小值为 $-L(z_1 - a) < -\varepsilon$，所以 $z_1 - a \le \varepsilon/L$，同理 $b - z_m \le \varepsilon/L$。相加得 $b - a \le 2\varepsilon/L + (m - 1) \cdot 2\varepsilon/L = 2m\varepsilon/L$。
:::

::: solution exr:ncvx-lojasiewicz
1. 写 $p(x) = x^m q(x)$，其中 $q$ 是多项式，且 $q(0) = a \ne 0$。则 $p'(x) = x^{m-1}(m q(x) + x q'(x))$。当 $\lvert x \rvert \le \delta$ 时，若 $\delta$ 较小，则 $\lvert q(x) \rvert \le 2\lvert a \rvert$ 且 $\lvert m q(x) + x q'(x) \rvert \ge m \lvert a \rvert/2$。取 $\theta = 1 - 1/m$，
$$ \lvert p(x) \rvert^\theta \le (2 \lvert a \rvert)^\theta \lvert x \rvert^{m-1} \le (2\lvert a \rvert)^\theta \frac{2}{m \lvert a \rvert} \lvert p'(x) \rvert . $$
由于 $m \ge 2$，有 $\theta \in [\frac12, 1)$。更高阶的零点需要更接近 $1$ 的指数。
2. 对于$x \ne 0$，$f'(x) = 2x^{-3} e^{-1/x^2}$。所以
$$ \frac{\lvert f(x) \rvert^\theta}{\lvert f'(x) \rvert} = \frac{\lvert x \rvert^3}{2} e^{(1 - \theta)/x^2} , $$
它对每个 $\theta < 1$ 都随 $x \to 0$ 趋于 $\infty$。任何常数 $C$ 在 $0$ 的任何邻域内都不成立。该函数在 $0$ 处比任何幂函数都平坦，而解析函数不能如此。
3. 步长为 $x^+ = x(1 - s)$，且 $s = 4t x^2$。若 $8t x_0^2 \le 1$，则 $s \le \frac12$，迭代值保持为正并递减，因此每一步都成立。在 $[0, \frac12]$ 上，$1 + 2s \le (1 - s)^{-2} \le 1 + 6s$：左边是凸函数在 $0$ 处的切线，右边是从 $0$ 到 $\frac12$ 的弦。两边乘以 $x^{-2}$ 得：$x^{-2} + 8t \le (x^+)^{-2} \le x^{-2} + 24t$。所以 $x_0^{-2} + 8tk \le x_k^{-2} \le x_0^{-2} + 24tk$，且 $x_k$ 的量级为 $k^{-1/2}$。值 $x_k^4$ 按 $k^{-2}$ 的速度下降，比任何几何速率都慢。PL 不等式中的指数 $\theta = \frac12$ 给出线性收敛率。对于指数 $\theta \in (\frac12, 1)$，可以证明值按 $k^{-1/(2\theta - 1)}$ 的速度下降；当 $\theta = \frac34$ 时，这是 $k^{-2}$。
:::

::: solution exr:ncvx-murty-kabadi
1. 设 $x \ge 0$ 且 $x \ne 0$，并令 $s = x_1 + \dots + x_n > 0$。则 $x/s$ 位于单纯形内，且 $x^{\mathsf T} D x = s^2 (x/s)^{\mathsf T} D (x/s)$，两者同号。在 $x = 0$ 处，二次型为 $0$。单纯形是紧致的，因此最小值存在；$D$ 是协正的，当且仅当该最小值不小于 $0$。
2. 向量 $(1, 0)$ 和 $(0, 1)$ 给出 $a \ge 0$ 和 $c \ge 0$。若 $b \ge 0$，则对 $x \ge 0$ 中的每个 $a x_1^2 + 2b x_1 x_2 + c x_2^2$，其每一项都非负。若 $-\sqrt{ac} \le b < 0$，该二次型为 $(\sqrt a \, x_1 - \sqrt c \, x_2)^2 + 2(b + \sqrt{ac}) x_1 x_2 \ge 0$。反之，设 $b < -\sqrt{ac}$。若 $a, c > 0$，点 $x = (\sqrt c, \sqrt a)$ 给出 $2\sqrt{ac}(\sqrt{ac} + b) < 0$。若 $a = 0$，则当 $s$ 充分大时，点 $(s, 1)$ 给出 $2bs + c < 0$，且 $c = 0$ 同理。
3. 该二次型是连续的。若 $x^{\mathsf T} D x < 0$ 且 $x \ge 0$，则每个与 $x$ 足够接近的 $y \ge 0$ 都满足 $y^{\mathsf T} D y < 0$，且存在某个这样的 $y$，其分量为有理数。有理 $y$ 对应的数 $y^{\mathsf T} D y$ 可以用有理数运算精确算出，所用时间与 $D$ 和 $y$ 的规模呈多项式关系。因此，一个向量就能证明 $D$ 不是协正的。Murty 和 Kabadi 证明，判定这样的向量是否存在是 NP 难问题。给定一个子集和问题的实例，他们构造出一个整数矩阵，使得该矩阵不是协正的当且仅当该实例有解。这个证书很容易验证，却很难找到。
:::

::: solution exr:ncvx-random-starts-compute
当 $t = \frac14$ 时，$504$ 个初始点终止于 $(0, 1)$，$496$ 个终止于 $(0, -1)$，且没有初始点换侧。当 $t = \frac12$ 时，$518$ 个初始点终止于 $(0, 1)$，$482$ 个终止于 $(0, -1)$，有 $122$ 个换侧（`TestRandomStartsSteps`）。迭代值平均落在鞍点数值 $0.70$ 的 $\frac12$ 邻域内；当 $t = \frac14$ 时，最多有 $27$ 次落在该邻域内。当 $t = \frac12$ 时，最多分别为 $0.88$ 次和 $19$ 次。在鞍点附近，一步迭代把 $y$ 乘以约 $1 + t$，因此步长越长，离开得越早。第一个坐标乘以 $1 - t$，第二个坐标按 $\varphi(y) = y(1 + t - t y^2)$ 变化。当 $t = \frac14$ 时，$\varphi(y) = y(5 - y^2)/4$，当 $\lvert y \rvert < \sqrt5$ 时，其符号与 $y$ 相同；且 $\varphi(2) = \frac12$。因此 $y$ 的符号不变。当 $t = \frac12$ 时，$\varphi(y) = y(3 - y^2)/2$，它把 $(\sqrt3, 2]$ 映到 $[-1, 0)$ 上，且 $\varphi(2) = -1$。因此，恰好是 $\lvert y_0 \rvert > \sqrt3$ 的初始点换侧，预期比例为 $(2 - \sqrt3)/2 \approx 0.134$，样本中的比例为 $0.122$。在正方形上，Hessian 矩阵的特征值至多为 $3y^2 - 1$ 加 $11$，因此 $L = 11$，且两个步长都超过 $1/L$。@thm:ncvx-saddle-measure-zero 的假设不成立，但其结论在此成立。当 $t = \frac12$ 时，到达鞍点的初始点是直线 $y = 0$ 和 $y = \pm\sqrt3$ 上的点，仍是一个测度为零的集合。条件 $t < 1/L$ 是充分的，不是必要的。还要注意，当 $t = \frac12$ 时，$\varphi'(1) = 0$，因此在极小值点处的收敛是二次的。
:::

::: solution exr:ncvx-piyavskii-compute
当 $L = 65$ 时，该方法使用 $483$ 次函数求值；当 $L = 130$ 时，使用 $963$ 次（`TestPiyavskiiDoubleL`）。@prop:ncvx-piyavskii-count 中的界 $L(b - a)/\varepsilon + 1$ 为 $650001$ 和 $1300001$，比前者大一千多倍。由 @eq:ncvx-sawtooth-min 可知，长度为 $h$ 的间隙上方的“齿”比两端的值低约 $Lh/2$。只有当这个下降低度至多约为 $\varepsilon$ 加上 $f$ 超出最佳值的部分时，该方法才停止分割该间隙。常数加倍后，每个低极小值附近的间隙必须缩短一半，因此计数几乎翻倍。更大的常数仍然有效，答案仍然有认证，但 $f$ 的界不够紧，该方法为此要在函数求值上付出代价。
:::

::: solution exr:ncvx-lean-cubic
$x^3$ 在 $0$ 处的导数是 $3 \cdot 0^2 = 0$，`simp` 证明了这一点。对于第二部分，假设 $0$ 是局部极小值点。`Metric.eventually_nhds_iff` 给出一个 $\varepsilon > 0$，使得对每个满足 $\lvert y \rvert < \varepsilon$ 的 $y$，都有 $0^3 \le y^3$。点 $y = -\varepsilon/2$ 满足 $y^3 = -(\varepsilon/2)^3 < 0$，`linarith` 由此推出矛盾。

```lean
import Mathlib

theorem ncvx_cube_critical :
    deriv (fun x : ℝ => x ^ 3) 0 = 0 ∧ ¬ IsLocalMin (fun x : ℝ => x ^ 3) 0 := by
  refine ⟨by simp, ?_⟩
  intro h
  obtain ⟨ε, hε, hball⟩ := Metric.eventually_nhds_iff.mp h
  have hy : dist (-(ε / 2)) (0 : ℝ) < ε := by
    rw [Real.dist_eq, sub_zero, abs_neg, abs_of_pos (half_pos hε)]
    linarith
  have h1 : (0 : ℝ) ^ 3 ≤ (-(ε / 2)) ^ 3 := hball hy
  have h2 : (-(ε / 2)) ^ 3 = -((ε / 2) ^ 3) := by ring
  have h3 : 0 < (ε / 2) ^ 3 := pow_pos (half_pos hε) 3
  rw [h2] at h1
  linarith
```
:::
