---
title: 链接：椭圆曲线的周期
---

本节为T4读者准备。其余部分不会使用它。

## 椭圆对数是阿贝尔-雅可比映射 {#sec:ajac-link-t4-periods link=T4}

设$E$是$\mathbb{C}$上的椭圆曲线，无穷远点为$O$，不变微分为$\omega$。用格表示时，它是$Y^2 = 4X^3 - g_2 X - g_3$，其中$\omega = dX/Y$。如同@ex:ajac-cubic，$E(\mathbb{C})$是亏格为$1$的紧黎曼面，$\omega$是其全纯微分的一组基。

*周期。* T4 定义了集合$\Lambda_E$，其中的闭路径位于$E(\mathbb{C})$中并避开四个点（@def:ctor-periods）。在小圆盘内做同伦，可以把闭路径移到远离有限多个点的位置，而不改变全纯微分的积分。所以$\Lambda_E$就是本章的周期格$\Lambda$，而$\mathbb{C}/\Lambda_E$是$E(\mathbb{C})$的雅可比。周期矩阵是$\tau = \omega_2/\omega_1$，它是针对$\Lambda_E$的一组基$\omega_1, \omega_2$而言的，并满足$\operatorname{Im} \tau > 0$。

*映射。* 以$O$为基点的阿贝尔-雅可比映射$A(P) = \int_O^P \omega$是由$\wp$和$\wp'$给出的参数化的逆映射。在实点上，它就是@sec:ctor-real的椭圆对数。

*群律。* 设一条非无穷远直线与$E$交于$P$、$Q$、$R$，按重数计（其中一点可能是$O$）。设$\ell$为其方程除以无穷远直线方程所得的商。则$\operatorname{div} \ell = P + Q + R - 3O$，由@thm:ajac-abel得$A(P) + A(Q) + A(R) = 0$。因此，$A$把“三点共线”的法则转化为$\mathbb{C}/\Lambda_E$中的加法。由于$A$是单射（@thm:ajac-embedding），这是弦切法则在$\mathbb{C}$上满足结合律的又一个证明。

*映射。* 设$f \colon E \to E'$是椭圆曲线间的全纯映射，满足$f(O) = O'$。则$f^* \omega' = \alpha \omega$，其中某$\alpha \in \mathbb{C}$满足此式，因为$\Omega(E)$的维数为$1$。沿从$O$到$P$的路径积分，得到$A'(f(P)) = \alpha \, A(P)$。所以$f$在雅可比上就是乘以$\alpha$，正如@thm:ctor-maps所说，并且它保持群律。
