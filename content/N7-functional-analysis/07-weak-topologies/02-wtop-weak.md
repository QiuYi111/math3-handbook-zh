---
title: 弱拓扑
---

赋范空间$X$的范数拓扑使每个$f \in X^*$都连续。许多更小的拓扑也有同样的性质，其中最小的就是弱拓扑。在弱拓扑下，序列在每个泛函都沿它也收敛时收敛。

::: definition def:wtop-weak (弱拓扑)
设$X$为赋范空间。$X$的**弱拓扑**是所有$f \in X^*$构成的族的初始拓扑（@def:tmap-initial）。它是使每个$f \in X^*$都连续的$X$上最小的拓扑。若一个集合在弱拓扑下是开集、闭集或紧集，则分别称它为**弱开集**、**弱闭集**或**弱紧集**。若序列$(x_n)$在弱拓扑下收敛于$x \in X$，记作$x_n \rightharpoonup x$，则称该序列**弱收敛**于$x$。
:::

::: lean def:wtop-weak
:::

当$f \in X^*$且$V$为$\mathbb{R}$中的开集时，集合$f^{-1}(V)$构成子基，因此这些集合的有限交集构成基。于是点$x_0$的每个弱邻域都包含一个集合
$$ U(x_0; f_1, \dots, f_n; \varepsilon) = \{ x \in X : |f_i(x) - f_i(x_0)| < \varepsilon \text{ for } i = 1, \dots, n \} $$ {#eq:wtop-basic}
使$f_1, \dots, f_n \in X^*$，且$\varepsilon > 0$。每个这样的集合都是弱开集，它们构成$x_0$的弱邻域基。由此，一个序列，或更一般地一个网（@def:fil-net），弱收敛于$x$，当且仅当对每个$f \in X^*$都有$f(x_\alpha) \to f(x)$。特别地，$x_n \rightharpoonup x$表示对每个$f \in X^*$都有$f(x_n) \to f(x)$。

每个$f \in X^*$对范数都是连续的，所以每个弱开集在范数拓扑下也是开集。因此弱拓扑比范数拓扑细。弱拓扑是豪斯多夫拓扑。若$x \ne y$，由@cor:hahn-separates-points，存在$f \in X^*$使$f(x) \ne f(y)$。取$\varepsilon = \frac12 |f(x) - f(y)|$，则集合$U(x; f; \varepsilon)$和$U(y; f; \varepsilon)$不相交。因此弱极限唯一。

在$\ell^2$中，由@prop:wtop-orthonormal，单位向量满足$e_n \rightharpoonup 0$，但它们在范数下不收敛。在@ex:wtop-sin中，$\sin(n x) \rightharpoonup 0$在$L^2[0, 2\pi]$中弱收敛。由@eq:wtop-sums-c0得到的和$s_n$对每个$f$都有$f(s_n)$收敛，但它们在$c_0$中没有弱极限。

::: proposition prop:wtop-bounded (弱收敛序列是有界的)
设$X$为赋范空间，且$x_n \rightharpoonup x$在$X$中。

1. 序列$(x_n)$有界。
2. 若$f_n, f \in X^*$且$\lVert f_n - f \rVert \to 0$，则$f_n(x_n) \to f(x)$。
:::

::: proof
集合$\{ x_n \}$是弱有界的，因为每个收敛数列$f(x_n)$都有界。所以由@prop:omap-weakly-bounded，它是有界的。设$M = \sup_n \lVert x_n \rVert$。则
$$ |f_n(x_n) - f(x)| \le |f_n(x_n) - f(x_n)| + |f(x_n) - f(x)| \le M \lVert f_n - f \rVert + |f(x_n) - f(x)| , $$
且两项都趋近于 $0$。
:::

::: lean prop:wtop-bounded
:::

第2部分需要$(f_n)$在范数下收敛。在$\ell^2$中，$e_n \rightharpoonup 0$，且对每一点，泛函$f_n(x) = \langle e_n, x \rangle$由@prop:wtop-orthonormal趋于$0$。但对每个$n$，$f_n(e_n) = 1$。

## 有限维与无限维

::: proposition prop:wtop-finite-dim (有限维)
如果$X$是有限维的赋范空间，则$X$的弱拓扑就是其范数拓扑。
:::

::: proof
设$u_1, \dots, u_m$为$X$的一组基，设$f_i$为坐标泛函，且满足$x = \sum_i f_i(x) u_i$。它们是线性的，因此有界，且满足@cor:nsp-finite-dim，并有$f_i \in X^*$。令$C = \sum_i \lVert u_i \rVert$。则$\lVert x - x_0 \rVert \le C \max_i |f_i(x) - f_i(x_0)|$。所以以$x_0$为中心、半径为$\varepsilon$的范数球包含集合$U(x_0; f_1, \dots, f_m; \varepsilon/C)$，该集合由@eq:wtop-basic构成。每个范数开集因此是弱开集。反之，在每一个赋范空间中也成立。
:::

::: lean prop:wtop-finite-dim
:::

在无限维空间中，这两种拓扑不同，弱邻域很大。设$U = U(0; f_1, \dots, f_n; \varepsilon)$。映射$Q x = (f_1(x), \dots, f_n(x))$从$X$到$\mathbb{R}^n$是线性的。若$\dim X > n$，其核$N$不是$\{0\}$，所以$N \subseteq U$。因此$U$包含过$0$的一条直线，所以它无界。@fig:wtop-neighbourhood画出了$\mathbb{R}^3$上两个泛函对应的$U$。

::: figure fig:wtop-neighbourhood {fig=n7-wtop-neighbourhood width=0.55}
集合$|f_1(x)| < \varepsilon$且$|f_2(x)| < \varepsilon$，其中$\mathbb{R}^3$。取两个线性无关的泛函$f_1$和$f_2$。它是围绕直线$f_1 = f_2 = 0$的无限长棱柱。在无限维空间中，$0$的每个基本弱邻域都包含这样一条直线。
:::

::: proposition prop:wtop-sphere-dense (球面在球中是弱稠密的)
设$X$为无限维赋范空间，且设$S = \{ x \in X : \lVert x \rVert = 1 \}$。则$S$的弱闭包是$\overline{B}_X$。特别地，开单位球$B_X$不是弱开集。
:::

::: lean prop:wtop-sphere-dense
:::

@exr:wtop-sphere-l2要求证明这一点，并利用基本邻域中的这些直线。在$\ell^2$中，该练习还给出了$S$中的序列，它们弱收敛于闭单位球中的点。

所以无限维空间的弱拓扑严格粗于范数拓扑。对序列来说，这种差别可能消失。Schur 证明了：在$\ell^1$中，弱收敛序列在范数下也收敛@albiackalton2016。所以在$\ell^1$中，两种拓扑有相同的收敛序列，尽管它们是不同的拓扑。序列不能刻画弱拓扑，本章的证明使用网。

::: check chk:wtop-weak
1. 设$x_n \rightharpoonup x$且$y_n \rightharpoonup y$在$X$中，并设$t \in \mathbb{R}$。证明$x_n + t y_n \rightharpoonup x + t y$。
2. 设$X = \ell^2$，$f_1(x) = x_1$且$f_2(x) = x_2$。给出$U(0; f_1, f_2; \varepsilon)$中一个范数为$100$的非零向量。
3. 在$\ell^2$中，$\sqrt{n} \, e_n$是否弱收敛？
:::
