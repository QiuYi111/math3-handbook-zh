---
title: 本章小结
---

- 在整环中，$b \mid a$当且仅当$(a) \subseteq (b)$，且$a \sim b$，即$a = ub$，其中单位$u$，当且仅当$(a) = (b)$（@prop:ufd-associates-ideal）。最大公因数不一定存在：$6$和$2 + 2\sqrt{-5}$在$\mathbb{Z}[\sqrt{-5}]$中没有最大公因数。
- 不可约元只有平凡的分解，素元满足欧几里得引理（@def:ufd-irreducible，@def:ufd-prime）。每个素元都是不可约元。在$\mathbb{Z}[\sqrt{-5}]$中，元素$2$不可约但不是素元，且$6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$。
- 欧几里得整环有带余除法（@def:ufd-euclidean）。环$\mathbb{Z}$、$F[x]$和$\mathbb{Z}[i]$都是欧几里得整环。在$\mathbb{Z}[i]$中，我们将$a/b$取整到最近的格点，然后$N(r) \leq N(b)/2$（@alg:ufd-gaussian-divmod）。欧几里得算法可求最大公因数和贝祖系数。
- 每个欧几里得整环都是主理想整环（@thm:ufd-euclidean-pid）。在主理想整环中，最大公因数存在且满足贝祖等式，不可约元是素元，并生成极大理想。环$\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$是主理想整环，但不是欧几里得整环。
- 唯一分解整环（UFD）是这样一种整环：其中不可约分解存在，并且在顺序和相伴元的意义下唯一（@def:ufd-ufd）。在UFD中，不可约元是素元，最大公因数存在。每个主理想整环（PID）都是UFD（@thm:ufd-pid-ufd），因为PID中的理想升链会终止。所以，域$\subset$欧几里得整环$\subset$主理想整环$\subset$唯一分解整环（UFD）$\subset$整环，且每个包含都是严格的。
- 高斯素数是：单位元$1 + i$、素数$q \equiv 3 \pmod 4$，以及素数$p = a^2 + b^2 \equiv 1 \pmod 4$的因子$a \pm bi$，其中不考虑单位元（@thm:ufd-gaussian-primes）。所以，奇素数能写成两个平方数之和，当且仅当$p \equiv 1 \pmod 4$（@thm:ufd-two-squares）。
- 因式分解在$\mathbb{Z}[\sqrt{-5}]$、$\mathbb{Z}[\sqrt{-3}]$和$\mathbb{Z}[x^2, x^3]$中不成立。在$\mathbb{Z}[\sqrt{-5}]$中，理想将其修复：以一种方式$(6) = P^2 Q Q'$。库默的理想数和狄德金的理想开创了理想理论。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a \sim b$ | $a$ 和 $b$ 相伴，即 $a = ub$，其中$u$是单位 | @sec:ufd-divisibility |
| $\gcd(a, b)$ | $a$与$b$的最大公约数 | @sec:ufd-divisibility |
