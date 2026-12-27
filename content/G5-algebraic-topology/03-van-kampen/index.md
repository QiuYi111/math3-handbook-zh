---
title: 塞弗特-范坎彭定理
---

第二章计算了圆周、球面和乘积的基本群。本卷的大多数空间都不是这些。八字形是两个圆周在一点处粘合，环面是边粘合的正方形（@fig:svk-opening），结的补集是从空间中挖去一条曲线。它们都是由基本群已知的部件粘合而成。本章证明塞弗特-范坎彭定理，用它从各部分的群算出并集的群。然后求出六个贯穿全书的空间、所有有限图、闭曲面以及三叶结的基本群。

::: figure fig:svk-opening {fig=g5-svk-opening width=0.9}
八字形 $S^1 \vee S^1$，在点 $x_0$ 处有闭路 $a$ 和 $b$。(a) 闭路 $a \cdot b$ 先绕左边圆周一圈，再绕右边圆周一圈。(b) 闭路 $b \cdot a$ 以相反顺序绕这两个圆周。(c) 环面是词为 $a b a^{-1} b^{-1}$ 的正方形。在环面中，这两条闭路跨过正方形彼此同伦。
:::

答案是借助生成元与关系给出的群，即 A3 中的群表示（presentations）。八字形上的两条闭路不交换，八字形的群是两个字母的自由群。给空间附上一个盘就增加一个关系，并且每个群都是某个二维空间的基本群。

第3.1节问八字形的两条闭路是否交换，并回顾自由群与群的表示。第3.2节构造群的自由积与带合并子群的自由积（amalgamated free product）。第3.3节陈述并证明该定理。第3.4节把它用于图：连通图的群是自由群，秩为 $E - V + 1$。第3.5节附上胞腔。第3.6节由词求出各曲面的群，用阿贝尔化区分它们，并算出三叶结的群。第3.7节把该定理表述为推出（pushout），使用 F6 的语言。

## 目标

学完本章后，你可以：

- 用约化词与表示在自由积和带合并子群的自由积中作计算；
- 叙述开集覆盖情形的塞弗特-范坎彭定理，并检验其假设；
- 由最大树求连通图的基本群；
- 求由图附上盘而构造的空间的群，特别是由词给出的每个曲面的群；
- 用手算和 Go 包 `freegroup` 按阿贝尔化区分群；
- 计算 $\mathbb{R}^3$ 中圆周的补集与三叶结的补集的群。

## 预备知识

从第二章起你需要：基本群及其诱导同态（@def:fgrp-fundamental-group、@def:fgrp-induced）、基点的变换（@thm:fgrp-basepoint）和同伦不变性（@thm:fgrp-homotopy-invariance）。你还需要圆周的群（@thm:fgrp-circle）、乘积的群（@prop:fgrp-product）和球面的群（@prop:fgrp-sphere）。从第一章起你需要：形变收缩（@lem:htpy-deformation-equivalence）、商空间上的同伦（@cor:htpy-quotient-homotopy）和可缩子空间的坍缩（@thm:htpy-collapse）。从 A3 你需要：自由群与表示（@def:pres-free-group、@def:pres-presentation、@thm:pres-dyck、@prop:pres-every-group）、阿贝尔化（@prop:hom-abelianization），以及 Smith 标准形和有限生成阿贝尔群的结构（@thm:fab-smith、@thm:fab-structure）。从 G1 你需要：商空间（@thm:spq-quotient-universal）、楔和与贴附空间（@def:spq-wedge、@def:spq-adjunction）以及多边形的粘合（@fig:spq-gluing-words）。从 N3 你需要 Lebesgue 数引理（@thm:cpt-lebesgue-number），从 F3 你需要 Zorn 引理（@thm:cho-zorn）。
