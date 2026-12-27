---
title: 只有两种距离的集合
---

## 问题

$\mathbb{R}^n$ 中的有限点集如果存在两个数 $a > b > 0$，使得其中任意两个不同的点之间的距离是 $a$ 或 $b$，就称为**两距离集**。这样的点集最多能有多少个点？

只有一种距离时，答案是 $n + 1$，由正单纯形的顶点达到（@exr:ldim-one-distance）。有两种距离时，平面上有正五边形，含 5 个点，它的边长和对角长就是这两种距离。在空间中，正八面体含 6 个点；若边长为 1，则两种距离是 1 和 $\sqrt 2$。@fig:ldim-two-distance 展示了这两种情况。

::: figure fig:ldim-two-distance {fig=d7-ldim-two-distance width=1}
三个两距离集。带阴影的线段长度相同，灰色线段是另一种长度。左：正五边形，平面上的 5 个点。中：八面体，空间中的 6 个点，它是满足 $n = 3$ 的 @ex:ldim-pairs。右：对 $n = 2$ 用同样的构造，得到平面 $x_1 + x_2 + x_3 = 2$ 中的三个点 $e_1 + e_2$、$e_1 + e_3$、$e_2 + e_3$。这里只是一个三角形，只出现一种距离。
:::

::: example ex:ldim-pairs (含 $\binom{n+1}{2}$ 个点的构造)
设$e_1, \dots, e_{n+1}$是$\mathbb{R}^{n+1}$的标准基，并取点$e_i + e_j$，其中$i < j$。若这些对$\{i, j\}$中有两对有公共元素，则两点有两个坐标不同，距离为$\sqrt 2$。若没有公共元素，则它们有四个坐标不同，距离为2。所有点都在超平面$x_1 + \dots + x_{n+1} = 2$上，而它是$\mathbb{R}^n$的一个副本。所以对每个$n \ge 3$，在$\mathbb{R}^n$中都有$\binom{n+1}{2}$个点的两距离集。当$n = 3$时，它就是八面体。
:::

这个例子中的点数按 $n^2/2$ 增长。下一个定理表明，两距离集不可能大很多。这类界最早由 $\frac12 (n+1)(n+4)$ 给出 [@larman1977]。Blokhuis 又加了一步，得到下面的界 [@blokhuis1984]。

::: theorem thm:ldim-two-distance (两种距离)
设 $n \ge 1$。则 $\mathbb{R}^n$ 中的两距离集至多有 $\binom{n+2}{2}$ 个点。
:::

思路是给集合中的每个点 $x$ 配一个多项式，它在 $x$ 处不为零，在所有其他点处为零。这些多项式线性无关。然后我们再找包含它们所有的一个小空间。

::: proof
设$X$是一个集合，其中$a$和$b$是距离。对$x \in X$，由下式定义关于$y = (y_1, \dots, y_n)$的多项式：

$$ f_x(y) = \bigl( \lvert y - x \rvert^2 - a^2 \bigr) \bigl( \lvert y - x \rvert^2 - b^2 \bigr) . $$ {#eq:ldim-fx}

于是$f_x(x) = a^2 b^2 \ne 0$，并且对每个满足$x' \ne x$的$x' \in X$，都有$f_x(x') = 0$。

*空间。* 设$q = y_1^2 + \dots + y_n^2$。则$\lvert y - x \rvert^2 = q - 2 x \cdot y + \lvert x \rvert^2$。展开@eq:ldim-fx。取$r = 2 \lvert x \rvert^2 - a^2 - b^2$和一个实数$s$，得到

$$ f_x(y) = q^2 - 4 q \, (x \cdot y) + 4 (x \cdot y)^2 + r \, q - 2 r \, (x \cdot y) + s . $$ {#eq:ldim-expand}

所以每个$f_x$都属于由多项式$q^2$、$q y_i$、$y_i y_j$张成的空间$W$，其中$i \le j$、$y_i$、$1$。项$r q$是$y_i y_i$的和。这些是$1 + n + \binom{n+1}{2} + n + 1$个多项式，因此

$$ \dim W \le \tbinom{n+1}{2} + 2n + 2 = \tbinom{n+2}{2} + n + 1 . $$

*更多线性无关的多项式。* 我们证明：满足$x \in X$的多项式$f_x$，连同这$n + 1$个多项式$1, y_1, \dots, y_n$一起，是线性无关的。假设

$$ \sum_{x \in X} c_x f_x(y) = \alpha + \beta \cdot y $$ {#eq:ldim-relation}

其中$c_x$、$\alpha$是实数，$\beta \in \mathbb{R}^n$是向量。比较@eq:ldim-expand中的四次项和三次项。@eq:ldim-relation的右边没有这些项，所以

$$ q^2 \sum_x c_x = 0 \quad \text{and} \quad -4 q \Bigl( \sum_x c_x x \Bigr) \cdot y = 0 . $$

所以$\sum_x c_x = 0$和$\sum_x c_x x = 0$。接下来在@eq:ldim-relation中代入$y = x$，其中$x \in X$是集合中的点。左边只有一项不为0，于是得到$c_x a^2 b^2 = \alpha + \beta \cdot x$。乘以$c_x$，并对所有$x \in X$求和：

$$ a^2 b^2 \sum_x c_x^2 = \alpha \sum_x c_x + \beta \cdot \sum_x c_x x = 0 . $$

所以所有$c_x$都为0，于是$\alpha + \beta \cdot y$是零多项式，所以$\alpha = 0$和$\beta = 0$。

*计数。* 现在$W$包含$\lvert X \rvert + n + 1$个线性无关的多项式，所以$\lvert X \rvert + n + 1 \le \dim W \le \binom{n+2}{2} + n + 1$。
:::

加上额外多项式的这一步是个值得记住的技巧。如果这些线性无关的对象没有填满空间，就试着从空间中再加入一些对象。维数不变，而上界变小。

## 这个界限有多好？

对$n = 1$，上界是3。直线上的点$0, 1, 2$之间的距离为1和2，所以上界取到了。对$n = 2$，上界是6，最大点集有5个点，即正五边形。对$n = 8$，上界是45，并且存在一个有45个点的集合[@lisonek1997]。所以这个定理在维数8时是精确的。一般地，对$n \ge 3$，我们只知道最大点数在$\binom{n+1}{2}$和$\binom{n+2}{2}$之间。这两个数相差$n + 1$。平面中的值5以及$n = 8$中的集合在此直接给出，未作证明。

::: pitfall pit:ldim-span (独立，但在哪里？)
$f_x$的线性无关性是容易的一半。上界是一个包含它们的空间的维数。$n$个变量中次数不超过4的多项式构成维数为$\binom{n+4}{4}$的空间，这只给出数量级为$n^4$的上界。改进来自@eq:ldim-expand：四次项和三次项总是$q^2$和$q y_i$。
:::

如果集合的所有点都在以0为球心的球面上，那么$q$在集合上是常数。多项式变得更简单，上界变为$\frac12 n(n+3)$，见@exr:ldim-sphere。@ex:ldim-pairs的集合在球面上，所以对于球面，上界恰好比例子大$n$。

::: check chk:ldim-two-distance
1. @thm:ldim-two-distance对$n = 3$的上界是多少？这个例子有多少个点？
2. 为什么$a^2 b^2$不能为 0？
3. 一个正方形的四个顶点是否构成一个两距离集？
:::
