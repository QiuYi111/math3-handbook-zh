---
title: 本章小结
---

- $\mathcal{O}_K$是一个戴德金环，因此每个非零理想均可唯一地表示为$K$中素理想的乘积。每个$K$中的素理想包含一个素数，且其剩余域是有限的（@prop:idfn-primes）。
- 包含即是相除（@prop:idfn-divides）。和是最大公约数，交集是最小公倍数。
- $\operatorname{N}\mathfrak{a}$是$\mathcal{O}_K/\mathfrak{a}$的元素个数（@def:idfn-norm）。它等于一个基的行列式的绝对值（@prop:idfn-norm-determinant）；当$\mathfrak{a} = (\alpha)$时，它等于$\lvert\operatorname{N}(\alpha)\rvert$（@prop:idfn-norm-principal）；它具有乘性（@thm:idfn-norm-multiplicative）。
- 仅有有限多个理想具有小于给定界限的范数（@prop:idfn-finite）。
- 每个理想都有一个赫尔米特标准形的矩阵（@def:idfn-hermite）。和、积、交集与商都是行简化运算（@alg:idfn-ideal）。在二次域中，所有理想都可以列出（@prop:idfn-quadratic-ideals）。
- $\operatorname{Cl}(K)$是理想模主理想的群，它位于从单位（@prop:idfn-exact）开始的恰当序列的末尾。如果$\mathfrak{a}^m$是主理想，且$\operatorname{Cl}(K)$的阶有限并与$m$互素，那么$\mathfrak{a}$是主理想（@lem:idfn-power-principal）。
- 对于一个虚二次域，每一个类都有一个范数至多为$\sqrt{\lvert d_K\rvert/3}$（@prop:idfn-class-bound）的理想。域$-5$、$-13$和$-26$的类群的阶分别为$2$、$2$和$6$。
- 在至多两个类的情况下，一个整数的所有不可约元素分解的长度都相同（@thm:idfn-carlitz）。
- 一个主幂为 $\mathfrak{a}^m = (\alpha)$ 的理想由较大域（@thm:idfn-ideal-numbers）中数 $\sqrt[m]{\alpha}$ 的倍数构成，这些倍数属于 $\mathcal{O}_K$。
- $y^2 + 5 = x^3$没有整数解。对于$y^2 + 26 = x^3$，类群解释了第一个证明忽略了$(3, \pm 1)$（@prop:idfn-two-equations）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $v_{\mathfrak{p}}(\mathfrak{a})$ | 素理想$\mathfrak{p}$在分数理想$\mathfrak{a}$中的指数 | @sec:idfn-dedekind |
| $\operatorname{N}\mathfrak{a}$ | 理想的范数 $\mathfrak{a}$ | @sec:idfn-norm |
| $\operatorname{Cl}(K)$ | $K$的理想类群 | @sec:idfn-classes |
| $[\mathfrak{a}]$ | 分数理想类 $\mathfrak{a}$ | @sec:idfn-classes |
| $\mathfrak{a}\mathcal{O}_L$ | $\mathcal{O}_L$的理想，由$\mathfrak{a}$生成 | @sec:idfn-ideal-numbers |
