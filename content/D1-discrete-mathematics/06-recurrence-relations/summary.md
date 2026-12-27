---
title: 本章小结
---

- 许多计数都遵循递推关系：把一个大小为$n$的对象，拆成一个更小对象和一小部分。汉诺塔需要$T_n = 2T_{n-1} + 1 = 2^n - 1$步（@prop:hanoi-moves），$n$条一般位置的直线形成$L_n = L_{n-1} + n = 1 + n(n+1)/2$个区域（@prop:lines-regions），用正方形和多米诺骨牌铺满$1 \times n$条带的方法数为$F_{n+1}$（@prop:rec-square-domino）。
- 阶数为$k$的常系数线性递推把$a_n$表示为$c_1 a_{n-1} + \dots + c_k a_{n-k} + f(n)$（@def:linear-recurrence）。它的前$k$项确定了解；当$f = 0$时，解的和与倍数仍是解（@prop:rec-solutions）。
- 特征多项式是$x^k - c_1 x^{k-1} - \dots - c_k$（@def:recurrence-characteristic-polynomial），且$r^n$是解，当且仅当$r$是根（@prop:rec-geometric-solution）。若有$k$个互不相同的根，则解为$b_1 r_1^n + \dots + b_k r_k^n$（@thm:distinct-roots-solution）；这些根可能是复数。
- 重数为$m$的根$r$贡献$q(n) r^n$，其中多项式$q$的次数小于$m$（@thm:repeated-roots-solution）。证明借助$(\Delta_r a)_n = a_{n+1} - r a_n$逐个剥离根（@lem:rec-peel，@lem:rec-step）。
- 加上余项$f(n)$后，每个解都是一个特解与一个齐次解之和（@thm:inhomogeneous-solution）。对于$f(n) = Q(n) s^n$，尝试$n^m q(n) s^n$，其中$m$是$s$作为根的重数（@prop:rec-particular）。最后再调整初始值。
- 黄金比例$\phi = (1 + \sqrt{5})/2$和$\psi = (1 - \sqrt{5})/2$是$x^2 - x - 1$的根（@def:golden-ratio）。比奈公式为$F_n = (\phi^n - \psi^n)/\sqrt{5}$（@thm:binet），因此$F_n$是最接近$\phi^n/\sqrt{5}$和$F_{n+1}/F_n - \phi = \psi^n / F_n$的整数。
- 快速倍增法从$F_{2k} = F_k(2F_{k+1} - F_k)$和$F_{2k+1} = F_k^2 + F_{k+1}^2$出发，大约经过$\log_2 n$轮算出$F_n$（@prop:rec-doubling，@alg:fast-doubling）。`float64`中的比奈公式首次在$n = 76$处失效。
- 有些规则不是线性的，但在改变序列（如$b_n = \log a_n$或$b_n = 1/a_n$）或改变指标（如分治中的$n = 2^j$）之后会变成线性。根据前几项猜出的结果需要证明（@pit:rec-guess）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\phi$ | 黄金比例 $(1 + \sqrt{5})/2$ | @sec:binet |
| $\psi$ | $x^2 - x - 1$ 的另一个根 $(1 - \sqrt{5})/2$ | @sec:binet |
