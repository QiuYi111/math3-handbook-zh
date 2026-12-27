---
title: 本章小结
---

- 周期为$2\pi$的函数是圆$\mathbb{T}$上的函数，测度$d\theta / 2\pi$的总质量为$1$。平移在$L^p(\mathbb{T})$中是连续的，只要$1 \le p < \infty$（@lem:fser-translation）。
- 系数$\hat f(n) = \frac{1}{2\pi} \int f(\theta) e^{-i n \theta} \, d\theta$在$f \in L^1(\mathbb{T})$上定义，且满足$|\hat f(n)| \le \lVert f \rVert_1$（@def:fser-fourier-coefficient）。泊松核的系数为$r^{|n|}$（@prop:fser-poisson-coefficients）。由样本可知，系数是离散傅里叶变换（@alg:fser-coefficients）。
- 平移把$\hat f(n)$乘以$e^{-i n a}$，而用$e_k$调制则把它移到$\hat f(n - k)$（@prop:fser-symmetries）。
- 求导会把系数乘以$i n$（@prop:fser-derivative）。属于$C^k$类的函数满足$|n|^k \hat f(n) \to 0$（@prop:fser-decay）。跳跃导致$1/n$阶的衰减，拐角导致$1/n^2$阶的衰减（@ex:fser-jumps），有界变差$V$则给出$|\hat f(n)| \le V/(\pi |n|)$（@prop:fser-bounded-variation）。
- 根据黎曼-勒贝格引理，$\hat f(n) \to 0$对每一个$f \in L^1(\mathbb{T})$（@thm:fser-riemann-lebesgue）成立，但衰减速度可以慢到我们所希望的程度（@ex:fser-slow-decay）。
- 圆上的卷积满足$\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$和$\widehat{f * g}(n) = \hat f(n) \hat g(n)$；当$g$有界时，$f * g$是连续的（@thm:fser-convolution）。部分和是$S_N f = D_N * f$（@eq:fser-partial-sum-kernel）。
- $L^1(\mathbb{T})$中系数相同的两个函数几乎处处相等（@thm:fser-uniqueness）。若系数可求和，则$S_N f$一致收敛于$f$（@thm:fser-absolute-convergence）；并且当$f \in C^1(\mathbb{T})$且$f'$分段$C^1$时，误差至多为$2 \lVert f'' \rVert_1 / N$（@cor:fser-c2-convergence）。
- 三角波给出$\sum_{k \text{ odd}} 1/k^2 = \pi^2/8$和$\sum 1/n^2 = \pi^2/6$（@cor:fser-odd-squares），以及在$[0, 2\pi]$上成立的$\sum_{k \ge 1} \cos(k x)/k^2 = \pi^2/6 - \pi x/2 + x^2/4$（@prop:fser-cosine-series）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e_n$ | 圆上的波$e^{i n \theta}$，其中$n$为整数 | @sec:fser-examples |
| $\mathbb{T}$ | 圆$\mathbb{R}/2\pi\mathbb{Z}$，带有总质量为 1 的测度$d \theta/2 \pi$ | @sec:fser-circle |
| $\hat f(n)$ | $f$的第$n$个傅里叶系数，等于$\frac{1}{2\pi}$乘以$f(\theta) e^{-i n \theta}$在$[-\pi, \pi]$上的积分 | @sec:fser-coefficients |
| $S_N f$ | $f$的傅里叶级数的$N$阶部分和，即$\hat f(n) e_n$对$\lvert n \rvert \le N$中各项求和 | @sec:fser-coefficients |
| $P_r$ | 泊松核，其系数为$r^{\lvert n \rvert}$，其中$0 \le r < 1$ | @sec:fser-coefficients |
| $f * g$ | 圆上的卷积，等于$(1/2 \pi)$乘以$f(\theta - \varphi) g(\varphi) \, d\varphi$的积分 | @sec:fser-convolution |
