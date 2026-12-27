---
title: 补充阅读
---

## 历史

莫里斯·弗雷歇在1906年的论文中根据性质在抽象集合上定义了距离，并研究了带有这类距离的函数空间[@frechet1906]。弗里吉斯·里斯于1910年引入了$L^p$空间[@riesz1910]。

史蒂芬·巴拿赫1922年的论文以完备赋范空间的公理为起点[@banach1922]。汉斯·哈恩和诺伯特·维纳大约同时给出了类似的定义[@pietsch2007]。巴拿赫1932年的书[@banach1932]汇集了本章中的序列空间和函数空间。书中提出了两个问题：每个可分的巴拿赫空间是否都有基？哪些空间彼此同构？

尤利乌什·绍德尔于1927年定义了基，并证明@sec:bsp-bases的帽函数构成$C[0, 1]$的一个基[@schauder1927]。詹姆斯·克拉克森于1936年定义了一致凸空间，并证明了他关于$L^p$的不等式[@clarkson1936]。帕斯夸尔·约尔当和约翰·冯·诺依曼于1935年证明：范数来自内积，当且仅当它满足平行四边形法则[@jordanvonneumann1935]；第二章用到了这一结论。佩尔·恩弗洛于1973年构造了一个可分巴拿赫空间，它不具有逼近性质，因而也没有基[@enflo1973]。皮奇的书完整讲述了这段历史[@pietsch2007]。

## 后续安排

第二章研究范数来自内积的空间，其中@thm:bsp-nearest-point成为投影定理。第三章研究本章各空间之间及与其对偶空间之间的有界算子，第四章用 Hahn-Banach 定理延拓泛函。第五章将 Baire 范畴定理应用于巴拿赫空间，5.6 节再次讨论补子空间。7.7 节研究极值点，并证明$c_0$不与任何对偶空间等距同构。

## 推荐书目

[@folland1999，第5章]简要介绍赋范空间和有界算子。[@brezis2011，第3、4章]证明$L^p$的一致凸性，并用它证明自反性。[@albiackalton2016，第1、2章]研究 Schauder 基，再借助基研究空间$c_0$和$\ell^p$。

在 Mathlib [@mathlib2026] 中，空间$\ell^p$就是`lp`，由`lp.completeSpace`证明其完备；$c_0$是$\mathbb{N}$上`ZeroAtInftyContinuousMap`的空间。商范数由`Submodule.Quotient.normedAddCommGroup`给出，类【x】的范数由`quotient_norm_mk_eq`给出，`Submodule.Quotient.completeSpace`给出@thm:bsp-quotient-banach。完备化是`UniformSpace.Completion`，它带有`NormedSpace`实例。严格凸空间和一致凸空间分别是`StrictConvexSpace`和`UniformConvexSpace`，闭补子空间是`Submodule.ClosedComplemented`，Schauder 基是`SchauderBasis`，同构是`ContinuousLinearEquiv`。Mathlib 目前还没有 Faber-Schauder 系统。
