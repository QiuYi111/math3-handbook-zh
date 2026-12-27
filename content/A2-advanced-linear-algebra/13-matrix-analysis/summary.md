---
title: 本章小结
---

- $F^n$上的范数给出算子范数$\lVert A \rVert = \max_{\lVert x \rVert = 1} \lVert Ax \rVert$（@def:man-operator-norm），它是次可乘的（@prop:man-operator-norm-rules）。1-范数和最大范数分别是最大的列和与行和，2-范数是$\sigma_1$（@prop:man-norm-formulas）。
- 谱半径$\rho(A)$是特征值绝对值的最大值（@def:man-spectral-radius）。它不超过任何一个算子范数（@prop:man-rho-norm），而且存在着一个范数，它与谱半径相差不到$\varepsilon$（@lem:man-norm-near-rho）。
- 盖尔范德公式$\rho(A) = \lim \lVert A^k \rVert^{1/k}$（@thm:man-gelfand）表明，$A^k \to 0$当且仅当$\rho(A) < 1$。这时$I - A$可逆，其逆由诺伊曼级数给出（@prop:man-neumann）。
- 若$\kappa(A) \lVert E \rVert / \lVert A \rVert < 1$，数据按相对量$\lVert E \rVert / \lVert A \rVert$和$\lVert e \rVert / \lVert b \rVert$变化时，解的变化最多约为$\kappa(A)$倍其和（@thm:man-perturbation）。
- 计算得到的$y$恰好是某个线性方程组的解，该方程组是把$A$做了大小为$\lVert r \rVert_2 / \lVert y \rVert_2$的改动得到的（@prop:man-backward-error），而该解的相对误差至多为$\kappa(A) \lVert r \rVert / \lVert b \rVert$（@eq:man-residual-bound）。
- 特征值位于吉许戈林圆盘的并集中；若其中有$k$个圆盘与其他圆盘分离，则这组圆盘包含$k$个特征值（@thm:man-gershgorin）。严格对角占优矩阵是可逆的（@cor:man-diagonally-dominant）。
- 对于$A = V \Lambda V^{-1}$，$A + E$的特征值都在以$A$的特征值为圆心、以$\kappa(V) \lVert E \rVert$为半径的圆盘内（@prop:man-bauer-fike）。正规矩阵满足$\kappa_2(V) = 1$。
- 对于一个厄米矩阵，$\lambda_k$是雷利商（@thm:man-courant-fischer）的最大最小值。因此，每个特征值最多移动$\lVert E \rVert_2$（@cor:man-weyl），且一个主子矩阵的特征值与$A$（@cor:man-interlacing）的特征值交错。
- 一个不可约非负矩阵有一个简单的特征值$r = \rho(A) > 0$，即佩隆根，对应一个正特征向量；对于原始矩阵，其他所有特征值的模都小于该值（@thm:man-perron-frobenius）。科拉茨-维兰特界限将$r$置于最小行和与最大行和（@cor:man-collatz-wielandt）之间。
- 原始马尔可夫链以$\gamma^k$的速度趋于稳态，其中$\gamma$是第二大特征值的大小（@thm:man-markov-rate）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert x \rVert_{p}$ | 关于$F^n$的向量范数，或由下标命名的矩阵的算子范数，其中$1$、$2$或$\infty$ | @sec:man-norms |
| $\rho(A)$ | 方阵的谱半径，即其特征值的大小中的最大值 | @sec:man-spectral-radius |
