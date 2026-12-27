---
title: 链接：度量空间的完备化
---

N3 通过添加柯西序列的极限来完备化度量空间。熟悉 N3 的读者可以看出，本章对由理想给出的距离做同样的事。其他各节不依赖本节。

## 理想的距离 {#sec:acmp-link-n3-distance link=N3}

设$M$是$A$-模，且满足$\bigcap_n I^nM = 0$。对于$x \neq y$，存在一个最大的$n \ge 0$，使得$x - y \in I^nM$成立。记
$$ d(x, y) = 2^{-n} \quad \text{for } x - y \in I^nM , \; x - y \notin I^{n+1}M , \qquad d(x, x) = 0 . $$ {#eq:acmp-distance}
当$x - y \notin IM$时，有$n = 0$和$d(x, y) = 1$，因为$I^0M = M$。若$x - y \in I^mM$和$y - z \in I^nM$，则$x - z \in I^{\min(m, n)}M$。所以$d(x, z) \le \max(d(x, y), d(y, z))$，且$d$是超度量（@def:ms-ultrametric）。若交集不是$0$，当$x - y$属于交集时令$d(x, y) = 0$。那么不同点的距离可以是$0$，且$d$只是伪度量。

以$x$为中心、半径为$2^{-n}$的闭球是陪集$x + I^nM$，所以$d$给出$I$-进拓扑。对$\mathbb{Z}$和$I = (5)$，这些球构成@fig:acmp-metric的树。距离为$2^{-n}$，其中 N3 的 5-进距离（@def:ms-p-adic）为$5^{-n}$。两者的球相同，柯西序列也相同。把$2$换成任何大于$1$的底数，得到的球仍相同。

::: figure fig:acmp-metric {fig=a7-acmp-metric width=0.85}
$\mathbb{Z}$上由$I = (5)$给出的树状距离，其中一些整数作为叶子。两个叶子之间的距离取决于它们的路径在何处相交。模$25$同余的两个整数之间的距离至多为$1/4$。
:::

$M$中的序列$(m_n)$是柯西序列（@def:cmpl-cauchy）——条件是：对每个$n$，充分靠后的项模$I^nM$都相同。于是对每个$n$都有一个类$x_n \in M/I^nM$，且$(x_n)$是$\hat{M}$的元素。反过来，对$\hat{M}$的元素$(x_n)$，类$x_n$中任取的$m_n \in M$构成柯西序列。两个柯西序列在 N3 的完备化（@def:cmpl-completion）中有相同极限，当且仅当它们给出相同的$(x_n)$。因此度量空间$M$的完备化是模$\hat{M}$。其距离为@eq:acmp-distance，其中用$\hat{M} \to M/I^nM$的核替代$I^nM$。在这个距离下，$\hat{M}$总是完备度量空间。当$I$有限生成时，由@prop:acmp-complete，它就是$\hat{M}$的$I$进距离。

取$\mathbb{Z}$和$(p)$，得到N3的环$\mathbb{Z}_p$（@def:cmpl-p-adic-numbers）。在@prop:cmpl-hensel-five中，按@sec:acmp-opening的步骤找到了$x^2 + 1$在$\mathbb{Z}_5$中的根。模$p^n$的提升，每步求出一位，就是T1中的@thm:zn-hensel。
