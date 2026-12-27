---
title: 细胞同调与欧拉示性数
---

二十面体有$12$个顶点、$30$条边和$20$个三角形，且$12 - 30 + 20 = 2$。球面也可以由一个点和沿整个边界粘到这个点上的一个圆盘构成，且$1 - 0 + 1 = 2$（@fig:cell-opening）。两种计数一致，本章解释原因。CW复形的每个胞腔给出链复形的一个生成元。这个小复形的同调就是空间的奇异同调，所以胞腔的交错计数只依赖于空间本身。

::: figure fig:cell-opening {fig=g5-cell-opening width=0.8}
球面上的两种胞腔结构。(a) 二十面体，有$12$个顶点、$30$条边和$20$个三角形；它在球面上的径向投影是一个CW复形。(b) 一个$0$-胞腔$v$和一个$2$-胞腔，后者是一个整个边界都映到$v$的圆盘。两者给出交错计数$2$，即$S^2$的贝蒂数的交错和$1 - 0 + 1$。
:::

奇异同调对每个空间都有定义，但其链群以所有映射$\Delta^n \to X$为自由生成元，数量太多，无法计算。单纯同调是有限的，但$\mathbb{R}P^3$或亏格为$2$的曲面的三角剖分需要很多单纯形。胞腔同调保留了有限性，去掉了单纯形。射影空间$\mathbb{R}P^n$在每一维都有一个胞腔，它的同调来自$n$个整数$0$和$2$。

胞腔的边界是一个球面的映射，胞腔边界中的整数是映射$S^{k-1} \to S^{k-1}$的度。第8.1节比较球面的两种胞腔结构。第8.2节用第7章的$H_n(S^n)$的生成元定义度，并证明球面$S^n$存在无零点切向量场当且仅当$n$为奇数。第8.3节建立胞腔链复形，证明它的同调是奇异同调，并用度计算它的边界。第8.4节计算射影空间、透镜空间、第3章所述字对应的曲面以及球面乘积的同调。第8.5节证明有限CW复形的欧拉示性数等于其贝蒂数的交错和。第8.6节陈述胞腔逼近定理，第8.7节把本章与高斯–博内定理以及G3中向量场的指标联系起来。

## 目标

学完本章后，你可以：

- 根据局部度计算映射$S^n \to S^n$的度，并用于反射、对径映射和无不动点的映射；
- 决定对于哪些$n$，球面$S^n$具有无零点的切向量场；
- 建立CW复形的胞腔链复形，并由附着映射的度计算其边界；
- 手算并用Go包`cellular`计算$\mathbb{R}P^n$、$\mathbb{C}P^n$、透镜空间、曲面$M_g$和$N_h$、$S^n \times S^m$以及环面$T^n$的同调；
- 证明有限CW复形的欧拉示性数只依赖其同伦型，并用于多面体和覆叠空间；
- 陈述细胞近似定理，并利用它证明映射 $S^k \to S^n$ 到 $k < n$ 可同伦于常值映射。

## 先决条件

从第七章你需要同调对的长正合序列和三元组的长正合序列（@thm:exc-long-exact，@prop:exc-pair-sequence），割补性质和良对（@thm:exc-excision，@prop:exc-good-pair-quotient），球面的同调（@thm:exc-spheres）以及悬垂（@prop:exc-suspension）。从第六章你需要边界矩阵的Smith标准形（@thm:shom-snf-homology），同伦不变性（@thm:shom-homotopy-invariance），贝蒂数（@def:shom-betti）以及Hurewicz定理（@thm:shom-hurewicz）。从第五章你需要CW复形及其特征映射（@def:cw-complex，@def:cw-characteristic-map），射影空间和透镜空间的胞腔（@prop:cw-projective，@prop:cw-lens）。你还需要词的表面（@prop:cw-word-surface）和复流形中的紧集（@thm:cw-compact-finite）。从第二章和第四章你需要圆圈中回路的度数（@def:fgrp-loop-degree）和提升准则（@thm:covr-lifting-criterion）。从A2你需要精确序列中的秩与零度（@cor:quo-alternating-sum），从A3你需要Schreier指数公式（@prop:pres-schreier-index）。
