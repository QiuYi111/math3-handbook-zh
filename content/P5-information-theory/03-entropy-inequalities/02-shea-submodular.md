---
title: 熵作为集合的函数
---

设$X_1, \ldots, X_n$是取值于有限字母表的随机变量。记$[n] = \{1, \ldots, n\}$。对集合$S \subseteq [n]$，令$X_S$为由满足$i \in S$的变量$X_i$按下标从小到大排成的列表。于是$X_{\{1, 3\}} = (X_1, X_3)$，$X_{[n]} = X^n$。对于空集，$X_\emptyset$是常数，因为空列表只有一个取值。

现在每个集合$S$都对应一个数$H(X_S)$。对$n$个变量，这样的数有$2^n$个，本章要问它们之间满足哪些关系。

::: example ex:shea-table (三个比特)
设$(X_1, X_2, X_3)$取四个词$000$、$001$、$011$和$111$之一，每个词的概率都是$\frac14$。于是$X_2$是一个均匀的比特。比特$X_1$和$X_3$取值为1的概率分别是$\frac14$和$\frac34$。三个点对各有三个可能的取值，其概率都是$\frac12, \frac14, \frac14$中的某个数（顺序不定）。所以熵为

| $S$ | $\emptyset$ | $\{1\}$ | $\{2\}$ | $\{3\}$ | $\{1, 2\}$ | $\{1, 3\}$ | $\{2, 3\}$ | $\{1, 2, 3\}$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $H(X_S)$ | 0 | 0.811 | 1 | 0.811 | 1.5 | 1.5 | 1.5 | 2 |

集合越大，熵越大。另外，点对$\{1, 2\}$和$\{1, 3\}$的熵加起来是$1.5 + 1.5 = 3$。它们的并集和交集合起来是$2 + 0.811 = 2.811$，更小。
:::

例子的最后一行是一个普遍规律。

::: theorem thm:shea-submodular (熵的亚模性) {lean="none: not in Mathlib"}
设$X_1, \ldots, X_n$取值于有限字母表，并设$S, T \subseteq [n]$。

1. $H(X_\emptyset) = 0$；并且当$S \subseteq T$时，$H(X_S) \le H(X_T)$。
2. $H(X_S) + H(X_T) \ge H(X_{S \cup T}) + H(X_{S \cap T})$.
3. 第2部分的左边减去右边等于$H(X_{S \setminus T} \mid X_{S \cap T}) - H(X_{S \setminus T} \mid X_T)$。
:::

第2部分是**熵的次模性**。@fig:shea-lattice用上面的表格展示了它。

::: proof
*第1部分.* 常数的熵为 0。如果$S \subseteq T$，那么$X_S$是$X_T$的函数，由@prop:entr-functions可得$H(X_S) \le H(X_T)$。

*第3部分.* 列表$X_S$和点对$(X_{S \cap T}, X_{S \setminus T})$互相确定，所以它们的熵相同。$X_{S \cup T}$和点对$(X_T, X_{S \setminus T})$也一样。由链式法则（@thm:entr-chain-rule）得
$$ H(X_S) = H(X_{S \cap T}) + H(X_{S \setminus T} \mid X_{S \cap T}) , \qquad H(X_{S \cup T}) = H(X_T) + H(X_{S \setminus T} \mid X_T) . $$
用第一个方程减去第二个方程，并把$H(X_T)$和$H(X_{S \cap T})$移到另一边。

*第2部分.* 集合$S \cap T$是$T$的一部分，所以$X_T$就是点对$(X_{S \cap T}, X_{T \setminus S})$。由@thm:entr-conditioning的第2部分，条件越多，熵就越小。所以第3部分中的差至少为 0。
:::

::: figure fig:shea-lattice {fig=p5-shea-lattice width=0.8}
集合$S = \{1, 2\}$和$T = \{1, 3\}$，以及它们的并集和交集，还有@ex:shea-table的熵。中间一行的两个集合加起来是 3。最上面和最下面加起来是 2.811。
:::

三个例子说明了该定理包含的内容。

- 如果$S \subseteq T$，那么$S \setminus T$是空集。第3部分的两项都是常数的熵，第2部分就是等式$H(X_S) + H(X_T) = H(X_T) + H(X_S)$。情形$S = T$属于这一类。
- 如果$S \cap T = \emptyset$，条件$X_{S \cap T}$是常数，什么也不改变。第2部分就是次可加性，即$H(X_S) + H(X_T) \ge H(X_S, X_T)$。
- 如果$S = K \cup \{i\}$且$T = K \cup \{j\}$，其中$i \ne j$不在$K$中，那么第3部分是$H(X_i \mid X_K) - H(X_i \mid X_K, X_j)$。新变量$X_i$给整个集合增加的熵，不超过给它的一部分增加的熵。

第3部分的差在第2.3节有个名字，就是条件互信息$I(X_{S \setminus T}; X_{T \setminus S} \mid X_{S \cap T})$，见@eq:mutu-conditional-forms。所以第2部分取等号，当且仅当在$X_{S \cap T}$的每个正概率取值的条件下，$X_{S \setminus T}$和$X_{T \setminus S}$都独立。在@ex:shea-table中，点对$\{1, 2\}$和$\{2, 3\}$给出$1.5 + 1.5 = 2 + 1$。这里$X_1$和$X_3$在给定$X_2$的条件下独立，因为其中一个已经确定。

## 香农不等式

对所有的集合$S$和$T$取第1部分和第2部分，各乘以非负数再相加。这样得到的每个不等式都叫作*香农不等式*。对三个变量，一个例子是
$$ H(X_1, X_2) + H(X_1, X_3) + H(X_2, X_3) \ge 2 H(X_1, X_2, X_3) , $$
开头的不等式@eq:shea-three。要得到它，先对$\{1, 2\}$和$\{1, 3\}$使用第2部分，再对$\{1\}$和$\{2, 3\}$使用：
$$ H(X_{12}) + H(X_{13}) \ge H(X_{123}) + H(X_1) , \qquad H(X_1) + H(X_{23}) \ge H(X_{123}) . $$
把两式相加，消去$H(X_1)$。这里$X_{12}$是$X_{\{1, 2\}}$的简写。

是否存在不以这种方式出现的真不等式？@sec:shea-beyond给出了答案。在此之前我们无需其他内容。

::: pitfall pit:shea-supermodular (把其余变量作为条件，不等式变成)
亚模性说的是：一个新变量给集合增加的信息量，不会超过它给该集合的某个子集增加的信息量。涉及“其余变量”的条件则表现相反。对于两个比特，$X_1 = X_2$且$H(X_1) = 1$，我们有$H(X_1 \mid X_2) = 0$和$H(X_2 \mid X_1) = 0$，但$H(X_1, X_2) = 1$。因此$S \mapsto H(X_S \mid X_{[n] \setminus S})$不是次可加性的。它等于$H(X_{[n]}) - H(X_{[n] \setminus S})$，并且对这个函数，第2部分中的所有符号都会反转。
:::

::: check chk:shea-submodular
1. 设$X_1$和$X_2$为独立的公平比特，$X_3 = X_1 + X_2$模 2。列出八个数$H(X_S)$。对于哪些$S$和$T$，第 2 部分的差值等于 1？
2. 用第2部分证明$H(X_1, X_2, X_3) + H(X_2) \le H(X_1, X_2) + H(X_2, X_3)$。
3. 当$S \ne T$时，$H(X_S) = H(X_T)$对$S \subseteq T$能成立吗？
:::
