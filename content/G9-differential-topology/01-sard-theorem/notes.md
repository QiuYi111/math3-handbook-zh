---
title: 补充阅读
---

## 历史

A. P. 莫尔斯于1939年证明了函数情形的定理[@morse1939]，萨德于1942年证明了映入$\mathbb{R}^n$的映射情形的定理[@sard1942]。我们对@lem:msrd-flat的证明沿用诺顿的方法，他用它比较临界集的豪斯多夫维数与函数的光滑性[@norton1986]。贝茨与莫雷拉给出了末阶导数满足利普希茨或赫尔德条件的映射的版本[@bates1993；@moreira2001]。

惠特尼于1936年[@whitney1936]把抽象流形嵌入$\mathbb{R}^{2n+1}$作为闭集，1944年[@whitney1944]嵌入$\mathbb{R}^{2n}$。

## 它去了哪里

第2章把正则值用于映射族。第3、4章用@thm:msrd-preimage-boundary处理同伦与度数。莫尔斯理论从@prop:msrd-sublevel出发。无穷维中没有勒贝格测度。斯梅尔证明了巴拿赫流形间弗雷德霍姆映射的一种萨德定理，其中临界值是第一纲集[@smale1965b]。

Mathlib [@mathlib2026] 有$m = n$情形的定理，名为`MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero`；还有紧流形可嵌入某个$\mathbb{R}^N$的结果，名为`exists_embedding_euclidean_of_compact`。`ContDiffPointwiseHolderAt`类正是为@exr:msrd-hoelder这类函数设置的。我们在其中没有找到@lem:msrd-flat或@thm:msrd-morse-sard。

## 其他书籍

米尔诺的简明小书在第2、3节中证明光滑映射的萨德定理，并以原像刻画带边流形[@milnor1965]。希什有一章讲横截性，其中包含本章的定理[@hirsch1976，第3章]。吉勒曼与波拉克研究的是欧几里得空间中的流形，其书第1章给出嵌入定理[@guillemin1974，第1章]。

