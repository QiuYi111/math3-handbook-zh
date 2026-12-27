---
title: 上下交替排列
---

此前的构造把各部分并排放置，标签之间没有关联。有些带标签的对象会在最大的标签处分开，它两边各部分的标签都必须更小。上下交替排列就是典型的例子。它的级数是$\sec x + \tan x$。一个三角形数表，即“回旋”数表，只用加法就能算出这些数。

## 上升与下降

::: definition def:lbl-alternating (上下交替排列)
一个排列$w = w_1 w_2 \cdots w_n$在一线表示法中是$[n]$的**交替排列**，或上-下排列，如果
$$ w_1 < w_2 > w_3 < w_4 > \cdots , $$
使得$w_i < w_{i+1}$当$i$为奇数时，且$w_i > w_{i+1}$当$i$为偶数时。**欧拉锯齿数**$E_n$是长度为$[n]$的交替排列的个数，其中$E_0 = E_1 = 1$。
:::

::: lean def:lbl-alternating
:::

如果$w_1 > w_2 < w_3 > \cdots$，就称这个排列为下-上排列。映射$w_i \mapsto n + 1 - w_i$把上-下排列变成下-上排列，所以每种各有$E_n$个。当$n \ge 2$时，没有排列同时属于这两种。最初的几个值是
$$ E_0, \dots, E_{10} = 1, \ 1, \ 1, \ 2, \ 5, \ 16, \ 61, \ 272, \ 1385, \ 7936, \ 50521 . $$
@fig:lbl-alternating画出$[5]$的16个交替排列。

::: figure fig:lbl-alternating {fig=d2-lbl-alternating width=1.0}
$[5]$的16个上下交替排列，每个都画成穿过点$(i, w_i)$的锯齿折线。每条折线先上升，再下降，再上升，再下降。它们按最大项5的位置着色，5在第2位或第4位。
:::

## 在最大标签处分开

::: lemma lem:lbl-zigzag-recurrence (锯齿递推式) {lean="none: needs a bijection on alternating permutations, long"}
对于$n \ge 1$，
$$ 2 E_{n+1} = \sum_{k=0}^{n} \binom{n}{k} E_k \, E_{n-k} . $$ {#eq:lbl-zigzag-recurrence}
:::

::: proof
数一数$[n + 1]$中上-下或下-上的排列。当$n \ge 1$时，两类不相交，所以共有$2 E_{n+1}$个。把这样的排列写成$w = u \, (n + 1) \, v$，其中$u$有$k$项，$v$有$n - k$项。

因为$n + 1$是最大项，所以它是一个峰：$u_k < n + 1 > v_1$。在这处下降之后，从左到右读$v$。它必须先上升、再下降，如此交替，所以$v$是上-下型的词：$v_1 < v_2 > v_3 < \cdots$。在上升$u_k < n + 1$之后，从右到左读$u$。它必须从$u_k$上升到$u_{k-1}$，再下降，如此交替，所以$u$的逆序是上-下型。反过来，如果$v$和$u$的逆序都是上-下型，那么$w$是上下交替的。

从$u$的$k$个项中选出这些项，有$\binom{n}{k}$种选法。重新标号后，在这组元素上，$u$有$E_k$种选法，其余元素上，$v$有$E_{n-k}$种选法。对$k$求和。
:::

这个证明在最大标签处分开，并构造一棵[递减二叉树]{.idx}：$n + 1$是根，对$u$和$v$做同样的分开，就得到两棵子树。@exr:lbl-andre把这种分开变成与这些树的一一对应。

## 级数 $\sec x + \tan x$

我们使用余弦和正弦的形式级数，
$$ \cos x = \sum_{m \ge 0} (-1)^m \frac{x^{2m}}{(2m)!} , \qquad \sin x = \sum_{m \ge 0} (-1)^m \frac{x^{2m+1}}{(2m+1)!} , $$
以及级数$\sec x = 1/\cos x$和$\tan x = \sin x/\cos x$，它们存在，因为$\cos x$的常数项是1。逐项求导，得$(\sin x)' = \cos x$和$(\cos x)' = -\sin x$。所以$(\cos^2 x + \sin^2 x)' = 0$，且$\cos^2 x + \sin^2 x = 1$，因为导数为0的级数是它的常数项。在N1中，这些级数就是同名的函数。

::: theorem thm:lbl-andre (安德烈定理) {lean="none: rests on the zigzag recurrence and the series of `sec` and `tan`"}
欧拉锯齿数的指数生成函数是
$$ \sum_{n \ge 0} E_n \frac{x^n}{n!} = \sec x + \tan x . $$ {#eq:lbl-andre}
所以$E_{2m}$等于$(2m)!$乘以$x^{2m}$在$\sec x$中的系数，且$E_{2m+1}$等于$(2m+1)!$乘以$x^{2m+1}$在$\tan x$中的系数。
:::

::: proof
令$Y(x) = \sum_n E_n x^n/n!$。$x^n/n!$在$Y'$中的系数是$E_{n+1}$，在$Y^2$中的系数是$\sum_k \binom{n}{k} E_k E_{n-k}$。所以由@thm:lbl-product，@eq:lbl-zigzag-recurrence说明$2Y'$和$Y^2$在$n \ge 1$的项上一致。当$n = 0$时，$2E_1 = 2$和$E_0^2 = 1$。所以
$$ 2 Y' = 1 + Y^2 , \qquad Y(0) = 1 . $$
左边$x^n$的系数是$2 (n + 1) y_{n+1}$，右边的系数只依赖$y_0, \dots, y_n$。所以这个方程和$y_0 = 1$确定了所有系数，并且只有一个级数满足它们。

设 $Z = \sec x + \tan x = (1 + \sin x)/\cos x$。由商的运算法则及 $\cos^2 x + \sin^2 x = 1$，
$$ Z' = \frac{\cos^2 x + (1 + \sin x) \sin x}{\cos^2 x} = \frac{1 + \sin x}{\cos^2 x} , \qquad 1 + Z^2 = \frac{\cos^2 x + (1 + \sin x)^2}{\cos^2 x} = \frac{2 + 2 \sin x}{\cos^2 x} . $$
所以$2Z' = 1 + Z^2$，结合$Z(0) = 1$，以及$Y = Z$。级数$\sec x$仅包含偶次幂，因为$\cos x$包含偶次幂，而$\tan x$仅包含奇次幂。这证明了最后的结论。
:::

$E_{2m}$是[正割数]{.idx}$1, 1, 5, 61, 1385$，$E_{2m+1}$是[正切数]{.idx}$1, 2, 16, 272, 7936$。在`examples/D2/labelled`中，函数`ZigzagSeries`在有理数上把$1 + \sin x$除以$\cos x$，它的系数乘以$n!$就是上面的值。

## 牛耕式行进

这个级数需要做除法。一个只用加法的三角形得到同样的数，它按首项把$E_n$分开。

::: proposition prop:lbl-boustrophedon (牛耕式行进) {lean="none: a long bijection"}
对于$0 \le k \le n$，令$T(n, k)$为$[n + 1]$的下-上排列中首项等于$k + 1$的个数。那么$T(0, 0) = 1$，当$n \ge 1$时$T(n, 0) = 0$，并且
$$ T(n, k) = T(n, k - 1) + T(n - 1, n - k) \qquad (1 \le k \le n) . $$ {#eq:lbl-boustrophedon}
此外 $T(n, n) = E_n$ 和 $\sum_{k} T(n, k) = E_{n+1}$。
:::

::: proof
对于$n \ge 1$，下-上排列以下降开头，所以不能以1开头，且$T(n, 0) = 0$。

令$1 \le k \le n$，并令$w$是满足$w_1 = k + 1$的下-上排列。先设$w_2 \ne k$。在$w$中把值$k$和$k + 1$交换。它们之间没有别的值，并且它们不相邻，所以每一对相邻元素的比较关系都不变。结果仍是下-上排列，且以$k$开头。每个满足$w'_1 = k$的下-上排列$w'$都以这种方式恰好出现一次，因为$w'_2 < k$，所以$w'_2 \ne k + 1$。这给出项$T(n, k - 1)$。

现在令$w_2 = k$。删去$w_1$。剩下的是$[n + 1] \setminus \{k + 1\}$上的上-下排列，以$k$开头。把大于$k + 1$的每个值减1。这得到$[n]$的一个上-下排列，以$k$开头。应用$w_i \mapsto n + 1 - w_i$，得到$[n]$的一个下-上排列，以$n + 1 - k$开头。每一步都可逆，所以这样的排列有$T(n - 1, n - k)$个。

最后，$[n + 1]$中以$n + 1$开头的下-上排列是$n + 1$后接$[n]$的一个上-下排列，所以$T(n, n) = E_n$。对$k$求和，数的是$[n + 1]$的全部下-上排列，共有$E_{n+1}$个。
:::

在@eq:lbl-boustrophedon中，第$n$行从左到右构造，每一步加上第$n - 1$行中从右到左读到的一项。所以这些行像[回旋书写]{.idx}那样读，这是古人一行从左向右、一行从右向左交替书写的方式，如@fig:lbl-boustrophedon所示。

::: figure fig:lbl-boustrophedon {fig=d2-lbl-boustrophedon width=0.85}
$n \le 6$的回旋三角形。偶数行从左到右写，奇数行从右到左写。除第一行外，每行都以0开头；除首项外，每一项等于它所在行前一项，加上同侧上方的那一项。箭头表示各项的先后，每行最后一项（着色标出）是$E_n$。
:::

::: algorithm alg:lbl-boustrophedon (牛耕式行进)
1. 输入：一个数$N \ge 1$
2. $T(0, 0) \gets 1$
3. 对于$n = 1, \dots, N$：
4. | $T(n, 0) \gets 0$
5. | 兰兰：$k = 1, \dots, n$: $T(n, k) \gets T(n, k - 1) + T(n - 1, n - k)$
6. 对$n = 0, \dots, N$返回$E_n = T(n, n)$
:::

该算法约需$N^2/2$次加法，无需乘法和除法。在`examples/D2/labelled`中，每行代表一个新的切片，且上一行是逆序读取的：

```go file=examples/D2/labelled/labelled.go region=boustrophedon
for n := 1; n < size; n++ {
    row := zeros(n + 1) // row[0] = T(n, 0) = 0
    for k := 1; k <= n; k++ {
        row[k].Add(row[k-1], prev[n-k]) // read the row above backwards
    }
    e[n].Set(row[n])
    prev = row
}
```

该测试将结果与$\sec x + \tan x$中的$n \le 12$的系数进行对比，并与$n \le 8$的所有排列组合进行对比。

::: check chk:lbl-alternating
1. 列出 $[4]$ 的五个交错排列。
2. 用@eq:lbl-zigzag-recurrence，取$n = 4$，由$E_0, \dots, E_4$计算$E_5$。
3. 写出回旋三角形的第4行和第5行，并读出$E_4$、$E_5$和$E_6$。
:::
