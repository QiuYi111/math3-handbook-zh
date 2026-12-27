---
title: 除子与线丛
---

一个多项式由其零点及其重数确定，至多差一个常数因子。紧黎曼面上的亚纯函数也是如此，只要也列出极点。把各点及其整数系数列出来，就是该函数的除子。@fig:divl-opening展示了亏格为$2$的曲面上两个函数$x$和$y$的情形。并非每个零点数与极点数相等的列表都来自某个函数。本章研究哪些列表来自函数，最多有给定极点的函数有多少个，以及这些函数如何把曲面映射到射影空间。

::: figure fig:divl-opening {fig=g6-divl-opening width=1}
曲面$y^2 = x^5 - 1$。绕虚线轴转半圈是映射$(x, y) \mapsto (x, -y)$。它固定六个点：点$\infty$，以及满足$y = 0$的五个点$Q_0, \dots, Q_4$。（a）函数$x$在前侧的$P_+$处有单零点，在后侧的$P_-$处有单零点（空心点），并在$\infty$处有二阶极点。（b）函数$y$在五个点$Q_k$处有单零点，并在$\infty$处有$5$阶极点。$\infty$处的数字是该点的阶数。
:::

第5.1节汇集例子。第5.2节定义除子、除子的次数及其类，并求出球面和环面上的类。第5.3节研究由极点受$D$限制的函数构成的向量空间$L(D)$。第5.4节和第5.5节给出另一种观点：除子是线丛截面的除子，而线丛的次数是曲率的积分。第5.6节以$L(D)$的一组基作为齐次坐标，在射影空间中描出该曲面。第5.7节联系到层。

## 目标

学完本章后，你可以：

- 计算函数或微分在$\mathbb{P}^1$、环面以及$y^2 = h(x)$上的除子，包括手算和使用 Go 程序包`divisors`；
- 判断$\mathbb{P}^1$上或$\mathbb{C}/\Lambda$上的两个除子何时线性等价；
- 在这些例子中求出$L(D)$的一组基，并在每个紧致曲面上证明$\dim L(D)$以$D$的次数为上界；
- 写出线丛$O(D)$的过渡函数，并在它的截面与$L(D)$中的函数之间互相转换；
- 由埃尔米特度量计算线丛的次数；
- 求线性系的基点及其在射影空间中的映射，并证明$(\wp : \wp' : 1)$将环面嵌入为一条三次曲线。

## 预备知识

第一章需要：亚纯函数的阶（@eq:rsurf-order）、恒等定理（@prop:rsurf-identity）、@thm:rsurf-compact-constant、$\mathbb{P}^1$上的有理函数（@prop:rsurf-sphere-functions）、射影平面曲线（@thm:rsurf-projective-curve），以及带有@eq:rsurf-second-chart的曲面$y^2 = x^5 - 1$。第二章需要：全纯映射的次数（@thm:brc-degree，@cor:brc-simple-pole）。第三章需要：微分及其阶（@def:sdf-meromorphic-differential，@def:sdf-order，@prop:sdf-quotient）、微分的次数（@thm:sdf-degree）、算子$\partial$和$\bar{\partial}$（@def:sdf-dolbeault）以及留数（@def:sdf-residue）。第四章需要一个定理：紧黎曼曲面上存在非常值的亚纯函数（@thm:hodg-functions-exist）。N5需要：$\wp$函数、它的微分方程（@thm:ell-differential-equation），以及关于椭圆函数零点和极点的定理（@thm:ell-zeros-poles，@thm:ell-abel）。G4需要：向量丛和过渡函数（@def:vbd-vector-bundle，@def:vbd-transition，@thm:vbd-cocycle）以及斯托克斯定理（@thm:stk-stokes）。
