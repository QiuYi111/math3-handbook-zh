---
title: 刘维尔-阿诺德定理
---

行星经过一个周期后回到原处。曲线@fig:larn-opening从不返回，但它并非毫无规律：它有两个频率，并且均匀地填满一个矩形。自由刚体的运动方式与此类似。第2章中双摆的运行则不同：两个起始条件几乎相同的运动会很快分开。差别在哪里？

::: figure fig:larn-opening {fig=c8-larn-opening width=0.95}
两个互不作用的振子在$q^1$-$q^2$平面上的运动。(a) 频率为$1$和$2$。轨道在时刻$2\pi$闭合。(b) 频率为$1$和$\sqrt2$，到时刻$80$为止。轨道永不闭合，并会靠近矩形中的每一点。
:::

本章的答案是一个计数。一个有$n$个自由度、有$n$个彼此对合的独立积分的系统，在维度为$n$的环面上运动。在适当的角坐标下，这种环面上的每条运动都是一条匀速直线。这就是刘维尔-阿诺德定理。环面上闭合曲线$n$所围的面积给出最好的动量。它们是作用变量，并把哈密顿方程化为$I' = 0$和$\varphi' = \nu(I)$。

## 目标

学完本章后，你可以：

- 判断给定函数是否构成可积系统，并找出它们依赖的区域；
- 解释为什么$n$个积分的紧致正则水平集是一个环面；
- 求$\mathbb{R}^n$的一个离散子群的基；
- 指出环面上哪些运动是周期的，哪些是稠密的，并计算它们的时间平均；
- 用笔算和计算机把作用量算作面积，把周期算作作用量的导数；
- 构造作用-角变量，并指出它们在哪些地方不存在；
- 求中心场的频率，并解释为什么开普勒问题只有一个频率。

## 先决条件

第八章需要泊松括号（@def:cano-poisson-bracket）、（@prop:cano-bracket-fields）和规范坐标（@def:cano-canonical-coordinates）。第一章需要有效势能（@def:nwtn-effective-potential）和单摆的周期（@prop:nwtn-pendulum-period）。G4部分需要正则水平集（@thm:sie-regular-level-set）、子浸没的局部截面（@thm:sie-submersion-sections）、完备场（@thm:vff-compact-complete）、可交换流（@thm:vff-commuting-flows）、李群的光滑作用（@def:lgp-smooth-action）以及庞加莱引理（@thm:drc-poincare-lemma）。第10.5节使用了N3的石-魏尔斯特拉斯定理（@thm:sw-complex）。
