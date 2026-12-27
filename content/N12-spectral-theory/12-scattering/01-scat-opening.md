---
title: 一个数据包击中了一个深井
---

设$H = -\frac{d^2}{dx^2} + V$作用在$L^2(\mathbb{R})$上，其中$V(x) = -\operatorname{sech}^2 x$，并设$\psi(t) = e^{-itH} \psi_0$，其中$\psi_0$是位于势阱左侧远处的高斯波包，平均波数为$k_0 = 0.4$。@fig:scat-opening显示了接下来发生的情况。波包像自由波包一样以速度$2 k_0$向右移动，在$t = 60$附近撞上势阱并分裂。一部分继续向右，另一部分返回，两者都像自由波包一样扩散。

势阱有一个束缚态$\psi_b = c \operatorname{sech}^\lambda x$，其中$\lambda = \frac{\sqrt 5 - 1}{2}$，其能量为$-\lambda^2 = -0.382$，验证只需求两次导数。$\psi(t)$沿$\psi_b$的部分为$e^{0.382 i t} \langle \psi_b, \psi_0 \rangle \psi_b$，它永远不离开；这里$|\langle \psi_b, \psi_0 \rangle|^2 = 3 \cdot 10^{-9}$，因为$\psi_0$从远处出发。其余部分会离开每一个有界区域，正如 RAGE 定理所预言的（@thm:ston-rage）。

接下来有两个问题。第一，是否存在一个自由态$\varphi_+$，使得
$$ \lVert e^{-itH} \psi_0 - e^{-itH_0} \varphi_+ \rVert \to 0 \qquad (t \to \infty) , $$ {#eq:scat-asymptotic}
它如何依赖于$\psi_0$？这导致了波算子（@sec:scat-wave-operators）以及Cook关于其存在的方法（@sec:scat-cook）。其次，每一个离开势阱的状态都属于这种类型吗？这就是渐近完备性（@sec:scat-completeness）。从态的自由过去到其自由未来的映射称为散射算子（@sec:scat-scattering-operator）。

一维中，能量为$k^2$的自由运动是一对平面波$e^{\pm ikx}$，势场只是把它们混合起来。两个数——透射系数$t(k)$和反射系数$r(k)$——说明有多少穿过、多少返回（@sec:scat-one-dimension）。由此可得透射的质量为$\int |\hat\psi_0|^2 |t|^2$，它预测了@fig:scat-opening中的波包所趋近的值$0.738$（@sec:scat-computing）。它们在复平面上的极点是束缚态和共振态（@sec:scat-resonances）。

::: check chk:scat-opening
1. 验证当$\lambda(\lambda + 1) = 1$成立时，$\operatorname{sech}^\lambda x$是否满足$-u'' - \operatorname{sech}^2 x \, u = -\lambda^2 u$。
2. 在$t = 120$处，井右侧的质量为$0.7365$，而@ex:scat-packet预测为$0.7376$。它们为何不同？
:::
