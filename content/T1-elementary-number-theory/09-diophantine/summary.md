---
title: 本章小结
---

- 丢番图方程要求整数或有理数解（@def:dio-diophantine）。最初的方法是因式分解、同余和解的大小界限。
- $b$为偶数的本原勾股数组是$(m^2 - n^2, 2mn, m^2 + n^2)$，其中$m > n > 0$互素且奇偶性相反（@thm:dio-pythagorean）。过$(-1, 0)$的直线给出单位圆上的所有有理点（@prop:dio-rational-circle），贝格伦的三个映射把本原勾股数组排成一棵树（@alg:dio-triples）。
- 无限下降法表明，当每一个解都能导出一个更小的解时，解的集合是空集（@prop:dio-descent）。它证明了$x^4 + y^4 = z^2$没有正整数解（@thm:dio-fermat-four），因此费马大定理对$n = 4$成立（@prop:dio-flt4），且没有任何平方数是同余数（@thm:dio-right-triangle）。
- 有一个有理点的圆锥曲线有无穷多个，这些点由通过该点的直线截出（@prop:dio-conic-line）。勒让德定理通过符号和二次剩余判断$ax^2 + by^2 + cz^2 = 0$是否有非零解（@thm:dio-legendre）。
- $\mathbb{Z}[\sqrt{-2}]$中的唯一分解表明，$y^2 = x^3 - 2$只有点$(3, \pm 5)$（@prop:dio-mordell-minus-two），而二次剩余论证表明，$y^2 = x^3 + 7$没有这样的点（@prop:dio-lebesgue）。
- 费马大定理（@def:dio-flt）已由欧拉、狄利克雷、勒让德和拉梅分别对单个指数情形、由库默尔对正则素数情形加以证明，并最终由怀尔斯和泰勒于1995年完整证明。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C(\mathbb{Q})$ | 曲线 $C$ 的有理点集合 | @sec:dio-conics |
| $\mathbb{Z}[\sqrt{-2}]$ | 数的环 $a + b \sqrt{-2}$ 包含整数 $a$ 和 $b$ | @sec:dio-cubic |
