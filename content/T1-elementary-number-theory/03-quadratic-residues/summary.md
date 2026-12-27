---
title: 本章小结
---

- 模奇质数$p$的单位$a$是二次剩余，如果$x^2 \equiv a$有解；否则是二次非剩余。恰好一半的单位是二次剩余（@prop:qres-half）：它们是原根的偶次幂。
- 勒让德符号$\left(\frac{a}{p}\right)$的值为$1$、$-1$或$0$。由欧拉准则，$\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod p$（@thm:qres-euler-criterion），所以计算该符号需要约$2 \log_2 p$次乘法（@alg:qres-legendre），以及$\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$次（@prop:qres-multiplicative）。
- $-1$是剩余当且仅当$p \equiv 1 \pmod 4$；2是剩余当且仅当$p \equiv \pm 1 \pmod 8$（@thm:qres-supplements）。高斯引理把该符号表示为$(-1)^{\mu}$，由一个计数（@thm:qres-gauss-lemma）得到。满足$p \equiv 1 \pmod 4$的质数有无穷多个（@prop:qres-primes-4k1）。
- 对于$p \equiv 3 \pmod 4$，$a^{(p+1)/4}$是$a$的平方根。Tonelli–Shanks算法在给定一个非剩余（@thm:qres-tonelli-shanks）时，用约$(\log_2 p)^2$次乘法即可求出模任意奇质数的平方根。
- 配方可解$ax^2 + bx + c \equiv 0$，有$1 + \left(\frac{D}{p}\right)$个解。根可提升到模$p^k$；当$k \geq 3$时，奇数$d$是模$2^k$的平方，当且仅当$d \equiv 1 \pmod 8$（@prop:qres-mod-2k）。模$n$的根的个数是各质数幂的根数之积（@prop:qres-mod-n-count）。
- 当$p \nmid a$时，$\sum_x \left(\frac{x^2 + a}{p}\right) = -1$（@prop:qres-quadratic-sum），所以$x^2 + y^2 \equiv a$有$p - \left(\frac{-1}{p}\right)$个解（@prop:qres-circle-count）。最小非剩余是小于$\sqrt p + 1$的质数（@prop:qres-least-nonresidue）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\left(\frac{a}{p}\right)$ | 模奇质数$p$的$a$的勒让德符号：剩余时为1，非剩余时为$-1$，当$p$整除$a$时为0 | @sec:qres-euler |
