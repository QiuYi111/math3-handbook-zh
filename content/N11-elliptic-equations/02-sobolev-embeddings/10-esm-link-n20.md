---
title: 链接：等周不等式
---

## 等周不等式 {#sec:esm-n20-link}

本节是选讲内容，用来把本章和 N20 几何测度论联系起来。本书其余部分不依赖本节。

@prop:esm-isoperimetric把$p = 1$的索伯列夫不等式转化为集合的不等式。反过来也成立，而且常数相同。设$\kappa$是这样一个数：对所有具有光滑边界的有界开集$E$，都有$|E|^{(n-1)/n} \le \kappa \, S(\partial E)$。设$u \ge 0$是一个试验函数。（对于一般的试验函数，用$|u|$的磨光即可，因为$|u|$和$u$的两个范数相同。）由萨德定理，对几乎所有$t > 0$，集合$E_t = \{ u > t \}$具有光滑边界。N20中的余面积公式表明
$$ \int_{\mathbb{R}^n} |\nabla u| \, dx = \int_0^\infty S(\partial E_t) \, dt . $$ {#eq:esm-coarea}
所以$\kappa \lVert \nabla u \rVert_{L^1} \ge \int_0^\infty |E_t|^{(n-1)/n} \, dt$。最后一个积分至少为$\lVert u \rVert_{L^{n/(n-1)}}$：写出$u = \int_0^\infty 1_{E_t} \, dt$，并利用“积分的范数不超过范数的积分”这一性质。

所以函数的最佳常数就是集合的最佳常数。和@eq:esm-ball-quotient中一样，这个常数在球上取到，这就是等周不等式。N20 对所有有限周长的集合证明了这一不等式，这类集合包含利普希茨区域。Talenti 对@eq:esm-best-constant的证明就是从这里出发的（见@exr:esm-talenti）。
