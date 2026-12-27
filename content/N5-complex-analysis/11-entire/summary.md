---
title: 本章小结
---

- 无穷乘积$\prod (1 + a_n)$在$\sum |a_n| < \infty$时收敛。若$\sum |a_n(z)|$局部一致有界，则该全纯函数乘积仍是全纯函数，其零点为各因子的零点（@thm:ent-product-convergence，@thm:ent-product-holomorphic）。
- 正弦的乘积为$\sin \pi z = \pi z \prod_{n \ge 1} (1 - z^2/n^2)$，这由$\pi \cot \pi z$的部分分式推出（@prop:ent-cotangent，@thm:ent-sine-product）。部分乘积的误差像$1/N$那样下降。
- 基本因子$E_p$在$|w| \le 1$时满足$|1 - E_p(w)| \le |w|^{p+1}$。利用它们，任一没有有限极限点的点列都是某个整函数的零点集，且任一整函数都可写成$z^m e^{g}$乘以以其零点为因子的乘积（@prop:ent-elementary-bound，@thm:ent-weierstrass）。
- 米塔-列夫勒定理给出具有给定极点和主部的亚纯函数。在$\mathbb{C}$上的每个亚纯函数都是两个整函数的商（@thm:ent-mittag-leffler，@thm:ent-quotient）。
- 詹森公式给出了由 $\log |f(0)|$ 和内部零点确定的 $\log |f|$ 在圆上的平均值，并通过 $f$（@thm:ent-jensen）的增长性对内部零点的个数进行估计。
- 整函数的阶衡量$M(r)$的增长。零点的收敛指数不超过阶（@def:ent-order，@prop:ent-zero-count）。
- 阿达马定理指出，阶为$\rho$的有限阶函数可写成$z^m e^{g}$乘以规范乘积，其中$g$是次数至多为$\rho$的多项式。阶不是整数的函数有无穷多个零点（@thm:ent-hadamard，@cor:ent-noninteger-order）。
- 有限布拉施克乘积是把圆盘映入自身的全纯映射，且可连续延拓到闭圆盘，在圆周上满足$|B| = 1$。当$\sum (1 - |a_n|) < \infty$时，圆盘中的序列是某个有界全纯函数的零点集（@cor:ent-finite-blaschke，@thm:ent-blaschke-condition）。
