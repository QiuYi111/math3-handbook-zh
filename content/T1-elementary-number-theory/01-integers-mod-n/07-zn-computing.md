---
title: 模 n 计算
---

第 11 章中的素性测试和 RSA 算法处理几百位的数。这些工作都靠三种运算：幂、逆元和中国剩余定理。本节为每种运算给出一个算法，计算它的步数，并展示包`modarith`的 Go 代码。下面两个小于$n < 2^{64}$的余数的乘积用`MulMod`以 128 位计算，所以不会溢出。

## 幂

计算$a^e \bmod n$叫作**模幂运算**。F1 是从右往左读取$e$的二进制数字来做的（@alg:modpow）。这里我们从左往右读取，大多数程序也是这样做的。把$e = (d_{L-1} \dots d_1 d_0)_2$写成$d_{L-1} = 1$。从左往右读取数字，得到数$1, (d_{L-1} d_{L-2})_2, \dots$，其中每个数都是前一个数的两倍，再加上新的数字。所以每读一个新数字要做一次平方；当这个数字是 1 时，还要再乘以一次$a$。

::: algorithm alg:zn-power-mod (从左往右的重复平方)
1. 给定 $a$、$n \geq 2$ 和 $e = (d_{L-1} \dots d_0)_2 \geq 1$，以及 $d_{L-1} = 1$
2. 设 $r = a \bmod n$
3. 从$i = L - 2$递减到0
4. | 将$r$替换为$r^2 \bmod n$
5. | 若$d_i = 1$，则将$r$替换为$ra \bmod n$
6. 返回 $r$，即 $a^e \bmod n$
:::

```go file=examples/T1/modarith/modarith.go region=powmod
    r := a // the power of a whose exponent is the first digit of e
    for i := bits.Len64(e) - 2; i >= 0; i-- {
        r = MulMod(r, r, n) // the exponent doubles
        if e>>uint(i)&1 == 1 {
            r = MulMod(r, a, n) // the exponent grows by 1
        }
    }
    return r
```

@fig:zn-square-multiply演示了$3^{45} \bmod 101$的算法。在二进制中$45 = (101101)_2$，而$r$的指数依次经过$1, 2, 5, 11, 22, 45$。

::: figure fig:zn-square-multiply {fig=t1-zn-square-multiply width=0.95}
重复平方法用于$3^{45} \bmod 101$。$45 = (101101)_2$中每个二进制数字（除第一位外）需一次平方运算（S），而每一位为1还需一次乘以3的运算（M）。指数$1, 2, 5, 11, 22, 45$给出模101下的幂次$3, 9, 41, 94, 49, 32$：共五次平方和三次乘法。
:::

::: proposition prop:zn-power-cost (重复平方的运算量)
设$e \geq 1$有$L$个二进制数字，其中有$s$个是 1。那么@alg:zn-power-mod计算$a^e \bmod n$需要$L - 1$次平方和$s - 1$次乘法，也就是至多$2 \log_2 e$次模$n$的乘积。
:::

::: proof
设$e_i = (d_{L-1} \dots d_i)_2$是由$e$的前$L - i$位数字构成的数，即$e_{L-1} = 1$和$e_{i} = 2 e_{i+1} + d_i$。在进行$i$这一步之前，$r = a^{e_{i+1}}$。该步骤先做$r = a^{2 e_{i+1}}$，然后做$a^{2 e_{i+1} + d_i} = a^{e_i}$。因此最后得到$r = a^{e_0} = a^e$。共有$L - 1$步，每步包含一次平方，且对$s - 1$个位于首位之后的数字各进行一次乘法运算。最终$L - 1 \leq \log_2 e$，因为$2^{L-1} \leq e$，且$s \leq L$。
:::

一个有600位十进制数字的整数大约有2000位二进制数字，因此这样的指数所对应的幂运算最多需要约4000次乘法。反复平方并不总是最优方法。它通过六次乘法计算出$x^{15}$，但实际上只需五次：$x^2$、$x^3 = x^2 x$、$x^6$、$x^{12}$和$x^{15} = x^{12} x^3$。寻找最短的指数链是一个难题，但节省的运算量很小，因此程序通常采用反复平方法。

## 逆元

由@prop:inverse-mod-n可知，扩展欧几里得算法（@alg:extended-euclid）能求出$a$模$n$的逆元。我们只需要$a$的系数，所以该算法少保留一个系数。

::: algorithm alg:zn-inverse (模 n 求逆)
1. 给定 $n \geq 2$ 和 $a$
2. 设$(r_0, s_0) = (n, 0)$和$(r_1, s_1) = (a \bmod n, 1)$
3. 当 $r_1 \neq 0$
4. | 设$q = \lfloor r_0 / r_1 \rfloor$
5. | 将$(r_0, s_0, r_1, s_1)$替换为$(r_1, s_1, r_0 - q r_1, s_0 - q s_1)$
6. 若$r_0 > 1$，返回"无逆元"，因为$\gcd(a, n) = r_0$
7. 返回 $s_0 \bmod n$
:::

```go file=examples/T1/modarith/modarith.go region=inverse
    // At each step r0 ≡ s0·a and r1 ≡ s1·a (mod n).
    r0, r1 := int64(n), int64(a%n)
    s0, s1 := int64(0), int64(1)
    for r1 != 0 {
        q := r0 / r1
        r0, r1 = r1, r0-q*r1
        s0, s1 = s1, s0-q*s1
    }
    if r0 != 1 {
        return 0, false // r0 = gcd(a, n) > 1
    }
    if s0 < 0 {
        s0 += int64(n)
    }
    return uint64(s0), true
```

这些数对始终保持$r_0 \equiv s_0 a$和$r_1 \equiv s_1 a \pmod n$，所以最后得到$1 \equiv s_0 a$。对于$a = 7$和$n = 20$，余数是$20, 7, 6, 1, 0$，系数是$0, 1, -2, 3, -20$，所以$7^{-1} \equiv 3$。由@prop:div-euclid-halving可知，循环至多运行约$2 \log_2 n$次。

## 同余方程组

对于两两互素的模数$m_0, \dots, m_{k-1}$，Garner 方法逐个同余式地构造$x \equiv a_i \pmod{m_i}$的解。假设$x$已满足前$i$个同余式，模为$M = m_0 \cdots m_{i-1}$。满足这些同余式的数都是$x + vM$，下一个同余式要求$vM \equiv a_i - x \pmod{m_i}$。所以$v \equiv (a_i - x) M^{-1} \pmod{m_i}$，只需一次模小数$m_i$的求逆和一次乘法。

::: algorithm alg:zn-crt (Garner 方法)
1. 给定两两互素的$m_0, \dots, m_{k-1} \geq 2$和余数$a_0, \dots, a_{k-1}$
2. 设$x = a_0 \bmod m_0$和$M = m_0$
3. 对$i = 1$到$k - 1$循环
4. | 设 $v = (a_i - x) \cdot M^{-1} \bmod m_i$，使用 @alg:zn-inverse
5. | 将$x$替换为$x + vM$，并将$M$替换为$M m_i$
6. 返回$x$，即满足$0 \leq x < M$的解。
:::

```go file=examples/T1/modarith/modarith.go region=garner
    x, M := a[0]%m[0], m[0] // x solves the first i congruences, modulo M
    for i := 1; i < len(m); i++ {
        u, ok := Inverse(M%m[i], m[i])
        if !ok {
            return 0, false
        }
        d := (a[i]%m[i] + m[i] - x%m[i]) % m[i] // a[i] - x modulo m[i]
        v := MulMod(d, u, m[i])                 // the next mixed-radix digit
        x += v * M                              // now x ≡ a[i] (mod m[i]) too
        M *= m[i]
    }
    return x, true
```

对于孙子问题（@ex:pc-sunzi），$x \equiv 2$，$3$和$2$分别模 3、5 和 7。从$x = 2$，$M = 3$开始。然后$v \equiv (3 - 2) \cdot 3^{-1} \equiv 2 \pmod 5$，因此$x = 8$和$M = 15$。接着$v \equiv (2 - 8) \cdot 15^{-1} \equiv 1 \pmod 7$，所以$x = 8 + 15 = 23$。数$v$是$x$在混合进制$1, m_0, m_0 m_1, \dots$下的各位数字：这里$23 = 2 + 2 \cdot 3 + 1 \cdot 15$。每次求逆都是模一个较小的$m_i$，所以当模数能放进计算机的一个字时，这种方法很快。

::: check chk:zn-computing
1. @alg:zn-power-mod对$e = 1000$需要进行多少次平方和乘法运算？
2. 对$a = 11$和$n = 26$运行@alg:zn-inverse。
3. 用 Garner 方法解$x \equiv 1 \pmod 4$、$x \equiv 2 \pmod 5$、$x \equiv 3 \pmod 9$。
:::
