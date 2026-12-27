---
title: 投影与带空缺的表格
---

C5 中的两种数据科学方法用了同样的思想。

## 随机投影与矩阵补全 {#sec:cpsr-c5-link link=C5}

*随机投影。* Johnson 和 Lindenstrauss 引理（@thm:jll-lemma）用一个随机矩阵把$\mathbb{R}^d$中的$n$个点映到低维空间，并保持所有距离在因子$1 \pm \varepsilon$以内。其证明使用了@lem:cpsr-concentration的尾部界，那里是对卡方变量（@thm:jll-chi-squared）给出的；然后对所有点对取并集界。在那里，向量是点之间有限多个差；这里，向量是无穷多个稀疏向量，所以还需要网作为第三个工具。C5 对单个子空间的情形（@thm:jll-subspace）用了同样的网的论证，其中行数为$\frac{24}{\varepsilon^2} (d \log 9 + \log \frac2\delta)$。@thm:cpsr-gaussian是同时对$\binom Ns$个子空间成立的界。子空间个数的对数就是新增的项$s \log \frac{eN}{s}$。随机符号在这两处都适用（@prop:jll-signs）。

*矩阵补全。* 评分表中有很多空缺，我们想填补它们。如果完整的表是一个低秩矩阵$M$，它就和稀疏向量一样，只有很少的自由度。矩阵$M$的奇异值构成一个稀疏向量，非零奇异值的个数就是秩。奇异值之和即核范数（@def:mcp-nuclear），用来代替 1-范数。恢复问题就是找与已知元素一致、核范数最小的矩阵。

| | 稀疏向量 | 小秩矩阵 |
| --- | --- | --- |
| 什么算“小” | $\lVert x \rVert_0$ | $\operatorname{rank} M$ |
| 凸问题 | 最小的 $\lVert z \rVert_1$ | 最小的 $\lVert Z \rVert_*$ |
| 数据 | $m$个随机内积 | $m$个随机元素 |
| 可能出现的问题 | 零空间中的稀疏向量 | 只有一个大元素的矩阵 |
| 数据个数 | $C k \log \frac Nk$ | $C r (n_1 + n_2) \log^2 n_2$ |

有一个区别很重要。矩阵的元素不是随机混合的。只有一个$1$的矩阵秩为$1$，在看到那个元素之前我们一无所知（@prop:mcp-unrecoverable）。所以，这些测量对所有低秩矩阵并不具有受限等距性质。C5 的定理（@thm:mcp-recovery）还需要对$M$再加一个条件，即非相干性（@def:mcp-incoherence）。向量也是如此：如果只测量$x$的单个元素，只有靠运气才能得到稀疏的$x$。扫描仪之所以幸运，原因就在这里。它测量的是傅里叶系数，而每个系数都是图像所有点的混合。

::: check chk:cpsr-link-c5
1. Johnson 和 Lindenstrauss 引理对$n$个点的多少个差进行了控制？
2. 一个秩为$r$的$n \times n$矩阵有$r(2n - r)$个自由度。将$n = 1000$和$r = 5$的情况与矩阵的总元素个数进行比较。
3. 哪个向量在测量傅里叶系数时起到具有单个$1$的矩阵的作用？
:::
