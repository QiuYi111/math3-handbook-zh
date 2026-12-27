---
title: 最小二乘回归
---

高个子父亲往往有高个子儿子，但最高父亲们的儿子平均比他们的父亲矮。弗朗西斯·高尔顿于1886年利用928名成年子女及其父母的身高数据发现了这一点，并称之为“向平庸回归”[@galton1886]。@fig:ols-opening展示了模拟数据中的这种效应。数据点云呈椭圆形。虚线沿着椭圆的长轴。实线即最小二乘直线更平缓：它给出每个父亲身高对应的儿子平均身高。

::: figure fig:ols-opening {fig=p2-ols-opening width=1}
150对模拟的父子身高数据（单位：厘米），相关系数为0.5。虚线SD线的斜率为$\frac{s_y}{s_x} = 1.12$。最小二乘直线的斜率为$r\frac{s_y}{s_x} = 0.59$，因此儿子平均比父亲更接近均值。
:::

A1把最小二乘直线作为线性代数问题来求：把响应向量投影到矩阵的列空间上（@prop:lsq-projection，@def:regression-line）。本章为误差添加模型。当响应是随机的时，拟合系数就是估计量。它们有均值和协方差矩阵；当误差为正态时，其分布是精确的。这些分布给出了标准误、系数的区间以及新响应的区间。

拟合的好坏取决于数据。本章中间几节说明一个点如何移动回归线，如何用杠杆值和Cook距离找出这样的点，以及为什么很高的$R^2$并不能说明问题。相关的列会使系数变得不稳定，岭回归用较小的偏差换取方差的大幅下降。交叉验证在不同大小的模型之间进行选择，一个包含杠杆值的公式使它只需一次拟合就能计算。最后一节解释为什么程序应当用QR分解而不是用正规方程来求解最小二乘问题。

## 目标

学完本章后，你可以：

- 写出用设计矩阵表示的线性回归模型，其中包括多项式项、示性列和交互项；
- 推导最小二乘估计量，并用帽子矩阵计算拟合值和残差。
- 计算估计量的均值和协方差矩阵，并证明$s^2$是无偏的。
- 证明当误差服从正态分布时，估计量是正态分布且与$s^2$相互独立，并给出系数、均值响应以及新响应的$t$区间。
- 利用残差图、杠杆值、标准化残差和Cook距离找出异常点；
- 用方差膨胀因子衡量共线性，并解释岭回归的偏差与方差。
- 通过留一交叉验证选择模型，它可以用一次拟合计算出来；
- 在Go语言中用Householder QR分解进行回归计算，并解释正规方程中的位数损失。

## 预备知识

你需要A1中的最小二乘法和正规方程（@thm:normal-equations、@thm:ata-invertible、@thm:least-squares-unique、@prop:lsq-projection）。还需要投影矩阵（@def:orthogonal-projection、@prop:orth-projection-matrix）、回归直线（@def:regression-line、@prop:regression-line）、用Householder反射进行的QR分解（@thm:least-squares-qr、@alg:householder-qr）、奇异值分解（@thm:svd）和条件数（@def:condition-number）。你需要第2章的法向量及其投影（@thm:sdist-mvn-affine、@thm:sdist-projection-chi-squared）和$t$分布（@def:sdist-t）。你需要第3章中的偏差和均方误差（@def:pest-bias、@def:pest-mse、@thm:pest-bias-variance）。你还需要P1中置信区间和标准误的概念。
