---
title: 测度保持系统的谱理论
---

取三个由数字$1$和$-1$组成的序列。第一个来自圆周的旋转：若$k\alpha \bmod 1$落在$[0, \frac12)$中，则$s_k = 1$，否则$s_k = -1$。第二个来自掷硬币。在第三个中，若$k$以$2$为底时含偶数个 1，则$s_k = 1$。@fig:kpm-opening显示了乘积$s_{k+n}s_k$的均值。一种理论能解释这三幅图吗？

::: figure fig:kpm-opening {fig=n16-kpm-opening width=0.95}
三个序列的相关$\gamma(n)$，对应$0 \le n \le 64$。左：绕$\alpha = \frac12(\sqrt5 - 1)$的旋转。中：抛硬币。右：以$2$为底的 1 的个数的奇偶性。
:::

第一个列表一再回到接近$1$。第二个从$n = 1$起就是$0$。第三个两者都不是。每个列表都是圆周上某个测度的傅里叶系数，这三个测度分属三种类型。本章为系统上的每个函数找出这个测度，并探究这些测度能告诉我们关于系统的什么。

## 目标

学完本章后，你可以：

- 由函数的相关求出它的谱测度；
- 把幺正算子写成在空间$L^2(\sigma_n)$上乘以$e^{2\pi i x}$；
- 从谱测度读取遍历性、弱混和性与混和性；
- 证明：一个具有特征函数基的遍历系统是紧群的旋转。
- 找出系统中满足这种旋转性质的最大因子；
- 证明所有双边伯努利移位具有相同的算子；
- 证明图埃-莫尔斯序列的测度既没有原子，也没有密度。

## 先决条件

你需要柯霍曼算子及其因子（@prop:mps-koopman，@def:mps-factor），平均遍历定理（@thm:bkh-von-neumann），以及混合、弱混合和特征函数（@def:wmx-mixing，@thm:wmx-forms，@thm:wmx-eigenfunctions）。@sec:kpm-discrete利用紧群的旋转（@thm:uqe-group-rotation），而@sec:kpm-morse使用代换系统的结构（@thm:uqe-substitution）。从N6和N7中你需要正泛函的测度（@thm:rmk-riesz）、勒贝格分解（@thm:radn-lebesgue-decomposition）、弱星极限（@prop:wtop-sequential）和正交投影（@thm:hilb-decomposition）。

本章中$\mathbb{T} = \mathbb{R}/\mathbb{Z}$是圆，$m$是其上的勒贝格测度，$e_n(x) = e^{2\pi i n x}$。$\mathbb{T}$上的所有测度都是有限的贝尔测度。我们用$U$表示算子$U_T$，用$\sigma$表示圆上的测度。因此，平移在此写作$T$。映射$T$不一定可逆，除非特别说明。
