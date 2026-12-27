---
title: 补充阅读
---

## 历史

施瓦茨约在1880年发现了他的多面体，并在其文集中发表了这一例子[@schwarz1890]。它表明，内接多面体的面积不一定收敛到曲面的面积。勒贝格1902年的论文标题中包含三个词：积分、长度和面积[@lebesgue1902]。

柯西写过一篇关于曲线长度和曲面面积的论文[@cauchy2009]。公式@sec:arco-cauchy以他的名字命名。不等式@sec:arco-eilenberg以萨缪尔·艾伦伯格的名字命名。

费德雷尔在其关于曲率测度的论文中给出了对Lipschitz映射成立的共面积公式[@federer1959]。一年后，弗莱明与里斯尔给出了梯度为测度的函数所满足的公式[@flemingrishel1960]。魏尔于1939年计算了子流形周围管状区域的体积[@weyl1939b]。

## 它去了哪里

第四章将公式$\mathbb{R}^n$推广到可测集。第六章第4节证明了有限变分函数的共面积公式。第八章第7节使用切片来切割电流。

## 其他书籍

@federer1969在很一般的条件下给出了面积公式、共面积公式和艾伦伯格不等式。@evansgariepy2015证明了利普希茨映射情形的两个公式，@krantzparks2008是另一本教科书。

Mathlib 库[@mathlib2026]包含@cor:arco-change中$m = N$的情形，适用于定义在可测集上每点都有导数的单射映射。它的名称是`MeasureTheory.lintegral_image_eq_lintegral_abs_det_fderiv_mul`。
