---
title: 补充阅读
---

## 历史背景

1901年，庞加莱提出：一个三次曲线至少需要多少个有理点，使得其弦与切线可以生成其余所有点@poincare1901。他并不知道这个数量是否是有限的。

莫德尔于 1922 年证明了它是有限的@mordell1922。他的证明把通过倍点进行降维和对数值大小的界结合起来，这正是@sec:mord-descent中的下降定理。他还猜想，亏格至少为 2 的曲线只有有限多个有理点；这个猜想由法尔廷斯于 1983 年证明。

兰兰1929年的论文将该定理推广到数域以及任意亏格的曲线的雅可比簇@weil1929。涅尔在阿贝尔簇上构建了典范高度，作为每个绝对值对应的一个局部项的和@neron1965。泰特通过$h(2^nP)/4^n$的极限给出了更简洁的构造，该构造见于@sec:mord-canonical。西尔弗曼与泰特在本章中给出了具有一个阶为2的有理点的曲线的完整证明@silvermantate2015，第3章。

## 延伸内容

第五章把@sec:mord-weak变成了计算秩的方法，并用局部检验排除候选点。第九章把@prop:mord-two-isogeny的 2-同源放入同源与对偶同源的理论中。典范高度与调节子将在伯奇和斯温纳顿-戴尔猜想中再次出现。

## 其他书籍

[@silvermantate2015，第 3 章]用相同的下降法和相同的 2-同源证明莫德尔定理。[@silverman2009，第 VIII 章]证明数域上的弱莫德尔–韦伊定理（第 VIII.1 节）、莫德尔–韦伊定理（第 VIII.6 节）以及典范高度的性质（第 VIII.9 节）。

在 Mathlib@mathlib2026中，`AddCommGroup.fg_of_descent` 和 `AddCommGroup.fg_of_descent'` 是 @thm:mord-descent 的两种版本。点的朴素高度是 `WeierstrassCurve.Affine.Point.naiveHeight`，它的有限性性质是 `WeierstrassCurve.Affine.finite_naiveHeight_le`，而 `WeierstrassCurve.Affine.approx_parallelogram_law` 是 @prop:mord-canonical-quadratic 的 (d) 部分所用的近似平行四边形法则。

## 链接

A3章给出了有限生成阿贝尔群的结构（@thm:fab-structure），这使得莫德尔定理变为@eq:mord-structure。A5章第8节说明，$x^n - a$的一个根在伽罗瓦群作用下会变为一个单位根（@thm:kumm-pure），这是@lem:mord-kernel的模型。T1章第9节陈述了下降原理（@prop:dio-descent）：解集上的高度递减会迫使解集为空。@thm:mord-descent利用高度递减达到一组有限生成元。
