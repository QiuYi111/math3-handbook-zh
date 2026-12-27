---
title: 本章小结
---

- 不同不可约表示的矩阵元素是正交的，而$V$的矩阵元素的平方平均值为$\lVert v \rVert^2\lVert w \rVert^2/d_V$（@thm:pewe-orthogonality）。
- 特征标在相差同构的意义下决定表示（@cor:pewe-characters）。
- 算子$h \mapsto k * h$，其中$k$连续，是紧算子，并与平移$R_a$可交换（@lem:pewe-compact）。它对应于特征值$\ne 0$的特征子空间由矩阵系数张成。
- 矩阵系数张成$C(G)$和$L^2(G)$的稠密子空间（@thm:pewe-peter-weyl）。
- 紧李群是由酉矩阵组成的闭群（@cor:pewe-faithful）。没有小子群的紧群是李群（@cor:pewe-compact-lie）。
- $f = \sum_V d_V \, f * \chi_V$在$L^2(G)$中成立（@thm:pewe-plancherel），并且对李群上的光滑$f$一致成立（@prop:pewe-smooth-series）。特征标构成类函数（@cor:pewe-class-functions）的正交归一基。
- 紧群的酉表示是有限维不可约酉表示的正交直和（@thm:pewe-unitary）。
- $V$在$L^2(G/H)$中出现的次数等于$V^H$的维数（@thm:pewe-frobenius）。
- 经过$n$步共轭不变随机游走后，与哈尔测度的距离最多为$\frac12\big( \sum_{V \ne 1} d_V^2|r_V|^{2n} \big)^{1/2}$（@thm:pewe-random-walk）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $d_V$, $\chi_V$ | $V$的维度与特征 | @sec:pewe-orthogonality |
| $\varphi_{v,w}$ | 矩阵系数 $\langle v, gw \rangle$ | @sec:pewe-orthogonality |
| $\mathcal{M}(V)$ | $V$的矩阵系数所张成的空间 | @sec:pewe-orthogonality |
| $\mathcal{R}(G)$ | 代表函数的代数 | @sec:pewe-orthogonality |
| $\widehat{G}$ | $G$的不可约表示的等价类构成的集合 | @sec:pewe-orthogonality |
| $L_a$, $R_a$ | 平移$h(a^{-1}g)$和$h(ga)$ | @sec:pewe-convolution |
| $f * h$ | $G$上的卷积 | @sec:pewe-convolution |
| $T_k$ | 算子$h \mapsto k * h$ | @sec:pewe-convolution |
| $\hat f(V)$ | 兰兰的傅里叶系数，$f$的一个线性映射，$V$ | @sec:pewe-plancherel |
| $\operatorname{Hom}_G(V, H)$ | $G$-映射$V \to H$构成的空间 | @sec:pewe-unitary |
| $\operatorname{Ind}_H^G$ | 诱导表示，如$\operatorname{Ind}_H^G E$中那样 | @sec:pewe-frobenius |
| $\mu_n$ | 经过$n$步后随机游走的分布 | @sec:pewe-random-walk |
| $r_V$ | 随机游走在$V$上走一步的因子 | @sec:pewe-random-walk |
| $d_{TV}(\mu_n, \mu_G)$ | 全变差距离 | @sec:pewe-random-walk |
