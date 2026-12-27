---
title: 本章小结
---

- $\frac{y^s}{s}$在一条垂直线段上的积分，当$y < 1$时接近$0$，当$y > 1$时接近$1$（@lem:anxf-perron-kernel）。所以佩龙公式可以由狄利克雷级数求得系数之和，并带有误差（@thm:anxf-perron）。对于$C^2$类的权重，该积分绝对收敛（@prop:anxf-mellin-inversion）。
- $N(T)$是$\frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78 + S(T) + O(\frac1T)$（@thm:anxf-riemann-von-mangoldt），且$S(T) = O(\log T)$（@prop:anxf-s-bound）。关于$L(s, \chi)$，见@thm:anxf-count-l。
- 长度为$1$的区间含有$O(\log T)$个高度（@lem:anxf-unit-interval）。此外，$\frac{\zeta'}{\zeta}$等于附近零点的和加上$O(\log T)$（@prop:anxf-local-sum），而在良好高度处它是$O(\log^2 T)$（@lem:anxf-good-heights）。
- $\psi_0(x)$等于$x$减去$\frac{x^\rho}{\rho}$之和，再减去小项（@thm:anxf-explicit）。换成光滑权重后，该和绝对收敛（@thm:anxf-smooth）。
- 没有零点的区域给出误差项（@prop:anxf-region-to-error）。经典区域对$\psi$、$\pi$和$M$给出$O(x e^{-c \sqrt{\log x}})$（@thm:anxf-prime-number-error）。
- 对于字符$\chi \neq \chi_0$，没有项$x$，常数不依赖于$q$（@thm:anxf-explicit-l）。
- 黎曼猜想等价于$\psi(x) = x + O(\sqrt x \log^2 x)$（@thm:anxf-rh-error）。这个差永远不等于$o(\sqrt x)$（@thm:anxf-oscillation）。广义黎曼猜想对所有$q \le x$的等差数列给出误差项（@cor:anxf-grh-progressions）。
- 辐角的变化计数带证明的零点个数（@alg:anxf-zero-count），而零点列表给出$\psi(x)$（@alg:anxf-psi-from-zeros）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\rho = \beta_\rho + i\gamma_\rho$ | 非平凡零点 | @sec:anxf-opening |
| $A_0(x)$, $\psi_0(x)$ | $x$项取一半后求和 | @sec:anxf-perron |
| $\langle x \rangle$ | 到最近的其他素数幂的距离 | @sec:anxf-perron |
| $W(s)$ | 权重$w$的梅林变换 | @sec:anxf-perron |
| $N(T)$, $N(T, \chi)$ | 高度$T$以内的零点个数；对特征则在两侧 | @sec:anxf-counting |
| $S(T)$ | 辐角函数 | @sec:anxf-counting |
| $M(x)$ | 莫比乌斯函数之和 | @sec:anxf-error |
