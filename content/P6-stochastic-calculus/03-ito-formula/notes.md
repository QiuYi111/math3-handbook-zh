---
title: 补充阅读
---

## 历史

伊藤于1951年证明了该公式，适用于形如$X_t = X_0 + \int_0^t a_s \, dB_s + \int_0^t b_s \, ds$的过程和具有连续导数的函数$f(t, x)$[@ito1951]。Kunita和Watanabe于1967年将其推广到连续平方可积鞅与有限变差过程，并用协变差代替$dt$，即@thm:itof-ito的形式[@kunitawatanabe1967]。McKean在1969年的著作中介绍了这一微积分及其在多维布朗运动中的应用[@mckean1969]。Doléans-Dade于1970年引入了半鞅的指数$\mathcal{E}(X)$（也适用于含跳跃的情况），并证明它是$Z = 1 + \int Z \, dX$的唯一解[@doleansdade1970]；对连续的$X$，这就是@thm:itof-exponential。

## 本章的去向

第4章利用第3.5节的指数鞅和伊藤公式，证明了莱维特征定理：一个连续局部鞅$M$，若其二次变差为$\langle M \rangle_t = t$，则该过程是布朗运动。这证明了过程$W$是@eq:itof-bessel的布朗运动。同一章将伊藤公式应用于$\lvert M \rvert^p$，得到了伯克霍尔德-戴维斯-古恩迪不等式。第5章求解方程$dX = \sigma(X) \, dB + b(X) \, dt$，伊藤公式是处理其解的每一步计算的工具，如第3.7节所示。第7章将$\mathcal{E}(L)$作为测度变换的密度；$\mathbb{E} \mathcal{E}(L)_t = 1$是否成立，即@thm:itof-exponential第2部分的问题，决定了该变换是否可行。第9章将公式推广到$f(x) = \lvert x \rvert$，其中二阶导数为点质量，且多出一项为局部时间。第11章将@cor:itof-time应用于期权价格的计算，第12章将@prop:itof-heat转化为费曼-卡克公式。@prop:itof-heat的反向热方程是第5章N9热方程在时间反向后的形式。

## 其他书籍

[@karatzasshreve1991，第3.3节] 用泰勒公式和局部化方法证明连续半鞅的公式，并在第3.3节讨论贝塞尔过程。[@revuzyor1999，第四章] 用乘积法则和多项式逼近证明该公式，做法与本章相同；[@revuzyor1999，第十一章] 深入研究了贝塞尔过程和平方贝塞尔过程。[@legall2016，第五章] 给出了该公式的简短证明，并进一步讨论指数鞅和莱维特征定理。

Mathlib 用`Polynomial.hermite`表示概率论中的埃尔米特多项式，并给出`Polynomial.hermite_eq_deriv_gaussian`，用高斯密度的导数来表示这些多项式。在本卷所用的提交版本中，Mathlib 还没有随机积分和伊藤公式[@mathlib2026]。在 Mathlib 之外，Degenne、Ledvinka、Marion 和 Pfaffelhuber 在 Lean 中构造了布朗运动[@degenneledvinkamarionpfaffelhuber2025]，Coelho 在他们的工作基础上构造了关于布朗运动的伊藤积分[@coelho2026]。截至 2026-12-24，这两项工作都是未经同行评审的预印本。@exr:itof-discrete-product在 Lean 中证明了@thm:itof-product背后的代数恒等式。
