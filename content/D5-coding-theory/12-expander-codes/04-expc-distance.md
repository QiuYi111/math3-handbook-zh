---
title: 由扩张得到距离
---

码字是指所有校验都看不出错误的字。如果它的非零字母所在位置有唯一邻居，那么该校验恰好能看到一个非零字母。这是不可能的。

::: theorem thm:expc-distance (扩张给出距离)
设$H$是$\mathbb{F}_q$上的矩阵，其Tanner图是满足$\alpha \ge 1/2$的$(c, \gamma, \alpha)$双部扩张图，并设$C = \{x : Hx^{\mathsf T} = 0\}$。则$C$的每个非零码字的重量都大于$\gamma n$。因此，若$C \ne \{0\}$，则$d(C) > \gamma n$。
:::

::: proof
设$x \in C$非零，设$S$是满足$x_i \ne 0$的位置集合。假设$|S| \le \gamma n$。由@thm:expc-unique知，集合$S$有一个唯一邻居$j$，它只与$i \in S$相连。在和式$\sum_k h_{jk} x_k = 0$中，只有项$h_{ji} x_i$不为0。这是矛盾。关于$d(C)$的断言由@thm:lcod-min-weight得出。
:::

::: lean thm:expc-distance
:::

这个证明没有用到$H$中的元素。边上的任意非零数都给出同样的界。

::: definition def:expc-expander-code (扩张码)
设$G$是满足$\alpha \ge 1/2$的$(c, \gamma, \alpha)$双部扩张图，且其校验的度至多为$d$。二元码$C(G)$是一个**扩张码**，它的图是$G$。
:::

::: lean def:expc-expander-code
:::

界$d$对解码器很重要：它限制了一个校验上的工作量。对距离来说，它不起作用。

::: example ex:expc-lines-distance (由点和线得到的码)
@ex:expc-lines的图给出一个长度为169、维数为36的二元码，校验的度为13。由@thm:expc-distance可知，其最小距离至少为7。直接论证可得到更多。设$i$是一个字母为1的位置。它的11个校验各有一个字母为1的第二位置，且这11个位置互不相同，因为两个点至多共有一条直线。所以距离至少为12。
:::

## 由随机图得到的码

在@thm:expc-random的随机图中，校验可能有很大的度。我们把这样的校验拆分。

::: proposition prop:expc-good (扩张码是渐近好的) {lean="none: rests on thm:expc-random"}
设$0 < R < 1$。存在$\gamma > 0$和$d$，具有如下性质：对所有足够大的$n$，存在一个有$n$个位置、校验的度至多为$d$的$(5, \gamma, 3/4)$双部扩张图$G$，且$C(G)$的码率至少为$R$。这些码构成渐近好的码族。
:::

::: proof
设$\beta = (1 - R)/2$和$m = \lceil \beta n \rceil$。因为$3/4 < 1 - 1/5$，由@thm:expc-random可得到$\gamma$，使得对所有足够大的$n$，存在某个有$m$个校验的图$G_0$，它是$(5, \gamma, 3/4)$双部扩张图。

设$d = \lceil 20/(1 - R) \rceil$。把$G_0$中每个度为$D \ge 1$的校验替换成$\lceil D/d \rceil$个校验。把它的$D$条边分配给这些校验，使每个校验至多得到$d$条边，且至少一条。去掉度为0的校验。把新图记为$G$。每个位置仍有五个不同的校验。若$N(S)$中的一个校验被替换，则新校验中至少有一个与$S$相连。所以$|N(S)|$不会变小，且$G$也是$(5, \gamma, 3/4)$双部扩张图。

度$D$之和为$5n$，且$\lceil D/d \rceil \le 1 + D/d$。所以$G$至多有
$$ m + \frac{5n}{d} \le \frac{(1 - R)n}{2} + 1 + \frac{(1 - R)n}{4} = \frac{3(1 - R)n}{4} + 1 $$
个校验。当$n \ge 4/(1 - R)$时，这个数至多为$(1 - R)n$。由@prop:expc-ldpc-rate可知，$C(G)$的码率至少为$R$。由@thm:expc-distance可知，相对距离大于$\gamma$。
:::

码率可以是小于1的任意数，但这时$\gamma$很小。第4章吉尔伯特-瓦沙莫夫曲线上的码，其距离大得多。扩张码有另一个特点：它们的图告诉解码器该做什么。

::: check chk:expc-distance
1. 一个塔纳图图是一个具有2000个位置的$(5, 1/100, 3/5)$双部扩张图。@thm:expc-distance指出，这需要$\alpha \ge 1/2$，它对这个图所对应的码$C \ne \{0\}$的距离有何说明？
2. @prop:expc-good的证明在哪里用到$c = 5$？用$c = 4$可以吗？
3. 一个次数为 7 的检波被划分为 $d = 3$。现在有多少个新检波？为什么新码包含在旧码中？
:::
