---
title: 补充阅读
---

## 历史

费耶1916年的论文整理了第5.6节定理对非负三角和给出的结果@fejer1916。他写道，他从1910年起就已掌握这些代数内容，只是缺少因子的存在性，而证明归功于F. 里斯。里斯本人同年卷中的论文紧随其后，把该定理应用于实部为正的幂级数@riesz1916。

施尔研究了在单位圆盘内以$1$为界的幂级数[@schur1917b]。他的算法每一步从级数中取一个数，如@exr:ztrf-schur-algorithm所示。A. 科恩1922年的论文研究的是方程在一个圆内根的个数[@cohn1922]。

巴特沃斯1930年的论文有六页[@butterworth1930]。他用$y = x^4$把$1 + y^{2m}$分解为关于$y$的二次因式，并为每个因式做一个放大器级，级间放一个真空管。这就是第5.8节中各段的思想。

## 后续章节

第七章利用@thm:ztrf-fejer-riesz构建小波。

## 其他书籍

@oppenheimschafer2010的第3、5、6、7章面向工程师介绍本章内容。

Mathlib [@mathlib2026] 中，几何级数对应`hasSum_geometric_of_norm_lt_one`，两个级数的乘积对应`tsum_mul_tsum_eq_tsum_sum_antidiagonal_of_summable_norm`。极点相关的内容在`MeromorphicAt`和`meromorphicOrderAt`中。我们没有找到@thm:ztrf-schur-cohn或@thm:ztrf-fejer-riesz。本章的 Lean 模块将是`Math3/C6/Ch05ZTransform.lean`。
