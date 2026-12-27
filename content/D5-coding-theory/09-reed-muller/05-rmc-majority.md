---
title: 用多数投票解码
---

发送$\operatorname{RM}(r, m)$中的一个字，其中有些字母接收时出错了。Reed 解码器不搜索码字，而是逐个求出系数，每个系数都通过一次投票来决定。

## 一个系数对应多个求和式

由@lem:rmc-sum可知，在整个空间上$c$的和就是$x_1 x_2 \cdots x_m$的系数。在子立方体上同样成立。设$S \subseteq \{1, \dots, m\}$，并取一点$b$，它对每个$i \in S$都满足$b_i = 0$。令
$$ Q_S(b) = \{ x \in \mathbb{F}_2^m : x_i = b_i \text{ for all } i \notin S \} . $$ {#eq:rmc-subcube}
$S$中的坐标是自由的，因此$Q_S(b)$有$2^{|S|}$个点。有$2^{m - |S|}$种$b$的选择。这些$b$的集合$Q_S(b)$互不相交且覆盖所有点。

::: proposition prop:rmc-votes (选票) {lean="none: needs the sums of monomials over the subcubes; the proof is long"}
设$c$是约化多项式$\sum_T a_T x_T$所对应的字。设$S$是一个集合，使得对每个包含$S$且大于$S$的$T$，都有$a_T = 0$。则对于$2^{m - |S|}$个点$b$中的每一个，
$$ \sum_{x \in Q_S(b)} c(x) = a_S . $$ {#eq:rmc-votes}
:::

::: proof
在$Q_S(b)$上，$S$外的变量都是常数。因此，$c$在这里是关于变量$x_i$的多项式，满足$i \in S$。一项$a_T x_T$只有在$T$包含$S$时，才给出$x_S$的倍数；而由假设，只剩下$T = S$。所以，这个多项式中$x_S$的系数是$a_S$。对它应用@lem:rmc-sum，其中有$|S|$个变量。
:::

如果$c$属于$\operatorname{RM}(r, m)$，那么对每个满足$|S| = r$的$S$，该假设都成立。对于更小的$S$，它可能不成立，所以解码器从最高次数开始。

现在设$y$为接收到的字。我们把$c$换成$y$，计算和@eq:rmc-votes，并把每个和称为一票。这些子立方体互不相交，所以一个错误的字母恰好会破坏一票。

## Reed 算法

第一轮求出所有满足$|S| = r$的$S$所对应的$a_S$。然后从$y$中减去这些单项式。如果它们的系数是对的，剩下的部分就是$\operatorname{RM}(r - 1, m)$中的一个字，带有相同的错误；然后我们继续处理次数为$r - 1$的项。这就是**多数逻辑解码**。

::: algorithm alg:rmc-majority (Reed 算法)
1. 输入：长度为$2^m$、阶为$r$的字$y$
2. 对于$s = r, r - 1, \dots, 0$：
3. | 对每个满足$|S| = s$的$S$：计算$2^{m-s}$个票值$\sum_{x \in Q_S(b)} y(x)$
4. | 对每个满足$|S| = s$的$S$：若它的票中超过一半为 1，则$a_S \leftarrow 1$，否则$a_S \leftarrow 0$
5. | $y \leftarrow y - {}$$\sum_{|S| = s} a_S x_S$这个字
6. 输出：满足$|S| \le r$的系数$a_S$
:::

平票按 0 计。在程序中，`Votes(y, S)`列出各票。

```go file=examples/D5/reedmuller/reedmuller.go region=majority
for s := r; s >= 0; s-- {
    top := make([]int, len(y)) // the part of degree s
    for S := range y {
        if bits.OnesCount(uint(S)) != s {
            continue
        }
        ones := 0
        for _, v := range Votes(y, S) {
            ones += v
        }
        if 2*ones > 1<<(m-s) {
            a[S], top[S] = 1, 1
        }
    }
    for x, v := range Encode(top) { // subtract this part
        y[x] ^= v
    }
}
```

::: theorem thm:rmc-majority (Reed 算法可纠正至多一半距离以内的错误) {lean="none: rests on prop:rmc-votes"}
设$0 \le r < m$，且设$c \in \operatorname{RM}(r, m)$。若$y$与$c$最多在$2^{m-r-1} - 1$个位置上不同，则@alg:rmc-majority返回$c$的系数。
:::

::: proof
设$e \le 2^{m-r-1} - 1$为错误位置的个数。我们对轮次作归纳来证明：在进行$s$的那一轮开始时，词$y$与$c$中所有次数不超过$s$的项所构成的词，在$e$个位置上不同。当$s = r$时，这就是归纳假设。

在进行$s$的那一轮中，令$|S| = s$。所有次数不超过$s$的项所构成的词满足@prop:rmc-votes的假设，所以如果没有错误，全部$2^{m-s}$票都是$a_S$。至多$e$票被破坏，且$e < 2^{m-r-1} \le 2^{m-s-1}$。因此出错的票少于一半，多数为$a_S$。这对每个满足$|S| = s$的$S$都成立。接着，减法恰好去掉$c$中次数为$s$的项，而$e$个错误保持原位。
:::

没有解码器能纠正$2^{m-r-1}$个错误的所有模式（@exr:rmc-beyond）。

::: example ex:rmc-vote ($\operatorname{RM}(2, 4)$的一个错误)
该码具有$d = 4$，能纠正一个错误。发送$0001 \; 1110 \; 0100 \; 1011$中的码字$x_1 x_2 + x_1 x_4 + x_3$。设坐标为$x = (0, 1, 1, 0)$处的字母出错，于是接收方得到$0001 \; 1100 \; 0100 \; 1011$。当$S = \{1, 2\}$时，四个子立方体是四个字母一组的块（@fig:rmc-majority）。它们的和分别为$1, 0, 1, 1$，所以以三票对一票判定$a_{\{1,2\}} = 1$。

当$S = \{1, 4\}$时，各票为$1, 1, 1, 0$。其他每一对都是三票0、一票1。我们减去$x_1 x_2 + x_1 x_4$。现在每个变量有8票。对于$x_3$，其中七票是1；对于其他每个变量，只有一票是1。我们减去$x_3$。16个字母中剩下一个1，所以$a_{\varnothing} = 0$。
:::

::: figure fig:rmc-majority {fig=d5-rmc-majority width=1}
这是对@ex:rmc-vote中$x_1 x_2$的系数的投票。四个平行的子立方体$Q_S(b)$在$S = \{1, 2\}$时都是正方形，每一对$(x_3, x_4)$对应一个正方形。实心点表示收到的1。出错的字母会破坏它所在正方形的投票。
:::

## 程序展示了什么

码$\operatorname{RM}(2, 5)$有$d = 8$。共有$\binom{32}{3} = 4960$种3个错误的模式。程序能纠正所有这些模式，正如@thm:rmc-majority所说。对于4个错误，该定理没有说明。在35,960种模式中，每种模式都会有某个系数平票或多数出错，所以结果可能出错，而输出中没有任何迹象表明这一点。

一个系数的投票中，$y$的每个字母各用一次。所以所有投票合起来所需的加法少于$k \, 2^m$次，其中$k$是维数。搜索则要把$y$与$2^k$个码字加以比较。

::: check chk:rmc-majority
1. 取码$\operatorname{RM}(1, 4)$。每个$x_i$有多少票？每票用到多少个点？@thm:rmc-majority允许多少个错误？
2. 为什么该算法不能先求出$\operatorname{RM}(2, 4)$中一个词的$a_{\{1\}}$？
3. 用$S = \{1, 2\}$证明在$\operatorname{RM}(2, 4)$中两个错误可能导致平局。
:::
