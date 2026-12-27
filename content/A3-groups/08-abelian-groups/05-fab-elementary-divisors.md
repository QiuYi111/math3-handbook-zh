---
title: 初等因子
---

不变因子把有限阿贝尔群写成尽可能少的循环因子的乘积。还有另一种正规形式，使用的因子尽可能多。它来自中国剩余定理，形式为@thm:sdp-crt：当$\gcd(m, n) = 1$时，$\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$。左图@fig:fab-crt-grid显示$\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$：倍数$k(1, 1)$走过网格中的每一个格子。右图中，$\mathbb{Z}/2 \times \mathbb{Z}/6$里的同一条路径走6步后回到起点，因为$\gcd(2, 6) = 2$；而这个群不是循环群。

::: figure fig:fab-crt-grid {fig=a3-fab-crt-grid width=0.85}
倍数$k(1, 1)$，其中$k = 0, 1, 2, \dots$，写在第$(k \bmod m, k \bmod n)$格中。(a) 在$\mathbb{Z}/4 \times \mathbb{Z}/3$中，它们填满全部12个格子，所以该群是循环群。(b) 在$\mathbb{Z}/2 \times \mathbb{Z}/6$中，它们只填满6个格子。
:::

## 按素数分解

设$d = p_1^{a_1} \cdots p_k^{a_k}$是$d \geq 2$分解为不同素数的乘积（@thm:fundamental-theorem-arithmetic）。各素数幂$p_i^{a_i}$两两互素，因此使用@thm:sdp-crt$k - 1$次可得
$$ \mathbb{Z}/d \cong \mathbb{Z}/p_1^{a_1} \times \dots \times \mathbb{Z}/p_k^{a_k} . $$
例如，$\mathbb{Z}/360 \cong \mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$。如果按这种方法分解每个不变因子，就得到下面的形式。

::: corollary cor:fab-elementary (素数幂因子)
每一个有限阿贝尔群都同构于若干个素数幂阶循环群的乘积。
$$ G \cong \mathbb{Z}/p_1^{a_1} \times \dots \times \mathbb{Z}/p_k^{a_k} , $$
其中素数$p_i$不必互不相同。素数幂$p_i^{a_i}$的列表由$G$决定，只差排列顺序。
:::

::: proof
把@thm:fab-structure中的每个因子$\mathbb{Z}/d_j$按上面的方法分解。唯一性见下文@thm:fab-uniqueness。
:::

::: definition def:fab-elementary-divisors (初等因子)
@cor:fab-elementary中的素数幂$p_1^{a_1}, \dots, p_k^{a_k}$，连同它们的重复次数一起列出，称为$G$的**初等因子**。
:::

对于素数$p$，$G$中阶为$p$的幂的元素，构成满足$p_i = p$的因子$\mathbb{Z}/p_i^{a_i}$的乘积。这个子群的阶是整除$|G|$的$p$的最大幂，所以它是$G$的 Sylow $p$-子群。由于$G$是阿贝尔群，它是唯一的。因此，有限阿贝尔群是它的 Sylow 子群的乘积，只需研究素数幂阶的阿贝尔群就够了。

## 由一种形式转化为另一种形式

从不变因子到初等因子，将每个不变因子分解为素数幂。不变因子$2, 6, 12$给出
$$ \mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/12 \cong \mathbb{Z}/2 \times (\mathbb{Z}/2 \times \mathbb{Z}/3) \times (\mathbb{Z}/4 \times \mathbb{Z}/3) , $$
其初等因子为$2, 2, 4, 3, 3$。

从初等因子到不变因子：把每个素数的各次幂排成一行，从小到大排列，再把各行向右对齐。最后一列的乘积是$d_t$，倒数第二列的乘积是$d_{t-1}$，依此类推。空位按$1$计算。对于初等因子$2, 2, 4, 3, 3$，得到

| 素数 | | | |
| --- | --- | --- | --- |
| 2 | 2 | 2 | 4 |
| 3 | | 3 | 3 |
| 乘积 | 2 | 6 | 12 |

且不变因子$2, 6, 12$再次出现。每一列整除下一列，因为每行向右延伸。@fig:fab-two-forms展示了阶为72的六个阿贝尔群。

::: figure fig:fab-two-forms {fig=a3-fab-two-forms width=1.0}
阶为$72 = 2^3 \cdot 3^2$的六个阿贝尔群。在每一张表中，第一行是2的幂次的初等因子，第二行是3的幂次的初等因子，最后一行是各列乘积，即不变因子$d_i$。
:::

## 被$p^j$零化的元素

现在我们证明初等因子由群决定。思路是数元素个数。对阿贝尔群$G$和整数$m \geq 1$，定义
$$ G[m] = \{ g \in G : mg = 0 \} . $$
这是一个子群，且同构映射$G \to H$将$G[m]$映射到$H[m]$。因此$|G[m]|$仅依赖于$G$的同构类。

在$\mathbb{Z}/p^a$中，元素$x$满足$p^j x = 0$当且仅当$p^a$整除$p^j x$。当$j \leq a$时，这意味着$p^{a - j}$整除$x$，这样的剩余类共有$p^j$个。当$j \geq a$时，每个$x$都满足条件。因此
$$ |(\mathbb{Z}/p^a)[p^j]| = p^{\min(a, j)} . $$ {#eq:fab-killed}
在$\mathbb{Z}/q^b$中，当$q \neq p$时，只有$0$被$p^j$零化，因为$p^j$是模$q^b$的单位。

::: theorem thm:fab-uniqueness (初等因子的唯一性)
设$G$是有限阿贝尔群，它关于素数$p$的初等因子为$p^{a_1}, \dots, p^{a_k}$，此外还有别的素数的幂作为初等因子。则对每个$j \geq 1$
$$ |G[p^j]| = p^{\min(a_1, j) + \dots + \min(a_k, j)} , $$
且满足$a_i \geq j$的指标$i$的个数为
$$ c_j = \log_p |G[p^j]| - \log_p |G[p^{j-1}]| . $$
所以指数$a_1, \dots, a_k$由$G$决定， elementary divisors 和不变因子也由此决定。
:::

::: proof
在乘积中，$(g_1, \dots, g_l)$被$p^j$零化，当且仅当每个$g_i$都被零化。所以$G[p^j]$是各因子的子群$(\mathbb{Z}/q^b)[p^j]$的乘积。由@eq:fab-killed及其后的注记，它的阶为$p^{\sum_i \min(a_i, j)}$。现在，当$a_i \geq j$时，$\min(a_i, j) - \min(a_i, j - 1)$为$1$，否则为$0$，这就给出了$c_j$的公式。数$c_1 \geq c_2 \geq \dots$只取决于$G$。指数$j$在$a_i$中恰好出现$c_j - c_{j+1}$次。对每个素数都这样做，就得到全部初等因子。@thm:fab-structure的不变因子分解为这些初等因子，上一小节的规则又能从初等因子还原它们。所以不变因子也随之确定。
:::

例如，阶为8的三个阿贝尔群通过$|G[2]|$加以区分：

| $G$ | $\mathbb{Z}/8$ | $\mathbb{Z}/2 \times \mathbb{Z}/4$ | $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$ |
| --- | --- | --- | --- |
| $\lvert G[2] \rvert$ | 2 | 4 | 8 |
| $\lvert G[4] \rvert$ | 4 | 8 | 8 |

## 计数阿贝尔群

正整数$n$的一个*分拆*，是把$n$写成满足$a_1 \geq a_2 \geq \dots \geq a_k$的正整数之和$a_1 + \dots + a_k$的一种方式。用$p(n)$表示$n$的分拆数。例如，$p(4) = 5$，来自$4$、$3 + 1$、$2 + 2$、$2 + 1 + 1$和$1 + 1 + 1 + 1$。

::: proposition prop:fab-count-p-power (阶为$p^n$的阿贝尔群)
设$p$为素数。阶为$p^n$的阿贝尔群在同构意义下与$n$的分拆一一对应：分拆$a_1 + \dots + a_k$对应$\mathbb{Z}/p^{a_1} \times \dots \times \mathbb{Z}/p^{a_k}$。因此共有$p(n)$个。若$n = p_1^{e_1} \cdots p_r^{e_r}$，其中$p_i$是不同素数，则阶为$n$的阿贝尔群的个数是$p(e_1) \cdots p(e_r)$。
:::

::: proof
由@cor:fab-elementary，阶为$p^n$的阿贝尔群是群$\mathbb{Z}/p^{a_i}$的乘积，各因子的阶满足$a_1 + \dots + a_k = n$。将这些$a_i$排序，得到一个分拆。由@thm:fab-uniqueness，不同的分拆给出不同构的群。对一般的$n$，该群是它的 Syllow 子群的乘积，各子群可以独立选取，对每个$i$选一个阶为$p_i^{e_i}$的阿贝尔群。
:::

字母$p$在这里有两个含义：一个是素数，一个是分拆数；$p(\cdot)$的参数可以区分它们。@fig:fab-partitions展示了5的七个分拆和阶为$p^5$的群。@fig:fab-count-orders展示了阶不超过100的所有阶的个数。每个无平方因子阶的阿贝尔群都是循环群，高柱子对应的阶含有素数的较大幂。

::: figure fig:fab-partitions {fig=a3-fab-partitions width=1.0}
阶为$p^5$的七个阿贝尔群。一排$a$个方框代表一个因子$\mathbb{Z}/p^a$，每个图下方列出各因子的阶。
:::

::: figure fig:fab-count-orders {fig=a3-fab-count-orders width=1.0}
阶为$n$的阿贝尔群的个数对$n = 1, \dots, 100$的分布。高度为1的灰色柱子对应那些$n$，即阶为$n$时每个阿贝尔群都是循环群。最高的柱子对应$n = 64 = 2^6$，共有$p(6) = 11$个群。
:::

::: example ex:fab-order-72 (阶为72的阿贝尔群)
由于 $72 = 2^3 \cdot 3^2$，存在 $p(3) \, p(2) = 3 \cdot 2 = 6$ 个阶为 72 的阿贝尔群。划分 $3$、$2 + 1$ 和 $1 + 1 + 1$ 分别对应 $\mathbb{Z}/8$、$\mathbb{Z}/4 \times \mathbb{Z}/2$ 和 $(\mathbb{Z}/2)^3$，划分 $2$ 和 $1 + 1$ 分别对应 $\mathbb{Z}/9$ 和 $(\mathbb{Z}/3)^2$。这六个群及其不变因子为：

| 初等因数 | 不变因子 |
| --- | --- |
| $8, 9$ | $72$ |
| $8, 3, 3$ | $3, 24$ |
| $4, 2, 9$ | $2, 36$ |
| $4, 2, 3, 3$ | $6, 12$ |
| $2, 2, 2, 9$ | $2, 2, 18$ |
| $2, 2, 2, 3, 3$ | $2, 6, 6$ |

@fig:fab-two-forms展示了同样的六种转换。
:::

::: check chk:fab-elementary-divisors
1. 求$\mathbb{Z}/12 \times \mathbb{Z}/18$的初等因子和不变因子。
2. 阶为32的阿贝尔群有多少个？请把它们列出来。
3. $\mathbb{Z}/6 \times \mathbb{Z}/20$是否与$\mathbb{Z}/10 \times \mathbb{Z}/12$同构？是否与$\mathbb{Z}/2 \times \mathbb{Z}/60$同构？
:::
