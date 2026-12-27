---
title: 泊松求和公式与theta函数
---

$\sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2}$有多大？各项下降缓慢。对$|n| \le 1000$求和得$3.1513491$，遗漏的部分仍约为$0.002$。现在取另一个和$\sum_{k \in \mathbb{Z}} \pi e^{-2\pi |k|}$。其中满足$|k| \le 1$的项之和为$3.1533261$，满足$|k| \le 3$的项之和为$3.1533481$，误差小于$10^{-10}$。在图@fig:psum-opening中画出的两个级数有相同的和。

::: figure fig:psum-opening {fig=n8-psum-opening width=0.95}
两个级数的和为$\pi \coth \pi = 3.1533481$。（a）项$\frac{1}{1 + n^2}$对应于$|n| \le 10$，其衰减速度如同$\frac{1}{n^2}$。（b）项$\pi e^{-2\pi |k|}$对应于$|k| \le 3$：中间一项是$\pi$，接下来两项各为$0.00587$，其余项无法看见。
:::

右边的项是$\frac{1}{1 + x^2}$的傅里叶变换在整数点处的取值。对于任何本身及其变换都衰减良好的函数，函数在整数点上的和等于其变换在整数点上的和。该证明把本书的两部分联系起来。它把直线上的函数卷绕到圆周上，并把结果展开成傅里叶级数。

该公式把圆上的热核表示为高斯函数的和，并证明了 theta 函数的变换律。由此可得 zeta 函数的函数方程以及高斯和的值。该公式还解释了声音为什么可以存为一张数字列表。

## 目标

学完本章后，你可以：

- 把可积函数卷绕到圆周上，并由傅里叶变换求出所得函数的傅里叶系数；
- 陈述并证明在$\mathbb{R}$上的泊松求和公式，以及在$\mathbb{R}^n$中的格点上的泊松求和公式，并给出一个该公式不成立的函数。
- 用收敛快的和计算收敛慢的和，并解释梯形法则为什么对高斯函数如此精确；
- 证明 theta 函数的变换律，并对每个$t > 0$，最多用七项把$\vartheta(t)$计算到完全精度；
- 计算任意正整数模下的二次高斯和；
- 证明抽样定理，求信号的奈奎斯特速率，并对截断和与过低速率的误差给出上界。

## 先决条件

第一章：傅里叶系数（@def:fser-fourier-coefficient）、唯一性（@thm:fser-uniqueness）、可和系数定理（@thm:fser-absolute-convergence）。第三、四章：帕塞瓦尔恒等式（@thm:ltwo-parseval-fejer）、热核（@def:fwrk-heat-kernel）。第五章：@ex:ftr-four的变换、@prop:ftr-rules的法则、高斯函数（@thm:ftr-gaussian）、施瓦茨空间（@def:ftr-schwartz）、反演（@thm:ftr-inversion）。7.6 节还用到$L^2(\mathbb{R})$上的变换（@def:plch-transform-l2，@thm:plch-plancherel）。N5：恒等定理（@thm:cif-identity）、theta 函数（@def:gz-theta）。
