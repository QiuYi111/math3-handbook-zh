---
title: 分离变量法
---

## 区间上的同一方法 {#sec:fpde-link-n4 link=N4}

在$[0, 1]$上，两端取$u = 0$时，N4 寻找$u_t = u_{xx}$形如$X(x) \, T(t)$的解。它们是$e^{-k^2 \pi^2 t} \sin k\pi x$，其中$k = 1, 2, \dots$，而数据用正弦展开（@eq:bvp-sine-coefficient）：
$$ u(x, t) = \sum_{k \ge 1} b_k \, e^{-k^2 \pi^2 t} \sin k\pi x , \qquad f(x) = \sum_{k \ge 1} b_k \sin k\pi x . $$
对于波，$\sin k\pi x$这个因子是$\cos k\pi t$。对于变系数算子，正弦函数退化为其本征函数（@thm:strm-expansion）。

直线具有相同的结构。函数$e^{2\pi i x \xi}$是$\frac{d^2}{dx^2}$的本征函数，特征值为$-4\pi^2 \xi^2$，而@thm:ftr-inversion把$f$写成这些函数的积分而不是求和。这些函数不在$L^2(\mathbb{R})$中，所以收敛性需要专门的定理。

如果把$f$延拓为周期$2$的奇函数，正弦级数就是它的傅里叶级数。N4 在@thm:strm-expansion的第3部分证明：若$f$在$[0, 1]$上属于$C^2$类且$f(0) = f(1) = 0$，则该级数一致收敛。对于其他$f$，见第2.3节（在一点）、第2.5节（对于均值）和第3.3节（在$L^2$中），正弦级数见第2.9节。第4.5节用核$H_t$解圆周上的热方程，而泊松求和公式把两个核联系起来：$H_t(\theta) = 2\pi \sum_{k \in \mathbb{Z}} K_t(\theta + 2\pi k)$。圆周上的热是直线上的热绕了一圈，这也是@alg:fpde-heat的误差。

N9 从这里继续讲述域、源与能量法。

::: check chk:fpde-link-n4
1. 固定两端的弦满足$[0, 1]$上的$u_{tt} = u_{xx}$。证明形如正弦级数的每个解关于$t$有周期$2$。
2. 直线上的哪个乘子对应于因子$e^{-k^2\pi^2 t}$？它是在哪些频率$\xi$处读出的？
:::
