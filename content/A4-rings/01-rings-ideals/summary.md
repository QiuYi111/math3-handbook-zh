---
title: 本章小结
---

- 环是一个阿贝尔群$(R, +)$，配备一个具有单位元$1$的结合乘法，并且乘法在加法上满足左右分配律（@def:rng-ring）。当$ab = ba$时，称为交换环。规则$0a = 0$、$(-a)b = -(ab)$和$(-a)(-b) = ab$由公理推出，而$1 = 0$仅在零环中成立。
- 主要例子是数环，$\mathbb{Z}/n$，矩阵环$M_n(R)$，多项式环$R[x]$和函数环。其他例子是$\mathbb{Z}[i]$、$\mathbb{Z}[\sqrt{2}]$，四元数$\mathbb{H}$，一个集合的子集环以及乘积环$R \times S$。
- 单位有双侧逆元，且单位构成群$R^{\times}$（@prop:rng-units-group）。零因子是非零的$a$，对某个$b \neq 0$满足$ab = 0$或$ba = 0$，且它绝不是单位。在$\mathbb{Z}/n$中，每个非零$a$当$\gcd(a, n) = 1$时是单位，否则是零因子（@prop:rng-zn-unit-or-zero-divisor），而扩展欧几里得算法可求出逆元（@alg:rng-classify）。
- 一个幂零元素具有 $a^m = 0$，一个幂等元素具有 $e^2 = e$。在 $\mathbb{Z}/n$ 中，幂零元是 $n$ 的诸素因子乘积的倍数。
- 一个域是具有$1 \neq 0$的交换环，其非零元素都是单位；而除环则不要求交换性。四元数是一个不是域的除环，有限除环是一个域。
- 子环包含$1$，且对差和乘积封闭（@prop:rng-subring-test）。中心$Z(R)$是一个子环，$M_n(F)$的中心是标量矩阵的集合。
- 环同态保持和、积以及$1$（@def:rng-homomorphism）。例如模$n$的约化、在一点处的取值、复共轭，以及从$\mathbb{Z}$出发的唯一同态。它是单射当且仅当它的核是$0$，它的像是子环。
- 理想是对加法封闭的加法子群，并且在两侧都对乘以环中任意元素封闭（@def:rng-ideal）。同态的核是理想（@thm:rng-kernel-ideal）。含有单位的理想就是整个环。
- 在交换环中，$(a_1, \dots, a_n)$是包含$a_1, \dots, a_n$的最小理想，且$(a)$是主理想。理想之间的和、交与积仍是理想，具有$IJ \subseteq I \cap J$。
- 每个$\mathbb{Z}$的理想都是$n\mathbb{Z}$（@thm:rng-ideals-of-z），而$\mathbb{Z}/n$的理想是$(d)$，其中$d$是$n$的因数（@alg:rng-ideals）。在$\mathbb{Z}$中，$(m) + (n) = (\gcd(m, n))$和$(m) \cap (n) = (\operatorname{lcm}(m, n))$。
- 具有$1 \neq 0$的交换环是域当且仅当它的理想只有$0$和自身（@thm:rng-field-ideals）。因此，从域到非零环的同态是一一对应的。矩阵环$M_n(F)$仅有这两个双边理想，但它有其他的左理想，因而不是域。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Z}/n$ | 整数模 $n$ 的环 | @sec:rng-rings |
| $M_n(R)$ | $R$上元素的$n \times n$矩阵 | @sec:rng-examples |
| $R[x]$ | $x$中的多项式，系数在交换环$R$中 | @sec:rng-examples |
| $\mathbb{Z}[i]$ | 高斯整数 $a + bi$，其中 $a$ 和 $b$ 是整数 | @sec:rng-examples |
| $\mathbb{H}$ | 四元数 $a + bi + cj + dk$，其中 $a$、$b$、$c$、$d$ 是实数 | @sec:rng-examples |
| $R^{\times}$ | 环 $R$ 的单位群 | @sec:rng-units |
| $Z(R)$ | 环 $R$ 的中心 | @sec:rng-subrings |
| $\ker \varphi$ | 环同态的核 | @sec:rng-homomorphisms |
| $\operatorname{im} \varphi$ | 环同态的像 | @sec:rng-homomorphisms |
| $(a)$ | 由$a$生成的理想 | @sec:rng-ideals |
| $(a_1, \dots, a_n)$ | 由$a_1, \dots, a_n$生成的理想 | @sec:rng-ideals |
