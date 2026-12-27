---
title: 网与滤子：同一种理论
---

前两节曾两次证明相同的定理。本节说明原因：每一个网都对应一个滤子，每一个滤子都对应一个网，且它们具有相同的极限点和相同的聚点。

*网的滤子。* 设$(x_d)_{d \in D}$为$X$中的网。它的*尾部*是集合$T_d = \{ x_e : e \ge d \}$。它们非空，且若$f$是$d$和$d'$的上界，则$T_d \cap T_{d'} \supseteq T_f$。因此尾部构成滤子基，它生成的滤子称为该网的*尾部滤子*。集合$A$属于该滤子，当且仅当$A$包含某个尾部，即该网最终进入$A$。@fig:fil-tails画出了平面中一个序列的尾部。

::: figure fig:fil-tails {fig=g1-fil-tails width=0.85}
序列的尾部$x_n = (1/n) (\cos n, \sin n)$螺旋趋近于原点。尾部$T_1$、$T_3$和$T_6$从外向内以较深的色调绘制，并标出其凸包。每个尾部包含下一个尾部，且每个关于原点的圆盘都包含一个尾部；虚线圆盘包含$T_6$。
:::

*滤子的网。* 设$\mathcal{F}$是$X$上的滤子。设$D_{\mathcal{F}}$是数对$(x, A)$的集合，其中$A \in \mathcal{F}$且$x \in A$，并规定当$B \subseteq A$时$(x, A) \le (y, B)$。这个关系是自反且传递的。两个数对$(x, A)$和$(y, B)$有上界$(z, A \cap B)$；因为对任意$z$，它在非空集合$A \cap B$中。所以$D_{\mathcal{F}}$是有向集。$\mathcal{F}$的*网*是网$x_{(x, A)} = x$，以$D_{\mathcal{F}}$为索引。每个索引包含一个点和包含该点的“大集”，而更靠后的索引对应更小的“大集”。

::: theorem thm:fil-nets-filters (网与滤子) {lean="none: this library has only the filter of a net, not the net of a filter"}
1. 一个网收敛于$x$当且仅当它的尾滤子收敛于$x$，且$x$是该网的聚点当且仅当它是其尾滤子的聚点。
2. 滤子$\mathcal{F}$的网，其尾部滤子就是$\mathcal{F}$。
3. 一个滤子收敛于$x$当且仅当它的网收敛于$x$，且二者具有相同的聚点。
4. 子网的尾部滤子包含网的尾部滤子。
:::

::: proof
1. 网收敛于$x$，是指它最终处于每个$N \in \mathcal{N}(x)$中，即每个$N$都属于尾部滤子。网以$x$为聚点，是指每个$N$都与每个尾部$T_d$相交。滤子的每个成员都包含一个尾部，所以这等价于每个$N$都与滤子的每个成员相交。

2. $\mathcal{F}$的网在索引$(x, A)$处的尾部，是满足如下条件的点$y$的集合：对某个$B \in \mathcal{F}$，$y \in B \subseteq A$。取$B = A$时，它就是$A$。因此尾部恰好是$\mathcal{F}$的成员，它们生成$\mathcal{F}$。

3. 这由第1部分和第2部分得出。

4. 这是@exr:fil-nets-filters-proof。
:::

两种语言表达相同的内容，且其中一个中的每一个定理在另一个中都有证明。@fig:fil-correspondence绘制了两者之间的两个映射。从滤子到网再返回的映射，根据第2部分得到相同的滤子。从网到滤子再返回的映射，会得到一个新的网，具有新的索引，但其尾部滤子相同，因此极限也相同。

::: figure fig:fil-correspondence {fig=g1-fil-correspondence width=0.9}
网与滤子之间的两个映射。网映到它的尾部滤子，滤子映到它的网，该网以数对$(x, A)$（其中$x \in A \in \mathcal{F}$）为索引。滤子到网再回到滤子是恒等映射。网到滤子再回到网，得到的网具有相同的尾部滤子。
:::

下表列出了两种语言的词汇，针对网$(x_d)_{d \in D}$及其尾部滤子$\mathcal{F}$。

| 网 | 滤子 |
| --- | --- |
| 网最终处于$A$中 | $A \in \mathcal{F}$ |
| 网经常处于$A$中 | $A$与$\mathcal{F}$的每个成员都相交 |
| $x_d \to x$ | $\mathcal{N}(x) \subseteq \mathcal{F}$ |
| $x$是聚点 | 对每个$A \in \mathcal{F}$，$x \in \overline{A}$ |
| 子网 | 更细的滤子 |
| 网$(f(x_d))$ | 像滤子$f(\mathcal{F})$ |
| 普遍网（@sec:fil-ultrafilters） | 超滤子 |

每种语言各有用途。网看起来像序列，所以在 N3 的证明中，若把$n$读作$d$，往往就得到用网写的证明。滤子是$\mathcal{P}(X)$的子集，所以$X$上的滤子构成一个集合，可按包含关系排序，用佐恩引理可以找到极大滤子。$X$中的网不构成集合，因为它们的索引集可以任意大。滤子所需的“选择”也更少：@thm:fil-closure-nets在每个邻域中选了一个点，而@thm:fil-closure-filters的第1部分什么也没有选。由于这些原因，布尔巴基以及后来的 Mathlib 以滤子作为极限的语言，而许多分析学家则使用网。

::: check chk:fil-nets-filters
1. 网$(\alpha)_{\alpha < \omega_1}$在$[0, \omega_1]$中的尾滤子是什么？它收敛吗？
2. 求从某个下标起恒为$a$的网的尾部滤子。
3. 设$\mathcal{F} = \mathcal{N}(0)$在$\mathbb{R}$上。给出$\mathcal{F}$的网中位于索引$(1, (-2, 2))$之后的索引。
:::
