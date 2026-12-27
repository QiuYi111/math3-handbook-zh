---
title: 指标
---

当 $g$ 是模 $n$ 的原根时，每个单位都是 $g$ 的幂。这时指数就起对数的作用，把乘积变成和。

::: definition def:ord-index (指标)
设$g$是模$n$的原根，$a$是一个单位。数$a$以$g$为底的**指标**，是唯一的$k$，满足$0 \leq k < \varphi(n)$且$g^k \equiv a \pmod n$。记作$\operatorname{ind}_g(a)$。它也称为$a$的离散对数。
:::

::: proposition prop:ord-index-rules (指数运算规则)
设$g$为模$n$的原根，$a$、$b$为单位。则 $g^i \equiv g^j$ 当且仅当 $i \equiv j \pmod{\varphi(n)}$，并且
$$
\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g(a) + \operatorname{ind}_g(b), \qquad \operatorname{ind}_g(a^m) \equiv m \operatorname{ind}_g(a) \pmod{\varphi(n)}.
$$
:::

::: proof
第一个断言由@prop:ord-divides取$d = \varphi(n)$得到。再由$g^{\operatorname{ind}(a) + \operatorname{ind}(b)} = g^{\operatorname{ind}(a)} g^{\operatorname{ind}(b)} \equiv ab \equiv g^{\operatorname{ind}(ab)}$得到第一条规则，第二条同理。
:::

这些就是对数运算法则，指数取模 $\varphi(n)$。在计算器出现之前，对数表把乘积变成和；指标表在模 $p$ 下起同样的作用。图@fig:ord-index-table给出了 $p = 13$ 和 $g = 2$ 的两张表。

::: figure fig:ord-index-table {fig=t1-ord-index-table width=0.95}
模 13 的幂与指标。上表给出$2^k \bmod 13$，其中$k = 0, \dots, 11$。下表给出$\operatorname{ind}_2(a)$，其中$a = 1, \dots, 12$。两张表互为逆运算，就像幂表和对数表一样。
:::

::: example ex:ord-solve-with-indices (用指标解同余式)
在模 13 下，取$g = 2$，解三个同余式。指标从图@fig:ord-index-table中查得，所有指数都模 12。

1. $x^5 \equiv 7$。令 $y = \operatorname{ind}_2(x)$。则 $5y \equiv \operatorname{ind}_2(7) = 11$。5 模 12 的逆元是 5，所以 $y \equiv 55 \equiv 7$，从而 $x \equiv 2^7 \equiv 11$。验算：$11 \equiv -2$，且 $(-2)^5 = -32 \equiv 7$。
2. $x^3 \equiv 5$。于是 $3y \equiv 9 \pmod{12}$，所以 $y \equiv 3 \pmod 4$，即 $y = 3, 7, 11$。因此 $x \equiv 8, 11, 7$，共有三个解。
3. $6^x \equiv 5$。于是 $5x \equiv \operatorname{ind}_2(5) = 9$，因为 $\operatorname{ind}_2(6) = 5$。所以 $x \equiv 45 \equiv 9 \pmod{12}$。
:::

## 幂剩余

这个例子揭示了一般的规律。同余式 $x^k \equiv a$ 化为模 $\varphi(n)$ 的线性同余式 $ky \equiv \operatorname{ind}_g(a)$，由@thm:zn-linear-congruence判定是否有解。

::: definition def:ord-power-residue (幂剩余)
设$n \geq 2$且$k \geq 1$。模$n$的单位$a$叫**k 次幂剩余**，如果$x^k \equiv a \pmod n$有解；否则叫$k$次幂非剩余。
:::

::: theorem thm:ord-power-residue (幂剩余与判别法)
设$n$有原根，$a$是模$n$的单位，$k \geq 1$，$d = \gcd(k, \varphi(n))$。则$a$是$k$次幂剩余，当且仅当
$$
a^{\varphi(n)/d} \equiv 1 \pmod n,
$$
此时$x^k \equiv a$模$n$恰好有$d$个解。$k$次幂剩余类恰好有$\varphi(n)/d$个。
:::

::: proof
设$g$为原根，$b = \operatorname{ind}_g(a)$。每个解$x$都是单位，所以 $x = g^y$；由@prop:ord-index-rules，$x^k \equiv a$等价于 $ky \equiv b \pmod{\varphi(n)}$。由@thm:zn-linear-congruence，它有解当且仅当 $d \mid b$，此时$y$模$\varphi(n)$有 $d$ 个解，从而$x$有 $d$ 个解。又 $a^{\varphi(n)/d} = g^{b\varphi(n)/d}$，它等于$\equiv 1$当且仅当 $\varphi(n)$ 整除 $b\varphi(n)/d$，即 $d \mid b$。满足 $d \mid b$ 的指标$b$是$0, d, 2d, \dots$，共有$\varphi(n)/d$个。
:::

取$k = 2$，设$p$为奇素数，则$d = 2$。定理说明：$a$是模$p$的平方，当且仅当$a^{(p-1)/2} \equiv 1$。这就是欧拉准则，也是第三章的起点。单位中恰好有一半是平方。

## 计算指标：小步-大步法

要找出$\operatorname{ind}_g(h)$，可以依次计算$g, g^2, g^3, \dots$直到遇到$h$，这需要 $N - 1$ 次乘法，其中$N$是$g$的阶。**小步-大步法**只需要大约$2\sqrt{N}$步。取$m$使$m^2 \geq N$，把未知指数写成$x = im + j$，其中$0 \leq i, j < m$。于是 $g^x \equiv h$ 当且仅当
$$
g^j \equiv h \cdot (g^{-m})^i \pmod n.
$$
把 $m$ 个小步 $g^j$ 存入一张表。然后计算大步 $h, hg^{-m}, hg^{-2m}, \dots$，某一步在表中出现时停止。

::: algorithm alg:ord-bsgs (小步大步算法)
1. 给定模 $n$ 下阶为 $N$ 的单位 $g$，以及单位 $h$
2. 设$m$为一个整数，且$m^2 \geq N$
3. 当$j = 0$从$m - 1$时，把$g^j \bmod n$与$j$一起存入表中
4. 设$y = h$和$s = g^{-m} \bmod n$
5. 对于$i = 0$到$m - 1$
6. | 若$y = g^j$在表中，则返回$im + j$
7. | 将$y$替换为$ys \bmod n$
8. 返回“无解”：$h$不是$g$的幂
:::

若$h \equiv g^x$，其中$0 \leq x < N \leq m^2$，则$x = im + j$，其中$i, j < m$。在第$i$步时，值$y = hg^{-im} \equiv g^j$已在表中。所以该方法至多经过 $2m$ 次乘法和 $m$ 次查表就能找到$x$。Go 函数`DLog`用哈希表作这张表。它的测试计算模素数 1000003 的对数，并用`PowMod`验证。

```go file=examples/T1/modarith/order.go region=bsgs
    m := uint64(math.Sqrt(float64(N))) + 1
    baby := make(map[uint64]uint64, m) // g^j -> the least such j
    x := uint64(1)
    for j := uint64(0); j < m; j++ {
        if _, seen := baby[x]; !seen {
            baby[x] = j
        }
        x = MulMod(x, g, n)
    }
    step, _ := Inverse(PowMod(g, m, n), n) // a giant step multiplies by g^(-m)
    y := h % n
    for i := uint64(0); i < m; i++ {
        if j, ok := baby[y]; ok {
            return i*m + j, true // h ≡ g^(im + j)
        }
        y = MulMod(y, step, n)
    }
    return 0, false
```

图@fig:ord-bsgs演示了$2^x \equiv 3 \pmod{101}$取$m = 10$时的方法。这里$2^{10} = 1024 \equiv 14$，它的逆元是 65，因为$14 \cdot 65 = 910 = 9 \cdot 101 + 1$。

::: figure fig:ord-bsgs {fig=t1-ord-bsgs width=0.95}
$2^x \equiv 3 \pmod{101}$的小步和大步。小步（蓝色）是$2^j$，其中$j = 0, \dots, 9$。大步（橙色）从 3 开始，每次乘以$2^{-10} \equiv 65$。第七个大步是 7，正好等于小步$2^9$，所以$x = 6 \cdot 10 + 9 = 69$。
:::

## Diffie-Hellman 密钥交换

两个人，艾丽丝（兰兰）和鲍勃（本），想商定一个密钥，但外人能读到他们发送的每条消息。**迪菲-赫尔曼密钥交换**用模素数的幂运算解决了这个问题。

1. 兰兰和本公开商定一个大素数$p$和一个原根$g$。
2. 兰兰选择一个秘密$a$并发送$A = g^a \bmod p$。本选择一个秘密$b$并发送$B = g^b \bmod p$。
3. 兰兰计算$B^a$，本计算$A^b$。两者都等于$g^{ab}$，即共享密钥。

窃听者能看到$p$、$g$、$A$ 和$B$。从这些信息求密钥，目前最好的办法是计算指标$a = \operatorname{ind}_g(A)$。对于约 600 位的素数$p$，小步-大步法需要大约$10^{300}$步，即使现有更快的算法也远远太慢。另一方面，由$a$计算$A$只需几千次乘以@alg:zn-power-mod。图@fig:ord-diffie-hellman展示了一次简易的交换。

::: figure fig:ord-diffie-hellman {fig=t1-ord-diffie-hellman width=0.95}
兰兰与本的迪菲-赫尔曼交换，使用$p = 23$和$g = 5$。兰兰保留$a = 6$，并发送$A = 5^6 \bmod 23 = 8$。本保留$b = 15$，并发送$B = 5^{15} \bmod 23 = 19$。两人共同计算出密钥$19^6 \equiv 8^{15} \equiv 2$。中间框中的数字是公开的。
:::

::: check chk:ord-indices
1. 用@fig:ord-index-table求出$\operatorname{ind}_2(10)$和$\operatorname{ind}_2(12)$，并验证它们的和模12等于$\operatorname{ind}_2(10 \cdot 12 \bmod 13)$。
2. 2、5 和 8 中哪些是模 13 的立方数？
3. 在@fig:ord-diffie-hellman的交换中，兰兰改取$a = 3$，而本仍发送$B = 19$。密钥是什么？
:::
