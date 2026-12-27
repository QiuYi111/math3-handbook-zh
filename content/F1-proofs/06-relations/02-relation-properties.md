---
title: 自反关系、对称关系、反对称关系和传递关系
---

一个集合上的关系会反复出现四个性质。每一个性质都包含“对所有”，因此你用任意元素来证明它，用一个反例来否定它。在本节中，$R$是集合$A$上的一个关系。

## 四个性质

::: definition def:reflexive (自反关系)
关系 $R$是**自反的**，如果对每个 $a \in A$都有 $a \mathrel{R} a$。
:::

::: lean def:reflexive
:::

::: definition def:rel-symmetric (对称关系)
关系$R$是**对称的**，如果对所有$a, b \in A$，$a \mathrel{R} b$蕴含$b \mathrel{R} a$。
:::

::: definition def:antisymmetric (反称关系)
关系 $R$是**反称的**，如果对所有 $a, b \in A$，$a \mathrel{R} b$和$b \mathrel{R} a$同时成立时，可推出 $a = b$。
:::

::: definition def:transitive (传递关系)
如果对所有的$a, b, c \in A$、$a \mathrel{R} b$和$b \mathrel{R} c$，它们总能推出$a \mathrel{R} c$，那么关系$R$就是**传递的**。
:::

每个属性在有向图中都有一个图像，@fig:relation-properties展示了每个属性对应的一个关系。

- 自反：每个点都有一个环。在表格中，对角线上的元素全为1。
- 对称：每两个点之间的箭头都有一个返回的箭头。表格关于对角线反射后保持不变。
- 反称：任意两个不同的点，不会同时在两个方向上都有箭头。
- 传递性：每当两条箭头构成一条路径 $a \to b \to c$，也存在一条捷径 $a \to c$。

::: figure fig:relation-properties {fig=f1-relation-properties width=0.95}
集合$\{1, 2, 3\}$上的四个关系，每个关系各具有一种性质。(a) 每个点都有一个环。(b) 每条箭头都有反向的箭头。(c) 没有两个点之间有两个方向的箭头，但允许有环。(d) 路径$1 \to 2 \to 3$有捷径$1 \to 3$。
:::

## 例子

下表列出了你所了解的一些关系的性质。每行中，“是”表示该性质对所有元素都成立。

| 关系 | 集合 | 自反 | 对称 | 反称 | 传递 |
| --- | --- | --- | --- | --- | --- |
| $a = b$ | 任意集合 | 是 | 是 | 是 | 是 |
| $a < b$ | $\mathbb{R}$ | 否 | 否 | 是 | 是 |
| $a \leq b$ | $\mathbb{R}$ | 是 | 否 | 是 | 是 |
| $a$整除$b$ | 正整数 | 是 | 否 | 是 | 是 |
| $a$整除$b$ | $\mathbb{Z}$ | 是 | 否 | 否 | 是 |
| $S \subseteq T$ | $\mathcal{P}(X)$ | 是 | 否 | 是 | 是 |
| $\lvert a - b \rvert \leq 1$ | $\mathbb{R}$ | 是 | 是 | 否 | 否 |
| $a$是$b$的兄弟姐妹 | 人物 | 否 | 是 | 否 | 否 |

有些条目需要一个词。关系$<$是反称的，因为“$a < b$和$b < a$”永远不会成立，所以@def:antisymmetric中的蕴含式因前提为假而成立（第一章）。整数上的整除关系不是反称的，因为$2$整除$-2$，且$-2$整除$2$，但$2 \neq -2$。在正整数上这种情况不会发生，如下例所示。关系$\lvert a - b \rvert \leq 1$不是传递的：“$\lvert 0 - 1 \rvert \leq 1$和$\lvert 1 - 2 \rvert \leq 1$”，但“$\lvert 0 - 2 \rvert = 2$”。

## 证明与反例

四个定义提供了模板，就像第五章中对单射和满射的定义一样。

- 证明$R$具有传递性：设$a, b, c \in A$满足$a \mathrel{R} b$与$b \mathrel{R} c$，推得$a \mathrel{R} c$。
- 证明$R$不具备传递性：找出三个元素满足$a \mathrel{R} b$和$b \mathrel{R} c$但不满足$a \mathrel{R} c$。

其他三个性质的处理方式相同。

::: example ex:rel-divides-order (正整数上的整除性)
设$A$为正整数集合，$a \mathrel{D} b$表示$a$整除$b$。

- 自反的：$a = a \cdot 1$，所以 $a \mathrel{D} a$。
- 传递性：设 $a \mathrel{D} b$ 和 $b \mathrel{D} c$。则 $b = ak$ 和 $c = bl$ 对某些整数 $k$ 和 $l$ 成立。所以 $c = (ak)l = a(kl)$，且 $kl$ 是整数。因此 $a \mathrel{D} c$。
- 反称：设$a \mathrel{D} b$和$b \mathrel{D} a$。则$b = ak$和$a = bl$，且$k, l$为正，因为$a$和$b$为正。所以$a = akl$，因而$kl = 1$，因而$k = l = 1$和$a = b$。
- 不对称：$1 \mathrel{D} 2$，但 2 不能整除 1。
:::

证明反对称性时，用到了$a$和$b$都是正数。而在$\mathbb{Z}$上，这一步不成立，因为可能出现$k = l = -1$。

::: pitfall pit:rel-symmetric-transitive (对称且传递，并不能推出自反)
这里有一个错误的证明，它声称对称且传递的关系一定是自反的。“设$a \in A$。取$b$，使$a \mathrel{R} b$。由对称性，$b \mathrel{R} a$。由传递性，从$a \mathrel{R} b$和$b \mathrel{R} a$可得$a \mathrel{R} a$。”错误在第二步：可能不存在满足$a \mathrel{R} b$的$b$。例如，$\{(1, 1)\}$是$\{1, 2\}$上的对称且传递的关系，但它不是自反的，因为缺少$(2, 2)$。这个证明确实说明了一个正确的结论：如果每个$a$都至少与一个元素有关系，那么对称且传递的关系就是自反的。
:::

::: remark rem:rel-antisymmetric-not-opposite (反称不等于“不对称”)
“反称”并不表示“不对称”。相等关系既对称又反称。集合$\{1, 2, 3\}$上的关系$\{(1, 2), (2, 1), (1, 3)\}$两者都不是：它有对$(1, 2)$及它的反向对$(2, 1)$，所以它不是反称的；它有$(1, 3)$但没有$(3, 1)$，所以它不是对称的。
:::

::: check chk:rel-properties
1. 集合$\{1, 2, 3\}$上的关系$\{(1, 1), (1, 2), (2, 1), (2, 2), (3, 3)\}$具有这四种性质中的哪些？
2. 在$\mathbb{Z}$上，令$a \mathrel{R} b$表示$a + b$是偶数。证明$R$是自反的、对称的且传递的。
3. 非空集合上的空关系是自反的吗？是对称的吗？是传递的吗？
:::
