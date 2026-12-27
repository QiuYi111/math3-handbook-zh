---
title: 补充阅读
---

## 历史

欧拉于1729年发现伽马函数，作为阶乘的内插函数，后来又把它写成@eq:gz-euler-integral的积分。在他1748年的《引论》中，他给出了关于素数的乘积@thm:gz-euler-product以及正弦的乘积@euler1748。高斯在其关于超几何级数的论文@gauss1813b中研究了该函数，以@eq:gz-gauss作为定义。魏尔斯特拉斯后来把$\frac{1}{\Gamma}$写成乘积@eq:gz-weierstrass，作为他做整函数因式分解的一个范例。

黎曼于1859年写了一篇短论文 [@riemann1859]，讨论小于给定界限的素数个数。文中把$\zeta$延拓到平面，两次证明函数方程，估计带状区域内的零点个数，并提出了猜想。哈达玛 [@hadamard1896] 与德·拉·瓦莱·普桑 [@vallee1896] 于1896年沿@sec:gz-primes这条路证明了素数定理。哈达玛的学位论文 [@hadamard1892] 包含@thm:gz-gap的间隙定理。用@exr:gz-bohr-mollerup中的凸性刻画$\Gamma$，这个结果属于玻尔与 Mollerup，阿廷把它作为自己那本小书 [@artin1931] 的基础。Edwards [@edwards1974] 逐行解读黎曼的论文，并把证明补全。

## 它去了哪里

N1 第12章研究实直线上的$\Gamma$，包括斯特林公式与欧拉常数。本章把这项工作推广到复平面。整函数一章证明了@exr:gz-reflection-product所用的正弦乘积公式，还证明了哈达玛分解，该分解把$\xi(s) = \frac12 s(s - 1) \Lambda(s)$写成关于$\zeta$的零点的乘积。椭圆函数一章使用二元 theta 函数。在数论各卷中，T1 用初等方法给出$\pi(x)$的切比雪夫界，T3 由@thm:gz-no-zeros-line证明素数定理。N8 证明了@prop:gz-theta背后的泊松求和公式。G6 构造函数元素的黎曼面，即@sec:gz-monodromy的图景。

## 其他书籍

[@ahlfors1979, 第8章] 讨论解析延拓、单值性定理和黎曼面，[@ahlfors1979, 第5章] 讨论伽马函数和ζ函数。[@steinshakarchi2003, 第6和第7章] 给出伽马函数、通过θ函数的函数方程以及素数定理的证明。[@needham2023] 沿路径绘制$\log$和$\sqrt z$的延拓。兰科斯近似法来自[@lanczos1964]，@alg:gz-zeta的方法来自[@borwein2000]。在Mathlib中，[@mathlib2026] 中的伽马函数是`Complex.Gamma`，另有`Complex.GammaIntegral`、`Complex.Gamma_eq_integral`、`Complex.Gamma_add_one`、`Complex.Gamma_one`、`Complex.Gamma_conj`和`Real.Gamma_one_half_eq`。@thm:gz-gamma-continuation是`Complex.differentiableAt_Gamma`，@cor:gz-gamma-no-zeros是`Complex.Gamma_ne_zero`，@thm:gz-gamma-product是`Complex.GammaSeq_tendsto_Gamma`。反射公式和倍角公式分别是`Complex.Gamma_mul_Gamma_one_sub`和`Complex.Gamma_mul_Gamma_add_half`，β函数是`Complex.betaIntegral`，另有`Complex.Gamma_mul_Gamma_eq_betaIntegral`。ζ函数是`riemannZeta`，另有`zeta_eq_tsum_one_div_nat_cpow`、`riemannZeta_eulerProduct_tprod`、`differentiableAt_riemannZeta`和`riemannZeta_residue_one`。函数方程是`riemannZeta_one_sub`和`completedRiemannZeta_one_sub`，θ函数是`jacobiTheta`，另有`jacobiTheta_S_smul`，@prop:gz-zeta-bernoulli是`riemannZeta_neg_nat_eq_bernoulli`。@thm:gz-no-zeros-line是`riemannZeta_ne_zero_of_one_le_re`。@thm:gz-uniqueness由`AnalyticOnNhd.eqOn_of_preconnected_of_eventuallyEq`推出。单值性定理、@prop:gz-lacunary和@thm:gz-gap以这些形式未包含在Mathlib中。
