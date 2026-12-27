---
title: 上尾
---

詹森不等式界定的是事件计数等于$0$的概率，同样的方法也界定计数远小于其均值的概率（@exr:jsn-lower-tail）。它对计数远大于其均值的概率不作任何说明。本节说明上尾为何更难处理，并指出本章未涵盖的内容。

## 三角形计数的上尾

设$X$为$G(n, p)$中三角形的个数，$\mu = \binom{n}{3} p^3$和$\Delta = 3(n - 3) p^2 \mu$如@ex:jsn-triangles中所示。@exr:jsn-lower-tail的下尾界给出：对固定的$t \in (0, 1]$，
$$ \mathbb{P}\big( X \le (1 - t) \mu \big) \le \exp\Big( -\frac{t^2 \mu^2}{2 (\mu + \Delta)} \Big) = \exp\big( -\Theta\big( \min(n^3 p^3, \, n^2 p) \big) \big) . $$
对于上尾$X \ge (1 + \eta) \mu$，当$\eta > 0$固定时，这种形式的界不成立。一小部分顶点就能承载许多三角形。如果某$s$个顶点张成一个含$\binom{s}{3} \ge \eta \mu$个三角形的团，那么$X \ge (1 + \eta)\mu$很可能发生。这需要$s$的量级为$np$，而该团的概率为$p^{\binom{s}{2}} = e^{-\Theta(n^2 p^2 \ln(1/p))}$。对于$p = n^{-a}$且$0 < a < 1$的情形，这远大于下尾的界。

S. Janson 和 A. Ruciński 把这个问题称为臭名昭著的上尾问题，并比较了处理它的各种方法[@jansonrucinski2002]。对于$p = n^{-a}$中固定$a \in (0, 1)$和固定$\eta > 0$的情形，答案是
$$ -\ln \mathbb{P}\big( X \ge (1 + \eta) \mu \big) = \Theta\big( n^2 p^2 \ln n \big) . $$
S. Chatterjee [@chatterjee2012] 以及独立地 B. DeMarco 和 J. Kahn [@demarcokahn2012] 在 2012 年证明了该概率的上界。该概率的下界就是上面的团给出的。所以同一个计数的两个尾部，其指数阶不同。

## 独立变量的多项式

计数$X$是边指示变量的$3$次多项式。J. H. Kim 和 V. Vu 用一个界估计这类多项式的上尾，该界用其偏导数的均值表示[@kimvu2000]。对于三角形计数，他们的界弱于上面的结果，但它适用于任意固定次数且系数非负的多项式。

## 本章未涉及的内容

泊松范式有定量形式。Stein–Chen 方法对固定的$n$界定计数分布与泊松分布之间的总变差距离。稀疏随机图的色数具有强集中性：E. Shamir 和 J. Spencer 证明它只取很少几个值[@shamirspencer1987]，而 T. Łuczak 证明当$a > 5/6$时它在$p = n^{-a}$中只取两个值[@luczak1991]。D18《随机图》卷讨论了这些主题以及$G(n, p)$的演化。

::: check chk:jsn-limits
1. 对于$p = n^{-1/3}$，比较三角形计数两个尾部的指数$n^2 p$和$n^2 p^2 \ln n$。
2. 一个包含$s$个顶点的完全图包含多少个三角形？
3. 为什么詹森不等式不能界定$\mathbb{P}(X \ge 2\mu)$？
:::
