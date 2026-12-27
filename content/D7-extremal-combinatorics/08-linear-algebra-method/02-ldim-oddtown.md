---
title: 集合的向量
---

## 奇镇

对于集合$S \subseteq [n]$和域$F$，*关联向量*$v_S \in F^n$在位置$i \in S$处取值为1，其他位置取值为0。记$x \cdot y = x_1 y_1 + \dots + x_n y_n$为$F^n$上的数量积。则

$$ v_S \cdot v_T = \lvert S \cap T \rvert \quad \text{and} \quad v_S \cdot v_S = \lvert S \rvert, $$ {#eq:ldim-product}

右边的整数按$F$读取。对于$F = \mathbb{F}_2$，它们是模2读取的。

一个镇子，其中每个俱乐部的成员数为奇数，且任意两个不同的俱乐部有偶数个共同成员，称为**Oddtown**。

::: theorem thm:ldim-oddtown (奇镇)
设$S_1, \dots, S_m$是$[n]$的子集。假设每个$\lvert S_i \rvert$都是奇数，且对所有$i \ne j$都有$\lvert S_i \cap S_j \rvert$是偶数。则$m \le n$。
:::

::: proof
设$v_i \in \mathbb{F}_2^n$为$S_i$的关联向量。由@eq:ldim-product可知$v_i \cdot v_i = 1$，且对$i \ne j$有$v_i \cdot v_j = 0$。假设$c_1 v_1 + \dots + c_m v_m = 0$满足$c_i \in \mathbb{F}_2$。将两边与$v_j$作数量积。除一项外其余项皆消失，得到$c_j = 0$。此式对每个$j$成立，因此$v_1, \dots, v_m$线性无关。由@thm:exchange知，维数为$n$的空间至多包含$n$个线性无关的向量，故$m \le n$。
:::

定理中不必说这些集合两两不同：如果对$i \ne j$有$S_i = S_j$，则$\lvert S_i \cap S_j \rvert = \lvert S_i \rvert$是奇数。对每个$n$，集合$\{1\}, \dots, \{n\}$都能达到这个上界。当$n$为偶数时，含$n - 1$个元素的$n$个集合也能达到，如@fig:ldim-opening所示。在 A1 中，这是一道习题（@exr:oddtown），取自 Babai 和 Frankl 的讲义 [@babai1992]。本章的整个方法都以它为例：这条规则使所有乘积组成的矩阵成为对角线上没有零的对角矩阵。

## 事件镇

如果所有大小也都是偶数，这些向量可能线性相关，上界$n$就不成立。数量积仍然有用，只是用法不同。

::: theorem thm:ldim-eventown (事件镇)
设$\mathcal{F}$是$[n]$的一些不同子集组成的族，使得对每个$S \in \mathcal{F}$，$\lvert S \rvert$都是偶数，且对所有$S, T \in \mathcal{F}$，$\lvert S \cap T \rvert$都是偶数。则$\lvert \mathcal{F} \rvert \le 2^{\lfloor n/2 \rfloor}$，并且对每个$n \ge 1$，这个上界都能达到。
:::

::: proof
设$U$是$\mathbb{F}_2^n$的子空间，由满足$S \in \mathcal{F}$的向量$v_S$张成，并设$d$是它的维数。这些向量中任意两个的数量积都是0。数量积对每个因子都是线性的，所以对所有$x, y \in U$都有$x \cdot y = 0$。

设$U^{\perp}$是所有满足$x \cdot y = 0$对一切$x \in U$成立的$y \in \mathbb{F}_2^n$组成的集合。它是以$U$的一组基$b_1, \dots, b_d$列出的$d$个方程$b_i \cdot y = 0$的解。以$b_i$为行的矩阵秩为$d$，所以由@thm:rank-nullity-maps可知，空间$U^{\perp}$的维数是$n - d$。又$U \subseteq U^{\perp}$，所以$d \le n - d$，从而$d \le \lfloor n/2 \rfloor$。空间$U$有$2^d$个元素，而不同的集合对应不同的向量。所以$\lvert \mathcal{F} \rvert \le 2^{\lfloor n/2 \rfloor}$。

最后一个结论：取配对$\{1, 2\}, \{3, 4\}, \dots$，它们是$[n]$中$\lfloor n/2 \rfloor$个互不相交的二元组。由这些配对取并集（包括空并集），得到$2^{\lfloor n/2 \rfloor}$个集合，它们的大小和两两交集都是偶数。
:::

在$\mathbb{R}$上，子空间与它的正交补只共有一个零向量。在$\mathbb{F}_2$上，子空间可以包含在$U^{\perp}$中，正如本证明所示。这样的子空间就是编码理论中的自正交码。

::: pitfall pit:ldim-empty (空集俱乐部)
空集的大小是偶数，因此它计入@thm:ldim-eventown。如果俱乐部必须有成员，则上限为$2^{\lfloor n/2 \rfloor} - 1$。在$n = 1$中，该族仅包含空集，定理给出正确的值$2^0 = 1$。在@thm:ldim-oddtown中，空集不会出现，因为0不是奇数。
:::

## 公共成员数相同

下一个规则固定两个俱乐部的公共成员数，对俱乐部的大小不加限制。奇偶性这时帮不上忙。我们在$\mathbb{R}$上讨论，并用到平方和从不为负。

::: theorem thm:ldim-fisher (非均匀费舍尔不等式)
设$n \ge 1$，$\lambda \ge 1$，且$S_1, \dots, S_m$是$[n]$的不同子集，对所有$i \ne j$都有$\lvert S_i \cap S_j \rvert = \lambda$。则$m \le n$。
:::

这是**非均匀费舍尔不等式**。费舍尔对区组设计（所有集合大小相同的情形）证明了这个不等式 [@fisher1940]。马朱姆达尔把它推广到了集合大小任意的情形 [@majumdar1953]。

::: proof
当$m = 1$时无需证明，所以设$m \ge 2$。每个$S_i$都包含它与其他集合的交集，所以$\lvert S_i \rvert \ge \lambda$。

先假设有一个集合恰好含$\lambda$个元素，不妨设为$\lvert S_1 \rvert = \lambda$。那么对每个$i$都有$S_1 \subseteq S_i$。对$i \ge 2$，令$R_i = S_i \setminus S_1$。这个集合不是空的，因为$S_i \ne S_1$。当$2 \le i < j$时，集合$S_i$和$S_j$的公共部分恰好是$S_1$的$\lambda$个元素，所以$R_i$和$R_j$互不相交。因此$m - 1$个集合$R_i$需要$S_1$之外的$m - 1$个不同元素，于是$m - 1 \le n - \lambda \le n - 1$。

现在假设 $\lvert S_i \rvert > \lambda$ 对所有 $i$ 都成立。设 $v_i \in \mathbb{R}^n$ 为 $S_i$ 的关联向量，并设 $d_i = \lvert S_i \rvert - \lambda > 0$。假设对实数 $c_i$ 有 $c_1 v_1 + \dots + c_m v_m = 0$。由 @eq:ldim-product，

$$ 0 = \Bigl( \sum_i c_i v_i \Bigr) \cdot \Bigl( \sum_i c_i v_i \Bigr) = \lambda \sum_{i \ne j} c_i c_j + \sum_i \lvert S_i \rvert c_i^2 = \lambda \Bigl( \sum_i c_i \Bigr)^2 + \sum_i d_i c_i^2 . $$ {#eq:ldim-fisher}

右边两项都大于等于 0。所以它们都是 0。又因为所有 $d_i$ 都是正数，所以所有 $c_i$ 都是 0。这些向量线性无关，因此 $m \le n$。
:::

证明表明，矩阵 $\lambda J + D$ 是正定的。这里 $J$ 是所有元素都为 1 的矩阵，$D$ 是以数 $d_i$ 为对角元的对角矩阵。@fig:ldim-fisher 展示了 $m = n = 5$、且 $\lambda = 1$ 的一族集合。

::: figure fig:ldim-fisher {fig=d7-ldim-fisher width=1}
左：$[5]$ 中有五个集合，一个大集合 $\{1, 2, 3, 4\}$，以及四个二元集合 $\{i, 5\}$。其中任意两个集合恰好有一个公共元素。中：表格 $A$，每个集合占一行。右：乘积 $A A^{\mathsf T}$。对角线上的元素是 $4, 2, 2, 2, 2$，其余元素都是 1。因此有 $A A^{\mathsf T} = J + D$，其中 $D = \operatorname{diag}(3, 1, 1, 1, 1)$，它的行列式是 16。
:::

::: example ex:ldim-near-pencil (为什么 $\lambda = 0$ 的情形不同)
对每个 $n \ge 3$，@fig:ldim-fisher 中的这族集合都存在：取 $[n - 1]$，以及对所有 $i < n$ 取二元集合 $\{i, n\}$。这是 $n$ 个集合，且 $\lambda = 1$，所以这个界可以达到。当 $\lambda = 0$ 时，这些集合互不相交。这时可以把空集加入 $\{1\}, \dots, \{n\}$，共得到 $n + 1$ 个集合。证明在第一种情形失效：含 $\lambda = 0$ 个元素的集合时，集合就是空集，而互不相交的集合 $R_i$ 可以覆盖全部 $n$ 个元素。
:::

图中的行列式来自 @eq:ldim-fisher 的另一种形式。当 $d_i$ 为正数时，有 $\det(\lambda J + D) = d_1 \cdots d_m \bigl( 1 + \lambda \sum_i 1/d_i \bigr)$。对图中的情形，这等于 $3 \cdot \bigl( 1 + \frac13 + 4 \bigr) = 16$。

这个定理有一个几何形式，你将在 @exr:ldim-lines 中证明它。取平面上 $n$ 个点，它们不全共线，并考虑所有至少经过其中两个点的直线。那么至少有 $n$ 条直线。证明把角色调换过来：集合是点，元素是直线。

::: check chk:ldim-oddtown
1. @thm:ldim-oddtown 的证明中，哪里用到了集合大小是奇数这一条件？
2. 9 个人可以组成多少个不同的俱乐部，使得每个俱乐部的大小是偶数，且俱乐部的大小之间的交集也是偶数？ Here "even intersections" means...
3. $[7]$ 中的七个集合，大小分别为 $4, 4, 4, 4, 4, 4, 4$，且任意两个集合都有 2 个公共元素。$A A^{\mathsf T}$ 的行列式是多少？
:::
