---
title: 极值点与 Krein-Milman 定理
---

凸多边形是它顶点的凸包，圆盘是其边界圆的凸包。在两种情形中，该集合都是那些不落在集合内任何线段内部的点的凸包。本节把这一描述推广到弱拓扑和弱*拓扑中的紧凸集。

::: definition def:wtop-extreme (极点)
设$A$是向量空间的凸子集。凸集$A$的**极点**$u \in A$是满足如下性质的点：若$u = (1 - t) y + t z$，其中$y, z \in A$且$0 < t < 1$，则$y = z = u$。我们用$\operatorname{ext} A$表示$A$的极点集。
:::

::: lean def:wtop-extreme
:::

只需检验$t = \frac12$，如@sec:bsp-isomorphism所示。若$u = (1 - t) y + t z$满足$y \ne z$和$t \le \frac12$，则$u$是$y$和$y + 2t (z - y)$的中点；这两点位于从$y$到$z$的线段上。$t > \frac12$的情形相同，只需交换$y$和$z$。

@fig:wtop-extreme展示了三个集合。凸多边形的极点是它的顶点。闭圆盘的极点是其边界圆上的点。对于闭半圆盘$\{ x^2 + y^2 \le 1, \ y \ge 0 \}$，极点是上半圆上的点，包括两个端点$(\pm 1, 0)$。直径上的其他点都是直径上两点的中点。

::: figure fig:wtop-extreme {fig=n7-wtop-extreme width=0.95}
一个凸多边形、一个闭合圆盘和一个闭合半圆盘，其极点用粗线标出：多边形的五个顶点、整个圆周，以及上半圆周及其两个端点。
:::

下一个算法找出平面上有限点集凸包的极值点。它对点进行排序，并仅保留边界严格向左转折的点。

::: algorithm alg:wtop-extreme (平面内有限点集的极值点)
1. 给定点$p_1, \dots, p_n$的$\mathbb{R}^2$，按第一个坐标再按第二个坐标排序，去除重复点
2. 对于下链，按顺序经过各点。在追加一个点$q$之前，需移除链的最后一个点$b$，而当$a, b, q$不严格向左转弯时，即当$(b - a) \times (q - b) \le 0$成立时；其中$a$是$b$之前的点。
3. 以相同方式构建上链，点按逆序排列
4. 将两条链连接起来，去掉它们重复的端点。
:::

```go file=examples/N7/weak/weak.go region=hull
chain := func(pts []Point) []Point {
    c := make([]Point, 0, len(pts))
    for _, q := range pts {
        for len(c) >= 2 && cross(c[len(c)-2], c[len(c)-1], q) <= 0 {
            c = c[:len(c)-1]
        }
        c = append(c, q)
    }
    return c
}
lower := chain(pts)
slices.Reverse(pts)
upper := chain(pts)
hull := append(lower[:len(lower)-1], upper[:len(upper)-1]...)
```

算法删除的点位于另外三个点构成的三角形中，或位于其中两点之间的线段上，所以它不是极点。算法保留的点是凸多边形的顶点$\operatorname{conv} \{ p_1, \dots, p_n \}$。

## Krein-Milman 定理

**Krein-Milman 定理**借助极点，刻画了弱拓扑和弱*拓扑下的紧凸集，正如图@fig:wtop-extreme在平面上所做的那样。

::: theorem thm:wtop-krein-milman (Krein-Milman 定理)
设$X$为赋范空间，$A$为非空凸集，它在$X$的弱拓扑下或在$X^*$的弱*拓扑下是紧的。则$A$有极点，且$A$是$\operatorname{conv}(\operatorname{ext} A)$在同一拓扑下的闭包。
:::

::: proof
设$E$为定理中的拓扑空间，设$\Lambda$在第一种情况下为$X^*$，在第二种情况下为满足$x \in X$的映射集合$f \mapsto f(x)$。我们使用三个事实。

- 每一个$\psi \in \Lambda$在$E$上是线性的且连续的，标量乘法和加法在$E$上也是连续的。因此，凸集的闭包是凸的，如同第7.3节所述，只不过使用网代替了序列。
- 若$p \ne q$在$E$中，某些$\psi \in \Lambda$具有$\psi(p) \ne \psi(q)$（第7.2节和第7.4节）。
- 若$C \subseteq E$在$E$中凸且闭，且$p \notin C$，则存在$\psi \in \Lambda$使$\psi(p) > \sup_C \psi$。第二种情形下，这由@eq:wtop-separation给出。第一种情形下，$C$在范数下闭，因为弱拓扑更粗，于是可用@cor:hahn-closed-convex。它依赖于@thm:hahn-separation-strict。

若对$y, z \in A$、$0 < t < 1$都有$(1 - t) y + t z \in F$推出$y, z \in F$，则称非空闭集$F \subseteq A$为$A$的一个面。只含一个点的面$\{ u \}$就是极点$u$。

第一步。设$F$为一个面，$\psi \in \Lambda$。闭集$F$是$A$的子集，因而是紧的。所以$\psi$在$F$上取得最大值$M$，而$F_\psi = \{ u \in F : \psi(u) = M \}$非空且闭。它是一个面。若$(1 - t) y + t z \in F_\psi$且$y, z \in A$，则$y, z \in F$，所以$\psi(y), \psi(z) \le M$；再由$(1 - t) \psi(y) + t \psi(z) = M$得$\psi(y) = \psi(z) = M$。

第二步。按包含关系给面排序。紧空间$A$中闭集具有有限交性质（@thm:tcpt-fip），所以链中各个面的交非空，且仍是一个面。由 Zorn 引理（@thm:cho-zorn），把序反过来后，存在极小面$F$。若$F$含有两个点$p \ne q$，取$\psi \in \Lambda$使$\psi(p) < \psi(q)$。第一步中的面$F_\psi$含于$F$，却不含$p$，与$F$的极小性矛盾。所以$F = \{ u \}$，从而$u$是$A$的极点。

第三步。令$A_0$为$\operatorname{conv}(\operatorname{ext} A)$在$E$中的闭包。它是凸集，且$A_0 \subseteq A$，因为$A$是 Hausdorff 空间$E$中的凸闭集（@thm:tcpt-compact-closed）。假设$p \in A \setminus A_0$，取$\psi \in \Lambda$使$\psi(p) > \sup_{A_0} \psi$。第一步中的面$A_\psi$紧且凸。对$A_\psi$应用第二步（代替$A$），得$A_\psi$的极点$u$。它也是$A$的极点：若$u = (1 - t) y + t z$且$y, z \in A$，则因$A_\psi$是$A$的面，有$y, z \in A_\psi$，从而$y = z = u$。于是$u \in A_0$。但$\psi(u) = \max_A \psi \ge \psi(p) > \sup_{A_0} \psi$，矛盾。所以$A_0 = A$。
:::

::: lean thm:wtop-krein-milman
:::

@fig:wtop-krein-milman展示了平面上一个集合的步骤。结合 Banach-Alaoglu 定理，该定理对每个赋范空间$X$都适用于$\overline{B}_{X^*}$。在自反空间中，由@thm:wtop-reflexive-ball知它适用于$\overline{B}_X$。

::: figure fig:wtop-krein-milman {fig=n7-wtop-krein-milman width=0.95}
左图：一个圆盘和盘外一点的凸包$A$。它的极点是那个点和圆周的远弧（画成粗线），而$A$是这些极点的凸包。右图：一个泛函$\psi$、它的等值线，以及$\psi$在$A$上取最大值的面$A_\psi$。这里$A_\psi$是边界上的一段，它的两个端点是$A$的极点。
:::

## 几个单位球的极点

::: proposition prop:wtop-extreme-ck ($C(K)$的对偶球)
设$K$为紧豪斯多夫空间。$\overline{B}_{C(K)^*}$的极点是测度$\delta_t$和$-\delta_t$，其中$t \in K$成立。
:::

::: proof
设$\delta_t = \frac12 (\mu + \nu)$且$|\mu|(K), |\nu|(K) \le 1$。则$1 = \frac12 (\mu(\{t\}) + \nu(\{t\}))$且$|\mu(\{t\})|, |\nu(\{t\})| \le 1$，所以$\mu(\{t\}) = \nu(\{t\}) = 1$。于是$|\mu|(K \setminus \{t\}) \le 1 - 1 = 0$，从而$\mu = \delta_t$，同理$\nu = \delta_t$。所以$\delta_t$是极点，$-\delta_t$也是。

反过来，设$\mu$为极值。若$|\mu|(K) < 1$，则$\mu$是$\mu \pm \varepsilon \delta_s$的中点，对任意$s \in K$和$\varepsilon = 1 - |\mu|(K)$成立。因此$|\mu|(K) = 1$。设$U$为开集，且假设$a = |\mu|(U)$具有$0 < a < 1$。对Borel集$D$，定义$\mu_U(D) = \mu(D \cap U)$，并以相同方式定义$\mu_{K \setminus U}$。则
$$ \mu = a \, \frac{\mu_U}{a} + (1 - a) \, \frac{\mu_{K \setminus U}}{1 - a} , $$
右边的两个测度范数都是$1$，且互不相同。所以每个开集都有$|\mu|(U) \in \{ 0, 1 \}$。若$K$中每一点都有开邻域$U$满足$|\mu|(U) = 0$，则其中有限个就能覆盖$K$，于是$|\mu|(K) = 0$。所以存在$t$，使得对每个含它的开集$U \ni t$都有$|\mu|(U) = 1$。测度$|\mu|$是外正则的（@def:rmk-radon），所以$|\mu|(\{t\}) = 1$且$|\mu|(K \setminus \{t\}) = 0$。因此$\mu = \mu(\{t\}) \, \delta_t$，其中$|\mu(\{t\})| = 1$。
:::

::: lean prop:wtop-extreme-ck
:::

对于复数标量，同样的证明表明，极点是形如$a \, \delta_t$的测度，其中$t \in K$，$a \in \mathbb{C}$，且$|a| = 1$。在第一部分中，$1$是$\mathbb{C}$的闭单位圆盘的极点，所以仍有$\mu(\{t\}) = \nu(\{t\}) = 1$。

由@thm:wtop-alaoglu和@thm:wtop-krein-milman，$\overline{B}_{C(K)^*}$是满足$\sum_i |b_i| \le 1$的组合$\sum_i b_i \delta_{t_i}$的弱*闭包。所以每个总变差不超过$1$的带号测度，都是原子个数有限的测度网的弱*极限，正如第 7.4 节中黎曼和之于勒贝格测度。

::: proposition prop:wtop-c0-not-dual (非对偶的空间)
1. 对每个赋范空间$Y$，球$\overline{B}_{Y^*}$都有极点。
2. $c_0$和$L^1[0, 1]$的闭单位球都没有极点。
3. $c_0$和$L^1[0, 1]$都不与任何赋范空间的对偶等距同构。
:::

::: proof
第1部分由@thm:wtop-alaoglu和@thm:wtop-krein-milman推出。对$c_0$，第2部分在@sec:bsp-isomorphism中证明，@fig:wtop-ball-c0回顾了这个论证。在$L^1[0, 1]$中，令$\lVert f \rVert_1 < 1$。则$f$是函数$f + \varepsilon$和$f - \varepsilon$的中点，其中$\varepsilon = 1 - \lVert f \rVert_1$为常数。令$\lVert f \rVert_1 = 1$。函数$I(s) = \int_0^s |f|$连续，满足$I(0) = 0$和$I(1) = 1$，所以存在$s$使$I(s) = \frac12$。令$f_1 = 2 f \mathbb{1}_{[0, s]}$和$f_2 = 2 f \mathbb{1}_{(s, 1]}$，分别是两个区间的指示函数。则$\lVert f_1 \rVert_1 = \lVert f_2 \rVert_1 = 1$，$f_1 \ne f_2$，且$f = \frac12 (f_1 + f_2)$。

对第3部分，从$Z$到$Y^*$的等距同构$V$将$\overline{B}_Z$映到$\overline{B}_{Y^*}$，并保持凸组合。所以它把极点映成极点。由第1、2部分，$Z$既不与$c_0$同构，也不与$L^1[0, 1]$同构。
:::

::: lean prop:wtop-c0-not-dual
:::

::: figure fig:wtop-ball-c0 {fig=n7-wtop-ball-c0 width=0.95}
单位球中$c_0$的点$x$，画出它的前十二个坐标，它们趋于$0$。在位置$N$处，若$|x_N| < \frac12$，则点$x + \frac12 e_N$和$x - \frac12 e_N$与$x$只在坐标$N$上不同，并且仍在球内。所以$x$是球内一条线段的中点。
:::

## de Branges 对 Stone-Weierstrass 定理的证明

N3 用平方根的多项式逼近证明了 Stone-Weierstrass 定理（@thm:sw-stone-weierstrass）。de Branges 在 1959 年找到了一个证明，用的是在代数上消失的测度 [@debranges1959]。

::: theorem thm:wtop-de-branges (用极点证明 Stone-Weierstrass 定理)
设$K$为紧 Hausdorff 空间，$\mathcal{A}$为$C(K)$的子代数，它包含常数函数并分离$K$中的点。则$\mathcal{A}$在$C(K)$中稠密。
:::

::: proof
令$W$为满足下列条件的$\mu \in \overline{B}_{C(K)^*}$的集合：对每个$g \in \mathcal{A}$，都有$\int g \, d\mu = 0$。它是凸集，且弱*闭，所以由@thm:wtop-alaoglu它是弱*紧的。假设$\mathcal{A}$不稠密，令$u \notin \overline{\mathcal{A}}$。由@cor:hahn-closed-convex，存在$f \in C(K)^*$使$\sup_{\overline{\mathcal{A}}} f < f(u)$。因为$\overline{\mathcal{A}}$是子空间，在其上$f = 0$，所以$f / \lVert f \rVert$是$W$中不同于$0$的点。由@thm:wtop-krein-milman，$W$不是$\operatorname{conv} \{ 0 \}$的闭包，所以$W$有极点$\mu \ne 0$。于是$|\mu|(K) = 1$，否则$\mu$位于$W$中从$0$到$\mu / |\mu|(K)$的线段内。

设$h \in \mathcal{A}$满足$\lVert h \rVert_\infty \le 1$，并设$g = \frac14 (h + 2)$，所以$g \in \mathcal{A}$且$\frac14 \le g \le \frac34$。设$a = \int g \, d|\mu|$，所以$\frac14 \le a \le \frac34$。由@prop:radn-density-parts，测度$\mu_1 = g \mu / a$和$\mu_2 = (1 - g) \mu / (1 - a)$的范数为$1$。它们属于$W$；因为对$v \in \mathcal{A}$，有$\int v g \, d\mu = 0$，如$v g \in \mathcal{A}$所示，所以$\mu = a \mu_1 + (1 - a) \mu_2$。由于$\mu$是极点，$\mu_1 = \mu$，所以$(g - a) \mu = 0$且$\int |g - a| \, d|\mu| = 0$。因此，$|\mu|$在开集$\{ g \ne a \}$上取常值$0$，其中$h$与常数$4 a - 2$不相等。

对于每个这样的$h$，令$r_h = 4 a - 2$，并令$P$为所有满足$h(t) = r_h$的点$t$的集合，其中$h$取遍所有这样的值。$P$的补集是若干个$|\mu|$测度为$0$的开集的并。补集的每个紧子集都包含在有限多个这样的开集中，所以其测度为$0$；由内正则性（@def:rmk-radon），得$|\mu|(K \setminus P) = 0$。所以$P$非空。每个$h$在$P$上取常值，且$\mathcal{A}$分离点，所以对某一点$t$，有$P = \{ t \}$。于是$|\mu| = \delta_t$，且$\mu = \pm \delta_t$。但$1 \in \mathcal{A}$与$\int 1 \, d\mu = \pm 1 \ne 0$矛盾。此矛盾说明$\mathcal{A}$是稠密的。
:::

::: lean thm:wtop-de-branges
:::

该证明不涉及近似。它说明：在$\mathcal{A}$上为零的泛函在$C(K)$上也一定为零，而极点使测度足够简单，从而可以看出这一点。N3需要紧致度量空间，而此证明在每个紧致豪斯多夫空间上都成立。

::: check chk:wtop-krein-milman
1. 求顶点为$(0, 0)$、$(1, 0)$、$(0, 1)$的三角形和顶点集为$[0, 1]^2$的正方形的极点。
2. $\mathbb{R}^2$中的开圆盘是其极点的凸包吗？@thm:wtop-krein-milman的哪个假设不成立？
3. 设$K = \{ 1, 2 \}$。则$C(K)^* = \mathbb{R}^2$，其范数为$|\nu_1| + |\nu_2|$。画出其单位球，并验证@prop:wtop-extreme-ck。
:::
