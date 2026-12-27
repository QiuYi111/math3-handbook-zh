---
title: 本章小结
---

- 每个李群都有左哈尔测度，由一个左不变形式给出，且它在相差一个因子的意义下唯一（@thm:lhaa-haar）。
- $\Delta_G(g) = |\det\operatorname{Ad}(g^{-1})|$比较左不变与右不变（@prop:lhaa-modular）。紧群、半单群、连通幂零群和离散群都是单模的（@prop:lhaa-unimodular）。
- 坐标取第一类时，密度为 $|\det\beta(\operatorname{ad} X)|$，其中 $\beta(z) = (1 - e^{-z})/z$（@prop:lhaa-exp-density）。
- $G/H$有不变测度，当且仅当 $\Delta_G = \Delta_H$ 在 $H$ 上成立。此时 $\int_G = \int_{G/H}\int_H$（@thm:lhaa-quotient-measure）。
- 紧群的表示有不变内积（@thm:lhaa-averaging），并且它是不可约表示的直和（@cor:lhaa-complete-reducibility）。矩阵构成的紧群共轭于正交矩阵群（@prop:lhaa-orthogonal）。
- 紧群的代数是具有不变内积的代数：它是一个中心加上一个基灵型负定的理想（@thm:lhaa-compact-algebra）。
- 对正态随机元素做 Gram–Schmidt 正交化给出 $\mu_{O(n)}$（@prop:lhaa-qr），一串反射也给出同样的结果（@alg:lhaa-subgroup）。$\mathbb{R}^4$ 中一个正态随机向量给出随机旋转（@alg:lhaa-random-rotation）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R(\mathbf{n}, \theta)$ | 绕$\mathbf{n}$转$\theta$角的旋转 | @sec:lhaa-opening |
| $\lvert\omega\rvert$ | 最高次形式 $\omega$ 的测度 | @sec:lhaa-existence |
| $\mu_G$、$dg$ | $G$ 上的一个左哈尔测度 | @sec:lhaa-existence |
| $\Delta_G$ | $G$的模函数 | @sec:lhaa-modular |
| $j(X)$ | $\mu_G$ 在第一类坐标下的密度 | @sec:lhaa-formulas |
| $f^H$ | $f$ 在陪集 $gH$ 上的积分 | @sec:lhaa-quotients |
| $\ell(p, \varphi)$ | 直线 $x_1\cos\varphi + x_2\sin\varphi = p$ | @sec:lhaa-quotients |
| $V^G$ | 表示 $V$（群为 $G$）的不变向量 | @sec:lhaa-averaging |
