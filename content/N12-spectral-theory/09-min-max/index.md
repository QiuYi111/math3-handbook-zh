---
title: 极小极大原理
---

$-\frac{d^2}{dx^2} + x^4$的最小特征值是$1.0603620905$，目前没有已知公式。形式域中任一函数$u$都给出上界$q(u)/\lVert u \rVert^2$，而最好的高斯函数给出$1.0817$（@fig:mmax-opening）。本章把这些猜测变成定理：本质谱以下每个特征值的上界、下界，以及按形式排序的算子之间的比较。

::: figure fig:mmax-opening {fig=n12-mmax-opening width=0.95}
(a) 高斯函数$e^{-ax^2/2}$关于$-\frac{d^2}{dx^2} + x^4$的瑞利商$E(a) = \frac{a}{2} + \frac{3}{4a^2}$（对$a$而言）；其最小值$\frac34 \cdot 3^{1/3}$在$a = 3^{1/3}$处，比真值$1.0604$（虚线）高。(b) 氢原子情形类似，为$\frac{3a}{2} - 2\sqrt{a/\pi}$；其最小值$-\frac{2}{3\pi}$比基态能量$-\frac14$（虚线）高。
:::

## 目标

学完本章后，你可以：

- 陈述并证明从下方有界的自伴算子的极小极大原理，并结合形式核使用它；
- 比较有序形式和嵌套区域的特征值，并用格拉兹曼引理计数特征值；
- 用狄利克雷夹逼和诺伊曼夹逼来界定区域的计数函数；
- 用瑞利–里茨法计算上界，用坦普尔不等式计算下界；
- 判断一个势能是否存在束缚态，以及有多少个。

## 先决条件

第四至第七章：谱定理（@thm:spub-spectral，@prop:spub-integral）和闭形式的表示定理（@thm:qfrm-representation）。还有盒子的狄利克雷与诺伊曼拉普拉斯算子（@def:qfrm-dirichlet-laplacian，@ex:qfrm-box，@prop:qfrm-neumann-box），KLMN 定理与哈代不等式（@thm:krel-klmn，@thm:krel-hardy）。第八章：本质谱（@def:essp-essential，@prop:essp-characterization，@thm:essp-schrodinger）。N7：紧算子的极小极大原理（@thm:cst-min-max）。N8：$e^{-|x|}$的变换（@ex:ftr-four）和普朗歇尔定理（@thm:plch-plancherel）。

沿用第八章的约定：$\langle x, y \rangle$对$y$线性，$E$和$\mu_x$分别是$A$和$x$的谱测度，$H_0 = -\Delta$是乘子$4\pi^2 |\xi|^2$。当$A$从下方有界时，$q$是它的闭形式，$Q(A)$是它的形式域（@thm:qfrm-representation）。
