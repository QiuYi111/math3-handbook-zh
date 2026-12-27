---
title: 分离与支撑超平面
---

本章开头，直线$3x + 2y = 7$把所有可行饮食点放在一侧，把所有更便宜的点放在另一侧。一条直线（在$\mathbb{R}^n$中称为超平面）把两个集合分在两侧，是本卷的主要工具。投影到此集合（@sec:cvxs-projection）是产生这种结构的方法。

::: definition def:cvxs-separating-hyperplane (分离超平面)
设$A, B \subseteq \mathbb{R}^n$。超平面$H = \{ x : \langle a, x \rangle = \beta \}$（其中$a \ne 0$）称为$A$和$B$的**分离超平面**，如果
$$ \langle a, x \rangle \le \beta \ \text{ for all } x \in A \qquad \text{and} \qquad \langle a, x \rangle \ge \beta \ \text{ for all } x \in B . $$
当在 $A$ 上有 $\varepsilon > 0$ 与 $\langle a, x \rangle \le \beta - \varepsilon$，在 $B$ 上有 $\langle a, x \rangle \ge \beta + \varepsilon$ 时，它严格地将它们分开。
:::

::: lean def:cvxs-separating-hyperplane
:::

每个超平面都是某个非零线性泛函$f$（@prop:dual-hyperplane）的水平集$\{ f = \beta \}$，并且在$\mathbb{R}^n$上，$f(x) = \langle a, x \rangle$。因此，如果$f$在一个集合上不超过$\beta$，在另一个集合上不小于$\beta$，那么该超平面就分离这两个集合。

## 将一个点与一个闭凸集分离

::: theorem thm:cvxs-separation (将点与闭凸集分离)
设$C \subseteq \mathbb{R}^n$非空、闭且凸，并设$y \notin C$。令$x = P_C(y)$，$a = y - x$。则$a \ne 0$，并且
$$ \langle a, z \rangle \le \langle a, x \rangle < \langle a, y \rangle \qquad \text{for all } z \in C . $$ {#eq:cvxs-separation}
所以经过$x$与$y$中点的超平面$\langle a, z \rangle = \langle a, \frac12 (x + y) \rangle$严格地将$C$与$\{ y \}$分开。
:::

::: proof
由于$y \notin C$和$x \in C$，得$a \ne 0$。准则@eq:cvxs-obtuse说明$\langle a, z - x \rangle \le 0$对$z \in C$成立，这是第一个不等式。第二个是$\langle a, y - x \rangle = \lVert a \rVert^2 > 0$。函数$\langle a, \cdot \rangle$在中点处的值为$\langle a, x \rangle + \frac12 \lVert a \rVert^2$，所以$\varepsilon = \frac12 \lVert a \rVert^2$在@def:cvxs-separating-hyperplane中成立。
:::

::: lean thm:cvxs-separation
:::

@fig:cvxs-separation展示了单位圆盘外一点的定理。

::: figure fig:cvxs-separation {fig=c4-cvxs-separation width=0.7}
点$y = (2.4, 1.8)$位于单位圆盘$C$之外，其投影为$P_C(y) = (0.8, 0.6)$。直线$\langle a, z \rangle = 4$具有$a = y - P_C(y) = (1.6, 1.2)$，经过间隙的中点。在$C$、$\langle a, z \rangle \le 2$和$\langle a, y \rangle = 6$上，因此该直线严格地将$y$与$C$分开。
:::

该定理首先给出了闭凸集的一个刻画。闭凸集由它的点定义，但它也由包含它的半空间围成。

::: proposition prop:cvxs-intersection-halfspaces (闭凸集是若干半空间的交)
非空闭凸集$C \subseteq \mathbb{R}^n$是包含它的所有闭半空间的交集。
:::

::: proof
每个这样的半空间都包含$C$，所以$C$在它们的交中。如果$y \notin C$，则@thm:cvxs-separation的$\{ z : \langle a, z \rangle \le \langle a, x \rangle \}$号半空间包含$C$但不包含$y$，所以$y$不在交中。
:::

::: lean prop:cvxs-intersection-halfspaces
:::

对于$C = \mathbb{R}^n$，半空间的族为空，按通常的约定，它的交为$\mathbb{R}^n$。对于闭凸锥，可以取过0的半空间，这给出对偶的对偶。我们先描述到锥上的投影。

::: lemma lem:cvxs-cone-projection (投影到一个闭凸锥上)
设$K$是闭凸锥，$b \in \mathbb{R}^n$，$x \in K$。则$x = P_K(b)$当且仅当
$$ \langle b - x, x \rangle = 0 \qquad \text{and} \qquad \langle b - x, z \rangle \le 0 \ \text{ for all } z \in K . $$ {#eq:cvxs-cone-projection}
:::

::: proof
若@eq:cvxs-cone-projection成立，则$\langle b - x, z - x \rangle = \langle b - x, z \rangle \le 0$对$z \in K$成立，故$x = P_K(b)$由@thm:cvxs-projection得证。反之设$x = P_K(b)$。点$z = 0$和$z = 2x$在$K$中，且@eq:cvxs-obtuse给出$\langle b - x, -x \rangle \le 0$和$\langle b - x, x \rangle \le 0$。所以$\langle b - x, x \rangle = 0$，进而@eq:cvxs-obtuse变为$\langle b - x, z \rangle \le 0$。
:::

::: lean lem:cvxs-cone-projection
:::

::: proposition prop:cvxs-bidual-cone (对偶锥的对偶)
如果$K \subseteq \mathbb{R}^n$是闭凸锥，则$K^{**} = K$。
:::

::: proof
若$x \in K$且$y \in K^*$，则$\langle x, y \rangle \ge 0$，所以$x \in K^{**}$。反之，设$b \notin K$，令$x = P_K(b)$并取$y = x - b \ne 0$。由@lem:cvxs-cone-projection，对所有$z \in K$都有$\langle y, z \rangle \ge 0$，所以$y \in K^*$，并且
$$ \langle y, b \rangle = \langle y, x \rangle - \langle y, y \rangle = 0 - \lVert y \rVert^2 < 0 . $$
所以$b \notin K^{**}$。
:::

::: lean prop:cvxs-bidual-cone
:::

例如，由$(1, 0)$和$(1, 1)$生成的锥的对偶的对偶仍然是该锥。一般地，$K^{**}$是包含$K$的最小凸锥的闭包。

## 分离两个凸集

@thm:cvxs-separation的证明用到了一个点和一个闭集。两个不相交的闭凸集可以任意接近，例如区域$\{ (x, y) : x > 0 , \ xy \ge 1 \}$和$x$轴就是如此，这时没有超平面能严格分离它们。如果其中一个集合$K$是紧集而另一个$D$是闭集，这种情况就不会发生：此时$K - D$是闭集，把@thm:cvxs-separation用于$0 \notin K - D$就得到严格分离[@rockafellar1970, 推论 11.4.2]。

## 支撑超平面

@thm:cvxs-separation的分离超平面移动到集合时，$y$移动到该集合。在极限情况下，它触及集合的一个边界点。

::: definition def:cvxs-supporting-hyperplane (支撑超平面)
设$C \subseteq \mathbb{R}^n$和$x_0 \in \mathbb{R}^n$。满足$a \ne 0$的超平面$\{ x : \langle a, x \rangle = \langle a, x_0 \rangle \}$称为$C$在$x_0$处的**支撑超平面**，如果对所有$z \in C$都有$\langle a, z \rangle \le \langle a, x_0 \rangle$。
:::

::: lean def:cvxs-supporting-hyperplane
:::

所以$C$位于该超平面的两个闭半空间之一，并且超平面经过$x_0$。通常$x_0$是$C$的边界点。@fig:cvxs-supporting表明，在顶点处可以有多个支撑超平面，而在边界的光滑点处只有一个，即切线。

::: figure fig:cvxs-supporting {fig=c4-cvxs-supporting width=0.7}
半径为$\frac32$的圆盘被半平面$x \le 1$所截。在角点$(1, \frac{\sqrt5}{2})$处有无数条支撑线，其中画出了三条。在边界光滑的点$(-\frac32, 0)$处，切线$x = -\frac32$是唯一的支撑线。
:::

::: theorem thm:cvxs-supporting (支撑超平面定理)
设$C \subseteq \mathbb{R}^n$为凸集，$x_0$不是$C$的内点。则$C$在$x_0$处有支撑超平面。特别地，凸集在其每个边界点处都有支撑超平面。
:::

::: proof
首先设$C$没有内点。则$\operatorname{aff} C \ne \mathbb{R}^n$，因为否则$C$包含$n + 1$个仿射无关的点，而这些点中权重为正的点，其凸包内部是$C$中的一个开集（见@sec:cvxs-hulls末尾）。所以$\operatorname{aff} C$位于超平面$\{ x : \langle a, x \rangle = \gamma \}$上。若$\langle a, x_0 \rangle \ge \gamma$，则向量$a$可行；否则$-a$可行。

现在设$C$有一个内点$c$。我们先证明$x_0$不是$\overline{C}$的内点。如果它是，则对某个$\varepsilon > 0$有$w = x_0 + \varepsilon (x_0 - c) \in \overline{C}$，且
$$ x_0 = \frac{1}{1 + \varepsilon} \, w + \frac{\varepsilon}{1 + \varepsilon} \, c $$
是连接$c$和$w$的线段上的一点，不同于$w$。由@lem:cvxs-segment，它是$C$的内点。因此存在点$y_k \notin \overline{C}$满足$y_k \to x_0$。闭包是闭的且凸；@thm:cvxs-separation给出$a_k \ne 0$，使得对所有$z \in \overline{C}$都有$\langle a_k, z \rangle < \langle a_k, y_k \rangle$。缩放后可设$\lVert a_k \rVert = 1$。由@thm:bolzano-weierstrass-rn，$a_k$的一个子列收敛于某个$a$，且$\lVert a \rVert = 1$。取极限，对所有$z \in C$有$\langle a, z \rangle \le \langle a, x_0 \rangle$。
:::

::: lean thm:cvxs-supporting
:::

一个支撑超平面可以沿着整个面接触集合，就像立方体的一个面那样。根据支撑超平面定理，我们可以分离任意两个不相交的凸集，且不严格，也不需要闭性条件。

::: proposition prop:cvxs-disjoint-separation (两个不相交的凸集的分离) {lean="none: the statement uses relative interiors, and Mathlib separates only when one set is open or has interior points"}
设$C_1, C_2 \subseteq \mathbb{R}^n$非空、凸且互不相交。则存在$a \ne 0$使
$$ \langle a, x_1 \rangle \le \langle a, x_2 \rangle \qquad \text{for all } x_1 \in C_1 , \ x_2 \in C_2 . $$
其中$\beta = \sup_{x_1 \in C_1} \langle a, x_1 \rangle$，于是超平面$\langle a, x \rangle = \beta$将$C_1$与$C_2$分开。
:::

::: proof
集合$C = C_1 - C_2$是凸集且不包含0，因此0不是$C$的内点。由@thm:cvxs-supporting可知存在$a \ne 0$，使得对所有$z \in C$都有$\langle a, z \rangle \le 0$，即$\langle a, x_1 - x_2 \rangle \le 0$。上确界$\beta$是有限的，因为它对任意$x_2 \in C_2$都不超过$\langle a, x_2 \rangle$。
:::

$\{ y < 0 \}$和$\{ y > 0 \}$是$\mathbb{R}^2$的两个开半平面，彼此不相交且是凸集。$x$轴将它们分开，但不存在一条直线能严格地将它们分开。

::: check chk:cvxs-separation
1. 用@thm:cvxs-separation，找一条直线，使点$(3, 0)$与单位圆盘严格分离。
2. 找出正方形$[0, 1]^2$在角点$(1, 1)$处和点$(1, \frac12)$处的所有支撑线。
3. 集合$\{ (x, y) : y \ge x^2 \}$和集合$\{ (x, y) : y \le -1 \}$互不相交。找出一条分离线。
:::
