---
title: 子序列与比对
---

## 递增子列

D1 第 4 章把元素发到若干堆中，以求出$a_1, \dots, a_n$的一个最长递增子序列，共用了$O(n \log n)$步（@alg:patience-sorting，@prop:patience-sorting）。下面是这个问题的普通动态规划解法，然后再次用这些堆作为同一问题的更好的表格。

设$\ell(j)$为以$a_j$结尾的最长递增子序列的长度。这样的子序列要么只由一项$a_j$组成，要么是一个以某个$a_i$结尾的最长递增子序列再接上$a_j$；这个子序列满足$i < j$和$a_i < a_j$。所以
$$
\ell(j) = 1 + \max\{\ell(i) : i < j,\ a_i < a_j\},
$$
空集的最大值取为0，答案是$\max_j \ell(j)$。子问题$j$有$j - 1$条弧，所以根据@prop:dyp-memo-cost，代价为$O(n^2)$。例如，对于$3, 1, 4, 1, 5, 9, 2, 6, 5, 3$，各值为$1, 1, 2, 1, 3, 4, 2, 4, 3, 3$，答案是4，对应的子序列是$1, 4, 5, 6$。

```go file=examples/D12/dynprog/sequences.go region=lis
l := make([]int, len(a)) // l[j] is the longest increasing subsequence that ends at a[j]
for j := range a {
    l[j] = 1
    for i := 0; i < j; i++ {
        if a[i] < a[j] {
            l[j] = max(l[j], l[i]+1)
        }
    }
    best = max(best, l[j])
}
```

::: algorithm alg:dyp-lis (用结束值表求最长递增子序列)
输入：一个数列$a_1, \dots, a_n$。

1. 设 $L = 0$
2. 对于$j = 1, \dots, n$：
3. $\quad$ 通过二分查找寻找满足 $1 \le k \le L$ 和 $T[k] \ge a_j$ 的最小 $k$，若不存在则设为 $k = L + 1$
4. $\quad$设$T[k] = a_j$；若$k = L + 1$，设$L = L + 1$
5. 返回 $L$
:::

数组$T$保存着@alg:patience-sorting的堆顶。下面的命题将其读作动态规划的表格。

::: proposition prop:dyp-lis-patience (堆顶就是最小末尾) {lean="none: this library has not stated patience sorting yet"}
在@alg:dyp-lis的第$j$步之后，对于每一个$k \le L$，项$T[k]$是$a_1, \dots, a_j$中长度为$k$的递增子序列的最小末项，且不存在长度为$L + 1$的递增子序列。因此$T[1] < T[2] < \dots < T[L]$，输出$L$即为最长递增子序列的长度。
:::

::: proof
记$E_j(k)$为$a_1, \dots, a_j$中长度为$k$的递增子序列的最小末项，若不存在则令$E_j(k) = \infty$。值$E_j(k)$随$k$严格递增：若长度$k + 1$的子序列以$e$结尾，则其前$k$项都小于$e$。

对$j$归纳，$j = 0$时无需证明。$a_1, \dots, a_j$的递增子序列要么不含$a_j$，要么以$a_j$结尾，且其余各项构成$a_1, \dots, a_{j-1}$的子序列，并以小于$a_j$的项结尾。因此，若$E_{j-1}(k-1) < a_j < E_{j-1}(k)$或$k = 1$且$a_j < E_{j-1}(1)$，则$E_j(k) = a_j$；其余情况为$E_j(k) = E_{j-1}(k)$。由于$E_{j-1}$递增，唯一可能改变的$k$是满足$E_{j-1}(k) \ge a_j$的最小$k$。这正是第3步中的$k$，第4步设$T[k] = a_j$。若$k = L + 1$，则$a_j$结束一个长度为$L + 1$的子序列，所以$L$加1。
:::

表格$\ell$为每个位置对应一个条目。表格$T$为每个长度对应一个条目，并仅保留该长度的最佳末端。这是信息相同但规模更小的子问题集合，而$T$的顺序支持二分查找。因此成本从$O(n^2)$降低到$O(n \log n)$。

## 最长公共子序列

一个序列$z$是另一个序列$x$的「子序列」，如果$z$是由删除$x$中的某些项而得到，且保持原有顺序。对于单词ALGEBRA和LIBRARY来说，LBRA既是它们的子序列。

::: definition def:dyp-lcs (最长公共子序列)
设$x = x_1 \cdots x_m$和$y = y_1 \cdots y_n$是字母表上的单词。$x$和$y$的一个**最长公共子序列**，是同时为$x$和$y$的子序列且长度最大的单词。用$\operatorname{lcs}(x, y)$表示其长度。
:::

::: lean def:dyp-lcs
:::

子问题是前缀对。设$x_{\le i} = x_1 \cdots x_i$，并设$c(i, j) = \operatorname{lcs}(x_{\le i}, y_{\le j})$。

::: theorem thm:dyp-lcs (公共子序列的递推关系)
对所有 $i, j \ge 0$, $c(i, 0) = c(0, j) = 0$。 对 $i, j \ge 1$，
$$
c(i, j) = \begin{cases} c(i - 1, j - 1) + 1 & \text{if } x_i = y_j, \\ \max\bigl(c(i - 1, j),\ c(i, j - 1)\bigr) & \text{if } x_i \ne y_j. \end{cases}
$$
:::

::: proof
空词仅包含空子序列，因此第一行成立。设$i, j \ge 1$，设$z = z_1 \cdots z_k$为$x_{\le i}$与$y_{\le j}$的一个最长公共子序列。

设 $x_i = y_j$。若 $z_k \ne x_i$，或 $z$ 为空，则 $z x_i$ 是更长的公共子序列，这与假设矛盾。因此 $z_k = x_i = y_j$。我们可以取 $x$ 第 $i$ 位和 $y$ 第 $j$ 位的项 $z_k$，因为两者都是最后一个字母。于是 $z_1 \cdots z_{k-1}$ 是 $x_{\le i-1}$ 和 $y_{\le j-1}$ 的公共子序列，所以 $k - 1 \le c(i-1, j-1)$。反过来，较短前缀的公共子序列后接 $x_i$，就是 $x_{\le i}$ 和 $y_{\le j}$ 的公共子序列。所以 $c(i, j) = c(i-1, j-1) + 1$。

设 $x_i \ne y_j$。$z$ 的末项不能同时用到 $x_i$ 和 $y_j$。若不用 $x_i$，则 $z$ 是 $x_{\le i-1}$ 和 $y_{\le j}$ 的公共子序列。若不用 $y_j$，则 $z$ 是 $x_{\le i}$ 和 $y_{\le j-1}$ 的公共子序列。因此 $k$ 至多等于最大值；而最大值至多为 $k$，因为较短前缀的公共子序列是 $x_{\le i}$ 和 $y_{\le j}$ 的公共子序列。
:::

::: lean thm:dyp-lcs
:::

::: algorithm alg:dyp-lcs (最长公共子序列)
输入：$x_1 \cdots x_m$和$y_1 \cdots y_n$。

1. 对所有 $i$ 和 $j$，令 $c(i, 0) = 0$ 和 $c(0, j) = 0$
2. 对于$i = 1, \dots, m$，对于$j = 1, \dots, n$：通过@thm:dyp-lcs计算$c(i, j)$。
3. 令 $i = m$、$j = n$、$z$ 为空；当 $i > 0$ 且 $j > 0$ 时重复以下步骤：
4. $\quad$若 $x_i = y_j$：把 $x_i$ 放到 $z$ 前面，并令 $i = i - 1$、$j = j - 1$
5. $\quad$否则，若 $c(i - 1, j) \ge c(i, j - 1)$：令 $i = i - 1$，否则令 $j = j - 1$
6. 返回 $z$
:::

表格有 $(m+1)(n+1)$ 个条目，每个条目最多用到另外三个，所以时间和空间都是 $O(mn)$。回溯最多走 $m + n$ 步。@fig:dyp-lcs-table 给出了 ALGEBRA 和 LIBRARY 的表格。

::: figure fig:dyp-lcs-table {fig=d12-dyp-lcs-table width=0.62}
$c(i, j)$ 表给出 ALGEBRA（行）和 LIBRARY（列）各前缀的值。阴影单元格是从右下角回溯的路径，路径上以强调色标出的匹配字母 L、B、R、A 拼成一个长度为 4 的最长公共子序列。
:::

```go file=examples/D12/dynprog/sequences.go region=lcs
c := make([][]int, m+1) // c[i][j] is the length for the prefixes x[:i] and y[:j]
for i := range c {
    c[i] = make([]int, n+1)
}
for i := 1; i <= m; i++ {
    for j := 1; j <= n; j++ {
        if x[i-1] == y[j-1] {
            c[i][j] = c[i-1][j-1] + 1
        } else {
            c[i][j] = max(c[i-1][j], c[i][j-1])
        }
    }
}
```

表格的每一行只用到上一行。所以两行就能在 $O(n)$ 空间中算出 $\operatorname{lcs}(x, y)$，但回溯时就没有表格可走了。希尔斯伯格找到了一种绕开的办法@hirschberg1975。他从上、下两端分别计算中间行，找出最优路径穿过中间行的位置，再对两半递归处理。时间仍是 $O(mn)$，空间降到 $O(m + n)$，并且直接输出子序列本身（@exr:dyp-hirschberg）。

## 编辑距离

拼写检查器在词典中查找与用户输入的词相近的词。一种衡量“相近”的方法，是统计改写单个字母的次数。*插入*是在词中加一个字母，*删除*是去掉一个字母，*替换*是把一个字母换成另一个字母。

这些改动在图上更容易数。把 $x$ 写在 $y$ 上方，逐字母对齐，在某些位置插入间隙符号 $-$，使两行长度相同，且没有一列同时含有两个间隙。这就是 $x$ 和 $y$ 的**序列比对**。一列 $(a, b)$ 中 $a \ne b$，是替换；一列 $(a, -)$ 是删除；一列 $(-, b)$ 是插入。比对的代价是两个元素不同的列数。

::: definition def:dyp-edit-distance (编辑距离)
两个词 $x$ 和 $y$ 的*编辑距离* $d(x, y)$，是 $x$ 和 $y$ 的比对的最小代价。
:::

::: lean def:dyp-edit-distance
:::

代价为 $k$ 的每种比对，都给出 $k$ 次改动，把 $x$ 变成 $y$。Wagner 和 Fischer 证明了反过来也成立：把 $x$ 变成 $y$ 所需的最少改动次数，等于比对的最小代价 [@wagner1974]。所以，$d(x, y)$ 就是把 $x$ 变成 $y$ 所需的最少插入、删除和替换次数。Levenshtein 就曾用这个距离来设计能纠正这类错误的编码 [@levenshtein1966]。例如 $d(\text{kitten}, \text{sitting}) = 3$：把 k 换成 s，把 e 换成 i，再插入 g。

::: theorem thm:dyp-edit-distance (编辑距离的递推关系)
设 $d(i, j) = d(x_{\le i}, y_{\le j})$。则 $d(i, 0) = i$，$d(0, j) = j$，且对 $i, j \ge 1$，
$$
d(i, j) = \min\bigl(d(i - 1, j) + 1,\ d(i, j - 1) + 1,\ d(i - 1, j - 1) + [x_i \ne y_j]\bigr),
$$
其中$[x_i \ne y_j]$在字母不同时为1，相同时为0。
:::

::: proof
把 $x_{\le i}$ 与空词对齐，有 $i$ 列 $(a, -)$，所以 $d(i, 0) = i$；同理 $d(0, j) = j$。设 $i, j \ge 1$。把 $x_{\le i}$ 与 $y_{\le j}$ 对齐，最后一列是 $(x_i, -)$、$(-, y_j)$ 或 $(x_i, y_j)$。去掉最后一列后，剩下的是 $x_{\le i-1}$ 与 $y_{\le j}$、$x_{\le i}$ 与 $y_{\le j-1}$，或 $x_{\le i-1}$ 与 $y_{\le j-1}$ 的比对。最后一列的代价是 1、1 或 $[x_i \ne y_j]$。所以最优比对的代价至少是最小值。反过来，这三种情况中的每一种，配上较小前缀的最优比对，都能得到 $x_{\le i}$ 与 $y_{\le j}$ 的比对，代价就是该值。所以 $d(i, j)$ 至多是最小值。
:::

::: lean thm:dyp-edit-distance
:::

::: algorithm alg:dyp-edit-distance (编辑距离)
输入：$x_1 \cdots x_m$和$y_1 \cdots y_n$。

1. 设$d(i, 0) = i$等于$i = 0, \dots, m$，并将$d(0, j) = j$设为$j = 0, \dots, n$。
2. 对 $i = 1, \dots, m$，对 $j = 1, \dots, n$：用 @thm:dyp-edit-distance 计算 $d(i, j)$
3. 返回 $d(m, n)$，并从 $(m, n)$ 出发，每次沿取到最小值的项回溯，找出一个最优比对
:::

```go file=examples/D12/dynprog/sequences.go region=edit-distance
d := make([][]int, m+1) // d[i][j] is the distance of x[:i] and y[:j]
for i := range d {
    d[i] = make([]int, n+1)
    d[i][0] = i
}
for j := 0; j <= n; j++ {
    d[0][j] = j
}
for i := 1; i <= m; i++ {
    for j := 1; j <= n; j++ {
        sub := 1
        if x[i-1] == y[j-1] {
            sub = 0
        }
        d[i][j] = min(d[i-1][j]+1, d[i][j-1]+1, d[i-1][j-1]+sub)
    }
}
```

代价同样是 $O(mn)$ 时间，两行就能在 $O(n)$ 空间内算出距离。最优比对不一定唯一。@fig:dyp-alignment 给出了 LOGARITHM 和 ALGORITHM 的两个比对，代价都是 3，而且最优比对只有这两个。

::: figure fig:dyp-alignment {fig=d12-dyp-alignment width=0.8}
LOGARITHM 和 ALGORITHM 的两个最优比对。代价为 1 的列用强调色标出。第一个比对用了三次替换。第二个比对用了一次插入、一次替换和一次删除。两者的代价都是 3，所以 $d = 3$。
:::

编辑距离是词上的度量：只有词相同时它才为 0，它是对称的，并且满足三角不等式，因为两组改动可以接在一起。在生物学中，字母是 DNA 的碱基或蛋白质的氨基酸。Needleman 和 Wunsch 通过给每对字母计分、给每个间隙计罚分，给两个蛋白质的比对打分。他们用这种形式的表格求出了最佳得分 [@needleman1970]。

::: check chk:dyp-sequences
1. 求 $\ell(j)$，并给出每一步之后得到的表 $T$ 和 $2, 7, 1, 8, 2, 8$。
2. 计算$x = \text{ABCB}$和$y = \text{BACB}$的表$c(i, j)$，并求最长公共子序列。
3. 计算 $d(\text{cat}, \text{act})$，并给出一个最优比对。
:::
