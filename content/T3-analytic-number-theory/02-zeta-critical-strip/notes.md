---
title: 补充阅读
---

## 历史

黎曼1859年的论文对复数$s$引入了$\zeta(s)$[@riemann1859]。它包含函数方程、函数$\xi$、零点乘积以及关于零点的假设。它对乘积几乎未给出证明。哈达玛于1893年用他的整函数理论[@hadamard1893]证明了它。冯·曼戈尔特于1895年给出了黎曼关于素数个数的公式的证明，其中包含零点[@vonmangoldt1895]。

弗拉格门和林德勒夫于1908年发表了他们对最大值原理的推广[@phragmenlindelof1908]。同年，林德勒夫用它来估计临界带中的$\zeta$[@lindelof1908]。格拉姆于1903年用欧拉–麦克劳林公式计算了十五个零点[@gram1903]。1932年，西格尔发表了他在哥廷根的黎曼手稿中的发现，其中包括公式@eq:anzf-riemann-siegel[@siegel1932]。阿佩里关于$\zeta(3)$的论文发表于1979年[@apery1979]。

## 它去了哪里

第三章只需本章少量内容：$\zeta$在$\sigma = 1$上没有零点，以及它在这条直线附近的大小。第六章把@cor:anzf-log-derivative和@cor:anzf-gamma-size结合起来，找到一个位于$\sigma = 1$左侧的无零点区域。第七章统计零点，并把$\psi(x)$写成对这些零点的求和。第四章把2.2节和2.4节的内容用于特征的L函数。10.6节讨论临界线上的均方。第十二章讨论黎曼假设和林德勒夫假设。

## 其他书籍

蒂奇马什的书是本章的标准著作[@titchmarsh1986]：第2章讲函数方程，第4、5章讲逼近与增长，第7章讲平均值。达文波特的书更短，直接讲到素数[@davenport2000，第8至12章]。爱德华兹的书沿袭黎曼的论文[@edwards1974]，关于计算的论述最多。

Mathlib已有本章的一部分[@mathlib2026]。带衰减假设的泊松公式是`Real.tsum_eq_tsum_fourier_of_rpow_decay`，@thm:anzf-phragmen-lindelof是`PhragmenLindelof.vertical_strip`。平凡零点在`riemannZeta_eq_zero_iff_of_re_nonpos`中。所有零点组成的集合是`riemannZetaZeros`，`isDiscrete_riemannZetaZeros`说明它是离散的。函数$Z(t)$是`hardyZ`。复变元$z$的斯特林公式、凸性界和零点乘积仍需要形式化证明。本章对应的 Lean 模块将是`Math3/T3/Ch02ZetaStrip.lean`。
