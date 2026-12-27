---
title: 本章小结
---

- 三角剖分曲面的对偶胞构成第二个胞腔结构，其链复形就是第一个复形的余链复形，只是维数反了过来。在$\mathbb{Z}$上，这需要三角形一致定向（@def:pdual-dual-cells，@prop:pdual-dual-surface，@eq:pdual-dual-matrices，@alg:pdual-dual-complex）。
- 局部定向是$H_n(M \mid x) \cong \mathbb{Z}$的一个生成元，而定向是这些生成元的一致选择。局部定向构成一个两叶覆叠$\hat{M}$，并且连通流形$M$可定向当且仅当$\hat{M}$不连通。每个流形都有唯一的$\mathbb{Z}/2$-定向（@def:pdual-local-orientation，@def:pdual-orientation，@def:pdual-r-orientation，@prop:pdual-orientation-cover，@prop:pdual-z2-orientable）。
- 一个闭连通$n$维流形，若可定向，则$H_n(M) \cong \mathbb{Z}$；否则$H_n(M) = 0$；而对$k > n$，$H_k(M) = 0$。定向给出基本类$[M]$，它在每一点限制为局部定向（@lem:pdual-compact，@thm:pdual-top-homology，@def:pdual-fundamental-class，@thm:pdual-fundamental-class，@alg:pdual-orient）。
- 帽积$\varphi \frown \sigma = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \sigma \vert [v_p, \ldots, v_n]$满足莱布尼茨法则，具有自然性，并给出$\langle b, a \frown x \rangle = \langle a \smile b, x \rangle$（@def:pdual-cap，@eq:pdual-cap-boundary，@prop:pdual-cap-cup）。
- 紧支撑上同调是$H^k(M \mid K)$关于紧集$K$的直接极限。对于一个$R$-定向的$n$维流形，$D_M \colon H^k_c(M; R) \to H_{n-k}(M; R)$是双射。证明通过Mayer-Vietoris序列和直接极限，从凸集推广到所有流形（@def:pdual-direct-limit，@def:pdual-compact-supports，@def:pdual-duality-map，@lem:pdual-mv，@thm:pdual-duality）。
- 对于一个闭的$R$-定向流形，$a \mapsto a \frown [M]$是同构$H^k(M; R) \to H_{n-k}(M; R)$，且在$\mathbb{Z}/2$条件下，这对每一个闭流形（@thm:pdual-closed）都成立。
- 杯积配对在域上是非退化的，在$\mathbb{Z}$上模挠部分是幺模的。所以$b_k = b_{n-k}$，$H_k$与$H_{n-k-1}$的挠部分相同，奇维闭流形满足$\chi = 0$（@thm:pdual-pairing，@cor:pdual-betti-symmetry，@prop:pdual-odd-euler）。
- 闭定向$2m$维流形的交积是单模的，对偶偶数$m$时是对称的，对奇数$m$时是交错的。对偶给出$\mathbb{C}P^n$环与$\mathbb{R}P^n$环在$\mathbb{Z}/2$上的关系，并表明$S^2 \vee S^4$没有闭流形的同伦类型（@def:pdual-intersection-form，@alg:pdual-pairing，@prop:pdual-cpn，@prop:pdual-wedge）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[M]$ | 闭定向流形的基本类 $M$ | @sec:pdual-fundamental-class |
| $\varphi \frown \sigma$, $a \frown x$ | 上链与链的帽积，或上同调类与同调类的帽积 | @sec:pdual-cap |
| $\varinjlim$ | 一个有向系统中阿贝尔群的直接极限 | @sec:pdual-duality |
| $H^k_c(M; R)$ | 流形$M$的紧支撑上同调$H^k_c(M; R)$ | @sec:pdual-duality |
| $D_M$ | 从$H^k_c(M; R)$到$H_{n-k}(M; R)$的庞加莱对偶映射，属于定向流形$M$ | @sec:pdual-duality |
| $Q_M$ | 闭的定向偶数维流形的交积形式 $M$ | @sec:pdual-consequences |
