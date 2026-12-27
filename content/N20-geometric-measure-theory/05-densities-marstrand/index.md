---
title: 密度与 Marstrand 定理
---

光滑曲线上一点附近的小球几乎恰好包含长度$2r$。康托尔集上一点附近的小球却没有这样的规律。@fig:mdns-opening显示了球的测度除以$(2r)^s$，其中$s$是该集合的维数。这个比值永远在两个值之间摆动。维数为这个数、测度为正有限值的集合，在几乎每个点都没有极限。

::: figure fig:mdns-opening {fig=n20-mdns-opening width=0.95}
兰兰在$\log r$中绘制了康托尔测度$\nu$的商$q(0, r) = \nu(\overline{B}(0, r))/(2r)^s$。它在每个周期内介于$4^{-s}$和$2^{-s}$之间。
:::

这个工具是观测测度的放大镜。关于球测度的同一组界，在后半部分说明了集合有多大，以及它的投影有多大。

## 目标

学完本章后，你可以：

- 计算集合的密度及测度的切测度；
- 证明正有限密度使得切测度是均匀的；
- 证明这样的密度只存在于整数维中；
- 给出一个不是直线型的均匀测度，并陈述 Preiss 定理；
- 用弗罗斯特曼引理构造一个在小球上质量很小的测度；
- 用能量求集合的维数，并证明几乎每个投影都保持这个维数；
- 说明关于例外方向和 Furstenberg 集已知的结果。

## 先决条件

来自 N3：Hutchinson 的集合（@thm:cmap-hutchinson）和可分函数空间（@cor:sw-separable）。来自 N6：Tonelli 定理和 Riesz 定理（@thm:fub-tonelli，@thm:rmk-riesz）、层饼公式（@prop:fub-layer-cake）以及由分布函数构造的测度（@thm:omeas-stieltjes）。另外来自 N6：Hausdorff 测度（@prop:haus-scaling，@prop:haus-countable-stability）、自相似集（@thm:haus-self-similar，@exr:haus-hausdorff）和质量分布原理（@thm:haus-mass-distribution）。

来自第1章：密度（@def:hcov-density、@thm:hcov-density-comparison、@cor:hcov-density-bounds），以康托尔集为例（@ex:hcov-cantor-value、@exr:hcov-different-densities、@exr:hcov-cantor-densities）。同样来自第1章：测度的导数（@lem:hcov-derivative-bounds、@thm:hcov-differentiation、@cor:hcov-lebesgue-points）和弱*极限（@prop:hcov-weak-limits、@thm:hcov-weak-compactness）。来自第3章：图形的面积（@prop:arco-surfaces）。来自第4章，供举例和比较：@thm:rcfb-tangent、@pit:rcfb-factor以及四角集（@def:rcfb-four-corner、@thm:rcfb-four-corner）。

“第5.4节”及类似表述指本章，“第4.6节”指第4章。测度$\mathcal{H}^s$和容量$\mathcal{H}^s_\infty$使用第1章中的常数$\omega_s 2^{-s}$。闭球记作$\overline{B}(x, r)$，开球记作$B(x, r)$，$\dim_H$表示 Hausdorff 维数。支撑集$\operatorname{supp} \mu$是所有满足：对任意$r > 0$都有$\mu(B(x, r)) > 0$的$x$构成的集合。
