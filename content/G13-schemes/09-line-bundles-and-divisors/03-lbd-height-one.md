---
title: 一维余维
---

## 没有极点的分数

在平面上，一个在除一点外正则的函数，在该点也是正则的（@prop:aff-punctured）。两个变量的有理函数的一个极点会填充一条曲线。我们现在证明这一点对每个积分闭合的诺特环都成立。该命题涉及高度为一的素理想，即紧致子集的维数为一的通用点。

::: lemma lem:lbd-associated (主理想的相关素理想) {lean="none: the proof is long and is left to a later pass"}
设$A$为一个诺特整闭域，且$a \in A$、$a \neq 0$。模$A/aA$的每个关联素理想$\mathfrak{p}$的高程为$1$，且$A_{\mathfrak{p}}$是一个离散赋值环。
:::

::: proof
由@prop:pdec-ass-exact的第3部分可知，$B = A_{\mathfrak{p}}$的最大理想$\mathfrak{m}$与$B/aB$相关。因此存在$b \in B$，使得$b \notin aB$且$\mathfrak{m}b \subseteq aB$。将$\beta = b/a$放入域的分数域中，则有$\beta \notin B$和$\beta\mathfrak{m} \subseteq B$。

假设 $\beta\mathfrak{m} \subseteq \mathfrak{m}$。乘法运算由 $\beta$ 构成的是有限生成的 $B$-模 $\mathfrak{m}$ 的一个内态射。由 @lem:intx-determinant-trick，在 $B$ 上关于 $\beta$ 的首一多项式会消去 $\mathfrak{m}$。我们有 $\mathfrak{m} \neq 0$，因为 $a \neq 0$ 且 $aB \neq B$。因此 $\beta$ 是该多项式的根。但 $B$ 是整闭的，所以 $\beta \in B$，矛盾。

因此 $\beta\mathfrak{m} = B$，且 $\mathfrak{m} = \beta^{-1}B$是主理想的。由 @thm:kpit-principal可知 $\mathfrak{p}$的高度至多为 $1$，且它不是 $0$。所以 $B$是一个维数为 $1$的诺特局部域，其极大理想是主理想。由 @thm:dede-dvr知，它是离散赋值环。
:::

::: theorem thm:lbd-intersection (在维数为一的情形下是正则的) {lean="none: the proof is long and is left to a later pass"}
设$A$为一个诺特整闭域，其分式域为$K$。则
$$ A = \bigcap_{\operatorname{ht}\mathfrak{p} = 1} A_{\mathfrak{p}} $$ {#eq:lbd-intersection}
在$K$中，对于一个域$A$，不存在高度为$1$的素理想，且空交集是$K$。
:::

::: proof
设 $b/a \in K$，并设 $a, b \in A$ 和 $a \neq 0$，且假设 $b/a \notin A$。则 $A/aA$ 中由 $b$ 生成的子模不是 $0$。因此它有一个关联素理想 $\mathfrak{p}$（@prop:pdec-ass-nonempty），它是某个 $cb$ 的类的 annihilator。由 @lem:lbd-associated 知 $\mathfrak{p}$ 的高度为 $1$。若 $b/a \in A_{\mathfrak{p}}$，则 $sb \in aA$ 对某个 $s \notin \mathfrak{p}$ 成立。于是 $s$ 杀死了 $cb$ 的类，矛盾。故 $b/a \notin A_{\mathfrak{p}}$。
:::

::: example ex:lbd-not-normal (非正态分布情况)
设$A = k[x^2, x^3, y, xy]$，这是多项式环，其中单项式$x$的系数为$0$。它不是整闭的，因为$x = xy/y$是$T^2 - x^2$的根。我们有$x = xy/y$和$x = x^3/x^2$。所以对每个包含$y$和$x^2$中至少一个的素理想$\mathfrak{p}$，都有$x \in A_{\mathfrak{p}}$。同时包含它们的素理想也包含$xy$和$x^3$。所以它是原点处的极大理想，其高度为$2$。因此$x$在交@eq:lbd-intersection中，但不在$A$中。
:::

## 相同的方案

设$X$为一个积分方案。我们使用@prop:schm-function-field的函数域$K(X)$。它是通用点处的局部环，方案的截面环和局部环都是它的子环。我们说$f \in K(X)$在$x$处是*正则*的，如果$f \in \mathcal{O}_{X, x}$。对于一点$x$，数$\dim\mathcal{O}_{X, x}$是$x$闭包的余维数（@prop:mph-dimension-local）。我们称$x$为*余维一的点*，如果它满足$1$。

::: corollary cor:lbd-codim-one (函数与截面) {lean="none: the proof is long and is left to a later pass"}
设$X$为诺特整正则方案。

1. 如果$f \in K(X)$在所有一维余维点处是正则的，则$f \in \Gamma(X, \mathcal{O}_X)$。如果$f$也在这些点的局部环中是单位，则$f \in \Gamma(X, \mathcal{O}_X)^\times$。
2. 设$Z \subseteq X$以$\operatorname{codim}(Z, X) \geq 2$闭合，且$\mathcal{E}$在$X$上局部自由且有限秩。则$\Gamma(X, \mathcal{E}) \to \Gamma(X \setminus Z, \mathcal{E})$是双射。
3. 在第二部分中，限制$\operatorname{Pic}(X) \to \operatorname{Pic}(X \setminus Z)$是单射的。
:::

::: proof
1. 设$U = \operatorname{Spec} A$为一个非空仿射开集。$U$中维数为一的点是$A$中高度为一的素理想。因此$f \in A$由@thm:lbd-intersection得出。这些元素在$K(X)$上一致，故它们是同一个全局函数。对于第二个结论，将第一个结论应用于$f^{-1}$。
2. 若$\mathcal{E} = \mathcal{O}_X^r$，则由第1部分可知，因为所有亏维为一的点均在$X \setminus Z$中。一般情形可通过$X$的一个开覆盖来实现，覆盖中的每一块上$\mathcal{E}$是自由的。各块上的截面是唯一的，因此在重叠区域上一致。
3. 设$\mathcal{L}$在$X$上可逆，$s$是$\mathcal{L}$在$X \setminus Z$上的截面，并且在该处生成它。那么$s^{-1}$生成$\mathcal{L}^\vee$。由第2部分，两者都延拓到$X$。它们的乘积在$X \setminus Z$上是$1$，从而在$X$上也是。所以$s$在$X$上生成$\mathcal{L}$。
:::

对于域上的平面及$Z$的原点，第二部分带有$\mathcal{E} = \mathcal{O}$的是@prop:aff-punctured再次成立。现在它对每个域上的整数正则曲面及其上的每个闭点都成立。

::: check chk:lbd-height-one
1. 将$\mathbb{Z}$表示为交集@eq:lbd-intersection。在$\mathbb{Q}$中，哪一个元素对所有素数$p \neq 5$都属于$\mathbb{Z}_{(p)}$，却不属于$\mathbb{Z}$？
2. 求 $\Gamma(U, \mathcal{O})$ 对 $U = \operatorname{Spec}\mathbb{Z}[x] \setminus \{(5, x)\}$ 的导数。
3. 为什么@cor:lbd-codim-one的第2部分对去掉一个点的仿射线没有说明？
4. 设$A$如@ex:lbd-not-normal所述。求$A/yA$的一个相伴素理想，其高度为$2$。
:::
