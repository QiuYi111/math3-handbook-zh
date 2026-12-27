---
title: 本章小结
---

- 兰兰形式$\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3$将向量分为类时的、类空的和类光的（@def:hyb-lorentz-form，@def:hyb-timelike）。对于类时向量，柯西-施瓦茨不等式方向反转（@thm:hyb-reverse-cauchy-schwarz）。
- 双曲面模型是上叶$\langle x, x \rangle = -1$，满足$\cosh d(x, y) = -\langle x, y \rangle$（@def:hyb-hyperboloid）。它的直线由平面$n^{\perp}$切出，这些平面具有类空法向量（@prop:hyb-line-normal），并且过$x$和$y$的直线具有法向量$J(x \times y)$（@prop:hyb-unique-line）。
- 等距变换是$\mathrm{O}^+(2,1)$中的矩阵（@thm:hyb-isometries），并且每个等距变换都是至多三个反射的乘积（@thm:hyb-three-reflections，@lem:hyb-swap）。
- 行列式为$1$的等距变换是椭圆型、抛物型还是平移，取决于其迹小于、等于还是大于$3$（@thm:hyb-classification）。
- 余弦定理和正弦定理在$\cosh$和$\sinh$下成立（@thm:hyb-law-cosines，@thm:hyb-law-sines）；角决定边（@thm:hyb-dual-law-cosines）；角的和小于$\pi$（@thm:hyb-angle-sum）。
- 两条直线相交、极限平行还是超平行，取决于$|\langle m, n \rangle|$小于、等于还是大于$1$（@prop:hyb-two-reflections）。平行角满足$\tan(\Pi(d)/2) = e^{-d}$（@thm:hyb-angle-of-parallelism）。
- $\mathbf{H}^2$是一个希尔伯特平面，其中普莱费尔公理不成立，所以平行公设是独立的（@thm:hyb-independence）。@alg:hyb-decompose和@alg:hyb-classify用等距变换进行计算。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\langle x, y \rangle$ | 兰兰形式 | @sec:hyb-lorentz |
| $\mathbf{H}^2$ | 双曲平面的双曲面模型 | @sec:hyb-model |
| $L_n$ | 具有单位法向量的直线 $n$ | @sec:hyb-model |
| $\mathrm{O}(2,1)$ | 洛伦兹群 | @sec:hyb-lorentz-group |
| $\mathrm{O}^+(2,1)$ | 洛伦兹群中保持上叶的子群 | @sec:hyb-lorentz-group |
| $r_n$ | 关于$L_n$的反射 | @sec:hyb-lorentz-group |
| $R_\theta$、$B_t$、$P_s$ | 模型的旋转、平移和抛物变换 | @sec:hyb-classification |
| $\Pi(d)$ | 平行角 | @sec:hyb-parallels |
