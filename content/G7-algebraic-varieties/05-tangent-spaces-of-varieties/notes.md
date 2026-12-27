---
title: 补充阅读
---

## 历史

Julius Plücker 在1835年的著作中使用了齐次方程来研究平面曲线，书中详细讨论了三次曲线@plucker1835。联系平面曲线与其对偶曲线的那些数现在称为 Plücker 公式。

Eugenio Bertini 在一篇标注日期为1880年12月、发表于1882年的论文中提出了关于超曲面线性系的两个定理@bertini1882。其中一个定理指出，一般成员在系统的公共零点以及所在簇的奇点之外没有奇点。Bertini 本人是在$\mathbb{C}$上的全射影空间中工作的。Steven Kleiman 讲述了这两个定理的历史，并比较了它们的证明@kleiman1997。1974年，他证明了关于@exr:tspc-kleiman的一般平移的定理@kleiman1974。

Oscar Zariski 在1947年阐明了任意域上簇的简单点的含义@zariski1947。在非完美域上，关于局部环的条件和关于导数的条件不同。在我们的域$k$上，由@thm:tspc-cotangent可知两者一致。

## 延伸内容

第六章研究平面曲线。在曲线的光滑点处，一个局部参数$t$就够了，局部环是离散赋值环。第七章计算两条曲线的公共点，横截点计一次。第八章用@sec:tspc-parameters的幂级数研究曲线上的微分，第九章处理这些微分。第十一章需要光滑三次曲面。

对于概形，纤维的切空间是微分的整个核。集合$\operatorname{Sing} X$是奇点消解的起点。Hironaka 在1964年证明了在特征$0$下这是可能的@hironaka1964。

在 Mathlib [@mathlib2026] 中，局部环的余切空间是`IsLocalRing.CotangentSpace`。正则局部环是`IsRegularLocalRing`，而`IsRegularLocalRing.iff_finrank_cotangentSpace`比较环的维数与余切空间的维数。欧拉恒等式是`MvPolynomial.IsHomogeneous.sum_X_mul_pderiv`。

## 其他参考书

沙法雷维奇在第二章第1至3节和第6节讨论本章内容[@shafarevich2013]。里德在第6节简要介绍切空间[@reid1988]。哈里斯在第14至17讲给出了许多例子，包括对偶簇、行列式簇和贝祖定理[@harris1992]。哈特肖恩在第二章第8节用相同的配对计数证明了贝祖定理，并在第三章第10节证明了泛光滑性[@hartshorne1977]。
