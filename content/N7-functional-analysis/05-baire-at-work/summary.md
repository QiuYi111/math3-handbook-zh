---
title: 本章小结
---

- 在一个不完备的空间中，一个有界泛函族可以在每一点上取有界值，但范数可以无界，正如多项式上的差商所示（@prop:omap-polynomials）。在巴拿赫空间中，一致有界原理禁止这种情况发生（@sec:omap-examples）。
- 算子若在每点收敛，就称为强收敛（@def:omap-strong-convergence）。在巴拿赫空间之间，这成立当且仅当范数有共同界，且算子在稠密集上收敛（@thm:omap-banach-steinhaus）。傅里叶部分和的范数为$L_n \to \infty$（@alg:omap-lebesgue）。求积公式对每个连续函数收敛，当且仅当和式$\sum_j |w_{n, j}|$有共同界，且公式在多项式上收敛（@prop:omap-quadrature）；闭型牛顿-柯特斯公式不通过此检验（@alg:omap-weights）。弱有界集合包含在某个球内（@prop:omap-weakly-bounded），巴拿赫空间上的分别连续双线性映射是连续的（@prop:omap-bilinear）。
- 从巴拿赫空间到一个巴拿赫空间上的有界算子把开集映为开集（@thm:omap-open-mapping）。证明对$T(B_X)$的闭包中的某个球用贝尔定理，再用逐次逼近去掉闭包。
- 巴拿赫空间之间的有界双射具有有界逆；一一算子$T$若值域闭，则对某个$c > 0$满足$\lVert T x \rVert \ge c \lVert x \rVert$（@thm:omap-bounded-inverse）。若两个完备范数中一个是另一个的常数倍以下，则两范数等价（@prop:omap-equivalent-norms）。从$L^1[-\pi, \pi]$到$c_0$的傅里叶映射是一一的，但不是满射（@prop:omap-fourier-not-onto）。每个可分巴拿赫空间都是$\ell^1$的商（@prop:omap-quotient-ell1）。
- 闭算子是定义域上的算子，其图像是闭集（@def:omap-closed-operator）。定义在整个巴拿赫空间上的闭算子是有界算子（@thm:omap-closed-graph）。$C^1[0, 1]$上的导数是闭算子，但不是有界算子（@prop:omap-derivative-closed）。定义在整个希尔伯特空间上的对称算子是有界算子（@thm:omap-hellinger-toeplitz）。
- 值域与核都闭的投影是有界算子，所以闭子空间有闭补空间当且仅当它是某个有界投影的值域（@thm:omap-complemented）。希尔伯特空间的每个闭子空间都有闭补空间，而$c_0$在$\ell^\infty$中没有闭补空间（@sec:omap-complemented）。
- 在反函数定理中，双射的导数就够了（@cor:omap-inverse-function）。对$C[0, 1]$上的$u + V(u^2) = g$，每个导数都是双射，牛顿法二次收敛（@alg:omap-newton）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $B_X$ | $X$的开单位球 | @sec:omap-open-mapping |
| $L_n$ | 勒贝格常数，第$n$个傅里叶部分和的范数 | @sec:omap-banach-steinhaus |
| $C_{2\pi}$ | $[-\pi, \pi]$上满足$f(-\pi) = f(\pi)$的连续函数 | @sec:omap-banach-steinhaus |
| $\operatorname{dom} T$ | 算子$T$的定义域 | @sec:omap-closed-graph |
| $\Gamma_T$ | $T$在$X \times Y$中的图像 | @sec:omap-closed-graph |
