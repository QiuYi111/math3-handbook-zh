---
title: 有向相交理论与庞加莱–霍普夫定理
---

梳一下球面，总有地方头发会竖起来。在环面上画箭头，则不需要这样的地方。沿着两条闭合的线圈走，一个含两个积分的公式会告诉你，一条绕另一条多少圈。答案分别是整数$2$、$0$，比如$-3$。每一个都来自带符号的交叉，如@fig:oint-opening中所示。哪些流形上有无零点的箭头场？为什么带符号计数的零点个数只取决于形状？

::: figure fig:oint-opening {fig=g9-oint-opening width=0.9}
有向曲线$X$与有向直线$Z$的每个交点，如果$X$从左到右，符号为$+1$；否则为$-1$。（a）在平面上，总和为$0$。（b）在画成把对边粘合起来的正方形的环面上，弯曲曲线的总和为$1 - 1 + 1 = 1$。
:::

本章用符号来计数。第三章的计数是奇偶性，有了定向就变成整数。这个整数可以分类映到球面的映射，可以从场的零点算出欧拉示性数，还可以度量两条曲线怎样链接。

## 目标

学完本章后，你可以：

- 给子流形的原像定向，并计算边界带来的符号；
- 从一个横截图中计算交数、次数和自交数；
- 判断两个映射是否同伦，以及一个映射是否可从边界延拓；
- 求向量场的一个零点的索引，并利用索引之和计算$\chi(M)$或证明零点存在；
- 将交数转化为形式乘积的积分；
- 根据映射在上同调上的作用，带符号地计算映射不动点的个数。
- 用三种方法计算链接数：作为次数、用边界曲面，以及从图中计算。

## 先决条件

从第二章需要带边界的原像（@thm:trnv-preimage-boundary）、横截性定理（@thm:trnv-homotopy、@cor:trnv-fixed-boundary、@thm:trnv-parametric）、光滑逼近（@thm:trnv-whitney-approximation）以及紧子流形的管状邻域（@lem:trnv-compact-tube）。从第三章需要模$2$计数的概念（@def:mint-intersection-number、@thm:mint-homotopy）。从G4需要定向与边界定向（@def:stk-boundary-orientation）、斯托克斯定理（@thm:stk-stokes）、带庞加莱对偶的德拉姆上同调（@prop:drc-poincare-duality）以及映射度（@def:drc-degree）。从G5需要基本类（@thm:pdual-fundamental-class）和勒夫谢茨数（@def:lef-number）。
