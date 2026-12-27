---
title: 本章小结
---

- 整环是有$1 \neq 0$且无零因子的交换环（@def:idom-domain）。在整环中可以消去非零因子（@prop:idom-cancellation），次数为$n$的多项式至多有$n$个根（@prop:idom-roots）。$\mathbb{Z}/n$是整环当且仅当$n$是素数；有限整环是域（@thm:idom-finite-domain-field）。
- 二次整数环$\mathbb{Z}[\sqrt d]$的范数是$N(a + b\sqrt d) = a^2 - db^2$，且$N(xy) = N(x)N(y)$（@prop:idom-norm-multiplicative）。一个元素是单位当且仅当它的范数是$\pm 1$。当$d < 0$时，单位至多有四个。$\mathbb{Z}[\sqrt 2]$的单位是$\pm(1 + \sqrt 2)^n$（@prop:idom-sqrt2-units）。
- 当$d < 0$时，范数把一个元素的因子限制在有限多个候选之中（@alg:idom-factor-norm）。在$\mathbb{Z}[\sqrt{-5}]$中，$6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$有两种不同的因式分解。
- 整环的特征是$0$或素数$p$（@thm:idom-characteristic）。有限整环有$p^k$个元素（@cor:idom-finite-domain-size）。
- 在特征为素数$p$的交换环中，$(a + b)^p = a^p + b^p$。所以弗罗贝尼乌斯映射$\operatorname{Fr}(a) = a^p$是环同态，在整环上是单射，在有限域上是满射（@prop:idom-frobenius-hom）。它在$\mathbb{F}_p$上是恒等映射，这就是费马小定理（@cor:idom-fermat）。
- 对于整环$R$，满足$(a, b)$、具有$b \neq 0$的数对，在关系$ad = bc$下得到分式域$\operatorname{Frac} R$（@thm:idom-fraction-field）。它从$\mathbb{Z}$得到$\mathbb{Q}$，从$F[x]$得到$F(x)$，从$\mathbb{Z}[i]$得到$\mathbb{Q}(i)$。当环有零因子时，这个构造不成立。
- 每一个从整环$R$到域$K$的单同态都以唯一的方式延拓到$\operatorname{Frac} R$（@thm:idom-universal）。所以$\operatorname{Frac} R$是包含$R$的最小域（@cor:idom-smallest-field）。
- 对于乘法集 $S$ 且满足 $0 \notin S$ 的情形，分数环 $S^{-1}R$ 仅将 $S$（@def:idom-ring-of-fractions）中的元素取逆。例子是 $\mathbb{Z}[\tfrac12]$ 和 $\mathbb{Z}_{(p)}$。环 $\mathbb{Z}_{(p)}$ 恰好有一个极大理想，即 $p\mathbb{Z}_{(p)}$（@prop:idom-local）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Z}[\sqrt d]$ | 数的环 $a + b \sqrt{d}$ 包含整数 $a$ 和 $b$ | @sec:idom-quadratic |
| $N(x)$ | $a^2 - d b^2$的范数 $a + b\sqrt{d}$ | @sec:idom-quadratic |
| $\operatorname{char} R$ | 环的特征 $R$ | @sec:idom-characteristic |
| $\operatorname{Fr}$ | 兰兰映射 $a \mapsto a^p$  of a ring of characteristic $p$ | @sec:idom-frobenius |
| $\operatorname{Frac} R$ | 整环的分式域 $R$ | @sec:idom-fractions |
| $S^{-1}R$ | 分数环 $R$ 的分母在 $S$ 中 | @sec:idom-localization |
| $\mathbb{Z}_{(p)}$ | 分数环 $a/b$ 与 $b$ 互素于 $p$ | @sec:idom-localization |
