---
title: 本章小结
---

- 对数导数$f'/f$将乘积转化为和（@def:argp-log-derivative，@eq:argp-log-rules）。在阶为$m$的零点处，其留数为$m$，在阶为$m$的极点处，其留数为$-m$（@prop:argp-log-derivative-residues）。
- 辐角原理：如果$\gamma$绕$D$一圈，且$f$在$\gamma^*$上是亚纯的，没有零点或极点，则$\frac{1}{2\pi i} \oint_\gamma f'/f \, dz$等于$D$内的零点数减去极点数。它是$f \circ \gamma$关于$0$的索引（@thm:argp-argument-principle，@eq:argp-winding）。
- rouche定理：若$|f - g| < |f|$在曲线上，则$f$与$g$在内部（@thm:argp-rouche）的零点个数相同。它计数圆盘与环域内的零点，并表明根随系数连续变化（@cor:argp-roots-continuous）。
- 在$f - f(a)$的$m$阶零点附近，$f = f(a) + \varphi^m$，其中$\varphi'(a) \ne 0$（@thm:argp-local-form）。区域上的非常数全纯函数是开映射（@thm:argp-open-mapping）。单叶函数满足$f' \ne 0$，并有全纯的反函数（@def:argp-univalent，@prop:argp-univalent-derivative，@thm:argp-inverse）。
- 赫尔维茨定理：如果$f_n \to f \not\equiv 0$，则$f_n$的零点趋近于$f$的零点（@thm:argp-hurwitz）。单叶函数的极限是单叶的或为常数（@cor:argp-univalent-limits）。
- $z^p f'/f$的积分是零点的幂和，牛顿恒等式给出以这些零点为零点的多项式（@thm:argp-power-sums、@eq:argp-newton、@alg:argp-power-sums）。辐角的微小变化在多边形内累积为零点的个数（@alg:argp-count）。
- 实多项式当其零点位于左半平面时是稳定的。函数$p(iy)$的辐角变化为$\pi (L - R)$（@prop:argp-imaginary-axis）。劳斯–赫尔维茨准则与奈奎斯特准则决定稳定性（@thm:argp-routh-hurwitz，@thm:argp-nyquist）。
