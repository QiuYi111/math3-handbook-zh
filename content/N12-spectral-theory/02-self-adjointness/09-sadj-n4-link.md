---
title: 斯蒂尔-刘维尔问题
---

## 常规问题作为自伴算子 {#sec:sadj-link-n4 link=N4}

本节为选学内容，与N4第8章相联系，其中利用格林函数求解斯图姆-刘维尔问题。本书其余部分不依赖于此内容。

一个正规的斯蒂尔-刘维尔问题（@def:strm-regular）要求求出$\lambda$和$y \ne 0$，在$-(p y')' + q y = \lambda w y$上满足$[a, b]$，并满足@def:strm-problem的分离条件@eq:strm-conditions。我们取$p = w = 1$；一般情况下，该空间是$L^2([a, b], w \, dx)$。两个端点都是规则的，因此属于极限圆情形。如同@sec:sadj-extensions所述，最小算子$\tau$在$C_c^\infty(a, b)$上的指标为$(2, 2)$，其伴随算子$\tau$在$H^2(a, b)$上定义。N4的拉格朗日恒等式（@prop:strm-lagrange）是带有势函数的边界形式@eq:sadj-boundary-form-interval。

$b$的条件说明$(y(b), y'(b))$是实向量$(\sin\beta, \cos\beta)$的倍数，因此边界形式在$b$处为零，同样地，在$a$处也为零。所以N4第八章中的每一个问题都是一个自伴扩展，且@thm:strm-real-orthogonal由@prop:sadj-resolvent-bound得出。在$[0, 1]$上，角度给出了@sec:sadj-extensions的条件：

1. 狄利克雷：$\alpha = 0$ 和 $\beta = \pi$。
2. 兰兰：$\alpha = \beta = \frac{\pi}{2}$。
3. 兰兰，$u'(0) = h u(0)$和$u'(1) = -h u(1)$：$\cot\alpha = h$和$\cot\beta = -h$。

耦合条件，例如周期性条件，也是自伴的，但N4并未处理这些情况。N4的格林函数（@prop:strm-green-compact）是残差算子的核（$R(z)$），第4章从$R(z)$的紧性再次证明了展开式（@thm:strm-expansion）。韦伊交替定理是处理奇异性问题的关键步骤。

::: check chk:sadj-link-n4
1. 哪些角$\alpha$和$\beta$给出条件$u(0) = 0$和$u'(1) = 0$对$[0, 1]$的要求？
2. 为何在极限圆情形下，正规问题的末端是$b$？
:::
