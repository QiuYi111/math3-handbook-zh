---
title: 椭圆函数
---

函数$\sin z$和$e^{z}$沿一个方向重复自身：$e^{z + 2\pi i} = e^z$。非常数的整函数不可能沿两个独立方向重复自身，因为它会在一个平行四边形上有界，从而在整个$\mathbb{C}$上有界。亚纯函数则可以。@fig:ell-opening显示了函数沿其$m \omega_1 + n \omega_2$重复自身的点阵，以及一个包含其全部值的网格单元。

::: figure fig:ell-opening {fig=n5-ell-opening width=0.6}
一个晶格$\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$，带有基本平行四边形$P$（阴影部分）及其由晶格点平移得到的一些像。一个椭圆函数在$z$和每个点$z + \omega$、$\omega \in \Lambda$处取相同的值。
:::

这类函数称为椭圆函数，因为它们最初作为椭圆弧长积分的反函数出现。单摆的弧、椭圆的弧长以及三次曲线上的群运算，都出自同一个函数，即魏尔斯特拉斯函数$\wp$。

## 目标

学完本章后，你可以：

- 陈述并应用椭圆函数的利奥维尔定理：无极点意味着函数为常数，所有留数之和为$0$，零点与极点的个数相等。
- 用格点和定义$\wp$，求其洛朗级数，并推导其微分方程；
- 解释为何$z \mapsto (\wp(z), \wp'(z))$将环面映到一条三次曲线上，并在该曲线上做点的加法；
- 利用算术-几何平均值计算完全椭圆积分及单摆的周期。
- 在缩放意义下，按模群及$j$不变量描述格。

## 先决条件

本章使用了刘维尔定理（@thm:cif-liouville）、洛朗级数与极点（@thm:laur-laurent、@def:laur-pole、@def:laur-meromorphic）、留数定理（@thm:res-residue-theorem）以及辐角原理（@thm:argp-argument-principle）。上半平面的莫比乌斯变换来自第9章（@def:conf-mobius）。
