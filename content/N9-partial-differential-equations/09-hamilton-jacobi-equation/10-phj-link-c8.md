---
title: 链接：力学的主函数
---

## 力学的主函数 {#sec:phj-c8-link link=C8}

这一节是选学内容，把本章与 C8 经典力学联系起来。本书其余部分不依赖这一节。

位置为$x \in \mathbb{R}^n$的力学系统有拉格朗日量$L(q, x)$，它是速度$q$和位置的函数。路径$\xi(\tau)$、$0 \le \tau \le t$的作用量为$\int_0^t L(\xi', \xi) \, d\tau$。当运动由哈密顿量$H(p, x)$描述时，它们满足@eq:phj-hamilton，并且沿运动的作用量以速率$p \cdot D_pH - H = L$增长。所以$u_t + H(\nabla u, x) = 0$的特征线就是系统的运动。终点的值$u$等于起点的值$g$加上这个作用量。哈密顿主函数是从$y$到$x$在时间$t$内运动的作用量，看作$x$、$y$和$t$的函数。当$H = H(p)$时，它为$tL\big( \frac{x - y}{t} \big)$。

这时直线路径是最好的。对于从$y$到$x$的$C^1$路径$\xi$，对凸函数$L$应用詹森不等式，得到
$$ \frac1t \int_0^t L(\xi'(\tau)) \, d\tau \ge L\Big( \frac1t \int_0^t \xi'(\tau) \, d\tau \Big) = L\Big( \frac{x - y}{t} \Big) . $$
因此，霍普夫-拉克斯公式是所有以$x$为终点的$C^1$路径上$g(\xi(0)) + \int_0^t L(\xi') \, d\tau$的最小值。

力学则把方程反着用。人们寻找含$n$个参数的一族解$S(x, t; a)$，称为完全积分。当$H = H(p)$时，平面族$S = a \cdot x - tH(a)$就是这样的解族。由雅可比定理，方程$\frac{\partial S}{\partial a_k} = b_k$给出所有运动。这里它们就是$x - tDH(a) = b$，即直线@eq:phj-lines。当$b = 0$时，这正是包络的条件@eq:phj-envelope。C8 证明这个定理。
