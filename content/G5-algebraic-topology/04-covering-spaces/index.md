---
title: 覆叠空间
---

第二章通过将每个环路提升为实直线上的路径，找到了圆的群。直线以螺旋的形式位于圆的上方，而在圆的每一段短弧上，它表现为该弧的若干副本堆叠在一起（@fig:covr-opening）。本章研究这类映射，即覆盖映射，并发现它们是基本群的另一种表述。

::: figure fig:covr-opening {fig=g5-covr-opening width=0.85}
圆上方的螺旋。圆的开弧$U$的原像是若干条互不相交的弧叠成的，每条弧都同胚地映到$U$上。在$x_0$处的环$\omega_1$提升为螺旋上从$0$到$1$的路径，而$x_0$上方的点是全体整数。
:::

$\pi_1(X)$的子群与$X$的覆叠空间是一一对应的。覆叠空间给出由提升后仍是环的环所组成的子群，分支数就是这个子群的指数。反过来，对于不太复杂的空间，每个子群都来自一个覆叠空间，平凡子群给出的覆叠空间是单连通的，即万有覆叠。

## 本章目标

学完本章后，你可以：

- 判断一个映射是否为覆叠映射，并通过它提升路径、同伦和映射；
- 计算覆叠空间对应的子群、它的分支数和覆叠变换群；
- 使用提升准则证明一个映射可以提升，或证明它是零伦的；
- 求单连通空间（如$\mathbb{R}P^n$、克莱因瓶和透镜空间）的轨道空间$Y / G$的基本群；
- 用路径类构造万有覆叠，并按群的子群的共轭类列出空间的连通覆叠空间；
- 画出花束的覆叠图，通过折叠判断一个词是否属于自由群的某个子群，并用 Go 包`covers`计算指数为$n$的子群个数。

## 预备知识

从第二章你需要基本群及其诱导同态（@def:fgrp-induced），基点的变化（@thm:fgrp-basepoint）和同伦不变性（@thm:fgrp-homotopy-invariance）。你还需要循环的度数（@def:fgrp-loop-degree），以及对$\mathbb{R} \to S^1$的路径和同伦的提升（@lem:fgrp-unique-lift、@prop:fgrp-homotopy-lifting、@thm:fgrp-circle）。从第三章你需要圈的 bouquet 和图的群（@def:svk-bouquet、@thm:svk-graph-free、@cor:svk-graph-rank）。从 G1 你需要轨道空间（@def:spq-orbit-space、@prop:spq-orbit-open）和局部路径连通空间（@def:tcon-locally-path-connected、@thm:tcon-open-path-connected）。从 A3 你需要群作用（@def:act-action、@thm:act-orbit-stabilizer），子群的指数（@def:cos-index）和正规化子。你还需要施雷尔图和尼尔森-施雷尔定理（@prop:pres-schreier-index、@thm:pres-nielsen-schreier）。
