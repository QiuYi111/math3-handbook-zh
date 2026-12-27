---
title: RM(r, m) 码
---

::: definition def:rmc-rm (雷德-穆勒码)
设 $0 \le r \le m$。阶为 $r$ 的**雷德-穆勒码** $\operatorname{RM}(r, m)$ 是所有长度为 $2^m$ 且约化多项式次数不超过 $r$ 的词的集合。我们还规定 $\operatorname{RM}(-1, m) = \{0\}$。
:::

::: lean def:rmc-rm
:::

两个次数不超过 $r$ 的约化多项式之和仍是次数不超过 $r$ 的约化多项式，所以这是一个线性码。（这里对每个 $r$ 都计入零多项式。）点的顺序是 @eq:rmc-order。换一种顺序得到等价的码（@def:lcod-equivalent）。在本章中，“是某个其他章节的码”指在位置的顺序上相同。

::: theorem thm:rmc-dimension (维度)
对于$0 \le r \le m$，码$\operatorname{RM}(r, m)$的长度为$2^m$，维度为
$$ k = \sum_{i=0}^{r} \binom{m}{i} . $$ {#eq:rmc-dimension}
:::

::: proof
单项式 $x_S$ 的词，其中 $|S| \le r$，张成该码。由 @prop:rmc-polynomials 中的唯一性可知，它们的任何非平凡和都不是零词，因此它们线性无关。满足 $|S| = i$ 的集合 $S$ 共有 $\binom{m}{i}$ 个。
:::

::: lean thm:rmc-dimension
:::

所以 $\operatorname{RM}(1, 5)$ 的维数是 $1 + 5 = 6$。它就是开篇的码。

## 链的两端

固定 $m$ 后，码 $\operatorname{RM}(0, m) \subset \dots \subset \operatorname{RM}(m, m)$ 构成一条链。第一个码只包含常数函数，所以它是长度为 $2^m$ 的重复码。最后一个码是整个空间。要得到它前面的那个码，需要所有字母之和。

::: lemma lem:rmc-sum (所有值的和)
设 $c$ 是约化多项式 $\sum_S a_S x_S$ 的词。则
$$ \sum_{x \in \mathbb{F}_2^m} c(x) = a_{\{1, \dots, m\}} . $$ {#eq:rmc-sum}
:::

::: proof
$x_S$ 的词有 $2^{m - |S|}$ 个字母 1。这个数仅在 $|S| = m$ 时为奇数。所以在 $\mathbb{F}_2$ 中，只有单项式 $x_1 x_2 \cdots x_m$ 对和有所贡献。
:::

::: lean lem:rmc-sum
:::

一个词具有偶重，当且仅当其字母之和为0。因此，对于$m \ge 1$，码$\operatorname{RM}(m - 1, m)$是偶重码。

@fig:rmc-params列出了$m \le 6$的参数。下一节证明了距离$d = 2^{m-r}$。

::: figure fig:rmc-params {fig=d5-rmc-params width=1}
当 $m \le 6$ 时，$\operatorname{RM}(r, m)$ 的参数 $[n, k, d]$。阴影单元格：满足 $r = 1$ 的码，它们包含开篇的码。
:::

## 快速编码器

@eq:rmc-polynomial在$x$处的值是所有位于集合$\{i : x_i = 1\}$中的$S$对应的系数$a_S$之和。我们将这些系数以长度为$2^m$的列表形式列出，且保持相同顺序：$a_S$位于其字母1在位置$S$处的点上。对每个变量进行一次遍历，即可找出所有值。

::: algorithm alg:rmc-encode (由系数求值)
1. 输入：$2^m$ 个系数构成的列表 $c$
2. 对于$i = 1, \dots, m$：
3. | 对每个满足 $x_i = 1$ 的点 $x$：$c(x) \leftarrow c(x) + c(x + e_i)$
4. 输出：$c$，即值的列表
:::

这里 $e_i$ 是仅在位置 $i$ 处有一个 1 的点。$x_i$ 的一遍计算，在因子 $x_i$ 为 1 的点上加上含该因子的项。每一遍有 $2^{m-1}$ 次加法，所以总共有 $m 2^{m-1}$ 次加法。

每一步操作会自我抵消，且这些操作可以任意顺序进行。因此该算法是其自身的逆运算：由所得值反推系数。在程序中，它表现为函数 `Encode`。

::: check chk:rmc-definition
1. 求$\operatorname{RM}(2, 6)$的维度和速率。
2. $00010001$是否在$\operatorname{RM}(1, 3)$中？
3. @alg:rmc-encode为$m = 5$需要多少次加法？
:::
