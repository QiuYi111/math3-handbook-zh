---
title: 二元Golay码
---

对于$t = 3$和$n = 23$，球的大小是：
$$ V_2(23, 3) = 1 + 23 + 253 + 1771 = 2048 = 2^{11} . $$ {#eq:hgol-ball-23}
所以，具有$2^{12}$个码字且$d = 7$的码会填满$\mathbb{F}_2^{23}$。但计数本身并不能说明这样的码存在。我们来构造一个。构造在长度24的情形中进行，因为在那里该码是自对偶的。

## 由模11的平方构成的矩阵

$1, \dots, 10$模11的平方是$1, 4, 9, 5, 3, 3, 5, 9, 4, 1$。设$Q = \{1, 3, 4, 5, 9\}$为这些平方组成的集合，设$D = \{0\} \cup Q$，这是含六个元素的集合。

::: definition def:hgol-golay (二进制Golay码)
设$B$是$\mathbb{F}_2$上的$12 \times 12$矩阵，其行和列的编号为$0, \dots, 11$，元素为

- $b_{00} = 0$，以及$b_{0j} = b_{i0} = 1$，其中$i, j \ge 1$；
- $b_{ij} = 1$成立，当且仅当$i, j \ge 1$时$j - i$模11属于$D$。

**扩展Golay码**$\mathcal{G}_{24}$是生成矩阵为$[\, I_{12} \mid B \,]$的二进制码。**二进制Golay码**$\mathcal{G}_{23}$是$\mathcal{G}_{24}$在第24位删缺后得到的码。
:::

::: lean def:hgol-golay
:::

$B$的各行$1, \dots, 11$去掉第一列后是同一行的循环平移，因此$B$的这部分是一个循环矩阵（@fig:hgol-golay-matrix）。

::: figure fig:hgol-golay-matrix {fig=d5-hgol-golay-matrix width=1}
$\mathcal{G}_{24}$的生成矩阵$[\, I_{12} \mid B \,]$。深色格子表示1。$B$的第一行和第一列构成边框。其余部分中，每一行都是上一行平移一格，其中第一行的1位于$D = \{0, 1, 3, 4, 5, 9\}$。
:::

::: algorithm alg:hgol-golay (扩展Golay码的生成矩阵)
输出：$[\, I_{12} \mid B \,]$的各行$g_0, \dots, g_{11}$。

1. 标出$x^2$模11的余数，对$x = 0, \dots, 10$
2. 对$i = 0, \dots, 11$
3. | 设$g_i$为在第$i + 1$位为1的单位词
4. | 对$j = 0, \dots, 11$
5. | | 若$i$、$j$中恰有一个为0，则在$g_i$的第$13 + j$位放1
6. | | 若$i, j \ge 1$且$j - i$（模11）被标记，则在$g_i$的第$13 + j$位放1
:::

::: lean alg:hgol-golay
:::

```go file=examples/D5/golay/golay.go region=golay
var square [11]bool // 0 and the squares 1, 3, 4, 5, 9 modulo 11
for x := range 11 {
    square[x*x%11] = true
}
for i := range 12 {
    g[i] = 1 << i // the identity matrix
    for j := range 12 {
        border := (i == 0) != (j == 0)
        circulant := i > 0 && j > 0 && square[(j-i+11)%11]
        if border || circulant {
            g[i] |= 1 << (12 + j)
        }
    }
}
```

## 该码是自对偶的

循环矩阵两行中共同的1的个数取决于$D$中的差。

::: proposition prop:hgol-golay-self-dual (扩展戈利码是自对偶的。)
1. 对每个满足$a \not\equiv 0$的数，模 11 恰好有 3 对$(x, y) \in D \times D$满足$x - y \equiv a$。
2. $\mathbb{F}_2$上的$B B^{\mathsf T} = I_{12}$。
3. $\mathcal{G}_{24}$是一个自对偶$[24, 12]$码，且其所有权值都能被4整除。
:::

::: proof
*第一部分.* 设$N(a)$为数对的个数。交换$x$与$y$得到$N(-a) = N(a)$。设$s \in Q$。两个非零平方数的乘积仍是非零平方数，因此乘以$s$将$Q$映射到$Q$，并将$D$映射到$D$。它将差为$a$的数对映射到差为$sa$的数对。所以$N(sa) = N(a)$，结合$a = 1$可得$N(s) = N(1)$对所有$s \in Q$成立。现在$-1 \equiv 10$不在$Q$中，而$1, 3, 4, 5, 9$的相反数是$10, 8, 7, 6, 2$。因此每一个$a \not\equiv 0$要么在$Q$中，要么在$-Q$中，且十个数$N(a)$都相等。共有$6 \cdot 5 = 30$个差为$x \ne y$的数对。所以$N(a) = 3$。

*第二部分.* $B B^{\mathsf T}$中行$i$与行$i'$的条目，是两行共有的1的个数模2。

- 第0行有十一个1，第$i \ge 1$行有$1 + 6 = 7$。两者都是奇数，所以对角线上的元素是1。
- 第0行与第$i \ge 1$行共享循环部分的六个1，因为$b_{00} = 0$。这是偶数，所以该项为0。
- 设$i \ne i'$且$i, i' \ge 1$。两行在第0列都有1。当$x = j - i$和$y = j - i'$都在$D$中时，列$j \ge 1$在两行中都有1，此时$x - y \equiv i' - i$。由第1部分，这样的列有3个。所以两行共有$1 + 3 = 4$个位置为1，该项为0。

*第三部分.* 矩阵$G = [\, I \mid B \,]$的秩为12，且$G G^{\mathsf T} = I + B B^{\mathsf T} = I + I = 0$。所以该码是自正交的，且有$k = 12 = 24/2$，因此是自对偶的。$G$的第0行权值为$1 + 11 = 12$，其余各行权值为$1 + 7 = 8$。这些权值都能被4整除，所以由@prop:lcod-even-weights，所有权值都能被4整除。
:::

::: lean prop:hgol-golay-self-dual
:::

## 没有权值为4的码字

还需排除权值为4的码字。把一个长度为24的码字写成$(u, v)$，它由两个半段$u, v \in \mathbb{F}_2^{12}$组成。码字就是形如$(u, uB)$的词。还有一种描述，是把两个半段的作用互换。矩阵$B$是方阵，且$B B^{\mathsf T} = I$，所以也有$B^{\mathsf T} B = I$。因此$B^{\mathsf T} \, [\, I \mid B \,] = [\, B^{\mathsf T} \mid I \,]$。由于$B^{\mathsf T}$可逆，$[\, B^{\mathsf T} \mid I \,]$是同一个码的生成矩阵。码字也是形如$(v B^{\mathsf T}, v)$的词。$B^{\mathsf T}$的行就是$B$的列。第0行的权值为11，其余行的权值为7。所以第二个矩阵的行权值也是12和8。

::: proposition prop:hgol-no-weight-4 (没有权值为4的码字)
码$\mathcal{G}_{24}$没有权值为4的码字。
:::

::: proof
设$c = (u, v)$是权值为4的码字，所以$\operatorname{wt}(u) + \operatorname{wt}(v) = 4$。我们逐一考察$\operatorname{wt}(u)$的所有取值。

- $\operatorname{wt}(u) = 0$。于是$v = uB = 0$，所以$c = 0$。
- $\operatorname{wt}(u) = 1$。于是$c$是$[\, I \mid B \,]$的一行，权值为8或12。
- $\operatorname{wt}(u) = 2$。于是$v$是$B$的两行之和。由@eq:lcod-weight-sum和上面的计数，两行$i, i' \ge 1$得到$\operatorname{wt}(v) = 7 + 7 - 2 \cdot 4 = 6$。第0行与第$i \ge 1$行得到$\operatorname{wt}(v) = 11 + 7 - 2 \cdot 6 = 6$。所以$\operatorname{wt}(c) = 8$。
- $\operatorname{wt}(u) = 3$。于是$\operatorname{wt}(v) = 1$，所以$c = (v B^{\mathsf T}, v)$是$[\, B^{\mathsf T} \mid I \,]$的一行，权值为8或12。
- $\operatorname{wt}(u) = 4$。于是$v = 0$，所以$u = v B^{\mathsf T} = 0$，$c = 0$。

每种情况都与$\operatorname{wt}(c) = 4$相矛盾。
:::

::: lean prop:hgol-no-weight-4
:::

::: theorem thm:hgol-golay24 (扩展戈利码)
$\mathcal{G}_{24}$是一个自对偶$[24, 12, 8]$码，其权值都在$0, 8, 12, 16, 24$之中。
:::

::: proof
所有权值都能被4整除，且4不出现。所以$d \ge 8$，且生成矩阵的第1行权值为8。码中包含词$11 \dots 1$（@exr:lcod-self-dual-ones）。若$c$的权值为20，则$c + 11 \dots 1$会是权值为4的码字。所以20不出现。
:::

::: lean thm:hgol-golay24
:::

## 长度为23的完美码

::: theorem thm:hgol-golay23-perfect (二元戈莱码是完美码)
$\mathcal{G}_{23}$是一个$[23, 12, 7]$码，且是以3为半径的完美码。
:::

::: proof
生成矩阵的第$i = 11$行权值为8，其最后一个元素是$b_{11, 11} = 1$，因为$0 \in D$。所以由@prop:hgol-modify得到一个$[23, 12, 7]$码。由@eq:hgol-ball-23，$2^{12} \cdot V_2(23, 3) = 2^{12} \cdot 2^{11} = 2^{23}$，这等于@eq:hgol-perfect-count与$t = 3$。
:::

::: lean thm:hgol-golay23-perfect
:::

最后一个位置并不特殊。对每个位置，两个生成矩阵中总有一行在该位置为1，且权值为8。所以在任意位置删去$\mathcal{G}_{24}$的一列，都得到一个完美的$[23, 12, 7]$码。反过来，$\mathcal{G}_{24}$中所有码字的权值都是偶数，所以其最后一位是其余各位的校验位。因此$\mathcal{G}_{24}$是$\mathcal{G}_{23}$的扩展码。

由于$\mathcal{G}_{23}$是完美的，它的$2^{11}$个伴随式各恰好对应一个权值不超过3的错误。一张包含2048个陪集首的表格就是一个完整的译码器。在$p = 0.01$时，由@eq:hgol-fail，二元对称信道在23位中出错超过3位的概率为$7.6 \cdot 10^{-5}$。不编码直接发送12位，出错的概率为$0.11$。

## 统计权值分布

程序可以查看全部4096个码字。下面的算法每出现一个新码字就加一行，代替多达$k$次加法。

::: algorithm alg:hgol-weights (用格雷码统计权值分布)
输入：生成矩阵，其行为$g_0, \dots, g_{k-1}$，定义在$\mathbb{F}_p$上，其中$p$为素数。输出：权值为$w$的码字个数$A_w$。

1. 设$x = 0$、$A_0 = 1$和$A_w = 0$为$w \ge 1$
2. 对于$i = 1, 2, \dots, p^k - 1$
3. | 设$p^m$为整除$i$的$p$的最高次幂
4. | 设$x \leftarrow x + g_m$
5. | 设 $w = \operatorname{wt}(x)$ 和 $A_w \leftarrow A_w + 1$
6. 返回 $A$
:::

为了说明每个码字恰好出现一次，把$i$写成以$p$为底的展开，数字为$i_0, i_1, \dots$。我们断言，在第$i$步之后，$x$中$g_m$的系数模$p$等于$i_m - i_{m+1}$。设$p^m$是整除$i$的$p$的最高次幂。从$i - 1$到$i$的一步，把数字$0, \dots, m - 1$由$p - 1$变为0，并把第$m$位数字加1。模$p$来看，这$m + 1$位数字都加了1。所以低于$m$各位的差不变，而$m$处的差加1。这就是第4步。这些差从最后一位起逐个确定各位数字。所以不同的$i$给出不同的系数。

```go file=examples/D5/golay/golay.go region=gray
word := uint64(0)
count[0] = 1
for i := uint64(1); i < 1<<len(g); i++ {
    word ^= g[bits.TrailingZeros64(i)]
    count[bits.OnesCount64(word)]++
}
```

该程序给出下表（@fig:hgol-golay-weights）。这是此处的一个计算结果，第10章会证明它。

| 权值 | 0 | 7 | 8 | 11 | 12 | 15 | 16 | 23 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathcal{G}_{24}$ | 1 | | 759 | | 2576 | | 759 | | 1 |
| $\mathcal{G}_{23}$ | 1 | 253 | 506 | 1288 | 1288 | 506 | 253 | 1 | |

::: figure fig:hgol-golay-weights {fig=d5-hgol-golay-weights width=1}
$\mathcal{G}_{23}$和$\mathcal{G}_{24}$的权值分布。删去一位后，8处的柱分成7和8两柱，12处的柱分成11和12两柱，16处的柱分成15和16两柱。
:::

该方法需要$p^k - 1$步。对于$k = 40$的二元码，大约需要$1.1 \cdot 10^{12}$步。

::: check chk:hgol-golay
1. 写出$B$中第2行循环部分里1所在的六个位置。
2. $\mathcal{G}_{24}$的数$A_w$之和是2的幂。是哪一个幂，为什么？
3. 在证明@prop:hgol-no-weight-4时，为什么需要第二个生成矩阵？
:::
