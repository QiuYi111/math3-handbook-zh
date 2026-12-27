---
title: 其他范数
---

在一个街道呈网格的城市里，出租车从角落$(0, 0)$到角落$(3, 4)$行驶了$3 + 4 = 7$个街区，无论其沿街道的具体路线如何。国际象棋棋盘上的国王要走$\max(3, 4) = 4$步才能横移3格、竖移4格，因为一次对角移动会同时改变两个坐标。这两个数字都表示$(3, 4)$与原点之间的距离，但它们都不是欧几里得距离5。这三个度量都具备使向量大小具有实用性的性质。

::: definition def:rn-norm (范数)
一个在$\mathbb{R}^n$上的**范数**是函数$\nu \colon \mathbb{R}^n \to \mathbb{R}$，使得对任意$\mathbf{x}$和$\mathbf{y}$属于$\mathbb{R}^n$，以及每个实数$c$：

1. $\nu(\mathbf{x}) \ge 0$，且仅当$\mathbf{x} = \mathbf{0}$时$\nu(\mathbf{x}) = 0$；
2. $\nu(c\mathbf{x}) = |c| \, \nu(\mathbf{x})$;
3. $\nu(\mathbf{x} + \mathbf{y}) \le \nu(\mathbf{x}) + \nu(\mathbf{y})$.
:::

::: lean def:rn-norm
:::

欧几里得范数是一个范数，由@prop:length-rules和三角不等式得出。范数给出了一个距离$\nu(\mathbf{x} - \mathbf{y})$，具有@prop:rn-distance-rules的三个性质，证明过程相同。我们继续使用符号$\lVert \mathbf{x} \rVert$表示欧几里得范数，其他范数则用下标或字母如$\nu$表示。

::: definition def:max-norm (最大范数和1-范数)
向量 $\mathbf{x}$ 在 $\mathbb{R}^n$ 中的 **最大范数** 和 **1-范数** 是
$$ \lVert \mathbf{x} \rVert_\infty = \max\big( |x_1|, |x_2|, \dots, |x_n| \big) , \qquad \lVert \mathbf{x} \rVert_1 = |x_1| + |x_2| + \dots + |x_n| . $$
:::

::: lean def:max-norm
:::

对于$\mathbf{x} = (3, -4)$我们得到$\lVert \mathbf{x} \rVert_\infty = 4$、$\lVert \mathbf{x} \rVert = 5$和$\lVert \mathbf{x} \rVert_1 = 7$。1-范数是出租车距离，最大范数是国王距离。这些名称来源于一组范数$\lVert \mathbf{x} \rVert_p = (|x_1|^p + \dots + |x_n|^p)^{1/p}$用于$p \ge 1$，其中包含欧几里得范数作为$p = 2$，且当$p \to \infty$趋近时趋于最大范数。

::: proposition prop:rn-max-one-norms (最大范数和1-范数都是范数)
函数$\lVert \cdot \rVert_\infty$和$\lVert \cdot \rVert_1$是$\mathbb{R}^n$上的范数。
:::

::: proof
两者都是数$|x_i| \ge 0$的和或最大值，且仅当每个$x_i$为0时，两者才为0。由于$|c x_i| = |c| \, |x_i|$，两者均满足规则2。对于规则3，N1的三角不等式给出每个$i$的$|x_i + y_i| \le |x_i| + |y_i|$。对$i$求和得$\lVert \mathbf{x} + \mathbf{y} \rVert_1 \le \lVert \mathbf{x} \rVert_1 + \lVert \mathbf{y} \rVert_1$。对于最大范数，每个$i$有$|x_i| + |y_i| \le \lVert \mathbf{x} \rVert_\infty + \lVert \mathbf{y} \rVert_\infty$，因此最大的$|x_i + y_i|$至多为$\lVert \mathbf{x} \rVert_\infty + \lVert \mathbf{y} \rVert_\infty$。
:::

::: lean prop:rn-max-one-norms
:::

一个范数 $\nu$ 的单位球是集合 $\{\mathbf{x} : \nu(\mathbf{x}) \le 1\}$。@fig:rn-unit-balls 展示了平面上三种单位球：1-范数的单位球是旋转了的正方形，欧几里得范数的单位球是圆盘，最大范数的单位球是正方形。在 $\mathbb{R}^3$ 中，它们分别是八面体、实心球和立方体。每个单位球关于原点对称，且若它包含两个点，则也包含这两个点之间的线段；@exr:rn-minkowski 表明，这些性质刻画了范数的单位球。

## 比较范数

这三种范数取值不同，但彼此总不会差得太远。

::: proposition prop:rn-norm-inequalities (范数之间的不等式)
对于$\mathbb{R}^n$中的每一个$\mathbf{x}$，
$$ \lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \lVert \mathbf{x} \rVert_1 \le \sqrt n \, \lVert \mathbf{x} \rVert \le n \lVert \mathbf{x} \rVert_\infty . $$ {#eq:rn-norm-inequalities}
:::

::: proof
设$|x_j|$为$|x_i|$中的最大数。则$\lVert \mathbf{x} \rVert_\infty^2 = x_j^2 \le x_1^2 + \dots + x_n^2 = \lVert \mathbf{x} \rVert^2$，这是第一个不等式。展开平方和得$\lVert \mathbf{x} \rVert_1^2 = \sum_i x_i^2 + \sum_{i \ne k} |x_i| |x_k| \ge \lVert \mathbf{x} \rVert^2$，这是第二个不等式。第三个是@eq:rn-cauchy-schwarz，其中将$|x_i|$代入$x_i$，并将$y_i = 1$代入每一个$i$。第四个成立是因为每个$x_i^2 \le x_j^2$，所以$\lVert \mathbf{x} \rVert^2 \le n x_j^2$。
:::

::: lean prop:rn-norm-inequalities
:::

@eq:rn-norm-inequalities中的常数无法再减小。对于$\mathbf{x} = \mathbf{e}_1$，前两个不等式是等式；对于$\mathbf{x} = (1, 1, \dots, 1)$，后两个不等式为：$\lVert \mathbf{x} \rVert_1 = n$、$\lVert \mathbf{x} \rVert = \sqrt n$和$\lVert \mathbf{x} \rVert_\infty = 1$。这些常数随$n$增大而增长，因此在高维情况下，各种范数可能相差很大。但对于每个固定的$n$，每种范数至多是另一种范数的固定倍数。

::: definition def:equivalent-norms (等价范数)
在$\mathbb{R}^n$上的两个范数$\nu$和$\mu$是**等价范数**，如果存在常数$c > 0$和$C > 0$，使得
$$ c \, \mu(\mathbf{x}) \le \nu(\mathbf{x}) \le C \, \mu(\mathbf{x}) \quad \text{for all } \mathbf{x} \text{ in } \mathbb{R}^n . $$
:::

::: lean def:equivalent-norms
:::

就球而言，不等式$\nu(\mathbf{x}) \le C \mu(\mathbf{x})$说明球$\mu(\mathbf{x}) \le r/C$包含在球$\nu(\mathbf{x}) \le r$之内。因此，等价范数具有嵌套的球，如@fig:rn-norm-equivalence所示：每个范数的球都包含另一个范数的以相同中心的球，并且被另一个球所包含。由@prop:rn-norm-inequalities可知，最大范数、欧几里得范数和1-范数彼此等价。

::: figure fig:rn-norm-equivalence {fig=n2-norm-equivalence width=0.55}
欧几里得单位圆盘位于两个最大范数下的球之间：外部是$\lVert \mathbf{x} \rVert_\infty \le 1$，内部是$\lVert \mathbf{x} \rVert_\infty \le 1/\sqrt 2$。这些是平面中的不等式$\lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \sqrt 2 \, \lVert \mathbf{x} \rVert_\infty$，以球的形式画出。
:::

::: theorem thm:norms-equivalent (所有$\mathbb{R}^n$上的范数都等价)
每个二范数在$\mathbb{R}^n$上都是等价的。
:::

::: proof
这个关系是对称且传递的：由$c\mu \le \nu \le C\mu$可得$\mu \le \nu/c$和$\nu/C \le \mu$，且两条不等式链可以相乘。因此，只需将范数$\nu$与欧几里得范数进行比较。令$\mathbf{x} = \sum x_i \mathbf{e}_i$如@eq:rn-standard-basis所示。根据范数的规则2和3，以及@eq:rn-cauchy-schwarz，
$$ \nu(\mathbf{x}) \le \sum_{i=1}^{n} |x_i| \, \nu(\mathbf{e}_i) \le \lVert \mathbf{x} \rVert \, \Big( \sum_{i=1}^{n} \nu(\mathbf{e}_i)^2 \Big)^{1/2} = C \lVert \mathbf{x} \rVert . $$
这是上界，带有$C > 0$。

对于下界，我们采用反证法。假设不存在$c > 0$使得$c \lVert \mathbf{x} \rVert \le \nu(\mathbf{x})$对所有$\mathbf{x}$成立。那么对每个$k \ge 1$，都存在一个向量$\mathbf{y}_k$满足$\nu(\mathbf{y}_k) < \lVert \mathbf{y}_k \rVert / k$。于是$\mathbf{y}_k \ne \mathbf{0}$，且$\mathbf{x}_k = \mathbf{y}_k / \lVert \mathbf{y}_k \rVert$满足$\lVert \mathbf{x}_k \rVert = 1$和$\nu(\mathbf{x}_k) < 1/k$。

$\mathbf{x}_k$的每个坐标都属于$[-1, 1]$，且由@eq:rn-coordinate-bound决定。根据波尔zano-魏尔斯特拉斯定理（@thm:bolzano-weierstrass），第一个坐标的子列收敛。沿着该子列，第二个坐标的子列也收敛，依此类推。经过$n$步后，我们得到一个子列$(\mathbf{x}_{k_j})$，其所有坐标均收敛；设$\mathbf{a}$为极限点。每个$|x_{k_j, i} - a_i|$趋于0，因此$\lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert \le \sqrt n \, \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert_\infty$趋于0。

由@exr:rn-reverse-triangle的反三角不等式得$\big| \lVert \mathbf{x}_{k_j} \rVert - \lVert \mathbf{a} \rVert \big| \le \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert$，因此得$\lVert \mathbf{a} \rVert = 1$。根据规则3及上界，
$$ \nu(\mathbf{a}) \le \nu(\mathbf{x}_{k_j}) + \nu(\mathbf{a} - \mathbf{x}_{k_j}) < \frac{1}{k_j} + C \lVert \mathbf{a} - \mathbf{x}_{k_j} \rVert . $$
右边趋于 0，所以由规则 1 得到$\nu(\mathbf{a}) = 0$和$\mathbf{a} = \mathbf{0}$。这与$\lVert \mathbf{a} \rVert = 1$矛盾。
:::

::: lean thm:norms-equivalent
:::

子列步骤涉及$\mathbb{R}^n$中的波尔扎诺-魏尔斯特拉斯定理，该定理在第二章中完整证明（见@thm:bolzano-weierstrass-rn）。@exr:rn-norms-compact给出了下界的一个另类证明，利用了第二章中的极值定理。

第二章定义了点列的极限：当$\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$时$\mathbf{x}_k \to \mathbf{a}$。若$\nu$是另一范数，则$c \lVert \mathbf{x}_k - \mathbf{a} \rVert \le \nu(\mathbf{x}_k - \mathbf{a}) \le C \lVert \mathbf{x}_k - \mathbf{a} \rVert$，因此$\nu(\mathbf{x}_k - \mathbf{a}) \to 0$当且仅当$\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$。所有范数给出相同的收敛序列和相同的极限，因而也给出相同的连续函数。在最大范数下，$\mathbf{x}_k \to \mathbf{a}$意味着每个坐标都收敛。我们在每一项证明中都可以选择使证明最简的范数。

::: remark rem:rn-infinite-dimension (函数空间上的范数)
@thm:norms-equivalent需要有限维。在$[0, 1]$上的连续函数中，N1（@def:uniform-norm）的一致范数$\lVert f \rVert_{[0, 1]} = \sup |f|$和积分$\int_0^1 |f|$都是范数。对于$f_k(x) = x^k$，一致范数为1，而积分为$1/(k + 1)$。所以不存在$c > 0$对所有$f$都使$c \sup |f| \le \int_0^1 |f|$成立，这两个范数不等价。序列$(f_k)$在积分范数下趋于0，在一致范数下不趋于0。
:::

::: check chk:rn-other-norms
1. 计算$(2, -1, 0, 2)$的三个范数，并验证@eq:rn-norm-inequalities。
2. $\nu(x, y) = |x|$是$\mathbb{R}^2$上的范数吗？哪一条规则不成立？
3. 找出$\mathbb{R}^2$中所有满足$\lVert \mathbf{x} \rVert_1 = \lVert \mathbf{x} \rVert_\infty$的$\mathbf{x}$。
:::
