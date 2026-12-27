---
title: 发散
---

本节手工构造一个连续函数，使其级数在$0$处发散。做法依据 Fejér[@fejer1910]；第一个例子是 du Bois-Reymond 给出的[@duboisreymond1876]。

我们添加一些块；这些块在 sup 范数下很小，但在$0$处的部分和很大。每个块由
$$ Q_n(\theta) = \sum_{k=1}^{n} \frac{\sin k\theta}{k} , $$
A2 第 8.7 节的锯齿波的部分和构成。

::: lemma lem:fejr-sine-sums (正弦和是有界的) {lean="none: a bound on a trigonometric sum by a careful estimate; Mathlib has no such bound"}
对每一个$n \ge 1$和每一个实数$\theta$，都有$|Q_n(\theta)| \le 1 + \pi$。
:::

::: proof
$Q_n$是奇函数，周期为$2\pi$，在$0$和$\pi$处为零，所以令$0 < \theta < \pi$。令$m$为满足$m \ge \frac{1}{\theta}$的最小整数；则$m \ge 1$，且每个$k < m$都满足$k < \frac1\theta$。

头部。对$k < m$，有$|\sin k\theta| \le k\theta$，所以每一项的绝对值至多为$\theta$。这样的项共有$m - 1 < \frac{1}{\theta}$项，所以它们的和至多为$1$。

尾项。对$k \ge m$令$T_k = \sum_{j=m}^{k} \sin j\theta$。乘积公式给出$2 \sin \frac{\theta}{2} \sin j\theta = \cos (j - \frac12)\theta - \cos (j + \frac12)\theta$，所以和式相消，再结合$\sin \frac{\theta}{2} \ge \frac{\theta}{\pi}$，
$$ |T_k| = \Big| \frac{\cos (m - \frac12)\theta - \cos (k + \frac12)\theta}{2 \sin \frac{\theta}{2}} \Big| \le \frac{1}{\sin \frac{\theta}{2}} \le \frac{\pi}{\theta} . $$
结合$\sin k\theta = T_k - T_{k-1}$和$T_{m-1} = 0$分部求和，可得$n \ge m$
$$ \sum_{k=m}^{n} \frac{\sin k\theta}{k} = \sum_{k=m}^{n-1} T_k \Big( \frac1k - \frac{1}{k + 1} \Big) + \frac{T_n}{n} . $$
权重$\frac1k - \frac{1}{k+1}$为正数，并且与$\frac1n$相加等于$\frac1m$。因此尾部至多为$\frac{\pi}{\theta m} \le \pi$。
:::

## 分块

对整数$m > n \ge 1$，令
$$ B_{m,n}(\theta) = 2 \sin (m\theta) \, Q_n(\theta) = \sum_{k=1}^{n} \frac{\cos (m - k)\theta - \cos (m + k)\theta}{k} , $$ {#eq:fejr-block}
其中第二种形式来自$2 \sin m\theta \sin k\theta = \cos (m - k)\theta - \cos (m + k)\theta$。由此可得三件事。

1. 由@lem:fejr-sine-sums可知，$|B_{m,n}| \le 2(1 + \pi)$处处成立，且$B_{m,n}(0) = 0$。
2. $B_{m,n}$的频率在$m - n \le |j| \le m + n$范围内。因此$S_N B_{m,n} = 0$对$N < m - n$成立，而$S_N B_{m,n} = B_{m,n}$对$N \ge m + n$成立。
3. $S_m B_{m,n}$保留频率小于$m$的项$\cos (m - k)\theta$，舍去项$\cos (m + k)\theta$。所以
$$ S_m B_{m,n}(0) = \sum_{k=1}^{n} \frac1k \ge \log (n + 1) , $$
将和与$\int_1^{n+1} \frac{dx}{x}$作比较。

::: theorem thm:fejr-divergent (费耶尔连续函数及其发散级数) {lean="none: Fejér's construction of a continuous function with a divergent Fourier series is not in Mathlib"}
设$n_q = 2^{q^3}$、令$m_q = 2 n_q$，其中$q \ge 1$，且
$$ f(\theta) = \sum_{q=1}^{\infty} \frac{1}{q^2} B_{m_q, n_q}(\theta) . $$
则$f$在圆周上连续，$f(0) = 0$，且对每个$q$都有$S_{m_q} f(0) \ge q \log 2$。所以$f$的傅里叶级数在$0$处发散。
:::

::: proof
由事实1，第$q$项的绝对值至多为$\frac{2(1 + \pi)}{q^2}$，且$\sum \frac{1}{q^2} < \infty$。由魏尔斯特拉斯判别法，级数一致收敛，所以$f$连续；又因为每一块在$0$处为零，所以$f(0) = 0$。

一致收敛使系数可以逐项求得：$\hat f(j) = \sum_q \frac{1}{q^2} \hat B_q(j)$，其中$B_q = B_{m_q, n_q}$。由事实2，$B_q$的频率位于$n_q \le |j| \le 3 n_q$。这些频带互不相交，因为$3 n_q < n_{q+1}$意味着$3 < 2^{3q^2 + 3q + 1}$，而这对$q \ge 1$成立。所以每个$\hat f(j)$最多有一个块有贡献，且$S_N f = \sum_q \frac{1}{q^2} S_N B_q$是只有有限个非零项的和。

固定$q$，取$N = m_q = 2 n_q$。对$p < q$，$B_p$的频带在$3 n_p < n_q \le N$处结束，所以$S_N B_p = B_p$，它在$0$处为零。对$p > q$，$B_p$的频带从$n_p > 3 n_q > N$开始，所以$S_N B_p = 0$。只剩$p = q$，由事实3
$$ S_{m_q} f(0) = \frac{1}{q^2} \sum_{k=1}^{n_q} \frac1k \ge \frac{\log (n_q + 1)}{q^2} \ge \frac{q^3 \log 2}{q^2} = q \log 2 . $$
:::

@fig:fejr-divergence显示了$f$在$0$处的部分和。在$N = n_q$和$N = 3 n_q$之间，块$q$把它们从$0$升到峰值$\frac{1}{q^2} \sum_{k \le n_q} \frac1k$再降回去。峰值增长很慢；第四个峰值需要$N = 2^{65}$。但由费耶尔定理，$\sigma_N f(0) \to 0$。

::: figure fig:fejr-divergence {fig=n8-fejr-divergence width=0.95}
(a) 费耶尔函数的部分和$S_N f(0)$随$\log_2 N$的变化，其中$N$最大到$2^{66}$。每个块都在$[q^3, q^3 + \log_2 3]$上形成一个尖峰。(b) 峰值$S_{m_q} f(0)$随$q = 1, \dots, 8$的变化：当$q \le 4$时，它们依次为$1.5$、$1.53$、$2.14$和$2.81$；图中还画出了下界$q \log 2$。
:::

## 部分和作为算子

在$L^1(\mathbb{T})$上，和在$C(\mathbb{T})$上一样，$S_N$的范数为$L_N$：由托内利定理$\lVert D_N * f \rVert_1 \le L_N \lVert f \rVert_1$，且当$M \to \infty$时$S_N F_M = \sigma_M D_N \to D_N$一致收敛，其中$\lVert F_M \rVert_1 = 1$。因为$L_N \to \infty$，巴拿赫-斯坦豪斯定理（@thm:omap-banach-steinhaus）给出一个$f \in L^1(\mathbb{T})$，其部分和在$L^1$中不收敛。在$L^2$中它们总是收敛：$S_N f$是$f$在$e^{in\theta}$张成的空间上的正交投影，$|n| \le N$，且该系是完备的（@thm:hilb-trig-complete）。对$1 < p < \infty$，它们在$L^p$中也收敛；这是M. Riesz定理的推论，该定理在第六章给出。

## 几乎处处

::: remark rem:fejr-kolmogorov (科尔莫戈罗夫的例子（陈述）)
存在$f \in L^1(\mathbb{T})$，其傅里叶级数几乎处处发散。安德雷·科尔莫戈罗夫在1923年还是学生时发现了它[@kolmogorov1923]，1926年改进为处处发散的例子。Katznelson的书给出了证明[@katznelson2004，第II章]。
:::

::: remark rem:fejr-carleson (卡勒松定理（陈述）)
若$f \in L^2(\mathbb{T})$，则$S_N f \to f$几乎处处成立。这是卢辛提出的问题，伦纳特·卡勒松于1966年解决[@carleson1966]。特别地，每个连续函数的傅里叶级数几乎处处收敛。
:::

::: check chk:fejr-divergence
1. 将$B_{3,1}$和$B_{4,2}$写成余弦和的形式，并计算$S_3 B_{3,1}(0)$和$S_4 B_{4,2}(0)$。
2. 为什么在@thm:fejr-divergent的证明中，各块的频带必须互不相交？
3. 科尔莫戈罗夫函数可积。为什么卡勒松定理不适用于它？
:::
