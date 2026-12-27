---
title: 双曲曲面与富克斯群
---

几乎每个黎曼面都是单位圆盘除以一个自同构群所得的商。本章研究这些群。用同一个多边形（@fig:fuch-opening）的若干副本铺满单位圆盘，就显示出一个群：群的元素移动这些铺块，而把其中一块的边粘合起来就得到曲面。铺块的角决定面积和亏格。同样的方法适用于模群及其子群，它们的商是模曲线。

::: figure fig:fuch-opening {fig=g6-fuch-opening width=0.75}
用内角为$\frac{\pi}{4}$的正八边形铺满圆盘。在双曲度量下，所有八边形都全等。将阴影八边形的边粘合起来，得到一个亏格为$2$的曲面。
:::

10.1节计算多边形的面积并举出八边形的例子。10.2节定义富克斯群。10.3节为每个群找一块铺块，10.4节则对每个具有恰当角的多边形给出对应的群。10.5节计算铺块的面积并求出面积最小的情形。10.6节把商空间变成黎曼面，并计算模曲线的亏格。10.7节问亏格为$g$的曲面有多少个。10.8节给出与模形式的联系，10.9节给出与G2铺砌的联系。

## 目标

学完本章后，你可以：

- 由测地多边形的角计算它的面积；
- 判定$\operatorname{PSL}(2, \mathbb{R})$中元素的类型，并解释什么是离散群；
- 求狄利克雷域，并用手工和 Go 程序包`fuchsian`把一点约化到模域；
- 用庞加莱定理证明边配对的多边形是一块铺块；
- 由符号计算面积，并用它证明赫尔维茨界；
- 计算模曲线的亏格。
- 描述所有环面的集合，并数出高亏格曲面的参数个数。

## 预备知识

本卷需要双曲度量与商空间的列表（@prop:unfm-hyperbolic-metric、@thm:unfm-quotients）、黎曼-赫尔维茨公式（@thm:brc-riemann-hurwitz）、赫尔维茨界的各种情形列表（@thm:brc-hurwitz-bound）以及大次数情形下的黎曼-罗赫定理（@prop:rroc-large-degree）。从N5需要莫比乌斯映射的类型（@thm:conf-types）和$j$不变量及其格（@def:ell-j-invariant、@prop:ell-similar-lattices）。从G5需要覆叠映射与提升（@cor:covr-simply-connected-lift）以及由多边形粘成的曲面（@prop:svk-surfaces、@thm:cw-classification）。习题@exr:fuch-klein-modular还要用到第8章（@prop:acrv-genus-three）。
