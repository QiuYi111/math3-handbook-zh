---
title: 分裂、多项式与近似逆
---

不完全分解是顺序进行的：第$i$行要等它前面的各行算完。本节汇集各类预条件子：有的由第9章的分裂构造，有的由$A$的多项式构造，有的由每列的最小二乘问题构造。本节还讨论各自的代价。

## 雅可比法和SSOR法

第9章的每个收敛分裂$A = M - N$都把它的$M$作为预条件子。从$x = 0$出发对分裂做一步，得到$x_1 = M^{-1} b$；使用同一$M$的Krylov方法比该固定迭代更有效。雅可比分裂给出$M = D$，见@sec:pcd-equivalence。高斯-赛德尔分裂给出$M = D - L$，它不对称。SSOR（@def:cit-ssor，已回顾）给出对称的$M$。

::: proposition prop:pcd-ssor-symmetric (SSOR 预条件子)
设$A = D - L - L^{\mathsf T}$为对称正定矩阵，$D$为对角矩阵，$L$为严格下三角矩阵，且$0 < \omega < 2$。设
$$ \check{L} = \frac{1}{\sqrt{\omega (2 - \omega)}} (D - \omega L) D^{-1/2} . $$ {#eq:pcd-ssor-factor}
于是，@prop:cit-ssor-split的SSOR矩阵$M$等于$\check{L} \check{L}^{\mathsf T}$；$\check{L}$是下三角矩阵，对角线为正，其结构模式与$A$的下三角部分相同。用$M$求解只需做两次三角求解，不需要分解。
:::

::: proof
乘开得$\check{L} \check{L}^{\mathsf T} = (\omega (2 - \omega))^{-1} (D - \omega L) D^{-1/2} D^{-1/2} (D - \omega L^{\mathsf T})$，即@prop:cit-ssor-split中的$M$。$\check{L}$的对角线为$D^{1/2} / \sqrt{\omega(2 - \omega)} > 0$，其严格下三角部分是$L D^{-1/2}$的倍数，其模式与$L$相同。
:::

所以，**SSOR预条件子**看起来像IC(0)，只是其中的因子无需计算。由已回顾的@prop:cit-ssor-split，$M$正定，$M^{-1} A$的特征值位于$(0, 1]$中。当$\omega$接近SOR的最优值时，在模型问题上$\kappa(M^{-1} A)$为$h^{-1}$阶，而$\omega = 1$为$h^{-2}$[@axelsson1994]。我们不加证明地给出这一点。在@fig:pcd-kappa-h中，取$\omega_{\mathrm{opt}}$的SSOR在$m = 63$时有$\kappa = 16.20$，比值接近2。在@fig:pcd-opening中它需要34步，是五种中最少的。

## 多项式预条件子

**多项式预条件子**是形如$M^{-1} = p(A)$的预条件子，其中$p$是低次多项式。它只需要与$A$相乘，这样便于并行；在$M^{-1}$内部不需要做内积。

::: proposition prop:pcd-neumann (奈曼级数预条件子)
设 $A = I - B$，其中$\rho(B) < 1$，且$p_k(A) = I + B + \dots + B^{k - 1}$是关于$A$的$k - 1$次多项式。则$p_k(A) A = I - B^{k}$。它的特征值为$1 - \mu^{k}$，对应$B$的特征值$\mu$，且都位于以 1 为中心、半径为$\rho(B)^{k}$的圆盘内。
:::

::: proof
求和裂项相消：$(I + B + \dots + B^{k - 1})(I - B) = I - B^{k}$。由于$B = I - A$，$p_k(A)$是关于$A$的多项式。$I - B^{k}$的特征值为$1 - \mu^{k}$，且$\lvert \mu^{k} \rvert \le \rho(B)^{k}$。
:::

作雅可比缩放后，$D^{-1/2} A D^{-1/2} = I - B$，且对对角元为正的严格对角占优$A$（@exr:pcd-neumann），$\rho(B) < 1$成立。奈曼多项式只在$\lambda = 1$附近表现好。若$A$的谱位于已知区间$[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$内，则最佳选择使$1 - \lambda p(\lambda)$成为@eq:cit-chebyshev-p的缩放切比雪夫多项式，其定义见上。此时在该区间上，$\lambda p(\lambda)$与 1 的差不超过$1 / T_k(\sigma)$。

但这有局限。CG 已经对实际谱选用最优多项式。次数为$k - 1$的多项式预条件子使每步外迭代需要$k$次矩阵-向量乘法，总的乘法次数不会少于 CG。它节省的是内积；在并行机器上，每次内积都需要一次全局求和。

## 稀疏近似逆

为何要近似$A$再求逆，而不直接近似$A^{-1}$呢？这样预处理矩阵是稀疏矩阵，应用它只需一次乘法。

::: definition def:pcd-spai (稀疏近似逆)
设$J$是一组位置。$A$在$J$上的**稀疏近似逆**（SPAI）是满足$m_{ij} = 0$（对$(i, j) \notin J$成立）的所有$M$中，使$\lVert A M - I \rVert_F$最小的矩阵$M$。
:::

弗罗贝尼乌斯范数使问题可以按列拆开，这正是 SPAI 能并行计算的原因[@grote1997]。

::: proposition prop:pcd-spai-columns (每一列一个最小二乘问题)
设$J_j = \{ i : (i, j) \in J \}$为列$j$中$M$的允许行，$I_j$为$A$中满足$t \in J_j$的列$a_t$非零的那些行。则极小化矩阵的列$m_j$满足$m_j(J_j) = \hat{m}_j$，其中$\hat{m}_j$使$\lVert A(I_j, J_j) \hat{m} - e_j(I_j) \rVert_2$最小。这$n$个问题相互独立，每个的大小为$\lvert I_j \rvert \times \lvert J_j \rvert$。
:::

::: proof
$\lVert A M - I \rVert_F^{2} = \sum_j \lVert A m_j - e_j \rVert_2^{2}$，且第$j$项只依赖于$m_j$。因此我们逐项单独极小化。由于$m_j$在$J_j$之外为零，$A m_j = \sum_{t \in J_j} m_{tj} a_t$，且该向量在行$I_j$之外为零。行$I_j$之外的行上，再加上$\lVert e_j \rVert^{2}$在这些行上的值，为 0 或 1。行$I_j$上，再加上$\lVert A(I_j, J_j) m_j(J_j) - e_j(I_j) \rVert_2^{2}$。
:::

::: algorithm alg:pcd-spai (固定模式下的稀疏近似逆)
1. 对于$j = 1, \dots, n$，独立地
2. | $J_j \leftarrow$列$j$的允许行，$\ I_j \leftarrow$中$A(:, J_j)$非零的行
3. | 用 QR 方法求解 $\min \lVert A(I_j, J_j) \hat{m} - e_j(I_j) \rVert_2$
4. | $m_j(J_j) \leftarrow \hat{m}$，其他地方为零
:::

Grote 和 Huckle 逐步扩大$J_j$，每次加入最能减小列$j$残差的行。我们把$J$固定为$A$的模式，如@fig:pcd-spai左半部分所示。在$8 \times 8$网格中，内部列$j$满足$\lvert J_j \rvert = 5$和$\lvert I_j \rvert = 13$。$M$的第27列对角线上为$17/61$，四个相邻位置为$3/61$。于是$\lVert A M - I \rVert_F = 2.013$，而雅可比矩阵$M = I/4$为 3.742。列残差为 0.155 到 0.286，雅可比矩阵为 0.354 到 0.5。

::: figure fig:pcd-spai {fig=c3-pcd-spai width=0.9}
在$8 \times 8$网格上，稀疏近似逆$M$分别采用$A$的模式（左，288 个非零元）和$A^{-1}$的模式（右）。$A^{-1}$的 4096 个元素全部非零，其中 3756 个超过最大元素的 1%。低于 1% 的元素为灰色。
:::

@fig:pcd-spai显示了它的弱点。椭圆算子的逆是离散格林函数，稠密且衰减慢，因此稀疏的$M$只能抓住它的大块部分。当$A^{-1}$衰减很快时，SPAI 效果最好，例如强对角占优的矩阵。

::: check chk:pcd-splitting
1. 哪一矩阵@prop:pcd-ssor-symmetric起到 IC(0) 因子的作用？
2. 对于$\rho(B) = 0.5$和$k = 3$，$p_k(A) A$的特征值位于哪个圆盘内？
3. 为何稀疏近似逆的列可以并行计算？
:::
