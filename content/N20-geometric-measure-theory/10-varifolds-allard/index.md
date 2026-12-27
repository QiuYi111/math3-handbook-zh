---
title: 变分集与阿劳德正则性定理
---

将金属丝框浸入肥皂水中再取出，覆盖在框上的薄膜通常由若干光滑的薄层组成，其中三层沿一条边相交。这种薄膜在各个方向上拉力相等，因此处于平衡状态。@fig:vrfd-opening在一维情况下展示了相同的现象。本章研究处于平衡状态的曲面，其形式允许存在边、多重性以及极限情况。

::: figure fig:vrfd-opening {fig=n20-vrfd-opening width=0.95}
(a) 从一个点出发的三条线段，夹角为$120°$。(b) 单位正方形的对角线：四条线段两两正交。两幅图中，沿各线段的单位向量之和都是$0$。(c) 具有相同四个端点、但更短的网络。
:::

该对象是一个*变分场*：一种测度，记录表面出现在何处、出现的频率以及其切平面所指向的方向。本章第一部分研究由平衡条件或曲率上界所推出的结论。第二部分证明了Allard定理。如果一个表面在一个球内看起来几乎像一个平面，那么它在较小的球内是$C^{1,\alpha}$类的图形。

## 目标

学完本章后，你可以：

- 求具有重数的表面的变分场，以及变分场序列的极限；
- 计算线段、网络、光滑曲面和锥体的第一变分；
- 判断一个网络或一个锥是否为静止的；
- 证明单调性公式，并利用它求出面积的密度及下界；
- 提取一个变分场的收敛序列，并说明其极限保持什么。
- 用表面的高度来限制切平面的倾斜程度；
- 用一个利普希茨函数的图形近似一个几乎平坦的变分场，再用一个调和函数近似。
- 证明Allard的正则性定理可由过剩量的衰减性得出。
- 找出例题中的正规点和奇点；
- 对网络和三角化曲面运行下降法，并测试其结果。

## 先决条件

从N6：收敛定理（@thm:mct-fatou，@thm:mct-dominated）以及维塔利的覆盖引理（@thm:ldiff-vitali-lemma）。从N11：Rellich和Kondrachov定理（@thm:esm-rellich-kondrachov）以及Poincaré不等式（@cor:esm-sobolev-poincare）。从N9：调和函数及其平均值（@thm:plp-mean-value）、导数的界（@prop:plp-gradient）以及Weyl引理（@thm:plp-weyl）。

第一章：Radon测度、弱*极限与紧性（@prop:hcov-weak-limits, @thm:hcov-weak-compactness），Riesz对向量测度的表示定理（@thm:hcov-vector-riesz），勒贝格点（@cor:hcov-lebesgue-points）以及密度（@def:hcov-density, @thm:hcov-density-comparison）。第二章：Lipschitz映射的延拓（@thm:lipf-kirszbraun）及其导数（@thm:lipf-rademacher）。第三章：面积公式（@thm:arco-area）和图形的面积（@prop:arco-surfaces）。第四章：可测集（@def:rcfb-rectifiable），其切平面（@thm:rcfb-tangent, @cor:rcfb-locality）以及其上的面积公式（@thm:rcfb-area）。

文本将变分集与有限周长集合（第六章）以及电流（第八章）进行比较，但没有证明使用这些章节的内容。

“第10章”及类似表述指本章内容。始终有 $U$ 是 $\mathbb{R}^n$ 的开子集，且 $m$ 为整数，满足 $1 \le m \le n$。在第10.6至10.8节中，我们取 $m < n$。球体 $B(x, r)$ 是开集，而 $\overline{B}(x, r)$ 是闭集。单位球体在 $\mathbb{R}^m$ 中的体积为 $\omega_m$，且 $\mu \llcorner A$ 是测度 $\mu$ 在集合 $A$ 上的限制。字母 $C$ 表示一个可能随行文变化的常数；我们说明它依赖于什么。
