---
title: 本章小结
---

- 欧拉计数$V - E + F$对多面体是$2$，对环面是$0$。同调解释了这一差异：它数的是不成为边界的圈，而环面在$1$次有两个这样的圈（@sec:shom-examples）。
- 链复形是一列阿贝尔群，满足$\partial \partial = 0$。它的同调是圈模边界。链映射诱导同调上的映射，链同伦的映射诱导相同的映射（@def:shom-chain-complex，@prop:shom-chain-map-homology，@def:shom-chain-homotopy，@prop:shom-chain-homotopy）。
- 对于有限自由链复形，边界矩阵的史密斯标准形给出$H_n \cong \mathbb{Z}^{c_n - r_n - r_{n+1}}$，再加上大于$1$的不变因子对应的循环群（@thm:shom-snf-homology，@alg:shom-snf，@alg:shom-homology）。
- 一个δ复形按一定顺序把单纯形沿其面粘合起来。它的单纯同调来自按交错方式取边界的单纯形链（@def:shom-standard-simplex，@def:shom-simplicial-complex，@def:shom-delta-complex，@prop:shom-dd，@def:shom-simplicial-homology）。
- 两个三角形给出环面，$\mathbb{R}P^2$；克莱因瓶由$H_1 \cong \mathbb{Z}^2$、$\mathbb{Z}/2$和$\mathbb{Z} \oplus \mathbb{Z}/2$给出，以及$H_2 \cong \mathbb{Z}$、$0$和$0$。一个程序从有$7$个顶点的环面和有$6$个顶点的$\mathbb{R}P^2$（@prop:shom-torus，@prop:shom-rp2，@prop:shom-klein，@alg:shom-boundary）算出同样的群。
- 奇异同调使用所有映射$\Delta^n \to X$。它是一个函子，可以按路径分支分解，$H_0$是以这些路径分支为基的自由群，一个点的同调满足$H_0 \cong \mathbb{Z}$，其余阶的同调都为零（@def:shom-singular，@lem:shom-functor，@lem:shom-components，@thm:shom-h0，@thm:shom-point，@def:shom-reduced）。
- 棱柱算子是同伦映射$f$和$g$的链映射$f_\sharp$与$g_\sharp$之间的链同伦。因此同伦等价的空间具有同构的同调，可缩空间的同调与一个点相同（@prop:shom-prism，@thm:shom-homotopy-invariance，@cor:shom-contractible）。
- 回路是一个$1$-维循环。Hurewicz映射$\pi_1(X, x_0) \to H_1(X)$是满射，其核是交换子群，所以$H_1$是$\pi_1$的阿贝尔化。由此得到球面、图、曲面、射影空间和透镜空间的$H_1$（@lem:shom-paths，@def:shom-hurewicz，@thm:shom-hurewicz，@cor:shom-h1-examples）。
- 对δ复形，单纯同调和奇异同调一致。贝蒂数和挠系数是空间的不变量，贝蒂数的交错和是欧拉示性数（@lem:shom-comparison-chain-map，@thm:shom-simplicial-singular，@def:shom-betti，@prop:shom-euler）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\partial_n$ | 边界同态 $C_n \to C_{n-1}$ | @sec:shom-chain-complex |
| $Z_n(C)$, $B_n(C)$ | $n$度的循环与边界 | @sec:shom-chain-complex |
| $H_n(C)$ | 链复形的上同调 $Z_n(C) / B_n(C)$ | @sec:shom-chain-complex |
| $c_n$, $r_n$ | $C_n$的秩和$\partial_n$的秩 | @sec:shom-chain-complex |
| $\Delta^n$ | $\mathbb{R}^{n+1}$中的标准$n$-单纯形 | @sec:shom-simplicial |
| $\delta_i$ | 第$i$个面映射 $\Delta^{n-1} \to \Delta^n$ | @sec:shom-simplicial |
| $[v_0, \ldots, v_n]$ | 顶点为$v_0, \ldots, v_n$的仿射单纯形（按此顺序） | @sec:shom-simplicial |
| $d_i$ | Δ复形的第$i$个面映射；也是一整数矩阵的第$i$个不变因子 | @sec:shom-simplicial |
| $\mathcal{K}$ | 一个单纯复形 | @sec:shom-simplicial |
| $C^\Delta_n(X)$, $H^\Delta_n(X)$ | △复形的单纯链与单纯同调 | @sec:shom-simplicial |
| $C_n(X)$, $H_n(X)$ | 空间的一般链与奇异同调 | @sec:shom-singular |
| $f_\sharp$ | 由映射$f$诱导的奇异链上的链映射 | @sec:shom-singular |
| $\varepsilon$ | 增广 $C_0(X) \to \mathbb{Z}$ | @sec:shom-singular |
| $\tilde{H}_n(X)$ | 一个空间的简化同调 | @sec:shom-singular |
| $P$ | 同伦的棱锥算子 | @sec:shom-invariance |
| $h$ | 兰兰同态 $\pi_1(X, x_0) \to H_1(X)$ | @sec:shom-hurewicz |
| $b_n(X)$ | 一个空间的$n$-维贝蒂数 | @sec:shom-comparison |
| $\chi(X)$ | 有限Δ复形的欧拉示性数 | @sec:shom-comparison |
