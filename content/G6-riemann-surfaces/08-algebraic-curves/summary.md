---
title: 本章小结
---

- 紧黎曼面$X$上的亚纯函数构成域$\mathcal{M}(X)$。若$f$的次数为$n \geq 1$，则$\mathcal{M}(X)$是$\mathbb{C}(f)$的次数为$n$的扩张，且它是$\mathbb{C}(x)[y]/(P)$对不可约多项式$P$的商环（@def:acrv-function-field，@lem:acrv-symmetric，@lem:acrv-values，@thm:acrv-finite-extension，@thm:acrv-primitive）。对于两个有一个公共极点的函数，线性代数可求出方程（@alg:acrv-relation）。
- 除子$D$是非常丰富的，当且仅当对所有$p, q$有$l(D - p - q) = l(D) - 2$。若$\deg D \geq 2g + 1$成立，则$X$可嵌入$\mathbb{P}^{g + 1}$（@def:acrv-very-ample，@prop:acrv-separate，@thm:acrv-very-ample）。
- 一个嵌入在$\mathbb{P}^n$中的像是一条光滑射影代数曲线。因此，每个紧黎曼面都是代数曲线，其亚纯函数是坐标的有理函数（@def:acrv-projective-curve，@lem:acrv-projection，@thm:acrv-algebraic，@cor:acrv-rational-functions）。
- 非常数全纯映射$X \to Y$对应于$\mathbb{C}$上的同态$\mathcal{M}(Y) \to \mathcal{M}(X)$。两个曲面双全纯，当且仅当它们的函数域在$\mathbb{C}$上同构（@prop:acrv-field-maps，@thm:acrv-equivalence）。具有次数为$2$的函数的曲面有方程$y^2 = h(x)$，其中$h$有互异根（@prop:acrv-hyperelliptic-equation）。
- 当$g \geq 2$时，典范映射是嵌入当且仅当$X$不是超椭圆的。在超椭圆情形，它是次数为$2$的函数与一条有理正规曲线的复合。亏格为$3$的非超椭圆曲面就是光滑平面四次曲线（@def:acrv-canonical-map，@thm:acrv-canonical，@prop:acrv-hyperelliptic-canonical，@prop:acrv-genus-three）。
- 在次数为$d$的光滑平面曲线上，除子$(d - 3) H$是典范除子，亏格为$(d - 1)(d - 2)/2$。它绝不等于$2$（@prop:acrv-plane-genus，@prop:acrv-not-plane）。一个节点使亏格下降$1$。$y^2 = x^5 - 1$的闭包有一个奇点，其$\delta = 4$为@def:acrv-delta（@prop:acrv-nodes，@prop:acrv-hyperelliptic-closure，@alg:acrv-genus）。
- 亏格为$1$的曲面是光滑平面三次曲线。若原点是一个拐点，则三个点之和为$0$，当且仅当它们是某条直线与三次曲线的三个交点（@prop:acrv-cubic，@prop:acrv-group-law）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{M}(X)$ | $X$上亚纯函数的域 | @sec:acrv-function-field |
| $\varphi_D$ | 由$L(D)$的基给出的到射影空间的映射 | @sec:acrv-embedding |
| $F^*$ | 函数域的同态 $h \mapsto h \circ F$ | @sec:acrv-equivalence |
| $\varphi_K$ | 典范映射，由$\Omega(X)$的一组基给出 | @sec:acrv-canonical |
| $\delta_q$ | 衡量平面曲线在$q$处奇异程度的数 | @sec:acrv-canonical |
