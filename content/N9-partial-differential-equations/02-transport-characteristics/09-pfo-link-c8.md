---
title: 链接：相空间中的体积
---

## 相空间中的体积 {#sec:pfo-c8-link link=C8}

本节为选学内容，把本章与C8经典力学联系起来。本书其余部分不依赖本节。

设$H(q, p)$是$\mathbb{R}^n \times \mathbb{R}^n$上的$C^3$类函数，表示一个力学系统的能量，其位置为$q$，动量为$p$。哈密顿方程为
$$ q_i' = \frac{\partial H}{\partial p_i} , \qquad p_i' = -\frac{\partial H}{\partial q_i} \qquad (1 \le i \le n) . $$
它们是在空间$\mathbb{R}^{2n}$上场$b = (H_p, -H_q)$的流动方程，该空间由所有配对$(q, p)$构成，称为相空间。场$b$属于$C^2$类，并且由二阶导数的对称性（@thm:schwarz）有
$$ \operatorname{div} b = \sum_{i=1}^n \Big( \frac{\partial^2 H}{\partial q_i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q_i} \Big) = 0 . $$
假设所有解对所有时间都存在。那么由$J_t = 1$和@eq:pfo-jacobian，再由@prop:pfo-continuity和$\rho_0 = 1$可知，流动保持相空间中每个可测集的体积。这就是力学中的刘维尔定理。

现在取该系统的许多份副本，其初始状态以$C^1$类密度$\rho_0(q, p)$分布。在时刻$t$的密度满足
$$ \rho_t + H_p \cdot \nabla_q \rho - H_q \cdot \nabla_p \rho = 0 , $$ {#eq:pfo-liouville}
这既是连续性方程，也是输运方程，因为$\operatorname{div} b = 0$。所以密度沿每条路径保持不变：一个随某份副本运动的观察者始终看到其余副本的密度相同。

对于振子$H = \frac12 (p^2 + q^2)$，流动是平面的旋转，集合保持形状。对于单摆$H = \frac12 p^2 - \cos q$，角速度取决于能量，就像@ex:pfo-shear中的剪切一样。一小圆盘的初始状态被拉成一条细长的螺旋，面积始终不变。C8研究这类系统。其关于哈密顿力学的章节证明了刘维尔定理并推出了它的推论。
