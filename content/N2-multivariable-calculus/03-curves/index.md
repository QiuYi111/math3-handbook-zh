---
title: 曲线
---

卫星沿轨道运动，笔在纸上移动，场中的粒子在空间中运动。在每一时刻$t$，运动点都有一个位置$\boldsymbol{\gamma}(t)$，在$\mathbb{R}^2$或$\mathbb{R}^3$中。映射$t \mapsto \boldsymbol{\gamma}(t)$就是一条曲线，它的导数就是该点的速度。由速度可得路径的长度，由方向的变化可得路径弯曲的程度。@fig:cur-curve-velocity画出了一条曲线以及它在几个时刻的速度。

::: figure fig:cur-curve-velocity {fig=n2-curve-velocity width=0.7}
曲线$\boldsymbol{\gamma}(t) = (t^2, t^3 - t)$（其中$-1.4 \le t \le 1.4$），其速度$\boldsymbol{\gamma}'(t) = (2t, 3t^2 - 1)$以箭头的形式在五个时刻标出。这条曲线两次经过点$(1, 0)$，分别在$t = -1$和$t = 1$，且两次的速度不同。
:::

本章讲述定义在$\mathbb{R}^n$上的单变量函数。大部分工作是按坐标逐个进行的，借助第一章的微积分N1，第一章中的范数将各个坐标联系起来。我们将曲线的长度定义为内接多边形长度的上确界。对于具有连续导数的曲线，我们证明其长度等于速度的积分。我们用曲率来度量曲线的弯曲程度，用扭率来度量空间曲线的扭转程度。最后一节以N1作结。点$(\cos t, \sin t)$的参数$t$是其从$(1, 0)$出发的弧长，因此N1中的数值$\pi$等于单位圆的周长的一半。

## 目标

学完本章后，你可以：

- 计算参数曲线的速度、速率和切线，并判断它是否正则；
- 用速度的积分计算曲线的长度，并解释为什么用内接多边形给出的定义会得到这个积分；
- 按弧长对正则曲线重新参数化；
- 计算平面曲线和空间曲线的曲率、密切圆、Frenet标架和扭率。

## 预备知识

N1中你需要用到导数和链式法则（@def:derivative、@thm:chain-rule），反函数的导数（@thm:inverse-derivative），黎曼积分及其和（@def:riemann-integral、@thm:riemann-sums-converge），以及微积分基本定理（@thm:ftc-first、@thm:ftc-second）。最后一节用到N1中的正弦、余弦和数$\pi$（@def:sin、@def:cos、@def:pi）。

A1中你需要用到叉积（@def:cross-product）。第一章中你需要用到范数和柯西-施瓦茨不等式（@def:euclidean-norm、@eq:rn-cauchy-schwarz），第二章中你需要用到连续函数在闭区间上的一致连续性（@thm:uniform-continuity-rn）。
