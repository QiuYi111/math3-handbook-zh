---
title: 本章小结
---

- 经典Gram-Schmidt、修改型Gram-Schmidt、重复两次的经典Gram-Schmidt以及Householder QR分别在$u \kappa^{2}$、$u \kappa$、$u$和$u$（@fig:qrl-orthogonality）处失去正交性。
- Householder QR选择的$\alpha$的符号与$x_1$的符号相反，有$1 \le \beta \le 2$，计算代价为$2 m n^{2} - \tfrac23 n^{3}$次浮点运算。紧凑型WY形式$I - Y T Y^{\mathsf T}$用矩阵乘积来施加一组反射（@eq:qrl-beta、@prop:qrl-householder-cost、@def:qrl-wy、@prop:qrl-wy）。
- 一个吉文斯旋转使一个元素变为零，且@alg:qrl-givens计算$c$和$s$时不会溢出。旋转将赫申伯格矩阵分解只需$O(n^{2})$次浮点运算，且$R Q$仍是赫申伯格矩阵（@def:qrl-givens、@prop:qrl-givens-safe、@eq:qrl-hessenberg-qr）。
- Householder QR 是向后稳定的：$A + \Delta A = Q [\hat{R}; 0]$中$Q$恰好正交，且$\lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2$（@thm:qrl-householder-stable）。
- 即使在浮点运算下，对$A$做修改的Gram-Schmidt也等价于对$A$补上$n$行零后再做Householder QR。它的$\hat{R}$是向后稳定的，而它的$\hat{Q}$会随着$u \kappa$的增大而失去正交性（@thm:qrl-mgs-householder、@thm:qrl-mgs-orthogonality）。
- 最小二乘解的条件数为$2 \kappa / \cos \theta + \kappa^{2} \tan \theta$，其中$\theta$是$b$与$A$的列空间之间的夹角。QR 方法是向后稳定的，而正规方程即使当$\theta = 0$时，也会产生大小为$u \kappa^{2}$的误差（@thm:qrl-ls-perturbation、@thm:qrl-ls-backward-stable、@fig:qrl-ls-sensitivity）。
- 增广系统$K_\alpha$是对称不定的，其特征值为$\alpha$和$\alpha/2 \pm \sqrt{\alpha^{2}/4 + \sigma_i^{2}}$。当$\alpha$接近$\sigma_n$时，它的条件数量级为$\kappa$（@def:qrl-augmented-system、@prop:qrl-augmented）。
- 列主元选主元给出$\lvert r_{11} \rvert \ge \lvert r_{22} \rvert \ge \dots$，并能揭示大多数矩阵的秩。在卡汉矩阵上它不做交换，而且当$n = 50$时，$\lvert r_{nn} \rvert$比$\sigma_n$大$2.0 \cdot 10^{6}$倍。强秩揭示 QR 把这一倍数限制为$n$的多项式（@def:qrl-column-pivoting、@def:qrl-kahan-matrix、@prop:qrl-kahan、@fig:qrl-kahan）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\alpha$ | $x$ 经 Householder 反射后的像 $\alpha e_1$，其中 $\alpha = -\operatorname{sign}(x_1) \lVert x \rVert_2$ | @sec:qrl-householder |
| $\beta$ | 用Householder向量$v$存储的数$2/(v^{\mathsf T} v)$ | @sec:qrl-householder |
| $Y$、$T$ | Householder 向量矩阵与紧凑 WY 形式中的上三角矩阵 | @sec:qrl-householder |
| $c$、$s$ | 吉文斯旋转的余弦和正弦 | @sec:qrl-givens |
| $\tilde{\gamma}_k$ | 小整数常数 $c$ 对应的常数 $c k u/(1 - c k u)$ | @sec:qrl-stability |
| $\theta$ | 最小二乘问题中 $b$ 与 $A$ 的列空间之间的夹角 | @sec:qrl-ls-condition |
| $K_\alpha$ | 增广矩阵，包含块 $\alpha I$、$A$、$A^{\mathsf T}$ 和 0 | @sec:qrl-ls-condition |
| $\Pi$ | 列主元 QR 分解中各列的排列 | @sec:qrl-pivoting |
| $K_n(\theta)$ | 阶数为 $n$ 的卡汉矩阵 | @sec:qrl-pivoting |
