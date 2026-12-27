---
title: 本章小结
---

- 德拉姆群$H^k(M)$是闭$k$-形式构成的空间模去恰当形式（@def:drc-de-rham-group）。$H^0(M)$是局部常值函数构成的空间（@prop:drc-h0），而$H^1(S^1) \cong \mathbb{R}$经由$\int_{S^1}$（@prop:drc-circle）。光滑映射给出反向的线性映射$F^*$（@def:drc-induced-map）。
- 同伦算子$K$在$M \times \mathbb{R}$上对$\omega$给出关系$d K\omega + K d\omega = i_1^*\omega - i_0^*\omega$（@lem:drc-homotopy-formula）。所以同伦的映射在上同调上诱导相同的映射（@thm:drc-homotopy-invariance），而星形开集的上同调群同一个点的一样（@thm:drc-poincare-lemma）。
- 开覆盖$M = U \cup V$给出长的正合梅耶-维托里斯序列（@thm:drc-mayer-vietoris），其中连接映射由@eq:drc-connecting给出。
- 当$k = 0, n$时$H^k(S^n)$是$\mathbb{R}$，否则为$0$（@thm:drc-spheres）。环面的贝蒂数是$1, 2, 1$，其中$H^1(T^2)$由周期给出（@prop:drc-torus）。贝蒂数定义欧拉示性数（@def:drc-betti-number）。
- $\mathbb{R}P^n$具有来自$S^n$的不变类：当$n$为偶数时，群同一个点的一样；当$n$为奇数时，在次数$n$上多出一个$\mathbb{R}$（@prop:drc-projective）。在紧致连通流形上，若$M$定向，则$H^n(M) \cong \mathbb{R}$由积分给出；若不可定向，则$H^n(M) = 0$（@thm:drc-top-cohomology）。
- 同维数的紧致连通定向流形的映射，其度是一个整数，即一个正则值的原像的带符号计数（@def:drc-degree，@prop:drc-degree-count）。$S^n$的对径映射的度为$(-1)^{n+1}$（@prop:drc-antipodal），所以偶维球面上没有无零点的向量场（@prop:drc-hairy-ball）。每个正次数的复多项式都有一个根（@prop:drc-fundamental-algebra）。
- 德·拉姆定理：在链上积分是$H^k(M)$到实奇异同调的对偶上的同构（@thm:drc-de-rham）。在紧致定向流形上，庞加莱对偶给出$b_k = b_{n-k}$（@prop:drc-poincare-duality）。
- 德·拉姆上同调的欧拉示性数等于G3中的计数$V - E + F$（@prop:drc-euler）。由@thm:drc-top-cohomology第1部分中的单射性（我们未加证明地陈述了它），曲率形式$K \, dA$的上同调类为生成元的$2\pi\chi$倍。曲面的高斯映射的度为$\frac{1}{2}\chi$（@eq:drc-gauss-map-degree）。
- 用计算机可由三角剖分的边界矩阵的秩得到贝蒂数（@alg:drc-betti），由牛顿法和雅可比矩阵的符号得到度（@alg:drc-degree）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H^k(M)$ | 兰兰的第$k$个德拉姆上同调群为流形$M$ | @sec:drc-definition |
| $[\omega]$ | 微分形式的上同调类 $\omega$ | @sec:drc-definition |
| $F^*$ | 由光滑映射诱导的上同调映射 $F$ | @sec:drc-definition |
| $\delta$ | 连接映射的莫耶-维托里斯序列 | @sec:drc-mayer-vietoris |
| $b_k(M)$ | 第$k$个 betti 数，$\dim H^k(M)$ | @sec:drc-spheres-tori |
| $\chi(M)$ | 欧拉示性数 $\sum_k (-1)^k b_k(M)$ | @sec:drc-spheres-tori |
| $\deg(F)$ | 光滑映射的度数（适用于紧致定向流形） | @sec:drc-degree |
