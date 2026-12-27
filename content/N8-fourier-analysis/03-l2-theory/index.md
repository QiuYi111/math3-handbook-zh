---
title: $L^2$理论与帕塞瓦尔恒等式
---

波的能量如何在各次谐波之间分配？三角波$|\theta|$的能量为$\frac{1}{2\pi} \int_{-\pi}^{\pi} \theta^2 \, d\theta = \frac{\pi^2}{3}$。它的平均值$\frac{\pi}{2}$占其中$\frac{\pi^2}{4}$，谐波$e^{\pm i\theta}$占剩余的大部分，更高次谐波占得越来越少。@fig:ltwo-opening表明各部分之和等于总能量。

::: figure fig:ltwo-opening {fig=n8-ltwo-opening width=0.95}
(a) 三角波在$|n| \le 7$时的能量$|\hat f(n)|^2$。在$0$处的条形为$\frac{\pi^2}{4} \approx 2.4674$，在$\pm 1$处的条形为$\frac{4}{\pi^2} \approx 0.4053$，其余偶数条形均为$0$。(b) $S_N f$在$N = 0, \dots, 9$时的能量$\sum_{|n| \le N} |\hat f(n)|^2$，以及$f$的能量$\frac{\pi^2}{3} \approx 3.2899$（虚线）。
:::

能量相加就是帕塞瓦尔恒等式，N7 已经对所有完备正交系证明了它。本章从费耶尔定理再次证明它。随后把$L^2(\mathbb{T})$等同于平方可和序列空间，从系数看出光滑性和绝对收敛，把系数推广到测度，并求和级数$\sum 1/n^{2k}$。

## 目标

学完本章后，你可以：

- 证明三角函数系的完备性及帕塞瓦尔恒等式，基于费耶尔平均值，并利用它们求和级数。
- 证明圆上的里斯–菲舍尔定理，并在$L^2(\mathbb{T})$中的函数与其系数序列之间来回转换。
- 判定函数何时属于索伯列夫空间$H^s(\mathbb{T})$关于参数$s$的情形，并证明当$s > \frac12$时其级数绝对收敛；
- 证明关于指数为$\alpha > \frac12$的霍尔德函数的伯恩斯坦绝对收敛定理；
- 计算一个测度的傅里叶-斯蒂尔杰斯系数，并证明赫尔格洛茨关于正定序列的定理。
- 由伯努利多项式的傅里叶级数计算 $\zeta(2k)$。

## 先决条件

从第1章和第2章需要：系数$\hat f(n)$，部分和$S_N f$，求导法则（@def:fser-fourier-coefficient、@def:fser-partial-sum、@prop:fser-derivative），以及费耶尔平均和费耶尔定理（@def:fejr-cesaro-mean、@thm:fejr-fejer）。从N6需要：$L^2$的完备性（@thm:lsp-riesz-fischer），绝对连续函数（@thm:ldiff-ftc），以及里斯表示定理（@thm:rmk-riesz）。从N7需要：贝塞尔不等式和帕塞瓦尔恒等式（@prop:hilb-bessel、@thm:hilb-parseval）。第3.7节用到N5中$\zeta$的值（@eq:gz-zeta-even）。
