---
title: 补充阅读
---

## 历史

这个公式的来历见@achillesbonfiglioli2012。Schur 在1890年给出了乘积的收敛级数，各项由递推关系求出。Campbell@campbell1897、Baker@baker1905和 Hausdorff（1906年）先后证明$\log(e^x e^y)$是若干括号之和，证明也越来越完整。显式级数@eq:gexp-dynkin来自 Dynkin 1947年的工作@dynkin1947b。Goldberg 求出了每个词的系数@goldberg1956，他的结果是@exr:gexp-goldberg。

希尔伯特第五问题出自他1900年的讲座@hilbert1902b。冯·诺依曼在1929年证明：矩阵的闭群是李群@vonneumann1929；1933年，他解决了紧群的情形@vonneumann1933。1952年，Gleason@gleason1952以及 Montgomery 和 Zippin@montgomeryzippin1952解决了所有局部欧几里得群的情形。Gleason 的论文讨论的是没有小子群的群。Yamabe 在1953年把定理推广到局部紧群@yamabe1953。

@exr:gexp-zassenhaus的交换子论证可追溯至Zassenhaus关于矩阵离散群的一篇论文[@zassenhaus1938]。

## 它去了哪里

第三章利用本章的坐标证明闭子群是一个李群。第四章将李代数的同态转化为群的同态，其中@cor:gexp-local-group是局部部分。第六章使用@thm:gexp-continuous-smooth来研究表示。第十一章使用@prop:gexp-nilpotent来研究指数映射为微分同胚的群。

## 其他书籍

@hall2015证明了矩阵群的公式，首先以积分形式呈现。@duistermaatkolk2000第1章讨论了$\exp$的导数，以及所有李群在对数坐标下的乘积。@knapp2023附录B在证明李第三定理时使用了它。@tao2014第2章至第6章是第2.7节的来源，其中给出了 Gleason 和 Yamabe 定理的完整证明。在 Mathlib@mathlib2026中，范数代数的指数是`NormedSpace.exp`，而`NormedSpace.exp_add_of_commute`是此类代数的@lem:gexp-commuting。
