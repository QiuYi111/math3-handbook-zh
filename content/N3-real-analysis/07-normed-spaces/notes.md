---
title: 补充阅读
---

## 历史

一致收敛是因一个错误而进入分析的。1821年，Augustin-Louis Cauchy 在《分析教程》中声称，连续函数项收敛级数的和是连续的[@cauchy1821; @bradley2009]。N1 说明，和在跳跃处不连续的正弦级数否定了这一说法。1847年，Philipp Ludwig von Seidel 和 George Gabriel Stokes 各自考察了这类级数在跳跃点附近的行为。他们各自用自己的语言发现，那里的收敛变得任意慢[@viertel2021]。这正是@thm:nsp-uniform-limit中一致条件失效的地方。

Karl Weierstrass 从1856年起在柏林的讲课中，使一致收敛成为一个标准概念[@oconnor1998w]。他的一篇关于幂级数的文章署明日期为1841年，并使用了这一术语，但直到他的文集出版才印行。Klaus Viertel 通过 Weierstrass 学生的笔记追溯了这一概念，并论证该文最终成文远晚于1841年[@viertel2021]。Ulisse Dini 在其1878年的书中对区间证明了@prop:nsp-dini中的定理[@oconnor2000u]。

带范数的函数空间出现于二十世纪最初几十年。Frigyes Riesz 在取最大值范数的连续函数空间中研究了方程$x - Tx = y$，其中$T$把单位球映射到紧集。他1918年的论文包含@thm:nsp-riesz-lemma中的引理和@cor:nsp-compact-ball的结果[@riesz1918]。Stefan Banach 在其1922年印行的学位论文中给出了完备赋范空间的公理[@banach1922]。Hans Hahn 和 Norbert Wiener 几乎同时开始研究赋范空间，Albrecht Pietsch 讲述了这些研究线索如何汇合[@pietsch2007]。Banach 的论文还证明了第八章的压缩映射原理。1935年，Pascual Jordan 和 John von Neumann 弄清了哪些范数来自内积：满足平行四边形法则的范数[@jordanvonneumann1935]，如@exr:nsp-parallelogram所示。

## 后文走向

第八章在完备度量空间中证明压缩映射原理，并用于连续函数巴拿赫空间：Neumann 级数、积分方程以及 Picard–Lindelöf 定理。第九章利用$C[0, 1]$的完备性，证明大多数连续函数在任何点都没有导数。第十章用 Arzelà–Ascoli 定理求出$C(K)$中的紧集，回答了该空间中@cor:nsp-compact-ball的问题。第十一章把巴拿赫空间之间映射的导数定义为$L(V, W)$中的元素。第十四章在$C(K)$中证明 Stone–Weierstrass 定理，并利用@exr:nsp-riesz-best的紧性求多项式最佳逼近。在 N 卷中，测度论那一卷构造巴拿赫空间$L^p$，它是$C[a, b]$在范数$\lVert f \rVert_p$下的完备化。泛函分析那一卷 N7 一般地研究巴拿赫空间和有界线性映射。它讨论对偶空间，例如@exr:nsp-dual-c0的对偶$c_0$，Hahn–Banach 定理，以及 Riesz 的紧算子。

## 其他书籍

[@rudin1976，第7章] 讨论一致收敛、它与积分和导数的关系，以及带上确界范数的空间$C(X)$。[@pugh2015，第4章] 讨论函数空间，包括一致收敛、M 判别法和 Dini 定理，并配有许多图。[@tao2016b，第3、4章] 讨论度量空间之间映射的一致收敛，以及一致度量。[@searcoid2006] 讨论赋范空间和函数空间的完备性，例子很多。Mathlib 从`NormedAddCommGroup`和`NormedSpace`构造赋范空间。一致收敛对应`TendstoUniformly`和`TendstoUniformlyOn`，`TendstoUniformly.continuous`对应@thm:nsp-uniform-limit，`UniformCauchySeqOn`对应@def:nsp-uniformly-cauchy。有界连续函数是`BoundedContinuousFunction`，由实例`BoundedContinuousFunction.instCompleteSpace`知其完备。M 判别法是`tendstoUniformlyOn_tsum`，Dini 定理是`Monotone.tendstoUniformly_of_forall_tendsto`。有界线性映射是`ContinuousLinearMap`，其范数是`ContinuousLinearMap.opNorm`，界是`ContinuousLinearMap.opNorm_le_bound`。有限维情形下，`LinearMap.continuous_of_finiteDimensional`和`FiniteDimensional.complete`给出@cor:nsp-finite-dim，Riesz 引理是`riesz_lemma`。算子的指数是`NormedSpace.exp`[@mathlib2026]。
