---
title: 凸集的分离
---

设$X$是赋范空间。对满足$f \ne 0$的$f \in X^*$和实数$c$，集合$H = \{ x : f(x) = c \}$是一个闭超平面。它把$X$分成两个半空间$f \le c$和$f \ge c$。若在$A$上$f \le c$，且在$B$上$f \ge c$，则超平面分离两个集合$A$和$B$。若$\sup_A f < c < \inf_B f$，则严格分离。本节说明：在开性或紧性的条件下，不相交的凸集可以被分离。工具是 Minkowski 泛函。

## 一个点和一个开凸集

::: lemma lem:hahn-point-open (一个位于开凸集外部的点)
设$C$是赋范空间$X$中的非空开凸子集，设$x_0 \in X$满足$x_0 \notin C$。则存在$f \in X^*$，使得对所有$x \in C$都有$f(x) < f(x_0)$。
:::

::: proof
取$c_0 \in C$。关于$C - c_0$和$x_0 - c_0$的结论给出关于$C$和$x_0$的结论，因为$f(x - c_0) < f(x_0 - c_0)$等价于$f(x) < f(x_0)$。所以我们可以假设$0 \in C$。由于$C$是开集，存在$r > 0$使得$B(0, r) \subseteq C$成立。令$p = p_C$为$C$的闵可夫斯基泛函。由@prop:hahn-gauge知，$p$是次线性的，$p(x) \le \lVert x \rVert / r$，且$C = \{ p < 1 \}$。

现在$x_0 \ne 0$，因为$0 \in C$。设$M = \mathbb{R} x_0$和$g(t x_0) = t$。由于$x_0 \notin C$，$p(x_0) \ge 1$。对$t > 0$，这给出$g(t x_0) = t \le t \, p(x_0) = p(t x_0)$。对$t \le 0$，有$g(t x_0) = t \le 0 \le p(t x_0)$。所以$g \le p$在$M$上成立。由@thm:hahn-dominated知，存在$X$上的线性$f$，使得$M$上$f = g$，且$f \le p$。于是$f(x) \le \lVert x \rVert/r$和$-f(x) = f(-x) \le \lVert x \rVert/r$，所以$f \in X^*$。对$x \in C$，得到$f(x) \le p(x) < 1 = f(x_0)$。
:::

::: lean lem:hahn-point-open
:::

## 两个凸集

::: theorem thm:hahn-separation-open (分离，一个集合开集)
设$A$和$B$是赋范空间$X$中的非空不相交凸子集，且$A$为开集。则存在一个$f \in X^*$及一个实数$c$，使得
$$ f(a) < c \le f(b) \qquad \text{for all } a \in A , \ b \in B . $$
:::

::: proof
设 $C = A - B = \{ a - b : a \in A, \ b \in B \}$。它为凸集，因为 $A$ 和 $B$ 均为凸集。它为开集，因为它是开集 $A - b$ 的并集，其中索引为 $b \in B$。它非空，且 $0 \notin C$，因为 $A \cap B = \emptyset$。由 @lem:hahn-point-open 与 $x_0 = 0$ 可得一个 $f \in X^*$，满足 $f(a - b) < 0$，即 $f(a) < f(b)$，对所有 $a \in A$ 和 $b \in B$ 成立。

设 $c = \sup_A f$。则 $c$为有限值，且 $f(a) \le c \le f(b)$。又 $f \ne 0$，因此 $f(z) = 1$对某个 $z$成立。对于 $a \in A$，点 $a + s z$位于 $A$中，对某个 $s > 0$，因为 $A$是开集。所以 $f(a) < f(a) + s = f(a + s z) \le c$。
:::

::: lean thm:hahn-separation-open
:::

@thm:hahn-separation-open是**Hahn-Banach分离定理**。@fig:hahn-separation展示了平面中的情形。

::: figure fig:hahn-separation {fig=n7-hahn-separation width=0.55}
开圆盘$A$画成虚线边，闭三角形$B$。直线$f = c$（其中$f(x, y) = x + 0.3 y$，$c = 0.25$）分离它们：在$A$上$f < c$，在$B$上$f > c$。
:::

该定理不需要紧性，两个集合之间的距离可以是$0$。例如，开半平面$y < 0$与闭半平面$y \ge 0$被$f(x, y) = y$和$c = 0$分开，但不是严格分开。

## 严格分离

::: theorem thm:hahn-separation-strict (严格分离)
设$A$和$B$是赋范空间$X$中的非空不相交凸子集，设$A$为闭集，$B$为紧集。则存在一个$f \in X^*$，使得$\sup_A f < \inf_B f$成立。
:::

::: proof
函数$d(x) = \operatorname{dist}(x, A)$具有$|d(x) - d(y)| \le \lVert x - y \rVert$，因此它是连续的。它在$B$上为正，因为$A$是闭集且$A \cap B = \emptyset$。根据极值定理（@thm:mcont-extreme-value），函数$d$在紧集$B$上存在最小值$2 \delta > 0$。

设$U = A + B(0, \delta)$为满足$a + u$且$a \in A$与$\lVert u \rVert < \delta$的点的集合。它是开集，因为是若干个开球的并集。它是凸集，因为是两个凸集的和。它与$B$不相交，因为$U$中的每个点到$A$的距离均为$< \delta$。由@thm:hahn-separation-open可知，存在$f \in X^*$和$c$，使得对所有$a \in A$、$\lVert u \rVert < \delta$和$b \in B$均有$f(a) + f(u) < c \le f(b)$。如同该证明所示，$f \ne 0$成立。函数$f(u)$在$\lVert u \rVert < \delta$上的上确界为$\delta \lVert f \rVert$。因此，$\sup_A f \le c - \delta \lVert f \rVert < c \le \inf_B f$成立。
:::

::: lean thm:hahn-separation-strict
:::

定理的两个条件都很重要。@fig:hahn-strict展示了一个两者都成立的情况，以及两个闭集但无法严格分离的情况。

::: figure fig:hahn-strict {fig=n7-hahn-strict width=0.95}
左图：闭凸集 $y \ge \frac12 (x + 0.4)^2 + 0.8$ 和一个紧致圆盘。它们之间存在一条正宽度的带状区域，穿过两个最近的点。右图：闭凸集 $x y \ge 1$ 与 $x > 0$，以及 $y \le 0$。它们互不相交，但距离为 $0$，仅由直线 $y = 0$ 分离。
:::

在@fig:hahn-strict的右半部分中，设$f(x, y) = \alpha x + \beta y$在半平面$y \le 0$上界有界。则$\alpha = 0$且$\beta \ge 0$。所以$\sup f = 0$在该半平面内成立，而$\inf f = 0$在另一部分上成立，沿点$(x, 1/x)$当$x \to \infty$时。因此不存在函数能严格分离这两个集合。

::: corollary cor:hahn-closed-convex (闭凸集)
设$A$是赋范空间$X$中的一个非空闭凸子集，且$x_0 \in X$满足$x_0 \notin A$。则存在一个$f \in X^*$，使得$\sup_A f < f(x_0)$成立。因此，$A$是包含它的所有闭半空间$\{ f \le c \}$的交集。
:::

::: proof
将@thm:hahn-separation-strict应用于$A$和紧集$B = \{ x_0 \}$。每个包含$A$的闭半空间都包含其交集。反之，点$x_0 \notin A$位于半空间$\{ f \le \sup_A f \}$之外，而该半空间包含$A$。
:::

::: lean cor:hahn-closed-convex
:::

## 当分离失败时

即使对于子空间，也不能去掉开性或闭性。

::: example ex:hahn-dense-subspace (稠密子空间)
在$\ell^2$中，子空间$c_{00}$是凸且稠密的，而$x_0 = (1, \frac12, \frac13, \ldots)$不在$c_{00}$中。假设$f \in (\ell^2)^*$和$f \le c$在$c_{00}$上。那么$f = 0$在$c_{00}$上，否则$f(t y)$在$t$中对某个$y \in c_{00}$无界。由稠密性可知$f = 0$在$\ell^2$上。因此，没有闭超平面将$c_{00}$与$x_0$分开。集合$c_{00}$既不是开集也不是闭集。
:::

凸性也不能被舍去。@fig:hahn-not-convex展示了平面上两组不相交的集合，其中不存在一条分离它们的直线。在左组中，一个圆盘位于环的孔洞内。在右组中，两个梳状图形的齿相互咬合。

::: figure fig:hahn-not-convex {fig=n7-hahn-not-convex width=0.95}
左：一个圆环和位于其孔中的一个圆盘。右：两个齿交错插入的梳子。每一对中两个集合都不相交且闭，但没有一条直线能把一个集合放在一侧、另一个放在另一侧。每一对中至少有一个集合不是凸的。
:::

## 计算分离线

在平面上，设$P$和$Q$是有限集。它们的凸包是紧多边形。这两个凸包不相交，当且仅当$0$不属于差集$K$；该差集由$x - y$组成，其中$x$在$P$的凸包中，$y$在$Q$的凸包中。集合$K$是有限集$D = P - Q$的凸包。设$z$是$K$中离$0$最近的点。

若$0 \notin K$，则$z$位于$K$的边界上，因此在$D$两个点之间的线段上。对每一个$k \in K$，从$z$到$k$的线段位于$K$内，所以$\lvert z + \lambda (k - z) \rvert^2 \ge \lvert z \rvert^2$成立于$0 \le \lambda \le 1$。在$\lambda = 0$处的导数给出$\langle z, k \rangle \ge \lvert z \rvert^2$。反之，若对每个$s \in D$都有$\langle z, s \rangle \ge \lvert z \rvert^2 > 0$，则同样的结论成立于$K$，且$0 \notin K$。在此情况下，$f(x) = \langle z, x \rangle$在$p \in P$和$q \in Q$处具有$f(p) - f(q) \ge \lvert z \rvert^2$。这就是@thm:hahn-separation-strict的具象化证明：$\lvert z \rvert$是两个包络的间距。

::: algorithm alg:hahn-separate (连接平面上两个有限集的直线)
1. 给定有限集合$P$和$Q$在$\mathbb{R}^2$中
2. 设$D$为$p - q$与$p \in P$、$q \in Q$的差集。
3. 设$z$为所有线段$[s, t]$上距离$0$最近的点，且满足$s, t \in D$
4. 若$z = 0$，或$\langle z, s \rangle < \lvert z \rvert^2$对某些$s \in D$成立，则认为凸包相交。
5. 设$c$为$\min_P \langle z, p \rangle$与$\max_Q \langle z, q \rangle$的中点，返回$f(x) = \langle z, x \rangle$和$c$
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=separate
var diff []Vec
for _, pi := range p {
    for _, qj := range q {
        diff = append(diff, sub(pi, qj))
    }
}
z = diff[0]
for _, s := range diff {
    for _, t := range diff {
        if w := nearestOnSegment(s, t); dot(w, w) < dot(z, z) {
            z = w
        }
    }
}
zz := dot(z, z)
for _, s := range diff {
    if dot(z, s) < zz*(1-1e-12) {
        return z, 0, false // z is not the nearest point: 0 is in the hull
    }
}
if zz == 0 {
    return z, 0, false
}
minP, maxQ := math.Inf(1), math.Inf(-1)
for _, pi := range p {
    minP = math.Min(minP, dot(z, pi))
}
for _, qj := range q {
    maxQ = math.Max(maxQ, dot(z, qj))
}
return z, (minP + maxQ) / 2, true
```

第4步的测试使用相对容差$10^{-12}$，因为$z$是用浮点数计算的。对于$P = \{ (0, 0), (1, 0) \}$和$Q = \{ (0, 2), (1, 2) \}$，程序返回$z = (0, -2)$和$c = -2$。因此$f(x, y) = -2 y$，直线$f = c$是$y = 1$，恰在两个线段中间。对于相交的线段$P = \{ (0, 0), (2, 2) \}$和$Q = \{ (0, 2), (2, 0) \}$，程序报告两个凸包相交。当$D$中有$m$个点时，程序要查看约$m^2$个线段。

::: check chk:hahn-separation
1. 求所有使得直线 $2 x + y = c$将开单位圆盘与点 $(2, 1)$分离的 $c$。
2. 证明：在 $\mathbb{R}$ 中，两个不相交的非空闭凸子集总是可以严格分离。为什么在 $\mathbb{R}^2$ 中这不成立？
3. 在证明@thm:hahn-separation-strict时，我们何时使用了$B$的紧性？
:::
