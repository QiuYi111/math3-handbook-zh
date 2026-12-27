---
title: 线性规划的对偶性
---

第四章写出了线性规划的对偶问题（@eq:ldual-lp-dual），并证明了弱对偶性。强对偶性来自Slater条件，或来自仿射约束只需一个可行点的说明。本节直接证明线性规划的强对偶性两次：一次用Farkas引理，一次用单纯形法的最后一个表。第二次证明能算出对偶解。

## 对偶问题

::: definition def:lpsx-dual (线性规划的对偶问题)
问题@eq:lpsx-standard的对偶问题是
$$ \text{maximize } \ \langle b, y \rangle \quad \text{subject to} \quad A^{\mathsf T} y \le c , \qquad y \in \mathbb{R}^m . $$ {#eq:lpsx-dual}
于是问题@eq:lpsx-standard称为原问题。其值为$p^*$，对偶问题的值为$d^*$；若对偶问题不可行，则$d^* = -\infty$。
:::

::: lean def:lpsx-dual
:::

对偶问题为原问题的每个方程设一个变量，为原问题的每个变量设一个约束。对含不等式的问题，同样的配对也成立。原问题与对偶问题
$$ \begin{gathered} \text{minimize } \langle c, x \rangle \ \text{ s.t. } \ Ax \ge b , \ x \ge 0 \\ \text{and} \qquad \text{maximize } \langle b, y \rangle \ \text{ s.t. } \ A^{\mathsf T} y \le c , \ y \ge 0 \end{gathered} $$ {#eq:lpsx-dual-inequality}
是一对，因为$Ax - s = b$中的剩余变量给矩阵加上列$-e_i$，它们的约束$-y_i \le 0$使得$y \ge 0$。一般来说，对于最小化的原问题，规则如下。

| 原问题 | 对偶问题 |
|---|---|
| 约束条件 $\langle a_i, x \rangle = b_i$ | 变量 $y_i$ 自由 |
| 约束条件 $\langle a_i, x \rangle \ge b_i$ | 变量 $y_i \ge 0$ |
| 约束条件 $\langle a_i, x \rangle \le b_i$ | 变量 $y_i \le 0$ |
| 变量 $x_j \ge 0$ | 约束 $\langle A_j, y \rangle \le c_j$ |
| 变量 $x_j$ 无约束 | 约束 $\langle A_j, y \rangle = c_j$ |
| 变量 $x_j \le 0$ | 约束 $\langle A_j, y \rangle \ge c_j$ |

这里$a_i$是行$i$和列$A_j$的$j$ of $A$。每条规则在进行@sec:lpsx-programs的转换后都源于@def:lpsx-dual。对偶的对偶就是原问题：将@eq:lpsx-dual写成“在$-A^{\mathsf T} y \ge -c$$y$自由的条件下最小化$\langle -b, y \rangle$”，表格则给出“在$-Ax = -b$$x \ge 0$的条件下最大化$\langle -c, x \rangle$”。

::: proposition prop:lpsx-weak-duality (弱对偶性)
若$x$对@eq:lpsx-standard可行，且$y$对@eq:lpsx-dual可行，则
$$ \langle c, x \rangle - \langle b, y \rangle = \sum_{j=1}^n x_j \, (c - A^{\mathsf T} y)_j \ge 0 . $$ {#eq:lpsx-gap}
所以 $d^* \le p^*$。
:::

::: proof
因为$Ax = b$，所以$\langle b, y \rangle = \langle Ax, y \rangle = \langle x, A^{\mathsf T} y \rangle$，这就得到该恒等式。每一项都是两个$\ge 0$的数之积。
:::

::: lean prop:lpsx-weak-duality
:::

这是@thm:ldual-weak的一个特例，仅需一行证明。数@eq:lpsx-gap是配对$x, y$的对偶间隙。

## 对偶定理

::: theorem thm:lpsx-duality (线性规划的对偶定理) {lean="none: Mathlib has no duality theorem for linear programs and no proof that a finitely generated cone is closed"}
若原问题@eq:lpsx-standard具有有限最优值$p^*$，则对偶@eq:lpsx-dual存在最优解，且$d^* = p^*$。两个最优值均可达。
:::

这是**线性规划的对偶定理**。它不需要Slater型的条件。J. von Neumann于1947年向Dantzig介绍了这个定理；首个正式发表的证明由D. Gale、H. Kuhn和A. Tucker给出 [@gale1951]。

::: proof
*来自Farkas引理。* 由弱对偶性可知，只需找到一个$y$满足$A^{\mathsf T} y \le c$和$\langle b, y \rangle \ge p^*$。假设这样的不存在。那么系统$M y \le h$与
$$ M = \begin{pmatrix} A^{\mathsf T} \\ -b^{\mathsf T} \end{pmatrix} , \qquad h = \begin{pmatrix} c \\ -p^* \end{pmatrix} $$
无解，由@cor:cvxs-farkas-inequalities知存在$x \in \mathbb{R}^n$和$t \in \mathbb{R}$，满足$x \ge 0$、$t \ge 0$、$Ax - tb = 0$和$\langle c, x \rangle - t p^* < 0$。若$t > 0$，则$x / t$是原问题的可行解，成本为$\langle c, x \rangle / t < p^*$，这不可能。若$t = 0$，则$Ax = 0$、$x \ge 0$和$\langle c, x \rangle < 0$。由于$p^*$有限，原问题有可行点$x_0$，且对每个$\lambda \ge 0$，$x_0 + \lambda x$都可行，其成本趋于$-\infty$。这也不可能。所以$y$存在，并且由$\langle b, y \rangle = p^*$知它是对偶问题的最优解。由@thm:lpsx-fundamental，原问题取到$p^*$。

*从单纯形法出发。* 使用 Bland 规则运行两阶段法。由于 $p^*$ 是有限的，@cor:lpsx-three-outcomes 表明该过程以原问题中去掉冗余行后的最优基 $B$ 结束。令 $y = A_B^{-\mathsf T} c_B$ 为 $B$ 的对偶变量，其中 $A_B$ 取自 $A$ 的原始行，且对每个被删除的行 $i$ 设定 $y_i = 0$。第 @alg:lpsx-tableau 步中的第 1 步中，缩减成本 $c - A^{\mathsf T} y$ 为 $\ge 0$，因此 $y$ 对偶可行。其值为 $\langle b, y \rangle = \langle c_B, x_B \rangle = p^*$，如 @prop:lpsx-cost-identity 的证明所示。由弱对偶性可知，$y$ 为最优解。
:::

第二个证明还说明：最优对偶解可以从最后一张表里读出。在@eq:lpsx-diet-standard中，剩余变量$s_i$的列是$-e_i$，其成本为$0$，因此它的缩减成本是$\bar c_{s_i} = 0 - \langle y, -e_i \rangle = y_i$。@fig:lpsx-tableau的最后一行在$s_1$、$s_2$和$s_3$下的数值分别为$1$、$1$和$0$，所以$y = (1, 1, 0)$。这些就是第1章和第4章中的乘子。

## 互补松弛性与四种情形

::: proposition prop:lpsx-complementary-slackness (互补松弛性) {lean="none: the direction from optimality needs the duality theorem, which Mathlib does not have"}
设$x$对@eq:lpsx-standard可行，且$y$对@eq:lpsx-dual可行。则$x$与$y$均最优当且仅当
$$ x_j \, (c - A^{\mathsf T} y)_j = 0 \quad \text{for all } j . $$ {#eq:lpsx-complementary}
对于这对@eq:lpsx-dual-inequality，条件是$x_j (c - A^{\mathsf T} y)_j = 0$对所有$j$成立，且$y_i (Ax - b)_i = 0$对所有$i$成立。
:::

::: proof
若两者均为最优，则由@thm:lpsx-duality得$\langle c, x \rangle = p^* = d^* = \langle b, y \rangle$，所以和@eq:lpsx-gap为$0$。它的各项$\ge 0$，所以每一项都是$0$。反之，若每一项都是$0$，则$\langle c, x \rangle = \langle b, y \rangle$。由弱对偶性，任何可行$x'$的成本都不低于$\langle b, y \rangle$，任何可行$y'$的收益都不超过$\langle c, x \rangle$。对于带不等式的配对，把这一结论用于引入剩余变量$s = Ax - b$后的标准形式，其缩减成本为$y_i$。
:::

这是第3章的对偶互补松弛条件，用于线性规划。用文字说：一个正的原始变量对应一个紧的对偶约束；一个有松弛的对偶约束对应一个为$0$的原始变量。在饮食问题中，$x = (1, 2)$使第三个需求出现松弛，$x_1 + 3x_2 = 7 > 6$，确实$y_3 = 0$。$x_1$和$x_2$都为正，两个对偶约束都是紧的：$2 + 1 + 0 = 3$和$1 + 1 + 0 = 2$。检查互补松弛性，是验证猜出的解对的最快方法。@fig:lpsx-duality给出了一对小问题，它们的两个可行集都画了出来。

::: figure fig:lpsx-duality {fig=c4-lpsx-duality width=0.95}
一对对偶问题。（a）原问题：在$x_1 + x_2 \ge 2$、$x_1 + 3x_2 \ge 3$和$x \ge 0$的约束下，最小化$2x_1 + 3x_2$。它的可行集无界，成本$\frac92$的虚线在$(\frac32, \frac12)$处与它接触。（b）对偶问题：在$y_1 + y_2 \le 2$、$y_1 + 3y_2 \le 3$和$y \ge 0$的约束下，最大化$2y_1 + 3y_2$。值$\frac92$的虚线在$(\frac32, \frac12)$处与它的可行集接触。两个值都是$\frac92$，且互补松弛性的四个条件都成立。
:::

::: proposition prop:lpsx-four-cases (四种情况) {lean="none: the proof needs the duality theorem, which Mathlib does not have"}
对于一个原问题 @eq:lpsx-standard 和其对偶问题 @eq:lpsx-dual，以下情况恰好成立之一。

1. 两者都有最优解，且$p^* = d^*$。
2. 原问题无界，$p^* = -\infty$，对偶问题不可行。
3. 对偶无界，$d^* = +\infty$，而原问题无可行解。
4. 两者均不可行。
:::

::: proof
若$p^*$有限，则由@thm:lpsx-duality知情形1成立。若$p^* = -\infty$，则不存在对偶可行解$y$，因为每个可行解$y$都会给出界$\langle b, y \rangle \le p^*$。这是情形2。若原问题不可行而对偶可行，则$d^*$不是有限的。否则，对偶问题（其对偶就是原问题）应用@thm:lpsx-duality，就会给出原问题的最优解。所以$d^* = +\infty$，这是情形3。剩下的就是情形4。
:::

所有四种情况都会出现。饮食问题属于第一种情况。对于第二种情况，取“在约束条件$x_1 - x_2 = 0$、$x \ge 0$下最小化$-x_1$”：点$(t, t)$的代价为$-t$，而对偶约束$y \le -1$与$-y \le 0$相互矛盾。第三种情况是第二种情况中角色互换的结果。对于第四种情况，取约束条件$x_1 - x_2 = 1$、$-x_1 + x_2 = 1$以及代价$c = (-1, -1)$。两个方程相加得到$0 = 2$。对偶约束$y_1 - y_2 \le -1$与$-y_1 + y_2 \le -1$相加得到$0 \le -2$。

## 影子价格

对偶解衡量了最优成本如何依赖于$b$。设$p^*(b)$为@eq:lpsx-standard关于右端项的最优值函数。

::: proposition prop:lpsx-shadow-prices (影子价格) {lean="none: the proof needs the duality theorem and the stability of an optimal basis, which Mathlib does not have"}
1. 设$B$为右端项$b$的最优基，满足$x_B = A_B^{-1} b > 0$，且设$y = A_B^{-\mathsf T} c_B$。则$B$在$b'$接近$b$时仍为最优，且$p^*(b') = \langle b', y \rangle$。特别地，$\partial p^* / \partial b_i = y_i$。
2. 若对偶可行集非空，则其中有有限个点$y^1, \dots, y^k$，使得对任意满足$p^*(b)$有限的$b$，都有$p^*(b) = \max_l \langle b, y^l \rangle$。所以$p^*$在该区域上是凸的，且是分段线性的。
:::

::: proof
1. 点$A_B^{-1} b'$连续地依赖于$b'$，所以在$b'$接近$b$时它仍为$> 0$，且$B$是$b'$的可行基。它的缩减成本不依赖于$b'$，所以仍为$\ge 0$，且$B$最优。其成本为$\langle c_B, A_B^{-1} b' \rangle = \langle y, b' \rangle$。
2. 由@thm:lpsx-minkowski-weyl可知，对偶可行集为$\operatorname{conv} \{ y^1, \dots, y^k \} + \operatorname{cone} \{ z^1, \dots, z^l \}$。若$p^*(b)$有限，则由@thm:lpsx-duality知，它等于该集合上$\langle b, y \rangle$的最大值。该最大值有限，因此对每个$j$，都有$\langle b, z^j \rangle \le 0$，且其值等于$\max_l \langle b, y^l \rangle$。有限多个线性函数的最大值是凸且分段线性的。
:::

$y_i$是约束条件的**影子价格**：$y_i$是最优成本随$b_i$上升的速率。在线性规划中，这就是@thm:ldual-sensitivity，该速率在整个邻域内都成立。对于饮食问题，把第一个需求从$4$改为$t$。最优成本是
$$ p^*(t) = \max \Big\{ 6 , \ t + 3 , \ \frac{7t + 6}{5} , \ \frac{3t}{2} \Big\} , $$
对偶可行集四个点上的最大值：$(0, 2, 0)$、$(1, 1, 0)$、$(\frac75, 0, \frac15)$和$(\frac32, 0, 0)$。第一需求的影子价格在$t < 3$时为$0$，此时该需求有松弛。它在$(3, \frac92)$上为$1$，在$(\frac92, 12)$上为$\frac75$，在$t > 12$时为$\frac32$。在图上的每个顶点处，最优基都会改变。@fig:lpsx-shadow给出了该图，而@exr:ldual-diet-range在第4章中也得到了同一个函数。

::: figure fig:lpsx-shadow {fig=c4-lpsx-shadow width=0.75}
饮食问题的最优成本作为第一需求$t$的函数。它在$t = 3$之前恒为$6$，之后以斜率$1$、$\frac75$和$\frac32$上升，拐点在$t = 3$、$\frac92$和$12$处。在$t = 4$处，成本为$7$，斜率$1$的加粗线段就是影子价格$y_1 = 1$。
:::

这个函数是凸的，正如第2部分所说：价格随需求增长而上升，因为每个新增单位都必须来自更贵的食物组合。

tableau 也给出了第二种方法。对偶单纯形法使用的基，其缩减成本为$\ge 0$，因此$y$对偶可行，而某些$x_{B(i)}$为负数。它选择主元来消除负值，当$x_B \ge 0$时停止。它是在同一张 tableau 上对偶问题应用的单纯形法。在$b$变化或新增约束之后，它是首选方法，因为旧的最优基仍然对偶可行；C7 就是这样用于整数规划的。

F4 用 Fourier 和 Motzkin 消元法证明了 Farkas 引理，其附注承诺该引理会在本卷中给出线性规划的对偶性。对@thm:lpsx-duality的第一个证明兑现了这一承诺。

::: check chk:lpsx-duality
用互补松弛性证明$x = (1, 2)$和$y = (1, 1, 0)$是形式为@eq:lpsx-dual-inequality的饮食问题的最优解。然后用影子价格$y_2 = 1$估计第二需求从$3$改为$3.1$时的最优成本。
:::
