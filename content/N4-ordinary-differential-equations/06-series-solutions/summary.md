---
title: 本章小结
---

- 在$y'' + p y' + q y = 0$的普通点处，系数是解析的（@def:frob-ordinary-point）。幂级数解的系数由递推关系@eq:frob-recurrence给出，一个上界表明，它们至少在$p$和$q$的级数收敛的区域收敛（@thm:frob-analytic）。收敛半径可能小于解的存在区间（@ex:frob-radius）。
- 勒让德方程$(1 - t^2) y'' - 2t y' + \lambda y = 0$恰在$\lambda = n(n + 1)$时有多项式解。勒让德多项式$P_n$满足$P_n(1) = 1$（@def:frob-legendre-poly），符合罗德里格公式（@prop:frob-rodrigues），并在$[-1, 1]$上正交（@thm:frob-legendre-orthogonal），且满足$\int P_n^2 = \frac{2}{2n + 1}$。
- Hermite方程$y'' - 2t y' + 2\mu y = 0$的多项式解为$H_n$，当$\mu = n$成立时，这些解对应谐振子的态，其能量为$2n + 1$（@eq:frob-oscillator）。Airy方程$y'' = t y$的解在$t < 0$时振荡，在$t > 0$时增长或衰减，其中$\mathrm{Ai}$是衰减解（@eq:frob-ai-bi，@fig:frob-airy）。
- 在正则奇点处，$t p$和$t^2 q$是解析的（@def:frob-regular-singular），方程接近欧拉-柯西方程。特征根是指示方程$r(r - 1) + p_0 r + q_0 = 0$（@def:frob-indicial）的根。在非正则奇点处，形式级数可能处处发散，除了在$0$（@ex:frob-singular-kinds）处。
- 弗罗贝尼乌斯定理给出了较大指数的解 $t^{r_1} h_1(t)$。当 $r_1 - r_2$ 不是整数时，它还给出另一个解 $t^{r_2} h_2(t)$，其级数的收敛范围与 $p$ 和 $q$（@thm:frob-frobenius）的级数相同。当指数之差为整数 $N$ 时，第二个解可能包含 $y_1 \ln t$，且在 $N = 0$ 时必须包含（@prop:frob-log-case，@ex:frob-log-needed）。
- 贝塞尔方程$x^2 y'' + x y' + (x^2 - \nu^2) y = 0$有解$J_\nu$，形式为@eq:frob-bessel-series（@thm:frob-bessel-series），当阶数为整数时满足$J_{-n} = (-1)^n J_n$。$J_{1/2}$和$J_{-1/2}$分别是$\sqrt{2/(\pi x)}$乘$\sin x$和$\cos x$（@prop:frob-bessel-half），递推关系@eq:frob-bessel-derivative和@eq:frob-bessel-three-term把相邻阶数的解联系起来（@prop:frob-bessel-recurrence）。当阶数为整数时，第二个解$Y_n$含有对数项（@eq:frob-y0）。
- $J_n$的递推关系在$n > x$（@pit:frob-forward-recurrence）处向上不稳定。从高阶开始向下计算，并经$J_0 + 2J_2 + 2J_4 + \cdots = 1$归一化，可得到$J_n(x)$的完整精度（@alg:frob-bessel）。
- $J_\nu$有无穷多个正零点，这些零点之间的距离趋近于$\pi$，而$J_\nu$和$J_{\nu + 1}$的零点相互交错（@ex:frob-interlace）。当$x$较大时，$J_\nu(x)$接近$\sqrt{2/(\pi x)} \cos(x - \frac{\nu\pi}{2} - \frac{\pi}{4})$（@eq:frob-bessel-asymptotic）。圆形鼓的频率与零点$j_{n,k}$成正比，它们的比值不是整数。
