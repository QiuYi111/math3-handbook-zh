---
title: 补充阅读
---

## 历史

Koopman于1931年把哈密顿力学中的流写成了一族酉算子@koopman1931。次年，冯·诺依曼把这一方法发展成一套理论@vonneumann1932b。算子$U_T$以Koopman命名。

Halmos和冯·诺依曼于1942年刻画了与带勒贝格测度的区间同构的概率空间@halmosvonneumann1942。Rokhlin于1949年也允许至多可数个具有正质量的点@rokhlin1949。Halmos的综述介绍了1949年该理论的状况@halmos1949。

Rényi研究了包含二进制数字、连分数以及非整数底$\beta$的数字展开@renyi1957。Parry求出了$x \mapsto \beta x \bmod 1$的不变密度公式@parry1960。

乌拉姆的方法是他在《问题集》一书中提出的[@ulam1960]。李于1976年证明，对于具有$\lvert T' \rvert > 2$和一个不变密度的分段光滑映射，该方法收敛[@li1976]。

Boole于1857年发现$x \mapsto x - \frac1x$不改变直线上的积分@boole1857。Adler和Weiss于1973年证明了博勒映射对直线上的勒贝格测度是遍历的@adlerweiss1973。我们对@exr:mps-boole-ergodic的解答不是他们的证明。

## 它去了哪里

第2章讨论一个点返回集合的频率，第3章证明轨道上的平均收敛。第4章说明猫映射是遍历的，并且是混合的。第6章会再次出现高斯映射及其转移算子，第7章出现算子$U_T$。第9章定义两个系统何时同构。

## 其他书籍

Einsiedler和Ward在著作@einsiedler2011的第2.1、2.3和2.4节中讨论了保测映射、遍历性以及算子$U_T$。Walters在第1章@walters1982、Petersen在第1、2章@petersen1983中讨论了保测映射和遍历性。Viana和Oliveira的著作@viana2016在第1.3节中有许多例子，第2.4节讨论自然扩张，第7.3节讨论区间交换。

在Mathlib中，`MeasureTheory.MeasurePreserving`是@def:mps-system中保测映射的概念，`Ergodic`对应@def:mps-ergodic。定理`AddCircle.ergodic_add_left`和`AddCircle.ergodic_nsmul`包含我们关于无理旋转和二倍映射的结果[@mathlib2026]。
