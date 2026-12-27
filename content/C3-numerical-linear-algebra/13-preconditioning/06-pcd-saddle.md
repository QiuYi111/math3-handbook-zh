---
title: 鞍点系统
---

带约束的问题会导致对称矩阵但不是正定的。斯托克斯方程、二次规划的最优性条件以及带约束的最小二乘问题都会产生一个**鞍点系统**。
$$ K \begin{pmatrix} u \\ v \end{pmatrix} = \begin{pmatrix} f \\ g \end{pmatrix} , \qquad K = \begin{pmatrix} A & B^{\mathsf T} \\ B & 0 \end{pmatrix} , $$ {#eq:pcd-saddle}
其中$A$是$n$阶对称正定矩阵，$B$是大小为$m \times n$、秩为$m < n$的矩阵。分块消去$K = \begin{pmatrix} I & 0 \\ B A^{-1} & I \end{pmatrix} \begin{pmatrix} A & 0 \\ 0 & -S \end{pmatrix} \begin{pmatrix} I & A^{-1} B^{\mathsf T} \\ 0 & I \end{pmatrix}$使用 Schur 补$S = B A^{-1} B^{\mathsf T}$，它是正定的。由 Sylvester 惯性定理，$K$有$n$个正特征值和$m$个负特征值。所以 CG 不适用，首选方法是 MINRES（@def:gmr-minres）。

本节的例子包含$n = 20$、$m = 8$、$A = \operatorname{tridiag}(-1, 4, -1)$和$b_{ij} = \sin(i j)$。$K$的28个特征值位于$[-2.436, 7.461]$内，其中8个为负，且$\kappa(K) = 6.137$。MINRES需要26步将残差减小到$10^{8}$。Murphy、Golub和Wathen证明了块对角预处理子可在3步内完成@murphy2000。

::: theorem thm:pcd-saddle-three (三个特征值)
设$K$如@eq:pcd-saddle和$P = \operatorname{diag}(A, S)$中$S = B A^{-1} B^{\mathsf T}$所述。则$P^{-1} K$可对角化，其特征值为1，重数为$n - m$，以及$(1 + \sqrt{5})/2$和$(1 - \sqrt{5})/2$，每个的重数为$m$。因此$q(P^{-1} K) = 0$成立于$q(\lambda) = (\lambda - 1)(\lambda^{2} - \lambda - 1)$。
:::

::: proof
设$P^{-1} K x = \lambda x$，其中$x = (u, v) \ne 0$。则$A u + B^{\mathsf T} v = \lambda A u$和$B u = \lambda S v$，即
$$ (\lambda - 1) A u = B^{\mathsf T} v , \qquad B u = \lambda S v . $$ {#eq:pcd-saddle-eig}

情形$\lambda = 1$。则$B^{\mathsf T} v = 0$，所以$v = 0$（因为$B^{\mathsf T}$具有满列秩）。于是$B u = 0$。反过来，$B$的零空间中每个$u \ne 0$都对应$\lambda = 1$的一个特征向量$(u, 0)$。该零空间的维数为$n - m$。

情形$\lambda \ne 1$。于是$u = A^{-1} B^{\mathsf T} v / (\lambda - 1)$，所以$v \ne 0$，第二个方程变为$S v / (\lambda - 1) = \lambda S v$。由于$S$可逆，$\lambda (\lambda - 1) = 1$，因此$\lambda = (1 \pm \sqrt{5})/2$。反过来，对每个根$\lambda$和每个$v \ne 0$，数对$(A^{-1} B^{\mathsf T} v / (\lambda - 1), v)$都是@eq:pcd-saddle-eig的解。取$\mathbb{R}^{m}$的一组基$v$，对每个根都可得到$m$个线性无关的特征向量。

不同特征值对应的特征向量线性无关，所以我们有$(n - m) + 2m = n + m$个线性无关的特征向量，$P^{-1} K$可对角化。于是$q(P^{-1} K) = 0$，因为$q$在每个特征值处都为零。
:::

MINRES需要对称矩阵。令$P = C C^{\mathsf T}$，其中$C = \operatorname{diag}(L_A, L_S)$，由$A$和$S$的Cholesky因子给出，并令$H = C^{-1} K C^{-\mathsf T}$。它是与$P^{-1} K$相似的对称矩阵，所以$q(H) = 0$。由于$q(0) = 1$，多项式$q$满足MINRES残差界的要求。因此由@prop:gmr-finite，3步后残差为零。@fig:pcd-saddle给出了这三个特征值。在@fig:pcd-saddle-minres中，对$H$使用MINRES的残差依次为1、0.6039、0.4611，之后低于$10^{-14}$。

::: algorithm alg:pcd-saddle (块对角预条件子与MINRES方法)
1. 分解$A = L_A L_A^{\mathsf T}$，构造$S = B A^{-1} B^{\mathsf T}$，再分解$S = L_S L_S^{\mathsf T}$
2. $C \leftarrow \operatorname{diag}(L_A, L_S)$
3. 在$H y = C^{-1} (f, g)$上运行@alg:gmr-minres，其中$H = C^{-1} K C^{-\mathsf T}$，并通过三角方程求解来计算$C^{-1}$和$C^{-\mathsf T}$
4. 返回 $(u, v) = C^{-\mathsf T} y$
:::

::: figure fig:pcd-saddle {fig=c3-pcd-saddle width=0.85}
鞍点矩阵$K$（上图，28个特征值位于$[-2.436, 7.461]$，其中8个为负）和$P^{-1} K$（下图）的特征值。第二组中，$(1 - \sqrt{5})/2$出现八次，1出现十二次，$(1 + \sqrt{5})/2$出现八次，均精确到$10^{-12}$。
:::

该定理描述的是理想情况。形成$S$的代价与求解整个方程组相当。实际中，把$A$和$S$换成谱等价、且易于计算的矩阵$\hat{A}$和$\hat{S}$。对斯托克斯方程，$\hat{A}$取为拉普拉斯算子的一次多重网格循环，$\hat{S}$取为压力质量矩阵的对角线部分。此时$\hat{P}^{-1} K$的特征值位于$[-a, -b] \cup [c, d]$内，其中$a, b, c, d > 0$与$h$无关；当$\hat{A}$和$\hat{S}$接近$A$和$S$时，特征值靠近三个点。如同在@prop:gmr-minres-intervals中一样，此时MINRES的步数上界与$h$无关@benzigolubliesen2005。

::: figure fig:pcd-saddle-minres {fig=c3-pcd-saddle-minres width=0.85}
鞍点系统的MINRES残差：在$K$上（26步达到$10^{-8}$），以及在$H = C^{-1} K C^{-\mathsf T}$上使用块对角预条件子（1、0.6039、0.4611，第3步时低于$10^{-14}$）。
:::

::: check chk:pcd-saddle
1. $K$有多少个负特征值，为什么？
2. 由三个特征值，$\kappa(H)$是多少？
3. 为何该方法在实践中不会形成$S = B A^{-1} B^{\mathsf T}$？
:::
