---
title: 本章小结
---

- 质数是满足$p \geq 2$的自然数，它仅有的正因数是 1 和$p$（@def:prime）。埃拉托斯特尼筛法列出不超过$n$的所有质数，试除法检验到$\sqrt{n}$就能判断一个数是否为质数（@prop:pc-trial-division）。
- 欧几里得引理：如果一个质数整除$ab$，则它整除$a$或$b$（@thm:euclid-lemma）。它由贝祖恒等式推出。
- 质数有无穷多个（@thm:infinitely-many-primes）：$p_1 \cdots p_k + 1$的某个质因数不在列表中。但质数之间可以隔着任意长的空档（@prop:pc-prime-gaps）。
- 每个$n \geq 2$的质因数分解都是唯一的（@thm:fundamental-theorem-arithmetic）。因数、最大公因数和最小公倍数都可以从指数中读出（@prop:pc-divisors）。
- $a \equiv b \pmod{n}$表示$n \mid a - b$，即$a$和$b$有相同的余数（@def:congruence，@prop:pc-same-remainder）。剩余类是这种等价关系的$n$类（@def:residue-class）。
- 同余可以相加、相乘，并可取幂（@prop:pc-congruence-arithmetic），但只有当因数与$n$互素时，才能约去该因数（@cor:pc-cancel）。
- 整数$a$对模$n$有逆元当且仅当$\gcd(a, n) = 1$，且扩展欧几里得算法可求得该逆元（@prop:inverse-mod-n）。
- 费马：对质数$p \nmid a$，若@thm:fermat-little，则$a^{p-1} \equiv 1 \pmod{p}$。欧拉：当$\gcd(a, n) = 1$时，$a^{\varphi(n)} \equiv 1 \pmod{n}$（@prop:euler-theorem）。“平方再乘”法能快速计算高次幂（@alg:modpow）。
- 对于互素的$m$和$n$，同余式$x \equiv a \pmod{m}$和$x \equiv b \pmod{n}$有解，且在模$mn$（@thm:chinese-remainder）下唯一。所以$\varphi(mn) = \varphi(m) \varphi(n)$（@prop:pc-phi-multiplicative）。
- RSA 公开$n = pq$和$e$，并保密$d$和$ed \equiv 1 \pmod{(p-1)(q-1)}$。于是$m^{ed} \equiv m \pmod{n}$（@prop:pc-rsa-correct），其安全性依赖于“分解因数很难”这一假设。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a \equiv b \pmod{n}$ | $a$与$b$模$n$同余，即$n$整除$a - b$ | @sec:congruences |
| $\mathbb{Z}_n$ | 模$n$的整数，$\mathbb{Z}$关于模$n$同余的商集 | @sec:congruences |
| $\varphi(n)$ | 欧拉 φ 函数：满足$1 \leq k \leq n$且与$n$互素的$k$的个数 | @sec:fermat-euler |
