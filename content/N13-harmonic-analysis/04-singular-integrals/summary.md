---
title: 本章小结
---

- 每个$f \in L^1$在高度$\alpha$处为$g + \sum_k b_k$：$|g| \le 2^n \alpha$，每个$b_k$具有整数$0$，并位于一个二进制立方体$Q_k$上。这些立方体互不相交，它们的总测度至多为$\frac1\alpha \lVert f \rVert_1$（@thm:hcz-decomposition）。
- 一个算子具有关于$L^2$的有界性，且其核满足霍尔曼德条件，则对$L^1$有弱有界性，对$L^p$有有界性，适用于$1 < p \le 2$。若转置核也满足该条件，则这些有界性也适用于$1 < p < \infty$（@thm:hcz-weak）。
- 对于卷积来说，只要满足以下三个条件，$K$就足够了：大小、光滑性以及在壳层上的有界积分。截断运算具有统一的上界，并且当壳层上的积分收敛时，它们也收敛（@thm:hcz-main）。
- 一个核$\Omega(x / |x|) |x|^{-n}$需要$\int \Omega \, d\sigma = 0$。它的符号有一个公式（@prop:hcz-symbol）。对于奇数$\Omega \in L^1$，其界限可由直线（@thm:hcz-rotations）得出。
- 瑞利变换的符号为$-i \xi_j / |\xi|$。因此$\lVert \partial_i \partial_j u \rVert_p \le \lVert H \rVert_p^2 \lVert \Delta u \rVert_p$（@cor:hcz-riesz-norm）。在常数因子下，它们是$L^2(\mathbb{R}^n)$上唯一满足与平移、缩放相交换且在所有正交变换下坐标变换的有界算子（@prop:hcz-riesz-rotation）。
- 最大的截断在某点处被$Tf$和$f$（@thm:hcz-cotlar）的最大函数所限制。这给出了几乎处处收敛（@cor:hcz-pointwise）。
- 弱界以及对$L^p$的界在有限维希尔伯特空间中的值上成立，且常数与维度无关（@thm:hcz-vector）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $b_k$, $Q_k$ | 差的部分和停止的立方体 | @sec:hcz-decomposition |
| $K(x, y)$ | 奇异积分的核 | @sec:hcz-weak |
| $T_\varepsilon$, $T_{\varepsilon,R}$ | 截断积分 | @sec:hcz-main |
| $S^{n-1}$ | 单位球 | @sec:hcz-homogeneous |
| $R_j$ | 兰兰变换 | @sec:hcz-riesz |
| $T^* f$ | $T$的最大幅截断 | @sec:hcz-truncations |
