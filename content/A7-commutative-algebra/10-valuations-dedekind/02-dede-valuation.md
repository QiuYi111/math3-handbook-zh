---
title: 赋值环
---

在$\mathbb{Q}$中固定一个素数$p$。每个非零分数都可写成$p^n a/b$，其中$p \nmid a$，且$p \nmid b$。对$n \ge 0$，它属于$\mathbb{Z}_{(p)}$；对$n \le 0$，它的逆元也是如此。这一性质定义了一类环。

::: definition def:dede-valuation-ring (赋值环)
设$K$是一个域。$K$的一个子环$V$称为$K$的**赋值环**，是指对每个非零的$\alpha \in K$，$\alpha$、$\alpha^{-1}$中至少有一个属于$V$。
:::

::: lean def:dede-valuation-ring
:::

于是$K$是$V$的分式域，因为$\alpha = \alpha/1$或$\alpha = 1/\alpha^{-1}$。所以，如果一个整环是它自身分式域的赋值环，就称它为赋值环。域$K$是它自身的赋值环。环$\mathbb{Z}$不是赋值环，因为它既不含$2/3$也不含$3/2$。

::: proposition prop:dede-valuation-local (基本性质)
设$V$是$K$的赋值环。

1. 对于$V$的理想$I$和$J$，有$I \subseteq J$或$J \subseteq I$。
2. $V$是一个局部环。
3. $V$的每个有限生成的理想都是主理想。
4. $V$是整闭的。
:::

::: proof
1. 假设$I \not\subseteq J$，取$a \in I$与$a \notin J$。设$b \in J$非零。若$a/b \in V$，则$a = (a/b)b \in J$，这为假。所以$b/a \in V$，且$b = (b/a)a \in I$。因此$J \subseteq I$。
2. 环$V$不为零，所以它有极大理想。由第1部分可知，两个极大理想中一个包含另一个，所以它们相等。
3. 由第1部分可知，在由这些给定生成元中的某一个生成的理想中，存在一个最大的。它包含所有生成元。
4. 设$\alpha \in K$满足$\alpha^n + c_1\alpha^{n-1} + \dots + c_n = 0$，且满足$c_i \in V$与$n \ge 1$。若$\alpha \notin V$，则$\alpha^{-1} \in V$。将方程乘以$\alpha^{-(n-1)}$得$\alpha = -(c_1 + c_2\alpha^{-1} + \dots + c_n\alpha^{-(n-1)}) \in V$，矛盾。
:::

::: lean prop:dede-valuation-local
:::

## 估值

$p^n a/b$ 的指数 $n$ 一般而言是有序群的一个元素。*有序阿贝尔群* 是一个带有全序的阿贝尔群 $\Gamma$，满足 $\gamma \le \delta$ 蕴含 $\gamma + \varepsilon \le \delta + \varepsilon$。例子包括 $\mathbb{Z}$、$\mathbb{Q}$ 和 $\mathbb{R}$，以及带有字典序的 $\mathbb{Z}^2$：当 $i < i'$ 时为 $(i, j) < (i', j')$，或 $i = i'$ 且 $j < j'$。在这样的群 $n\gamma = 0$ 中，若满足 $n \ge 1$，则必然有 $\gamma = 0$，因为 $\gamma > 0$ 可推出 $n\gamma > 0$。

::: definition def:dede-valuation (估值，值群)
设$K$是一个域，$\Gamma$是一个有序阿贝尔群。$K$上取值于$\Gamma$的赋值是一个映射$v \colon K^\times \to \Gamma$，使得对所有$\alpha, \beta \in K^\times$

1. $v(\alpha\beta) = v(\alpha) + v(\beta)$;
2. $v(\alpha + \beta) \ge \min(v(\alpha), v(\beta))$，若$\alpha + \beta \ne 0$。

$\Gamma$的子群$v(K^\times)$是$v$的**值群**。**离散赋值**是值群为$\mathbb{Z}$的赋值。我们规定$v(0) = \infty$，它大于$\Gamma$中的每个元素。
:::

::: lean def:dede-valuation
:::

我们有$v(1) = 0$和$2v(-1) = v(1) = 0$，所以$v(-1) = 0$和$v(-\alpha) = v(\alpha)$。规则2中，当两个值不同时，等号成立：
$$ v(\alpha) < v(\beta) \implies v(\alpha + \beta) = v(\alpha) . $$ {#eq:dede-min}
确实，$\alpha = (\alpha + \beta) - \beta$给出$v(\alpha) \ge \min(v(\alpha + \beta), v(\beta))$。由于$v(\beta) > v(\alpha)$，最小值为$v(\alpha + \beta)$，所以$v(\alpha) \ge v(\alpha + \beta) \ge v(\alpha)$。

三个例子。在$\mathbb{Q}$上的$p$-进赋值$v_p(p^n a/b) = n$是离散的。在$k(x)$上，在$0$处的零点阶是离散的，对$f(0) \ne 0$和$g(0) \ne 0$有$v(x^n f/g) = n$。在每个域上，*平凡赋值*对所有$\alpha \ne 0$都取$v(\alpha) = 0$，其值群为$0$。

下一个命题说明，赋值环与赋值是同一回事。@fig:dede-valuation对$\mathbb{Z}_{(p)}$说明了这一点。

::: figure fig:dede-valuation {fig=a7-dede-valuation width=0.85}
$\mathbb{Q}$上的$2$-进赋值。每个数都标在其取值群$\mathbb{Z}$中的值上方。值至少为$0$的实心点属于赋值环$\mathbb{Z}_{(2)}$。带圈的点$0$对应单位，空心点对应环外的数。
:::

::: proposition prop:dede-value-group (赋值环来自赋值)
1. 设$v$是$K$上的赋值。那么$V = \{\alpha \in K : v(\alpha) \ge 0\}$是$K$的赋值环。它的单位是满足$v(\alpha) = 0$的$\alpha$，它的极大理想是$\{\alpha : v(\alpha) > 0\}$。
2. 设$V$是$K$的赋值环。在群$K^\times/V^\times$上规定$\alpha V^\times \le \beta V^\times$，当$\beta/\alpha \in V$时。这是一个有序阿贝尔群，且$K^\times \to K^\times/V^\times$是一个赋值，其赋值环是$V$。
3. 设$v$和$v'$是$K$上的赋值，且赋值环相同。那么存在有序群的同构$\varphi \colon v(K^\times) \to v'(K^\times)$，使得在$K^\times$上$v' = \varphi \circ v$。
:::

::: proof
1. 两个法则和 $v(-1) = 0$ 表明 $V$ 是一个子环。由于 $v(\alpha^{-1}) = -v(\alpha)$，其中一个 $\alpha$、$\alpha^{-1}$ 位于 $V$ 中，且两者都位于其中当且仅当 $v(\alpha) = 0$。局部环的最大理想是其所有非单位元素的集合。
2. 这个关系不依赖于代表元。因为$V$对乘法封闭，所以它是传递的；因为$\beta/\alpha$和$\alpha/\beta$是$V$中的单位，所以它是反对称的。因为$V$是赋值环，所以它是全的，并且它与乘法相容。对于法则2，令$v(\alpha) \le v(\beta)$。则$(\alpha + \beta)/\alpha = 1 + \beta/\alpha \in V$，所以$v(\alpha + \beta) \ge v(\alpha)$。值至少为$v(1)$的元素正是$V$中的元素。
3. 由第1部分，两个映射的核都是$V^\times$，所以两个值群作为群都是$K^\times/V^\times$。在两个情形中，$v(\alpha) \le v(\beta)$都表示$\beta/\alpha \in V$。
:::

::: lean prop:dede-value-group
:::

所以我们可以谈论$V$的值群。这个值群是$0$当且仅当$V = K$。下一个例子的值群不是$\mathbb{R}$的子群。

::: example ex:dede-lex (值群为$\mathbb{Z}^2$的赋值)
设$K = k(x, y)$。对非零多项式$f = \sum c_{ij}x^iy^j$，令$v(f)$为$\mathbb{Z}^2$上字典序中满足$c_{ij} \ne 0$的最小对$(i, j)$。$f$和$g$的最小项之积是$fg$的最小项，所以$v(fg) = v(f) + v(g)$。$f + g$的每一项是$f$或$g$的项，所以法则2成立。令$v(f/g) = v(f) - v(g)$。这不依赖于分数的表示；把两个分数通分后，法则2由多项式情形推出。我们有$v(x) = (1, 0)$和$v(y) = (0, 1)$，所以值群是$\mathbb{Z}^2$。

设$V$为赋值环。每个正的值至少为$(0, 1)$，所以极大理想是$(y)$。但对所有$n$都有$v(x) > nv(y)$，所以$x$被$y$的任意次幂整除（@fig:dede-lex）。在
$$ (x) \subset (x/y) \subset (x/y^2) \subset \cdots $$
每一步都是严格的，所以$V$不是诺特环。结合$0$，值的第一坐标为 0 的元素构成一个素理想$\mathfrak{p}$，它是这个链的并，并且$0 \subset \mathfrak{p} \subset (y)$。所以$\dim V \ge 2$。@exr:dede-lex用代换描述了$V$。
:::

::: figure fig:dede-lex {fig=a7-dede-lex width=0.6}
值群$\mathbb{Z}^2$带有字典序，其中$x$的值为$(1, 0)$，$y$的值为$(0, 1)$。阴影区域内的实心点是值至少为$0$的点：原点、原点上方的点，以及原点右侧的所有点。空心点是负值。$x$的值比$y, y^2, y^3$的所有值都大，依此类推。
:::

## 每个局部环都包含在一个赋值环中

设$B \subseteq C$为局部环，极大理想为$\mathfrak{m}_B$和$\mathfrak{m}_C$。当$\mathfrak{m}_C \cap B = \mathfrak{m}_B$时，我们说$C$*支配*$B$。只需$\mathfrak{m}_B \subseteq \mathfrak{m}_C$，因为这时$\mathfrak{m}_C \cap B$是$B$的真理想，并且包含$\mathfrak{m}_B$。例如，$\mathbb{Z}_{(p)}$被$\mathbb{Z}_{(p)}$支配，而不被$\mathbb{Q}$支配。

::: theorem thm:dede-existence (赋值环的存在性)
设$K$为域，$A$为$K$的子环，且是局部环。则存在$K$的一个赋值环$V$，它包含$A$并支配它。
:::

::: proof
思路是取一个在支配关系下极大的局部子环，并证明它是赋值环。

*极大环存在。* 设$S$为$K$中支配$A$的所有局部子环组成的集合，按支配关系排序。它包含$A$。设$(B_i)$是$S$中的一个非空链，极大理想为$\mathfrak{m}_i$，令$C = \bigcup B_i$和$\mathfrak{n} = \bigcup \mathfrak{m}_i$。则$C$是子环，$\mathfrak{n}$是$C$的理想，因为有限多个元素都在同一个$B_i$中。若$c \in B_i$不在$\mathfrak{n}$中，则$c \notin \mathfrak{m}_i$，所以$c$是$B_i$和$C$的单位。另外$1 \notin \mathfrak{n}$。所以$C$是局部环，极大理想为$\mathfrak{n}$；并且它支配每个$B_i$，因为$\mathfrak{m}_i \subseteq \mathfrak{n}$。由佐恩引理，$S$有极大元$V$，其极大理想为$\mathfrak{m}$。

*两个理想中有一个是真理想。* 设$\alpha \in K$非零。我们断言$\mathfrak{m}V[\alpha] \ne V[\alpha]$或$\mathfrak{m}V[\alpha^{-1}] \ne V[\alpha^{-1}]$。假设不然，则存在方程
$$ 1 = a_0 + a_1\alpha + \dots + a_r\alpha^r, \qquad 1 = b_0 + b_1\alpha^{-1} + \dots + b_s\alpha^{-s} $$ {#eq:dede-two-equations}
其中所有$a_i, b_j \in \mathfrak{m}$。取$r$和$s$尽可能小。两者都至少为$1$，因为$1 \notin \mathfrak{m}$。必要时交换$\alpha$和$\alpha^{-1}$，可设$r \ge s$。元素$1 - b_0$是$V$的单位。所以第二方程乘以$\alpha^r(1 - b_0)^{-1}$后得到
$$ \alpha^r = c_1\alpha^{r-1} + \dots + c_s\alpha^{r-s}, \qquad c_j = (1 - b_0)^{-1}b_j \in \mathfrak{m} . $$
将它代入第一方程的项$a_r\alpha^r$。结果是与原方程形式相同、但$r$更小的方程，矛盾。

*极大环是赋值环。* 必要时交换$\alpha$和$\alpha^{-1}$，设$\mathfrak{m}V[\alpha] \ne V[\alpha]$。取$V[\alpha]$的一个极大理想$\mathfrak{n}$，使其包含$\mathfrak{m}V[\alpha]$。则局部化$V[\alpha]_{\mathfrak{n}} \subseteq K$是局部环，其极大理想包含$\mathfrak{m}$，所以它支配$V$。由极大性，它等于$V$。所以$\alpha \in V$。
:::

::: lean thm:dede-existence
:::

如果$\mathfrak{p}$是$K$的任意子环$A$的素理想，则对$A_{\mathfrak{p}}$应用定理，得到$K$的一个赋值环$V \supseteq A$，其极大理想与$A$的交是$\mathfrak{p}$。

::: corollary cor:dede-intersection (整闭包作为交集)
设$A$是域$K$的子环。$A$在$K$中的整闭包，是$K$的所有包含$A$的赋值环的交。
:::

::: proof
如果$\alpha \in K$在$A$上整，且$V \supseteq A$是$K$的赋值环，则$\alpha$在$V$上整，所以由@prop:dede-valuation-local得$\alpha \in V$。反过来，设$\alpha$在$A$上不整。由@exr:dede-intersection，存在$K$的一个赋值环，它包含$A[\alpha^{-1}]$，且其极大理想包含$\alpha^{-1}$。这个环不含$\alpha$。
:::

::: lean cor:dede-intersection
:::

对于$A = \mathbb{Z}$和$K = \mathbb{Q}$，赋值环是$\mathbb{Q}$，以及各个环$\mathbb{Z}_{(p)}$。为说明这一点，设$V \ne \mathbb{Q}$有极大理想$\mathfrak{m}$。它包含$\mathbb{Z}$，而$\mathfrak{m} \cap \mathbb{Z}$是素理想。它不等于$0$，否则所有非零整数都是$V$的单位。所以它等于某个素数$p$对应的$(p)$，且$\mathbb{Z}_{(p)} \subseteq V$。如果$V$更大，它会包含某个$p^{-n}u$，其中$n \ge 1$且$u$是$\mathbb{Z}_{(p)}$的单位，于是$p^{-1} \in V$，与$p \in \mathfrak{m}$矛盾。因此推论说：分母不被任何素数整除的分数是整数。

::: check chk:dede-valuation
1. 在@ex:dede-lex的赋值环中，$y/x$、$x/y$和$(x + y)/y$中哪些是元素，哪些是单位？
2. 求$v_2(12/5 + 3/4)$，其中@eq:dede-min。
3. $\mathbb{Z}_{(2)} \cap \mathbb{Z}_{(3)}$是$\mathbb{Q}$的赋值环吗？
:::
