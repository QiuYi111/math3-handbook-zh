---
title: 本章小结
---

- 一个赋值环$V$包含$K$，对每个非零元素$\alpha \in K$，它要么包含该元素本身$\alpha$，要么包含它的逆元$\alpha^{-1}$。赋值环是局部环，且是整闭的，其有限生成的理想都是主理想（@prop:dede-valuation-local）。赋值环与赋值一一对应（@prop:dede-value-group）。
- 每个域的局部子环都由该域的一个赋值环支配（@thm:dede-existence）。因此，一个环在域中的整闭包是若干赋值环的交集（@cor:dede-intersection）。
- 对于维数为$1$的诺特局部整环，以下条件等价：它是离散赋值环，它是积分闭的，它的极大理想是主理想，它的非零理想都是极大理想的幂（@thm:dede-dvr）。一个域是赋值环，但不是离散赋值环。
- 戴德金环是维数至多为$1$的诺特整闭环。对于诺特环而言，这意味着在每个非零素理想处的局部化都是离散赋值环（@prop:dede-local）。域也包含在内。
- 一个戴德金环在有限可分离扩张中的积分闭包仍是一个戴德金环（@prop:dede-closure）。因此，整数环是戴德金环。
- 一个环是戴德金环，当且仅当它的非零分式理想都可逆（@thm:dede-invertible）。此时这些理想构成一个群，且每个理想都是素理想的幂的乘积，指数为$v_{\mathfrak{p}}(I)$（@thm:dede-factorization）。
- 留数和赋值可以在有限多个素理想处指定（@prop:dede-crt）。每一个理想有两个生成元，第一个可以是任意非零元素（@prop:dede-two-generators）。
- 类群是所有非零分式理想组成的群对主分式理想子群取商所得的群。它平凡当且仅当该环是主理想整环（@prop:dede-class-trivial）。对于$\mathbb{Z}[\sqrt{-5}]$，其阶为$2$（@prop:dede-class-z-sqrt-5）。
- 一个有限生成的无挠模$M \ne 0$在戴德金整环$R$上是投射的，并同构于$R^{n-1} \oplus J$。其秩$n$和$J$的类决定了它（@thm:dede-steinitz）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N(\alpha)$ | 元素 $\alpha = a + b\sqrt d$ 在 $\mathbb{Z}[\sqrt d]$ 中的范数 $a^2 - db^2$ | @sec:dede-opening |
| $v(\alpha)$ | $\alpha$ 在赋值$v$下的值，其中$v(0) = \infty$ | @sec:dede-valuation |
| $v_{\mathfrak{p}}(I)$ | 非零素理想$\mathfrak{p}$在$I$中的指数，以及$v_{\mathfrak{p}}(\alpha) = v_{\mathfrak{p}}(\alpha A)$ | @sec:dede-dedekind，@sec:dede-fractional |
| $[a, b, c]$ | $\mathbb{Z}[\sqrt d]$的理想的赫尔米特形式，即以$a$为基的格，$b + c\sqrt d$ | @sec:dede-fractional |
| $I^{-1}$ | 非零分式理想 的逆 $\{\beta \in K : \beta I \subseteq A\}$ | @sec:dede-fractional |
| $\operatorname{Cl}(A)$ | 戴德金环的理想类群 | @sec:dede-class-group |
| $[I]$ | 非零分式理想 $I$ 在 $\operatorname{Cl}(A)$ 中的类 | @sec:dede-class-group |
| $N(I)$ | 非零理想的范数，即$A/I$的元素个数 | @sec:dede-class-group |
| $T(M)$ | $M$ 的挠子模 | @sec:dede-modules |
