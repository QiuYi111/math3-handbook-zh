---
title: 本章小结
---

- $n$个元素的随机排列的循环数是独立示性变量之和，其中$\mathbb{P}(I_k = 1) = 1/k$（@prop:lind-cycles）。不同分布的独立项之和，是三角阵列的各行（@def:lind-array）。
- 林德伯格的$L_n(\varepsilon) = \sum_k \mathbb{E}[X_{n,k}^2 \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\}]$是方差中超过$\varepsilon$的部分（@def:lind-lindeberg）。李雅普诺夫条件蕴含林德伯格条件，林德伯格条件又蕴含费勒条件$\max_k \sigma_{n,k}^2 \to 0$（@prop:lind-lyapunov-implies）。@alg:lind-lindeberg对离散分布精确计算$L_n(\varepsilon)$。
- 林德伯格-费勒定理（@thm:lind-lindeberg-feller）：林德伯格条件给出$S_n \Rightarrow Z$，在费勒条件下它也是必要条件。证明通过比较单位圆盘内的乘积（@lem:chf-power-gap）进行。
- 兰兰的替换（@thm:lind-replacement）逐项将各项变为正态项，并对具有三个有界导数的$f$给出$\lvert \mathbb{E} f(S) - \mathbb{E} f(Z) \rvert$的界。它给出了第二种证明（@cor:lind-replacement-clt）。
- 循环满足林德伯格条件，所以 $(K_n - \log n)/\sqrt{\log n} \Rightarrow Z$，但误差仅按 $1/\sqrt{\log n}$ 的速度下降（@ex:lind-cycles-clt）。一个重项给出混合极限，而罕见的大值给出极限 $0$。
- 高斯向量$N(\mu, \Sigma)$的特征函数为$e^{i \langle t, \mu \rangle - \langle t, \Sigma t \rangle / 2}$，其中$\Sigma$是半正定矩阵（@def:lind-gaussian-vector）。线性映射保持高斯性；当一个向量的所有投影都是正态分布时（@prop:lind-gaussian-linear），它就是高斯向量；不相关的高斯坐标相互独立（@prop:lind-uncorrelated-independent）。
- $\mathbb{R}^d$中的中心极限定理（@thm:lind-multivariate）由克拉默-沃尔德方法得出。它通过投影$I - q q^{\mathsf T}$，给出皮尔逊统计量的极限$\chi^2(k - 1)$（@prop:lind-pearson）。
- 平滑不等式（@prop:lind-smoothing）用$[-T, T]$上的$\lvert \varphi - \gamma \rvert / \lvert t \rvert$的积分加上$24m/(\pi T)$来界定$\sup \lvert F - G \rvert$。取$T = 4\sqrt{n}/(3\rho)$时，它给出常数为$3$的贝里-埃森定理（@thm:lind-berry-esseen）。@alg:lind-berry-esseen计算了二项分布时的精确误差。
- 指数$\alpha < 2$的对称帕累托和需要尺度$n^{1/\alpha}$，它们趋于特征函数为$e^{-c_\alpha \lvert t \rvert^\alpha}$的分布（@thm:lind-stable）。这类稳定分布（@def:lind-stable）没有方差（@prop:lind-stable-moments）。无穷可分分布是小独立项之和的极限，莱维-辛钦公式@eq:lind-levy-khinchin描述了它们。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $X_{n,k}$ | 三角形阵列第$n$行的第$k$项 | @sec:lind-arrays |
| $\sigma_{n,k}^2$ | $X_{n,k}$的方差 | @sec:lind-arrays |
| $s_n$ | 标准化前和的离散程度 $\sqrt{\operatorname{Var} S_n}$ | @sec:lind-arrays |
| $L_n(\varepsilon)$ | 林德伯格和 | @sec:lind-condition |
| $K_n$ | $n$的随机排列的循环数 | @sec:lind-arrays |
| $H_n$ | 调和数 $\sum_{k \le n} 1/k$ | @sec:lind-arrays |
| $\rho_n$ | 标准化阵列的李雅普诺夫比 $\sum_k \mathbb{E} \lvert X_{n,k} \rvert^3$ | @sec:lind-berry-esseen |
| $N(\mu, \Sigma)$ | 均值为$\mu$、协方差为$\Sigma$的高斯向量 | @sec:lind-multivariate |
| $d_n$ | 距离$\sup_x \lvert F_n(x) - \Phi(x) \rvert$ | @sec:lind-examples |
| $h_T$, $\omega_T$ | 平滑密度及其特征函数 | @sec:lind-berry-esseen |
| $c_\alpha$ | 常数 $\alpha \int_0^\infty (1 - \cos u) u^{-\alpha - 1} \, du$ | @sec:lind-stable |
