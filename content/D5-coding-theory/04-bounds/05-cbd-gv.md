---
title: Gilbert–Varshamov 界
---

到目前为止，我们已经知道编码做不到什么。现在我们来说明大码是存在的。第一个证明是最简单的搜索：逐个选码字，选过的绝不回头改。

::: theorem thm:cbd-gv (Gilbert–Varshamov 界)
设$1 \le d \le n$且$q \ge 2$，
$$ A_q(n, d) \ge \frac{q^n}{V_q(n, d - 1)} . $$ {#eq:cbd-gv}
这就是 **Gilbert–Varshamov 界**。
:::

::: proof
依次选择码字$c_1, c_2, \dots$，使每个新码字与之前所有码字的距离都至少为$d$，只要这样的码字存在。空间是有限的，所以选择会停下，得到包含$M$个码字的集合。于是空间中的每个字与某个$c_i$的距离至多为$d - 1$。所以，$M$个半径为$d - 1$的球覆盖了整个空间（@fig:cbd-greedy）。每个球含$V_q(n, d - 1)$个字，因此$M \, V_q(n, d - 1) \ge q^n$。
:::

::: lean thm:cbd-gv
:::

::: figure fig:cbd-greedy {fig=d5-cbd-greedy width=1}
贪心选择示意图。每个码字挡住以它为中心、半径为$d - 1$的球。这些球可以重叠，只有当它们覆盖全部字时，选择才停止。
:::

这个证明不依赖于我们查看字的顺序。如果按二进制数值从小到大的顺序取二进制字，那么对每一组$n$和$d$，我们都得到一个确定的码。

::: algorithm alg:cbd-lexicode (贪心码)
输入：$n \ge 1$和$1 \le d \le n$。输出：一个长度为$n$的二进制码，其任意两个码字的距离至少为$d$。

1. 设$C$为空列表。
2. 对$x = 0, 1, \dots, 2^n - 1$（按长度为$n$的二进制字读出）：
   | 若对所有$c$∈$C$都有$d(x, c) \ge d$，就把$x$加入$C$。
3. 返回 $C$。
:::

::: lean alg:cbd-lexicode
:::

```go file=examples/D5/bounds/bounds.go region=lexicode
var code []uint64
for x := uint64(0); x < 1<<n; x++ {
    keep := true
    for _, c := range code {
        if bits.OnesCount64(x^c) < d {
            keep = false
            break
        }
    }
    if keep {
        code = append(code, x)
    }
}
return code
```

该程序把$2^n$个字中的每一个至多与$|C|$个码字比较。当$n = 7$且$d = 3$时，它返回16个字。这些字构成一个线性码，其参数与A1的汉明码相同。当$n = 8$且$d = 4$时，它也返回16个字，这是可能的最大数目。但贪心码可能太小。当$n = 9$且$d = 5$时，程序只找到4个字，而$A_2(9, 5) = 6$。

::: example ex:cbd-gap (差距)
对于$n = 10$和$d = 5$，我们有$V_2(10, 4) = 386$，所以下界是$1024/386 \approx 2.7$，也就是3个字。贪心程序找到8个，而最大的码有12个字。对于$n = 100$和$d = 11$，下界约为$2^{55.9}$，汉明界约为$2^{73.8}$。
:::

## 线性码：一次选一列

证明中的贪心码一般不是线性的。Varshamov 的方法给出一个线性码。它选择校验矩阵的各列，@thm:lcod-columns说明哪些选择是允许的。

::: theorem thm:cbd-varshamov (Varshamov 界) {lean="none: a construction column by column with a count of the sums of few columns; the proof is long"}
设$q$为素数幂，且$1 \le k \le n - 1$、$2 \le d \le n$。若
$$ V_q(n - 1, d - 2) < q^{n - k} , $$ {#eq:cbd-varshamov}
则存在一个最小距离至少为$d$的$[n, k]_q$码。
:::

::: proof
令$r = n - k$，于是$1 \le r \le n - 1$。我们选取$\mathbb{F}_q^r$中的列$h_1, \dots, h_n$，使每一个$h_i$都不是至多$d - 2$个前面各列的线性组合。

先取$r$个单位向量。它们线性无关，所以满足条件。现在设$r < i \le n$，并假设$h_1, \dots, h_{i-1}$已选好。至多$d - 2$个这些向量的线性组合由它的$i - 1$个系数决定，这些系数是一个长度为$i - 1$、重量至多为$d - 2$的字。这样的字有$V_q(i - 1, d - 2) \le V_q(n - 1, d - 2) < q^r$个。因此这些组合盖不满$\mathbb{F}_q^r$，我们可以选取$h_i$之外的向量（@fig:cbd-varshamov）。

假设其中某$d - 1$列或更少的列线性相关。那么在它们之间的一个线性关系式中，最后一个系数非零的列是至多$d - 2$个前面各列的线性组合，这不可能。所以任意$d - 1$列都线性无关。由这些列组成的矩阵$H$的秩为$r$（因为有那些单位向量）。所以它是某个$[n, k]_q$码的校验矩阵；由@thm:lcod-columns，它的最小距离至少为$d$。
:::

定理说的是“至少$d$”，因为我们的选择可能比要求的更好。它排除的两种情况都很简单。对于$d = 1$，任意码都行；对于$k = n$，唯一的码是$\mathbb{F}_q^n$，其$d = 1$。

::: figure fig:cbd-varshamov {fig=d5-cbd-varshamov width=1}
当$q = 2$、$r = 4$、$d = 4$时，选完五列$h_1, \dots, h_5$之后的列。灰色列是0和两个已选列的和，因此被封锁。还有三列可选。
:::

::: algorithm alg:cbd-varshamov (校验矩阵的列)
输入：素数$p$、$r \ge 1$、$d \ge 2$和长度$n$。输出：$\mathbb{F}_p^r$中至多$n$列，其中任意$d - 1$列线性无关。

1. 对每个$x \in \mathbb{F}_p^r$存放$w(x)$，即组合出$x$所需的最少已选列数；若该数大于$d - 2$，则存放$d - 1$。
2. 任选单位向量，每次选定$h$后更新$w$：对$x \in \mathbb{F}_p^r$和$a \ne 0$，若$w(x) + 1$更小，就用它替换$w(x + ah)$。
3. 当列数少于$n$且存在某个$x$满足$w(x) = d - 1$时：
   | 取第一个这样的$x$作为下一列，并更新$w$。
:::

表格有$p^r$个表项，每新增一列约需$p^{r+1}$步。当$p = 2$、$r = 4$、$d = 4$时，@thm:cbd-varshamov保证能选出5列，因为$V_2(4, 2) = 11 < 16$且$V_2(5, 2) = 16$。程序找到8列，它是一个$[8, 4, 4]$码的校验矩阵。这个证明偏保守，因为许多组合会重复。

## 一个随机线性码

第三个证明随机地取一个码。它给出的结果比 Varshamov 界略弱，但说明了大多数线性码都相当好。

::: proposition prop:cbd-random-linear (随机线性码) {lean="none: rests on prop:lcod-random-contains"}
设$q$为素数幂，$1 \le k \le n$和$1 \le d_0 \le n$，且设$C$为均匀随机的$[n, k]_q$码。则
$$ \mathbb{P}(C \text{ has minimum distance less than } d_0) \le \frac{(q^k - 1)(V_q(n, d_0 - 1) - 1)}{q^n - 1} . $$ {#eq:cbd-random-linear}
所以如果 $(q^k - 1)(V_q(n, d_0 - 1) - 1) < q^n - 1$，则存在一个 $[n, k]_q$ 码，其最小距离至少为 $d_0$。
:::

::: proof
$C$的最小距离是其最小非零权值（@thm:lcod-min-weight）。因此，它小于$d_0$当且仅当$C$包含一个权值至多为$d_0 - 1$的$V_q(n, d_0 - 1) - 1$个非零码字。每个这样的码字出现在$C$中的概率为$(q^k - 1)/(q^n - 1)$，依据@prop:lcod-random-contains。由期望的线性性质（@thm:linearity-expectation-finite），@eq:cbd-random-linear右边表示$C$中这类码字的平均数量。由切比雪夫不等式（@prop:dp-markov）可知，该值上界限制了至少存在一个此类码字的概率。若该值小于1，则存在某个码没有这样的码字。
:::

0这个字属于每个线性码，所以不能计入。这里$C$的维数总是$k$。在第2章的另一种模型中，对于均匀随机的$k \times n$矩阵$G$，其秩可能小于$k$。该论证在那里仍然成立。若对每个$m \ne 0$，$mG$的权至少为$d_0 \ge 1$，则不存在非零的$m$使$mG = 0$，因此$G$的秩为$k$（@exr:cbd-random-linear）。

当$q = 2$、$n = 100$、$d = 11$时，随机码的方法给出$k = 55$，Varshamov 条件给出$k = 59$。汉明界排除了$k \ge 74$。

::: check chk:cbd-gv
1. 计算$A_2(7, 3)$的 Gilbert–Varshamov 界，并与真实值比较。
2. @thm:cbd-varshamov对$d = 3$和$q = 2$说了什么？与汉明码相比如何？
3. 在@thm:cbd-gv的证明中，为什么用半径为$d - 1$的球，而不用$\lfloor (d - 1)/2 \rfloor$？
:::
