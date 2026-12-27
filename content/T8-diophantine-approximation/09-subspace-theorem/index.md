---
title: 施密特子空间定理
---

罗特定理对整数点处两个线性型的乘积给出界。施密特子空间定理对$n$个变量中$n$个线性型的乘积给出界：乘积小于$\lvert x\rvert^{-\delta}$的点都落在有限多个真子空间内。由此可得到代数数同时逼近的最佳指数、范数方程的有限性，以及具有重复数字块的数的超越性。@fig:dsub-planes给出了一个例子：几乎所有较小的值都落在三个平面内。

::: figure fig:dsub-planes {fig=t8-dsub-planes width=0.85}
$24$个整数点 $u = (x, y, z)$满足 $\lvert u\rvert = \max(\lvert x\rvert, \lvert y\rvert, \lvert z\rvert) \leq 60$和 $\lvert u\rvert\,\lvert L_1L_2L_3(u)\rvert < 1$，对应三种形式 $x + \sqrt2\,y + \sqrt3\,z$、$x + \sqrt2\,y - \sqrt3\,z$和$x - \sqrt2\,y - \sqrt3\,z$。其中二十个点位于平面$x = 0$、$y = 0$和$z = 0$内，这些平面以灰色绘制。其余四个点位于两条直线上，以虚线绘制。
:::

我们证明$n = 3$的定理，所用凸体随参数$Q$变化，并用到罗特关于变量分块的多项式以及关于超平面的罗特引理。对于$n \geq 4$以及有限多个位，我们陈述该定理。

## 目标

学完本章后，你可以：

- 将定理化为参数形式，并计算各物体的极小值；
- 计算有理超平面的高度；
- 跟随$n = 3$的证明，选择正确的选项并排成正确顺序。
- 运用该定理处理逼近、范数方程和数字展开。

## 先决条件

第一章：连续极小值（@def:dgeo-successive-minima）、闵可夫斯基第二定理（@thm:dgeo-second-theorem）和极体（@prop:dgeo-polar）。第五章：数域中的西格尔引理（@cor:dgsc-siegel-number-field）和刘维尔不等式（@lem:dgsc-liouville）。第七章：核的格（@prop:dsie-kernel-lattice）。第八章：罗特定理（@thm:drot-roth）和罗特引理（@thm:drot-roth-lemma）。
