---
title: 一图看里程碑
---

设$A$为$n \times n$的对称正定矩阵，$x^{*}$为$A x = b$的解。共轭梯度法从$x_0 = 0$出发，在 Krylov 子空间$\mathcal{K}_k(A, b)$中取$x_k$。误差为$e_k = x^{*} - x_k$，用@def:cgm-energy-norm的范数$\lVert e \rVert_A = (e^{\mathsf T} A e)^{1/2}$来度量。记$\kappa = \lambda_n / \lambda_1$为最大特征值与最小特征值之比，C1 证明了$\lVert e_k \rVert_A \le 2 \sigma^k \lVert e_0 \rVert_A$，其中
$$ \sigma = \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} . $$ {#eq:cgm-sigma}

@fig:cgm-opening在@sec:cit-opening的$m \times m$网格的五点矩阵上运行 CG，右端项来自 Go 测试的生成器。其条件数为$\kappa = \cot^{2}(\pi / (2(m + 1)))$，在$m = 15$、$31$、$63$时分别为 103.1、414.3 和 1659.4。收敛速率分别为$\sigma = 0.8207$、$0.9063$和$0.9521$。0.9063 是第 9 章同一网格上 Jacobi 方法做切比雪夫加速的速率。CG 无需知道特征值区间就达到了这个速率。

图中有三点很突出。误差在每一步都不超过该界，这是必然的。将$m$加倍，$\sqrt{\kappa}$约加倍，步数也约加倍：42、83 和 166 步使误差达到$10^{-6}$。而 CG 只需比该界所要求的步数略多一点，即 74、148 和 296 步。

本章逐一说明这些内容。@sec:cgm-derivation从 Lanczos 过程导出 CG，并说明其迭代步为何是最优的。@sec:cgm-polynomial把最优性转化为一个多项式问题。@sec:cgm-chebyshev在区间上求解该问题，并证明仅凭$\kappa$得不到更好的界。@sec:cgm-superlinear说明区间内的特征值如何让 CG 突破该界。@sec:cgm-finite研究浮点计算中的 CG，@sec:cgm-normal将 CG 用于最小二乘。

::: check chk:cgm-opening
1. 证明当$m$较大时，$\sqrt{\kappa} \approx 2(m + 1)/\pi$成立。为何步骤数的增长趋势为$m$？
2. 由$\kappa = 414.3$求$\sigma$。
3. CG 使$\mathcal{K}_k(A, b)$中的误差的哪种范数尽可能小？
:::
