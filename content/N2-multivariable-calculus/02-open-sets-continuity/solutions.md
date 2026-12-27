---
title: 答案与解法
---

## 自测

::: answer chk:top-open-sets
1. 该集合是从开圆盘中删去线段$x = 0$后得到的。它是开集：它是开圆盘与开集$\{x \ne 0\}$的交。它不是闭集，因为点$(1/k, 0)$都在其中，而它们的极限点$(0, 0)$不在。
2. 内部为空，因为线段上任一点周围的每个球都含有满足$y \ne 0$的点。闭包是$[0, 1] \times \{0\}$，边界也是$[0, 1] \times \{0\}$。
:::

::: answer chk:top-sequences
1. 各坐标分别趋于$1/2$和$1$，因此由@prop:coordinatewise-convergence可知极限为$(1/2, 1)$。
2. 点$(1 - 1/k, 0)$都位于该圆盘内，并趋于$(1, 0)$，而该点不在其内。由@prop:top-closed-sequences该圆盘不是闭集。
:::

::: answer chk:top-compact
正方形是闭且有界的，因此是紧集。直线无界。实心椭圆$x^2 + 4y^2 \le 4$是闭集，且包含在$\overline{B}(\mathbf{0}, 2)$内，因此是紧集。集合$\{1/k\}$有界但不是闭集，因为其极限点0不在其中，因此不是紧集。
:::

::: answer chk:top-continuity
1. 在集合$\{(x, y) : x \ne y\}$上，作为多项式之商。
2. 不对。在$x$轴上的值是1，而在$y$轴上的值是$-1$。
:::

::: answer chk:top-extreme
1. 在$[0, 1]^2$上最大值是$f(1, 1) = 2$。在开正方形上$f < 2$，但$f$可以取任意接近2的值，因此没有最大值。
2. 是：$|\sin(x + y) - \sin(u + v)| \le |x - u| + |y - v| \le \sqrt 2 \, \lVert (x, y) - (u, v) \rVert$，所以$\delta = \varepsilon / \sqrt 2$可行。
:::

::: answer chk:top-connected
1. 它是凸的：如果$y_1 > x_1^2$和$y_2 > x_2^2$，则由$t \mapsto t^2$的凸性可知点$(1 - s)(x_1, y_1) + s(x_2, y_2)$满足$(1 - s)y_1 + s y_2 > (1 - s)x_1^2 + s x_2^2 \ge \big((1 - s)x_1 + s x_2\big)^2$。因此它是路径连通的。
2. 不对。函数$x^2 - y^2$是连续的，在$(1, 0)$处取值为$1$，在$(0, 1)$处取值为$-1$，但在该集合上永不等于0。
:::

## 练习题

::: solution exr:top-open-closed-practice
1. 都不是。点$(1, 0)$属于该集合，但它周围的每个球都包含具有$y < 0$的点。诸点$(1/k, 1)$属于该集合，并趋于$(0, 1)$，而它不属于该集合。不紧致，因为它是无界的。
2. 是闭集，因为它是连续函数的水平集$\{x^2 + y^2 = 1\}$；它也是开集。它有界，因此是紧集。
3. 是闭集，不是开集。在$\mathbb{Z}^2$外的每一点$\mathbf{p}$到$\mathbb{Z}^2$中最近点的距离$r$为正，并且$B(\mathbf{p}, r)$与$\mathbb{Z}^2$不相交。它无界，因此不是紧集。
4. 是开集，因为$\{0 < x\} \cap \{x < 1\}$。它不是闭集，也不是紧集。
5. 是闭集，因为它是四个闭集$\{x + y + z \le 1\}$、$\{x \ge 0\}$、$\{y \ge 0\}$和$\{z \ge 0\}$的交。每个坐标都在$[0, 1]$内，因此该集合有界且紧致。它不是开集。
:::

::: solution exr:top-interior-practice
1. 这个集合是开集，因此它的内部就是它本身。它的闭包是闭单位圆盘，它的边界是单位圆加上原点。
2. 内部是半平面$\{y > 0\}$，因为以原点为中心的每个邻域都包含满足$y < 0$的点。闭包是$\{y \ge 0\}$，边界是$x$轴。
3. 内部是空集。闭包是这个集合加上原点，因为$(1/k, 0) \to (0, 0)$以及集合外的每一个其他点都有一个不包含它的邻域。边界就是闭包。
:::

::: solution exr:top-sequence-practice
1. $(0, e)$，因为$(1 + 1/k)^k \to e$由N1得出。
2. $(0, 0, 1)$，因为 $|\sin k / k| \le 1/k$。
3. $\cos(\pi k) = (-1)^k$，因此第一个坐标没有极限，序列也没有极限。偶数项趋近于$(1, 0)$，奇数项趋近于$(-1, 0)$。
:::

::: solution exr:top-continuity-practice
1. 在$x^2 + y^2 \ne 1$所表示的点的集合上，即单位圆之外的平面。
2. 该函数在$(1, 2)$处连续，因此极限为$(2 - 2)/3 = 0$。
3. 由$x = r\cos\theta$和$y = r\sin\theta$可知，商为$r \cos^3\theta$，其绝对值至多为$r = \lVert (x, y) \rVert$。因此$\delta = \varepsilon$成立。
:::

::: solution exr:top-connected-practice
1. 凸的，因此是路径连通的。
2. 不凸：点$(1/2, 1/2)$是$(1, 0)$与$(0, 1)$的中点，但不在集合内。路径连通：每个点都沿其轴线与原点相连。
3. 都不是。函数$f(x, y) = x$在双曲线上取到$1$和$-1$，但取不到0，因为$xy = 1$迫使$x \ne 0$。
4. 不凸：从$(-2, 0)$到$(2, 0)$的线段经过原点。路径连通：沿射线和半径为2的圆周移动，如同@sec:top-connected中环形区域的情况。
:::

::: solution exr:top-closure-ball
设$\lVert \mathbf{x} - \mathbf{a} \rVert \le r$，并取$\mathbf{x}_t = \mathbf{a} + t(\mathbf{x} - \mathbf{a})$，其中$0 \le t < 1$。则$\lVert \mathbf{x}_t - \mathbf{a} \rVert = t \lVert \mathbf{x} - \mathbf{a} \rVert < r$，所以$\mathbf{x}_t \in B(\mathbf{a}, r)$，且当$t \to 1$时$\lVert \mathbf{x}_t - \mathbf{x} \rVert = (1 - t)\lVert \mathbf{x} - \mathbf{a} \rVert \to 0$。所以$\mathbf{x}$是球内点列的极限，由@prop:top-closed-sequences它位于球的闭包中。因此$\overline{B}(\mathbf{a}, r)$在闭包中。反之，$\overline{B}(\mathbf{a}, r)$是闭集且包含$B(\mathbf{a}, r)$，所以由@prop:top-interior-closure它包含闭包。开球是开集，因此就是它自身的内部，边界是$\overline{B}(\mathbf{a}, r) \setminus B(\mathbf{a}, r)$，即球面。
:::

::: solution exr:top-unions-fail
1. $F_k = [1/k, 1]$。并集是$(0, 1]$，它不是闭集。
2. $U_k = B(\mathbf{0}, 1/k)$。交集是$\{\mathbf{0}\}$，它不是开集。
3. 并集是开球$B(\mathbf{0}, 1)$：每个满足$\lVert \mathbf{x} \rVert < 1$的点，当$k$足够大时满足$\lVert \mathbf{x} \rVert \le 1 - 1/k$；而没有满足$\lVert \mathbf{x} \rVert \ge 1$的点属于该并集。因此它是开集，不是闭集。
:::

::: solution exr:top-limits-two-var
1. 极限不存在。在直线$y = mx$上值为$m / (1 + m^2)$，它依赖于$m$。
2. 极限为0，因为由$x^2 \le x^2 + y^2$得到$0 \le x^2 y^2 / (x^2 + y^2) \le y^2$。
3. 极限不存在。在坐标轴上值为0，在抛物线$y = x^2$上值为$x^4 / (2x^4) = 1/2$。
4. 极限是1。令$t = x^2 + y^2$；则$t \to 0$，且当$t \to 0$时$(\sin t)/t \to 1$。
:::

::: solution exr:top-extension
由$r = \lVert (x, y) \rVert$可知$|x|^3 \le r x^2$和$|y|^3 \le r y^2$，因此$|f(x, y)| \le r (x^2 + y^2) / r^2 = r$。所以原点处的极限为0。由$f(0, 0) = 0$可知函数在原点连续，而在其他点作为多项式商也是连续的。函数@ex:top-limit-along-lines在原点无极限，因此无论取何值，都无法使其在原点连续。
:::

::: solution exr:top-graph-closed
1. 函数$h(x, y) = y - g(x)$在$\mathbb{R}^2$上连续，由@prop:top-continuity-rules可知；其图像为$h^{-1}(\{0\})$，由@prop:top-preimages可知它是闭集。
2. 该区域是$h^{-1}\big((0, \infty)\big)$，它是开集。
3. 设$g(x) = 1/x$，其中$x \ne 0$，并设$g(0) = 0$。图像是双曲线$xy = 1$与原点之并，即两个闭集的并，因此是闭集。
:::

::: solution exr:top-uniform-practice
1. 由反三角不等式可知，$\big| \lVert \mathbf{x} \rVert - \lVert \mathbf{y} \rVert \big| \le \lVert \mathbf{x} - \mathbf{y} \rVert$，因此$\delta = \varepsilon$成立。
2. 取$\mathbf{x}_k = (1/k, 0)$和$\mathbf{y}_k = (1/(k + 1), 0)$得$k \ge 2$。它们的距离趋于0，但$f(\mathbf{y}_k) - f(\mathbf{x}_k) = (k + 1)^2 - k^2 = 2k + 1 \ge 1$。所以没有$\delta$适用于$\varepsilon = 1$。
3. 是的，环形区域是闭且有界的，因此是紧致的，且$f$在其上连续。由@thm:uniform-continuity-rn可知，它在此区域上是一致连续的。
:::

::: solution exr:top-compact-lean
Mathlib 为每个 proper 度量空间证明了这两个命题，而`EuclideanSpace ℝ (Fin 2)`就是其中之一：

```lean
example (a : EuclideanSpace ℝ (Fin 2)) (r : ℝ) :
    IsCompact (Metric.closedBall a r) :=
  isCompact_closedBall a r

example (K : Set (EuclideanSpace ℝ (Fin 2)))
    (hc : IsClosed K) (hb : Bornology.IsBounded K) : IsCompact K :=
  Metric.isCompact_of_isClosed_isBounded hc hb
```

度量空间是 proper 的，当且仅当每个闭球都是紧致的，因此第一个命题就是定义，第二个命题成立是因为有界集包含在某个闭球中。Mathlib 证明了每个有限维实赋范空间都是 proper 的，其证明归结为闭有界区间的紧致性，如@thm:bolzano-weierstrass-rn所示。@thm:heine-borel的两个方向合起来构成`Metric.isCompact_iff_isClosed_bounded`。
:::

::: hint exr:top-image-compact
1. 设$(\mathbf{y}_k)$是$\mathbf{f}(K)$中的一个序列，并选取$\mathbf{x}_k \in K$满足$\mathbf{f}(\mathbf{x}_k) = \mathbf{y}_k$。$(\mathbf{x}_k)$的一个子列在$K$中收敛；应用$\mathbf{f}$。
2. 集合$f(K) \subseteq \mathbb{R}$是紧集，因此有界且闭。它的上确界是$f(K)$中点列的极限，所以位于$f(K)$中。
3. 将双曲线 $xy = 1$ 沿 $(x, y) \mapsto x$ 投影到 $x$ 轴上。像为 $\mathbb{R} \setminus \{0\}$。
:::

::: hint exr:top-distance-closed-set
1. 对每一个$\mathbf{y} \in F$，$d_F(\mathbf{x}) \le \lVert \mathbf{x} - \mathbf{y} \rVert \le \lVert \mathbf{x} - \mathbf{z} \rVert + \lVert \mathbf{z} - \mathbf{y} \rVert$。取$\mathbf{y}$的下确界，然后交换$\mathbf{x}$和$\mathbf{z}$。
2. 固定$\mathbf{y}_0 \in F$。$F$的下确界等于紧集$F \cap \overline{B}(\mathbf{x}, \lVert \mathbf{x} - \mathbf{y}_0 \rVert)$上的下确界，且@thm:extreme-value-rn适用。
3. 使用第2条。
4. 由第3部分可知，函数$d_F$在$K$上连续且为正，因此它在$K$上有正的最小值$\delta$。对于两个闭集，取$x$轴和双曲线$xy = 1$。
:::

::: hint exr:top-open-connected
若$\mathbf{b} \in V$和$B(\mathbf{b}, r) \subseteq U$，则球上的每一点都与$\mathbf{b}$连成一条线段，因而也连到$\mathbf{a}$：将两条路径依次连接。所以$V$是开集。若$\mathbf{b} \in U \setminus V$和$B(\mathbf{b}, r) \subseteq U$，则球上任一点都不在$V$中，由同样的论证可知。集合$V$包含$\mathbf{a}$，所以$U \setminus V$为空集。
:::

::: hint exr:top-sine-curve
1. 映射$x \mapsto (x, \sin(1/x))$在每个区间$[s, 1]$上构成一条路径。对于闭包，点$(1/(2\pi k + \theta), \sin\theta)$趋近于$(0, \sin\theta)$。
2. 假设$\boldsymbol{\gamma} = (\gamma_1, \gamma_2)$是一条这样的路径，设$t_0$为最大的$t$，满足$\gamma_1(t) = 0$。对于$t > t_0$，点$\boldsymbol{\gamma}(t)$位于$G$内。在每个区间$(t_0, t_0 + \delta)$中，函数$\gamma_1$取遍某个$(0, \eta)$内的所有值，由@thm:intermediate-value可知，因此$\gamma_2$在此区间内同时取到值$1$和$-1$。这与$\gamma_2$在$t_0$处的连续性相矛盾。
:::

::: hint exr:top-lebesgue-number
1. 如果不是这样，存在点 $\mathbf{x}_k \in K$，使得没有任何一个集合 $\mathcal{U}$ 包含 $B(\mathbf{x}_k, 1/k)$。一个子列收敛于某个 $\mathbf{x} \in K$，且 $B(\mathbf{x}, r) \subseteq U$ 对某些 $U \in \mathcal{U}$ 和 $r > 0$ 成立。当 $k_j$ 足够大时，$B(\mathbf{x}_{k_j}, 1/k_j) \subseteq B(\mathbf{x}, r)$。
2. 逐个选取$K$中的点$\mathbf{x}_1, \mathbf{x}_2, \dots$，只要球$B(\mathbf{x}_i, \lambda)$还未覆盖$K$，就使每个新选的点到此前各点的距离至少为$\lambda$。若这一过程永不停止，则该序列没有收敛的子列。当过程停止时，每个球$B(\mathbf{x}_i, \lambda)$都包含于$\mathcal{U}$中的某个集合，而这有限多个集合覆盖了$K$。
:::
