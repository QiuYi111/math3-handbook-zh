---
title: 本章小结
---

- 帕塞瓦尔恒等式 $\lVert f \rVert_2^2 = \sum_n |\hat f(n)|^2$ 将 $f$ 的能量分配到其谐波（@eq:ltwo-parseval）中。三角波及其斜率给出 $\zeta(2) = \frac{\pi^2}{6}$（@eq:ltwo-slope），而 $\theta^2$ 给出 $\zeta(4) = \frac{\pi^4}{90}$（@cor:ltwo-zeta-four）。
- $f \in L^2(\mathbb{T})$的费耶尔平均在$L^2$中收敛到$f$，因此无需石-韦尔斯特拉斯定理即可知三角系是完备的，并且$S_N f \to f$在$L^2$中成立（@thm:ltwo-parseval-fejer，@prop:ltwo-polarized）。
- 每个平方可和序列都恰好是某个$f \in L^2(\mathbb{T})$的系数序列，而且$f \mapsto \hat f$是到$\ell^2(\mathbb{Z})$上的酉映射（@thm:ltwo-riesz-fischer）。
- Sobolev 空间$H^s(\mathbb{T})$由权重$(1 + n^2)^s$（@def:ltwo-sobolev）定义。对于整数$s$，它包含$L^2$中具有$s$阶导数的函数（@prop:ltwo-sobolev-derivatives）；而对于$s > \frac12$，其中的函数具有绝对收敛的级数（@thm:ltwo-sobolev-embedding）。方波恰好属于$H^s$当且仅当$s < \frac12$，三角波则恰好属于$s < \frac32$。
- 阶为$\alpha > \frac12$的赫尔德函数的傅里叶级数绝对收敛（@thm:ltwo-bernstein）。由维纳引理，若$\sum |\hat f(n)| < \infty$且$f$无零点，则$1/f$也具有这一性质。
- 在圆上的复测度具有有界的傅里叶-斯蒂尔杰斯系数（@def:ltwo-fourier-stieltjes），这些系数决定了该测度（@prop:ltwo-measure-unique）。一个序列是正定的（@def:ltwo-positive-definite），当且仅当它是某个有限正测度的系数序列（@thm:ltwo-herglotz）。
- 伯努利多项式的傅里叶级数通过伯努利数给出所有值$\zeta(2k)$（@prop:ltwo-bernoulli），其中$\zeta(2) = 1.6449341$和$\zeta(4) = 1.0823232$（@alg:ltwo-zeta）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{T}_N$ | 次数不超过$N$的三角多项式 | @sec:ltwo-completeness |
| $\ell^p$ | 满足$\lvert c_n \rvert^p$之和有限的复双边序列；这里用于$p = 2$，记为$\ell^2(\mathbb{Z})$ | @sec:ltwo-riesz-fischer |
| $H^s(\mathbb{T})$ | 圆上的$s$阶索伯列夫空间 | @sec:ltwo-sobolev |
| $\lVert f \rVert_{H^s}$ | $H^s$的范数，即$(1 + n^2)^s \lvert \hat f(n) \rvert^2$之和的平方根 | @sec:ltwo-sobolev |
| $\hat\mu(n)$ | 测度$\mu$的$n$阶傅里叶-斯蒂尔杰斯系数 | @sec:ltwo-measures |
