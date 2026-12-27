---
title: 本章小结
---

- 对于独立同分布的随机变量，其均值为$\mu$，方差为$\sigma^2 \in (0, \infty)$，标准化和$Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$的均值为0，方差为1（@def:standardized-sum）。
- 中心极限定理：$Z_n$依分布收敛于标准正态变量，因此对每个$x$，关于$x$一致地有$\mathbb{P}(Z_n \le x) \to \Phi(x)$（@thm:clt）。单个项的分布只有$\mu$和$\sigma$起作用。
- 依分布收敛只要求在$F$连续的点处有$F_n(x) \to F(x)$。极限连续时收敛是一致的（@prop:clt-polya），并且当$a_n \to a > 0$和$b_n \to b$时，仿射变换$a_n Z_n + b_n$保持这一性质（@prop:clt-affine）。
- 德莫弗-拉普拉斯定理：对于二项分布，$\mathbb{P}(S_n = k) \approx \frac{1}{\sqrt{npq}} \varphi(x_k)$在$|x_k| \le A$上均匀成立。证明基于斯特林公式，且展开式的线性项相互抵消（@thm:de-moivre-laplace）。高尔顿板展示了这一现象（@alg:galton-board）。
- 如果$M_{Z_n}(t) \to M_Z(t)$在 0 附近成立，那么$Z_n \xrightarrow{d} Z$（@thm:mgf-continuity）。结合$M_Y(s) = 1 + \frac{s^2}{2} + o(s^2)$和$(1 + \frac{c_n}{n})^n \to e^c$，这就证明了具有矩生成函数的分布的定理（@thm:clt-mgf，@lem:clt-exp-limit）。一般的证明使用特征函数。
- 林德伯格条件把定理推广到分布各不相同的独立项之和：只要没有哪一项的方差占方差的很大一部分。方差无穷时（如柯西分布），定理不成立。
- 实际应用：对取整数值的变量，近似$\mathbb{P}(a \le S \le b)$时最好作连续性校正，在$a - \frac12$和$b + \frac12$处取值（@prop:normal-approximation-binomial）。区间$\overline{X}_n \pm 1.96 \frac{s_n}{\sqrt n}$是渐近水平为$0.95$的置信区间（@def:confidence-interval）。
- Berry-Esseen 界：$\sup_x |\mathbb{P}(Z_n \le x) - \Phi(x)| \le \frac{0.4748 \rho}{\sigma^3\sqrt n}$，其中$\rho = \mathbb{E}|X_1 - \mu|^3$（@prop:berry-esseen）。速率$\frac{1}{\sqrt n}$对格点分布是最优的。偏态分布需要很大的$n$，尤其保证尾部近似时。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $Z_n$ | 第一$n$个变量的标准化和$\frac{S_n - n\mu}{\sigma\sqrt n}$ | @sec:clt-statement |
