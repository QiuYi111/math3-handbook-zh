---
title: 超数与基本双射
---

目前的统计量读取的是$w$的单行词。超越比较$w_i$与$i$，因此它把$w$看作一个映射。本节说明超越的个数具有欧拉分布。所用的工具是 Foata 的一个双射，它把排列的循环变成一个词，而同一个双射把循环变成记录。

## 超数

::: definition def:pst-excedance (超数)
一个**超越**是指位置$w \in S_n$满足$i$且$w_i > i$。我们用$\operatorname{exc}(w)$表示$w$的超越个数。位置$i$满足$w_i < i$称为一个[缺陷]{.idx}。
:::

::: lean def:pst-excedance
:::

在$w$的循环中，超越是向上走的一步$i \to w(i)$，亏位是向下走的一步。长度为$\ell \ge 2$的循环至少有一个上升步和一个下降步，不动点则两者都没有。对于$n = 3$，恒等排列没有超越，$132$、$213$、$321$和$312$各有一个，$231$有两个：$w_1 = 2 > 1$和$w_2 = 3 > 2$。所以$\operatorname{exc}$在$S_3$上具有分布$1, 4, 1$，即@sec:pst-eulerian的第$A(3, k)$行。另外，$i$是$w$的亏位，当且仅当$w_i$是$w^{-1}$的超越，因为$w^{-1}(w_i) = i > w_i$。所以$w$的亏位个数是$\operatorname{exc}(w^{-1})$。

## 基本双射

由@thm:cycle-decomposition-unique可知，$w$恰好以一种方式分解为不相交的循环，只差循环的次序以及每个循环的第一个元素。现在固定这个次序：每个循环把最大元素写在最前面，并按最大元素从小到大排列各个循环。这就是$w$的[标准形式]{.idx}。然后去掉括号。Foata 的**基本双射**是把$w \mapsto \hat{w}$对应到剩下的词$w$的映射@foata1970。

对于$w = 3612574$，循环是$1 \to 3 \to 1$、$5 \to 5$和$2 \to 6 \to 7 \to 4 \to 2$。标准形式是$(3 \; 1)(5)(7 \; 4 \; 2 \; 6)$，所以$\hat{w} = 3157426$，如@fig:pst-fundamental所示。

```go file=examples/D2/permstat/foata.go region=fundamental
for m := 1; m <= len(w); m++ {
    big := true // is m the largest element of its cycle?
    for j := w[m-1]; j != m; j = w[j-1] {
        if j > m {
            big = false
            break
        }
    }
    if big { // write the cycle of m, starting at m
        u = append(u, m)
        for j := w[m-1]; j != m; j = w[j-1] {
            u = append(u, j)
        }
    }
}
```

::: figure fig:pst-fundamental {fig=d2-pst-fundamental width=1.0}
基本双射作用于$w = 3612574$。左图：$w$的循环，已着色。右图：词$\hat{w} = 3157426$。它的记录 3、5 和 7 分别是各个循环的开头，每个记录前的一条竖线把词重新切成循环。
:::

::: theorem thm:pst-fundamental-bijection (基本双射) {lean="none: needs the standard cycle form, not in Mathlib"}
映射 $w \mapsto \hat{w}$是从 $S_n$ 到 $S_n$ 的双射。对于每一个 $w \in S_n$，
$$ \operatorname{cyc}(w) = \operatorname{rec}(\hat{w}), \qquad \operatorname{des}(\hat{w}) = |\{i : w_i < i\}| = \operatorname{exc}(w^{-1}) . $$ {#eq:pst-fundamental}
:::

::: proof
首先我们证明$\hat{w}$的记录是循环中的首字母。一个循环的首字母是该循环中最大的字母，且它大于前面各个循环中最大字母。因此它大于所有之前的字母，是一个记录。其他任何字母都小于其所在循环的首字母，而该首字母又在它之前出现，因此它不是记录。这证明了$\operatorname{cyc}(w) = \operatorname{rec}(\hat{w})$。

所以$w$可以从$u = \hat{w}$读出：在每个记录前把$u$切开，并把每一段读成一个循环。反过来，任取$u \in S_n$，在每个记录前切开。每一段都以它的记录开头，这个记录比该段的其他字母都大，因为再大的字母就会成为新的记录。各段的首字母递增。所以这些段恰好是一个排列$w$的标准形式，并且$\hat{w} = u$。这两个映射互为逆映射，所以$w \mapsto \hat{w}$是双射。

对于下降点，观察两个相邻元素 $a$、$b$ 与 $\hat{w}$。如果 $b$ 开始一个新的循环，则它是记录，因此 $a < b$ 是一个上升。此时 $a$ 是其循环的最后一个字母，所以 $w(a)$ 是该循环的第一个字母，即最大的那个，且为 $w(a) \ge a$。若 $a$ 和 $b$ 在同一个循环中，则 $b = w(a)$，因此 $a > b$ 当且仅当 $w(a) < a$。$\hat{w}$ 的最后一个字母是其循环的最后一个字母，因此再次有 $w(a) \ge a$。所以，$\hat{w}$ 的下降点对应于字母 $a$ 满足 $w(a) < a$，一一对应。最后一式已在上文证明。
:::

::: corollary cor:pst-exc-eulerian (超数与记录) {lean="none: rests on the fundamental bijection"}
对于$1 \le k \le n$，具有$\operatorname{exc}(w) = k - 1$的$w \in S_n$的个数是欧拉数$A(n, k)$。具有$\operatorname{rec}(w) = k$的$w \in S_n$的个数是斯特林数$c(n, k)$。
:::

::: proof
映射$w \mapsto w^{-1}$和$w \mapsto \hat{w}$都是$S_n$的双射。由@eq:pst-fundamental可知，满足$\operatorname{exc}(w) = k - 1$的$w$的个数，等于有$k - 1$个亏位的$v = w^{-1}$的个数，也就等于满足$\operatorname{des}(u) = k - 1$的$u = \hat{v}$的个数。这等于$A(n, k)$。第二个结论由$\operatorname{cyc}(w) = \operatorname{rec}(\hat{w})$和@def:stirling-first得到。
:::

这个双射再次证明了@ex:pst-records，现在借助一个映射。具有欧拉分布的统计量，例如$\operatorname{des}$和$\operatorname{exc}$，被称为[Eulerian statistics]{.idx}。测试`TestFundamental`检验了@eq:pst-fundamental以及$n \le 8$的逆映射，而`TestEulerian`检验了$\operatorname{exc}$在$n \le 9$上的欧拉性。

这个双射同时保持两个数。由@eq:pst-fundamental可知，它把由$\operatorname{cyc}(w)$与$w$的亏位个数组成的数对，对应到数对$\operatorname{rec}(\hat{w})$、$\operatorname{des}(\hat{w})$。所以这两个数对在$S_n$上有相同的联合分布。如果只用生成函数分别证明每个统计量，就看不出这一点。

::: check chk:pst-fundamental-bijection
1. 求$w = 2431$的$\hat{w}$，并检查@eq:pst-fundamental。
2. 哪个排列$w$满足$\hat{w} = 21534$？
:::
