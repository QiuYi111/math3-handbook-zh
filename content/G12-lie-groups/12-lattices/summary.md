---
title: 本章小结
---

- $G$中的格是离散子群$\Gamma$，使得$G/\Gamma$具有有限的非零不变测度$\ne 0$（@def:mahl-lattice）。带有格的群是幺模的（@prop:mahl-unimodular）。
- 与每个陪集都相交的博雷尔集，其测度至少是体积$\operatorname{covol}(\Gamma)$（@lem:mahl-count）。
- $SL(2, \mathbb{Z})$是$SL(2, \mathbb{R})$中的格，其基本域为$\mathcal{F}$，面积为$\frac\pi3$，且它不余紧（@thm:mahl-modular）。
- $\mathbb{R}^n$中的每个格都有一个位于西格尔集中的基（@thm:mahl-siegel）。西格尔集具有有限体积，所以$SL(n, \mathbb{Z})$是$SL(n, \mathbb{R})$中的格（@thm:mahl-finite-volume）。
- 一族幺模格的闭包是紧的，当且仅当它们的所有非零向量有一个共同的正长度下界（@thm:mahl-mahler）。
- $\sum_{v \ne 0} f(v)$在所有幺模格上的平均值是$\int f$，对原始向量则是$\int f/\zeta(n)$（@thm:mahl-siegel-formula）。当$n = 2$且$r \le 1$时，出现长度小于$r$的向量的概率为$3r^2/\pi$（@eq:mahl-short）。
- 若整系数二次型在$\mathbb{Z}^n$中除$0$之外无零点，则它的群的整数点构成该群的一个余紧格（@thm:mahl-anisotropic）。
- $\alpha$是极坏可逼近的，当且仅当轨道$g_t\Lambda_\alpha$在$X_2$中有界，即对$t \ge 0$有界（@thm:mahl-dani）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{covol}(\Gamma)$ | 一个离散子群的共体积 | @sec:mahl-lattices |
| $K$ | 群$SO(n)$ | @sec:mahl-modular |
| $A$ | 行列式为$1$的正对角矩阵 | @sec:mahl-modular |
| $N$ | 对角线上为$1$的上三角矩阵 | @sec:mahl-modular |
| $a_i$ | $a$在$g = kan$中的对角线元素 | @sec:mahl-modular |
| $t_i$ | 商 $a_i/a_{i + 1}$ | @sec:mahl-modular |
| $\rho(a)$ | 密度 $\prod_{i < j} a_i/a_j$ | @sec:mahl-modular |
| $\tau(g)$ | 平面中一个基的形状$v_2/v_1 = x + iy$ | @sec:mahl-modular |
| $\mathcal{F}$ | 模域 | @sec:mahl-modular |
| $\mathfrak{S}$ | 西格尔集 | @sec:mahl-siegel |
| $X_n$ | 格的空间$SL(n, \mathbb{R})/SL(n, \mathbb{Z})$ | @sec:mahl-criterion |
| $\ell(\Lambda)$ | 最短非零向量的长度 | @sec:mahl-criterion |
| $\lambda_1$ | 在$X_n$上的不变概率测度 | @sec:mahl-criterion |
| $\zeta(n)$ | $\sum_{m \ge 1} m^{-n}$ | @sec:mahl-mean-value |
| $H$ | 二次型$Q$的群 | @sec:mahl-cocompact |
| $H_{\mathbb{Z}}$ | $H$的整数点 | @sec:mahl-cocompact |
| $\lVert x \rVert$, $c(\alpha)$ | 到最近整数的距离，和 $\inf_q q\,\lVert q\alpha \rVert$ | @sec:mahl-dani |
| $\Lambda_\alpha$ | 向量$(q\alpha - p, q)$所成的格 | @sec:mahl-dani |
| $g_t$ | 矩阵 $\operatorname{diag}(e^t, e^{-t})$ | @sec:mahl-dani |
