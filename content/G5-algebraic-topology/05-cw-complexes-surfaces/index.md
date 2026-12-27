---
title: CW复形与曲面的分类
---

从一个点开始。粘上两条弧，它们的所有端点都在这个点上，就得到8字形。沿回路$a b a^{-1} b^{-1}$粘上一个正方形，就得到环面（@fig:cw-opening）。每一步都沿边界粘上一个高一维的圆盘。球面、射影空间、图以及所有闭曲面都是这样构造出来的。本章把这一想法精确化为CW复形。然后用多边形词列出所有闭曲面，并证明列表中没有两个曲面是相同的。

::: figure fig:cw-opening {fig=g5-cw-opening width=0.95}
由胞腔构造环面。（a）一个点$v$，是$0$维骨架。（b）两条边$a$和$b$，端点都在$v$，是$1$维骨架，即8字形。（c）一个正方形沿$a b a^{-1} b^{-1}$粘附，得到环面。
:::

胞腔的交错计数（此处为$1 - 2 + 1 = 0$）和可定向性，决定了空间是哪种闭曲面。

第5.1节粘附胞腔并用它们构造球面。第5.2节定义CW复形、其骨架与子复形，并给出实射影空间和复射影空间的胞腔。第5.3节证明紧集只与有限多个胞腔相交，CW对具有同伦延拓性质，且$S^\infty$是可缩的。第5.4节从胞腔读出基本群的表示。第5.5节把多边形词转化为闭曲面，并引入连通和。第5.6节通过切割与粘贴证明闭曲面的分类。第5.7节将其与光滑曲面的亏格进行比较。

## 目标

学完本章后，你可以：

- 通过粘附胞腔构造空间，并利用从胞腔出发的映射来识别所得空间；
- 陈述CW复形的定义（包括其骨架、特征映射和子复形），并给出球面、射影空间和乘积的胞腔结构；
- 运用紧集的有限性与CW对的同伦延拓性质；
- 由胞腔写出CW复形基本群的表示；
- 手动计算多边形单词的欧拉示性数及其类型，并使用 Go 包`surfaces`进行计算。
- 通过切割与粘贴把词化为标准形式，并说出其曲面名称；
- 判断两个闭曲面是否同胚。

## 先决条件

从第三章需要图与最大树（@def:svk-graph，@lem:svk-maximal-tree，@thm:svk-graph-free），粘附胞腔及其对群的影响（@thm:svk-attach-cell，@prop:svk-higher-cells），以及各曲面的群及其阿贝尔化（@prop:svk-surfaces，@cor:svk-abelianization-distinguishes）。从第二章需要同伦不变性（@thm:fgrp-homotopy-invariance）以及圆和球面的群（@thm:fgrp-circle，@prop:fgrp-sphere）。从第一章需要圆盘的同伦延拓性质（@thm:htpy-disc-hep），商空间上的同伦（@lem:htpy-quotient-product）以及可缩子空间的坍缩（@thm:htpy-collapse）。从G1需要商空间与粘合空间（@thm:spq-quotient-universal，@def:spq-adjunction），终拓扑（@def:tmap-final），Hausdorff空间中的紧集（@thm:tcpt-compact-closed，@thm:tcpt-homeomorphism）以及流形（@def:ury-manifold）。
