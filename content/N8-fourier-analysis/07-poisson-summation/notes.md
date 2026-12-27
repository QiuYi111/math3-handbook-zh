---
title: 补充阅读
---

## 历史

泊松1823年的论文给出了高斯函数的公式，即 theta 函数的定律。他在估计欧拉–麦克劳林求和公式的余项时发现了该公式[@poisson1823；@kosmann2022，第2.5节]。雅可比1829年的著作用 theta 函数表示椭圆函数[@jacobi1829]，他后来的讲座则从 theta 级数出发。黎曼用雅可比的这一定律给出了函数方程的第二种证明[@riemann1859]，[@edwards1974]介绍了这两种证明。

高斯于1801年猜出了其和的符号，并于1805年证明了它。该证明于1811年发表，是代数证明，用到了现在称为$q$-二项式系数的多项式[@gauss1811]。

E. T. Whittaker 在1915年研究了级数@eq:psum-sampling，他称之为基数函数[@whittaker1915]。Kotelnikov 在1933年一次苏联会议的论文中证明了通信中的抽样定理[@kotelnikov1933]。香农1949年的论文使该定理广为人知。他说这在通信界是常识，并以奈奎斯特的名字命名了区间$\frac{1}{2F}$[@shannon1949b]。

## 它去了哪里

第8章把@eq:psum-poisson-zero读作“狄拉克梳的变换是它自身”这一陈述。第9章讨论有限阿贝尔群和快速傅里叶变换。第11章回到带限函数，探讨一个函数及其变换能同时集中在多大的程度上。

## 其他书籍

[@steinshakarchi2003a，第5章] 对施瓦茨函数证明了该公式，并给出了 theta 函数与 zeta 函数的应用。[@katznelson2004，第VI章] 在较弱的假设下讨论了该公式。

Mathlib 将@prop:psum-periodization-coefficients的第 2 部分记为`Real.fourierCoeff_tsum_comp_add`，适用于连续函数$f$，其平移在每个紧集上都有最大值，且这些最大值的和有限。它并未涵盖$L^1$的全部情形。它把@thm:psum-poisson记为`Real.tsum_eq_tsum_fourier_of_rpow_decay`和`SchwartzMap.tsum_eq_tsum_fourier`[@mathlib2026]。theta 函数是`jacobiTheta`，满足`jacobiTheta_S_smul`。二元函数是`jacobiTheta₂`，满足`jacobiTheta₂_functional_equation`。我们在 Mathlib 中没有找到抽样定理，也没有一般格点上的公式，也没有$G(N)$的值。本章对应的 Lean 模块将是`Math3/N8/Ch07PoissonSummation.lean`。
