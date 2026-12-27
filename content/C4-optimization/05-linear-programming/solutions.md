---
title: 答案与解法
---

## 自我检测

::: answer chk:lpsx-programs
最大化 $x_1 - x_2$ 就是最小化 $-x_1 + x_2$。用 $u, v \ge 0$ 来写 $x_1 = u - v$，给第一个约束加一个松弛变量 $s_1$，给第二个约束加一个剩余变量 $s_2$。用变量 $(u, v, x_2, s_1, s_2)$，
$$ A = \begin{pmatrix} 1 & -1 & 1 & 1 & 0 \\ 1 & -1 & -1 & 0 & -1 \end{pmatrix} , \qquad b = \begin{pmatrix} 2 \\ -1 \end{pmatrix} , \qquad c = (-1, 1, 1, 0, 0) . $$
第二行可以乘以$-1$得到$b \ge 0$，这是第一阶段所需要的。最优解是$x = (2, 0)$，最优值为$2$。
:::

::: answer chk:lpsx-geometry
由$x_1 = s_3 = 0$，第三个方程给出$3x_2 = 6$，所以$x_2 = 2$。接着$s_1 = 2 - 4 = -2$和$s_2 = 2 - 3 = -1$。这个基本解不可行。对应的是点$(0, 2)$，即第三条直线与轴$x_1 = 0$的交点，它离第一项需求还差$2$，离第二项需求还差$1$。
:::

::: answer chk:lpsx-simplex
在$(6, 0)$处，基是$x_1, s_1, s_2$，只有第三个约束是紧的。乘子满足$A_B^{\mathsf T} y = c_B = (3, 0, 0)$，所以$y = (0, 0, 3)$。$x_2$的检验数是$5 - \langle (1, 1, 3), y \rangle = 5 - 9 = -4$，$s_3$的检验数是$0 - \langle -e_3, y \rangle = 3$。所以$x_2$是唯一的候选，像前面一样进基。
:::

::: answer chk:lpsx-degeneracy
这些方程是 $x + s_1 = 1$、$y + s_2 = 1$ 和 $x + y + s_3 = 2$。在 $(1, 1)$ 处，三个松弛变量都为 $0$，因此命名该顶点的基包含 $x$ 和 $y$ 以及一个松弛变量。三个基 $\{x, y, s_1\}$、$\{x, y, s_2\}$ 和 $\{x, y, s_3\}$ 的行列式分别为 $-1$、$-1$ 和 $1$，所以这三个基都是可逆的。在每一个基中，基本松弛变量都是 $0$，因此每个基本可行解都是退化的。
:::

::: answer chk:lpsx-start
最终表中$a_2$所在的行是原始各行乘以$w^{\mathsf T}$，对应$A_B^{-1}$的行$w^{\mathsf T}$。它在$A$的各列中的元素$0$说明$w^{\mathsf T} A = 0$，其中$w \ne 0$。所以$A$的各行线性相关，且$w_i \ne 0$的行$i$是其他行的线性组合。由于$P$不空，方程$i$是冗余的。该方法删去这一行和变量$a_2$，用$m - 1$行继续。
:::

::: answer chk:lpsx-duality
点$x = (1, 2)$代入后左端分别为$4$、$3$和$7$，所以它是可行的，并且只有第三个约束有余量。点$y = (1, 1, 0)$$\ge 0$，并给出$A^{\mathsf T} y = (2 + 1, 1 + 1) = (3, 2) = c$，所以它是可行的，且两个对偶约束都紧。互补松弛成立：$y_3 = 0$对应松弛的约束，$x_1, x_2 > 0$对应紧的对偶约束。所以两者都最优，值为$7$。基$x_1, x_2, s_3$非退化，所以@prop:lpsx-shadow-prices给出需求$3.1$的费用$7 + 0.1 \cdot 1 = 7.1$。这是精确的：点$(0.9, 2.2)$的费用为$7.1$。
:::

::: answer chk:lpsx-applications
这个博弈在纯策略中没有鞍点：行最小值是$-1$和$-1$，列最大值是$2$和$1$。对$y = (y_1, y_2)$，针对两列的支付是$2y_1 - y_2$和$-y_1 + y_2$。它们在$y = (\frac25, \frac35)$处相等，值为$\frac15$。同样，$Px$在$x = (\frac25, \frac35)$处的各元素相等，值为$\frac15$。于是$\min_j (P^{\mathsf T} y)_j = \frac15 = \max_i (Px)_i$，由@eq:lpsx-minimax两者都最优，值为$\frac15$。
:::

::: answer chk:lpsx-link-c3
eta 矩阵是把单位矩阵的第$3$列换成$d$得到的：
$$ E = \begin{pmatrix} 1 & 0 & 3 \\ 0 & 1 & 5 \\ 0 & 0 & 2 \end{pmatrix} . $$
$A_B E$的前两列是$x_1$和$s_1$的列。第三列是$3(2, 1, 1) + 5(-1, 0, 0) + 2(0, -1, 0) = (1, 1, 3)$，即$x_2$的列。
:::

## 练习题

::: solution exr:lpsx-standard-form
最小化 $-2x_1 + x_2 - x_3$。把自由变量拆成 $x_2 = x_2^+ - x_2^-$，在第一个约束中减去剩余变量 $s_1$，在第二个约束中加上松弛变量 $s_2$。用变量 $(x_1, x_2^+, x_2^-, x_3, s_1, s_2)$，
$$ A = \begin{pmatrix} 1 & 1 & -1 & 0 & -1 & 0 \\ 1 & 0 & 0 & -1 & 0 & 1 \\ 0 & 1 & -1 & 1 & 0 & 0 \end{pmatrix} , \qquad b = \begin{pmatrix} 1 \\ 4 \\ 3 \end{pmatrix} , \qquad c = (-2, 1, -1, -1, 0, 0) . $$
这里$s_1$是剩余变量，$s_2$是松弛变量，$x_2^+, x_2^-$是分裂变量。原问题的最大值等于此问题最小值的相反数。
:::

::: solution exr:lpsx-basic-solutions
这六个基给出这些点$(x_1, x_2, s_1, s_2, s_3)$。

| 基 | 点 | 直线 | 未满足的需求 |
| --- | --- | --- | --- |
| $x_1, x_2, s_2$ | $(\frac65, \frac85, 0, -\frac15, 0)$ | $s_1 = 0$, $s_3 = 0$ | 第二个，差 $\frac15$ |
| $x_1, s_1, s_3$ | $(3, 0, 2, 0, -3)$ | $x_2 = 0$, $s_2 = 0$ | 第三个，差 $3$ |
| $x_1, s_2, s_3$ | $(2, 0, 0, -1, -4)$ | $x_2 = 0$, $s_1 = 0$ | 第二个和第三个 |
| $x_2, s_1, s_2$ | $(0, 2, -2, -1, 0)$ | $x_1 = 0$, $s_3 = 0$ | 第一个和第二个 |
| $x_2, s_1, s_3$ | $(0, 3, -1, 0, 3)$ | $x_1 = 0$, $s_2 = 0$ | 第一个，差 $1$ |
| $s_1, s_2, s_3$ | $(0, 0, -4, -3, -6)$ | $x_1 = 0$, $x_2 = 0$ | 全部三个 |

两个非基变量是 $0$，所以每个点都在五条线中的两条上。五条线交于 $\binom52 = 10$ 个点，另外四个点是可行域的顶点。
:::

::: solution exr:lpsx-dual-max
作为最小化问题，它是“最小化 $-x_1 - x_2$，约束为 $-x_1 - 2x_2 \ge -4$，$-3x_1 - x_2 \ge -6$，$x \ge 0$”。表中给出的是“最大化 $-4u_1 - 6u_2$，约束为 $-u_1 - 3u_2 \le -1$，$-2u_1 - u_2 \le -1$，$u \ge 0$”。写成普通形式，对偶是
$$ \text{minimize } 4y_1 + 6y_2 \quad \text{subject to} \quad y_1 + 3y_2 \ge 1 , \quad 2y_1 + y_2 \ge 1 , \quad y \ge 0 . $$
原问题的最优解是两个约束都紧的顶点，$x = (\frac85, \frac65)$，值为 $\frac{14}5$。两个都满足 $x_j > 0$，所以两个对偶约束都紧：$y_1 + 3y_2 = 1$ 和 $2y_1 + y_2 = 1$。由此得 $y = (\frac25, \frac15) \ge 0$，值为 $\frac85 + \frac65 = \frac{14}5$。
:::

::: solution exr:lpsx-transport-small
设 $x_{11} = t$。四个方程给出 $x_{12} = 10 - t$、$x_{21} = 12 - t$ 和 $x_{22} = 3 + t$，而 $x \ge 0$ 给出 $0 \le t \le 10$。费用是
$$ 2t + 4(10 - t) + 3(12 - t) + (3 + t) = 79 - 4t , $$
所以最好的方案是 $t = 10$：$x_{11} = 10$，$x_{12} = 0$，$x_{21} = 2$，$x_{22} = 13$，费用为$39$。取 $w = (0, -1)$ 和 $v = (2, 0)$。于是在三条使用的路线上有 $v_1 - w_1 = 2 = c_{11}$，$v_1 - w_2 = 3 = c_{21}$ 和 $v_2 - w_2 = 1 = c_{22}$，并且 $v_2 - w_1 = 0 \le 4$。所以价格可行，满足@prop:lpsx-transport-dual的条件，该方案最优。对偶值为$12 \cdot 2 + 13 \cdot 0 - (10 \cdot 0 - 15) = 39$。
:::

::: solution exr:lpsx-phase-one-example
第一阶段最小化 $a_1 + a_2 = 5 - 2x_1 - 3x_3$。检验数为 $-2$、$0$ 和 $-3$，所以 $x_3$ 进基。比值是 $4$ 和 $\frac12$，$a_2$ 离基。现在 $a_1 = \frac72 - \frac12 x_1 - \frac32 x_2 + \frac12 a_2$，在点 $(0, 0, \frac12)$ 处和为 $\frac72$。$x_2$ 的检验数是 $-\frac32$，最负，所以 $x_2$ 进基，$a_1$ 在 $x_2 = \frac73$ 处离基。点是 $(0, \frac73, \frac53)$，和为 $0$。

第二阶段，基 $x_2, x_3$ 给出 $x_2 = \frac73 - \frac13 x_1$ 和 $x_3 = \frac53 - \frac23 x_1$，费用为 $\frac{19}3 - \frac13 x_1$。所以 $x_1$ 进基。比值是 $7$ 和 $\frac52$，$x_3$ 离基。点是 $(\frac52, \frac32, 0)$，费用为 $\frac{11}2$。在可行集上，$x_3 = t$ 给出费用 $\frac{11}2 + \frac12 t$，所以该点最优。乘子是 $y = (\frac32, -\frac12)$，且 $\langle b, y \rangle = 6 - \frac12 = \frac{11}2$。
:::

::: solution exr:lpsx-rps
按石头、布、剪刀的顺序排列行和列，
$$ P = \begin{pmatrix} 0 & -1 & 2 \\ 1 & 0 & -1 \\ -2 & 1 & 0 \end{pmatrix} . $$
它是反对称的，所以值为$0$，和通常的博弈一样。方程$P^{\mathsf T} y = 0$给出$y_2 = 2y_3$和$y_1 = y_3$，所以$y = (\frac14, \frac12, \frac14)$。于是$\min_j (P^{\mathsf T} y)_j = 0$，而由$Px = -P^{\mathsf T} y = 0$，$x = y$给出$\max_i (Px)_i = 0$。由@eq:lpsx-minimax两者都最优。行玩家有一半时间出布。该策略是唯一的：如果$y'$最优，则$P^{\mathsf T} y' \ge 0$且$\langle P^{\mathsf T} y', x \rangle = \langle y', Px \rangle = 0$，其中$x > 0$，所以$P^{\mathsf T} y' = 0$。
:::

::: solution exr:lpsx-complementary-check
该点是可行的：左边分别为$2 + 2 = 4$和$4 + 1 = 5$，成本为$16$。由于$x_1, x_3 > 0$，最优$y$必须使第一个和第三个对偶约束取等号：$y_1 + 2y_2 = 5$和$2y_1 + y_2 = 6$。因此$y = (\frac73, \frac43)$。它满足$\ge 0$，第二个对偶约束为$y_1 + y_2 = \frac{11}3 \le 4$。所以$y$是对偶可行的。两个原约束都取等号，故互补松弛成立，且$x$和$y$是最优的。验证：$4 \cdot \frac73 + 5 \cdot \frac43 = \frac{48}3 = 16$。
:::

::: solution exr:lpsx-beale-pivots
缩减成本向量 $(\bar c_1, \dots, \bar c_7)$ 的各行如下。

| 基 | 缩减成本 |
| --- | --- |
| $x_1, x_2, x_3$ | $(0, 0, 0, -\frac34, 20, -\frac12, 6)$ |
| $x_4, x_2, x_3$ | $(3, 0, 0, 0, -4, -\frac72, 33)$ |
| $x_4, x_5, x_3$ | $(1, 1, 0, 0, 0, -2, 18)$ |
| $x_6, x_5, x_3$ | $(-2, 3, 0, \frac14, 0, 0, -3)$ |

在每个比值检验中，最小值是$0$，出现在$x_{B(i)} = 0$的一行，因此每次迭代都是退化的。点停留在$(0, 0, 1, 0, 0, 0, 0)$，成本保持为$0$。在基$x_6, x_5, x_3$上，有两个缩减成本为负。Dantzig规则引入$x_7$，其值为$-3$，然后继续循环。Bland规则引入$x_1$，它的下标更小，并让$x_5$离开。此后，Bland规则总共经过六次迭代达到最优值$-\frac54$。
:::

::: solution exr:lpsx-unique-dual
设$x$为$B$的基本可行解，对任意$i$都有$x_{B(i)} > 0$，并设$y'$为任意最优对偶解。由互补松弛性（@prop:lpsx-complementary-slackness），$x_j > 0$迫使$(c - A^{\mathsf T} y')_j = 0$成立。因此$A_B^{\mathsf T} y' = c_B$，且$y' = A_B^{-\mathsf T} c_B = y$，因为$A_B$可逆。例如，最小化$x_1$，约束为$x_1 + x_2 = 0$、$x \ge 0$。唯一可行点是$0$，基$x_2$是最优的且是退化的。对偶问题是“最大化$0 \cdot y$，约束为$y \le 1$、$y \le 0$”，每个$y \le 0$都是最优的，例如$y = 0$和$y = -1$。
:::

::: solution exr:lpsx-dominance
设$v$为$P$的值，$v'$为去掉列$k$后$P$的值。较小游戏的策略是较大游戏中$x_k = 0$的策略，因此$v \le v'$。反之，设$x$为$P$的最优策略。把分量$x_k$移到列$j$：新的$x'$对所有$i$都有$(Px')_i = (Px)_i - x_k (P_{ik} - P_{ij}) \le (Px)_i$。因此$\max_i (Px')_i \le v$，且$x'$是较小游戏的一个策略，由此得到$v' \le v$。

在例子中，第$(3, 2)$列支配第$(1, 0)$列，因此去掉第二列。游戏$\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$的最优策略为$y = (\frac23, \frac13)$和$x = (\frac23, \frac13)$，其值为$\frac23$。对于完整游戏，$x = (\frac23, 0, \frac13)$给出$Px = (\frac23, \frac23)$，而$P^{\mathsf T} y = (\frac23, \frac83, \frac23)$具有最小$\frac23$。因此，值为$\frac23$。
:::

::: solution exr:lpsx-support
1. 设$S$为$x$的支集。若线性相关$\sum_{j \in S} z_j A_j = 0$中某个$z_j \ne 0$不为0，则当对$j \notin S$有$z_j = 0$时，得到$Az = 0$。
2. 如有需要，把$z$换成$-z$，使$\langle c, z \rangle < 0$成立。对$t \ge 0$，点$x + tz$满足方程；当$t$很小时，它仍满足$\ge 0$，因为只要$z_j \ne 0$，就有$x_j > 0$。其成本$\langle c, x \rangle + t \langle c, z \rangle$减小。如果$z \ge 0$，则对所有$t \ge 0$有$x + tz \in P$，且$p^* = -\infty$。否则设$t^* = \min \{ x_j / (-z_j) : z_j < 0 \}$。点$x + t^* z$属于$P$，成本更低，并且在取到最小值的位置处有一个新的非零分量$0$。
3. 如有需要，把$z$换成$-z$，使$z$出现负分量。同样的$t^*$给出$P$中一个成本相同、支集更小的点。
4. 若$p^*$有限，则第2部分的情形$z \ge 0$不会发生。只要支集中的列线性相关，就重复第2部分和第3部分。支集在每一步都会缩小，因此过程停在一个点$x'$，其支集列线性无关，且$\langle c, x' \rangle \le \langle c, x \rangle$。由@prop:lpsx-bfs-extreme，$x'$是基本可行解。基本可行解只有有限个。取其中成本最小的一个，记为$v$。则对每个$x \in P$都有$\langle c, v \rangle \le \langle c, x \rangle$，所以$p^*$在$v$处取到。
:::

::: solution exr:lpsx-farkas-from-duality
问题“最小化$\langle 0, x \rangle$，约束为$Ax = b$、$x \ge 0$”的对偶问题是“最大化$\langle b, y \rangle$，约束为$A^{\mathsf T} y \le 0$”。对偶问题可行，因为有$y = 0$，所以@prop:lpsx-four-cases中的情形2和情形4不会发生。在情形1中，原问题是可行的，因此$Ax = b$、$x \ge 0$有解。另外$d^* = 0$，所以没有$y$同时满足$A^{\mathsf T} y \le 0$和$\langle b, y \rangle > 0$。在情形3中，原问题不可行，对偶问题无界，所以存在某个$y$同时满足$A^{\mathsf T} y \le 0$和$\langle b, y \rangle > 0$。于是$-y$满足$A^{\mathsf T}(-y) \ge 0$和$\langle b, -y \rangle < 0$。恰有一种情形成立，这就是@thm:cvxs-farkas。

@prop:lpsx-four-cases的证明用到@thm:lpsx-duality和弱对偶性。@thm:lpsx-duality的第二个证明采用两阶段法配合Bland规则，它是有限次迭代，每次迭代都是有限步有理数运算。因此证明中不涉及分离超平面、闭集或极限。
:::

::: solution exr:lpsx-bland-reverse
把变量按相反顺序编号：$x_j$的新编号是$n + 1 - j$。问题以及单纯形法的表序列都不依赖变量的名称。在两种顺序下，原来编号最大的变量，都是新顺序中编号最小的变量。因此，本题的规则就是列按相反顺序排列时Bland规则的要求，由@thm:lpsx-bland可知它不会循环。这个论证对变量的任何固定顺序都适用，只要两种选择都用这一顺序。
:::

::: solution exr:lpsx-kantorovich
1. 问题是
$$ \text{maximize } z \quad \text{subject to} \quad z - \sum_i a_i t_i \le 0 , \quad z + \sum_i b_i t_i \le \sum_i b_i , \quad t_i \le 1 , \quad t \ge 0 , $$
其中$z$是自由变量。给三类约束分别配上乘子$\lambda$、$\mu$和$\nu_i$，它们都满足$\ge 0$。对偶问题最小化$\mu \sum_i b_i + \sum_i \nu_i$，约束为$\lambda + \mu = 1$（来自自由变量$z$）和$-a_i \lambda + b_i \mu + \nu_i \ge 0$（来自$t_i \ge 0$）。固定$\lambda, \mu$时，最优的$\nu_i$是$\max(0, a_i \lambda - b_i \mu)$，目标函数变为$\sum_i \max(a_i \lambda, b_i \mu)$。
2. 由互补松弛性，$t_i > 0$迫使$a_i \lambda - b_i \mu = \nu_i \ge 0$，$t_i < 1$迫使$\nu_i = 0$，因此$a_i \lambda \le b_i \mu$。于是$a_i \lambda > b_i \mu$给出$t_i = 1$，$a_i \lambda < b_i \mu$给出$t_i = 0$。若机器满足$0 < t_i < 1$，则$a_i \lambda = b_i \mu$，所以它的比值$a_i / b_i$等于$\mu / \lambda$。比值互不相同时，至多一台机器的工作时间被平均分配。在例子中，比值分别为$2$、$1$和$\frac12$。机器$1$生产第一种零件，机器$3$生产第二种零件，$t = (1, s, 0)$给出$4 + 3s$单位的第一种零件和$5 - 3s$单位的第二种零件。两者在$s = \frac16$时相等，且$z = \frac92$。
3. 机器$2$的工作时间被平均分配，因此$3\lambda = 3\mu$，且$\lambda = \mu = \frac12$。对偶值等于$\max(2, 1) + \max(\frac32, \frac32) + \max(\frac12, 1) = \frac92 = z$。按价格解释，每个零件一单位价值为$\frac12$个完整产品。每台机器的价值等于它一天内能产出的最大价值，而这种方案让每台机器只生产其价值最大的那种零件。
:::

::: solution exr:lpsx-hitchcock
1. $x_{ij}$列在供应行$i$和需求行$j$处的元素都是$1$。因此供应行之和等于需求行之和，秩至多为$p + q - 1$。删去需求行$q$。对$j < q$，$x_{1j}$的诸列和所有$i$的$x_{iq}$列都是$p + q - 1$中的列。在需求行$1, \dots, q - 1$上，第一组构成单位阵，第二组为$0$。在供应行上，第二组构成单位阵。因此这些列组成一个分块三角矩阵，各对角块都是单位块，秩为$p + q - 1$。
2. 假设路线$T$含有一个圈$i_1 j_1 i_2 j_2 \dots i_k j_k i_1$。给这个圈的边交替标上符号$+1$和$-1$。圈上每个节点所接的两条边符号相反，所以各列带符号之和为$0$，$T$不是基。现在设$T$是一棵生成树，且$\sum_{e \in T} \alpha_e A_e = 0$。至少含一条边的树有两个叶节点，所以除需求节点$q$外还有别的叶节点。该叶节点的行在$T$中只与它自己的边相交，所以对该边有$\alpha_e = 0$。去掉这条边并重复。于是所有$\alpha_e = 0$，$T$是基。$p + q$个节点上不含圈的一组$p + q - 1$条边恰好是一棵生成树，所以基正好就是生成树。
3. 用同样的剥离法解出基本变量。在不是$q$的叶节点处，它的边是所在行中唯一的基本变量，所以该基本变量的值等于这个叶节点的供应量或需求量，是整数。把它从这条边另一端的方程中减去，再删掉这个叶节点。每一步做的都是整数减法，因此每个基本变量都是整数。
:::

::: solution exr:lpsx-random-pivots
@fig:lpsx-pivots中的程序对每个$m$计算十个问题，Go 测试`TestRandomPivots`用$m = 20$和 Bland 规则运行$20$个问题。另用一个随机种子，对$20$个$m = 20$的问题，Dantzig 规则用了$2$到$9$次迭代，平均$4.75$；Bland 规则用了$4$到$22$次，平均$10.85$。在$m = 40$时，平均值分别为$8.2$和$25.4$。基的个数在$m = 20$时为$\binom{40}{20} \approx 1.4 \cdot 10^{11}$，在$m = 40$时为$\binom{80}{40} \approx 1.1 \cdot 10^{23}$。基的个数随$m$增长得很慢，而 Dantzig 规则用的迭代次数比 Bland 规则少。
:::

::: solution exr:lpsx-klee-minty-compute
Go 包中的函数`KleeMinty`构建该问题，函数`TestKleeMinty`检查计数。Dantzig 规则在$n = 3, \dots, 10$上取$7, 15, 31, \dots, 1023$次主元变换，即$2^n - 1$次。对于$n = 3$，路径上的值依次为$0$、$100$、$900$、$1000$、$9000$、$9100$、$9900$和$10000$：该路径访问了立方体的全部$8$个顶点。Bland 规则取$5, 9, 15, 25, 41, 67, 109$次和$177$次主元变换，如@fig:lpsx-klee-minty所示。
:::

::: solution exr:lpsx-lean-weak
证明如下：利用@eq:lpsx-gap，将$A$移到内积的另一边，然后逐项比较两边的和。

```lean
import Mathlib

theorem lp_weak_duality {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (b : Fin m → ℝ)
    (c x : Fin n → ℝ) (y : Fin m → ℝ) (hx : 0 ≤ x) (hAx : A.mulVec x = b)
    (hy : ∀ j, (A.transpose.mulVec y) j ≤ c j) :
    b ⬝ᵥ y ≤ c ⬝ᵥ x := by
  calc b ⬝ᵥ y = y ⬝ᵥ A.mulVec x := by rw [hAx, dotProduct_comm]
    _ = A.transpose.mulVec y ⬝ᵥ x := by rw [Matrix.dotProduct_mulVec, Matrix.mulVec_transpose]
    _ ≤ c ⬝ᵥ x := Finset.sum_le_sum fun j _ => mul_le_mul_of_nonneg_right (hy j) (hx j)
```
:::
