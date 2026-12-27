---
title: 码与它们能纠正的内容
---

::: definition def:chan-block-code (块码)
设$A$是含有$q \ge 2$个字母的字母表，且$n \ge 1$。长度为$n$、在$A$上的**分组码**是一个非空子集$C \subseteq A^n$。它的元素称为**码字**。当$q = 2$时，我们称$C$为二元码；一般地，称$q$元码。
:::

::: lean def:chan-block-code
:::

发送方把$M$个消息一一对应地映射到$M$个码字。信道传出词$y \in A^n$，接收方必须猜出原来的码字。

::: definition def:chan-min-distance (最小距离)
至少有码字、即至少有两个码字的码$C$的**最小距离**是
$$ d(C) = \min \{ d(c, c') : c, c' \in C, \ c \ne c' \} . $$
长度为$n$、有$M$个码字、最小距离为$d$、字母表有$q$个字母的码称为$(n, M, d)_q$码；当$q = 2$时，称为$(n, M, d)$码。
:::

::: lean def:chan-min-distance
:::

重复码$\{000, 111\}$是$(3, 2, 3)$码，长度为6时搜索找到的码是$(6, 8, 3)$码。A1的汉明码是$(7, 16, 3)$码：程序包中的检验会检查它全部120对码字。A1的奇偶码（@ex:parity-code）由长度为3且1的个数为偶数的词组成，它是$(3, 4, 2)$码。

::: definition def:chan-rate (速率与相对距离)
设码$C$的长度为$n$，有$M$个码字，字母表大小为$q$。它的**码率**是$R = (\log_q M)/n$，**相对距离**是$\delta = d(C)/n$。
:::

::: lean def:chan-rate
:::

一个有$M = q^k$个码字的码，用$n$个字母传递$k$个字母的消息，因此$R = k/n$。汉明码的码率是$4/7$，相对距离是$3/7$。我们希望$R$和$\delta$都接近1，但第4章说明它们不可能同时接近1。

## 最近码字解码

::: definition def:chan-nearest (最近码字解码)
设$C \subseteq A^n$是一个码。**最近码字译码**把一个接收字$y \in A^n$映射到一个码字$c \in C$，使$d(y, c)$尽可能小。若码字打平，译码器可以报告失败，或按固定规则选一个。
:::

::: lean def:chan-nearest
:::

该规则假设少数错误比多数错误更可能，而@sec:chan-channel则说明了这种情况成立的条件。

::: algorithm alg:chan-nearest (通过搜索进行最近码字解码)
1. 令$b \leftarrow$无，$\mathit{best} \leftarrow \infty$
2. 对$C$中的每个码字$c_i$，依次
3. | 计算 $e = d(c_i, y)$
4. | 若$e < \mathit{best}$，令$b \leftarrow i$，$\mathit{best} \leftarrow e$，并把$b$标记为唯一
5. | 否则，如果$e = \mathit{best}$，把$b$标记为不唯一
6. 返回 $b$ 及其标记
:::

::: lean alg:chan-nearest
:::

```go file=examples/D5/channel/channel.go region=nearest
bestDist := math.MaxInt
for i, c := range code {
    d := Dist(c, y)
    if d < bestDist {
        best, bestDist, unique = i, d, true
    } else if d == bestDist {
        unique = false
    }
}
return best, unique
```

## 检测与纠正错误

如果一个码$C$中任何码字在至少1个、至多$s$个位置上发生变化后都不再是码字，就称它能检测$s$个错误。如果只要对某个$c \in C$有$d(y, c) \le t$，码字$c$就是$y$唯一的最近码字，那么最近码字解码可以纠正$t$个错误。

::: theorem thm:chan-correct-detect (检测与纠正)
设$C$为一个最小距离为$d$的码。

1. 若$d \ge s + 1$，则$C$能检测$s$个错误。
2. 若$d \ge 2t + 1$，则最近码字解码可纠正$t$个错误。
:::

::: proof
第一部分中，设$y$与$c \in C$在$i$个位置上不同，$1 \le i \le s$。则$y \ne c$且$d(y, c) \le s < d$，所以$y \notin C$。

第二部分中，设$d(y, c) \le t$，设$c' \ne c$为另一个码字。由三角不等式，
$$ 2t + 1 \le d(c, c') \le d(c, y) + d(y, c') \le t + d(y, c') , $$
所以$d(y, c') \ge t + 1 > d(y, c)$。
:::

::: lean thm:chan-correct-detect
:::

所以球$B(c, t)$（$c \in C$）互不相交，解码器把每个球映射到它的中心，如@fig:chan-balls所示。两个界都是紧的：$d$个错误能把一个码字变成另一个码字；当$2t \ge d$时，$t$个错误能停在半路（@exr:chan-correct-sharp）。

::: figure fig:chan-balls {fig=d5-chan-balls width=1}
码字（点）之间的距离至少为$2t + 1$，则它们的半径$t$的球互不相交。一个含错误不超过$t$的码字$y$仍在所发送码字的球内。灰区中的词与每个码字的距离都大于$t$。
:::

::: example ex:chan-no-six (长度为6的码无法在一位错误下传输4位信息。)
长度为6、有16个码字的二进制纠一错码满足$d \ge 3$，正如@sec:chan-opening所示。它的16个半径1的球互不相交，每个球包含$V_2(6, 1) = 7$个词。这需要112个词，但实际只有$2^6 = 64$个。长度为7时，$16 \cdot 8 = 2^7$，因此汉明码的球恰好填满所有长度7的词。第三章将这类码称为完美码。
:::

::: example ex:chan-detect-correct (各类码的作用)
奇偶校验码有$d = 2$，所以能检测一个错误，但不能纠正，正如A1所示。汉明码有$d = 3$，所以能检测两个错误或纠正一个错误，但不能同时做到。两个错误会把$0000000$变成$1100000$，后者不是码字，所以能被检测到。但解码器会把$1100000$映射到码字$1110000$，这是错的。
:::

## 擦除

有些信道会丢失一个字母，接收端在原位置看到一个标记$?$，这称为擦除。接收端知道擦除在哪里，所以擦除的代价只有错误的一半。

::: proposition prop:chan-erasures (错误与擦除)
设$C$的最小距离为$d$。假设发送了码字$c$，其中$e$个位置被擦除，其余位置中最多有$t$个位置出错，且$2t + e \le d - 1$。则在未被擦除的位置上，$c$是距$y$最近的唯一码字。特别地，当$d \ge e + 1$时，$C$能纠正$e$个擦除。
:::

::: proof
设$d_S(u, v)$表示：在未被擦除的$n - e$个位置$S$中，$u$与$v$不同的位置数。对于码字$c \ne c'$，它们不同的位置中至多有$e$个不在$S$中，所以$d_S(c, c') \ge d - e \ge 2t + 1$。距离$d_S$满足三角不等式，因此@thm:chan-correct-detect第二部分中的证明对$d_S$也适用。
:::

::: lean prop:chan-erasures
:::

汉明码能纠正两个擦除，或一个错误，但不是总能纠正一个擦除加一个错误。发送$0000000$，擦除第1位并翻转第2位。在未被擦除的位置上，接收到的词$?100000$与$0000000$相差一处，与$1110000$也相差一处。函数`NearestErasures`就是这样解码的。

::: check chk:chan-codes
1. 求@sec:chan-opening中$(6, 8, 3)$码的速率、最小距离和相对距离。
2. 一个码的最小距离为7。列出@prop:chan-erasures允许的所有满足$t \ge 1$的配对$(t, e)$。
3. 为什么两个码字之间的距离为4的码不能纠正两个错误？
:::
