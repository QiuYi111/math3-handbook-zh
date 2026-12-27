---
title: 测试题答案
---

## 你准备好了吗？

这些是书中开头@sec:g3-are-you-ready的答案。每个答案后的括号注明了教授该技能的 N2、A1 或 A2 的章节。如果你答错了某道题，请阅读对应章节，然后再做一遍该题。

1. 速度是$\boldsymbol{\gamma}'(t) = (e^t(\cos t - \sin t), e^t(\sin t + \cos t), e^t)$。前两个分量的平方和为$2e^{2t}$，所以$\lVert \boldsymbol{\gamma}'(t) \rVert^2 = 3e^{2t}$，速率为$\sqrt{3}\, e^t$。长度是$\int_0^1 \sqrt{3}\, e^t \, dt = \sqrt{3}(e - 1)$。（N2，3.2节）
2. 速度是$\lVert (-\sin t, \cos t, 1) \rVert = \sqrt{2}$，所以$s = \sqrt{2}\, t$，且$\boldsymbol{\beta}(s) = (\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), s/\sqrt{2})$。于是$\boldsymbol{\beta}''(s) = -\tfrac{1}{2}(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0)$，所以$\kappa = 1/2$，且$\mathbf{N} = -(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0)$。副法向量是$\mathbf{B} = \mathbf{T} \times \mathbf{N} = \tfrac{1}{\sqrt{2}}(\sin(s/\sqrt{2}), -\cos(s/\sqrt{2}), 1)$，且$\mathbf{B}' = \tfrac{1}{2}(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0) = -\tfrac{1}{2}\mathbf{N}$。按 N2 中的符号约定，$\mathbf{B}' = -\tau\mathbf{N}$，所以$\tau = 1/2$。（N2，3.3至3.5节）
3. $\mathbf{T}' = \kappa\mathbf{N}$，$\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$，$\mathbf{B}' = -\tau\mathbf{N}$。第三个方程说明$\mathbf{B}'$是$\mathbf{N}$的倍数。要从标架看出这一点，对$\mathbf{B} \cdot \mathbf{B} = 1$求导得$\mathbf{B}' \cdot \mathbf{B} = 0$，再对$\mathbf{B} \cdot \mathbf{T} = 0$求导得$\mathbf{B}' \cdot \mathbf{T} = -\mathbf{B} \cdot \kappa\mathbf{N} = 0$。因此$\mathbf{B}'$没有沿$\mathbf{T}$或$\mathbf{B}$的分量。（N2，3.5节）
4. 在$(1, 1)$处有$h_x = 2x = 2$和$h_y = -2y = -2$，且$h(1, 1) = 0$。切平面是$z = 2(x - 1) - 2(y - 1)$，即$2x - 2y - z = 0$。（N2，4.6节）
5. $\nabla f = (2x, 2y, -2z)$只在原点处为$\mathbf{0}$，且$f(\mathbf{0}) = -1 \ne 0$。所以水平集上每一点都是正则点，0 是正则值。点$(1, 0, 0)$处的切空间是$df$的核，即与$\nabla f(1, 0, 0) = (2, 0, 0)$正交的向量，所以它是平面$\{(0, b, c)\}$。（N2，8.6节）
6. $\nabla f = (2x + 3y, 3x + 2y)$只在原点处为$\mathbf{0}$。黑塞矩阵是$\begin{bmatrix} 2 & 3 \\ 3 & 2 \end{bmatrix}$，其行列式为$4 - 9 = -5 < 0$，所以原点是鞍点。（N2，7.3节和7.4节）
7. $\mathbf{x}_u = (1, 0, v)$，$\mathbf{x}_v = (0, 1, u)$，所以$\mathbf{x}_u \times \mathbf{x}_v = (-v, -u, 1)$。在$(u, v) = (1, 2)$处，它是$(-2, -1, 1)$，长度为$\sqrt{6}$，单位法向量是$(-2, -1, 1)/\sqrt{6}$。（N2，14.2节）
8. $\lVert \mathbf{x}_\varphi \times \mathbf{x}_\theta \rVert = \sin\varphi$。条件$z = \cos\varphi \ge 1/2$表示$0 \le \varphi \le \pi/3$。面积是$\int_0^{2\pi} \int_0^{\pi/3} \sin\varphi \, d\varphi \, d\theta = 2\pi(1 - \cos(\pi/3)) = \pi$。（N2，14.3节）
9. 面积是$\tfrac{1}{2}\oint (x \, dy - y \, dx) = \tfrac{1}{2}\int_0^{2\pi} (ab\cos^2 t + ab\sin^2 t) \, dt = \pi ab$。（N2，13.5节）
10. 绕数是$\frac{1}{2\pi}\oint \frac{x \, dy - y \, dx}{x^2 + y^2} = \frac{1}{2\pi}\int_0^{2\pi} 2 \, dt = 2$：曲线绕原点两圈。（N2，12.6节）
11. $\mathbf{u} \times \mathbf{v} = (6, -3, 1)$，所以左边是$36 + 9 + 1 = 46$。右边是$5 \cdot 10 - 2^2 = 46$。左边是由$\mathbf{u}$和$\mathbf{v}$张成的平行四边形面积的平方。（A1，1.6节）
12. $Q = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$。它的各列是单位向量，且两两正交，所以$Q^{\mathsf{T}} Q = I$，且$\det Q = \cos^2\theta + \sin^2\theta = 1$。关于平面$z = 0$的反射$\operatorname{diag}(1, 1, -1)$是正交的，行列式为$-1$。（A1，10.6节）
13. 特征多项式是 $(2 - \lambda)^2 - 1$，其根为 3 和 1。单位特征向量是 $(1, 1)/\sqrt{2}$（对应于 3）和 $(1, -1)/\sqrt{2}$（对应于 1），且它们正交，正如谱定理所述。（A1，第12.1和12.2节）
14. $\lambda \langle \mathbf{v}, \mathbf{w} \rangle = \langle T\mathbf{v}, \mathbf{w} \rangle = \langle \mathbf{v}, T\mathbf{w} \rangle = \mu \langle \mathbf{v}, \mathbf{w} \rangle$，所以$(\lambda - \mu)\langle \mathbf{v}, \mathbf{w} \rangle = 0$，而$\lambda \ne \mu$给出$\langle \mathbf{v}, \mathbf{w} \rangle = 0$。（A2，第8.6节；A1，第12.1节）
15. $q$的矩阵是$\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$，特征值为 3 和$-1$。所以符号差有一个正号和一个负号，$q$不是正定的：$q(1, -1) = -2$。（A2，10.4节；A1，12.4节）
