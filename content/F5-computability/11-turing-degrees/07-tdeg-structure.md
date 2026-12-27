---
title: c.e.度
---

c.e.度位于$\mathbf{0}$与$\mathbf{0}'$之间。若$A$和$B$是c.e.的，则$A \oplus B$也是c.e.的，所以两个c.e.度的并仍是c.e.的。弗里德伯格和穆奇尼克证明这个序不是线性的。他们的方法经过更细致的处理，还能得到更多结论。我们不加证明地陈述三个结果。

::: theorem thm:tdeg-sacks (萨克斯密度定理；陈述) {lean="none: the book states this result without a proof"}
对c.e.度$\mathbf{a} < \mathbf{b}$，存在c.e.度$\mathbf{c}$，满足$\mathbf{a} < \mathbf{c} < \mathbf{b}$[@sacks1964]。
:::

所以$\mathbf{0}$之上没有最小的c.e.度，任意两个c.e.度$\mathbf{a} < \mathbf{b}$之间都有无穷多个c.e.度。其证明使用可能被损伤无穷多次的要求。一年之前，萨克斯证明了*分裂定理*：每个c.e.度$\mathbf{b} > \mathbf{0}$都是两个不可比的c.e.度的并，且这两个度都小于$\mathbf{b}$[@sacks1963]。

::: theorem thm:tdeg-minimal-pair (极小对；陈述) {lean="none: the book states this result without a proof"}
存在c.e.度$\mathbf{a}, \mathbf{b} > \mathbf{0}$，使得$\mathbf{0}$是同时低于两者的唯一度[@lachlan1966；@yates1966]。
:::

这样的$\mathbf{a}$和$\mathbf{b}$构成一个*极小对*。在极小对中，若一个集合既能由度为$\mathbf{a}$的集合计算，又能由度为$\mathbf{b}$的集合计算，则它是可判定的。拉克兰和耶茨各自独立得到这个结果。关于c.e.度的许多问题仍未解决，可计算性理论研究生卷讨论了无限损伤方法。

::: check chk:tdeg-structure
1. 是否存在c.e.度$\mathbf{c}$满足$\mathbf{0} < \mathbf{c} < \mathbf{a}$，其中$\mathbf{a} = \deg(A)$，且$A$是@thm:tdeg-friedberg-muchnik中的集合？
2. 极小对能包含$\mathbf{0}'$吗？
3. $\mathbf{0}'$是两个不可比的c.e.度的并吗？它们严格小于$\mathbf{0}'$吗？
:::
