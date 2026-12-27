---
title: 乒乓球
---

要证明两个元素$a, b$是自由群的一个基，必须考察$a$和$b$中每一个约化词。下一个引理通过一个作用和两个集合来实现这一点。这些元素像球一样，将一个集合中的点投到另一个集合中，如同两个球员之间的传球。

::: lemma lem:hypg-ping-pong (乒乓球引理)
设一个群作用在集合 $X$ 上，设 $a, b$ 为它的两个元素。设 $A, B \subseteq X$ 不相交且非空，满足
$$ a^n(B) \subseteq A \quad \text{and} \quad b^n(A) \subseteq B \qquad \text{for all } n \neq 0 . $$
则 $a$ 和 $b$ 是秩为 $2$ 的自由群的一组基。
:::

这是两个元素的**乒乓球引理**。

::: proof
设$w$是$a, b$中的一个约化词，且不为空。我们证明$w \neq 1$。首先假设$w = a^{n_1}b^{n_2}a^{n_3} \cdots a^{n_k}$以$a$的幂开始并结束，且所有$n_i \neq 0$均成立。最后一个幂将$B$映射到$A$，倒数第二个幂将此结果映射到$B$，依此类推。因此$w(B) \subseteq A$，且$w \neq 1$。若$w$有另一种形式，则取$n$大于$w$中所有指数的绝对值。那么$a^nwa^{-n}$具有第一种形式，故不是$1$，且$w \neq 1$。
:::

::: example ex:hypg-sanov (两个矩阵)
矩阵$a = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$和$b = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$生成一个秩为$2$的自由群。它们通过$a^n(x, y) = (x + 2ny, y)$和$b^n(x, y) = (x, y + 2nx)$作用于$\mathbb{R}^2$。设$A$为所有满足$|x| > |y|$的$(x, y)$的集合，$B$为满足$|x| < |y|$的集合。对于$(x, y) \in B$和$n \neq 0$，有$|x + 2ny| \geq 2|y| - |x| > |y|$，因此$a^n(B) \subseteq A$。同样地，$b^n(A) \subseteq B$成立。在$\mathbb{H}^2$上，矩阵通过$z \mapsto z + 2$和$z \mapsto \frac{z}{2z + 1}$（@fig:hypg-pingpong）作用。
:::

::: figure fig:hypg-pingpong {fig=g17-hypg-pingpong width=0.62}
圆盘上 @ex:hypg-sanov 的运动 $a$ 和 $b$。四个半圆盘在四个理想点 $-1, 0, 1, \infty$ 处相切。$a$ 把 $A_-$ 的外部映到 $A_+$ 上；$b$ 把 $B_-$ 的外部映到 $B_+$ 上。对于所有 $n \neq 0$，$a^n$ 把二者之间的部分映到 $A_- \cup A_+$ 中；$b^n$ 把它映到 $B_- \cup B_+$ 中。
:::

::: pitfall
该假设必须对所有 $n \neq 0$ 成立，所以 $a$ 和 $b$ 具有无限阶。对于有限阶元素，可以问它是否对所有 $a^n \neq 1$ 和 $b^n \neq 1$ 成立。若两个阶中至少有一个不小于 $3$，就得到 $\langle a \rangle$ 与 $\langle b \rangle$ 的自由积。对于两个阶为 $2$ 的元素，它不成立。设 $a$ 和 $b$ 都是交换两点 $1$ 与 $2$ 的对换，且 $A = \{ 1 \}$，$B = \{ 2 \}$。包含关系成立，但 $ab = 1$。
:::

## 双曲群的自由子群

::: theorem thm:hypg-free-subgroup (自由子群)
设 $G$ 为双曲群，设 $g \in G$ 的阶无限，设 $x \in G$ 满足 $x \notin E(g)$，并设 $h = xgx^{-1}$。则对所有充分大的 $N$，$g^N$ 和 $h^N$ 是秩为 $2$ 的自由群的一组基。所以，双曲群要么是有限群，要么有一个同构于 $\mathbb{Z}$ 的指数有限的子群，要么包含秩为 $2$ 的自由群。
:::

::: proof
固定 $\delta$，并令 $R$ 为 @thm:hypg-morse 对拟测地线 $s \mapsto g^{\lfloor s \rfloor}$ 和 $s \mapsto h^{\lfloor s \rfloor}$ 给出的常数。

$(g^i \mid h^j)_1$的数值在$i, j \neq 0$下是有界的。假设不然，则对某些固定的$i$和$j$的符号而言，它们是无界的。设二者均为正，其他情况类似。令$l \geq 0$。选取$i, j > 0$，使得对所有$j' \leq l$，有$(g^i \mid h^j)_1$大于$|h^{j'}|$，且大于$2|x| + |g^l| + R + 2\delta$。于是$j > l$，因为$(g^i \mid h^j)_1 \leq |h^j|$。准测地线$x, xg, \dots, xg^j$经过$xg^l$，因此存在某个$u \in [x, xg^j]$，它与$xg^l$的距离小于$R$。在四边形$1, x, xg^j, h^j$中，两条边的长度为$|x|$，因为$h^j = xg^jx^{-1}$。所以$u$与某个$u' \in [1, h^j]$的距离小于$|x| + 2\delta$。现在$|u'| \leq |x| + 2\delta + R + |xg^l| < (g^i \mid h^j)_1$。由@lem:hypg-product可知，$u'$与$[1, g^i]$上的某点距离小于$4\delta$，而该点又与$g$的某次幂距离小于$R$。因此$xg^l$与$\langle g \rangle$的距离小于$T_0 = 2R + |x| + 6\delta$。

因此，对每个$l \geq 0$，存在整数$a_l$和$b_l \in B(T_0)$，满足$xg^l = g^{a_l}b_l$。由于该球是有限的，故$b_l = b_{l'}$对某个$l < l'$成立。于是有$xg^{l' - l}x^{-1} = (xg^{l'})(xg^l)^{-1} = g^{a_{l'} - a_l}$。这并非$1$，因为$g$的阶是无限的。所以$x \in E(g)$，矛盾。

*自由群。* 设$m \geq R$是所有满足$i, j \neq 0$的$(g^i \mid h^j)_1$的一个界。对$i > 0$，点$1$与从$g^{-i}$到$g^i$的每条测地线的距离都不超过$R$，所以由@lem:hypg-product，$(g^{-i} \mid g^i)_1 \leq R \leq m$；对$h$也同样成立。由@thm:hypg-centralizer的第1部分，对充分大的$N$，$|g^N|$和$|h^N|$都大于$2m + 6\delta$。设$w = s_1s_2 \cdots s_n$，其中$n \geq 1$，是$g^N$和$h^N$中的约化词，每个$s_i$是这两个元素之一或其逆。点$x_i = s_1 \cdots s_i$满足
$$ (x_{i-1} \mid x_{i+1})_{x_i} = (s_i^{-1} \mid s_{i+1})_1 \leq m , $$
因为$s_{i+1} \neq s_i^{-1}$。由@lem:hypg-broken结合$\eta = 3\delta$得$x_n \neq x_0$，所以$w \neq 1$。

*三种情况。* 若$G$是无限的，就从@prop:hypg-infinite-order中取一个$g$。若$E(g) = G$，则$\langle g \rangle$在$G$中的指数有限（@thm:hypg-centralizer）。否则，存在如上的$x$。
:::

$g$的幂停留在一条测地线附近，$h$的幂也是如此。条件$x \notin E(g)$说明，这两条线只在有界的一段上彼此接近（@fig:hypg-axes）。

::: figure fig:hypg-axes {fig=g17-hypg-axes width=0.62}
八边形群的两个运动及其在圆盘中的轴。每个运动都沿自身轴的方向平移。这些轴的端点互不相同，共四个。图中$u$的轴两端有两个阴影圆盘，它们显示了每个满足$n \neq 0$的$u^n$如何作用在圆盘的其余部分上。
:::

::: check chk:hypg-ping-pong
1. 矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$是否生成一个秩为$2$的自由群？计算$ab^{-1}a$及其幂。
2. @thm:hypg-free-subgroup的三种情况中，哪一种适用于$\mathbb{Z}/2 * \mathbb{Z}/2$，哪一种适用于$\pi_1(M_2)$？
:::
