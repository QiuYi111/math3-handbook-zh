---
title: 伊藤公式
---

普通微积分的链式法则在布朗路径上失效。对于$C^2$中的函数$f$，过程$f(B_t)$不等于$f(B_0) + \int_0^t f'(B_s) \, dB_s$：它多出一项$\frac12 \int_0^t f''(B_s) \, ds$，因为$B$的平方增量累加起来等于经过的时间，而不是$0$。当$f(x) = x^2$时，这正是第二章的恒等式$B_t^2 = 2 \int_0^t B \, dB + t$；而@fig:itof-taylor显示了$f(x) = e^x$沿一条路径的缺口。伊藤公式对$C^2$中的每个函数和任意维数的每个连续半鞅给出这一额外项。它是全书的计算法则。

::: figure fig:itof-taylor {fig=p6-itof-taylor width=0.95}
(a)@ex:itof-exp的路径。(b)$e^{B_t} - 1$的变化（实线），链式法则的预测$\int_0^t e^{B} \, dB$（虚线），以及预测加上$\frac12 \int_0^t e^{B} \, ds$（点线，几乎被实线盖住），它跟随实线。实线与虚线之间的差距按$\frac12 \int_0^t e^{B_s} \, ds$增长。
:::

本章先由划分上的和证明乘积法则（第3.2节）。多项式的情形用归纳法推出，$C^2$中的每个函数则用逼近得到（第3.3节）。时间在第3.4节引入，把布朗运动与热方程、调和函数联系起来。第3.5节用随机指数解线性方程$Z = 1 + \int Z \, dX$。第3.6节把$\mathbb{R}^d$中布朗运动到$0$的距离写成一个方程的解，第3.7节则完全不用密度，计算布朗运动的矩。

## 目标

学完本章后，你可以：

- 计算两个连续半鞅乘积的微分；
- 应用伊藤公式于多个变量，参考表格 $dB^i \, dB^j = \delta_{ij} \, dt$；
- 决定何时$f(t, B_t)$是局部鞅，并求出时空多项式；
- 解$Z = 1 + \int Z \, dX$，并判断解在什么情况下是鞅；
- 推导贝塞尔过程的方程，并证明点对$d \ge 2$是极性的；
- 由均值所满足的方程计算$B_t$的矩及其指数矩。

## 先决条件

第一章：局部鞅与上鞅性质（@def:qvs-local-martingale、@prop:qvs-supermartingale），严格局部鞅（@def:qvs-strict）与@ex:qvs-inverse-norm，有限变差的局部鞅（@thm:qvs-fv-constant），协变（@def:qvs-covariation）与半鞅的括号（@thm:qvs-semimartingale-bracket）。第二章：关于半鞅的积分（@def:itoi-semimartingale-integral）、积分法则（@prop:itoi-stopping）、控制收敛（@thm:itoi-dominated）、左和（@prop:itoi-riemann）与平方法则（@eq:itoi-square）。P4：布朗运动$\mathbb{R}^d$（@def:bmc-brownian-rd）、Dynkin 公式（@thm:ctm-dynkin）与布朗运动的回归性（@prop:ctm-recurrence）。N3：Landau 核（@lem:sw-landau-kernel）。

滤子$(\mathcal{F}_t)$满足通常条件（@def:ctm-usual-conditions）；$B$是$(\mathcal{F}_t)$维布朗运动，取值在$\mathbb{R}$或$\mathbb{R}^d$中，分量为$B^1, \dots, B^d$。半鞅是连续的；$X = X_0 + M + A$是@def:qvs-semimartingale的分解。对$\mathbb{R}^d$的开集上的函数$f$，$\partial_i f$和$\partial_{ij} f$是它的一阶和二阶偏导数，$\nabla f$是梯度，$\Delta f = \sum_i \partial_{ii} f$是拉普拉斯算子。
