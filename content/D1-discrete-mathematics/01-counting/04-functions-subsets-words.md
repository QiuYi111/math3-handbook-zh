---
title: 函数、子集与单词
---

自行车锁有三个轮盘，每个轮盘上的数字是 0 到 9。一个锁的设定是一组三位数字，例如 0 4 7，根据乘法原理，共有 $10^3 = 1000$ 种设定。数字可以重复，且顺序重要：0 4 7 和 7 4 0 打开的是不同的锁。这类列表在计数中随处可见，因此有了专门的名称。

::: definition def:word (词)
设$A$是一个有限集合，称为[字母表]{.idx}，设$k \ge 0$是一个整数。字母表$A$上的一个长度为$k$的**词**，是由$(a_1, a_2, \dots, a_k)$个$A$中的元素组成的列表，记作$a_1a_2 \cdots a_k$。所有这样的词组成的集合记作$A^k$。当$k = 0$时，只有一个词，称为[空词]{.idx}。
:::

::: lean def:word
:::

锁的设置就是$\{0, 1, \dots, 9\}$上长度为3的词。长度为3的[二进制词]{.idx}是$\{0, 1\}$上的词：000，001，010，011，100，101，110，111。一条DNA链是$\{\mathrm{A}, \mathrm{C}, \mathrm{G}, \mathrm{T}\}$上的词。一个反例：集合$\{0, 4, 7\}$不是词，因为它没有顺序，而且$\{0, 4, 7\} = \{7, 4, 0\}$。

词$a_1 \cdots a_k$和从$[k]$到$A$的函数是同一回事，也就是函数$i \mapsto a_i$；F1第五章也是这样理解序列的。所以，数词是数函数的一种情形。

## 数函数

@fig:function-arrows画出了从$\{1, 2\}$到$\{a, b, c\}$的所有函数。每个函数都把1送到某处，把2送到某处。可以把函数写成词$f(1)f(2)$。这九个词$aa, ab, \dots, cc$就是$\{a, b, c\}$上所有长度为2的词，共有$3 \cdot 3 = 9$个。

::: figure fig:function-arrows {fig=d1-function-arrows width=0.95}
从$\{1, 2\}$到$\{a, b, c\}$的九个函数，每个都用它的词$f(1)f(2)$来命名。元素1有三个去处；对每一个去处，元素2也有三个去处。
:::

::: theorem thm:count-functions (数函数)
设$A$和$B$为有限集合，其元素个数分别为$\lvert A \rvert = m$和$\lvert B \rvert = n$。从$A$到$B$的所有函数构成的集合$B^A$有$n^m$个元素。特别地，$\lvert A^k \rvert = \lvert A \rvert^k$。
:::

::: proof
列出 $A$ 的元素作为 $a_1, \dots, a_m$。一个函数 $f \colon A \to B$ 给出列表 $(f(a_1), \dots, f(a_m))$，每个来自 $B$ 的元素列表 $(b_1, \dots, b_m)$ 都恰好对应一个函数，即具有 $f(a_i) = b_i$ 的函数。因此，$f \mapsto (f(a_1), \dots, f(a_m))$ 是从 $B^A$ 到长度为 $m$ 的 $B$ 上列表的双射。这样的列表中每个位置有 $n$ 种选择，无论其他位置如何，因此根据乘积法则（@thm:product-rule）可得共有 $n^m$ 个列表。@prop:cnt-same-size 给出 $\lvert B^A \rvert = n^m$。长度为 $k$ 的 $A$ 上的词是 $[k]$ 到 $A$ 的函数，因此有 $\lvert A^k \rvert = \lvert A \rvert^k$ 个。
:::

::: lean thm:count-functions
:::

这个定理说明了记法$B^A$的含义：它的大小是$\lvert B \rvert^{\lvert A \rvert}$。注意方向：底数是目标集合的大小。从3个元素的集合到4个元素的集合的函数，要做3次选择，每次有4种选项，所以这样的函数有$4^3 = 64$个；反过来，函数有$3^4 = 81$个。

这些简单情形也遵循同一条规则。如果$A = \varnothing$，那么从$A$到$B$恰好有一个函数，即空函数，并且$n^0 = 1$。如果$A$不是空集，并且$B = \varnothing$，那么没有任何函数，并且对$m \ge 1$有$0^m = 0$。情形$A = B = \varnothing$有一个函数，这就是为什么计数时要取$0^0 = 1$。

## 数子集

每个子集$S$对一个集合$A$中的每个元素回答一个“是”或“否”的问题：它是否在$S$中？“是”记为1，“否”记为0。对于$A = [3]$，子集$\{1, 3\}$变成单词101，空集变成000。@fig:subsets-bits列出了$[3]$的所有八个子集及其对应的单词。

::: figure fig:subsets-bits {fig=d1-subsets-bits width=0.7}
$\{1, 2, 3\}$的八个子集及其二进制词。词的第$i$位是1（格子填满），当且仅当$i$在子集中。各行按二进制数0到7的顺序排列，从右往左读，也就是按@alg:enumerate-subsets的顺序。
:::

“在$S$中记1，不在记0”这条规则就是$S$的[指示函数]{.idx}：函数$\chi_S \colon A \to \{0, 1\}$，对$x \in S$取$\chi_S(x) = 1$，对$x \notin S$取$\chi_S(x) = 0$。

::: theorem thm:count-subsets (数子集)
设$A$是一个含有$n$个元素的有限集合。它的幂集$\mathcal{P}(A)$有$2^n$个元素。
:::

::: proof
映射$S \mapsto \chi_S$把$A$的每个子集对应到一个从$A$到$\{0, 1\}$的函数。这是一个双射。它的逆映射把函数$g \colon A \to \{0, 1\}$对应到子集$\{x \in A : g(x) = 1\}$，两个映射互为逆运算：$\chi_S$的子集是$S$，$\{x : g(x) = 1\}$的指示函数是$g$。由@thm:count-functions可知，从$A$到$\{0, 1\}$有$2^n$个函数，再由@prop:cnt-same-size可得$\lvert \mathcal{P}(A) \rvert = 2^n$。
:::

::: lean thm:count-subsets
:::

子集的条件常常变成词中固定的位置。包含1但不包含2的$[10]$的子集，对应的词以10开头。其余8位可以任意取，所以这样的子集有$2^8 = 256$个。

## 用程序把它们列出来

@thm:count-subsets的证明也是列出子集的一种方法。依次取从0到$2^n - 1$的每个数，用二进制写出：第$i$位表示元素$i + 1$是否在子集中。

::: algorithm alg:enumerate-subsets ($[n]$的所有子集)
1. 对从0到$2^n - 1$的每个整数$\mathit{mask}$：
2. $\quad S \gets \varnothing$
3. $\quad$对于$i$从0到$n - 1$：如果$\mathit{mask}$的第$i$位是1，则将$i + 1$加到$S$
4. $\quad$输出 $S$
:::

::: lean alg:enumerate-subsets
:::

```go file=examples/D1/enumerate/enumerate.go region=subsets
for mask := 0; mask < 1<<n; mask++ {
    s := []int{}
    for i := 0; i < n; i++ {
        if mask&(1<<i) != 0 { // bit i stands for the element i + 1
            s = append(s, i+1)
        }
    }
    all = append(all, s)
}
```

对于有$m$个字母的字母表上的词，可以想象一个有$k$个轮子的里程表。每走一步，最右边的轮子转动一个字母。当某个轮子转过最后一个字母，它就转回第一个字母，它左边的轮子前进一个字母。当所有轮子同时转回第一个字母时，就转完了整个列表。

::: algorithm alg:cnt-enumerate-words (长度为$k$的所有词)
1. 把$k$个轮子都调到第一个字母
2. 重复：
3. $\quad$输出轮子上的词
4. $\quad$从右往左：把每个显示最后一个字母的轮子转回第一个字母
5. $\quad$如果没有轮子了，就停止；否则把下一个轮子前进一个字母
:::

::: lean alg:cnt-enumerate-words
:::

```go file=examples/D1/enumerate/enumerate.go region=words
for {
    for i, j := range idx {
        w[i] = alphabet[j]
    }
    all = append(all, string(w))
    i := k - 1
    for i >= 0 && idx[i] == m-1 {
        idx[i] = 0 // this wheel turns over to the first letter
        i--
    }
    if i < 0 {
        return all // every wheel turned over: the list is complete
    }
    idx[i]++
}
```

`examples/D1/enumerate/`中的测试检查了小规模情况下的$2^n$和$m^k$，并验证没有子集或单词重复出现。所有子集的列表仅在$n$较小时才可行：当$n = 30$时，其数量超过$10^9$，而当$n = 300$时，数量$2^{300}$大于$10^{90}$。计数是无需列出所有对象即可知道其数量的方法。

::: pitfall pit:cnt-direction (底数和指数)
从$A$到$B$的函数个数是$\lvert B \rvert^{\lvert A \rvert}$。一个快速测试可以发现交换情况：如果$\lvert A \rvert = 1$，则该函数是$B$中一个元素的选择，因此计数应为$\lvert B \rvert$。
:::

::: pitfall pit:cnt-set-or-word (集合与单词)
子集$\{1, 2\}$与子集$\{2, 1\}$相等，但单词“12”与“21”不同。长度为2的$[3]$上的单词共有9个，$[3]$的2元子集有3个。计数前，需判断顺序和重复是否重要。
:::

::: check chk:cnt-functions
1. 从一个包含3个元素的集合到一个包含4个元素的集合有多少个函数？从一个包含4个元素的集合到一个包含3个元素的集合有多少个函数？
2. 包含既不含 1 也不含 6 的 $[6]$ 的子集有多少个？
3. 长度为5、元素来自$\{a, b, c\}$且以$a$开头和结尾的词有多少个？
:::
