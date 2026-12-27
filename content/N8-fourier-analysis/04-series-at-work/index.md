---
title: 傅里叶级数的应用：等周不等式、韦伊等分布与圆上的热方程
---

取一条长度为$2\pi$的闭合曲线，并将其铺在桌面上，形成一个圆、椭圆或正方形（@fig:fwrk-opening）。圆形所包围的面积最大。在所有给定长度的闭合曲线中，它始终是最大的，本章通过傅里叶级数，利用霍尔维茨于1902年提出的论证来证明这一点。

::: figure fig:fwrk-opening {fig=n8-fwrk-opening width=0.95}
三条长度为$2\pi$的闭曲线：半径为$1$的圆，半轴为$1.29705$和$0.64852$的椭圆，边长为$\pi/2$的正方形。它们的面积分别为$3.14159$、$2.64260$和$2.46740$，比值$4\pi A/L^2$分别为$1$、$0.84117$和$0.78540$。
:::

同样的工具也说明了$\sqrt2, 2\sqrt2, 3\sqrt2, \dots$的分数部分如何填充$[0, 1)$，以及热量如何在环中扩散。每次关于函数的问题都会转化为一个更简单的关于系数的问题。

## 目标

学完本章后，你可以：

- 证明对于平均值为$0$的函数的魏尔廷格不等式$\lVert f \rVert_2 \le \lVert f' \rVert_2$，并找出等号成立的情况；
- 用傅里叶级数证明$C^1$类曲线的等周不等式$4\pi A \le L^2$；
- 用韦伊准则判断一个序列是否模$1$均匀分布，并将其应用于$n\alpha$以及$2^n$的首位数字；
- 用傅里叶级数求解圆上的热方程，并证明解趋于初始温度；
- 使用圆上的热核作为好核，并证明最大值原理。
- 利用 de la Vallée Poussin 核，从系数块中判断导数不存在。

## 预备知识

第一章需要：系数$\hat f(n)$、规则$\widehat{f'}(n) = in \hat f(n)$（@prop:fser-derivative）以及圆上的卷积（@def:fser-convolution，@thm:fser-convolution）。第二章需要：好核（@def:fejr-good-kernel，@thm:fejr-good-kernel）、费耶尔核（@prop:fejr-fejer-formula）以及费耶尔定理（@thm:fejr-fejer）。N7或第三章需要：帕塞瓦尔恒等式（@thm:hilb-parseval，@thm:ltwo-parseval-fejer），N7还需要：三角系的完备性（@thm:hilb-trig-complete）。第4.3节用到N2中的格林定理（@prop:area-line-integral）。第4.7节用到N3中的魏尔斯特拉斯函数（@def:baire-weierstrass-function）。

如同第1章和第2章一样，圆上的函数$\mathbb{T}$具有周期$2\pi$，且$\lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |f|^2 \, d\theta$。帕塞瓦尔恒等式表示为$\lVert f \rVert_2^2 = \sum_n |\hat f(n)|^2$，适用于$f \in L^2(\mathbb{T})$。
