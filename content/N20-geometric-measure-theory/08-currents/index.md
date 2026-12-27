---
title: 流
---

取 $k$ 个半径为 $1/k$ 的圆，均匀分布在正方形上。对每个 $k$，它们的总长度都是 $2\pi$。总长度从不减小，而且这些圆接近正方形上的每个点。但是，固定的光滑 $1$-形式在所有这些圆上的积分趋于 $0$。@fig:curr-opening 显示了最初的几个阶段。曲线作为集合的极限保留了太多东西，而作为形式上的泛函的极限只保留边界需要的东西。

::: figure fig:curr-opening {fig=n20-curr-opening width=0.95}
边长为 $2$ 的正方形中半径为 $1/k$ 的 $k$ 个圆，其中 $k = 2, 4, 8$。每个正方形的总长度为 $2\pi$。这 $k$ 个圆盘的总面积为 $\pi/k$。
:::

本章中，曲面就是它对形式的作用。这样的泛函称为*流*。它有边界和面积，而且我们可以相加、推前、切割和比较这样的对象。第九章用它们来寻找面积最小的曲面。

## 目标

学完本章后，你可以：

- 计算形式的共质量和流的质量；
- 计算流的边界和像，并使用同伦公式；
- 证明：最高维的正则流是有界变差函数；
- 说出哪些流可求长、哪些是整流的，并把它们切成切片；
- 从两边估计平坦范数：一边用填充，一边用形式。

## 预备知识

来自A2：外幂及其内积（@def:wedge-exterior-power, @prop:wedge-inner, @thm:wedge-gram-volume, @prop:wedge-induced）。来自G4：形式、拉回和 $d$（@def:dfm-k-form, @def:dfm-pullback, @thm:dfm-pullback-d, @thm:dfm-dd-zero）、边界定向（@def:stk-boundary-orientation）、斯托克斯定理（@thm:stk-stokes）以及单位分解（@thm:pou-partition-exists）。来自N6：托内利定理（@thm:fub-tonelli）、控制收敛（@thm:mct-dominated）、单调函数（@thm:ldiff-monotone）和磨光函数（@prop:lsp-mollify）。来自N7：凸集分离（@thm:hahn-separation-strict）、泛函延拓（@thm:hahn-norming）和分布（@def:lcvx-distribution）。

来自第一章：向量测度（@prop:hcov-polar，@thm:hcov-vector-riesz）。来自第二章：Lipschitz 映射的延拓（@thm:lipf-kirszbraun）和 Rademacher 定理（@thm:lipf-rademacher）。来自第四章：切平面、分块，以及可求长集上的面积公式和余面积公式（@cor:rcfb-locality，@lem:rcfb-pieces，@lem:rcfb-tangential，@thm:rcfb-area，@thm:rcfb-coarea）。来自第六章：有界变差函数、其紧性和余面积公式（@def:fper-bv，@thm:fper-compactness，@thm:fper-coarea）。

“第8.3节”及其他类似表述指本章内容。始终$U$是$\mathbb{R}^n$的一个开子集，且$e_1, \dots, e_n$是标准基。测度$\mathcal{H}^m$采用第一章中的常数。
