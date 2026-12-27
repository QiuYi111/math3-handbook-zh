---
title: 本章小结
---

- 对于实$n \times m$矩阵$A$以及$Q \geq 1$，存在整数向量$q \neq 0$和$p$，满足$|q|_\infty \leq Q$和$|Aq - p|_\infty < Q^{-m/n}$（@thm:dgeo-dirichlet）。
- 若$1, \alpha_1, \dots, \alpha_n$是实数域的一组基，则形式$q \cdot \alpha - p$的指数$n$不能改进（@thm:dgeo-perron）。同一公分母的指数$\frac1n$也不能改进（@cor:dgeo-bad-transpose）。
- 相继最小值之积与体的体积之积等于余体积，至多相差一个只依赖于$n$的常数（@thm:dgeo-second-theorem，@cor:dgeo-second-general）。
- 取得最小值的向量不必构成一组基（@ex:dgeo-not-a-basis）。
- 极体在对偶格上的各极小值，按反序取倒数，至多相差一个常数（@thm:dgeo-dual-minima）。
- 指数$\omega$和$\lambda$相互给出界（@thm:dgeo-khinchin-transference）。
- 若$1, \alpha_1, \dots, \alpha_n$在$\mathbb{Q}$上线性无关，则$\alpha$的倍数会接近模$1$（@thm:dgeo-kronecker）下的每一个点。一般而言，$\alpha$的整数关系决定了哪些点会被逼近（@cor:dgeo-kronecker-relations）。
- LLL 算法在很少几步内找到一个长度至多为$2^{(n-1)/2}\lambda_1$的向量（@thm:dgeo-lll）。它能给出公分母和整数关系。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert x \rVert$ | 实数 $x$ 到最近整数的距离 | @sec:dgeo-opening |
| $\lvert x \rvert_\infty$ | 向量$x$各坐标绝对值的最大值 | @sec:dgeo-opening |
| $\omega(\alpha)$ | 系数为$\alpha$的线性形式的指数 | @sec:dgeo-systems |
| $\lambda(\alpha)$ | 数$\alpha$的公共分母的指数 | @sec:dgeo-systems |
| $\lvert x \rvert_K$ | 单位球为$K$的范数 | @sec:dgeo-minima |
| $\lambda_i(K, \Lambda)$ | 第$i$个相继最小值 | @sec:dgeo-minima |
| $K^*$ | 凸体$K$的极体 | @sec:dgeo-transference |
| $\Lambda^*$ | $\Lambda$的对偶格 | @sec:dgeo-transference |
