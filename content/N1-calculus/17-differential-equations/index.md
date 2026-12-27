---
title: 初识微分方程
---

一杯热茶比一杯温茶冷却得更快。细菌种群在数量较大时增长得更快。在这两种情况下，自然规律并不直接给出数量本身，而是给出数量的变化率，并把该变化率用数量表示出来。这种联系未知函数与其导数的方程，称为微分方程。@fig:ode-direction-field展示了这类方程的图像形式：它在每个点定出一个斜率，而解就是沿着这些斜率前进的曲线。

::: figure fig:ode-direction-field {fig=n1-direction-field width=0.8}
$y' = y - x$的方向场：在网格的每个点$(x, y)$，画一条斜率为$y - x$的短线段。这些曲线是$y = x + 1 + Ce^x$的解，其中$C = -1, -\tfrac12, -0.1, 0, 0.1, \tfrac12$。直线$y = x + 1$（即$C = 0$的解）把无界上升的解与无界下降的解分开。
:::

本章运用前几卷中的工具处理一类新问题。方程$y' = ky$的全部解恰好是$Ce^{kx}$，这一个事实就能覆盖增长、衰减和利息问题。有两类一阶方程有求根公式：一类是可分离变量的方程，例如种群的逻辑斯蒂方程；另一类是线性方程，它们可以用积分因子求解。弹簧的方程$y'' + y = 0$的全部解恰好是$a \cos x + b \sin x$。这给出了正弦和余弦的一种新描述。然后是本卷的主要定理：如果右端满足利普希茨条件，那么初值问题在一个短区间上有且只有一个解。证明把解构造为皮卡迭代的极限，用到第14章的一致收敛。本章最后介绍欧拉法，它用小步长沿着斜率前进。我们证明它的误差不超过一个常数乘以步长，并用 Go 程序实现欧拉法和海恩法。

## 目标

学完本章后，你可以：

- 绘制方程 $y' = f(x, y)$的方向场，并从中读出其解的形状；
- 求解$y' = ky$、可分离变量的方程以及一阶线性方程，并把它们用于增长、衰减、冷却和逻辑斯蒂模型；
- 证明$a \cos x + b \sin x$都是$y'' + y = 0$的解；
- 叙述并证明皮卡－林德勒夫定理和格隆瓦尔不等式，并给出一个有多于一个解的方程；
- 使用欧拉法和海恩法计算解，并对欧拉法的误差进行估计。

## 预备知识

你需要第7章的导数及其法则，包括链式法则（@thm:chain-rule）和反函数的导数（@thm:inverse-derivative）。从第8章，你需要：导数在区间上为零的函数是常数（@prop:zero-derivative-constant），导数的符号（@prop:derivative-sign-monotone），以及利普希茨界（@prop:mvt-lipschitz）。你需要连续函数的积分（@thm:continuous-integrable，@thm:integral-properties）和微积分基本定理（@thm:ftc-first，@thm:ftc-second）。对于主要定理，你需要第14章的一致收敛（@thm:uniform-limit-continuous，@thm:uniform-limit-integral，@thm:weierstrass-m-test）。欧拉法的误差由泰勒定理（@thm:taylor-lagrange）给出。从第16章，你需要$\exp$、$\ln$、$\sin$和$\cos$及其导数（@thm:exp-derivative，@def:log，@thm:sin-cos-derivatives）。
