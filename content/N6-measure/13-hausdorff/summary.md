---
title: 本章小结
---

- 度量空间上的外测度若对正距离的集合可加（@def:haus-metric-outer），就称为度量的。这时每个 Borel 集都通过 Carathéodory 判据（@thm:haus-metric-borel）。
- Hausdorff 测度$\mathcal{H}^s(E)$是$E$的 δ-覆盖的最小和$\sum_j (\operatorname{diam} U_j)^s$在$\delta \to 0$时的极限（@def:haus-measure）。它是度量外测度，因而是 Borel 集上的测度（@thm:haus-properties）。$\mathcal{H}^0$是计数测度（@prop:haus-counting）。
- 常数为$L$的利普希茨映射至多把$\mathcal{H}^s$乘以$L^s$；等距映射保持它不变；比为$r$的相似映射把它乘以$r^s$（@prop:haus-lipschitz，@prop:haus-scaling）。在$\mathbb{R}$上，$\mathcal{H}^1 = m^*$。在欧几里得空间$\mathbb{R}^n$中，$\mathcal{H}^n = \kappa_n m_n$，且$1 \le \kappa_n \le n^{n/2}$（@prop:haus-lebesgue-line）。事实上$\kappa_n = 2^n/\alpha_n$，我们不加证明地给出。关于距离$d_\infty$，有$\mathcal{H}^n = m_n$。
- $\mathcal{H}^s(E)$在$s$的某一个取值处从$\infty$跳到$0$，这个取值就是豪斯多夫维数（@thm:haus-jump，@def:haus-dimension）。它是单调的，具有可数可加性，且不会被利普希茨映射增大（@prop:haus-countable-stability）。可数集的维数为$0$，$\mathbb{R}^n$中非空开集的维数为$n$。$C^1$类且导数不为零的曲线，维数为$1$（@ex:haus-dimension-examples）。
- 比例$r_i$的相似维数是$\sum_i r_i^s = 1$（@def:haus-similarity-dimension，@alg:haus-similarity）的根$s$。相似映射的吸引子$F$满足$\mathcal{H}^s(F) \le (\operatorname{diam} F)^s$。在开集条件下有$\dim_H F = s$，我们不加证明地给出（@thm:haus-self-similar）。
- 质量分布原理给出下界（@thm:haus-mass-distribution）。用它和 Cantor 测度可得$\frac12 \le \mathcal{H}^s(C) \le 1$，其中$s = \log 2/\log 3$（@prop:haus-cantor）。
- 盒计数维数统计的是边长为$\delta$的单个网格中与集合相交的立方体个数（@def:haus-box-dimension），并且有$\dim_H \le \underline{\dim}_B \le \overline{\dim}_B$（@thm:haus-box-compare）。$[0, 1]$中的有理数，盒计数维数为$1$，豪斯多夫维数为$0$。对于比例相等且满足开集条件的自相似集，两者相等；双对数拟合的斜率可用来估计它们（@alg:haus-box-count）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{diam} A$, $\operatorname{dist}(A, B)$ | 一个集合的直径，以及两个集合之间的距离 | @sec:haus-metric-outer |
| $\mathcal{H}^s_\delta$, $\mathcal{H}^s$ | 直径至多为$\delta$的覆盖的豪斯多夫和，以及$s$维豪斯多夫测度 | @sec:haus-measure |
| $\alpha_n$, $\kappa_n$ | $\mathbb{R}^n$中单位球的体积，以及满足$\mathcal{H}^n = \kappa_n m_n$的常数 | @sec:haus-measure |
| $m_n(E)$ | 一个集合的勒贝格测度 $E \subseteq \mathbb{R}^n$，来自第三章 | @sec:haus-measure |
| $\dim_H E$ | $E$的豪斯多夫维数 | @sec:haus-dimension |
| $\varphi(s)$ | 各比例幂之和$\sum_i r_i^s$ | @sec:haus-self-similar |
| $\mu_c$ | Cantor 测度，其分布函数为 Cantor 函数$c$ | @sec:haus-self-similar |
| $N_\delta(E)$ | 边长为$\delta$的网格立方体中与$E$相交的数量 | @sec:haus-box |
| $\underline{\dim}_B E$, $\overline{\dim}_B E$, $\dim_B E$ | 下盒计数维数、上盒计数维数和盒计数维数 | @sec:haus-box |
