---
title: 练习
---

::: exercise exr:lpsx-standard-form {level=1}
把“最大化$2x_1 - x_2 + x_3$，约束为$x_1 + x_2 \ge 1$，$x_1 - x_3 \le 4$，$x_2 + x_3 = 3$，$x_1 \ge 0$，$x_3 \ge 0$，$x_2$自由”写成标准形式@eq:lpsx-standard。给出$A$、$b$和$c$，并说明哪些是松弛变量、剩余变量或拆分变量。
:::

::: exercise exr:lpsx-basic-solutions {level=1}
对于饮食问题@eq:lpsx-diet-standard，计算六个不可行的基解。每个解都是五条线$x_1 = 0$、$x_2 = 0$和$s_i = 0$中的两条在@fig:lpsx-opening中相交的点。指出这两条线，并说明该点未满足哪一项需求。
:::

::: exercise exr:lpsx-dual-max {level=1}
写出“最大化$x_1 + x_2$，约束为$x_1 + 2x_2 \le 4$，$3x_1 + x_2 \le 6$，$x \ge 0$”的对偶问题，用@sec:lpsx-duality中的表。作图求解原问题，用互补松弛性求对偶解，并验证两者的值相等。
:::

::: exercise exr:lpsx-transport-small {level=2}
两个工厂的供应量分别为$10$和$15$，供给两个需求量为$12$和$13$的市场，单位成本为$c_{11} = 2$、$c_{12} = 4$、$c_{21} = 3$和$c_{22} = 1$。证明可行方案构成一个只含一个参数的线段，并求出最便宜的方案。再求价格$w$和$v$，用@prop:lpsx-transport-dual证明其最优性。
:::

::: exercise exr:lpsx-phase-one-example {level=2}
用两阶段法配合Dantzig规则求解“最小化$x_1 + 2x_2 + x_3$，约束为$x_1 + x_2 + x_3 = 4$，$x_1 - x_2 + 2x_3 = 1$，$x \ge 0$”。给出第一阶段的点和相应的值，以及第二阶段的最优解。
:::

::: exercise exr:lpsx-rps {level=2}
在石头剪刀布的一个变体中，石头胜过剪刀时赢$2$，不再是$1$。写出矩阵$P$，并证明博弈值仍为$0$。求行玩家的最优策略，并用@eq:lpsx-minimax验证。
:::

::: exercise exr:lpsx-complementary-check {level=2}
对于“最小化$5x_1 + 4x_2 + 6x_3$，约束为$x_1 + x_2 + 2x_3 \ge 4$，$2x_1 + x_2 + x_3 \ge 5$，$x \ge 0$”，有人声称$x = (2, 0, 1)$是最优解。用互补松弛性求出唯一可能的对偶解$y$，检验它是对偶可行的，并得出结论。
:::

::: exercise exr:lpsx-beale-pivots {level=2}
对Beale的例子@eq:lpsx-beale用Dantzig规则做前三次主元运算。给出每次主元后的既约成本行，并检验该点仍停留在$(0, 0, 1, 0, 0, 0, 0)$处。在第四个基上，Dantzig规则和Bland规则分别引入哪些变量？
:::

::: exercise exr:lpsx-unique-dual {level=2}
设$B$是@eq:lpsx-standard的一个最优基，其基本可行解不退化。证明$y = A_B^{-\mathsf T} c_B$是对偶问题的唯一最优解。举一个具有退化最优基且存在两个对偶解的例子。
:::

::: exercise exr:lpsx-dominance {level=2}
在矩阵游戏中，若对所有$i$都有$P_{ik} \ge P_{ij}$，则称列$k$支配列$j$。证明列玩家可以删除列$k$而不改变游戏的值。用这一点求解行$(1, 3, 0)$和$(0, 2, 2)$的游戏。
:::

::: exercise exr:lpsx-support {level=3}
本题不用闵可夫斯基–魏尔定理，证明@thm:lpsx-fundamental的第 2 部分。设$x \in P$，并假设满足$x_j > 0$的列$A_j$线性相关。

1. 证明：只要$x_j = 0$成立，就存在满足$Az = 0$、$z_j = 0$的$z \ne 0$。
2. 假设$\langle c, z \rangle \ne 0$。证明当$t$很小时（同号），$x + tz$的代价低于$x$。由此推出：$p^* = -\infty$，或者$P$中存在一个正分量更少的点，其代价更低。
3. 假设$\langle c, z \rangle = 0$。找出$P$中一个代价相同、正分量更少的点。
4. 由此推出：若$p^*$有限，则对每个$x \in P$，都存在满足$\langle c, x' \rangle \le \langle c, x \rangle$的基本可行解$x'$。并推出@thm:lpsx-fundamental的第 2 部分。
:::

::: exercise exr:lpsx-farkas-from-duality {level=3}
对“最小化$\langle 0, x \rangle$，约束为$Ax = b$、$x \ge 0$”应用@prop:lpsx-four-cases，推出 Farkas 引理（@thm:cvxs-farkas）。说明这为什么给出了一个只用到单纯形法、不含分离步骤、也不涉及极限的 Farkas 引理证明。
:::

::: exercise exr:lpsx-bland-reverse {level=3}
把 Bland 规则改为在两处都选最大指标：入基变量是所有满足$\bar c_s < 0$的变量中指标最大的一个；比值检验打平时，出基变量是基本变量中指标最大的一个。证明使用该规则的单纯形法不会循环。
:::

::: exercise exr:lpsx-kantorovich {level=4 source=kantorovich1939}
L. 康托罗维奇的第一个例子问：如何在产品的两部分之间分配机器的工作。机器$i$一天可生产$a_i$个第一部分或$b_i$个第二部分。它把一天中$t_i$的比例用于第一部分。产品需要每部分各一个，工厂要使完整产品的数量$z$最大。

1. 把问题写成以$z$、$t$为变量的线性规划，并写出它的对偶。证明对偶是在约束$\lambda + \mu = 1$下关于$\lambda, \mu \ge 0$最小化$\sum_i \max(a_i \lambda, b_i \mu)$。
2. 对三台机器取$a = (4, 3, 1)$和$b = (2, 3, 2)$，求解该问题。证明比值$a_i / b_i$大的机器生产第一部分。当各比值互不相同时，证明至多有一台机器分用一天的时间。
3. 康托罗维奇把$\lambda$和$\mu$称为求解乘子。求出本例中的它们，并把它们解释为两部分的单价。
:::

::: exercise exr:lpsx-hitchcock {level=4 source=hitchcock1941}
F. 希区柯克于 1941 年提出了运输问题，并给出了求解方法。考虑@eq:lpsx-transport，它有$p$个工厂和$q$个市场，其图是完全二部图，每条路线对应边$ij$。

1. 证明方程组所对应矩阵的秩为$p + q - 1$。
2. 删去一个方程。证明一组$p + q - 1$条路线构成基，当且仅当这些边构成图的生成树。
3. 由此推出：当供应量和需求量都是整数时，每个基本解都是整数向量。
:::

::: exercise exr:lpsx-random-pivots {level=2 compute=true}
用精确有理数运算的单纯形法求解随机问题“最大化$\langle c, x \rangle$，约束为$Ax \le b$、$x \ge 0$”，问题有$m$行和$m$列，分别用 Bland 规则和 Dantzig 规则。取$A$的元素从$1$到$9$，$b$的元素从$10$到$99$，$c$的元素从$1$到$9$。当$m = 20$时，统计$20$个问题中的转轴次数，并对$m = 5, 10, \dots, 40$画出平均转轴次数随$m$变化的图。与@fig:lpsx-pivots和$\binom{2m}{m}$比较。
:::

::: exercise exr:lpsx-klee-minty-compute {level=2 compute=true}
对$n = 3, \dots, 10$构造问题@eq:lpsx-klee-minty，从$x = 0$出发，分别用 Dantzig 规则和 Bland 规则求解。验证 Dantzig 规则用了$2^n - 1$次转轴，打印$n = 3$时路径上的取值，并把 Bland 规则的次数与@fig:lpsx-klee-minty比较。
:::

::: exercise exr:lpsx-lean-weak {level=2 lean=true}
在 Lean 中证明线性规划的弱对偶性。这里`A.mulVec x`是$Ax$，`u ⬝ᵥ v`是$\langle u, v \rangle$。引理`dotProduct_comm`、`Matrix.dotProduct_mulVec`、`Matrix.mulVec_transpose`和`Finset.sum_le_sum`会有帮助。证明该命题。

```lean
import Mathlib

theorem lp_weak_duality {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (b : Fin m → ℝ)
    (c x : Fin n → ℝ) (y : Fin m → ℝ) (hx : 0 ≤ x) (hAx : A.mulVec x = b)
    (hy : ∀ j, (A.transpose.mulVec y) j ≤ c j) :
    b ⬝ᵥ y ≤ c ⬝ᵥ x := by
  sorry
```
:::

::: lean exr:lpsx-lean-weak
:::
