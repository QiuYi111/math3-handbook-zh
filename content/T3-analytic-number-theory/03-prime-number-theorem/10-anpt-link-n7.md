---
title: 链接：维纳定理
---

本节供阅读 N7 的读者使用。后面的章节不依赖本节。

## 一个核和所有核的均值 {#sec:anpt-n7-link link=N7}

@prop:anpt-ikehara-smooth的证明分两步。第一步证明@eq:anpt-mean-limit：对每个$\lambda > 0$，当$y \to \infty$时，平均值$\int_0^\infty B(u)\, K_\lambda(y - u)\, du$趋于$c \int_{-\infty}^\infty K_\lambda(v)\, dv$。第二步从这些平均值推出$B$本身。

N7 第 11.7 节给出了 Wiener 的一个定理，内容如下。设$B$有界，$k$是可积函数，且其傅里叶积分在任何点处都不为 0。若$B$关于核$k$的平均值趋于$c \int k$，则关于任意可积核$j$的平均值趋于$c \int j$。对于素数，$B(u) = \psi(e^u)\, e^{-u}$被@thm:cheb-bounds所界。短区间上的平均值，再加上$\psi$不减这一事实，便可推出$B(y) \to 1$，如第 4 步和第 5 步那样。

核$K_\lambda$不满足维纳定理的条件：其傅里叶积分在$\lvert t \rvert < 2\lambda$时是$1 - \frac{\lvert t \rvert}{2\lambda}$的倍数，在其他地方为 0。但我们已知所有$\lambda$时的极限，而且对每个点$t$，存在一个$\lambda$，使得$2\lambda > \lvert t \rvert$。这个核族没有公共零点，维纳定理对这样的核族也成立。
