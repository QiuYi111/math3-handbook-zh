---
title: 补充阅读
---

## 历史

狄利克雷于1837年用L函数证明了素数在等差数列中的定理@dirichlet1837。接下来两年，他得到了二元二次型的类数公式@dirichlet1839。用我们的术语来说，这些就是公式@sec:dzet-quadratic。戴德金编辑了狄利克雷的讲义@dedekind1871。1871年，在第二版附录X（第167节）中，他引入了数域的zeta函数及其在$1$处的极限。他在@dedekind1877中向更广泛的公众解释了自己的理想概念。

兰道于1903年证明，在每个数域中，范数不超过$x$的素理想个数以$x/\log x$的速度增长 [@landau1903]。赫克于1917年将$\zeta_K$延拓到整个平面 [@hecke1917]。一年前，鲍尔通过在其中分裂的素数比较了两个域 [@bauer1916]。珀利斯于1977年研究了具有相同 ζ 函数的域 [@perlis1977]。

## 它去了哪里

第九章的库默尔准则基于$\mathbb{Q}(\zeta_p)$和@thm:dzet-factorization的类数公式。T3研究了$\zeta(s)$和$L(s, \chi)$在整个复平面上的性质，T4研究椭圆曲线的L函数。

在 Mathlib [@mathlib2026] 中，@def:dzet-zeta的 ζ 函数是 `NumberField.dedekindZeta`。留数是 `NumberField.dedekindZeta_residue`，且对实数 $s > 1$，有 @thm:dzet-class-number-formula，其值为 `NumberField.tendsto_sub_one_mul_dedekindZeta_nhdsGT`。$I_K(X)/X$的极限是 `NumberField.Ideal.tendsto_norm_le_div_atTop`，未给出我们对误差的上界。@thm:dzet-dirichlet位于`Mathlib.NumberTheory.LSeries.PrimesInAP`中。我们未在那里找到类数的有限公式。

## 其他书籍

[@marcus2018] 在本卷范围内证明了理想个数及类数公式，并附有许多习题。[@neukirch1999] 在其第七章中证明了函数方程和切博塔列夫定理。[@washington1997] 使用了循环域的类数公式。
