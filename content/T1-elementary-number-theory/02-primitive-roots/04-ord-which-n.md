---
title: 哪些模数具有原根
---

@fig:ord-orders-table展示了模 9、18 和 2、4 的原根，但对 8、12、15、16 和 20 则没有原根。本节说明这一规律。我们从素数 $p$出发，过渡到其幂次 $p^k$，再进一步得到 $2p^k$，然后证明除了这些情况外，其他模数均无原根。

## 从 p 到它的幂

从$p$到$p^k$这一步，靠的是用二项式定理做一次计算。

::: proposition prop:ord-lift-step (把 1 加素数幂的倍数，再取 p 次方)
设$p$是质数，$m \geq 1$，且$x = 1 + p^m u$，其中$p \nmid u$。如果$p$是奇数，或者$p = 2$且$m \geq 2$，那么$x^p = 1 + p^{m+1} u'$，其中$p \nmid u'$。
:::

::: proof
由二项式定理，
$$
x^p = 1 + p \cdot p^m u + \binom{p}{2} p^{2m} u^2 + \sum_{i=3}^{p} \binom{p}{i} p^{im} u^i.
$$
第二项是$p^{m+1} u$。当$p$为奇数时，$p$整除$\binom{p}{2}$，所以第三项能被$p^{2m+1}$整除，而$2m + 1 \geq m + 2$。含$i \geq 3$的各项都能被$p^{3m}$整除，而$3m \geq m + 2$。所以$x^p = 1 + p^{m+1}(u + pt)$，其中$t$是整数，且$p \nmid u + pt$。当$p = 2$时，和为$x^2 = 1 + 2^{m+1} u + 2^{2m} u^2 = 1 + 2^{m+1}(u + 2^{m-1} u^2)$；当$u$为奇数且$m \geq 2$时，$u + 2^{m-1} u^2$是奇数。
:::

::: proposition prop:ord-lift-prime-power (模奇素数幂的原根)
设$p$为奇素数，$g$为模$p$的原根。

1. 如果$g^{p-1} \not\equiv 1 \pmod{p^2}$，那么对每个$k \geq 1$，$g$都是模$p^k$的原根。
2. 如果$g^{p-1} \equiv 1 \pmod{p^2}$，那么$g + p$是模$p$的原根，且$(g + p)^{p-1} \not\equiv 1 \pmod{p^2}$。

所以$p^k$对每一个$k \geq 1$都有原根。
:::

::: proof
1. 写出$g^{p-1} = 1 + pu$。那么$p \nmid u$，因为$g^{p-1} \not\equiv 1 \pmod{p^2}$。应用@prop:ord-lift-step共$j$次，得到$g^{(p-1)p^j} = 1 + p^{j+1} u_j$，其中$p \nmid u_j$。现在设$d$为$g$模$p^k$的阶。由$g^d \equiv 1 \pmod{p^k}$得到$g^d \equiv 1 \pmod p$，所以$p - 1$整除$d$。另外，$d$整除$\varphi(p^k) = p^{k-1}(p - 1)$。所以$d = (p - 1)p^j$，其中$j \leq k - 1$。但$g^{(p-1)p^j} \equiv 1 \pmod{p^k}$要求$j + 1 \geq k$。因此$j = k - 1$，并且$d = \varphi(p^k)$。
2. 由二项式定理，$(g + p)^{p-1} \equiv g^{p-1} + (p - 1) g^{p-2} p \equiv 1 - p g^{p-2} \pmod{p^2}$，且$p g^{p-2} \not\equiv 0 \pmod{p^2}$，因为$p \nmid g$。$g + p$模$p$的类等价于$g$，所以它是模$p$的原根。
:::

::: pitfall pit:ord-lift-fails (模p的原根在模p的平方下可能失效)
第 2 种情况确实会发生，但很罕见。10 是模 487 的原根，而且$10^{486} \equiv 1 \pmod{487^2}$。所以 10 模$487^2$的阶是 486，而不是$\varphi(487^2) = 486 \cdot 487$；因此$10 + 487 = 497$是模 487 的每个幂的原根。对底数 2，小于$10^{15}$且满足$2^{p-1} \equiv 1 \pmod{p^2}$的素数只有 1093 和 3511。
:::

对于$2p^k$，注意$\varphi(2p^k) = \varphi(p^k)$。设$g$为模$p^k$的原根，设$h$为$g$与$g + p^k$中的奇数。则$h$是模$2p^k$的单位，且$\operatorname{ord}_{2p^k}(h) = \operatorname{lcm}(\operatorname{ord}_2(h), \operatorname{ord}_{p^k}(h)) = \operatorname{lcm}(1, \varphi(p^k)) = \varphi(2p^k)$。因此$h$是模$2p^k$的原根。例如 2 是模 9 的原根，所以$2 + 9 = 11$是模 18 的一个原根。

## 2的幂

模 2 时，单位 1 是原根；模 4 时，单位 3 是原根。从 8 开始，没有任何单位是原根。

::: proposition prop:ord-two-power (模 2 的幂的单位)
设 $k \geq 3$。每一个奇数 $a$ 都有 $a^{2^{k-2}} \equiv 1 \pmod{2^k}$，5 对模 $2^k$ 的阶为 $2^{k-2}$。每个模 $2^k$ 的单位恰好同余于其中一个数 $\pm 5^j$，且满足 $0 \leq j < 2^{k-2}$。特别地，$2^k$ 没有原根。
:::

::: proof
对奇数$a$，$a^2 - 1 = (a - 1)(a + 1)$是两个相邻偶数的乘积，所以$8 \mid a^2 - 1$。如果$x \equiv 1 \pmod{2^m}$，其中$m \geq 1$，那么$x^2 - 1 = (x - 1)(x + 1)$，且$x + 1$是偶数，所以$x^2 \equiv 1 \pmod{2^{m+1}}$。从$a^2 \equiv 1 \pmod 8$开始，反复平方$k - 3$次，得到$a^{2^{k-2}} \equiv 1 \pmod{2^k}$。

现在$5 = 1 + 2^2 \cdot 1$。把@prop:ord-lift-step用于$p = 2$，得到$5^{2^j} = 1 + 2^{j+2} u_j$，其中$u_j$为奇数。所以$5^{2^{k-3}} \not\equiv 1 \pmod{2^k}$。5 的阶整除$2^{k-2}$，但不整除$2^{k-3}$，所以是$2^{k-2}$。

$2^{k-2}$个幂$5^j$（$0 \leq j < 2^{k-2}$）两两不同，因为@prop:ord-divides；它们都$\equiv 1 \pmod 4$。它们的相反数也两两不同，并且都$\equiv 3 \pmod 4$。这样得到$2^{k-1} = \varphi(2^k)$个不同的单位，所以它们就是全部单位。最大的阶是$2^{k-2} < \varphi(2^k)$。
:::

@fig:ord-power-cycles展示了情况$k = 4$。模 16 下，5 的幂是 1、5、9、13，它们的相反数 15、11、7、3 给出其余的单位。

::: figure fig:ord-power-cycles {fig=t1-ord-power-cycles width=0.45}
模 16 的八个单位。3 的幂（蓝色）为 1、3、9、11，5 的幂（橙色）为 1、5、9、13。两个循环的长度均为 4，是 $\varphi(16) = 8$的一半，没有一个单位的阶为 8。
:::

## 主要定理

::: theorem thm:ord-which-n (哪些模数具有原根)
设 $n \geq 2$。模 $n$ 存在原根当且仅当 $n$ 为 2、4、$p^k$ 或 $2p^k$，其中 $p$ 为奇素数，$k \geq 1$ 为正整数。
:::

::: proof
对于 2 和 4，原根分别为 1 和 3；对于 $p^k$ 和 $2p^k$，我们已经证明了原根存在。其他每个 $n \geq 2$ 要么是 $2^k$，其中 $k \geq 3$，由@prop:ord-two-power可知它没有原根；要么是乘积 $n = m_1 m_2$，其中 $\gcd(m_1, m_2) = 1$、$m_1 > 2$ 且 $m_2 > 2$。事实上，当 $n$ 有两个奇素因子时，或者当 $4 \mid n$ 且 $n$ 有奇素因子时，这样的分解存在。

在第二种情况下，$\varphi(m_1)$和$\varphi(m_2)$都是偶数，因为对每一个$m > 2$，$\varphi(m)$都是偶数。令$L = \operatorname{lcm}(\varphi(m_1), \varphi(m_2))$。$\varphi(m_i)$都是偶数，因此$L \leq \varphi(m_1)\varphi(m_2)/2 < \varphi(n)$。对每个模$n$的单位$a$，欧拉定理给出$a^L \equiv 1$模$m_1$和模$m_2$，因此模$n$。所以每个阶至多为$L < \varphi(n)$。
:::

模数不超过 20 且没有原根的是 8、12、15、16 和 20，如@fig:ord-orders-table所示。以模 15 为例，$L = \operatorname{lcm}(2, 4) = 4$，每个单位都满足$a^4 \equiv 1$。

::: check chk:ord-which-n
1. 18、25、28、50、54 和 100 中，哪些有原根？
2. 2 是模 3 的一个原根。它是否也是模 9 和模 27 的原根？
3. 把 7 模 16 写成 $\pm 5^j$ 的形式。
:::
