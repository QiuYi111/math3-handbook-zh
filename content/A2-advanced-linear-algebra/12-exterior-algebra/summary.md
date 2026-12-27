---
title: 本章小结
---

- 多重线性映射在其他参数固定时，对每个参数都是线性的（@def:wedge-multilinear）。如果任意两个参数相等时映射为0，则称它是交错的（@def:wedge-alternating）。于是它在交换两个参数时变号，且在向量线性相关时为0（@prop:wedge-alternating-rules）。
- 外幂$\Lambda^k V$将每一个交错$k$-线性映射恰对应为一个线性映射（@def:wedge-exterior-power）。它是$V^{\otimes k}$（@prop:wedge-construction）的一个商空间。
- 若$e_1, \dots, e_n$是基，则由$S$为$k$元子集的所有$e_S$构成一组基，因此$\dim \Lambda^k V = \binom{n}{k}$，而$v_1 \wedge \dots \wedge v_k$的系数是$[v_1 \; \cdots \; v_k]$的$k \times k$阶子式（@thm:wedge-basis）。
- 线性映射 $T$ 给出 $\Lambda^k T$（@prop:wedge-induced）。在直线 $\Lambda^n V$ 上，$T$ 作用为 $\det T$（@thm:wedge-det-top），乘积法则随之成立（@cor:wedge-det-rules）。
- $\Lambda^k A$的矩阵是$k \times k$阶子式构成的复合矩阵$C_k(A)$（@prop:wedge-compound），由此得到柯西-比奈公式（@cor:wedge-cauchy-binet）。
- 楔积$\Lambda^k V \times \Lambda^l V \to \Lambda^{k+l} V$（@def:wedge-exterior-product）满足结合律和分次交换律，即$\beta \wedge \alpha = (-1)^{kl} \alpha \wedge \beta$（@prop:wedge-product-rules）。借助它，$\Lambda V$是一个维数为$2^n$的代数（@def:wedge-exterior-algebra）。
- 一组向量线性无关，当且仅当它们的楔积不为 0（@thm:wedge-independence）；这一性质也可用来检验向量是否落在某个张成空间中（@cor:wedge-span）。
- 每个$k$维子空间都对应一个楔积，它只在相差一个倍数的意义下唯一（@prop:wedge-subspace）；这个楔积的系数就是普鲁克坐标（@def:wedge-decomposable）。
- 一个2-向量可分解，当且仅当它的坐标满足普鲁克关系$p_{ab} p_{cd} - p_{ac} p_{bd} + p_{ad} p_{bc} = 0$；并且当$1 + 1 \ne 0$时，它还当且仅当满足$\omega \wedge \omega = 0$（@thm:wedge-decomposable）。
- 在$V$上的内积按$\det[\langle u_i, v_j \rangle]$（@prop:wedge-inner）给出$\Lambda^k V$上的内积，而$|v_1 \wedge \dots \wedge v_k|^2 = \det G = \sum_S \det(A_S)^2$恰是$v_i$所张成的平行体的体积的平方（@thm:wedge-gram-volume）。
- 霍奇星算子$\star : \Lambda^k V \to \Lambda^{n-k} V$由条件$\alpha \wedge \star \beta = \langle \alpha, \beta \rangle \mathrm{vol}$（@def:wedge-hodge-star）唯一确定，且满足$\star e_S = \varepsilon(S) e_{S'}$。在$\mathbb{R}^3$中，$\star (u \wedge v) = u \times v$（@ex:wedge-cross）。
- 对称幂$S^k V$将对对称$k$线性映射转化成线性映射（@def:wedge-symmetric-power）。它是次数为$k$的齐次多项式空间，维数为$\binom{n+k-1}{k}$（@thm:wedge-symmetric-basis）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $u \wedge v$ | 两个向量的楔积，或一个 $k$-向量与一个 $l$-向量的楔积 | @sec:wedge-powers |
| $\Lambda^{k} V$ | 向量空间或线性映射的$k$次外幂，如$\Lambda^k V$和$\Lambda^k T$ | @sec:wedge-powers |
| $C_{k}(A)$ | 矩阵的$k$阶复合矩阵，即由它的大小为$k$的子式组成的矩阵 | @sec:wedge-determinant |
| $\mathbb{P}(W)$ | 向量空间$W$的射影空间，即经过原点$W$的所有直线的集合 | @sec:wedge-plucker |
| $\mathrm{Gr}(k, V)$ | 格拉斯曼流形，向量空间的$k$维子空间的集合 | @sec:wedge-plucker |
| $\mathrm{vol}$ | 有向内积空间的体积元，正交归一基的楔积 | @sec:wedge-volume |
| $\star \alpha$ | $k$-向量的霍奇星 | @sec:wedge-volume |
| $S^{k} V$ | 一个向量空间的$k$次对称幂 | @sec:wedge-symmetric |
