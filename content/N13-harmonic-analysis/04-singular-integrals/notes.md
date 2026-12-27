---
title: 补充阅读
---

## 历史

1928年，M. Riesz 发表了他关于$L^p$上希尔伯特变换的界，证明用了解析函数[@riesz1928]。Tricomi 在1928年研究了两个变量的奇异积分，Giraud 和 Mikhlin 在1952年以前也研究过这类积分。1952年，Calderón 和 Zygmund 用把函数在某一高度处截断的方法证明了$L^p$上的界[@calderonzygmund1952]。他们1956年的论文包含旋转法，并处理了不要求光滑性的核[@calderonzygmund1956]。Hörmander 在1960年找到了核的积分条件[@hormander1960]。

极大截断的不等式来自1955年的文章[@cotlar1955]。Benedek、Calderón 和 Panzone 在1962年把结果推广到取值于 Banach 空间的函数[@benedek1962】。David 和 Journé 在1984年发现了 T1 定理[@davidjourne1984]。

## 在本教程中的位置

第五章使用取值于希尔伯特空间的定理，第六章使用霍尔曼德对乘子的条件。第七章和第八章分别处理$p = \infty$和$p = 1$两种情形，第九章加入权。N11 使用二阶导数的界。

## 其他书籍

[@stein1970, 第二章和第三章] 是经典论述。[@duoandikoetxea2001, 第四章和第五章] 从旋转方法出发，在第九章给出了 T1 定理。[@grafakos2014, 第五章] 提供了许多常数。[@stein1993, 第一章] 研究具有加倍测度的空间，如 @exr:hcz-doubling 所述。

Mathlib 有傅里叶乘子，但没有奇异积分、弱$L^p$界和分解，截至写作时还没有[@mathlib2026]。Carleson 项目在 Lean 中证明了加倍空间上的分解和弱界。
