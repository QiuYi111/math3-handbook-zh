---
title: 练习
---

::: exercise exr:top-open-closed-practice {level=1}
对每个集合，判断它是开集、闭集、既开又闭，还是既不开也不闭，并判断它是否为紧集。每种情况都要说明理由。

1. $\{(x, y) : x > 0, \ y \ge 0\}$在$\mathbb{R}^2$中。
2. 圆 $\{(x, y) : x^2 + y^2 = 1\}$。
3. 具有整数坐标的点的集合$\mathbb{Z}^2$。
4. 条带 $\{(x, y) : 0 < x < 1\}$。
5. 集合 $\{(x, y, z) : x + y + z \le 1, \ x, y, z \ge 0\}$。
:::

::: exercise exr:top-interior-practice {level=1}
求$\mathbb{R}^2$中每个集合的内部、闭包和边界。

1. 去心圆盘 $\{(x, y) : 0 < x^2 + y^2 < 1\}$。
2. 集合 $\{(x, y) : y > 0\} \cup \{(0, 0)\}$。
3. 集合 $\{(1/k, 0) : k = 1, 2, 3, \dots\}$。
:::

::: exercise exr:top-sequence-practice {level=1}
求$\mathbb{R}^2$或$\mathbb{R}^3$中每个数列的极限，或证明它没有极限。

1. $\mathbf{x}_k = \big( 1/k, \ (1 + 1/k)^k \big)$.
2. $\mathbf{x}_k = \big( (\sin k)/k, \ 2^{-k}, \ k/(k + 1) \big)$.
3. $\mathbf{x}_k = \big( \cos(\pi k), \ 1/k \big)$. 找到两个极限不同的子列。
:::

::: exercise exr:top-continuity-practice {level=1}
1. $f(x, y) = \dfrac{x^2 + y}{x^2 + y^2 - 1}$在哪里连续？
2. 求 $\lim_{(x, y) \to (1, 2)} \dfrac{xy - 2}{x + y}$。
3. 证明 $\lim_{(x, y) \to (0, 0)} \dfrac{x^3}{x^2 + y^2} = 0$。使用极坐标。
:::

::: exercise exr:top-connected-practice {level=1}
判断$\mathbb{R}^2$中这些集合哪些是凸集，哪些是路径连通的。

1. 闭正方形$[0, 1]^2$。
2. 两条坐标轴的并集 $\{(x, y) : xy = 0\}$。
3. 双曲线 $\{(x, y) : xy = 1\}$。
4. 去掉闭单位圆盘的平面。
:::

::: exercise exr:top-closure-ball {level=2}
设$\mathbf{a} \in \mathbb{R}^n$和$r > 0$。证明开球$B(\mathbf{a}, r)$的闭包是闭球$\overline{B}(\mathbf{a}, r)$，其边界是球面$\{\mathbf{x} : \lVert \mathbf{x} - \mathbf{a} \rVert = r\}$。提示：考虑满足$t < 1$且接近 1 的点$\mathbf{a} + t(\mathbf{x} - \mathbf{a})$。
:::

::: exercise exr:top-unions-fail {level=2}
1. 给出$\mathbb{R}$的一列闭集$F_1, F_2, \dots$，使它们的并不是闭集。
2. 给出$\mathbb{R}^2$的一列开集$U_1, U_2, \dots$，使它们的交集不是开集。
3. 当$k \ge 1$时，闭球$\overline{B}(\mathbf{0}, 1 - 1/k)$的并集是开集、闭集，还是两者都不是？
:::

::: exercise exr:top-limits-two-var {level=2}
求每个极限在$(0, 0)$处的值，或证明其不存在。

1. $\dfrac{xy}{x^2 + y^2}$.
2. $\dfrac{x^2 y^2}{x^2 + y^2}$.
3. $\dfrac{x^2 y}{x^4 + y^2}$.
4. $\dfrac{\sin(x^2 + y^2)}{x^2 + y^2}$.
:::

::: exercise exr:top-extension {level=2}
设$f(x, y) = \dfrac{x^3 - y^3}{x^2 + y^2}$，其中$(x, y) \ne (0, 0)$。证明$f$在原点处有极限，并证明令$f(0, 0)$等于该极限时，$f$在$\mathbb{R}^2$上连续。然后证明题@ex:top-limit-along-lines中的函数不存在这样的连续延拓。
:::

::: exercise exr:top-graph-closed {level=2}
设$g \colon \mathbb{R} \to \mathbb{R}$连续。

1. 证明图像$\{(x, g(x)) : x \in \mathbb{R}\}$在$\mathbb{R}^2$中是闭集。利用@prop:top-preimages和函数$(x, y) \mapsto y - g(x)$。
2. 证明位于图形上方的区域$\{(x, y) : y > g(x)\}$是开集。
3. 给出一个不连续但图像是闭集的函数$g$。
:::

::: exercise exr:top-uniform-practice {level=2}
1. 证明$\mathbf{x} \mapsto \lVert \mathbf{x} \rVert$在$\mathbb{R}^n$上是一致连续的。
2. 证明$f(x, y) = 1/(x^2 + y^2)$在去心圆盘$\{0 < x^2 + y^2 < 1\}$上不是一致连续的。
3. 第 2 问中的$f$在圆环$\{1/4 \le x^2 + y^2 \le 1\}$上是一致连续的吗？
:::

::: exercise exr:top-compact-lean {level=2 lean=true}
在 Mathlib 中，闭球 $\overline{B}(\mathbf{a}, r)$是 `Metric.closedBall a r`，当 `IsCompact K`成立时，集合 `K`是紧集。用 Lean 证明：每个 `EuclideanSpace ℝ (Fin 2)`的闭球都是紧集。然后证明：该空间中每个闭且有界的集合都是紧集，如 @thm:heine-borel所示。
:::

::: lean exr:top-compact-lean
:::

::: exercise exr:top-image-compact {level=3}
设$K \subseteq \mathbb{R}^n$是紧集，且$\mathbf{f} \colon K \to \mathbb{R}^m$是连续函数。

1. 证明像$\mathbf{f}(K)$是紧集。
2. 由第1部分及$\mathbb{R}$中非空紧集包含其上确界这一事实，推导出@thm:extreme-value-rn。
3. 举例说明：连续映射下，闭集的像不一定闭。
:::

::: exercise exr:top-distance-closed-set {level=3}
设$F \subseteq \mathbb{R}^n$是非空闭集，并令$d_F(\mathbf{x}) = \inf \{ \lVert \mathbf{x} - \mathbf{y} \rVert : \mathbf{y} \in F \}$。

1. 证明 $|d_F(\mathbf{x}) - d_F(\mathbf{z})| \le \lVert \mathbf{x} - \mathbf{z} \rVert$，所以 $d_F$是一致连续的。
2. 证明下确界能取到：存在$\mathbf{y} \in F$，使得$\lVert \mathbf{x} - \mathbf{y} \rVert = d_F(\mathbf{x})$。
3. 证明 $d_F(\mathbf{x}) = 0$ 当且仅当 $\mathbf{x} \in F$。
4. 设$K$是紧集，$F$是闭集，且$K \cap F$是空集。证明存在$\delta > 0$，使得对任意$\mathbf{x} \in K$和$\mathbf{y} \in F$，都有$\lVert \mathbf{x} - \mathbf{y} \rVert \ge \delta$。说明对两个不相交的闭集，这一结论不成立。
:::

::: exercise exr:top-open-connected {level=3}
设$U \subseteq \mathbb{R}^n$是非空的开集，且假设$U$不能表示为两个不相交的非空开集的并。证明$U$是路径连通的。固定$\mathbf{a} \in U$，令$V$为$U$中能通过$U$内的路径与$\mathbf{a}$相连的点的集合。证明$V$和$U \setminus V$都是开集。
:::

::: exercise exr:top-sine-curve {level=3}
设 $G = \{(x, \sin(1/x)) : 0 < x \le 1\}$，设 $A = G \cup \{(0, y) : -1 \le y \le 1\}$。

1. 证明$G$是路径连通的，且$A$是$G$的闭包，因此$A$是紧致的。
2. 证明在$A$中不存在连接$(0, 0)$到$(1, \sin 1)$的路径。
:::

::: exercise exr:top-lebesgue-number {level=4 source=lebesgue1904}
设$K \subseteq \mathbb{R}^n$是紧集，设$\mathcal{U}$是一族开集，其并集包含$K$。

1. 证明存在数$\lambda > 0$，使得对每个$\mathbf{x} \in K$，球$B(\mathbf{x}, \lambda)$都包含在$\mathcal{U}$的某个集合中。这样的$\lambda$称为覆盖的勒贝格数。
2. 由此证明：$\mathcal{U}$中有限多个集合覆盖$K$。
:::
