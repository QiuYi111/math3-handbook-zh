---
title: 本章小结
---

- CG取$\mathcal{K}_k(A, b)$中使能量范数$\lVert x \rVert_A$误差最小的向量。它是带$J_k$的$L D L^{\mathsf T}$分解的Lanczos方法，其方向共轭（@thm:cgm-lanczos-cg，@prop:cgm-conjugate-directions）。
- 误差是$p_k(A) e_0$，其中$p_k \in \mathcal{P}_k^0$是在@eq:cgm-weighted加权范数下的最佳多项式，因此特征值上的问题给出了它的界（@eq:cgm-minmax）。
- 在$[a, b]$上，移位切比雪夫多项式解决了极小极大问题，其值为$1/T_k(\gamma) = 2/(\sigma^{k} + \sigma^{-k})$（@thm:cgm-chebyshev-minmax，@prop:cgm-cosh-form）。这给出了界$2\sigma^{k}$，以及约$\tfrac12 \sqrt{\kappa} \ln(2/\varepsilon)$步（@cor:cgm-kappa-bound，@prop:cgm-steps）。
- 一个很大的离群值只多花一步，一个很小的离群值多花几步（@thm:cgm-outlier）。聚在一起的特征值，以及收敛到极端特征值的Ritz值，使CG比该界更快（@prop:cgm-cluster）。
- 在浮点运算中，Lanczos向量会失去正交性，CG需要更多步数。它的表现，相当于在一个特征值接近$A$的更大矩阵上运行精确CG（@thm:cgm-greenbaum）。
- 将$\alpha_j \lVert r_j \rVert^{2}$在之后的$d$步上求和，可从下方估计误差的能量范数（@thm:cgm-error-estimate）。仅看残差可能会产生$\sqrt{\kappa}$倍的误导（@eq:cgm-stop）。
- CGNR 或 CGLS 在不显式形成 $A^{\mathsf T} A$的情况下，对法方程组进行共轭梯度法运算，速度为 $\kappa(A)^{2}$。LSQR 使用戈卢布-卡汉双对角化方法，在精确算术下给出相同的迭代结果（@thm:cgm-lsqr-cgls）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert x \rVert_A$ | 能量范数 $\sqrt{x^{\mathsf T} A x}$ | @sec:cgm-derivation |
| $e_k$ | 步骤 $k$ 的误差 $x^{*} - x_k$ | @sec:cgm-derivation |
| $r_k$ | 第$k$步的残差$b - A x_k$ | @sec:cgm-derivation |
| $p_k$ | 步骤 $k$的搜索方向 | @sec:cgm-derivation |
| $\mathcal{P}_k^0$ | 最高次数为 $k$ 的多项式，带有 $p(0) = 1$ | @sec:cgm-polynomial |
| $T_k$ | 度为$k$的切比雪夫多项式 | @sec:cgm-chebyshev |
| $\gamma$ | 区间外的点 $(b + a)/(b - a)$ | @sec:cgm-chebyshev |
| $\sigma$ | 率 $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ | @sec:cgm-chebyshev |
| $\kappa$ | 条件数 $\lambda_n/\lambda_1$ | @sec:cgm-chebyshev |
