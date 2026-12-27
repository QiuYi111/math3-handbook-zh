---
title: 补充阅读
---

## 历史

高斯在1831年公布了他的第二篇关于四次剩余的论文。这篇论文用$a + bi$代替有理整数，并把它们画成平面上的点[@gauss1831]。库默尔研究了由素数阶单位根构造的整数。当缺少素因子时，他增添了理想素因子，并证明了分解成这些因子是唯一的[@kummer1847]。

戴德金给出了本章采用的定义。1871年，他在狄利克雷讲义的附录中，把一个代数数域的整数定义为首一整系数多项式的根[@dedekind1871]。他1877年的论文详细阐述了这个理论[@dedekind1877]，斯蒂尔韦尔把它译成了英文[@dedekind1996]。论文用数$a + b\sqrt{-5}$说明了唯一分解为什么失效。希尔伯特1897年的报告把库默尔、戴德金和克罗内克的理论整理成一个体系[@hilbert1897]。

克罗内克1857年的论文有两个关于首一整系数多项式的定理[@kronecker1857]。第一个定理说：如果所有根的绝对值都是$1$，这些根就是单位根；@thm:nfld-kronecker可追溯到它。第二个定理与@exr:nfld-two-cos很接近。欣策尔和扎森豪斯在1965年改进了这两个定理[@schinzelzassenhaus1965]。他们猜想：一个次数为$n$、不是单位根的非零整数，其 house 至少为$1 + c/n$，其中常数$c > 0$。迪米特罗夫在2019年证明了它[@dimitrov2019]。

## 与后文的联系

T1涉及$\mathbb{Z}[i]$和$\mathbb{Z}[\sqrt{-2}]$，并在$\mathbb{Z}[\sqrt{-5}]$中遇到了$6$的两种分解（T1，@exr:sqs-sqrt-minus-5）。由@ex:nfld-quadratic可知，这三个都是整数环，所以最后一种分解中的失败不能靠增加数来弥补。第2章用判别式计算$\mathcal{O}_K$。第3章用理想恢复唯一分解。第5章把@fig:nfld-real-dense的图景转化为数的几何，第7章求出$\mathcal{O}_K$的全部单位，其中有限部分是$\mu_K$。

在Mathlib[@mathlib2026]中，数域是类`NumberField`，而$\mathcal{O}_K$是`NumberField.RingOfIntegers`。@prop:nfld-minimal-polynomial由`minpoly.isIntegrallyClosed_eq_field_fractions'`推出。嵌入的个数是`NumberField.Embeddings.card`。该库把实嵌入和复嵌入对按`NumberField.InfinitePlace.nrRealPlaces`和`NumberField.InfinitePlace.nrComplexPlaces`计为无穷位。@thm:nfld-integral-basis是`NumberField.RingOfIntegers.basis`，其秩在`NumberField.RingOfIntegers.rank`中给出，而`NumberField.integralBasis`是$\mathbb{Q}$上的同一个基。@thm:nfld-bounded是`NumberField.Embeddings.finite_of_norm_le`，针对一个域的整数陈述。@thm:nfld-kronecker是`NumberField.Embeddings.pow_eq_one_of_norm_le_one`。house 是`NumberField.house`，$\mu_K$和$w_K$分别是`NumberField.Units.torsion`和`NumberField.Units.torsionOrder`。

## 其他书籍

[@marcus2018，第2章]讨论数域和数环，包含许多习题。@stewarttall2015从代数数出发，较早讨论二次域和分圆域。@neukirch1999，第I章更简短、更一般，几页内就讲到了理想。
