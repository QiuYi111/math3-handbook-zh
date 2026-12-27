---
title: 线积分与向量场
---

一艘船沿着弯曲的路线渡河，河水推着它。船顺流时，水流帮忙；逆流时，水流阻碍。为了求总的作用，把路线分成许多小段，每段的长度乘以水流沿该方向的分量，再加起来。取极限后，这个和就是线积分：向量场沿曲线的积分。在@fig:li-work-along-curve中，场向右上方推，曲线是一条正弦曲线。在实线部分，场推动运动；在虚线部分，场阻碍运动。

::: figure fig:li-work-along-curve {fig=n2-work-along-curve width=1}
场$\mathbf{F}(x, y) = (y + 0.4, \, 0.6)$（灰色箭头）和曲线$\boldsymbol{\gamma}(t) = (t, \sin t)$，其中$0 \le t \le 2\pi$。在五个点上，速度$\boldsymbol{\gamma}'(t)$（黑色）和场$\mathbf{F}(\boldsymbol{\gamma}(t))$（彩色）都从曲线上的这个点出发。当两者夹角小于直角时，$\mathbf{F} \cdot \boldsymbol{\gamma}' > 0$，曲线画成实线。在虚线部分，$\mathbf{F} \cdot \boldsymbol{\gamma}' < 0$。线积分$\int_0^{2\pi} \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$等于$0.8\pi$。
:::

线积分给出了力沿曲线所做的功、流体沿闭合曲线的流动，以及势函数在两点之间的变化。我们定义向量场及其线积分，并证明线积分不依赖参数化。接着我们介绍本章最有用的结论——梯度定理：如果场是函数$f$的梯度，那么对连接两点的任意曲线，线积分都是$f(\text{end}) - f(\text{start})$。这类场称为保守场。我们给出一个检验方法$\partial P / \partial y = \partial Q / \partial x$，并证明它在凸集和星形集上充分可用。最后，角度场$(-y, x) / (x^2 + y^2)$在去掉原点的平面上通过了这个检验，但它在那个区域不是梯度场。它的线积分计算闭合曲线绕原点的圈数。这个绕数在练习题中用于证明代数基本定理。

## 目标

学完本章后，你可以：

- 绘制平面内的向量场，并在简单情况下求其流线。
- 计算函数关于弧长的线积分，以及向量场沿分段光滑曲线的线积分；
- 解释为什么线积分在重新参数化后不变，而在改变方向时变号；
- 陈述并证明梯度定理，并用它来计算功，而不需要参数化；
- 判断一个场是否为保守场，求出势函数，并在星形集上证明检验条件$\partial P / \partial y = \partial Q / \partial x$；
- 计算闭曲线绕一点的绕数，并解释为什么角度场是闭的但不是梯度场。

## 预备知识

第三章你需要参数化曲线、曲线的速度、重新参数化和弧长（@def:parametrized-curve，@def:cur-velocity，@def:reparametrization，@thm:arc-length-integral）。第四章你需要偏导数、梯度和$C^1$类（@def:partial-derivative，@def:gradient，@def:class-c1-rn），第五章你需要链式法则（@thm:chain-rule-rn），第六章你需要施瓦茨关于混合偏导数的定理（@thm:schwarz）。第二章你需要开集、路径连通集和凸集（@def:open-set，@def:path-connected），以及海涅-康托尔关于一致连续性的定理（@thm:uniform-continuity-rn）。N1 你需要微积分基本定理的两种形式（@thm:ftc-first，@thm:ftc-second）和换元法则（@thm:substitution）。
