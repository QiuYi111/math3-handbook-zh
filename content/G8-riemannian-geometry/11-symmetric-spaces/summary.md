---
title: 本章小结
---

- 一个对称空间在每一点处有$p$一个等距变换$s_p$，其导数为$-1$。它完备且齐次（@thm:rsym-homogeneous）。它的平移变换$s_{\gamma(t/2)}s_{\gamma(0)}$实现了沿$\gamma$的平行移动（@prop:rsym-transvection）。
- 该条件的局部形式是 $\nabla R = 0$（@thm:rsym-parallel-curvature）。如果 $M$是完备且单连通的，则局部形式已足够（@thm:rsym-global）。棱镜空间 $L(5, 1)$仅是局部对称的（@ex:rsym-lens）。
- 具有对合和紧子群的李群$K$构成一个对称空间$G/K$（@thm:rsym-pair），每一个对称空间都具有这种形式（@prop:rsym-converse）。
- $R(X, Y)Z = -[[X, Y], Z]$在$\mathfrak{p}$上，且从$o$出发的测地线是$\exp(tX)o$（@thm:rsym-curvature）。李三重系统是完全测地子流形的切空间（@prop:rsym-triple）。
- 紧致型具有曲率 $\ge 0$ 和有限的 $\pi_1$，非紧致型是哈达玛流形（@thm:rsym-types）。对偶性会改变曲率的符号（@prop:rsym-dual）。单连通对称空间是这三种类型的乘积（@prop:rsym-splitting）。
- 在$\mathcal{P}_n$中，距离是$|\log(A^{-1/2}BA^{-1/2})|$，测地线是$A^{1/2}(A^{-1/2}BA^{-1/2})^tA^{1/2}$（@thm:rsym-spd）。包含行列式$1$的部分是$\mathrm{SL}(n, \mathbb{R})/\mathrm{SO}(n)$（@prop:rsym-spd-one）。
- 经过$o$的平面是$\mathfrak{p}$的阿贝尔子空间（@lem:rsym-flats）。所有极大平面彼此相似，且每条测地线都位于一个（@thm:rsym-maximal-flats）中。对于$\mathcal{P}_n^1$，这即是谱定理。
- $\mathrm{SL}(n, \mathbb{R})$的每一个紧致子群都共轭于$\mathrm{SO}(n)$的一个子群（@cor:rsym-maximal-compact）。
- Hadamard流形上的点有一个质心$c$，且$d(x, c) \le |\operatorname{grad} f(x)|$（@prop:rsym-mean）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $s_p$ | 在$p$处的对称 | @sec:rsym-definition |
| $\tau_t$ | 沿测地线的$t$平移变换 | @sec:rsym-definition |
| $\mathfrak{k}$ | 对称对$(G, K)$的子群$K$的李代数 | @sec:rsym-pairs |
| $\mathfrak{p}$ | 对称对的对合在特征值$-1$下的特征子空间 | @sec:rsym-pairs |
| $X^*$ | $X \in \mathfrak{g}$的基灵场 | @sec:rsym-curvature |
| $\mathfrak{g}^*$ | 共轭对的李代数 $\mathfrak{k} \oplus i\mathfrak{p}$ | @sec:rsym-duality |
| $\mathcal{P}_n$, $\mathcal{P}_n^1$ | 正定矩阵，以及行列式为$1$的正定矩阵 | @sec:rsym-spd |
| $\mathfrak{a}$ | $\mathfrak{p}$的一个极大阿贝尔子空间 | @sec:rsym-rank |
