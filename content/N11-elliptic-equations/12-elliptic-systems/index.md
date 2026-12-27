---
title: 椭圆系统与德·吉奥尔吉反例
---

拉伸一根橡皮条。它变长了，也变薄了。拉力方向只有一个，但橡皮条上的各个点在两个或三个方向上发生移动。因此，位移是具有多个分量的函数，一个分量的方程中包含了其他分量。

每个分量都是类似于本书中方程组的解。我们的定理还成立吗？

::: figure fig:esy-opening {fig=n11-esy-opening width=0.95}
一块长为$3$、高为$1$的板，左侧固定，右侧向下拉。(a) 加载前。(b) 加载后的形状，用$\lambda = \mu$的线性单元计算，并放大位移绘制。水平线变成曲线，板向下移动，也向左、向右移动。
:::

能量法依然有效。弱解、Caccioppoli不等式以及Schauder估计可以推广到系统中，但出现了一个新问题：对于矩阵的矩阵而言，“椭圆”意味着什么？最大值原理不再成立。随之失效的是De Giorgi、Nash和Moser的定理。1968年，De Giorgi本人发现了一个具有有界系数的线性系统，其解却是无界的。

那并非理论的终点。对于一大类非线性系统，其解在某个小闭集之外是光滑的。本章将证明两方面：例子，以及关于该小闭集的定理。

## 目标

学完本章后，你可以：

- 写出系统的弱形式，并判断它在强意义下还是弱意义下是椭圆的；
- 证明系统的能量是强制的；
- 利用 Korn 不等式求解固定弹性体的方程；
- 说明对系统成立的正则性定理及其原因。
- 用手和计算机检查德吉奥吉的例子；
- 证明在每个尺度能量较小的点附近，解是霍尔德连续的，并估计其余部分的大小。

## 先决条件

第三章提供了弱解与泛函 $f - \operatorname{div} F$（@prop:ewk-dual），以及 Lax 与 Milgram 定理（@thm:hilb-lax-milgram）。第四章提供了差商（@prop:edq-quotients）和 Caccioppoli 不等式的证明（@prop:edq-caccioppoli）。第六章提供了振荡积分（@thm:esc-campanato）、迭代引理（@lem:esc-iteration）与 @thm:esc-divergence 的证明。第七章提供了 Gehring 引理（@lem:ecz-gehring）。第二章提供了嵌入（@thm:esm-embedding）与 @cor:esm-sobolev-poincare。我们与 @thm:edg-holder 作比较，但不使用它的证明。N8 提供了 Plancherel 定理（@thm:plch-plancherel）。N6 提供了 Vitali 覆盖引理（@thm:ldiff-vitali-lemma）与 Hausdorff 测度（@def:haus-measure）。

本章中$n \ge 2$，而$N \ge 1$是未知函数的个数。希腊上标绝不是幂：$u^\alpha$是$u$的第$\alpha$个分量。对两个同尺寸的矩阵，$\xi : \eta$是它们对应元素乘积之和，且$|\xi|^2 = \xi : \xi$。对$p \in \mathbb{R}^N$和$q \in \mathbb{R}^n$，矩阵$p \otimes q$的元素为$p^\alpha q_i$。常数$C$可以依赖于$n$和$N$，不再一一说明。
