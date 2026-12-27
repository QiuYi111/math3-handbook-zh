---
title: 本章小结
---

- 实向量空间上的范数满足$\lVert x \rVert = 0$当且仅当$x = 0$，还满足$\lVert cx \rVert = |c| \, \lVert x \rVert$和三角不等式。赋有范数的向量空间叫赋范空间（@def:nsp-normed-space）。它的度量是$\lVert x - y \rVert$（@prop:nsp-norm-metric），其运算是连续的（@prop:nsp-operations）。例子有$\mathbb{R}^n$、$\ell^p$、$B(X)$、$C(K)$、$c_0$和$C^1[a, b]$（@ex:nsp-normed-spaces）。在$C[0, 1]$上，范数$\lVert \cdot \rVert_1$与$\lVert \cdot \rVert_\infty$不等价（@def:nsp-equivalent-norms）。
- 到度量空间的映射满足$\sup_x d(f_n(x), f(x)) \to 0$时一致收敛（@def:nsp-uniform-convergence）。连续映射的一致极限是连续的（@thm:nsp-uniform-limit）。幂函数$x^n$和移动的脉冲都逐点收敛，但不一致收敛（@ex:nsp-two-failures）。到完备空间的一致柯西序列一致收敛（@def:nsp-uniformly-cauchy，@prop:nsp-uniformly-cauchy）。
- Banach 空间是完备的赋范空间（@def:nsp-banach-space）。空间$B(X)$、$C_b(X)$、$C(K)$、$\ell^1$、$\ell^2$和$\ell^\infty$都是 Banach 空间（@thm:nsp-ck-banach），而$C[0, 1]$（配$\lVert \cdot \rVert_1$）、$c_{00}$和多项式空间不是。赋范空间完备，当且仅当每个绝对收敛的级数都收敛（@thm:nsp-absolute-series）。在$B(X)$中，这给出了 M 判别法及其余项估计（@prop:nsp-m-test），对$\sum \cos(kx)/k^2$在$0$处是精确的（@ex:nsp-cosine-series）。
- 黎曼可积函数的均匀极限是可积的，且积分关于上确界范数是利普希茨连续的（@prop:nsp-integral-limit）。空间$C^1[a, b]$是以$\lVert f \rVert_\infty + \lVert f' \rVert_\infty$为范数的巴拿赫空间，而非以上确界范数（@prop:nsp-derivative-limit）。在紧度量空间上，单调收敛的连续函数序列若极限连续，则收敛于均匀收敛（@prop:nsp-dini）。利普希茨常数可将网格上的函数值转化为上确界范数下的可信上界（@alg:nsp-certified-sup）。
- 线性映射满足$\lVert Tx \rVert \le M \lVert x \rVert$（@def:nsp-bounded-operator）时是有界的，此时它连续且是利普希茨的（@thm:nsp-bounded-continuous）。最小的$M$是算子范数，当$W$是（@def:nsp-operator-norm）时，$L(V, W)$是巴拿赫空间。矩阵、求值、积分、移位和积分算子都是有界的（@ex:nsp-operators）。导数关于上确界范数无界，但关于$\lVert \cdot \rVert_{C^1}$有界。在$L(V)$中，指数级数收敛。
- 在有限维空间中，所有范数都等价（@prop:nsp-norms-equivalent）。因此，该空间是完备的，其线性映射是有界的，其闭有界集是紧集，且它在每个更大的赋范空间中都是闭集（@cor:nsp-finite-dim）。里斯引理给出了远离一个闭真子空间的单位向量（@thm:nsp-riesz-lemma），且闭单位球恰在有限维时是紧集（@cor:nsp-compact-ball）。
