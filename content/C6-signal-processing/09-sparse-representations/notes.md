---
title: 补充阅读
---

## 历史

韦尔奇于1974年证明了他的界限，适用于易于区分的信号集合[@welch1974]。马拉特和张于1993年提出了匹配追踪方法，使用调制窗的字典[@mallatzhang1993]。同年，帕蒂、雷扎伊法尔和克里希纳普拉萨德增加了对所有选定列的投影，并为该方法命名[@pati1993]。多诺霍和约翰斯顿于1994年证明了阈值化中的oracle不等式[@donohojohnstone1994]。纳塔拉詹于1995年证明了寻找最稀疏解的问题是NP难的[@natarajan1995]。陈、多诺霍和萨瑟兰于1998年提出了基追踪方法，并将其作为线性规划问题求解[@chendonohosaunders1998]。蒂布希拉尼的lasso方法源于1996年[@tibshirani1996]。

多诺霍和霍于2001年证明：对于一对基，1-范数可以找到最稀疏的表示@donohohuo2001。他们从多诺霍和斯塔克的不确定性原理@donohostark1989出发。埃拉德和布鲁克斯坦证明了一对基时的界$p + q \ge \frac2\mu$@eladbruckstein2002。2003年，多诺霍和埃拉德@donohoelad2003以及格里博瓦尔和尼尔森@gribonvalnielsen2003研究了通用字典。术语“spark”源自多诺霍和埃拉德的论文。特罗普于2004年给出了贪心方法的条件@tropp2004。

最优方向法出自1999年[@engan1999]，K-SVD方法出自2006年[@aharonelad2006]。

## 它去了哪里

两个方法的定理最多允许约 $\frac{1}{2\mu}$ 个非零项。对于 $N \ge 2m$，根据韦尔奇界，这至多为阶数 $\sqrt m$。第10章采用随机矩阵，并将相干性替换为对所有 $k$ 列的条件。然后 $k$ 可以几乎增长到 $m$。

## 其他书籍

[@mallat2009, 第9、11和12章] 讨论了小波的近似、噪声和字典，给出了许多函数类的收敛速率。[@foucartrauhut2013, 第2至5章] 阐述了稀疏解的理论、贪心方法、基追索和相干性。[@elad2010] 增加了对图像的应用。

Mathlib 拥有许多工具 [@mathlib2026]。定理@thm:sprs-stechkin的最后一步是`four_mul_le_sq_add`，而@exr:sprs-lean是`sq_sum_le_card_mul_sum_sq`。一族元素所有乘积构成的矩阵是`Matrix.gram`，而`norm_inner_le_norm`给出$\mu \le 1$。@exr:sprs-vandermonde中的行列式是`Matrix.det_vandermonde`；当这些数互不相同时，该行列式`Matrix.det_vandermonde_ne_zero_iff`。我们在 Mathlib 中没有找到 spark，也没有找到互相干性（mutual coherence）和基追踪（basis pursuit）。
