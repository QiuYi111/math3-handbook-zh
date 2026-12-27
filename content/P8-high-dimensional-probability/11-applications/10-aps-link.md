---
title: C6 中的压缩感知
---

## 给定矩阵和随机矩阵 {#sec:aps-c6-link link=C6}

C6 从矩阵的角度处理同样的恢复问题。在那里，$k$ 是非零元素的个数，$N$ 是维数。一个给定的矩阵能精确恢复所有 $k$-稀疏向量，当且仅当它的核中没有非零向量把 $\ell^1$ 范数的至少一半放在 $k$ 个坐标上（@def:cpsr-null-space-property，@thm:cpsr-null-space）。这就是对所有大小为 $k$ 的支持集同时成立的 @prop:aps-kernel；而 @eq:aps-null-space 是对核中单个向量的相反不等式。

C6 的等距常数使用平方 $\lVert Ax \rVert^2$，系数中有因子 $1/\sqrt m$（@def:cpsr-isometry）。借助更精细的证明，用这些常数恢复只需 $2k$ 个坐标，而不是 $3k$ 个（@thm:cpsr-exact-recovery）。为此目的，$m$ 在 @thm:aps-isometry 中的阶不能改进。若一个矩阵能恢复所有 $2k$-稀疏向量，则 $m \ge k \log(N/(4k))/\log 9$（@thm:cpsr-lower-bound）。C6 还有工程师实际使用的算法。
