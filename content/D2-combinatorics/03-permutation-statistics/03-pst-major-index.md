---
title: 下降与主指标
---

下降是指排列中变小的一处。下降的个数有新的分布，这是下一节的主题。下降位置的加和，即主指数，分布与逆序数相同。麦克马洪在 1913 年发现了这一点，福阿在 1968 年给出了一个解释这一点的双射。

## 下降

::: definition def:pst-descent (下降)
排列 $w \in S_n$ 的一个**下降**是指满足 $w_i > w_{i+1}$ 的位置 $i \in [n - 1]$。[下降集]{.idx} $\operatorname{Des}(w)$ 是所有下降组成的集合，并且 $\operatorname{des}(w) = |\operatorname{Des}(w)|$。满足 $w_i < w_{i+1}$ 的位置 $i \in [n - 1]$ 称为 [上升]{.idx}。
:::

::: lean def:pst-descent
:::

::: definition def:pst-major-index (主指数)
$w$ 的**主指数**是其下降位置的总和，
$$ \operatorname{maj}(w) = \sum_{i \in \operatorname{Des}(w)} i . $$
:::

::: lean def:pst-major-index
:::

把 $w$ 画成经过点 $(i, w_i)$ 的路径，如 @fig:pst-major-index 所示。下降就是下降的一步，主指数把这些步的位置加起来。对于 $w = 25317846$，下降集是 $\{2, 3, 6\}$，所以 $\operatorname{des}(w) = 3$ 且 $\operatorname{maj}(w) = 11$。这里 $\operatorname{inv}(w) = 9$，所以这两个统计量在 $w$ 上不同。

::: figure fig:pst-major-index {fig=d2-pst-major-index width=0.9}
$w = 25317846$ 的山脉图，已用颜色标出：上升的一步是实线，下降的一步是虚线。下降在位置 2、3 和 6，并且 $\operatorname{maj}(w) = 2 + 3 + 6 = 11$。
:::

下降是两个相邻元素的逆序，所以 $\operatorname{des}(w) \le \operatorname{inv}(w)$。主指数的最大值是 $1 + 2 + \dots + (n - 1) = \binom{n}{2}$，在 $n (n - 1) \cdots 1$ 时取得，与逆序数的最大值相同。一个排列所包含的信息远不止它的下降集。例如，满足 $\operatorname{Des}(w) \subseteq \{k\}$ 的排列，从第 1 位到第 $k$ 位递增，从第 $k + 1$ 位到最后也递增。它们由前 $k$ 个值的集合唯一确定，所以共有 $\binom{n}{k}$ 个。

## 麦克马洪定理

::: theorem thm:pst-macmahon (麦克马洪定理) {lean="none: needs Foata or a second insertion argument"}
统计量$\operatorname{maj}$和$\operatorname{inv}$在$S_n$上是等分布的：
$$ \sum_{w \in S_n} q^{\operatorname{maj}(w)} = \sum_{w \in S_n} q^{\operatorname{inv}(w)} = \prod_{k=1}^{n} \bigl(1 + q + \dots + q^{k-1}\bigr) . $$ {#eq:pst-macmahon}
:::

::: proof
我们把字母 $n$ 插入排列 $v \in S_{n-1}$。共有 $n$ 个空隙：在 $v_1$ 之前、在 $v_i$ 和 $v_{i+1}$ 之间（$1 \le i \le n - 2$），以及在 $v_{n-1}$ 之后。每个 $w \in S_n$ 恰好出现一次，它来自删去 $n$ 后剩下的 $v$。我们证明，这 $n$ 种插入中，每一种都使主指数增加 $0, 1, \dots, n - 1$ 中的一个值，且每个值恰好出现一次。那么 $\operatorname{maj}$ 在 $S_n$ 上的生成多项式是它在 $S_{n-1}$ 上的生成多项式乘以 $1 + q + \dots + q^{n-1}$，从 $S_1$ 出发归纳可得 @eq:pst-macmahon。

设$d = \operatorname{des}(v)$，并设$w$是在$v$中某个空隙处插入$n$得到的。这个空隙之前，每一处$v$的下降在$w$中仍是同一位置的下降；空隙之后的每个下降都向右移动一位。空隙共分四种。

1. $v_{n-1}$ 之后的空隙：$v_{n-1} < n$，且没有位置移动。主指数增加 0。
2. $v_1$前的间隙：$n > v_1$是在位置1处的新下降，所有$d$个下降都因此移动。主指数增加$d + 1$。
3. 下降$i$（对应$v$）之后的间隙：位置$i$处的下降变成上升$v_i < n$，而$n > v_{i+1}$成为位置$i + 1$处的新下降。设$v$中在位置$i$之后有$m$个下降，则主指数上升$(i + 1) - i + m = 1 + m$。从右向左看，这$d$个下降分别对应$m = 0, 1, \dots, d - 1$，因此它们给出的上升分别为$1, 2, \dots, d$。
4. 上升$i$（对应$v$，且满足$i \le n - 2$）之后的间隙：新下降出现在位置$i + 1$，主指数上升$i + 1 + m$，其中$m$与之前相同。若$v$中在位置$i$之前有$a$个上升，则$i - 1 = a + (d - m)$，因此主指数上升$d + 2 + a$。从左向右看，这$n - 2 - d$个上升给出的上升分别为$d + 2, d + 3, \dots, n - 1$。

合起来看，这些上升量依次为$0$，然后是$1, \dots, d$，接着是$d + 1$，最后是$d + 2, \dots, n - 1$：$0, 1, \dots, n - 1$中的每个数恰好出现一次。
:::

对于$n = 3$和$v = 21$（其中$d = 1$），各个间隙分别给出$213$（上升量为0）、$321$（上升量为2）、$231$（上升量为1）。确实$\operatorname{maj}(21) = 1$，并且这三个结果的主指数分别为1、3和2。

::: definition def:pst-mahonian (马洪统计量)
如果对于每个$n$，一个排列统计量在$S_n$上都与$\operatorname{inv}$等分布，就称它为**马洪统计量**。
:::

::: lean def:pst-mahonian
:::

::: corollary cor:pst-mahonian (马洪数) {lean="none: rests on MacMahon"}
统计量$\operatorname{maj}$是马洪统计量。设$I(n, k)$是满足$\operatorname{inv}(w) = k$的$w \in S_n$的个数。那么$I(n, k)$也是满足$\operatorname{maj}(w) = k$的$w \in S_n$的个数，并且
$$ I(n, k) = I\bigl(n, \tbinom{n}{2} - k\bigr), \qquad I(n, k) = \sum_{j=0}^{\min(k, n-1)} I(n - 1, k - j) . $$ {#eq:pst-mahonian-rec}
:::

::: proof
第一个结论是 @thm:pst-macmahon。对称性在 @thm:pst-inversion-gf之后被证明。递推关系比较了 $q^k$在 $\sum_k I(n, k) q^k = (1 + q + \dots + q^{n-1}) \sum_k I(n - 1, k) q^k$中的系数。
:::

$I(n, k)$就是[马洪数]{.idx}。由@exr:pst-inverse-inversions可知$\operatorname{inv}(w^{-1}) = \operatorname{inv}(w)$，因此$w \mapsto \operatorname{maj}(w^{-1})$也是马洪统计量。

## 福阿特的双射

插入法的证明比较两个乘积。福阿找到了从$S_n$到$\operatorname{inv}(F(w)) = \operatorname{maj}(w)$的双射$F$[@foata1968]。它从左到右读取$w$，逐步构造一个词$u$，使它在每一步之后都满足$\operatorname{inv}(u) = \operatorname{maj}(w_1 \cdots w_i)$。

::: algorithm alg:pst-foata (福阿特的双射)
1. 一个排列 $w = w_1 \cdots w_n$
2. $u \leftarrow w_1$
3. 对于$i = 2, 3, \dots, n$：
4. | $x \leftarrow w_i$
5. | 若$u$的最后一个字母大于$x$：在每个大于$x$的字母后剪裁$u$
6. | 否则：在每个小于$x$的字母后切开$u$
7. | 在每个块中，把最后一个字母移到最前面
8. | 将 $x$ 追加到 $u$
9. 返回 $u$
:::

```go file=examples/D2/permstat/foata.go region=foata
for _, x := range w {
    if len(u) > 0 {
        big := u[len(u)-1] > x // the side of x of the last letter of u
        var out []int
        start := 0
        for i, y := range u {
            if (y > x) == big { // y ends a block: move it to the front
                out = append(out, y)
                out = append(out, u[start:i]...)
                start = i + 1
            }
        }
        u = out
    }
    u = append(u, x)
}
```

@fig:pst-foata对$w = 315426$运行该算法，其中$\operatorname{maj}(w) = 1 + 3 + 4 = 8$。

::: figure fig:pst-foata {fig=d2-pst-foata width=1.0}
在$w = 315426$上演示福阿的双射。每一行以下一个字母$x$为准，把词$u$切成若干块，再依次把每个块的最后一个字母移到块首并上色，然后追加$x$。结果$534126$有8个逆序对，并且$\operatorname{maj}(w) = 8$。
:::

::: theorem thm:pst-foata (福阿定理) {lean="none: a long bijection"}
映射$F$（由@alg:pst-foata定义）是从$S_n$到$S_n$的双射，满足$\operatorname{inv}(F(w)) = \operatorname{maj}(w)$，并且与$w$有相同的最后一个字母。
:::

::: proof
词$u$始终包含字母$w_1, \dots, w_{i-1}$，因此$F(w) \in S_n$以$w_n$结尾。我们证明：每一步增加的$\operatorname{inv}(u)$等于主指数从$w_1 \cdots w_{i-1}$到$w_1 \cdots w_i$的增加量。当$w_{i-1} > x$时，该增加量为$i - 1$；当$w_{i-1} < x$时，为0。这里$w_{i-1}$是$u$的最后一个字母。

设$u$的最后一个字母大于$x$。每个区块是由一个小于$x$的字母序列后接一个大于$x$的字母组成。将这个大字母移到最前面，会使它位于其区块中小于它的字母之前，从而对每个小字母产生一个逆序。不同区块之间的字母对保持原有顺序。然后$x$依次出现在每个大字母之后，每个大字母产生一个逆序。因此$\operatorname{inv}$增加了$u$的字母个数，即$i - 1$。

让$u$的最后一个字母小于$x$。每个块由一个大于$x$的字母序列后接一个小于$x$的字母组成。将这个小字母移到最前面，会为它所在块中的每一个大字母减少一个逆序对。然后$x$出现在这些大字母之后，为每个大字母增加一个逆序对。因此$\operatorname{inv}$保持不变。

所以 $\operatorname{inv}(F(w)) = \operatorname{maj}(w)$。怎样把 $F$ 倒过来做？注意，$x = w_n$ 是 $F(w)$ 的最后一个字母。先去掉它。余下部分的首字母就是第一块里移到前面的那个字母。在第一种情况下，它大于 $x$，在第二种情况下，它则比这个字母小。这样既能判断属于哪种情况，也能分出各块。每块的首字母与余下部分的首字母在 $x$ 的同一侧，后面的字母都在另一侧。把每块的首字母移回块末，就得到了上一步的字。反复做，直到只剩一个字母。这说明 $F$ 有逆映射。
:::

测试`TestFoata`对$n \le 8$的情形检查了定理及其逆。由于$F$保持最后一个字母不变，$\operatorname{inv}$和$\operatorname{maj}$在以给定字母结尾的排列上也等分布（@exr:pst-last-letter）。

::: check chk:pst-major-index
1. 求 $\operatorname{Des}(w)$、$\operatorname{des}(w)$、$\operatorname{maj}(w)$ 和 $\operatorname{inv}(w)$ 对 $w = 41532$ 的值。
2. 运行 @alg:pst-foata于 $w = 2431$，并验证 $\operatorname{inv}(F(w)) = \operatorname{maj}(w)$。
:::
