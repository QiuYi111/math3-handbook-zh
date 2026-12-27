---
title: 随机模拟
---

向单位正方形中随机投掷 1000 个点，数出落在四分之一圆盘$x^2 + y^2 < 1$内的点数。这个比例等于面积$\frac\pi4$的估计值。在@fig:darts中，1000 个点中有 799 个落在内部，$\pi$的估计值为$3.196$。这就是蒙特卡洛方法。它依赖一个通常被定理默认为已知的前提：一长串独立的均匀随机数，以及由它们得到的其他分布的样本。

::: figure fig:darts {fig=p1-darts width=1}
(a) 单位正方形内的 1000 个随机点；其中 799 个落在四分之一圆盘内。(b) 投了$n$个点后$\pi$的估计值$4 k_n / n$，其中$k_n$是落在内部的点数。中心极限定理给出的带$\pi \pm 1.96 \sqrt{\pi (4 - \pi) / n}$按$1 / \sqrt n$的速度变窄，虚线是$\pi$。
:::

本章介绍如何在计算机上生成随机数，将它们转化为其他分布的样本，并为蒙特卡洛估计结果添加误差条。每种方法在`examples/P1/sampling`中均有 Go 语言实现及测试程序，测试程序会输出文中引用的数值。

## 目标

学完本章后，你可以：

- 解释什么是伪随机生成器，求一个小型线性同余生成器的周期，并用 Go 的生成器配合固定种子；
- 用逆变换在直线上对分布进行抽样，并证明该方法正确；
- 用查表法或别名法对有限分布进行抽样，并构建别名表；
- 设计拒绝采样器，求其最佳常数，并证明其输出服从正确的分布；
- 使用 Box-Muller 变换和极坐标法生成标准正态样本，并由此生成相关正态样本对；
- 用蒙特卡洛方法并给出置信区间来计算估计值，选择样本量，并用对偶抽样和控制变量减小方差；
- 运行 Metropolis 算法，证明目标分布是平稳分布，并用批均值给出可靠的误差范围；
- 用卡方统计量和柯尔莫哥洛夫-斯米尔诺夫距离测试采样器，阅读分位数-分位数图，并识别出劣质的随机数生成器。

## 预备知识

你需要第 3 章的分布函数、密度和分位数函数（@def:distribution-function, @def:density, @def:quantile-function, @thm:quantile-transform）。你需要第 4 章的期望和方差（@thm:linearity-expectation, @def:variance）。你需要第 5 章的二项分布和几何分布（@thm:binomial-mean-variance, @def:geometric）。你需要第 6 章的均匀分布、指数分布、正态分布、贝塔分布和卡方分布（@def:uniform-law, @def:exponential-law, @def:normal-law, @def:beta-law, @def:cl-chi-squared）。你需要第 7 章的独立性以及二元正态分布（@def:independent-random-variables, @def:bivariate-normal）。

你需要第 10 章的强大数定律（@thm:strong-law），以及第 11 章的中心极限定理和置信区间（@thm:clt, @def:confidence-interval）。@sec:sim-metropolis用到第 12 章的收敛定理、马尔可夫链的遍历定理和细致平衡条件（@thm:markov-convergence, @thm:markov-ergodic, @prop:detailed-balance-stationary）。只有@sec:sim-normal用到第 7 章（@thm:jd-change-of-variables）中的平面变量替换。它的证明基于 N2 第 11 章，该节说明了定理的内容。
