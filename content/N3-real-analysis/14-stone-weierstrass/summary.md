---
title: 本章小结
---

- 兰道核$Q_n = c_n (1 - t^2)^n$是多项式，其积分为$1$，质量集中在$0$处，且$c_n < \sqrt n$（@lem:sw-landau-kernel）。积分$\int f(x + t) Q_n(t) \, dt$是多项式，一致趋于$f$，这再次证明了魏尔斯特拉斯定理（@thm:sw-weierstrass）。
- 紧致度量空间$K$上的函数代数，是$C(K)$中对乘法封闭的线性子空间（@def:sw-subalgebra），其闭包仍是代数（@prop:sw-closure-algebra）。稠密代数分离点，且在任意点都不为零（@def:sw-separates-points）。这样的代数在任意两点处都能取到任意指定的两个值（@lem:sw-two-points）。
- N1的多项式$p_n$在$[0, 1]$上一致趋于$\sqrt t$，且没有常数项（@alg:sw-square-root）。因此，一个代数的闭包包含每个$f$（@prop:sw-square-root）的$|f|$，并包含$\max(f, g)$和$\min(f, g)$：它构成一个函数格（@def:sw-lattice）。
- 一个取任意两点上任意两个值的格是$C(K)$的稠密子集，通过两个紧致性论证（@thm:sw-lattice）。
- 石魏尔斯特拉斯定理：一个$C(K)$的子代数，若能分离点且在任何点都不恒为零，则是稠密的（@thm:sw-stone-weierstrass）。该定理需要紧空间（@pit:sw-compact）。
- 对于复值函数，代数还必须在共轭下封闭（@thm:sw-complex）：$z$上的多项式不能逼近$\bar z$。三角多项式（@def:sw-trigonometric-polynomial）在周期为$2\pi$的连续函数中稠密（@cor:sw-trigonometric）。
- 应用：紧集上$\mathbb{R}^n$中的多元多项式（@cor:sw-several-variables），$K \times L$上的乘积和，$C(K)$的可分性（@cor:sw-separable），连续函数的矩（@prop:sw-moments），以及$[0, \infty]$上的指数和。
- 次数$n$的最佳一致逼近存在（@def:sw-best-approximation，@prop:sw-best-exists）。一个多项式是最佳逼近，当且仅当它在$n + 2$个点上等幅振荡（@thm:sw-equioscillation）；在$n + 2$个点上的交替符号给出误差的下界（@prop:sw-vallee-poussin）。
- 切比雪夫多项式满足$T_n(\cos\theta) = \cos n\theta$（@def:sw-chebyshev-polynomial），并且$2^{1-n} T_n$是$[-1, 1]$上范数最小的次数$n$的首一多项式（@prop:sw-chebyshev-minimal）。雷梅斯算法通过交换参考点来计算最佳逼近（@alg:sw-remez）。
