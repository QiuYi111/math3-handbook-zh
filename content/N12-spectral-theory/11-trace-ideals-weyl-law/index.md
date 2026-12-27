---
title: 迹理想与狄利克雷拉普拉斯算子的韦伊定律
---

设$U \subset \mathbb{R}^n$为有限测度的开集，$\lambda_1 \le \lambda_2 \le \cdots$是$-\Delta_U$的特征值。$e^{t\Delta_U}$的迹$\sum_k e^{-t\lambda_k}$在$t \to 0$时的行为类似于$|U| / (4\pi t)^{n/2}$，对于正方形，其后续项涉及边界和角点（@fig:trid-opening）。本章从奇异值出发构建迹，进而将迹的行为推广为每一个有限测度开集的韦伊定律。

::: figure fig:trid-opening {fig=n12-trid-opening width=0.95}
(a) 正方形（实线）边长为 $\pi$ 的热迹，对比 @eq:trid-square-trace（虚线）的前一项、二项和三项。 (b) 误差的以10为底的对数。三项时，误差为 $7 \cdot 10^{-5}$ 在 $t = 1$ 处，且在 $t \le 0.2$ 处低于 $10^{-20}$。
:::

## 目标

学完本章后，你可以：

- 使用施瓦茨类、霍尔德不等式和对偶性；
- 在任意正交归一基底下计算迹。
- 用Birman-Schwinger原理计算束缚态的数量；
- 求出直到$O(\sqrt t)$的热迹，并推导韦伊定律；
- 从下方界估计狄利克雷特征值的和，并计算热迹。

## 先决条件

第四至第九章：紧谱、狄利克雷拉普拉斯算子 $-\Delta_U$（@def:qfrm-dirichlet-laplacian）、热算子的支配性（@prop:qfrm-domination）、$-\Delta + V$以及计数函数（@def:mmax-counting-function）。N7章：奇异值与迹类算子。N8章：傅里叶变换、热核 $K_t$以及θ恒等式（@thm:psum-theta）。

如同第8章所述，$\langle x, y \rangle$关于$y$是线性的，而$-\Delta$是乘子$4\pi^2 |\xi|^2$。$\omega_n$是单位球在$\mathbb{R}^n$中的体积，且$\lambda_k = \mu_k(-\Delta_U)$。我们记$J$为Volterra算子，N7称之为$V$。
