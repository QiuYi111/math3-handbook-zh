---
title: 揉搓序列
---

@sec:logi-feigenbaum的超稳定周期，以及随着$\mu$增大而出现的周期，只取决于点在区间上的次序，几乎没有别的依赖。本节用由三个字母组成的字符来记录这种次序。这个思想来自Metropolis、Stein和Stein[@metropolis1973]，他们发现许多族的超稳定周期以相同的顺序出现。Milnor和Thurston在此基础上建立了一套理论[@milnor1988]。

## 单峰映射及其行程

::: definition def:logi-unimodal (单峰映射)
一个连续映射$f : [0, 1] \to [0, 1]$称为**单峰映射**，如果$f(0) = f(1) = 0$，且存在一点$c \in (0, 1)$，使得$f$在区间$[0, c]$上严格递增，在区间$[c, 1]$上严格递减。点$c$称为它的*转折点*。
:::

当$0 < \mu \le 4$时，逻辑斯蒂映射$f_\mu$是单峰的，且$c = \frac12$。帐篷映射@prop:orb-tent-logistic也是单峰的；当$0 < \mu \le 1$时，$\mu \sin(\pi x)$也是单峰的。单峰映射把区间折叠一次：它把$[0, c]$和$[c, 1]$都拉长到同一个区间$[0, f(c)]$上，其中第二个是反向的。

点$x$的*符号序列*是序列$A(x) = A_0 A_1 A_2 \ldots$，其中
$$ A_k = \begin{cases} L & \text{if } f^k(x) < c , \\ C & \text{if } f^k(x) = c , \\ R & \text{if } f^k(x) > c . \end{cases} $$ {#eq:logi-itinerary}
若$f^k(x) = c$，行程会在字母$C$处停止，因为$c$的轨道有其专称。

::: definition def:logi-kneading (揉搓序列)
单峰映射$f$的**揉搓序列**$K(f)$是临界值$f(c)$的符号序列$A(f(c))$。
:::

例如，在$\mu = s_1 = 1 + \sqrt5$处，$\frac12$的轨道是一个长为$2$的周期：$f(\frac12) > \frac12$，并且$f^2(\frac12) = \frac12$，所以$K(f_{s_1}) = RC$。在$\mu = 4$处，$\frac12$的轨道是$\frac12, 1, 0, 0, \ldots$，所以$K(f_4) = RLLL\ldots$。周期为$m$的超稳定参数，其揉搓序列有$m$个字母，并以$C$结尾。

## 符号序列的次序

分支$R$会颠倒点的次序，符号序列的排序也与这一点保持一致。我们把字母按$L < C < R$排序。

::: definition def:logi-parity-order (奇偶-字典序)
设$A \ne B$为两条行程，设$k$为第一个满足$A_k \ne B_k$的索引。则$A \prec B$若共同部分$A_0 \ldots A_{k-1}$包含偶数个字母$R$和$A_k < B_k$，或包含奇数个字母且$A_k > B_k$。
:::

例如，$RLR\ldots \prec RLL\ldots$：公共部分$RL$包含一个字母$R$，因此较大的第三个字母对应较小的单词。

::: proposition prop:logi-itinerary-order (行程是单调的)
设$f$是单峰的且$x < y$。则$A(x) \preceq A(y)$。
:::

::: proof
若$A(x) = A(y)$则无需证明。否则设$k$为首个满足$A_k(x) \ne A_k(y)$的索引。我们对$i \le k$进行归纳，证明$f^i$在$[x, y]$上严格单调，当且仅当$A_0 \ldots A_{i-1}$的字母个数为偶数时$R$。对于$i = 0$此式成立。设$i < k$。由于$f^i$严格单调，故$f^i(x) \ne f^i(y)$，因此公共字母$A_i$不是$C$。于是$f^i(x)$与$f^i(y)$位于$c$的同侧，区间$f^i([x, y])$也位于该侧。在此侧，$f$对字母$L$严格递增，对$R$严格递减，从而得证$i + 1$。

现在假设公共部分的字母个数是偶数 $R$。那么 $f^k(x) < f^k(y)$，因此 $A_k(x) \le A_k(y)$，由于字母不同，$A_k(x) < A_k(y)$。这意味着 $A(x) \prec A(y)$。对于奇数个字母，$f^k(x) > f^k(y)$和$A_k(x) > A_k(y)$，这同样意味着 $A(x) \prec A(y)$。
:::

区间内的每一个点$y$都满足$f(y) \le f(c)$，因此由命题可知$A(f(y)) \preceq K(f)$。序列$A(f^k(y))$是$A(y)$去掉前$k$个字母后得到的。因此，去掉至少一个字母后，每个这样的序列都不大于$K(f)$。揉捏序列是映射走一步后允许的最大序列，它约束了所有其他序列。米尔诺和瑟斯顿在此基础上建立了一种理论，其中揉捏序列决定了映射的大部分组合性质 [@milnor1988]。

## 逻辑斯蒂族中的揉捏现象

@fig:logi-kneading展示了$K(f_\mu)$在$2.9 \le \mu \le 4$中的前十二个字母。一个字母只会在$f_\mu^k(\frac12) = \frac12$的地方改变，也就是在超稳定参数处，因为$f_\mu^k(\frac12)$随$\mu$连续变化。

::: figure fig:logi-kneading {fig=n10-logi-kneading panels=1 width=1.0}
$f_\mu$在$2.9 \le \mu \le 4$中的揉捏序列。从上往下数第$k$行显示了$f_\mu^k(\frac12)$位于$\frac12$的哪一侧：$R$用强调色表示，$L$为浅色。级联的超稳定参数$s_1$$s_2$$s_3$以及周期为三的超稳定参数都已标出。第一行全是$R$，因为当$\mu > 2$时，$f_\mu(\frac12) = \frac{\mu}{4} > \frac12$。
:::

::: theorem thm:logi-monotone-kneading (揉捏序列的单调性)
当$\mu$从$2$增大到$4$时，揉捏序列$K(f_\mu)$按@def:logi-parity-order的顺序不会减小。$f_\mu$的周期集合只随$\mu$增大而增大。
:::

该定理由米尔诺和瑟斯顿提出 [@milnor1988]。他们的证明用了复分析，这里不给出。该结论对某些其他单峰族不成立：在这些族中，周期轨道可能出现后又消失。

结合@thm:logi-sharkovskii，该定理给出了每个周期首次出现的顺序。$f_\mu$的周期集合是肖可夫斯基序的一段尾部，这段尾部随$\mu$增大而变长。因此，周期$1, 2, 4, 8, \ldots$最先出现，依次形成级联。接着出现的是形如$2^a m$的周期，其中$a \ge 1$和$m \ge 3$为奇数；$2^a$较大的先出现。最后是奇周期，从大到小排列。周期$3$最后出现，出现在$\mu = 1 + \sqrt8$处。

级联的超稳定词遵循一个规则。把$s_n$处的揉捏序列写成$W_n C$，于是$W_1 = R$，$W_2 = RLR$，$W_3 = RLRRRLR$。那么有
$$ W_{n+1} = W_n \, x \, W_n , $$ {#eq:logi-doubling-word}
这里选择字母$x \in \{ L, R \}$，使$W_n x$中含有奇数个$R$。$W_1 = R$时该字母为$x = L$，$W_2 = RLR$时为$x = R$。$s_4$处的词是$RLRRRLRLRLRRRLRC$，@alg:logi-superstable的程序证实了这一点。$\mu = 3.8319$处周期为$3$的超稳定循环的词是$RLC$。同一规则从$W = RL$出发，得到$RLLRLC$，这是三周期窗口内、位于$\mu = 3.8446$处周期为$6$的超稳定循环的词。

揉捏序列也引向$\mu = 4$以外。当$\mu > 4$时，映射把一个中间区间映出$[0, 1]$，留下的点构成一个康托尔集，每个由$L$和$R$组成的序列恰好是其中一个点的符号序列。第8章通过序列上的移位来研究这类映射。

::: check chk:logi-kneading
1. 按@def:logi-parity-order的顺序，$RRL\ldots$和$RRR\ldots$哪个大？那$RLLR\ldots$和$RLLL\ldots$呢？
2. 证明：当$2 < \mu \le 3$时，$K(f_\mu) = RRR\ldots$。
3. 使用@eq:logi-doubling-word由$W_3$求出$W_4$。
:::
