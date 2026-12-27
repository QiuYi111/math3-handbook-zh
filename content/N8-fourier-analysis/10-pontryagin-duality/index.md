---
title: 局部紧阿贝尔群与庞特里亚金对偶
---

本书到目前为止已经用过四种傅里叶变换：圆上的、在$\mathbb{Z}$上的、直线上的，以及有限群$\mathbb{Z}/N\mathbb{Z}$上的。@fig:pont-opening展示了这四个群，每个群配有一种波。每种波都把群中的求总和变成一些复数的乘积。

::: figure fig:pont-opening {fig=n8-pont-opening width=0.95}
四个群上各取一个波的实部。左上角：$\mathbb{R}$上的$\cos 2\pi x \xi$，其中$\xi = \frac34$。右上角：圆上的$\cos 3\theta$，其中$-\pi \le \theta \le \pi$。左下角：$\mathbb{Z}$上的$\cos n\theta$，其中$\theta = \frac{\pi}{5}$。右下角：$\mathbb{Z}/8\mathbb{Z}$上的$\cos \frac{2\pi jk}{8}$，其中$k = 3$。
:::

本章将四种变换一起讨论。设定是一个带有拓扑结构的群 $G$，其中每个点都有紧邻域，且 N6 的不变测度替代了 $dx$。$G$ 的波构成一个相同类型的对偶群，其上定义了 $G$ 上函数的变换。对偶性表明，对偶的对偶又回到 $G$。因此，这四种变换成对出现：圆与 $\mathbb{Z}$ 配对，直线与自身配对，$\mathbb{Z}/N\mathbb{Z}$ 与自身配对。

## 目标

学完本章后，你可以：

- 识别局部紧阿贝尔群，并计算其哈尔测度；
- 学会求出直线、圆、整数、有限群及其乘积的特征函数；
- 该群上的傅里叶变换是$L^1(G)$的格尔范德变换。
- 判断一个函数是否是正定函数，并证明博chner定理关于$\mathbb{R}^n$；
- 将对偶群的测度进行缩放，使得反演关系和普朗歇尔定理成立；
- 证明乘积空间$\mathbb{R}^n$、圆周$\mathbb{Z}$和有限群的庞特里亚金对偶性，并给出一般情形下的陈述。

## 先决条件

从G1你需要拓扑群（@def:spq-topological-group）、局部紧空间（@def:tcpt-locally-compact）和紧开拓扑（@def:fsp-compact-open）。从N6你需要Riesz定理（@thm:rmk-riesz）和Haar测度（@def:rmk-haar、@thm:rmk-haar）。从N7你需要Banach-Alaoglu定理（@thm:wtop-alaoglu）和Banach代数（@def:gelf-banach-algebra）。

本卷需要反演定理和普朗歇尔定理（@thm:fser-absolute-convergence、@thm:ltwo-riesz-fischer、@thm:ftr-inversion、@thm:plch-plancherel）以及赫尔格洛茨定理（@thm:ltwo-herglotz）。我们回顾第九章中所用的内容。
