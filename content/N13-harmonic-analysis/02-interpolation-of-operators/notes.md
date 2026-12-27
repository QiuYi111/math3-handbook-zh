---
title: 补充阅读
---

## 历史

W. H. Young 用卷积对满足 $p' = 4, 6, \dots$ 的指数估计 Fourier 系数的上界 [@young1912]：$\lVert \hat f \rVert_4^2 = \lVert f * f \rVert_2 \le \lVert f \rVert_{4/3}^2$。Hausdorff 处理了所有 $p' \ge 2$ 的情形 [@hausdorff1923]。M. Riesz 在 1926 年对双线性型和满足 $p_j \le q_j$ 的指数证明了范数对数的凸性 [@rieszm1926]。他的学生 Thorin 在 1939 年把定理推广到复标量和整个正方形 [@thorin1939]。他 1948 年的论文给出了用条带中的解析函数进行的证明，还有更一般的定理 [@thorin1948]。

Marcinkiewicz 在 1939 年一篇两页的短文中公布了他的定理 [@marcinkiewicz1939]。他在战争中去世，Zygmund 在 1956 年发表了这些证明 [@zygmund1956]。Stein 关于解析族的定理也出自同一年 [@stein1956]。Stein 和 Weiss 在 1959 年证明了关于指示函数的定理 [@steinweiss1959]，Hunt 研究了空间 $L^{p,q}$ [@hunt1966]。Lorentz 在 1950 年就引入了这类空间 [@lorentz1950]。

Hardy 和 Littlewood 在 1928 年研究了直线上的分数次积分 [@hardylittlewood1928]，Sobolev 在 1938 年研究了 $\mathbb{R}^n$ [@sobolev1938]。这里的证明来自 Hedberg [@hedberg1972]。Babenko 在 1961 年求出了 Hausdorff–Young 不等式在 $p' = 4, 6, \dots$ 时的最佳常数 [@babenko1961]，Beckner 求出了对一切 $p$ 的最佳常数 [@beckner1975]。

## 后续去向

第 3 章用 @thm:hip-restricted 处理 Hilbert 变换，第 4 章用 @thm:hip-marcinkiewicz 处理奇异积分。第 10 章用它处理球面上的平均。第 11 章的 Stein–Tomas 定理需要 @thm:hip-hls。

## 其他书籍

[@grafakos2014，第 1 章] 讲了这两个定理和 Lorentz 空间。[@steinweiss1971，第 V 章] 用重排讲本章的定理，[@stein1970，第 V 章] 讲分数次积分和 Sobolev 空间。

Mathlib 有下面形式的三线定理：`Complex.HadamardThreeLines.norm_le_interpStrip_of_mem_verticalClosedStrip` [@mathlib2026]。两个插值定理都没有。Lean 中单独的 Carleson 项目有 Marcinkiewicz 定理的一个版本。
