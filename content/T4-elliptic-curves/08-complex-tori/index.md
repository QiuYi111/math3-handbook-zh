---
title: 复环面与魏尔斯特拉斯函数
---

在$\mathbb{C}$上，曲线$y^2 + y = x^3 - x$是一个对边粘合的平行四边形，添加点相当于添加复数。点$(0, 0)$位于$z \approx 0.9296 + 1.2257i$，点$2(0, 0) = (1, 0)$位于$2z$，减去一个周期（@fig:ctor-opening）。

::: figure fig:ctor-opening {fig=t4-ctor-opening width=0.95}
左图：$y^2 + y = x^3 - x$的周期矩形，边长分别为$\omega_1 \approx 2.9935$和$\omega_2 \approx 2.4514i$（它们是其格点的周期，@sec:ctor-periods）。底边和经过$\omega_2/2$的中线画得较粗。右图：曲线的实点、分支和卵形部分。经过坐标变换后，映射$z \mapsto (\wp(z), \wp'(z))$把底边映到分支上，把中线映到卵形上。它还把标记点$z_P$映到$P = (0, 0)$，把$2z_P$映到$2P = (1, 0)$。
:::

N5 第13章建立了分析基础：格$\Lambda$给出魏尔斯特拉斯函数$\wp$，而$z \mapsto (\wp(z), \wp'(z))$把环面$\mathbb{C}/\Lambda$映到一条三次曲线上。本章反过来，把这一图景变成研究算术的工具。

每条定义在$\mathbb{C}$上的椭圆曲线都来自一个格，并且在相差一个复数因子意义下唯一。环面立刻表明$E[n] \cong (\mathbb{Z}/n\mathbb{Z})^2$，而且伽罗瓦群通过$2 \times 2$矩阵作用于它。AGM 计算实周期；对上面那条曲线，实周期是$5.98691729\ldots$，这正是 Birch 和 Swinnerton-Dyer 猜想所需要的。实点构成一个或两个圆，环面之间的映射就是乘法$z \mapsto \alpha z$，最后一节把环面和 G3 中的亏格联系起来。

## 目标

学完本章后，你将能够：

- 把一个魏尔斯特拉斯方程写成$Y^2 = 4X^3 - g_2X - g_3$的形式，并证明它的 j-不变量等于其格点的 j-不变量；
- 描述$E[n]$在$\mathbb{C}$上的情况，并计算伽罗瓦群对$E[2]$的作用；
- 用 AGM 计算实曲线的周期，并描述$E(\mathbb{R})$在环面上的情况；
- 求两个环面之间的所有全纯映射。

## 先决条件

需要 N5 第13章的全部内容：格（@def:ell-lattice）、魏尔斯特拉斯函数（@def:ell-wp）及其微分方程（@eq:ell-differential-equation）、复环面对应的曲线（@prop:ell-torus-curve）。还需要格点的 j-不变量（@def:ell-j-invariant）、一致化定理（@thm:ell-uniformization）以及算术几何平均（@def:ell-agm，@thm:ell-agm-period）。需要第2章的内容：魏尔斯特拉斯方程（@def:glaw-weierstrass）、它们的不变量（@def:glaw-discriminant，@def:glaw-j-invariant）、容许的变换（@def:glaw-change）以及群律（@def:glaw-group）。需要第3章的内容：挠点（@def:tors-torsion-point）和除法多项式（@def:tors-division-polynomial）。需要 A5 的内容：扩张的伽罗瓦群（@def:ftgt-galois-group）。需要 N2 第14章的内容：作为曲面的环面（@eq:surf-torus）。
