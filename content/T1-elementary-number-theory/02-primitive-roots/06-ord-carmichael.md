---
title: 卡迈克尔函数
---

模 15 没有原根，尽管$\varphi(15) = 8$，每个单位仍满足 $a^4 \equiv 1$。对于没有原根的模数，欧拉定理给出的指数太大。最好的指数有个名字。

::: definition def:ord-carmichael (卡迈克尔函数)
设 $n \geq 2$。**卡迈克尔函数** $\lambda_C(n)$ 是使 $a^e \equiv 1 \pmod n$ 对模 $n$ 的每个单位 $a$ 成立的最小 $e \geq 1$。
:::

多数书写作$\lambda(n)$。本书写作$\lambda_C(n)$，因为第五章用$\lambda(n)$表示刘维尔函数。由@prop:ord-divides可知，$a^e \equiv 1$对所有单位成立，当且仅当每个阶都整除$e$。所以$\lambda_C(n)$是所有单位阶的最小公倍数，且整除$\varphi(n)$。

::: proposition prop:ord-carmichael-formula (计算卡迈克尔函数)
1. 对于奇素数 $p$ 和 $k \geq 1$，$\lambda_C(p^k) = \varphi(p^k) = p^{k-1}(p - 1)$。另外，$\lambda_C(2) = 1$，$\lambda_C(4) = 2$；当 $k \geq 3$ 时，$\lambda_C(2^k) = 2^{k-2}$。
2. 如果 $\gcd(m, n) = 1$，那么 $\lambda_C(mn) = \operatorname{lcm}(\lambda_C(m), \lambda_C(n))$。
3. 某个模 $n$的单位的阶是 $\lambda_C(n)$。

所以当且仅当$n$存在原根时，$\lambda_C(n) = \varphi(n)$成立。
:::

::: proof
1. 当$n$存在原根时，其阶$\varphi(n)$是其中一个阶，因此$\lambda_C(n) = \varphi(n)$。对于$2^k$，其中$k \geq 3$，每个单位都有$a^{2^{k-2}} \equiv 1$，且5的阶为$2^{k-2}$，由@prop:ord-two-power可知。
2. 由@thm:zn-crt-map可知，模$mn$的单位对应于一个模$m$的单位与一个模$n$的单位的组合。一个单位$a$具有$a^e \equiv 1 \pmod{mn}$当且仅当它在模$m$和模$n$下均满足$a^e \equiv 1$。因此，$a^e \equiv 1$对所有模$mn$的单位成立，当且仅当$\lambda_C(m) \mid e$和$\lambda_C(n) \mid e$成立。
3. 写出$n = q_1 \cdots q_r$的素数幂因子$q_i$，且这些因子两两互素。由第1部分可知，每个$q_i$都有一个单位$g_i$，其阶为$\lambda_C(q_i)$。根据中国剩余定理，存在一个$a$，使得对每个$i$都有$a \equiv g_i \pmod{q_i}$。该元素对模$n$的阶是其对各个$q_i$的阶的最小公倍数，由第2部分知该值为$\lambda_C(n)$。

最后一个结论由第3部分得出：$\lambda_C(n) = \varphi(n)$说明某个单位的阶为$\varphi(n)$。
:::

一些数值：

$$
\begin{array}{c|ccccccccc} n & 8 & 12 & 15 & 16 & 20 & 24 & 65 & 105 & 561 \\ \hline \varphi(n) & 4 & 4 & 8 & 8 & 8 & 8 & 48 & 48 & 320 \\ \lambda_C(n) & 2 & 2 & 4 & 4 & 4 & 2 & 12 & 12 & 80 \end{array}
$$

对于$561 = 3 \cdot 11 \cdot 17$，有$\lambda_C(561) = \operatorname{lcm}(2, 10, 16) = 80$。由于80整除$560$，每个单位都满足$a^{560} \equiv 1 \pmod{561}$，就好像561是素数一样。卡迈克尔于1910年发现了这个数，第11章将研究这类会骗过费马测试的数。模24时，有$\lambda_C(24) = 2$，所以每个单位都是自己的逆元。

兰兰的函数还能给出RSA的最佳指数。如果$n = pq$且$ed \equiv 1 \pmod{\lambda_C(n)}$，那么对每个单位$m$都有$(m^e)^d \equiv m$，因为$m^{ed} = m \cdot (m^{\lambda_C(n)})^t \equiv m$。这里$\lambda_C(pq) = \operatorname{lcm}(p - 1, q - 1)$，它小于$\varphi(pq) = (p - 1)(q - 1)$，因为两个因子都是偶数。

::: check chk:ord-carmichael
1. 计算 $\lambda_C(100)$ 和 $\lambda_C(1001)$，其中 $1001 = 7 \cdot 11 \cdot 13$。
2. 求一个模15的单位，使其阶为4。
3. 证明：对每个与65互素的$a$，都有$a^{12} \equiv 1 \pmod{65}$。
:::
