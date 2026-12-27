---
title: 本章小结
---

- $\mathbb{R}^n$中的盒子是$n$个闭区间的乘积，其体积为$v(Q)$，即各边长的乘积（@def:box）。盒子的划分会切割每一条边，所得到的小盒子的体积之和为$v(Q)$（@def:box-partition，@lem:mult-volume-sum）。
- 下和与上和、下积分与上积分以及黎曼准则，都从N1中原样照搬（@def:riemann-integral-box，@prop:mult-riemann-criterion）。盒子上的连续函数是可积的，且当子盒子变小时，其黎曼和收敛于积分（@thm:continuous-integrable-box）。
- 若一个集合可以被有限个总体积任意小的盒子覆盖，则称它为零内容集（@def:content-zero）。连续函数的图像是零内容集（@prop:content-zero-graph）。不连续点位于零内容集中的有界函数是可积的（@thm:mult-integrable-content-zero）。
- 有界集合若其边界是零内容集，则称它为乔丹可测的（@def:jordan-measurable）。这样的区域$D$上的积分，等于在盒子上对其$D$外取值为0的函数的积分（@def:integral-over-region），而$D$的体积是1的积分。
- Fubini 定理把一个多重积分化为逐次积分，每次处理一个变量；当$f$连续时，两种积分顺序都可以（@thm:fubini-box）。在两个函数图像之间的区域上，内层积分的积分限就是这两个函数图像（@thm:fubini-region）。改变积分顺序可以把一个无法计算的积分变成容易计算的积分，但这需要重新描述区域（@pit:mult-order-bounds）。
- 对于无界函数，迭代积分可能不同（@pit:mult-fubini-unbounded）。
- 物体的质心和转动惯量，分别是对坐标和到轴的距离的平方以密度为权的积分（@def:centre-of-mass，@def:moment-of-inertia）。
- 盒状区域上的乘积法则使用$k^n$个点，而中点法则使用$N$个点时误差阶为$k^{-2} = N^{-2/n}$（@alg:cubature，@prop:mult-midpoint-error）。蒙特卡洛方法的误差在每一维都是$\sigma \, v(Q)/\sqrt N$（@alg:monte-carlo-integral），因此在高维情形下更优。
- 非负函数的广义积分是沿不断扩大的区域取极限得到的，任何填满平面的区域族都会给出相同的极限。$e^{-x^2 - y^2}$的平面积分为$\pi$（@ex:mult-gaussian）。对于正负皆有的函数，取极限和积分顺序都可能有影响（@pit:mult-improper-sign）。勒贝格积分消除了其中大部分这类限制（@rem:mult-lebesgue）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $v(Q)$ | 盒子$Q$的体积，即其各边长的乘积；对于乔丹可测集$D$，为其体积 | @sec:mult-boxes |
| $\int_Q f$ | $f$在$\mathbb{R}^n$中的盒子或乔丹可测集$Q$上的积分 | @sec:mult-boxes |
| $\iint_D f \, dA$ | $f$在平面上集合$D$上的二重积分 | @sec:mult-boxes |
| $\iiint_D f \, dV$ | $f$在空间中集合$D$上的三重积分 | @sec:mult-boxes |
| $\bar{\mathbf{x}}$ | 物体的质心 | @sec:mult-mass |
| $I$ | 物体关于某轴的转动惯量 | @sec:mult-mass |
