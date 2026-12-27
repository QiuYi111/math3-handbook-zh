---
title: 曲面上的微分形式
---

函数可在曲面上的点处取值，微分$f(z) \, dz$可沿曲面上的路径积分。在紧黎曼面上，全纯函数都是常数，但可能存在非$0$的全纯微分。@fig:sdf-opening给出了第一个例子，即环面上的$dz$。沿环面的闭路对它积分，可恢复出格。本章通过零点、极点、留数和积分来研究微分。黎曼-罗赫定理和阿贝尔-雅可比定理都以这些内容为基础。

::: figure fig:sdf-opening {fig=g6-sdf-opening width=0.9}
环面上的微分$dz$。每个箭头表示切向量$v$，满足$dz(v) = 1$，可相差同一比例因子。(a) 在格的一个平行四边形中，所有箭头都相同，因此沿粘合边也相符。(b) 在环面上，它们构成一个无零点的切向量场。空间中的环面会改变长度，所以那里箭头看起来不一样。
:::

第3.1节在坐标图中计算四个微分，第3.2节和第3.3节给出一般定义和更多例子。第3.4节至第3.6节计算零点和极点，沿闭路积分，并证明留数定理。第3.7节定义星算子和$1$-形式的内积，第4章需要用到它。

## 目标

学完本章后，你可以：

- 把一个$1$-形式分解成两种类型，并在坐标图中计算$\partial$和$\bar{\partial}$；
- 更换微分的坐标图，求其零点、极点和留数，也包括$\infty$上各点处的零点、极点和留数；
- 在$y^2 = h(x)$上写出$g$个线性无关的全纯微分，并在亏格为$g$的光滑平面曲线上写出这些微分；
- 说明周期为何只依赖于同调类，并用算术-几何平均和 Go 语言包`periods`计算周期；
- 使用留数定理排除具有给定极点的函数；
- 计算$\star \omega$和$\| \omega \|^2$，并在紧致曲面上证明$\dim \Omega(X) \leq g$。

## 预备知识

第一章：坐标图与阶（@def:rsurf-complex-chart、@eq:rsurf-order）、恒等定理（@prop:rsurf-identity）、@thm:rsurf-compact-constant、平面曲线（@thm:rsurf-affine-curve、@thm:rsurf-projective-curve），以及曲面$y^2 = x^5 - 1$与@eq:rsurf-second-chart。第二章：全纯映射的重数和次数（@def:brc-multiplicity、@thm:brc-degree）、Riemann-Hurwitz 公式（@thm:brc-riemann-hurwitz），以及$y^2 = h(x)$和光滑平面曲线的亏格（@prop:brc-hyperelliptic-genus、@prop:brc-plane-curve-genus）。G4：微分形式、外微分（@def:dfm-k-form、@def:dfm-exterior-derivative）、Stokes 定理（@thm:stk-stokes）和 de Rham 定理（@thm:drc-de-rham）。G5：$H_1$和 Hurewicz 定理（@thm:shom-hurewicz）。N5：Wirtinger 导数（@def:hol-wirtinger）、留数（@def:res-residue、@thm:res-residue-theorem）和算术-几何平均（@def:ell-agm、@thm:ell-agm-period）。A2：Hodge 星算子（@def:wedge-hodge-star）。
