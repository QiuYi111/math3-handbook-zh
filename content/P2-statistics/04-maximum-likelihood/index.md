---
title: 最大似然
---

兰兰种了20粒新品种水稻的种子，其中有7粒发芽。发芽率$p$是多少？实验前，发芽的种子数$X$服从二项分布，发芽概率$\binom{20}{7} p^7 (1-p)^{13}$为7。实验后，7这个数值固定，$p$未知。将同一公式视为关于$p$的函数。@fig:mle-opening画出了该函数。它在$p = 0$和$p = 1$处为0，因为在这些点上数据不可能出现；它在$p = 0.35$处达到最大值。值$0.35$是使观察结果最可能的概率。

::: figure fig:mle-opening {fig=p2-mle-opening width=1}
20次试验中7次发芽的概率$L(p) = \binom{20}{7} p^7 (1 - p)^{13}$，作为未知发芽率$p$的函数，在$\hat p = \frac{7}{20} = 0.35$处最大，最大值为$0.1844$。
:::

本章将这一思想发展为一种通用方法。似然是观测数据的概率或密度，将其视为参数的函数。最大似然估计是使似然达到最大的点。该方法无需巧妙的猜测：它适用于所有具有密度的模型，并且在简单模型中，得到的结果与常识一致。

本章后半部分说明该方法为何有效。得分与费舍尔信息衡量似然函数随参数变化的快慢。克拉美-罗下界指出，任何无偏估计量的方差都不低于信息的倒数。当样本量增大时，最大似然估计量趋近于真实值，其分布近似正态，且方差趋近于该下界。最后两节在不存在显式公式时，用牛顿法计算估计量，并给出其标准误。

## 目标

学完本章后，你可以：

- 写出一个模型的似然和似然取对数后的表达式，并用微积分或边界条件求最大似然估计；
- 利用估计量的不变性估计参数的函数；
- 计算得分与费舍尔信息，并证明信息两种形式之间的恒等式；
- 证明克拉美-罗下界，并判断无偏估计量是否达到该下界；
- 用 Kullback-Leibler 散度解释一致性，并证明吉布斯不等式；
- 陈述并证明估计量的渐近正态性，并利用它给出标准误；
- 用牛顿法和费舍尔打分法计算估计量，用 Go 实现，并识别不是全局最大值的局部最大值；
- 模型含其他参数时，求出一个参数的轮廓似然。

## 先决条件

从 P1 中，你需要掌握经典分布（@def:bernoulli、@def:binomial、@def:poisson、@def:normal-law、@def:exponential-law、@def:uniform-law、@def:gamma-law、@def:cauchy-law）。你还需要掌握 Jensen 不等式（@thm:jensen）、期望的 Cauchy-Schwarz 不等式（@thm:cauchy-schwarz-expectation）、大数定律（@thm:weak-law、@thm:strong-law）、中心极限定理（@thm:clt）以及各种收敛方式（@def:convergence-in-probability、@def:convergence-in-distribution）。从 N1 中，你需要掌握泰勒定理（@thm:taylor-lagrange）、牛顿法（@def:newton-iteration、@thm:newton-quadratic）、伽马函数（@def:gamma-function）以及积分号下求导（@lem:tech-differentiate-under）。从 N2 中，你需要掌握 Hessian 矩阵和二阶导数判别法（@def:hessian、@thm:second-derivative-test-rn）。从第3章中，你需要掌握统计模型、估计量、一致性、充分性和指数族（@def:pest-model、@def:pest-estimator、@def:pest-consistent、@thm:pest-factorization、@def:pest-exponential-family、@prop:pest-expfam-moments）。从第2章中，你需要掌握 Slutsky 定理（@thm:sdist-slutsky）和 delta 方法（@prop:sdist-delta-method）。
