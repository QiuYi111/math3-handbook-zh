---
title: 退化与循环
---

@thm:lpsx-simplex-finite假设每个基本变量都为正。实际中的许多问题不满足这个假设，此时一次枢轴运算可以改变基而点不动。本节说明该方法可能回到已经访问过的基，并给出一个能防止这种情况的枢轴规则。

## 退化顶点

::: definition def:lpsx-degenerate (退化基本可行解)
一个基本可行解 $x$ 对于基 $B$ 是一个**退化的基本可行解**，当且仅当 $x_{B(i)} = 0$ 对某个 $i$ 成立，即 $x$ 的正项个数少于 $m$。
:::

::: lean def:lpsx-degenerate
:::

在退化的$x$处，处于活跃状态的约束$x_j \ge 0$多于$n - m$个。这时几个基可以表示同一个点：任意$m$个包含正元素对应列的线性无关列都构成一个基，其基本解为$x$。几何上，经过这个顶点的超平面比它的维数所需的多。@fig:lpsx-degenerate在平面和空间中展示了这一点。

::: figure fig:lpsx-degenerate {fig=c4-lpsx-degenerate width=0.95}
退化顶点。(a) 单位正方形加上额外约束 $x + y \le 2$。有三条直线经过角点 $(1, 1)$，其中任意两条都能确定这个角点。(b) 一个顶点为 $(\frac12, \frac12, 1)$ 的正四棱锥。有四个平面经过这个顶点，其中任意三个都能确定这个顶点。化成标准形式后，每组能确定顶点的活跃约束都构成一个基，所以多个基可能对应同一个顶点。
:::

在退化基底下，比率检验可以给出 $\theta^* = 0$：如果 $x_{B(i)} = 0$ 和 $d_i > 0$，则 $x_s$ 无法增长。此时的主元称为退化主元。它会改变基底，但根据 @prop:lpsx-ratio-test，该点和成本保持不变。退化主元一般并非浪费，因为下一个基底可能允许正向步长。但若出现一系列退化主元，也可能回到之前访问过的基底。此时，确定性的主元规则将无限重复相同的主元操作。这就是**循环**。

## Beale 的例子

E. Beale 找到了一个含$7$个变量、包含$3$个方程的问题，丹齐格的规则在上面会出现循环 [@beale1955]。我们采用 [@bertsimas1997] 中的形式：
$$ \begin{aligned} \text{minimize } \ & -\tfrac34 x_4 + 20 x_5 - \tfrac12 x_6 + 6 x_7 \\ \text{subject to } \ & x_1 + \tfrac14 x_4 - 8 x_5 - x_6 + 9 x_7 = 0 , \\ & x_2 + \tfrac12 x_4 - 12 x_5 - \tfrac12 x_6 + 3 x_7 = 0 , \\ & x_3 + x_6 = 1 , \qquad x \ge 0 . \end{aligned} $$ {#eq:lpsx-beale}
基底 $x_1, x_2, x_3$具有基本可行解 $x = (0, 0, 1, 0, 0, 0, 0)$。它是退化的，因为 $x_1 = x_2 = 0$。

::: proposition prop:lpsx-beale-cycles (Beale 的例子出现循环) {lean="none: the claim is about a run of the simplex method, which has no Lean version in Mathlib"}
从基 $x_1, x_2, x_3$ 出发，对 @eq:lpsx-beale 运行 @alg:lpsx-tableau，进基变量用 Dantzig 规则选择，比率检验出现并列时取索引最小者。然后经过六次主元变换

| 主元 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 进基 | $x_4$ | $x_5$ | $x_6$ | $x_7$ | $x_1$ | $x_2$ |
| 离基 | $x_1$ | $x_2$ | $x_4$ | $x_5$ | $x_6$ | $x_7$ |

都是退化主元，并把基带回到 $x_1, x_2, x_3$。所以该方法出现循环。
:::

::: proof
每一步都是对表格的一次计算。开始时，因为$c_B = 0$，所以约化成本就是成本。其中最负的是$-\frac34$，所以$x_4$进基。它的列在$x_1$和$x_2$所在行中的元素分别是$\frac14$和$\frac12$，两者的比值都是$0$，并列时选择$x_1$。其余五次主元变换也按同样方式求出。在每一次中，离基变量的值都是$0$，所以$\theta^* = 0$，并且点保持在$x$。程序包的测试`TestBeale`用精确算术检查全部六张表。
:::

成本永远不会离开$0$，最优值为$-\frac54$，在点$(\frac34, 0, 0, 1, 0, 1, 0)$处取得。点$x$不是最优解，但该方法仍不会离开它。

## Bland 规则

::: definition def:lpsx-bland (Bland 规则)
**Bland 规则**在所有满足$\bar c_s < 0$的变量中，选择索引$s$最小的变量$x_s$进基。在比率检验中，若有若干行达到最小值，就从中选择基变量索引最小的那一行。
:::

::: lean def:lpsx-bland
:::

这条规则出自 R. Bland [@bland1977]。它就是@alg:lpsx-tableau中第 2 步和第 4 步所选的规则，只是这两处都取索引最小者。在 Beale 的例子中，它前三次主元变换和 Dantzig 规则相同。在第四个基处，它让$x_1$进基，而 Dantzig 规则让$x_7$进基；它在六次主元变换后到达最优点。

::: theorem thm:lpsx-bland (Bland 规则不会循环) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
使用 Bland 规则时，@alg:lpsx-tableau不会两次访问同一个基。所以它至多经过$\binom{n}{m}$次主元变换后停止，并得到一个最优基本可行解，或者证明$p^* = -\infty$。
:::

证明分三步。第一，循环停留在同一个点上，循环中进基或离基的变量在该点都取$0$。第二，取这类变量中索引最大者$q$，比较$q$离基时的基与$q$进基时的基。第一个基的一个方向与第二个基的约化成本之积的和，其符号是已知的。第三，这个符号迫使比率检验中有一个索引更小的变量与$q$并列，而 Bland 规则本该选择它。

::: proof
假设该方法两次访问同一个基。由于规则是确定的，两次访问之间的各个基构成一个循环$B^0, B^1, \dots, B^k = B^0$。成本从不上升，最终又回到起点，所以循环中每次主元变换都有$\theta^* = 0$，并且循环中所有基都有相同的基本解$x$。如果某个变量在循环的某次主元变换中进基，就称它为"多变"变量。每个多变变量在循环的某个基中是非基变量，所以对每个多变变量$j$，都有$x_j = 0$。令$q$为多变变量中最大的索引。

变量$x_q$在循环的某次主元变换中进基，而循环会回到那次变换之前的基，在那里$x_q$是非基变量。所以$x_q$也会在某次主元变换中离基。设$B$为循环中$x_q$离基的那个基，$x_s$为该处进基的变量。那么$s$是多变变量，且$s \ne q$，所以$s < q$。设$B'$为循环中$x_q$进基的那个基，其约化成本为$\bar c'$。由于 Bland 规则在$B'$处选择了$q$，
$$ \bar c'_q < 0 \quad \text{and} \quad \bar c'_j \ge 0 \ \text{for all } j < q . $$ {#eq:lpsx-bland-choice}

设$d = A_B^{-1} A_s$，并定义$z \in \mathbb{R}^n$如下：$z_s = 1$，$z_{B(i)} = -d_i$，对其余的$j$有$z_j = 0$。则$Az = A_s - A_B d = 0$。对任意向量$y$，$\langle c - A^{\mathsf T} y, z \rangle = \langle c, z \rangle$。用$B$的乘子，这给出$\langle c, z \rangle = \bar c_s$，因为$B$的约化成本在$B$处为$0$。用$B'$的乘子，则给出
$$ \sum_{j} \bar c'_j z_j = \bar c_s < 0 . $$ {#eq:lpsx-bland-sum}

看@eq:lpsx-bland-sum中的各项。对于$j = s$，该项是$\bar c'_s \ge 0$，由@eq:lpsx-bland-choice和$s < q$可得。对于$j = q$，设$x_q$位于$B$的第$r$行。由于$q$在$B$处离基，$d_r > 0$，所以$z_q = -d_r < 0$，且该项$\bar c'_q z_q$为正。因此，另有一项为负：存在某个$j \ne s, q$，使$\bar c'_j z_j < 0$。由于$z_j \ne 0$，$j$在$B$处是基变量。由于$\bar c'_j \ne 0$，$j$在$B'$处是非基变量。所以$x_j$在$B$与$B'$之间的某次主元变换中离基。由于循环回到$B$，$x_j$会在之后某次主元变换中再次进基。所以$j$是多变变量，且$j < q$。由@eq:lpsx-bland-choice得$\bar c'_j \ge 0$，所以$\bar c'_j > 0$，且$z_j < 0$。在$x_j$的第$i$行中，这于$B$处意味着$d_i > 0$。由于$j$是多变变量，$x_j = 0$，第$i$行的比值是$0 = \theta^*$。所以$x_j$与$x_q$两行在比率检验中于$B$处并列，Bland 规则会选索引较小的$j$，而不是$q$。这个矛盾说明没有基会被访问两次。

基的总数至多为$\binom{n}{m}$。所以该方法至多经过$\binom{n}{m}$次主元变换就停止，停在第 1 步，或停在@alg:lpsx-tableau的第 3 步。
:::

Bland 规则以速度为代价换取安全性。它不考虑约化成本的大小，在大多数问题上比 Dantzig 规则需要更多次主元变换，@sec:lpsx-applications给出了例证。另外两种避免循环的方法出现得更早。Dantzig、Orden 和 Wolfe 的字典序规则用$A_B^{-1}$的各行（每行除以其$d_i$）逐项比较，来打破比率检验中的并列。这相当于用很小的$\varepsilon > 0$把$b$扰动为加$(\varepsilon, \varepsilon^2, \dots, \varepsilon^m)$的形式 [@dantzig1963]。它也永不循环，并且不限制进基变量的选择。浮点程序本来也不会检测是否精确等于$0$：它们用小的随机量扰动$b$，所以在实践中循环很少出现。但在大型问题上，长期连续进行退化主元变换，即所谓的停滞，很常见。

::: check chk:lpsx-degeneracy
把@fig:lpsx-degenerate(a) 中的正方形写成标准形式，其中的松弛变量$s_1$、$s_2$、$s_3$分别对应$x \le 1$、$y \le 1$和$x + y \le 2$。列出对应角点$(1, 1)$的所有基，并说明每个基都是退化的。
:::
