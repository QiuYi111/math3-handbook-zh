---
title: 遍历性、弱混合与混合
---

往一杯咖啡里倒入牛奶并搅拌。很快，每一勺里都有相同比例的牛奶。如果你只是转动杯子，牛奶就会绕着转，永远保持一个白色斑点。@fig:wmx-opening展示了环面上的两种映射，它们分别做了这两件事。两者都保持面积，而且都是遍历的。区别在哪里？

::: figure fig:wmx-opening {fig=n16-wmx-opening width=0.95}
一个圆盘经过$0$、$2$、$4$和$8$步后的情况。上图：猫映射，最后正方形中有$4000$个圆盘的点。下图：环面平移。
:::

本章将$T^{-n}B$这个在时间$n$处于$B$中的点集，与一个起点集合$A$进行比较。遍历性说明，在$n$的平均意义下，这两个集合是相互独立的。混合性说明，随着$n$的增长，它们会变得相互独立。两者之间还存在弱混合性，其中在几乎所有的时刻都成立独立性。它是传递到乘积和多次迭代中的性质，而第11章中塞梅雷迪定理的证明需要这一性质。

## 目标

学完本章后，你可以：

- 从矩阵出发判断一个马尔可夫移位或环面映射是否是遍历的或混合的；
- 使用五种弱混合形式，找出阻止它的特征函数；
- 求沿若干次映射幂的平均值的极限；
- 通过切割与堆叠构造兰兰映射，并证明它弱混但不混。
- 精确计算相关性，并通过样本计算相关性。

## 先决条件

第一章你需要了解系统及其例子（@def:mps-system、@thm:mps-toral、@def:mps-markov），算子$U_T$（@def:mps-koopman）以及遍历性的形式（@thm:mps-ergodic-forms）。第二章你需要了解罗克林塔（@thm:prc-rokhlin），第三章需要了解平均遍历定理（@thm:bkh-von-neumann）。N6 提供了有限测度的唯一性定理（@thm:salg-uniqueness）和福比尼定理（@thm:fub-fubini），N7 提供了紧算子及其谱定理（@prop:fred-ideal、@thm:cst-spectral）。A1 和 A2 包含佩龙定理以及不可约和原始矩阵（@thm:perron-positive、@def:man-irreducible、@def:man-primitive）。P1 包含马尔可夫链的平稳分布（@thm:stationary-exists-unique），P3 包含有限部分的逼近（@lem:indep-approximation）。

本章中$(X, \mathcal{B}, \mu, T)$是一个系统，因此$\mu(X) = 1$。本章中的定理无需可逆映射或标准空间，除非我们特别说明。当只有一个映射时，我们用$U$表示$U_T$。$L^2 = L^2(\mu)$中的所有函数都是复值的，且$\langle f, g \rangle = \int f \overline{g} \, d\mu$。
