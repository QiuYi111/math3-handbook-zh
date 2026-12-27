---
title: 本章小结
---

- 条件数$\kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert$衡量$Ax = b$的数据的相对变化能使$x$改变多少（@eq:cond-kappa）。前向误差至多约为条件数乘以后向误差（@eq:cond-rule-of-thumb）。
- $p$-范数满足霍尔德不等式（@def:cond-p-norm，@thm:cond-holder）。每一个范数都有一个对偶范数，对偶范数的对偶是原范数，且每一个$x \ne 0$都有一个对偶向量（@def:cond-dual-norm，@prop:cond-dual-dual）。一个范数是绝对范数当且仅当它是单调的（@prop:cond-absolute-monotone）。
- 算子范数是一致的，秩为1的矩阵的范数为$\lVert a \rVert \, \lVert b \rVert_D$（@def:cond-consistent-norm，@lem:cond-rank-one）。2-范数被1-范数和$\infty$-范数控制（@prop:cond-two-norm-bound），并可用幂法计算（@alg:cond-norm-two）。Schatten范数和Ky Fan范数只依赖于奇异值（@def:cond-unitarily-invariant，@def:cond-schatten）。
- $x \mapsto Ax$、$b \mapsto A^{-1} b$和$A \mapsto A^{-1}$的条件数最多为$\kappa(A)$，其中最后一个等于它（@prop:cond-matvec、@prop:cond-inverse-condition）。在$A$和$b$中相对大小的变化$\varepsilon$下，$x$的相对变化最多为$2 \varepsilon \kappa(A)/(1 - \varepsilon \kappa(A))$，且第一个上界是紧的（@thm:cond-perturbation）。
- $A$到奇异矩阵的相对距离在每个算子范数下都是$1/\kappa(A)$，在2-范数下该距离本身为$\sigma_n$（@thm:cond-gastinel-kahan）。
- Skeel条件数$\operatorname{cond}(A) = \lVert\, |A^{-1}| \, |A| \,\rVert_\infty$在行缩放时不变，最优的行缩放使$\kappa_\infty(DA)$等于它（@def:cond-skeel，@thm:cond-bauer-scaling，@alg:cond-skeel）。
- 希尔伯特矩阵的$\kappa_\infty(H_n)$每步约增长34倍，这是用有理数运算精确算出的（@alg:cond-hilbert-exact）。范德蒙德矩阵也呈指数增长，在切比雪夫点上的增长较慢（@fig:cond-vandermonde）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert x \rVert_p$ | 一个由下标命名的范数：向量的$p$-范数，矩阵的算子范数，带有$F$的弗罗贝尼乌斯范数，带有$S_p$的施特拉滕范数，带有$(k)$的Ky Fan范数，以及带有$D$的对偶范数 | @sec:cond-vector-norms |
| $\kappa_p(A)$ | 矩阵$\lVert A \rVert \, \lVert A^{-1} \rVert$在其下标所指范数下的条件数$A$ | @sec:cond-problems |
| $\lvert A \rvert$ | $A$ 的元素模的矩阵，各元素之间按对应位置比较不等式 | @sec:cond-componentwise |
| $\operatorname{cond}(A)$ | Skeel's 条件数 $\lVert\, \lvert A^{-1} \rvert \, \lvert A \rvert \,\rVert_\infty$ 为矩阵 $A$，且 $\operatorname{cond}(A, x)$ 为在 $x$ 处的分量条件数 | @sec:cond-componentwise |
