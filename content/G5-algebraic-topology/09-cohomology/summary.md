---
title: 本章小结
---

- 一个$n$-上链是同态$\varphi \colon C_n \to G$，其上边缘为$\delta \varphi = \varphi \circ \partial$。余循环不一定是上边缘，洞是其障碍（@eq:coh-annulus，@eq:coh-coboundary）。
- 张量积满足$\mathbb{Z}/n \otimes B \cong B / n B$，且是右正合的。系数同调是$C_\bullet \otimes G$的同调（@def:coh-tensor，@lem:coh-tensor-rules，@lem:coh-right-exact，@eq:coh-coefficients，@prop:coh-rp2）。
- 自由阿贝尔群的子群是自由的，因此每个阿贝尔群都有一个自由分解$0 \to F_1 \to F_0 \to A \to 0$（@def:coh-resolution，@prop:coh-subgroup-free）。
- $\operatorname{Ext}(A, G)$是$\operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G)$的余核，$\operatorname{Tor}(A, G)$是$F_1 \otimes G \to F_0 \otimes G$的核，与分解的选取无关。$\operatorname{Ext}(\mathbb{Z}/n, G) \cong G / n G$，且$\operatorname{Tor}(\mathbb{Z}/n, G)$是$G$的$n$-挠部分（@def:coh-ext，@def:coh-tor，@thm:coh-ext-well-defined，@prop:coh-ext-cyclic，@prop:coh-tor-cyclic）。
- 奇异上同调$H^n(X; G)$是$\operatorname{Hom}(C_\bullet(X), G)$的上同调，它满足同调公理的对偶。单纯上同调、细胞上同调和奇异上同调一致（@def:coh-cochain，@lem:coh-dual，@def:coh-cohomology，@thm:coh-cohomology-axioms，@prop:coh-cellular）。
- 万有系数定理：对于一个自由链复形$C$，$0 \to \operatorname{Ext}(H_{n-1}(C), G) \to H^n(C; G) \to \operatorname{Hom}(H_n(C), G) \to 0$是正合且自然的，并且它分裂，但不是自然分裂。当$G = \mathbb{Z}$时，自由部分停留在$n$次，而挠部分上移一次（@thm:coh-uct，@eq:coh-uct-space，@eq:coh-uct-z）。
- 在同调中，对应的项是$H_n(C) \otimes G$和$\operatorname{Tor}(H_{n-1}(C), G)$。自由复形之间在同调上是同构的链映射，其所有系数映射（@thm:coh-uct-homology，@cor:coh-quasi-iso，@alg:coh-coboundary，@alg:coh-uct）均为同构。
- 当偶数次$0 < k \le n$时，$H^k(\mathbb{R}P^n)$是$\mathbb{Z}/2$；克莱因瓶有$H^* = \mathbb{Z}, \mathbb{Z}, \mathbb{Z}/2$，而$L(m, r)$有$H^* = \mathbb{Z}, 0, \mathbb{Z}/m, \mathbb{Z}$。自由同调给出$H^n(X; G) \cong G^{b_n}$（@prop:coh-rpn，@eq:coh-klein-boundary，@eq:coh-lens，@prop:coh-free-case）。
- $H^1(X; G) \cong \operatorname{Hom}(\pi_1(X, x_0), G)$，并且对连通的CW复形，$[X, S^1] \cong H^1(X; \mathbb{Z})$由$[f] \mapsto f^* u$给出。圆周表示$H^1(\cdot; \mathbb{Z})$（@prop:coh-h1-hom，@thm:coh-circle-maps，第9.8节）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\delta$ | 上链的上边缘映射$\varphi \mapsto \varphi \circ \partial$，以及上同调长正合序列中的连接同态 | @sec:coh-examples |
| $A \otimes B$, $a \otimes b$ | 阿贝尔群的张量积及其元素 | @sec:coh-coefficients |
| $H_n(X; G)$ | 以$G$为系数的同调 | @sec:coh-coefficients |
| $\operatorname{Ext}(A, G)$ | $A$与$G$的Ext群 | @sec:coh-ext |
| $\operatorname{Tor}(A, G)$ | $A$与$G$的Tor群 | @sec:coh-ext |
| $Z^n(C)$, $B^n(C)$ | 上链复形的余循环与上边缘 | @sec:coh-cohomology |
| $C^n(X; G)$ | $X$的取值于$G$的奇异$n$-上链 | @sec:coh-cohomology |
| $H^n(X; G)$, $H^n(X, A; G)$ | 空间及其对的奇异上同调 | @sec:coh-cohomology |
| $f^\sharp$ | 由映射 $f$ 诱导的余链映射 $\varphi \mapsto \varphi \circ f_\sharp$ | @sec:coh-cohomology |
| $\operatorname{Hom}(A, G)$ | 从 $A$ 到 $G$ 的同态群 | @sec:coh-ext |
| $\operatorname{ev}$ | 赋值映射$H^n(C; G) \to \operatorname{Hom}(H_n(C), G)$，$\operatorname{ev}[\varphi]([z]) = \varphi(z)$ | @sec:coh-uct |
| $[X, S^1]$ | 从$X$到圆周的映射的同伦类群 | @sec:coh-circle-maps |
| $u$ | $H^1(S^1)$中给出每个圈度数的类 | @sec:coh-circle-maps |
| $\Theta$ | 同构 $[X, S^1] \to H^1(X; \mathbb{Z})$、$[f] \mapsto f^* u$ | @sec:coh-circle-maps |
