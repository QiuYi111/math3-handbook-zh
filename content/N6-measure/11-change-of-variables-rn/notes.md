---
title: 补充阅读
---

## 历史

维克托·卡茨[@katz1982]讲述了这一公式的早期历史。莱昂哈德·欧拉在1769年对二重积分做了变量替换，并发现了我们现在写作行列式的因子[@euler1769]。约瑟夫-路易·拉格朗日在1773年用三重积分计算了椭球体的引力，并换成了球坐标[@lagrange1773]。卡尔·古斯塔夫·雅可比·雅可比在1841年研究了$n$个$n$元函数的偏导数所组成的行列式，并证明了它的主要性质，其中包括复合映射的乘积法则[@jacobi1841]。

雅各布·施瓦茨在1954年给出一个简短证明，把若干小立方体与它们的像作比较，并由逆映射得到反向不等式[@schwartz1954]。文献@sec:cvar-theorem的证明正是按这个思路进行的，只是用拉东-尼科迪姆定理代替了直接估计。阿瑟·萨德在1942年证明：一个从 $\mathbb{R}^m$ 到 $\mathbb{R}^n$ 的 $C^k$ 类映射，当 $k \ge \max(m - n + 1, 1)$ 时，其临界值的测度为0[@sard1942]。定理@thm:cvar-sard是 $m = n$ 的情形，此时 $C^1$ 就足够了。G4《流形》对光滑流形之间的光滑映射证明了萨德定理（@thm:pou-sard）。@thm:cvar-sard与上述两个 G4 概念有重叠。它是 $C^1$ 类映射在 $\mathbb{R}^n$ 的开集之间的情形，其中临界点是指满足 $\det D\varphi = 0$ 的点。乔治·博克斯和默文·马勒在1958年发现了 @prop:cvar-box-muller 方法[@boxmuller1958]。彼得·拉克斯在1999年证明了在有界集外等于恒等映射、且不必是一对一的映射的公式，其中用 $\det D\varphi$ 代替 $|\det D\varphi|$[@lax1999]。@exr:cvar-lax1999在直线上检验他的公式。

## 后续何去

第12章中，勒贝格测度和球面上的测度 $\sigma$ 是拉东测度的例子，旋转保持这两个测度不变。第13章把 @thm:cvar-lipschitz-null 推广到豪斯多夫测度：利普希茨常数为 $L$ 的利普希茨映射至多把 $\mathcal{H}^s$ 乘以 $L^s$（@prop:haus-lipschitz）。G4《流形》用坐标图对流形积分，变量替换公式表明积分与坐标图无关。P3《概率论》用 @prop:cvar-density 求随机向量函数的密度，并用高斯积分求 $\mathbb{R}^n$ 上的正态分布。

## 其他书籍

福兰德[@folland1999, 第2.6节]用小立方体和逆映射证明了变量替换定理。福兰德[@folland1999, 第2.7节]用锥体定义曲面测度，如 @def:cvar-surface-measure 中那样，并证明了极坐标公式。斯皮瓦克[@spivak1965, 第3章]用单位分解证明了黎曼积分的公式，并证明了从 $\mathbb{R}^n$ 到 $\mathbb{R}^n$ 的映射的萨德定理。

在 Mathlib [@mathlib2026] 中，@thm:cvar-linear 等于 `MeasureTheory.Measure.addHaar_image_linearMap`。变量替换公式是 `MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul`，适用于在可测集上每一点都有导数的单射映射。零测集通过 `MeasureTheory.addHaar_image_eq_zero_of_differentiableOn_of_addHaar_eq_zero` 映射到零测集，且 `MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero` 等于 @thm:cvar-sard。平面上的极坐标公式是 `integral_comp_polarCoord_symm`，`integral_gaussian` 是直线上的高斯积分。球体的体积是 `InnerProductSpace.volume_ball` 和 `EuclideanSpace.volume_ball`。球面上的测度是 `MeasureTheory.Measure.toSphere`，且 `MeasureTheory.integral_fun_norm_addHaar` 等于 @eq:cvar-radial。
