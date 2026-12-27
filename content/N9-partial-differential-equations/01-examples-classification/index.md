---
title: 例子与分类
---

一根细金属杆位于区间$[0, \pi]$上，两端温度保持为$0$。要想知道以后某一时刻的温度，现在必须知道什么？@fig:pcl-opening展示了三根初始温度不同的杆。三根杆的热传导方程都相同，但仅凭方程无法确定以后某一时刻的温度。

::: figure fig:pcl-opening {fig=n9-pcl-opening width=0.95}
一根杆的三个温度，两端温度保持为$0$。（a）在$t = 0$时：$\sin x$、$\sin x + \frac12 \sin 3x$和$\sin x - \frac12 \sin 2x$。（b）同一根杆在$t = 0.4$时，满足$u_t = u_{xx}$。$\sin 3x$那部分几乎消失，$\sin 2x$那部分很小。
:::

偏微分方程是关于一个多变量函数及其偏导数的方程。对于一个阶数为$m$的常微分方程，某一点上的函数值和$m - 1$阶导数值可唯一确定一个解。对于偏微分方程，所需的数据取决于方程本身：这些数据可以给出在整个边界上，或在某一时刻，或同时给出。若数据错误，小误差可能无界增长。

本章按最高阶导数的代数性质，对本卷的方程进行分类。对每一类，它提出这样的问题：给定哪些数据，恰好得到一个解，并且数据变化很小时，解的变化也很小。

## 目标

学完本章后，你可以：

- 求方程的阶数及其类。
- 由守恒定律导出传输方程、热传导方程、波动方程和拉普拉斯方程；
- 判定二阶方程的类型，并在两个变量下化为标准形式；
- 计算主符号及其特征曲面；
- 证明拉普拉斯方程的柯西问题不是良定的；
- 对线性系统证明柯西-科瓦列夫斯卡娅定理，并给出该证明所保证的时间区间。
- 解释：对于解析数据，热方程的形式幂级数解为什么可能发散。

## 预备知识

来自 N2 的，需要 Schwarz 定理（@thm:schwarz）、链式法则（@thm:chain-rule-rn）、反函数定理（@thm:inverse-function）和散度定理（@thm:gauss-general）。来自 N4 的，需要常微分方程的存在定理以及解对初值的光滑依赖（@thm:exu-picard-lindelof、@cor:dep-ck）。来自 N5 的，需要柯西估计和全纯函数级数（@thm:cif-estimates、@cor:cif-series）。第 1.4 节用到谱定理和 Sylvester 惯性定理（@thm:spectral-real、@thm:form-sylvester）。第 1.5 节用到 N8 中圆上的热方程（@thm:fwrk-heat），有一个习题用到 N5 的反射原理（@thm:harm-schwarz-reflection）。

下标表示偏导数：$u_t = \partial u/\partial t$，$u_{xy} = \partial^2 u / \partial y \, \partial x$。对于$x \in \mathbb{R}^n$，梯度$\nabla u$和拉普拉斯算子$\Delta u = \sum_j u_{x_j x_j}$只对空间变量求导。$U$是$\mathbb{R}^n$中的开集。
