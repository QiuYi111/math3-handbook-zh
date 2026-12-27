---
title: 氢的谱线
---

1885年，巴尔默发现氢的四条可见光谱线的波长符合$B n^2/(n^2 - 4)$除以$n = 3, 4, 5, 6$，其中有一个常数$B$[@balmer1885]。它们的频率与之成正比。
$$ \frac14 - \frac1{n^2} , \qquad n = 3, 4, 5, \ldots $$ {#eq:schr-balmer}
设$H = -\Delta - 1/|x|$作用在$L^2(\mathbb{R}^3)$上。@sec:schr-hydrogen证明它的负特征值为$E_n = -1/(4n^2)$。于是
$$ E_n - E_2 = \frac14 \Big( \frac14 - \frac1{n^2} \Big) , $$
所以，本征值之差是巴尔默数。在量子力学中，能量为$E_n$的状态跃迁到能量为$E_2$的状态，并发射出频率与$E_n - E_2$成正比的光。

第九章表明$H$有无穷多个负特征值（@thm:mmax-coulomb-infinite），第八章说明了$\sigma_{ess}(H) = [0, \infty)$（@ex:essp-hydrogen）。本章证明$-1/(4n^2)$正是所有负特征值，且$E_n$的重数为$n^2$。该证明将$H$化归为半直线上的球谐函数算子，并通过必须终止的幂级数求解径向方程。我们首先求解较简单的振子情形，其中一阶算子完成工作。

::: check chk:schr-opening
1. 证明@eq:schr-balmer的频率随$n$增加而增大，并趋近于$\frac14$。
2. Lyman线是跃迁到$n = 1$的谱线。哪些数字替代了$\frac14 - \frac1{n^2}$？
:::
