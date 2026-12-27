---
title: 正则分裂
---

分裂 $A = M - N$ 得到迭代 $M x_{k+1} = N x_k + b$，其矩阵为 $G = M^{-1} N$。Varga 发现了一类分裂，其中 $A^{-1}$ 的符号决定收敛性。

::: definition def:cit-regular-splitting (规则分裂)
分裂$A = M - N$若满足$M$可逆，$M^{-1} \ge 0$且$N \ge 0$，则称为**正则分裂**。
:::

若$A = D - L - U$，其中$D > 0$为对角矩阵，且$L, U \ge 0$，则雅可比法（$M = D$，$N = L + U$）和高斯-赛德尔法（$M = D - L$，$N = U$）都是正则分裂。对于高斯-赛德尔法，$D^{-1} L$是严格下三角矩阵，所以$(D^{-1} L)^{n} = 0$，并且
$$ (D - L)^{-1} = \Bigl( \sum_{k=0}^{n-1} (D^{-1} L)^{k} \Bigr) D^{-1} \ge 0 . $$

## 正则分裂的收敛性

::: theorem thm:cit-regular-splitting (瓦尔加)
设$A = M - N$为正则分裂，且$G = M^{-1} N$。则$\rho(G) < 1$当且仅当$A$可逆且$A^{-1} \ge 0$。此时
$$ \rho(G) = \frac{\tau}{1 + \tau} , \qquad \tau = \rho(A^{-1} N) . $$ {#eq:cit-varga}
:::

::: proof
设$\rho(G) < 1$。则$(I - G)^{-1} = \sum_{k \ge 0} G^{k} \ge 0$，因为$G \ge 0$。由$A = M(I - G)$可知，$A$可逆且$A^{-1} = (I - G)^{-1} M^{-1} \ge 0$。

反之，假设$A^{-1} \ge 0$，那么$A^{-1} N \ge 0$。由@lem:cit-nonnegative可知，$\lambda = \rho(G)$是$G$的特征值，对应的特征向量为$w \ge 0$，$w \ne 0$。由$N w = \lambda M w = \lambda (A + N) w$得$(1 - \lambda) N w = \lambda A w$。若$\lambda = 1$，则$A w = 0$，这不可能。所以
$$ A^{-1} N w = \frac{\lambda}{1 - \lambda} \, w . $$
左边是$\ge 0$，$w$有一个正项，所以$\lambda / (1 - \lambda) \ge 0$。结合$\lambda \ge 0$得到$\lambda < 1$，并有$\lambda / (1 - \lambda) \le \tau$，所以$\lambda \le \tau / (1 + \tau)$。

对于另一个不等式，@lem:cit-nonnegative给出$v \ge 0$、$v \ne 0$，以及$A^{-1} N v = \tau v$。由$M = A + N = A(I + A^{-1} N)$得到$G = (I + A^{-1} N)^{-1} A^{-1} N$，所以$G v = \frac{\tau}{1 + \tau} v$。因此$\rho(G) \ge \tau / (1 + \tau)$。
:::

函数$t \mapsto t / (1 + t)$在$[0, \infty)$上是递增的。因此较小的$\tau$会带来更快的迭代，从而提供一种比较两种分裂方法的方式。

::: proposition prop:cit-comparison (分裂方法的比较)
设$A = M_1 - N_1 = M_2 - N_2$为两个正则分裂，满足$A^{-1} \ge 0$。若$N_1 \le N_2$，则$\rho(M_1^{-1} N_1) \le \rho(M_2^{-1} N_2) < 1$。
:::

::: proof
由$A^{-1} \ge 0$得$0 \le A^{-1} N_1 \le A^{-1} N_2$，所以$\tau_1 \le \tau_2$由@lem:cit-nonnegative。将@eq:cit-varga应用于两个分解式。
:::

例：对于5点矩阵，雅可比法有$N = B$和$A = 4I - B$。$A^{-1} B$的特征值是$\beta / (4 - \beta)$，对应于$B$的特征值$\beta$，所以$\tau = \cos \pi h / (1 - \cos \pi h)$。然后$\tau / (1 + \tau) = \cos \pi h$，这与@eq:cit-jacobi-eig一致。

## 斯坦因-罗森堡定理

::: theorem thm:cit-stein-rosenberg (斯坦-罗森堡)
设$A = D - L - U$，其中$D$为对角矩阵且对角元为正，$L, U \ge 0$分别为严格下三角和严格上三角矩阵。则$\rho(G_J) < 1$当且仅当$\rho(G_{GS}) < 1$。此时$\rho(G_{GS}) \le \rho(G_J)$。
:::

::: proof
雅可比法和高斯-赛德尔法是$A$的正则分裂。若其中一种收敛，则$A^{-1} \ge 0$由@thm:cit-regular-splitting得出。然后同一定理表明另一种也收敛。这两种分裂具有$N_{GS} = U \le L + U = N_J$，因此@prop:cit-comparison给出$\rho(G_{GS}) \le \rho(G_J)$。
:::

定理中的矩阵$A$是一个Z矩阵。当两种方法收敛时，$A^{-1} \ge 0$成立，因此$A$是M矩阵（依据@thm:cit-m-matrix）。所以，对于对角元为正的Z矩阵，雅可比法收敛当且仅当$A$是M矩阵。斯坦因与罗森堡的原始定理也涵盖了情况$\rho(G_J) \ge 1$：此时$\rho(G_{GS}) \ge \rho(G_J)$成立，因此高斯-赛德尔法是较差的方法（@exr:cit-stein-rosenberg-pf）。

该定理仅比较谱半径。对于5点矩阵，@sec:cit-young给出了精确关系$\rho(G_{GS}) = \rho(G_J)^{2}$。没有符号条件时，无法进行一般性比较：对某些矩阵，雅可比法收敛而高斯-赛德尔法不收敛，而对于另一些矩阵，则情况相反。

::: check chk:cit-regular
1. 对于$A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$，求$\tau = \rho(A^{-1} N)$的雅可比分裂法结果，并验证@eq:cit-varga。
2. 当$A^{-1} \ge 0$时，分裂$M = A$、$N = 0$是正则的。@thm:cit-regular-splitting对它给出什么结果？
3. 为何@thm:cit-stein-rosenberg不适用于对称正定矩阵，且非对角线元素均为正数的情况？
:::
