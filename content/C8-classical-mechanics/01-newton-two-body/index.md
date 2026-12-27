---
title: 牛顿方程与两体问题
---

为什么行星沿椭圆轨道运行，且太阳位于椭圆的一个焦点上？把物体放在距中心$1$处，中心以力$1/r^2$吸引它，并给它一个横向速度$1.2$。计算机逐步追踪运动，这些步点落在椭圆上，如@fig:nwtn-opening所示。本章将证明它们必然如此。

::: figure fig:nwtn-opening {fig=c8-nwtn-opening width=0.8}
本章的运行轨道。单位质量从$\mathbf{x}_0 = (1, 0)$出发，初速度为$\mathbf{v}_0 = (0, 1.2)$，在场$-\mathbf{x}/\lvert \mathbf{x} \rvert^3$中运动。这些点是龙格-库塔方法的步点。曲线是焦点$F$位于中心的椭圆$r = 1.44/(1 + 0.44 \cos\theta)$。这些点落在曲线上的误差为$10^{-6}$。
:::

牛顿方程是一组二阶微分方程，N4 保证每个初始状态有唯一的运动。在中心场中，角动量使运动保持在一个平面内，能量把它约化为一个自由度。两个物体的运动等价于一个物体绕固定中心的运动。对于力$1/r^2$，龙格-伦茨矢量无需积分就能给出轨道。

## 目标

学完本章后，你可以：

- 描述惯性系和伽利略群，并说明伽利略不变性对力的规律有什么要求；
- 写出质点系的牛顿方程，并证明线动量、角动量和总能量的守恒；
- 求一个自由度运动的周期，例如单摆的周期；
- 利用有效势，将中心场中的运动约化到平面并约化为一个自由度；
- 用约化质量将两体问题约化为中心问题；
- 用比内方程和龙格-伦茨矢量求解开普勒问题，并证明开普勒三定律。
- 由位置和速度计算轨道根数，由开普勒方程计算给定时刻的位置。

## 预备知识

从N4你需要皮卡-林德勒夫定理（@thm:exu-picard-lindelof）、自治系统的流（@def:exu-flow）和首次积分（@def:exu-first-integral）。你还需要方法@alg:foe-rk4。从N4第11章你需要平面上的保守系统（@def:phpl-conservative）、能量积分（@thm:phpl-energy）和闭合轨道的周期（@prop:phpl-period）。从N2你需要质心（@def:centre-of-mass）和保守场（@def:conservative-field、@thm:conservative-iff-path-independent）。从A1你需要叉积及其运算规则（@def:cross-product、@prop:cross-rules）。从S24你需要圆锥曲线的离心率和极坐标方程（@thm:fdx-eccentricity、@thm:plr-conic）。
