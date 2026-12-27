---
title: 本章小结
---

- 复数是实数对，其乘积为@eq:hol-product，它们构成一个域，具有$i^2 = -1$（@def:hol-complex-field，@thm:hol-field）。共轭与模满足$z\bar z = |z|^2$、$|zw| = |z||w|$，以及三角不等式（@def:hol-conjugate，@def:hol-modulus，@thm:hol-triangle）。在$\mathbb{C}$上不存在与域运算相容的序关系（@prop:hol-no-order）。
- $z \neq 0$ 的辐角是满足 $z = |z|(\cos\theta + i\sin\theta)$ 的角度 $\theta$，主辐角是在 $(-\pi, \pi]$ 中的那一个（@def:hol-argument，@def:hol-principal-arg）。乘积将模相乘、辐角相加（@prop:hol-polar-product），由此得到棣莫弗公式和每个 $w \neq 0$ 的 $n$ 次根（@prop:hol-roots）。主辐角在负实轴以外连续，穿过负实轴时跳跃 $2\pi$（@prop:hol-arg-continuous）。
- 在距离$|z - w|$下，$\mathbb{C}$是完备度量空间$\mathbb{R}^2$。一个区域是非空的连通开集，且每个区域都可以用折线路径（@def:hol-region，@prop:hol-region-polygonal）连接。
- 扩充平面添加了点$\infty$（@def:hol-extended-plane）。立体投影将其映射到单位球面上（@def:hol-stereographic）。弦距使其成为一个紧致的度量空间（@def:hol-riemann-sphere，@prop:hol-sphere-compact），平面中的圆和直线映射为球面上的圆（@thm:hol-stereographic-circles）。
- 函数在 $a$ 处复可微，是指以复数增量为自变量的差商有极限（@def:hol-complex-differentiable）。N1 的法则成立（@prop:hol-rules），而 $\bar z$ 处处不可复微（@prop:hol-conjugate-nowhere）。
- 一个函数复可微，当且仅当它的全导数是一个旋转与缩放，即柯西-黎曼方程成立（@thm:hol-cauchy-riemann）。满足柯西-黎曼方程的连续偏导数给出复导数（@thm:hol-cr-sufficient）。用 Wirtinger 导数表示，这些方程写作 $\partial f / \partial \bar z = 0$（@def:hol-wirtinger）。
- 全纯函数是在开集上复可微的函数，整函数是在整个 $\mathbb{C}$ 上复可微的函数（@def:hol-holomorphic，@def:hol-entire）。在区域上，$f' = 0$ 或实部、虚部、模为常数都会使 $f$ 为常数（@thm:hol-zero-derivative，@prop:hol-modulus-constant）。实部和虚部都是调和函数（@cor:hol-harmonic-parts）。
- 网格线和等值曲线的图像展示了复变函数在平面上的表现（@alg:hol-grid-image）。当$f' \neq 0$时，实部和虚部的等值曲线互相垂直相交（@cor:hol-orthogonal-levels）。
