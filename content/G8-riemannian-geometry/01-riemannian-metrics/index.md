---
title: 黎曼度量
---

取一个正方形，把它的对边粘合起来。得到的是一个环面，它在每一点附近都像平面：其上的小三角形内角和为$\pi$。环上的曲面也是一个环面，但它的高斯曲率$K$有正有负（@fig:rmet-opening）。两者微分同胚，但不存在保持所有长度的映射。所以长度是光滑流形上的额外结构，即黎曼度量。

::: figure fig:rmet-opening {fig=g8-rmet-opening width=0.95}
环面上的两个度量。（a）旋转曲面，半径为$2$和$0.8$。它的曲率从外圆上的$K = 0.4464$变到内圆上的$K = -1.0417$。（b）边长为$2\pi$的正方形粘合对边，每一点处$K = 0$。其上的闭曲线斜率为$2$。
:::

G4 定义了黎曼度量、曲线的长度和两点间的距离。本章通过乘积、扭曲乘积以及按等距变换群取商来给出例子。

## 目标

学完本章后，你可以：

- 在坐标卡中、在正交标架中写出度量；
- 判断旋转对称度量$dr^2 + f(r)^2 d\theta^2$在$r = 0$处是否光滑；
- 沿着一个纤维是等距变换轨道的淹没，把度量推下去；
- 在射影空间、透镜空间和环面上定义度量，并判断两个平直环面何时等距；
- 在三个双曲空间模型之间进行转换；
- 识别齐次与各向同性的流形，并在紧致李群上构造双不变度量；
- 计算体积（不依赖定向），以及网格上的距离。

## 先决条件

从 G4 部分需要黎曼度量、长度、距离和等距（@def:tlie-riemannian-metric、@def:tlie-length、@def:tlie-riemannian-distance、@def:tlie-isometry），浸没映射（@def:sie-submersion），形式的积分（@def:stk-integral），以及李群及其作用（@def:lgp-lie-group、@def:lgp-smooth-action）。从 G5 部分需要覆叠映射以及由它们产生的作用（@def:covr-covering、@def:covr-action）。从 G3 部分需要高斯曲率和双曲平面（@thm:egr-theorema-egregium、@def:ccs-hyperbolic-plane）。

在本卷中，$M$是一个没有边界的维数为$n \ge 1$的连通光滑流形，除非另有说明，$g$是其上的黎曼度量。我们记作$\langle X, Y \rangle = g(X, Y)$和$|X| = \sqrt{\langle X, X \rangle}$。在$\mathbb{R}^{n+1}$中，以$0$为中心、半径为$r$的球面是$S^n(r)$，带有其诱导的度量，且$S^n = S^n(1)$。函数$F$在点$p$处的微分是$dF_p$，或简写为$dF$，若该点明确则可省略。
