---
title: 投影到一个闭凸集
---

一种漏掉某项需求的饮食方案，可以用满足该需求的最接近的饮食方案来弥补。在 A1 中，子空间的最近点是正交投影（@thm:best-approximation）。本节说明：每个非空闭凸集都有最近点，最近点是唯一的，并且可以用一个角度来刻画。这里的范数是欧几里得范数。

::: theorem thm:cvxs-projection (投影到一个闭凸集)
设$C \subseteq \mathbb{R}^n$非空、闭且凸，并设$y \in \mathbb{R}^n$。

1. 对于所有$z \in C$，恰好有一个点$x \in C$具有$\lVert y - x \rVert \le \lVert y - z \rVert$。
2. 一个点$x \in C$是这个最近点当且仅当
$$ \langle y - x , z - x \rangle \le 0 \qquad \text{for all } z \in C . $$ {#eq:cvxs-obtuse}
:::

::: proof
存在性。选取$z_0 \in C$，并令$R = \lVert y - z_0 \rVert$。集合$C_R = C \cap \{ z : \lVert y - z \rVert \le R \}$是闭合且有界的，因此由@thm:heine-borel可知它是紧集，并包含$z_0$。连续函数$z \mapsto \lVert y - z \rVert$在$C_R$上取得最小值，该最小值在某点$x$处达到，依据@thm:extreme-value-rn。位于$C$之外的$C_R$上的点到其距离大于$R \ge \lVert y - x \rVert$，所以$x$是$C$中所有点中的最近点。

唯一性。设$x_1, x_2 \in C$，它们到$d$的距离都达到最小。它们的中点$m$在$C$中，且平行四边形恒等式$\lVert a + b \rVert^2 + \lVert a - b \rVert^2 = 2 \lVert a \rVert^2 + 2 \lVert b \rVert^2$取$a = y - x_1$和$b = y - x_2$给出
$$ \lVert y - m \rVert^2 = \tfrac12 \lVert y - x_1 \rVert^2 + \tfrac12 \lVert y - x_2 \rVert^2 - \tfrac14 \lVert x_1 - x_2 \rVert^2 = d^2 - \tfrac14 \lVert x_1 - x_2 \rVert^2 . $$
由于$\lVert y - m \rVert \ge d$，这迫使$x_1 = x_2$。

准则。设$x$是最近点，$z \in C$且$0 < t \le 1$。点$x + t (z - x)$在$C$中，所以
$$ \lVert y - x \rVert^2 \le \lVert y - x - t (z - x) \rVert^2 = \lVert y - x \rVert^2 - 2t \langle y - x, z - x \rangle + t^2 \lVert z - x \rVert^2 . $$
减去$\lVert y - x \rVert^2$，除以$2t$，并令$t \to 0$：由此得@eq:cvxs-obtuse。反过来，若$x \in C$满足@eq:cvxs-obtuse，则对每个$z \in C$，
$$ \lVert y - z \rVert^2 = \lVert y - x \rVert^2 - 2 \langle y - x, z - x \rangle + \lVert z - x \rVert^2 \ge \lVert y - x \rVert^2 . $$
:::

::: lean thm:cvxs-projection
:::

在带内积的完备空间里，例如 N6 第 8 章的$L^2$，闭有界集未必是紧集。在那里，最近点是极小化序列的极限，而平行四边形恒等式表明该序列是柯西序列。

::: definition def:cvxs-projection (投影到一个闭凸集)
设$C \subseteq \mathbb{R}^n$非空、闭且凸。将$y$映到它在$C$中最近点的映射$P_C \colon \mathbb{R}^n \to C$称为**凸集上的投影**，这里投影到$C$。它也叫度量投影。
:::

::: lean def:cvxs-projection
:::

条件@eq:cvxs-obtuse是说，在$P_C(y)$处朝向$y$的方向与朝向$C$中任意一点的方向之间的夹角至少是直角。@fig:cvxs-projection展示了这个钝角。若$y \in C$，则$P_C(y) = y$。

::: figure fig:cvxs-projection {fig=c4-cvxs-projection width=0.7}
$y = (3.6, 3.7)$到凸多边形$C$（顶点为$(0, 0)$、$(3, 0)$、$(4, 2)$、$(2, 3)$和$(0, 2)$）的投影是$P_C(y) = (3, 2.5)$，即边$x + 2y = 8$上的中点。向量$y - P_C(y) = (0.6, 1.2)$垂直于这条边。对每个$z \in C$，在$P_C(y)$处，$y$与$z$的夹角至少是直角。当$z = (0, 0)$时，内积$\langle y - P_C(y), z - P_C(y) \rangle$为$-4.8$。
:::

::: proposition prop:cvxs-nonexpansive (投影是非扩张的)
设$C$非空、闭且凸。对所有$y, y' \in \mathbb{R}^n$，有
$$ \lVert P_C(y) - P_C(y') \rVert \le \lVert y - y' \rVert . $$
:::

::: proof
设$x = P_C(y)$且$x' = P_C(y')$。分别取$z = x'$和$z = x$代入@eq:cvxs-obtuse，得
$$ \langle y - x, x' - x \rangle \le 0 , \qquad \langle y' - x', x - x' \rangle \le 0 . $$
两式相加：$\langle (y - y') - (x - x'), x' - x \rangle \le 0$，即$\lVert x - x' \rVert^2 \le \langle y - y', x - x' \rangle$。由柯西-施瓦茨不等式，右边至多是$\lVert y - y' \rVert \, \lVert x - x' \rVert$。当$\lVert x - x' \rVert$不为 0 时，用它去除。
:::

::: lean prop:cvxs-nonexpansive
:::

所以$P_C$是常数 1 的利普希茨映射，特别地，它是连续的。第 6 章的梯度法每一步之后都会作投影，这一性质使误差不会增大。

## 闭式投影

在@sec:cvxs-sets中目录所列的集合的投影有一个公式。每种情况均由@eq:cvxs-obtuse证明。

1. 盒子$\{ x : l \le x \le u \}$，其中$l \le u$。投影对每个坐标做截断：$P(y)_i = \min(\max(y_i, l_i), u_i)$。对盒子中的$z$，@eq:cvxs-obtuse的每一项$(y_i - x_i)(z_i - x_i)$都$\le 0$。例：$(2, -1, 0.5)$投影到$(1, 0, 0.5)$，该点在立方体$[0, 1]^3$中。
2. 球$\{ x : \lVert x - c \rVert \le r \}$。若$y$在球外，则$P(y) = c + r d / \lVert d \rVert$，其中$d = y - c$，这一点是$c$与$y$的线段与球面的交点。这里$y - x = (\lVert d \rVert - r) d / \lVert d \rVert$，且对球内的$z$，
$$ \Big\langle \frac{d}{\lVert d \rVert}, z - x \Big\rangle = \Big\langle \frac{d}{\lVert d \rVert}, z - c \Big\rangle - r \le \lVert z - c \rVert - r \le 0 . $$
3. 半空间$\{ x : \langle a, x \rangle \le \beta \}$，其中$a \ne 0$。若$\langle a, y \rangle > \beta$，则$P(y) = y - \frac{\langle a, y \rangle - \beta}{\lVert a \rVert^2} \, a$，即从$y$到超平面的垂足。距离为$(\langle a, y \rangle - \beta)/\lVert a \rVert$，如@prop:rn-distance-hyperplane所示。这里$y - x$是$a$的正倍数，且$\langle a, z - x \rangle = \langle a, z \rangle - \beta \le 0$。
4. 一个仿射集 $\{ x : Ax = b \}$，其中$m \times n$矩阵$A$的行向量线性无关。则$P(y) = y - A^{\mathsf T} (A A^{\mathsf T})^{-1} (Ay - b)$。这里$y - x = A^{\mathsf T} w$且$A(z - x) = 0$，所以$\langle y - x, z - x \rangle = 0$。
5. 一个子空间$V$。当$z$和$2x - z$都在$V$中时，对所有$z \in V$，@eq:cvxs-obtuse变为$\langle y - x, z - x \rangle = 0$，即$y - x \perp V$。这是A1（@def:orthogonal-projection）的正交投影。

前两种情况只需几行代码。`convex`包中的函数`ProjectBox`和`ProjectBall`可以实现这些功能。测试`TestNonexpansive`在球、长方体和下面的单纯形上，对500组随机点对验证了@prop:cvxs-nonexpansive。

::: algorithm alg:cvxs-project-box-ball (到长方体和到球的投影) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
1. 长方体：对$i = 1, \dots, n$：$x_i \leftarrow \min(\max(y_i, l_i), u_i)$
2. 球：$d \leftarrow y - c$
3. 如果$\lVert d \rVert \le r$：返回$y$，否则返回$c + r d / \lVert d \rVert$
:::

```go file=examples/C4/convex/convex.go region=project-box-ball
x := make([]float64, len(y))
for i, v := range y {
    x[i] = math.Min(math.Max(v, lo[i]), hi[i]) // clip each coordinate to [lo_i, hi_i]
}
```

## 投影到单纯形上

@eq:cvxs-simplex的标准单纯形$\Delta_n$没有这种形式的公式，但它的投影几乎同样简单：将所有坐标减去同一个数$\tau$，再把负坐标截为0。

::: proposition prop:cvxs-simplex-projection (投影到单纯形上) {lean="none: the formula for the projection on the simplex needs a long sorting argument that Mathlib does not have"}
设$y \in \mathbb{R}^n$。满足$\sum_{i=1}^n \max(y_i - \tau, 0) = 1$的数$\tau$存在且唯一，并且
$$ P_{\Delta_n}(y)_i = \max(y_i - \tau, 0) \qquad (i = 1, \dots, n) . $$ {#eq:cvxs-simplex-projection}
设$u_1 \ge u_2 \ge \dots \ge u_n$是$y$的坐标按从大到小排列的结果，并设$S_k = u_1 + \dots + u_k$。满足$u_k > (S_k - 1)/k$的数$k$恰好是$1, 2, \dots, k^*$，其中$k^* \ge 1$，且$\tau = (S_{k^*} - 1)/k^*$。
:::

::: proof
函数$g(\tau) = \sum_i \max(y_i - \tau, 0)$连续且不增。它在$\tau \ge \max_i y_i$处为0，当$\tau \to -\infty$时趋近于$\infty$，在正值区间内严格递减。因此$g(\tau) = 1$有且仅有一个解。设$x$为点@eq:cvxs-simplex-projection。则$x \ge 0$且$\sum_i x_i = g(\tau) = 1$，所以$x \in \Delta_n$。若$x_i > 0$，则$y_i - x_i = \tau$。若$x_i = 0$，则$y_i \le \tau$且$y_i - x_i = y_i \le \tau$。对于$z \in \Delta_n$，由此可得
$$ \langle y - x, z \rangle = \sum_i (y_i - x_i) z_i \le \tau \sum_i z_i = \tau \qquad \text{and} \qquad \langle y - x, x \rangle = \sum_{x_i > 0} \tau x_i = \tau , $$
所以$\langle y - x, z - x \rangle \le 0$，从而由@thm:cvxs-projection得$x = P_{\Delta_n}(y)$。

要得到这个算法，令$h(k) = k u_k - S_k + 1$，于是$u_k > (S_k - 1)/k$当且仅当$h(k) > 0$。那么$h(1) = 1$，并且
$$ h(k + 1) - h(k) = (k + 1) u_{k+1} - u_{k+1} - k u_k = k (u_{k+1} - u_k) \le 0 , $$
所以$h$单调不增，满足$h(k) > 0$的$k$正是$1, \dots, k^*$。令$\tau = (S_{k^*} - 1)/k^*$。由$h(k^*) > 0$得$u_{k^*} > \tau$。若$k^* < n$，则由$h(k^* + 1) \le 0$得$k^* u_{k^*+1} \le S_{k^*} - 1$，即$u_{k^*+1} \le \tau$。因此恰好有最大的$k^*$个坐标大于$\tau$，且$g(\tau) = S_{k^*} - k^* \tau = 1$。
:::

当$y = (1, 1, 1)$时，$k^* = 3$、$\tau = \frac23$，且$P(y) = (\frac13, \frac13, \frac13)$。当$y = (0.5, 1.5, -1)$时，$k^* = 1$、$\tau = \frac12$，且$P(y) = (0, 1, 0)$。该算法出现在 M. Held、P. Wolfe 和 H. Crowder 关于次梯度法的论文中[@held1974]。

::: algorithm alg:cvxs-project-simplex (通过排序把向量投影到标准单纯形上) {lean="none: the routine works with floating point numbers and sorts them, and Mathlib has no specification for its output"}
1. 把$y$的坐标排序，得到$u_1 \ge \dots \ge u_n$；$S \leftarrow 0$
2. 对$k = 1, \dots, n$：
3. | $S \leftarrow S + u_k$, $t \leftarrow (S - 1)/k$
4. | 如果$u_k > t$：$\tau \leftarrow t$
5. 返回$x$，其中$x_i = \max(y_i - \tau, 0)$
:::

排序耗费$O(n \log n)$次操作，其余步骤耗费$O(n)$次。由于满足$u_k > t$的$k$排在最前面，最后保留的$t$就是$\tau$。函数`ProjectSimplex`运行该算法，测试`TestProjectSimplex`检验上面的两个例子。测试`TestProjectSimplexCriterion`在顶点$e_1, \dots, e_n$处对200个随机点检验@eq:cvxs-obtuse；这已经足够，因为每个$z \in \Delta_n$都是顶点的凸组合，且@eq:cvxs-obtuse关于$z$是仿射的。这只是一个例子。

```go file=examples/C4/convex/convex.go region=project-simplex
n := len(y)
u := append([]float64(nil), y...)
sort.Sort(sort.Reverse(sort.Float64Slice(u))) // u₁ ≥ u₂ ≥ ... ≥ uₙ
sum, tau := 0.0, 0.0
for k := 1; k <= n; k++ {
    sum += u[k-1]
    t := (sum - 1) / float64(k) // the threshold if the k largest coordinates stay positive
    if u[k-1]-t > 0 {
        tau = t // the largest such k gives τ
    }
}
x := make([]float64, n)
for i, v := range y {
    x[i] = math.Max(v-tau, 0)
}
```

::: check chk:cvxs-projection
1. 将$(2, 3)$投影到长方体$[0, 1] \times [0, 2]$上，也投影到以$(0, 0)$为中心、半径为2的圆盘上。
2. 将$(1, 2, 3)$投影到半空间$x_1 + x_2 + x_3 \le 3$上。
3. 将$(2, 0, -1)$和$(0.4, 0.3, 0.2)$投影到$\Delta_3$上。
:::
