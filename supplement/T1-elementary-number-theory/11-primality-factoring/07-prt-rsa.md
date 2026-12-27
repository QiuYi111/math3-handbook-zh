---
title: 重访 RSA
---

> 本节为节选，部分内容未收录。

F1 根据费马定理（@prop:pc-rsa-correct）构建了 RSA。一把密钥由以下几部分组成：由素数$p \neq q$构成的$n = pq$；公开指数$e$；以及满足$ed \equiv 1 \pmod{(p - 1)(q - 1)}$的秘密指数$d$。消息$m$以$c = m^e \bmod n$的形式发送，且$m = c^d \bmod n$。本章提供了 F1 所假设的内容：一种寻找大素数的方法，一种快速解密方法，以及一份说明什么会破坏该方案的论述。

## 生成密钥

2048 位的模数需要两个 1024 位的素数。根据第 10 章的素数定理，$2^{1024}$附近的一个随机数是素数的概率约为$1/(1024 \log 2) \approx 1/710$，所以一个随机奇数是素数的概率约为$1/355$。程序随机抽取 1024 位的奇数，丢弃含有小素因子的数，再对其余的数运行@alg:prt-miller-rabin。做$t$轮时，@thm:prt-miller-rabin把合数通过检验的概率上界为$4^{-t}$。程序包`rsa`接收$e = 65537$以及满足$p \not\equiv 1 \pmod e$的素数，使得$\gcd(e, (p - 1)(q - 1)) = 1$。

## 用中国剩余定理解密

密钥的所有者知道$p$和$q$，并且可以分别对它们取模进行计算。

::: proposition prop:prt-rsa-crt (用中国剩余定理解密)
设$n = pq$，其中$p \neq q$是素数；设$d_p = d \bmod (p - 1)$和$d_q = d \bmod (q - 1)$，并设$q' = q^{-1} \bmod p$。对$c$，令
$$
m_1 = c^{d_p} \bmod p, \qquad m_2 = c^{d_q} \bmod q, \qquad h = q'(m_1 - m_2) \bmod p .
$$
那么$m = m_2 + hq$是$c^d \bmod n$。
:::

::: proof
如果$p \nmid c$，则$c^{p-1} \equiv 1 \pmod p$，且$d \equiv d_p \pmod{p - 1}$给出$c^d \equiv c^{d_p} \pmod p$。如果$p \mid c$，两边都为 0。所以$c^d \equiv m_1 \pmod p$，同样$c^d \equiv m_2 \pmod q$。现在$m \equiv m_2 \pmod q$，并且$m \equiv m_2 + q q'(m_1 - m_2) \equiv m_1 \pmod p$。另外$0 \leq m \leq (q - 1) + (p - 1)q = n - 1$。由@thm:zn-crt-map，$m = c^d \bmod n$。
:::

::: algorithm alg:prt-rsa-crt (用中国剩余定理的 RSA 解密)
1. 已知$c$和秘密$p$、$q$、$d_p$、$d_q$及$q'$
2. 令$m_1 = c^{d_p} \bmod p$和$m_2 = c^{d_q} \bmod q$
3. 令$h = q'(m_1 - m_2) \bmod p$
4. 返回$m_2 + hq$
:::

```go file=examples/T1/rsa/rsa.go region=crt
// DecryptCRT returns c^D mod N with two powers of half the size:
// m1 = c^DP mod P and m2 = c^DQ mod Q. Garner's form of the Chinese
// remainder theorem joins them: m = m2 + Q h with h = QInv (m1 - m2) mod P.
func (k *Key) DecryptCRT(c *big.Int) *big.Int {
    m1 := new(big.Int).Exp(c, k.DP, k.P)
    m2 := new(big.Int).Exp(c, k.DQ, k.Q)
    h := new(big.Int).Sub(m1, m2)
    h.Mul(h, k.QInv).Mod(h, k.P)
    return h.Mul(h, k.Q).Add(h, m2)
}
```

对@ex:pc-rsa-small的密钥，取$p = 61$、$q = 53$、$d = 2753$和$c = 2790$，得到$d_p = 53$、$d_q = 49$和$q' = 38$。于是$m_1 = 2790^{53} \bmod 61 = 4$、$m_2 = 2790^{49} \bmod 53 = 12$、$h = 38 \cdot (4 - 12) \bmod 61 = 1$以及$m = 12 + 53 = 65$，正是 F1 中的消息。

由@prop:prt-power-cost，一次幂运算的代价大约是位数立方的量级。两个幂各自的位数减半、指数长度减半，所以每个的代价约为完整幂运算的$1/8$，两者合计为$1/4$。@fig:prt-rsa-crt比较了这两种方法。在 Go 中，对 2048 位，一次解密用普通方法需要 9.1 ms，用中国剩余定理需要 3.1 ms。增益约为 3，略低于计数所预测的值。

::: figure fig:prt-rsa-crt {fig=t1-prt-rsa-crt width=0.95}
两种解密方法。上：一次幂运算$c^d \bmod n$，模数和指数均为$2k$位，代价为 1。下：两次幂运算$c^{d_p} \bmod p$和$c^{d_q} \bmod q$，各$k$位，代价为$1/8 + 1/8$，由中国剩余定理合并。
:::












::: check chk:prt-rsa
1. 在上面的例子中验证$d_p$、$d_q$和$q'$。

3. 为什么只有密钥的所有者才能用@alg:prt-rsa-crt解密？
:::
