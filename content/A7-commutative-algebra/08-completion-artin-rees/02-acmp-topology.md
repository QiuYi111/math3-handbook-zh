---
title: 滤过与进拓扑
---

本章中，$A$是具有$1$的交换环，$I$是$A$的理想，$M$是$A$-模。我们记$I^0 = A$。子模$I^nM$随$n$的增大而变小。当两个元素之差属于某个足够大的$n$所对应的$I^nM$时，我们称这两个元素接近。

::: definition def:acmp-filtration (滤过)
$A$-模$M$的滤过，是子模的一条链$M = M_0 \supseteq M_1 \supseteq M_2 \supseteq \cdots$。若对每个$n \ge 0$都有$I M_n \subseteq M_{n+1}$，则称它为$I$-滤过。
:::

::: lean def:acmp-filtration
:::

$I$的幂给出滤过$M_n = I^nM$。子模$N \subseteq M$有两种这样的滤过：其自身的幂$I^nN$，以及诱导滤过$N \cap I^nM$。两者都是$I$-滤过，且$I^nN \subseteq N \cap I^nM$。它们能相差多远，是@sec:acmp-artin-rees的研究内容。

## 由滤过构造的拓扑

设$(M_n)$是$M$的一个滤过。若对每个$x \in U$都存在$n$使得$x + M_n \subseteq U$，则称集合$U \subseteq M$为开集。这在$M$上定义了一个拓扑。每个陪集$x + M_n$都是开集，因为$y \in x + M_n$蕴含$y + M_n = x + M_n$。它的补集是$M_n$的若干陪集之并，所以该陪集也是闭集。加法是连续的，因为$(x + M_n) + (y + M_n) \subseteq x + y + M_n$。

::: definition def:acmp-adic-topology ($I$-进拓扑)
**$I$-进拓扑**：在$A$-模$M$上，由滤过$M_n = I^nM$给出的拓扑。当$M = A$时，它就是环$A$的$I$-进拓扑。
:::

::: lean def:acmp-adic-topology
:::

在$A$中，乘法也是连续的：$(x + I^n)(y + I^n) \subseteq xy + I^n$。映射$A \times M \to M$因同样原因是连续的。@fig:acmp-filtration展示了$0$的邻域$I^nM$。

::: figure fig:acmp-filtration {fig=a7-acmp-filtration width=0.6}
子模$M \supseteq IM \supseteq I^2M \supseteq I^3M$画成围绕$0$的缩小圆盘。点是整数，对于$M = \mathbb{Z}$和$I = (5)$。数字$125$比$0$更接近$25$，而$25$比$5$更接近。
:::

对于$A = \mathbb{Z}$和$I = (10)$，数值$9, 99, 999, \dots$趋近于$-1$，因为$10^n - 1 - (-1) = 10^n \in I^n$。在$k[x]$中，关于$I = (x)$的和$1 + x + \dots + x^{n-1}$满足$(1 - x)(1 + x + \dots + x^{n-1}) = 1 - x^n$。因此它们接近$1 - x$的逆，而$k[x]$并不包含该逆。下一节补充了缺失的极限。

只有当没有非零元素在每个阶上都接近$0$时，极限才唯一。设$K = \bigcap_{n} M_n$。如果$x$和$y$不同且$x - y \notin K$，则存在$n$使得$x - y \notin M_n$，且开集$x + M_n$和$y + M_n$不相交。若$x - y \in K$，则包含$x$的每个开集都包含$y$。因此拓扑是豪斯多夫的，当且仅当
$$ \bigcap_{n \ge 0} M_n = 0 . $$ {#eq:acmp-hausdorff}
对$I$进拓扑，这一条件是$\bigcap_n I^nM = 0$，而@sec:acmp-krull-intersection说明了它何时成立。它在$\mathbb{Z}/6$中当$I = (3)$时不成立，此时对所有$n \ge 1$都有$I^n = I$。它在$I = A \ne 0$时也不成立，此时只有开集$\emptyset$和$A$。

## 稳定滤层

::: definition def:acmp-stable (稳定 $I$-滤子)
$M$的**稳定$I$-滤链**是$I$-滤链$(M_n)$，且存在$c \ge 0$，使得对每个$n \ge c$有$I M_n = M_{n+1}$。
:::

::: lean def:acmp-stable
:::

于是对所有$n \ge 0$都有$M_{n+c} = I^nM_c$。滤过$(I^nM)$在$c = 0$时是稳定的。在$\mathbb{Z}$中取$I = (2)$，链$\mathbb{Z}, \mathbb{Z}, \mathbb{Z}, (2), (4), (8), \dots$在$c = 2$时是稳定的。常值链$M_n = \mathbb{Z}$是$I$-滤过，但不稳定，它的拓扑只有两个开集。

::: proposition prop:acmp-same-topology (稳定滤过给出相同的拓扑)
设$(M_n)$和$(M'_n)$是$A$-模$M$的两个稳定$I$-滤过。则存在$c \ge 0$，使得
$$ M_{n+c} \subseteq M'_n \qquad \text{and} \qquad M'_{n+c} \subseteq M_n \qquad \text{for all } n \ge 0 . $$ {#eq:acmp-bounded}
所以这两个滤过定义$M$上相同的$I$-进拓扑。
:::

::: proof
取$c$使得对所有$n \ge c$有$I M_n = M_{n+1}$和$I M'_n = M'_{n+1}$。由于对所有$n$有$I M'_n \subseteq M'_{n+1}$，且$M'_0 = M$，由归纳得$I^nM \subseteq M'_n$。所以$M_{n+c} = I^nM_c \subseteq I^nM \subseteq M'_n$。另一包含关系由对称性得到。由@eq:acmp-bounded，每个$M'_n$都包含某个$M_m$，反之亦然，所以开集相同。两者之一可以是$(I^nM)$。
:::

::: lean prop:acmp-same-topology
:::

滤过之间相差一个有界的索引平移，这比拓扑相等更强。在$\mathbb{Z}$与$I = (2)$中，链$M_n = (4^n)$给出了$I$-进拓扑，但没有$c$满足对所有$n$成立$(2^{n+c}) \subseteq (4^n)$。

::: check chk:acmp-topology
1. 在 $\mathbb{Z}$ 与 $I = (3)$ 中，$27$、$30$ 和 $80$ 中哪一个最接近 $-1$？
2. 证明：在$\mathbb{Z}$中，$(M_n)$取$M_n = (4^n)$时不是$(2)$-滤过。
3. 设 $I^2 = 0$。描述 $A$ 的 $I$-进拓扑中的开集。
:::
