---
title: 吹胀一个闭子概形
---

## Rees 代数给出一个概形

为了吹胀平面的原点，G7 取 $(x, y) \mapsto (x : y)$ 的图的闭包。对于环 $A$ 的理想 $I = (f_0, \dots, f_r)$，我们也同样取 $q \mapsto (f_0(q) : \dots : f_r(q))$ 的图的闭包。系数在 $A$ 中的 $f_i$ 之间的齐次关系，就是 Rees 代数 $A[It] = \bigoplus_{n \ge 0} I^nt^n$ 中元素 $f_it$ 之间的关系（@def:acmp-rees-algebra）。因此，Rees 代数是该闭包的坐标环。它只依赖于 $I$，而 $I$ 可能有无穷多个生成元。

::: definition def:prj-blow-up (闭子概形的吹胀) {lean="none: Mathlib has no blow-ups"}
设 $X = \operatorname{Spec} A$，且设 $Z = \operatorname{Spec} A/I$ 是闭子概形。$X$ 的闭子概形 $Z$ 的**吹胀**是一个态射
$$ b : \operatorname{Bl}_Z X = \operatorname{Proj} A[It] \to X . $$ {#eq:prj-blow-up}
闭子概形$E = b^{-1}(Z) = Z \times_X \operatorname{Bl}_Z X$是**爆破的例外除子**。
:::

对于 $f \in I$，令 $A[I/f]$ 为 $A_f$ 的子环：它由 $A$ 的像以及分母在 $a \in I$ 中的分式 $a/f$ 生成。

::: proposition prop:prj-blow-up-pieces (吹胀的局部片) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
1. 当 $f$ 取遍 $I$ 的生成元时，集合$D_+(ft)$覆盖 $\operatorname{Bl}_Z X$，且 $D_+(ft) = \operatorname{Spec} A[I/f]$。
2. 在 $A[I/f]$ 中，元素 $f$ 不是零因子，且 $I \cdot A[I/f] = f \cdot A[I/f]$。所以 $E$ 在 $D_+(ft)$ 上由方程 $f = 0$ 给出。
3. 态射 $b$ 在 $X \setminus Z$ 上是同构，且 $b^{-1}(X \setminus Z)$ 在 $\operatorname{Bl}_Z X$ 中稠密。
4. 我们有 $E = \operatorname{Proj} \bigoplus_n I^n/I^{n + 1}$。
5. 如果 $I$ 由 $r + 1$ 个元素生成，那么 $\operatorname{Bl}_Z X$ 是 $A$ 上的 $\mathbb{P}^r_A$ 的闭子概形。因此 $b$ 是射影的，也是真映的。
:::

::: proof
1. 元素 $ft$ 生成 $S_\bullet = A[It]$ 的理想 $S_+$，所以这些 $D_+(ft)$ 覆盖。 $S_{(ft)}$ 中的元素是 $at^n/(ft)^n$，其中 $a \in I^n$。我们把它映到 $a/f^n \in A_f$。当且仅当对某个 $m$ 有 $f^ma = 0$ 时，它在 $S_{(ft)}$ 中为 $0$；这又等价于在 $A_f$ 中 $a/f^n = 0$。所以该映射是单射，其像是所有满足 $a \in I^n$ 的 $a/f^n$。这就是 $A[I/f]$。
2. 在 $A_f$ 中，元素 $f$ 是单位，因此在子环中也不是零因子。对于 $a \in I$，我们有 $a = f \cdot (a/f)$。
3. 在 $D(a)$ 上，其中 $a \in I$，理想成为单位理想，并且由 @prop:prj-base-change 得 $\operatorname{Proj} A_a[t] = \operatorname{Spec} A_a$。这些集合覆盖 $X \setminus Z$。在 $D_+(ft)$ 上，由第 2 部分，$X \setminus Z$ 的原像是 $D(f)$。它是稠密的，因为 $f$ 不是零因子：若 $D(fh) = \emptyset$，则 $fh$ 是幂零元，所以 $h$ 是幂零元。
4. 这是对 $A \to A/I$ 的 @prop:prj-base-change，因为 $I^n \otimes_A A/I = I^n/I^{n + 1}$。
5. 对于生成元 $f_0, \dots, f_r$，同态 $A[x_0, \dots, x_r] \to A[It]$（其中 $x_i \mapsto f_it$）是满射。用到 @prop:prj-maps 和 @thm:prj-projective-proper。
:::

对于任意概形 $X$ 的闭子概形 $Z$，我们作粘合。对于仿射开集 $U = \operatorname{Spec} A$ 和 $g \in A$，有 $A[It]_g = A_g[I_gt]$，所以 $U$ 的吹胀限制为 $D(g)$ 的吹胀。对于两个仿射开集 $U$ 和 $U'$，它们的交集被如下集合覆盖：在 $U$ 中形如 $D(g)$ 的集合，以及在 $U'$ 中形如 $D(g')$ 的集合。在这样的集合上，两个吹胀都是同一个环对同一理想的吹胀。这些等同在更小的集合上一致，于是得到 $b : \operatorname{Bl}_Z X \to X$ 和 $E$（@thm:lrs-glue-spaces）。

理想叫什么名字，并没有你想象的那么重要。$I^d$ 的 Rees 代数是 $A[It]$ 中次数被 $d$ 整除的部分，因此由 @prop:prj-veronese，理想 $I$ 和 $I^d$ 有相同的吹胀。但 $(x, y)$ 和 $(x^2, y)$ 的零点集相同，吹胀却不同（@ex:prj-two-blow-ups）。如果 $I$ 是幂零的，那么所有 $D_+(ft)$ 都是空集，吹胀也是空集。吹胀具有泛性质：它是使 $I$ 局部由一个非零因子元素生成的最好方式。这个结论在第九章中连同线丛一起陈述并证明。

## 严格变换与 G7 中的吹胀

::: proposition prop:prj-strict (严格变换) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
设 $Y = \operatorname{Spec} A/J$ 是 $X = \operatorname{Spec} A$ 的闭子概形。则 $\operatorname{Bl}_{Y \cap Z} Y$ 是 $\operatorname{Bl}_Z X$ 的闭子概形。在 $D_+(ft)$ 上，它的理想是 $A[I/f] \to (A/J)_f$ 的核。它是 $\operatorname{Bl}_Z X$ 中包含 $b^{-1}(Y \setminus Z)$ 的最小闭子概形。
:::

::: proof
设 $\bar{I} = (I + J)/J$，它是 $Y \cap Z = Y \times_X Z$ 在 $A/J$ 中的理想。同态 $A[It] \to (A/J)[\bar{I}t]$ 是满射，所以 @prop:prj-maps 给出吹胀之间的闭浸入。在 $D_+(ft)$ 上，它是 $A[I/f] \to (A/J)[\bar{I}/f] \subseteq (A/J)_f$，由此得到核。集合 $D_+(ft) \setminus E$ 是 $D(f) = \operatorname{Spec} A_f$，而 $Y \setminus Z$ 在那里是 $\operatorname{Spec} (A/J)_f$。以 $K$ 为理想的 $D_+(ft)$ 的闭子概形包含它，当且仅当 $K$ 在 $(A/J)_f$ 中映到 $0$。所以核是尽可能大的 $K$。
:::

这个闭子概形是 $Y$ 的*严格变换*。对于任意概形 $X$ 的闭子概形 $Y$，在 $X$ 的仿射开集上的严格变换可以粘合，正如吹胀可以粘合一样。严格变换不是 $b^{-1}(Y)$：后者包含 $Y \cap Z$ 的每个点上的整个纤维。对于一条曲线 $C$，它经过曲面的光滑点 $p$，且 $Z = \{p\}$，由下面的命题，它就是 @def:blw-transforms 的严格变换。

::: proposition prop:prj-blow-up-g7 (与 G7 一致) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
设 $k$ 是代数闭的。设 $X \subseteq \mathbb{P}^n$ 是拟射影簇，其概形为 $W$（@thm:schm-varieties），且设 $p \in X$。则 $\operatorname{Bl}_{\{p\}} W$，其中包含约化点 $\{p\}$，就是变种的概形；@def:blw-variety 把这个变种称为 $X$ 在 $p$ 处的吹胀。到 $X$ 的投影一致。
:::

::: proof
两种构造对 $X$ 都是局部的，并且在 $X \setminus \{p\}$ 上都是恒等。所以我们可以把 $X$ 换成一个仿射开邻域 $U$：它是 $p$ 在仿射空间 $\mathbb{A}^n \subseteq \mathbb{P}^n$ 中的邻域，且原点为 $p$。令 $A = k[U]$。坐标 $x_1, \dots, x_n$ 生成 $p$ 在 $A$ 中的理想 $\mathfrak{m}$。在 G7 中，吹胀是集合 $\widetilde{U}$ 的闭包，该集合由所有满足 $q \in U \setminus \{p\}$ 在 $U \times \mathbb{P}^{n - 1}$ 中的 $(q, (x_1(q) : \dots : x_n(q)))$ 组成。

由 @prop:prj-blow-up-pieces，概形 $B = \operatorname{Bl}_{\{p\}} \operatorname{Spec} A$ 是 $\mathbb{P}^{n - 1}_A = \operatorname{Spec} A \times_k \mathbb{P}^{n - 1}_k$ 的闭子概形，其坐标是 $x_it$。在局部片 $x_j \ne 0$ 上，位于 $q \ne p$ 上方的点的齐次坐标 $x_i/x_j$ 是值 $x_i(q)/x_j(q)$。所以 $B$ 在 $U \setminus \{p\}$ 上方的闭点就是图上的点。由第 3 部分，它们在 $B$ 中稠密。因此 $B$ 的闭点组成 $\widetilde{U}$。环 $A[\mathfrak{m}/x_j] \subseteq A_{x_j}$ 是约化的，因为 $A$ 是。所以 $B$ 是这个集合上的约化闭子概形（@prop:fpr-reduced），这就是变种 $\widetilde{U}$ 的概形。如果 $X = \{p\}$，那么 $\mathfrak{m} = 0$，且两个吹胀都是空集。
:::

## 两个例子

::: example ex:prj-two-blow-ups (双点理想中的平面)
设 $A = k[x, y]$。对 $(x, y)$ 的吹胀有局部片 $k[x, y/x]$ 和 $k[y, x/y]$，是两个平面（@ex:mph-blow-up）。现在设 $I = (x^2, y)$。这些局部片是
$$ A[y/x^2] = k[x, s], \ y = sx^2 , \qquad A[x^2/y] = k[x, y, u]/(uy - x^2) , $$ {#eq:prj-blow-up-pieces}
它们通过$s = 1/u$粘合起来。对于第二个环，要注意：$uy - x^2$不可约，$y$在该环模去它之后不是零因子，并且在把$y$取逆后，两个环都变成$k[x, y, y^{-1}]$。第一个片是平面。第二个片是@fig:prj-homogeneous的二次锥面。$uy - x^2$的导数$-2x$、$u$、$y$与方程只在原点同时为零，在特征为$2$时也是如此。所以光滑曲面的爆破可以含有奇点。

例外除子在第一部分是$x^2 = 0$，在第二部分是$y = 0$，其中它落在$k[x, u]/(x^2)$上。所以$E$是$k[x]/(x^2)$上的射影直线，是一条二重直线。抛物线$y = cx^2$与它相交于$s = c$。一条直线$y = cx$，其中$c \ne 0$，它的严格变换有$u = x/c$，且经过奇点（@fig:prj-blow-up）。
:::

::: figure fig:prj-blow-up {fig=g13-prj-blow-up width=0.95}
平面在$(x^2, y)$处的吹胀。左图：三条抛物线$y = cx^2$和一条过原点的直线。中图：在坐标为$x$和$s$的区域中，抛物线变为直线$s = c$。右图：区域$uy = x^2$是一个锥面，该直线经过其顶点。粗线是例外除子。
:::

::: example ex:prj-arithmetic-blow-up (整数环上仿射直线的一个闭点)
设$A = \mathbb{Z}[x]$，设$p$为素数，且$I = (p, x)$，它是纤维$p$上点$0$的理想。这些部分是
$$ A[x/p] = \mathbb{Z}[s], \ x = ps , \qquad A[p/x] = \mathbb{Z}[x, u]/(ux - p) , $$ {#eq:prj-arithmetic-pieces}
沿$s = 1/u$粘合。例外除子在第一部分是$p = 0$，环为$\mathbb{F}_p[s]$，在第二部分是$x = 0$，环为$\mathbb{F}_p[u]$。因此$E = \mathbb{P}^1_{\mathbb{F}_p}$。

兰兰在$p$处对$\mathbb{Z}$的吹胀纤维变大了。在第一部分中，它是$E$。在第二部分中，它具有环$\mathbb{F}_p[x, u]/(xu)$。这等于$E$加上直线$u = 0$，这是$\mathbb{A}^1_{\mathbb{F}_p}$的严格变换，它们在一点相交。在所有其他素点处，情况不变。

一个整数$c$给出$\mathbb{A}^1_{\mathbb{Z}}$的闭子方案$x = c$。它经过该点，当且仅当$p \mid c$。在第一部分中，它变为$s = c/p$，所以它与$E$相交于$c/p$模$p$。两个这样的数$c$和$c'$被吹胀分开，当且仅当$c \not\equiv c'$模$p^2$。数$c/p$模$p$是$c$在素数$p$处趋向$0$的方向。
:::

::: check chk:prj-blow-up
1. 计算$k[x, y]$在$(x^2, y^2)$处吹胀后的两部分及例外除子。其中一部分是否沿一条直线出现奇点？
2. $\operatorname{Bl}_X X$和$\operatorname{Bl}_\emptyset X$是什么？
3. 求尖点曲线$y^2 = x^3$在平面原点吹胀后两部分中的严格变换。
4. 对于$p = 5$，在$(5, x)$中的吹胀之前，哪些闭子方案$x = 5$、$x = 10$、$x = 30$、$x = 6$属于$\mathbb{A}^1_{\mathbb{Z}}$且在$5$处相交？哪些在吹胀之后相交？
:::
