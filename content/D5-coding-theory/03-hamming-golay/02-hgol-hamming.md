---
title: 汉明码
---

$[7, 4]$码的校验矩阵以$\mathbb{F}_2^3$的全部非零向量为列。我们把这一想法推广到任意有限域。若没有零列，且没有一列是另一列的倍数（@thm:lcod-columns），则码的$d \ge 3$成立。因此，我们可以从每组倍数中取一个向量。

## 每条直线取一列

若$\mathbb{F}_q^r$中的两个非零向量互为倍数，则称它们成比例。这把$q^r - 1$个非零向量分成若干类，每类含$q - 1$个向量。每一类都是过0的一条直线，但不含点0。因此共有$(q^r - 1)/(q - 1)$类。

::: definition def:hgol-hamming (汉明码)
设$r \ge 2$，设$H$是$r \times n$矩阵，其各列从$\mathbb{F}_q^r$的每一类成比例的非零向量中各取一个，且$n = (q^r - 1)/(q - 1)$。码$\{ x \in \mathbb{F}_q^n : H x^{\mathsf T} = 0 \}$是$\mathbb{F}_q$上冗余度为$r$的**汉明码**$\operatorname{Ham}(r, q)$。
:::

::: lean def:hgol-hamming
:::

定义留下了一些选择：列的顺序，以及每类中取哪个向量。换一种选择，就是把位置重新排列，并把各列乘以非零标量，因此得到等价码（@def:lcod-equivalent）。对于$r = 1$，矩阵将是$[\, a \,]$，且$n = 1$，码将是$\{0\}$。我们不考虑这种情况。

::: theorem thm:hgol-hamming-perfect (汉明码是完美的) {lean="none: the dimension, the distance and the ball count of a check matrix with one column for each projective point; the proof is long"}
设$r \ge 2$且$n = (q^r - 1)/(q - 1)$。码$\operatorname{Ham}(r, q)$是一个$[n, n - r, 3]_q$码，并且是半径为1的完美码。
:::

::: proof
*维数。*$H$的列包含$\mathbb{F}_q^r$的每个单位向量的倍数，因此$H$的秩为$r$，码的维数为$n - r$。这里$n - r \ge 1$，因为当$r \ge 2$时，$n = 1 + q + \dots + q^{r-1} \ge r + 1$。

*距离。*没有零列，也没有一列是另一列的倍数，所以由@thm:lcod-columns得$d \ge 3$。取两列$h_1$和$h_2$。向量$h_1 + h_2$不为零，也不是$h_1$或$h_2$的倍数，因为$h_1$和$h_2$线性无关。因此它是第三列的倍数$a h_j$。三列$h_1$、$h_2$、$h_j$线性相关，所以$d = 3$。

*完美。*半径为1的球有$1 + n(q - 1) = 1 + (q^r - 1) = q^r$个词。码中有$q^{n-r}$个词，且$q^{n-r} \cdot q^r = q^n$。这正是@eq:hgol-perfect-count，其中$t = 1$。
:::

| $r$ | $q = 2$ | $q = 3$ | $q = 4$ | $q = 5$ |
| --- | --- | --- | --- | --- |
| 2 | $[3, 1]$ | $[4, 2]$ | $[5, 3]$ | $[6, 4]$ |
| 3 | $[7, 4]$ | $[13, 10]$ | $[21, 18]$ | $[31, 28]$ |
| 4 | $[15, 11]$ | $[40, 36]$ | $[85, 81]$ | $[156, 152]$ |

所有这些码都有$d = 3$。当$r$增大时，速率$1 - r/n$趋于1，但码只能纠正一个错误。码$\operatorname{Ham}(2, 2)$是长度为3的重复码，所以也是平凡的完美码。码$\operatorname{Ham}(2, 3)$是@ex:lcod-first的四元码，校验矩阵见@eq:lcod-tetracode-check。

## 权重为3的词

当$q = 2$时，权为3的词是三个和为0的列组成的集合。任意两列之和都是第三列。所以每一对位置恰好属于一个权为3的词。共有$n(n-1)/2$对，而每个词含3对，所以$\operatorname{Ham}(r, 2)$有$n(n - 1)/6$个权为3的词。当$n = 7$时，这个数是7（@fig:hgol-lines）。

::: figure fig:hgol-lines {fig=d5-hgol-lines width=0.62}
$\mathbb{F}_2^3$的七个非零向量，以及七个和为零的三元组，画成六条线段和一个圆。每个三元组给出$[7, 4]$码中一个权为3的词里1的位置。
:::

## 无需查表即可解码

余集陪集首（coset leaders）的表格（@alg:lcod-syndrome-table）有$q^r$个条目。对汉明码，我们不必存储它。

::: proposition prop:hgol-hamming-decode (汉明码的解码)
设$H$是$\operatorname{Ham}(r, q)$的校验矩阵，其列向量为$h_1, \dots, h_n$。设$y \in \mathbb{F}_q^n$的综合为$s = H y^{\mathsf T}$。

1. 如果 $s = 0$，那么 $y$ 是一个码字。
2. 若$s \ne 0$，则恰有一个位置$j$和一个$a \in \mathbb{F}_q$，满足$a \ne 0$和$s = a h_j$。词$y - a e_j$是唯一与$y$距离至多为1的码字。
:::

::: proof
第一部分是码的定义。设$s \ne 0$。向量$s$恰好属于一个类，而该类中恰好有一列$h_j$。所以$s = a h_j$，且$a \ne 0$，又因$h_j \ne 0$，$a$是唯一的。词$y - a e_j$的综合为$s - a h_j = 0$，所以它是距离为1的码字。与$y$距离至多为1的两个码字彼此距离至多为2，而$d = 3$。
:::

::: lean prop:hgol-hamming-decode
:::

还需不经搜索、直接从$s$求出$j$。我们选取最后一个非零分量是1的列，按它们在基$q$下的数值从小到大排列，最低位在最上面。当$q = 2$时，这就是A1中的矩阵。当$q = 3$和$r = 2$时，各列是$10$、$01$、$11$和$21$。该算法只适用于素数$q$，此时字母$0, \dots, q - 1$表示数字。对其他域，先给元素编号。

::: algorithm alg:hgol-hamming (汉明码的解码器)
输入：词$y \in \mathbb{F}_q^n$，$q$为素数，$H$的各列按上述方式排序。输出：满足$d(y, c) \le 1$的码字$c$。

1. 计算$s = H y^{\mathsf T}$，其分量$s_0, \dots, s_{r-1}$从上到下排列
2. 如果 $s = 0$，则返回 $y$
3. 设$m$为满足$s_m \ne 0$的最大下标，设$a = s_m$
4. 令$v = \sum_{i < m} (a^{-1} s_i) \, q^i$，其中$a^{-1} s_i$取值于$\{0, \dots, q - 1\}$
5. 设 $j = (q^m - 1)/(q - 1) + v + 1$
6. 将$a$从$y_j$中减去，返回结果
:::

列$h_j = a^{-1} s$的最后一个非零分量在索引$m$处。最后一个非零分量在更小的索引$i$处的列排在前面，对每个$i$这样的列有$q^i$个。合起来共有$1 + q + \dots + q^{m-1} = (q^m - 1)/(q - 1)$列。索引$m$以上的分量是$v$的各位数字，所以$m$相同的$v$列排在$h_j$之前。这就证明了步骤5。当$q = 2$时，它给出$j = 2^m + v$，即$s$在二进制下的数值。

```go file=examples/D5/golay/golay.go region=hamming
m := len(s) - 1
for m >= 0 && s[m] == 0 {
    m--
}
if m < 0 {
    return 0, 0 // the syndrome is zero
}
a = s[m] // the column has a 1 here
b := Inverse(a, p)
j = 1
for i, power := 0, 1; i < m; i, power = i+1, power*p {
    j += power + s[i]*b%p*power
}
return j, a
```

计算综合至多需要$rn$次乘法。求出综合后，查表约需$r$步即可找出错误，且无需存储表格。

::: example ex:hgol-ternary-decode (一个三进制词中的错误)
取$\operatorname{Ham}(2, 3)$，其各列为$10$、$01$、$11$、$21$，以及词$y = 1111$。综合为$(1 + 0 + 1 + 2, \ 0 + 1 + 1 + 1) = (1, 0)$。所以$m = 0$、$a = 1$、$v = 0$、$j = 1$。结果为$0111$。对于$r = 3$和综合$s = 202$，我们得到$m = 2$和$a = 2$，所以$a^{-1} s = 101$和$v = 1$。位置是$j = 4 + 1 + 1 = 6$，那里的字母大了2。
:::

::: pitfall pit:hgol-two-errors (两个错误变成三个)
设码字$c$的两个字母被改变。解码器返回一个与$y$距离至多为1的码字$c'$，而$y$与$c$的距离为2。所以$c' \ne c$且$d(c, c') = 3$。解码器没有消去错误，反而增加了一个。
:::

::: check chk:hgol-hamming
1. 求$\operatorname{Ham}(2, 7)$和$\operatorname{Ham}(5, 2)$的参数，以及每个情形下半径为1的球中单词的数量。
2. 这个长度为15的二进制码中有多少个权值为3的词？
3. 用$\operatorname{Ham}(2, 3)$和列$10$、$01$、$11$、$21$解码$2010$。
:::
