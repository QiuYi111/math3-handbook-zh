---
title: 本章小结
---

- 附上一个$n$-胞腔，就是沿边界球面的一个映射，把一个盘$D^n$粘到空间上。球可以由一个点加一个胞腔构成，也可以在每一维有两个胞腔（@lem:cw-attach，@lem:cw-recognize，@ex:cw-sphere-one-cell）。
- CW复形按骨架逐个构造，并取弱拓扑。每个胞腔都有一个特征映射和一个附着映射；子复形是若干胞腔的并集，且是闭集（@def:cw-complex，@def:cw-characteristic-map，@def:cw-subcomplex，@lem:cw-topology）。
- $\mathbb{R}P^n$在到$n$为止的每一维各有一个胞腔，$\mathbb{C}P^n$在到$2n$为止的每个偶数维各有一个胞腔。维数为$2n - 1$的透镜空间在到$2n - 1$为止的每一维各有一个胞腔。取并集得到$S^\infty$、$\mathbb{R}P^\infty$和$\mathbb{C}P^\infty$（@prop:cw-projective，@prop:cw-lens）。
- CW复形的紧子集只与有限多个胞腔相交；有限CW复形紧致且豪斯多夫（@thm:cw-compact-finite，@prop:cw-finite-hausdorff）。
- CW对具有同伦扩张性质。因此，把可缩子复形缩成一点是同伦等价，并且$S^\infty$是可缩的（@thm:cw-hep，@prop:cw-quotient-contractible，@prop:cw-s-infinity）。
- 连通CW复形的基本群只依赖于它的$2$-骨架。最大树之外的每条边对应一个生成元，每个$2$-胞腔对应一个关系。连通图同伦等价于若干圆周的并（@thm:cw-two-skeleton，@prop:cw-presentation，@prop:cw-graph-bouquet）。
- 闭曲面是紧致连通的$2$维流形。多边形的一个词给出一个闭曲面$X_w$，其欧拉示性数为$\chi(w) = V - E + 1$（@def:cw-polygon-word，@prop:cw-word-surface）。
- 剪开再粘贴不改变曲面。扭动操作把$x A x B$变为$y y A B^{-1}$，连通和的词把两个词拼接起来（@lem:cw-cut-paste，@lem:cw-twisted，@prop:cw-sum-words）。
- 克莱因瓶是$\mathbb{R}P^2 \# \mathbb{R}P^2$，$T^2 \# \mathbb{R}P^2$是$\mathbb{R}P^2 \# \mathbb{R}P^2 \# \mathbb{R}P^2$（@prop:cw-klein-rp2，@prop:cw-three-crosscaps）。
- 由拉多定理，每个闭曲面都有三角剖分；粘贴后得到一个多边形（@thm:cw-rado，@lem:cw-one-polygon）。
- 约去、手柄操作、顶点操作和扭动操作把每个词化为$S^2$、$M_g$或$N_h$（@lem:cw-moves，@thm:cw-classification，@alg:cw-word，@alg:cw-normal-form）。
- $\pi_1$的阿贝尔化表明曲面的类型和$\chi$。因此，两个闭曲面同胚当且仅当它们的类型相同，欧拉示性数也相同（@prop:cw-surface-groups，@cor:cw-distinct-surfaces）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $X^n$ | CW复形$X$的$n$-骨架 | @sec:cw-complexes |
| $e_\alpha$ | 指标为$\alpha$的开胞腔 | @sec:cw-complexes |
| $\Phi_\alpha$ | 胞腔$e_\alpha$的特征映射 | @sec:cw-complexes |
| $\varphi_\alpha$ | 胞腔$e_\alpha$的附着映射 | @sec:cw-complexes |
| $\mathbb{C}P^n$ | $\mathbb{C}^{n+1}$中复直线构成的复射影空间 | @sec:cw-complexes |
| $S^\infty$ | 球面$S^n$的并集，配备弱拓扑 | @sec:cw-complexes |
| $\mathbb{R}P^\infty$ | 实射影空间$\mathbb{R}P^n$的并集，配备弱拓扑 | @sec:cw-complexes |
| $\mathbb{C}P^\infty$ | 复射影空间$\mathbb{C}P^n$的并集，配备弱拓扑 | @sec:cw-complexes |
| $X_w$ | 多边形的一个词$w$所对应的曲面 | @sec:cw-surfaces |
| $X_W$ | 一族词$W$所对应的曲面 | @sec:cw-surfaces |
| $\chi(w)$, $\chi(S)$ | 一个词和一个闭合曲面的欧拉示性数 | @sec:cw-surfaces |
| $S \# S'$ | 两个闭合曲面的连通和 | @sec:cw-surfaces |
