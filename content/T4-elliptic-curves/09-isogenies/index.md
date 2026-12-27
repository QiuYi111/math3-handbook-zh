---
title: 同源与自同态
---

映射$\phi(x, y) = (x - 1/x, \ y(1 + 1/x^2))$把$y^2 = x^3 - x$映到$y^2 = x^3 + 4x$，并保持群运算。它把$T = (0, 0)$映到$O'$，所以$P$与$P + T$的像相同（@fig:isog-opening）。

::: figure fig:isog-opening {fig=t4-isog-opening width=0.95}
从曲线$E : y^2 = x^3 - x$（左）到$E' : y^2 = x^3 + 4x$（右）的实点 2-同源$\phi$。分支上的点$P = (2, \sqrt6)$与$E$的卵形上的点$P + T = (-1/2, \sqrt6/4)$，都映到同一点$\phi(P) = (3/2, 5\sqrt6/4)$。从$T = (0, 0)$出发的虚箭头表示$\phi(T) = O'$。
:::

第 4 章和第 6 章未加证明地引用了这类映射的相关事实，本章将证明其中大部分。可分离同源的次数即其核的大小。Vélu 公式可构造出具有给定有限核的同源，且每个同源都有对偶。

在此基础上，对偶完成了哈塞界的证明。曲线的自同态环是$\mathbb{Z}$，或是虚二次域中的序，或是四元数代数。韦尔配对迫使单位根落在包含$E[n]$的域中。

## 目标

学完本章后，你可以：

- 根据公式计算同态的次数、核以及可分离性；
- 用Vélu公式，以$\mathbb{Q}$和$\mathbb{F}_p$为有限核构建同态；
- 使用双同态，判断$\operatorname{End}(E)$在例子中是否可交换；
- 用米勒函数计算韦伊配对，并描述伽罗瓦群在塔特模上的作用。

## 先决条件

由第2章需要魏尔斯特拉斯方程（@def:glaw-weierstrass）和群律（@def:glaw-group）。由第3章需要挠点（@def:tors-torsion-point）和除多项式（@def:tors-division-polynomial）。由第4章需要2-同源（@prop:mord-two-isogeny）。由第6章需要弗罗贝尼乌斯自同态（@def:ecff-frobenius）、其迹（@def:ecff-trace）和超奇异曲线（@def:ecff-supersingular）。由第8章需要环面之间的映射（@thm:ctor-maps）。由A5需要阿廷定理、逆向极限（@def:igal-inverse-limit）、克鲁尔拓扑（@def:igal-krull）和绝对伽罗瓦群。
