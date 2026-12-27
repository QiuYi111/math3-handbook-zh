---
title: 链接：光滑定向与德拉姆
---

G4 通过坐标图来定向光滑流形，并对微分形式进行积分。本节将这一理论与本章中的同调理论相比较。后续章节并不依赖于此部分内容。

## 两种定向 {#sec:pdual-link-orientation link=G4}

设$M$是光滑$n$维流形，带有@def:stk-orientation意义下的定向。固定由标准单形给出的$H_n(\mathbb{R}^n \mid 0)$的生成元$g$。对于正坐标图$(U, x)$和$p \in U$，切除与平移$x(p)$把$g$送到$H_n(M \mid p)$的生成元$\mu_p$。线性映射$A$在$H_n(\mathbb{R}^n \mid 0)$上的作用为$\det A$的符号，因为$GL_n(\mathbb{R})$有两个道路分支，而反射的次数为$-1$。固定$0$的微分同胚的作用等于它在$0$处的导数。两个正坐标图相差一个雅可比行列式为正的映射，所以它们给出相同的$\mu_p$。类$\mu_p$是局部相容的，因为一个坐标图就能覆盖整个球。所以光滑定向给出同调定向。

反之，同调定向可使定义域连通的坐标图成为正的或负的，因为它把每个$\mu_p$映射到$g$或$- g$。所以在光滑流形上，两种可定向性的概念一致。@def:stk-orientation-cover的定向二重覆盖是$\hat{M}$，它覆盖@prop:pdual-orientation-cover，在每一点$p$上方有相同的两点。@prop:stk-double-cover说明它定向了。

## 积分与基本类 {#sec:pdual-link-integration link=G4}

设$M$是无边界的紧致连通定向光滑$n$维流形。由@thm:drc-de-rham，$M$的德拉姆上同调同构于$H^\bullet(M; \mathbb{R})$，并且楔积变为上积。在此同构下
$$ \int_M \omega = \langle [\omega], [M] \rangle , $$ {#eq:pdual-integral}
其中$[M] \in H_n(M; \mathbb{R})$是定向的基本类。由@thm:drc-top-cohomology和@thm:pdual-top-homology，两边都是$1$维空间上的线性映射。一个支撑在正坐标图内小球中、积分为$1$的微分形式，在两边都给出$1$。

然后 @eq:drc-poincare-pairing 变为
$$ \int_M \omega \wedge \eta = \langle [\omega] \smile [\eta], [M] \rangle . $$
所以@prop:drc-poincare-duality，G4未加证明地指出，是@thm:pdual-pairing的第一部分，包含$R = \mathbb{R}$。G4引用的证明使用了具有紧支集的形式以及在良好覆盖上的Mayer-Vietoris，与@lem:pdual-mv中的归纳法相同。@thm:drc-top-cohomology的第二部分，即对非定向的$M$有$H^n = 0$，可由@thm:pdual-top-homology的第二部分推出。确实，@thm:coh-uct在$\mathbb{R}$上给出$H^n(M; \mathbb{R}) \cong \operatorname{Hom}(H_n(M), \mathbb{R}) \oplus \operatorname{Ext}(H_{n-1}(M), \mathbb{R})$。第一项是$0$，第二项是$0$，因为$H_{n-1}(M)$是有限生成的，而$\mathbb{R}$是可除的。

## 模 2 的次数 {#sec:pdual-link-degree 链=G4}

设$F \colon M \to N$是闭$n$-流形间的光滑映射，且$N$连通。则$F_* [M] = d \, [N]$在$H_n(N; \mathbb{Z}/2) \cong \mathbb{Z}/2$中，以@thm:pdual-fundamental-class的基本类表示。这是@def:cell-degree在$\mathbb{Z}/2$代替$\mathbb{Z}$时的度数。我们断言$d$是@def:pou-mod2-degree的模2度数。

取一个正则值$y$，其原像为$x_1, \ldots, x_r$。对每个$x_i$，选取互不相交的球$B_i$，使$F$将每个球微分同胚地映射到$y$附近的一个球上。由@thm:pdual-top-homology，$[N]$映射到$H_n(N \mid y; \mathbb{Z}/2)$的生成元。由割补定理，$[M]$在$H_n(M \mid \{ x_1, \ldots, x_r \}; \mathbb{Z}/2)$中的像是各局部生成元之和，每个$B_i$对应一个。每个都映到$y$处的生成元。所以$d \equiv r$模$2$。由于$F_*$只依赖于$F$的同伦类，当$N$为闭流形时，这再次证明了@thm:pou-mod2-degree。若考虑定向与$\mathbb{Z}$，同样的论证按雅可比行列式的符号来计数$x_i$。
