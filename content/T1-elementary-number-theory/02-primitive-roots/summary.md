---
title: 本章小结
---

- 单位$\operatorname{ord}_n(a)$的阶是满足$a^k \equiv 1 \pmod n$的最小整数$k \geq 1$。于是$a^m \equiv 1$当且仅当$\operatorname{ord}_n(a) \mid m$。因此，这个阶整除$\varphi(n)$（@prop:ord-divides），并且$a^j$的阶为$\operatorname{ord}_n(a)/\gcd(j, \operatorname{ord}_n(a))$（@prop:ord-order-of-power）。
- 在模素数$p$下，每个$d \mid p - 1$都是恰好$\varphi(d)$个单位的阶（@prop:ord-count-of-order-d），原因是$\sum_{d \mid n} \varphi(d) = n$（@thm:ord-sum-phi），并且$x^d \equiv 1$至多有$d$个根。
- 模$n$的原根是一个阶为$\varphi(n)$的单位。每个素数都有$\varphi(p - 1)$个原根（@thm:ord-primitive-p）。一个单位$g$是原根，当且仅当对每个素数$q \mid p - 1$都有$g^{(p-1)/q} \not\equiv 1$（@prop:ord-test）；@alg:ord-primitive-root可以找到最小的原根。
- 模$n$的原根存在的充要条件是：$n$为 2、4、$p^k$或$2p^k$，且$p$为奇素数（@thm:ord-which-n）。一个模$p$的原根在绝大多数情形下可提升到$p^2$，并进一步提升到每个$p^k$（@prop:ord-lift-prime-power）。在模$2^k$且$k \geq 3$时，每个单位都是$\pm 5^j$（@prop:ord-two-power）。
- 指数$\operatorname{ind}_g(a)$可以把乘法变成模$p - 1$下的加法（@prop:ord-index-rules）。借助指数可知，$x^k \equiv a$有解当且仅当$a^{(p-1)/d} \equiv 1$，其中$d = \gcd(k, p - 1)$；此时恰有$d$个解（@thm:ord-power-residue）。小步大步法能在约$\sqrt p$步内求出一个指数（@alg:ord-bsgs），迪菲-赫尔曼密钥交换的安全性也取决于求指数的计算代价。
- 卡迈克尔函数$\lambda_C(n)$是单位阶的最大值，也就是$n$的各个素数幂上相应值的最小公倍数（@prop:ord-carmichael-formula）。它整除$\varphi(n)$，且对每个单位都有$a^{\lambda_C(n)} \equiv 1$。
- 当$\gcd(n, 10) = 1$时，$1/n$的十进制循环节为$\operatorname{ord}_n(10)$（@prop:ord-decimal-period）。阿廷猜想断言：除$-1$和平方数以外，每个$a$都是模无穷多个素数的原根；截至 2026 年 12 月，尚无经过同行评审的证明。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{ord}_n(a)$ | 单位对$n$的阶，最小的$k$使得$a^k = 1$ | @sec:ord-order |
| $\operatorname{ind}_g(a)$ | 一个单位相对于原根的指数，其离散对数 | @sec:ord-indices |
| $\lambda_C(n)$ | 卡迈克尔函数，模 $n$ 的单位的最大阶 | @sec:ord-carmichael |
