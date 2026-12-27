---
title: h-配边定理
---

有人给你一个 $W$，它介于两个流形 $V$ 和 $V'$ 之间，以一张长长的柄列表给出。它看起来很复杂，但所有柄都可能是多余的，就像 @fig:hcob-opening 中那样。你能通过整数计算判断 $W$ 是否只是一个柱体 $V \times [0, 1]$ 吗？

::: figure fig:hcob-opening {fig=g9-hcob-opening width=1.0}
同一配边的两幅图。(a) 从$V$到$V'$，有许柄彼此跨过。(b) 圆柱$V \times [0, 1]$。若维数至少为$6$且所有基本群都平凡，则同调决定(a)能否变为(b)。
:::

Smale的h-配边定理对维数至少为$6$的单连通流形回答了这个问题。所需计算是相对同调。证明每次消去两个柄。核心是一个历史悠久的技巧：惠特尼技巧。它把交点的代数个数变成几何个数。由此可得庞加莱猜想对除$3$和$4$以外的所有维数成立。

初读时可先看陈述（@sec:hcob-statement）、两个相消定理及其例子、@sec:hcob-matrix中的证明和@sec:hcob-spheres中的推论。读@thm:hcob-first-cancellation的证明时可跳过第2、4、5步，读@sec:hcob-whitney时可跳过@lem:hcob-frame的证明。@sec:hcob-limits只是报告，不含证明。第10章需要本篇的定理以及关于同伦球面的结果。

## 目标

学完本章后，你可以：

- 说出什么是h-配边，并对单连通流形用同调检验它；
- 陈述h-配边定理，并说明每个假设用在哪里；
- 消去附着球面相交于一点的柄对；
- 为两个符号相反的交点找出一个惠特尼圆盘，并解释为什么维数$4$太小；
- 用一个3-柄换一个1-柄；
- 通过滑动，手动和用程序把一个行列式为$\pm 1$的整数矩阵化为单位矩阵；
- 通过同调识别维数为$6$及更高维的圆盘和球面；
- 举例说明在其他基本群下失效的情形，以及维数$5$时失效的情形。

## 预备知识

从第七章你需要柄分解及其顺序（@thm:hndl-rearrangement）、柄链复形的矩阵（@thm:hndl-boundary-operator）、对偶分解（@prop:hndl-dual，@thm:hndl-duality）、滑动（@prop:hndl-slide）以及标准对（@prop:hndl-standard-pair）。从第五章你需要同伦延拓定理（@thm:tubn-isotopy-extension）、盘定理（@thm:tubn-disc）和粘合（@prop:tubn-isotopic-gluing）。从第四章你需要交数（@def:oint-intersection-number）。从第二章你需要盘的一般位置（@prop:trnv-discs）和子流形的补集（@prop:trnv-complement）。从G5你需要基本群及van Kampen定理（@thm:svk-van-kampen），以及相对同调与切除定理（@prop:exc-pair-sequence，@thm:exc-excision）。9.1节和9.2节使用了第八章中的“配边”一词（@def:cobd-cobordism）。
