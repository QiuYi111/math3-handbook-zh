---
title: 同一个问题，速度提高许多倍
---

@sec:cit-opening在$63 \times 63$网格上的模型问题有$n = 3969$个未知数，其五点矩阵$A$满足$\kappa = 1659.4$。由@cor:cgm-kappa-bound可知，CG的步数增长约为$\sqrt{\kappa}$，而@fig:pcd-opening显示需要118步才能把残差缩小到原来的$10^{8}$分之一。

预处理子是一个对称正定矩阵$M$，具有两个性质（@def:itm-preconditioner，C1中已述）。解方程组$M z = r$的代价很低，且$M^{-1} A$比$A$更接近单位矩阵。预处理CG（@prop:itm-pcg，此前已述）每步需要一次含$M$的求解。其速度由$\kappa(M^{-1} A)$控制，而不是由$\kappa(A)$控制。图中尝试了$M$的五种选择。

- $M = I$是普通的CG。
- $M = \operatorname{diag}(A)$是雅可比预处理子。这里对角线为$4I$，因此迭代结果不变（@pit:itm-jacobi-constant）。
- $M = L L^{\mathsf T}$来自不完全Cholesky分解IC(0)，其因子保持$A$的模式，并丢弃所有填充项（@sec:pcd-incomplete）。它需要51步。
- 修改后的MIC形式将缺失的填充移到对角线上。它需要36步。
- SSOR取@eq:cit-omega-opt的最优SOR参数$\omega = 2/(1 + \sin \pi h) = 1.9065$，使用$A$的三角部分（@sec:pcd-splitting）。它需要34步。

后三种方法每步都要做两次三角求解，大约相当于一次与$A$的乘法。因此，每步的工作量最多翻倍，而步数减少为原来的1/2.3到1/3.5。

为什么有效？@fig:pcd-spectra比较了$15 \times 15$网格上IC(0)的$A$与$M^{-1} A$的特征值。$A$的225个特征值分布在0.0769到7.923之间，因此$\kappa = 103.1$。$M^{-1} A$的特征值位于$[0.1202, 1.1976]$内，故$\kappa = 9.96$，其中182个大于0.9。由@prop:cgm-cluster可知，一簇靠得很近的特征值加上少数离群值，对CG来说代价很小。

::: figure fig:pcd-spectra {fig=c3-pcd-spectra width=0.85}
五点矩阵$A$在$15 \times 15$网格上（上图）以及IC(0)因子$M$的$M^{-1} A$（下图）的特征值，按对数刻度绘制。前者位于$[0.0769, 7.923]$；后者位于$[0.1202, 1.1976]$，其中225个里有218个位于$(0.5, 1.5)$。
:::

预处理矩阵不必对称，Krylov方法也不必是CG法。@sec:pcd-forms将$M$置于左侧、右侧或两侧，并展示了在每种情况下GMRES所最小化的量。@sec:pcd-equivalence通过二次型对$\kappa(M^{-1} A)$进行界估，并处理对角缩放。@sec:pcd-incomplete构建不完全因式分解，而@sec:pcd-splitting则从分裂、多项式和最小二乘方法中构建预处理矩阵。@sec:pcd-saddle对鞍点系统进行预处理，而@sec:pcd-next概述了更进一步的内容。

::: check chk:pcd-opening
1. 为什么雅可比预处理因子在模型问题上不会改变共轭梯度法？
2. 由$\kappa = 103.1$和$\kappa = 9.96$，@prop:cgm-steps预测IC(0)会把步数减少到什么比例？
3. 为什么$M = A$是一个无用的预处理子，尽管$M^{-1} A = I$？
:::
