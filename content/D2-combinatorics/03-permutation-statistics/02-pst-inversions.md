---
title: 逆序与莱默码
---

逆序是指一对位置颠倒的元素。A1 根据排列的逆序数的奇偶性来定义它的符号，D1 通过计数逆序来衡量插入排序的工作量。本节研究这些逆序数的分布。一种为每个位置分配一位数字的编码把计数转化为乘积，这个乘积就是生成多项式。

## 逆序

::: definition def:pst-inversion (逆序)
排列 $w = w_1 \cdots w_n$ 的一个**逆序**是指一对位置 $(i, j)$，满足 $i < j$ 且 $w_i > w_j$。用 $\operatorname{inv}(w)$ 表示 $w$ 的逆序数。
:::

::: lean def:pst-inversion
:::

恒等排列没有逆序。排列 $n (n - 1) \cdots 1$ 的每一对 $\binom{n}{2}$ 都是逆序，它也是唯一有这么多逆序的排列。@fig:pst-inversion-diagram 给出了 $w = 35142$ 的逆序的两种图示。在 $w$ 的散点图中，每个逆序是一对左边的点较高的点。在从位置到值的线段图中，每个逆序都是一次交叉，如 A1（@def:permutation-sign）所示。

::: figure fig:pst-inversion-diagram {fig=d2-pst-inversion-diagram width=1.0}
$w = 35142$ 的六个逆序，已用颜色标出。左图：点 $(i, w_i)$；每个逆序是一条从左向右下降的线段。右图：从位置 $i$ 到值 $w_i$ 的线段；两条线段交叉，当且仅当它们的位置构成一个逆序。
:::

A1 定义了 $\operatorname{sgn} w = (-1)^{\operatorname{inv}(w)}$。D1 第八章把 $w$ 写成循环的乘积。下面的命题把这两种看法联系起来。

::: proposition prop:pst-sign-inversions (由逆序和循环确定的符号)
对于每一个$w \in S_n$，
$$ \operatorname{sgn} w = (-1)^{\operatorname{inv}(w)} = (-1)^{n - \operatorname{cyc}(w)} . $$ {#eq:pst-sign}
:::

::: proof
第一个等式是 A1 中的定义。对于第二个等式，设 $w'$ 为将 $w$ 中位置 $a$ 和 $b$ 的元素互换后得到的排列，于是 $w' = w \circ (a \; b)$。由 @lem:sign-exchange 得 $(-1)^{\operatorname{inv}(w')} = -(-1)^{\operatorname{inv}(w)}$。我们证明 $\operatorname{cyc}(w') = \operatorname{cyc}(w) \pm 1$。

若 $a$ 和 $b$ 在 $w$ 的同一个循环中，把这个循环写成 $(a \; x_1 \cdots x_r \; b \; y_1 \cdots y_s)$。则 $w'(a) = w(b) = y_1$，$w'(b) = w(a) = x_1$，并且 $w'$ 在其他位置与 $w$ 相同。因此 $w'$ 用一个循环 $(a \; y_1 \cdots y_s)$ 和另一个循环 $(b \; x_1 \cdots x_r)$ 取代了原来的一个循环。若 $a$ 和 $b$ 在不同的循环中，把同样的计算倒过来进行，就把它们合并成一个循环。两种情况下，$(-1)^{n - \operatorname{cyc}}$ 都改变符号。

任何 $w$ 都可以由恒等排列经过若干次交换两个元素得到，例如通过排序。第二个等式两边在恒等排列处都等于 1，并且每次交换时都改变符号。因此它们对所有 $w$ 都成立。
:::

::: lean prop:pst-sign-inversions
:::

这个命题说明，$w$ 的符号由 $n$ 减去循环数的奇偶性决定，所以长度为 $\ell$ 的循环贡献 $(-1)^{\ell - 1}$。对于 $w = 35142$，循环是 $(1 \; 3)(2 \; 5)(4)$，并且 $5 - 3 = 2$ 和 $\operatorname{inv}(w) = 6$ 都是偶数。

## 勒梅尔码

::: definition def:pst-lehmer-code (勒梅尔码)
$w \in S_n$的**Lehmer 码**是序列$L(w) = (c_1, \dots, c_n)$，其中$c_i$是满足$w_j < w_i$的位置$j > i$的个数。
:::

::: lean def:pst-lehmer-code
:::

所以 $c_i$ 计算左端在位置 $i$ 的逆序数，并且
$$ \operatorname{inv}(w) = c_1 + c_2 + \dots + c_n . $$ {#eq:pst-inv-code}
$i$ 之后还有 $n - i$ 个位置，所以 $0 \le c_i \le n - i$。对于 $w = 35142$，编码是 $(2, 3, 0, 1, 0)$：3 之后比它小的元素是 1 和 2，5 之后是 1、4 和 2，依此类推。

::: proposition prop:pst-lehmer-bijection (勒梅尔码是一种双射) {lean="none: no Lehmer code in Mathlib; injectivity is a long proof"}
映射 $w \mapsto L(w)$ 是从 $S_n$ 到满足 $0 \le c_i \le n - i$ 的整数序列 $(c_1, \dots, c_n)$ 的集合的双射。
:::

::: proof
两个集合都有 $n!$ 个元素，因为 $c_i$ 有 $n - i + 1$ 种选择。因此只需从 $c = L(w)$ 恢复出 $w$。元素 $w_i, w_{i+1}, \dots, w_n$ 是 $w_1, \dots, w_{i-1}$ 没有用到的值。其中恰好有 $c_i$ 个小于 $w_i$，也就是出现在位置 $i$ 之后的那些值。所以 $w_i$ 是恰好有 $c_i$ 个更小的未使用值的那个值，并且 $c$ 决定了 $w_1$，再决定 $w_2$，依此类推。
:::

证明本身就是一个算法。@fig:pst-lehmer 用 $c = (2, 3, 0, 1, 0)$ 演示了这个算法。

::: algorithm alg:pst-lehmer (由莱勒码确定排列)
1. 一个序列 $(c_1, \dots, c_n)$ 有 $0 \le c_i \le n - i$
2. $F \leftarrow (1, 2, \dots, n)$，即按递增顺序排列的可用值
3. 对于$i = 1, 2, \dots, n$：
4. | $w_i \leftarrow$ 取 $F$ 中第 $c_i + 1$ 个元素
5. | 从 $F$ 中移除 $w_i$
6. 返回 $w_1 \cdots w_n$
:::

```go file=examples/D2/permstat/permstat.go region=lehmer
free := make([]int, n) // the values not used yet, in increasing order
for i := range free {
    free[i] = i + 1
}
w := make([]int, n)
for i, ci := range c {
    w[i] = free[ci] // the value with ci smaller free values
    free = append(free[:ci], free[ci+1:]...)
}
```

::: figure fig:pst-lehmer {fig=d2-pst-lehmer width=0.95}
解码勒默码 $(2, 3, 0, 1, 0)$。第 $i$ 行显示可用值；彩色框左侧有 $c_i$ 个可用值，它变为 $w_i$。结果是 $w = 35142$。
:::

编码也保持顺序。如果 $w$ 在字典序中排在 $v$ 之前，那么 $L(w)$ 也排在 $L(v)$ 之前。事实上，$w$ 和 $v$ 第一次不同的位置，正是它们的编码第一次不同的位置，而那里较小的元素有更少的更小的可用值。因此 $w$ 在 $S_n$ 的字典序列表中的序号（从 0 开始计数）是
$$ c_1 (n - 1)! + c_2 (n - 2)! + \dots + c_{n-1} 1! , $$
这把序号用 [阶乘数制]{.idx} 写出。测试 `TestLehmer` 检验双射 @eq:pst-inv-code，并在 $n \le 7$ 中检验顺序。

## 生成多项式

::: theorem thm:pst-inversion-gf (逆序多项式）{lean="none: 需要 `Perm (Fin n` 上的插入双射)`"}
对于每一个$n \ge 1$，
$$ \sum_{w \in S_n} q^{\operatorname{inv}(w)} = (1)(1 + q)(1 + q + q^2) \cdots (1 + q + \dots + q^{n-1}) . $$ {#eq:pst-inversion-gf}
:::

::: proof
由@eq:pst-inv-code和@prop:pst-lehmer-bijection可知，
$$ \sum_{w \in S_n} q^{\operatorname{inv}(w)} = \sum_{c_1 = 0}^{n-1} \sum_{c_2 = 0}^{n-2} \cdots \sum_{c_n = 0}^{0} q^{c_1 + c_2 + \dots + c_n} = \prod_{i=1}^{n} \bigl(1 + q + \dots + q^{n-i}\bigr) . $$
第 $i$ 个因式有 $n - i + 1$ 项。从 $i = n$ 到 $i = 1$ 读取这些因式，就是 @eq:pst-inversion-gf 中的各个因式。
:::

对于 $n = 4$，乘积是 $(1 + q)(1 + q + q^2)(1 + q + q^2 + q^3) = 1 + 3q + 5q^2 + 6q^3 + 5q^4 + 3q^5 + q^6$，即 @fig:pst-opening 的各行大小。这个多项式是对称的：$q^k$ 与 $q^{\binom{n}{2} - k}$ 的系数相同。映射 $w \mapsto w_n \cdots w_1$ 说明了这一点，因为它把每一对顺序正确的元素变成一对顺序颠倒的元素。测试 `TestInversionAndMajor` 在 $n \le 9$ 中把乘积与遍历 $S_n$ 得到的计数进行比较。

## 冒泡排序

冒泡排序反复遍历列表，每当两个相邻元素顺序错误时就进行交换。@fig:pst-bubble-sort在$4132$中展示了这一过程。

```go file=examples/D2/permstat/permstat.go region=bubble
for pass := len(a) - 1; pass > 0; pass-- {
    for i := 0; i < pass; i++ {
        if a[i] > a[i+1] { // an inversion of neighbours
            a[i], a[i+1] = a[i+1], a[i]
            swaps++
        }
    }
}
```

::: figure fig:pst-bubble-sort {fig=d2-pst-bubble-sort width=1.0}
对 $4132$ 进行冒泡排序，用高度为 $w_i$ 的条形表示。彩色条形接下来互换位置。每次交换消去一个逆序，所以共有 $\operatorname{inv}(4132) = 4$ 次交换。
:::

交换两个相邻元素 $w_i > w_{i+1}$ 会消去逆序 $(i, i + 1)$，不改变其他任何一对位置，正如 @lem:sign-exchange 的证明中那样。所以冒泡排序恰好交换 $\operatorname{inv}(w)$ 次，与 @prop:asy-insertion-cost 中插入排序的移动次数相同。只交换相邻元素的方法不可能做得更好，因为每次这样的交换使 $\operatorname{inv}$ 改变 1。所以 $\operatorname{inv}(w)$ 是把 $w$ 排好序所需的相邻元素交换的最少次数。用群论的语言说，这就是 $w$ 写成相邻对换 $(i \; i + 1)$ 的乘积时所需的最少个数。

::: check chk:pst-inversions
1. 求 $w = 2413$ 的莱默码，并验证 @eq:pst-inv-code。
2. $[5]$ 的哪个排列的莱勒码是 $(4, 0, 2, 0, 0)$？它有多少个逆序？
3. 对 $w = 2413$ 验证 @eq:pst-sign：数出它的循环数。
:::
