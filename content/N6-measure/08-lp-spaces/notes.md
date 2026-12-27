---
title: 补充阅读
---

## 历史

奥托·赫尔德（Otto Hölder）于1889年证明了他对有限和的不等式，这是关于平均值的不等式[@holder1889a]。赫尔曼·闵可夫斯基（Hermann Minkowski）在其关于数的几何的著作[@minkowski1896]中证明了对$p$次幂和的三角不等式；书中以凸体（如@fig:lsp-unit-balls中的单位球）为主要研究对象。约翰·延森（Johan Jensen）于1906年给出了凸函数的不等式[@jensen1906]。

1907年，恩斯特·菲舍尔（Ernst Fischer）证明了$L^2$是完备的[@fischer1907]。同年，弗里杰什·里斯（Frigyes Riesz）证明了等价命题：正交系的平方可和系数序列来自$L^2$中的函数[@riesz1907a]。他还用内积表示了$L^2$上的每个有界线性泛函[@riesz1907]。1910年，里斯引入了空间$L^p$，其中$1 < p < \infty$[@riesz1910]。他证明了积分形式的赫尔德不等式和闵可夫斯基不等式，并求出了每个$L^p$的对偶。1912年，W. H. 扬（W. H. Young）证明了他关于卷积的不等式[@young1912]。

@sec:lsp-compact的紧性判别可追溯到柯尔莫哥洛夫1931年的工作（针对有界集上的函数[@kolmogorov1931]）和M. 里斯1933年的工作（针对整个$\mathbb{R}^n$[@riesz1933]）。[@hancheolsen2010]介绍了它的历史并给出了一个简短的证明。

## 后续内容

第九章利用@prop:lsp-l2-functional，在冯·诺依曼的证明中，求出一个测度相对于另一个测度的密度。后来的一卷研究希尔伯特空间以及空间$L^p$的对偶。在概率论中，P3 通过$L^2$中的投影证明了条件期望的存在性，并将收敛于分布加入到@fig:lsp-modes的几种模式之中。

## 其他书籍

@folland1999章讨论$L^p$空间，涉及对偶与插值。@steinshakarchi2005书第2章和第4章研究$L^1$和$L^2$的$\mathbb{R}^n$，以及希尔伯特空间。@tao2011书第1.5节比较了收敛方式，如@fig:lsp-modes所述。@billingsley1995书第19和第20节讨论$L^p$以及概率中的收敛方式。

在 Mathlib [@mathlib2026] 中，范数 $\lVert f \rVert_p$ 等于 `MeasureTheory.eLpNorm`，$L^p$ 等于 `MeasureTheory.Lp`，其对应的函数为 `MeasureTheory.MemLp`。Hölder 不等式是 `ENNReal.lintegral_mul_le_Lp_mul_Lq`，Minkowski 不等式是 `MeasureTheory.eLpNorm_add_le`，Jensen 不等式是 `ConvexOn.map_integral_le`。$L^p$ 的完备性是实例 `MeasureTheory.Lp.instCompleteSpace`。测度收敛是 `MeasureTheory.TendstoInMeasure`，Riesz 子列定理是 `MeasureTheory.TendstoInMeasure.exists_seq_tendsto_ae`。连续函数在紧支撑上的密度是 `MeasureTheory.MemLp.exists_hasCompactSupport_eLpNorm_sub_le`。投影定理是 `exists_norm_eq_iInf_of_complete_convex`，Riesz 表示定理是 `InnerProductSpace.toDual`。
