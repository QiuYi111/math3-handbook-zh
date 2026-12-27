---
title: 本章小结
---

- 如果$u(x, t)$满足$u_t = \Delta u$，那么也满足$u(\lambda x, \lambda^2 t)$。热核$K_t$是相似解，其积分为$1$（@def:pht-similarity，@prop:pht-kernel）。
- 对于具有$|g| \le Ae^{a|x|^2}$的数据，函数$K_t * g$是$0 < t < \frac{1}{4a}$的一个光滑解，且当$t > 0$取所有值时，若$g$有界，则成立。它在$g$连续（@thm:pht-cauchy）时，局部一致地趋近于$g$。
- 在有界集外为$0$的初值会立即在整个空间起作用，但在远大于$\sqrt t$的距离处影响极小（@def:pht-infinite-speed）。对可积数据，最终只取决于总量（@prop:pht-decay）。
- 源项$f$加上积分：对$s$积分，被积函数是时间$s$处从初值$f(\cdot, s)$出发的解。若$f$及其对$x$的一阶导数连续且有界（@thm:pht-duhamel），则这是解。
- 在半直线上使用奇延拓或偶延拓。固定温度的墙面给出$\operatorname{erf}\big( \frac{x}{\sqrt{4kt}} \big)$（@prop:pht-half-line），周期性表面温度给出滞后衰减的波（@prop:pht-cellar）。
- 在有界集上，解的最大值出现在抛物边界上（@thm:pht-maximum）。因此解唯一，并且可以比较（@cor:pht-uniqueness-bounded）。
- 在$\mathbb{R}^n$上，对满足$u \le Ae^{a|x|^2}$的函数也有同样结论（@thm:pht-growth）。在满足$|u|$有界的解类中，柯西问题是适定的（@cor:pht-well-posed）。无界时它有无穷多解（@thm:pht-tychonoff）。
- 每个解在内部对$(x, t)$光滑、对$x$解析（@prop:pht-interior）。因此大多数数据在时间反方向没有解。
- 显式格式在$\tau \le \frac{h^2}{2}$时稳定，这在一维空间成立（@prop:pht-explicit）；隐式格式对所有$\tau$都稳定（@prop:pht-implicit）。对光滑解，两种格式在最大范数下的误差都是$\tau + h^2$阶。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $K_t$ | 兰兰在$\mathbb{R}^n$上的热核在时间$t$ | @sec:pht-opening |
| $T_a$ | 数据具有增长常数 $a$ 的解的时间区间，直到 $1/(4a)$ | @sec:pht-cauchy |
| $\operatorname{erf}$ | 错误函数 | @sec:pht-cauchy |
| $U_T$ | 空间-时间柱体 $U \times (0, T]$ | @sec:pht-maximum |
| $\Gamma_T$ | 柱体的抛物线边界 | @sec:pht-maximum |
| $\Phi_S$ | 比较函数在时间$S$处趋于无穷 | @sec:pht-growth |
| $\mathcal{E}_T$ | 在$[0, T]$上的解，其形式为$B e^{b \lvert x \rvert^2}$的界 | @sec:pht-growth |
| $\varphi$ | 平坦函数 $\exp(-1/t^2)$ 对于 $t > 0$，对于 $t \le 0$ 为 0 | @sec:pht-tychonoff |
| $\lambda$ | 时间步长与空间步长平方的比值 | @sec:pht-schemes |
| $U_j^k$ | 在$x = jh$处，该方案在时间$k$倍步长时计算出的值 | @sec:pht-schemes |
