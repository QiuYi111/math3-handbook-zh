---
title: 等周常数
---

从今以后，设$S$是$G$的一个有限对称生成集。它可能含有阶为$2$的元素，也可能含有$1$。对$x \in F$和$y \notin F$，当且仅当对某个$s \in S$有$y = xs$时，才有一条边连接$x$和$y$，此时$s = x^{-1}y$是唯一的。所以
$$ |\partial F| = \big| \{ (x, s) : x \in F, \ s \in S, \ xs \notin F \} \big| = \sum_{s \in S} |Fs \setminus F| . $$ {#eq:amen-count}
最后一种形式成立，因为$x \mapsto xs$是从$\{ x \in F : xs \notin F \}$到$Fs \setminus F$的双射。阶为$2$的元素$s$在每个顶点处给出一条边，而$s = 1$则一条边也不给。

::: definition def:amen-constant (等周常数)
**群的等周常数** $G$ 对于 $S$ 是
$$ h(G, S) = \inf \Big\{ \frac{|\partial F|}{|F|} : F \subseteq G \text{ finite and nonempty} \Big\} . $$ {#eq:amen-constant}
:::

::: definition def:amen-group (可度量群)
一个**可度量的有限生成群**是有限生成群 $G$，对于某个有限对称生成集 $S$，满足 $h(G, S) = 0$。
:::

@thm:amen-invariant将说明$S$的选择并不重要。对有限群，取$F = G$。没有边离开这个集合，所以$h(G, S) = 0$且$G$是可度量的。在无限群中，每个非空有限集合都有边离开它，因为Cayley图是连通的。于是$h(G, S) = 0$意味着存在有限集合$F_n$，满足$|\partial F_n| / |F_n| \to 0$。

::: example ex:amen-first (格与自由群)
由@ex:amen-square可知，群$\mathbb{Z}^2$是可度量的。对于$F_2$和基底$a, b$，@prop:amen-tree-boundary给出对每个$F$都成立的$|\partial F| / |F| = 2 + 2c/|F| > 2$，而连通集合可以任意接近$2$。所以$h = 2$。下确界不能由有限集合达到。
:::

::: example ex:amen-lamplighter (灯夫群)
$L_2$的元素是有限集$A$的亮灯状态与灯夫位置$p$组成的对$(A, p)$（@def:wmet-lamplighter）。取$S = \{ a, t, t^{-1} \}$，其中$a$切换$p$处的灯，$t$和$t^{-1}$移动一步。令$F_n$包含所有满足$A \subseteq \{ 0, \dots, n - 1 \}$和$0 \leq p < n$的$(A, p)$。它有$n2^n$个元素。生成元$a$不离开$F_n$。生成元$t$只在$p = n - 1$处离开它，$t^{-1}$只在$p = 0$处离开它。所以有$2 \cdot 2^n$条边离开$F_n$，比值为$\frac2n$（@fig:amen-lamplighter）。这个群是可度量的，尽管它具有指数增长（@ex:grow-lamplighter）。
:::

::: figure fig:amen-lamplighter {fig=g17-amen-lamplighter width=1.0}
灯夫群中的集合$F_3$。一列是亮灯集合$A$，一行是一个位置$p$。列内的边是步进，行中的弧属于开关$a$。虚线边离开该集合：八列中每列都有一条向上、一条向下，所以$24$个元素共有$16$条边离开。
:::

## 边界与邻域

对$m \geq 1$，设$N_m(F)$为距离$F$不超过$m$的所有点组成的集合，并设$b(m) = |B(m)|$。

::: lemma lem:amen-thick (边与点)
设$F \subseteq G$是有限非空集合，又设$m \geq 1$。那么
$$ \frac{|\partial F|}{|S|} \leq |N_1(F) \setminus F| \qquad \text{and} \qquad |N_m(F) \setminus F| \leq b(m) \, |\partial F| . $$
:::

::: proof
$\partial F$的每条边都以$N_1(F) \setminus F$中的一个点为终点，而一个点至多属于$|S|$条这样的边。这就是第一个不等式。对于第二个不等式，设$y \in N_m(F) \setminus F$。一条至多$m$步的路径从$F$中的一个点走到$y$。这条路径最后一次离开$F$，是沿着$\partial F$中的一条边离开的。设这条边的端点为$z \notin F$。则$y = zg$，其中$g \in B(m)$。所以$y$由$\partial F$中的一条边和$B(m)$中的一个元素确定。
:::

::: theorem thm:amen-invariant (可度量性是拟等距不变量)
设$G$和$H$是有限生成群，$S$和$T$分别是它们的有限对称生成集。若$G$和$H$拟等距，且$h(H, T) = 0$，则$h(G, S) = 0$。特别地，$h(G, S) = 0$是否成立，与$S$的选取无关。
:::

::: proof
设$f \colon G \to H$是常数$(L, C)$下的拟等距映射，其中$C \geq 1$是整数。设$F \subseteq H$是有限非空集合。令
$$ E = \{ x \in G : d(f(x), F) \leq C \} . $$

*集合$E$不算小。* 对每个$y \in F$，存在$x \in G$使$d(f(x), y) \leq C$，而这个$x$属于$E$。一个$x$至多对应$b_H(C)$个点$y$。所以$|E| \geq |F| / b_H(C)$，从而$E$非空。

*纤维。* 如果$f(x) = f(x')$，那么由拟等距的下界得$d(x, x') \leq LC$。因此$H$中每个点至多有$b_G(LC)$个原像。特别地，$E$是有限的。

*边界。* 设$x \in E$和$s \in S$满足$xs \notin E$。则$f(xs) \notin F$成立。$f(x)$与$f(xs)$之间的距离至多为$L + C$，因此对每个整数$m \geq L + 2C$，$f(xs)$位于$N_m(F) \setminus F$中。对于固定的$s$，点$xs$确定了$x$。结合纤维与@lem:amen-thick，我们得到
$$ |\partial E| \leq |S| \, b_G(LC) \, |N_m(F) \setminus F| \leq |S| \, b_G(LC) \, b_H(m) \, |\partial F| . $$
合起来，可得$|\partial E| / |E| \leq K \, |\partial F| / |F|$，其中常数$K$与$F$无关。所以$h(G, S) \leq K \, h(H, T)$，这就证明了第一个结论。

对于$G$的两个生成集$S$和$S'$，恒等映射是两个字度量之间的准等距（@prop:qiso-first）。
:::

于是，有限指数子群$H$⊆$G$可度量，当且仅当$G$可度量；对于$G$和$G/N$也一样，其中$N$是有限正规子群（@prop:qiso-first）。没有与$\mathbb{Z}^n$拟等距的群能与秩为$2$的自由群拟等距。这个证明几乎没用到群的什么性质：只用到大小只依赖于半径的有限球。

::: proposition prop:amen-growth (缓慢增长)
设$\omega$为$G$关于$S$的增长速率。则$\omega \geq 1 + h(G, S)/|S|$。所以，次指数增长的有限生成群是可度量的。
:::

::: proof
离开球$B(n)$的边，其终点长度为$n + 1$。所以由@lem:amen-thick得$b(n + 1) - b(n) \geq |\partial B(n)| / |S| \geq b(n) \, h/|S|$，其中$h = h(G, S)$。归纳可得$b(n) \geq (1 + h/|S|)^n$。如果增长是次指数的，那么$\omega = 1$且$h = 0$。
:::

所以所有有限生成阿贝尔群都是可度量的，海森堡群和格里戈里丘克群$\mathfrak{G}$也是（@thm:grow-intermediate）。@prop:amen-growth的逆命题不成立：灯夫群具有指数增长，它的球并不是比值小的集合。对$F_2$，这个界给出$\omega \geq \frac32$，而实际值是$\omega = 3$。

::: pitfall
比值小是精心挑选的集合才有的性质。在$L_2$中，比值$|\partial B(n)| / |B(n)|$不趋于$0$，因为$b(n + 1) - b(n) \leq |\partial B(n)|$且$b(n) \geq \omega^n$，其中$\omega > 1$。要证明一个群不可度量，必须对所有有限集合都加以考虑。
:::

::: check chk:amen-isoperimetric
1. 设 $S' = S \cup \{ 1 \}$。比较 $h(G, S')$ 和 $h(G, S)$。
2. 在$\mathbb{Z} \times \mathbb{Z}/2$中给出一个有限集$F$，在以$(\pm 1, 0)$和$(0, 1)$为生成元时满足$|\partial F| / |F| = \frac1n$。
3. 为何证明@thm:amen-invariant使用集合$E$而非原像$f^{-1}(F)$？
:::
