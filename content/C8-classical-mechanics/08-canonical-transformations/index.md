---
title: 规范变换与泊松括号
---

振子$H = \frac12(q^2 + p^2)$在圆上运动。在@fig:cano-opening的角度$\varphi$和变量$I = \frac12(q^2 + p^2)$中，其方程为$\varphi' = 1$和$I' = 0$。无需再做求解。我们可以对变量$(q, p)$作哪些变换，使哈密顿方程对每个$H$都保持其形式？

::: figure fig:cano-opening {fig=c8-cano-opening width=0.95}
振子在两种正则坐标系中的情形。(a) 去掉原点的$q$与$p$平面。(b) 在$\varphi = \pm\pi$处剪开的、由角度$\varphi$和$I > 0$构成的圆柱面。圆周变为直线$I = \frac12, 1, \dots, \frac52$。阴影区域在两幅图中面积相同，均为$0.4$，箭头表示运动方向。
:::

答案是：恰好是那些保持辛形式$\omega = dq \wedge dp$的变换。同样的形式给出函数的乘积，即泊松括号$\{f, g\}$。它说明$f$如何沿$g$的流变化，还能从已知守恒量求出新的守恒量。最后我们构造出计算机方法，其每一步本身就是这类变换。它们能追踪行星转千圈，而能量不会漂移。

## 目标

学完本章后，你可以：

- 用矩阵、括号或形式判断一个映射是否为正则的；
- 计算泊松括号，并使用雅可比恒等式；
- 从两个已知积分出发，找出一个新的积分，并说明在什么情况下它并不新。
- 计算角动量与龙格-楞次矢量的括号。
- 将$Q$的映射提升至$T^*Q$，并找出生成提升对称性的函数；
- 求平面中区域形式的正则坐标，并叙述达布定理；
- 用辛欧拉法和Störmer-Verlet方法积分可分离系统，并说明它们保持什么、不保持什么。

## 先决条件

从第7章你需要掌握$T^*Q$（@thm:hmec-hamilton-equations，@prop:hmec-coordinates）上的哈密顿方程。本章的证明取自G4：正则形式$\omega$（@thm:dfm-symplectic-canonical）、哈密顿场及其流（@def:dfm-hamiltonian-field，@thm:dfm-hamiltonian-flow）、拉回（@def:dfm-pullback）、嘉当公式（@thm:dfm-cartan）以及场的括号（@def:vff-lie-bracket）。第8.4节使用李群的光滑作用（@def:lgp-smooth-action）。从A2你需要辛基（@thm:form-symplectic-basis），从N4你需要第一积分（@def:exu-first-integral）。从本卷第1章你需要开普勒问题和龙格-楞次矢量（@def:nwtn-runge-lenz）。
