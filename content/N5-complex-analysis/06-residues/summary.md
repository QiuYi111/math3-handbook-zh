---
title: 本章小结
---

- $f$ 在孤立奇点 $a$ 处的留数，是其洛朗级数中 $c_{-1}$ 的系数，且 $\oint_{C(a, r)} f \, dz = 2\pi i \operatorname{Res}(f, a)$（@def:res-residue）。
- 在单极点处，留数为 $\lim (z - a) f(z)$；对于 $f = \frac{g}{h}$，若 $h$ 在 【a】 处有单零点，则留数为 $\frac{g(a)}{h'(a)}$（@prop:res-simple-pole）。在 $m$ 阶极点处，留数可由 $(z - a)^m f$ 的 $m - 1$ 阶导数（@prop:res-higher-pole）求得，也可由简短的级数展开求得。
- 留数定理（@thm:res-residue-theorem）：$\oint_\Gamma f \, dz = 2\pi i \sum n(\Gamma, a) \operatorname{Res}(f, a)$。借助在 $\infty$ 处的留数（@def:res-residue-infinity），有理函数的留数之和为 $0$（@thm:res-sphere-sum）。
- $R(\cos \theta, \sin \theta)$ 在一个周期上的积分转化为单位圆上的积分（@prop:res-trigonometric）。
- 对于满足 $\deg Q \ge \deg P + 2$ 的有理函数，沿直线的积分等于上半平面内留数之和乘以 $2\pi i$，因为弧上的积分趋于 $0$（@prop:res-arc-estimate,@prop:res-rational）。
- 若尔当引理（@thm:res-jordan-lemma）用 $\frac{\pi}{a} M(R)$ 来估计 $f(z) e^{iaz}$ 的弧积分，并由此得到有理函数的傅里叶积分。
- 直线上的极点用小半圆绕过；当它顺时针绕行时，贡献为该极点留数的 $-\pi i$ 倍（@lem:res-small-arc）。由此证明 $\int_0^\infty \frac{\sin x}{x} \, dx = \frac{\pi}{2}$（@prop:res-dirichlet-integral），并定义主值（@def:res-principal-value）。
- 矩形将高斯积分平移到一条平行直线上，并给出其傅里叶变换（@prop:res-gaussian-fourier）。
- 绕分支割线的钥匙孔围道给出 $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a}$（@prop:res-keyhole）。
- 函数 $\pi \cot \pi z$ 在每个整数处的留数为 $1$，且在正方形 $C_N$ 上有界，因此 $\sum f(n)$ 等于 $\pi f(z) \cot \pi z$ 在 $f$ 的极点处留数之和的相反数（@thm:res-series-sum）。由此得到 $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$（@prop:res-basel）。
- 张角为 $\frac{\pi}{4}$ 的扇形给出菲涅耳积分 $\sqrt{\pi/8}$（@prop:res-fresnel）。
- 留数可用梯形法则在小圆上数值计算，实积分可用数值积分验证（@alg:res-numeric）。
