---
title: 本章小结
---

- 若$\bar D(a, r)$位于使$f$全纯的开集中，则对$|z - a| < r$有$f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$（@thm:cif-integral-formula）。在圆心处，这表示$f(a)$是$f$在圆周上的平均值（@prop:cif-mean-value）。
- 一个全纯函数是解析的：它在$a$处的泰勒级数在定义域中以$a$为中心的最大的圆盘上收敛于自身，其系数由积分（@thm:cif-analytic）给出。它具有所有阶的导数，由@eq:cif-derivatives（@cor:cif-smooth，@thm:cif-derivative-formula）给出。
- 柯西估计给出：$|f^{(n)}(a)|$的界是$n! M_r/r^n$（@thm:cif-estimates）。它们给出刘维尔定理，即有界整函数是常数（@thm:cif-liouville），还给出该定理的多项式形式（@prop:cif-polynomial-growth）和代数基本定理（@thm:cif-fta）。
- 若连续函数在每个三角形上的积分都是$0$，则它是全纯的（@thm:cif-morera）。全纯函数的局部一致极限是全纯的，其导数也收敛（@def:cif-locally-uniform、@thm:cif-weierstrass、@cor:cif-series）。含全纯参数的积分是全纯的（@prop:cif-integral-holomorphic）。
- 每个零点（若在其附近不恒等于$0$）都有有限阶数，且$f(z) = (z - a)^m g(z)$，其中$g(a) \ne 0$（@def:cif-order-of-zero，@prop:cif-factor）。零点是孤立的，而在区域内两个全纯函数若在一个在该区域内有极限点的集合上相等，则它们在区域上相等（@prop:cif-zeros-isolated，@thm:cif-identity）。
- 在区域上，除非$f$为常数，否则$|f|$没有局部最大值，因此在闭包紧的区域上，最大值出现在边界上（@thm:cif-maximum-modulus，@cor:cif-maximum-boundary）。若无零点，同样的结论对最小值成立（@cor:cif-minimum-modulus）。
- 如果闭曲线$\Gamma$不绕任何位于$U$外的点，则$n(\Gamma, z) f(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta$且$\oint_\Gamma f = 0$。迪克森的证明使用了差商的连续性以及刘维尔定理（@lem:cif-difference-quotient，@thm:cif-general-formula）。
- 在圆上取$N$个点使用梯形法则，得到泰勒系数的离散傅里叶和（@alg:cif-coefficients）。其误差是@eq:cif-aliasing的混叠和，按$(r/\rho)^N$的速度衰减（@prop:cif-trapezoid-error），再加上约为$\varepsilon \max |f|/r^n$的舍入误差（@eq:cif-rounding）。
