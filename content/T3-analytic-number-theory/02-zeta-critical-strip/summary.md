---
title: 本章小结
---

- $\zeta(s) = X(s) \zeta(1 - s)$处的零点位于临界带之外，$-2, -4, \dots$；其余的零点关于实轴和临界线对称（@prop:anzf-zeros）。
- 对于有衰减的$C^2$函数，$\sum f(n + x) = \sum \hat f(n) e(nx)$（@thm:anzf-poisson）。由此得到$\theta(\frac1t) = \sqrt t \, \theta(t)$，也是带平移的形式（@cor:anzf-theta-shift）。
- $\zeta(s)$是$N$个幂的和，加上少数几项含伯努利数的项，再加上误差项，误差有显式界（@thm:anzf-zeta-em）。对于$|t| \le 2x$，对$n \le x$求和再加一项，就能得到它，误差为$O(x^{-\sigma})$（@lem:anzf-approximation）。
- 在扇形$|\arg z| \le \pi - \delta$中有$\log\Gamma(z) = (z - \frac12) \log z - z + \frac12 \log 2\pi + O_\delta(\frac{1}{|z|})$（@thm:anzf-stirling）。所以$|X(s)|$的大小是$(\frac{|t|}{2\pi})^{1/2 - \sigma}$（@prop:anzf-factor-size）。
- 在条带中适度增长的函数，由其在边界上的界所控制（@thm:anzf-phragmen-lindelof）。所以$\zeta(\frac12 + it) = O_\varepsilon(|t|^{1/4 + \varepsilon})$（@thm:anzf-convexity）。
- 在$\sigma = 1$附近，$\zeta$是$O(\log|t|)$，而$\zeta'$是$O(\log^2|t|)$（@prop:anzf-near-one）。
- $\xi(s) = \frac12 e^{Bs} \prod_\rho (1 - \frac s\rho) e^{s/\rho}$，且存在无穷多个非平凡零点（@thm:anzf-product，@cor:anzf-infinitely-many）。
- $\frac{\zeta'}{\zeta}$是对零点与简单项的和，其中$B = \frac12 \log 4\pi - 1 - \frac\gamma2$（@cor:anzf-log-derivative）。
- 对于$\sigma > \frac12$，$|\zeta(\sigma + it)|^2$的平均值是$\zeta(2\sigma)$（@thm:anzf-mean-square）。
- $\zeta'(0) = -\frac12 \log 2\pi$，且没有非平凡零点满足$|\gamma_\rho| \le 14$（@prop:anzf-no-low-zero）。

## 符号

| 符号 | 含义 | 章节 |
|---|---|---|
| $X(s)$ | $\zeta(s) = X(s) \zeta(1 - s)$中的因子 | 2.1 |
| $\rho = \beta_\rho + i\gamma_\rho$ | 非平凡零点 | 2.1 |
| $\hat f(\xi)$ | $\int f(x) e(-\xi x) \, dx$ | 2.2 |
| $\tilde B_k(x)$ | 周期性伯努利函数 | 2.3 |
| $T_k(s, N)$ | 欧拉-麦克劳林公式中的项 | 2.3 |
| $\log\Gamma(z)$ | 对$z > 0$取实值的对数 | 2.4 |
| $\xi(s)$ | 黎曼的ξ函数 | 2.6 |
| $B$ | 乘积中的常数，$-0.0230957\ldots$ | 2.6 |
| $Z(t)$ | Hardy 函数 | 2.8 |
| $\vartheta(t)$ | Hardy 函数的角度 | 2.8 |
