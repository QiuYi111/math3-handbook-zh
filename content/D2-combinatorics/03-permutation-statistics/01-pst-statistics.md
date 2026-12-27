---
title: 统计量及其分布
---

一个排列附带许多数字：它的循环数、不动点数、逆序数。每一个这样的数字将$n!$个$[n]$的排列划分为若干类，各类的大小构成一组数字。本节建立这类数字的术语体系，即生成多项式，以及本章的核心问题：当两个不同的统计量产生相同的数字序列时，情况如何？

## 统计量

我们用一行记法$w = w_1 w_2 \cdots w_n$表示$[n]$的一个排列$w$，其中$w_i = w(i)$；并用$S_n$表示$[n]$的$n!$个排列组成的集合。$w$的轮换就是D1第8章（@def:cycle-decomposition）中的轮换。

::: definition def:pst-statistic (排列统计量)
**排列统计量**是一个函数$\operatorname{st}$，它给每个$[n]$中的排列$w$指定一个非负整数$\operatorname{st}(w)$。它在$S_n$上的分布是对$k = 0, 1, 2, \dots$的数值$|\{w \in S_n : \operatorname{st}(w) = k\}|$构成的列表，它的生成多项式是
$$ \sum_{w \in S_n} q^{\operatorname{st}(w)} = \sum_{k \ge 0} |\{w \in S_n : \operatorname{st}(w) = k\}| \, q^k . $$ {#eq:pst-gen-poly}
两个统计量在$S_n$上是等分布的，如果它们具有相同的生成多项式。
:::

::: lean def:pst-statistic
:::

三个统计量来自循环和取值：

- $\operatorname{cyc}(w)$，$w$的循环次数；
- $\operatorname{fix}(w)$，固定点的个数，$i$与$w_i = i$；
- $\operatorname{rec}(w)$是$w$的记录数，即满足$i < j$且大于前面所有元素$w_i$的元素$w_j$的个数。其他书把这些元素叫作“从左到右的最大值”（left-to-right maxima）。

表格列出了六个$[3]$的排列情况。

| $w$ | 123 | 132 | 213 | 231 | 312 | 321 |
| --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{cyc}$ | 3 | 2 | 2 | 1 | 1 | 2 |
| $\operatorname{rec}$ | 3 | 2 | 2 | 2 | 1 | 1 |
| $\operatorname{fix}$ | 3 | 1 | 1 | 0 | 0 | 1 |

生成多项式分别为：$\operatorname{cyc}$和$\operatorname{rec}$是$q^3 + 3q^2 + 2q$，$\operatorname{fix}$是$q^3 + 3q + 2$。所以$\operatorname{cyc}$和$\operatorname{rec}$在$S_3$上等分布，但它们是不同的函数：$\operatorname{cyc}(231) = 1$和$\operatorname{rec}(231) = 2$。

生成多项式包含整个分布。在$q = 1$处，它给出$n!$。在$q = 1$处的导数给出和$\sum_w \operatorname{st}(w)$，因此导数除以$n!$，就是该统计量在$S_n$上的平均值。在$q = -1$处，它给出$w$中$\operatorname{st}(w)$为偶数的个数与$\operatorname{st}(w)$为奇数的个数之差。

## 第一个例子：循环

由@prop:ptn-rising-expansion，$[n]$中恰有$k$个循环的排列数是Stirling数$c(n, k)$，并且
$$ \sum_{w \in S_n} q^{\operatorname{cyc}(w)} = \sum_{k} c(n, k) \, q^k = q (q + 1) (q + 2) \cdots (q + n - 1) . $$ {#eq:pst-cycles}
D1中的证明删去$n$所在的循环。因子$q + n - 1$表示：$n$是不动点，它增加一个循环，因子为$q$；或者$n$跟在循环中其他$n - 1$个元素之一后面，这不增加循环。本章大多数证明都是这种形式：删去最大字母或最后一个字母，再看统计量如何变化。

记录具有相同的分布，证明具有相同的结构。

::: example ex:pst-records (记录)
我们证明$\sum_{w \in S_n} q^{\operatorname{rec}(w)} = q (q + 1) \cdots (q + n - 1)$。看最后一个元素$w_n$。若$w_n = n$，它是记录。若$w_n < n$，它不是记录，因为$n$在它前面。两种情况下，前$n - 1$个位置中$w$的记录就是$w_1 \cdots w_{n-1}$的记录。现在把$w_1 \cdots w_{n-1}$的取值按原顺序换成$1, \dots, n - 1$。这种标准化保持任意两个元素的先后顺序，所以也保持记录。对每个$v \in S_{n-1}$和每个取值$w_n$，恰有一个以$w_n$结尾、标准化为$v$的$w$。因此
$$ \sum_{w \in S_n} q^{\operatorname{rec}(w)} = (q + n - 1) \sum_{v \in S_{n-1}} q^{\operatorname{rec}(v)} , $$
其中$q$来自$w_n = n$，$n - 1$来自其他值。由$S_1$进行归纳，结合多项式$q$，得到乘积。
:::

所以$\operatorname{cyc}$和$\operatorname{rec}$在每个$S_n$上等分布。这两个证明比较的是同一个递推式，但都没有给出从循环到记录的映射。@sec:pst-fundamental-bijection给出了这样的映射。用双射证明比用生成多项式证明说明得更多：这个映射常常还保持另一个统计量。

## 本章安排

开头图@fig:pst-opening显示了$S_4$上逆序数的分布。下一节证明它的生成多项式是乘积$(1)(1 + q)(1 + q + q^2) \cdots (1 + q + \dots + q^{n-1})$。@sec:pst-major-index介绍另一个有相同多项式的统计量——主指标；@sec:pst-eulerian介绍一个有新分布的统计量——下降数，它的数是欧拉数。@sec:pst-fundamental-bijection在循环中再次找到欧拉数，@sec:pst-patterns计数避免某种模式的排列。

本章的程序在`examples/D2/permstat`中。函数`Distribution(n, st)`在$S_n$上遍历，步长为`NextPermutation`，每一步取`examples/D1/permutations`中的元素，并返回一个多项式@eq:pst-gen-poly，属于包`examples/D2/poly`。测试会把结果与本章的$n \le 9$公式进行比较。

::: check chk:pst-statistics
1. 求$\operatorname{fix}$在$S_4$上的生成多项式。该多项式的系数表示$[4]$中按固定点个数统计的各种排列数目。
2. 已知$[4]$是一个置换，@eq:pst-cycles给出了它循环数的平均值。请计算这个平均值。
:::
