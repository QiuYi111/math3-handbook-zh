---
title: 用小数演示 RSA
---

爱丽丝想通过互联网给鲍勃发送一个秘密数字，但任何人都能读到这些消息。爱丽丝和鲍勃从未见过面，所以他们没有共同的秘密编码。鲍勃能否告诉全世界如何给他加密消息，同时仍然只有他自己能读懂？1977年，罗恩·里维斯特、阿迪·沙米尔和伦纳德·阿德曼找到了一种方法。这种方法只用到本章的定理，如今保护着互联网上的大量通信。

## 该方案

本分三步做他的锁和密钥。

1. 他选择两个不同的素数$p$和$q$，并计算$n = pq$和$\varphi(n) = (p - 1)(q - 1)$。
2. 他选择一个指数$e$，满足$\gcd(e, \varphi(n)) = 1$。
3. 他计算$e$模$\varphi(n)$的逆元$d$（@prop:inverse-mod-n），其中$1 \leq d < \varphi(n)$。

数对$(n, e)$是本的**公钥**。他把它公开。数字$p$、$q$和$d$是他的秘密。要发送满足$0 \leq m < n$的消息$m$，爱丽丝计算
$$ c = m^e \bmod n $$
并发送 $c$。鲍勃计算 $c^d \bmod n$，下一命题表明这等于 $m$。该方案称为 **RSA**，取其三位发明者的首字母命名。

::: example ex:pc-rsa-small (一个小型的 RSA 密钥)
本选择$p = 61$和$q = 53$。于是$n = 3233$，$\varphi(n) = 60 \cdot 52 = 3120$。他选择$e = 17$，它是素数，且不整除3120。为求$d$，他运行欧几里得算法：$3120 = 183 \cdot 17 + 9$，$17 = 1 \cdot 9 + 8$，$9 = 1 \cdot 8 + 1$。倒推得$1 = 2 \cdot 3120 - 367 \cdot 17$，所以$d \equiv -367 \equiv 2753 \pmod{3120}$。验证：$17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$。

兰兰想发送$m = 65$。她用平方乘算法（@alg:modpow）算出$65^{17} \bmod 3233 = 2790$，然后发送2790。本计算$2790^{2753} \bmod 3233 = 65$。@fig:rsa-flow显示了谁知道什么。
:::

::: figure fig:rsa-flow {fig=f1-rsa-flow width=0.95}
RSA 示例。本公开$(3233, 17)$。兰兰把$m = 65$加密成$c = 65^{17} \bmod 3233 = 2790$，并通过开放通道（虚线框内）发送；任何人都能读到它。本用$d = 2753$解密。只有本知道他的框下的秘密：$p = 61$、$q = 53$和$d$。
:::

## 为什么有效

::: proposition prop:pc-rsa-correct (RSA 能正确解密)
设$p \neq q$为素数，$n = pq$，且$ed \equiv 1 \pmod{(p - 1)(q - 1)}$满足$e, d \geq 1$。那么对每个整数$m$，都有$m^{ed} \equiv m \pmod{n}$。
:::

::: proof
写成$ed = 1 + k(p - 1)(q - 1)$，其中$k \geq 0$。我们先分两种情况证明$m^{ed} \equiv m \pmod{p}$。

如果$p \mid m$，那么两边都$\equiv 0 \pmod{p}$。

如果$p \nmid m$，那么由费马小定理（@thm:fermat-little）得$m^{p-1} \equiv 1 \pmod{p}$。所以
$$ m^{ed} = m \cdot \left(m^{p-1}\right)^{k(q-1)} \equiv m \cdot 1 = m \pmod{p} . $$
同理，$m^{ed} \equiv m \pmod{q}$。于是$m^{ed}$和$m$都满足同余式组$x \equiv m \pmod{p}$，$x \equiv m \pmod{q}$。素数$p$和$q$互素，因此由@thm:chinese-remainder的唯一性可得$m^{ed} \equiv m \pmod{pq}$。
:::

::: lean prop:pc-rsa-correct
:::

所以本得到$c^d = (m^e)^d = m^{ed} \equiv m \pmod{n}$。又因为$0 \leq m < n$，余数就是$m$本身。本的三步以及爱丽丝和本的计算都是简短的程序。求幂使用@sec:fermat-euler中的程序包。

```go file=examples/F1/rsa/rsa.go region=keygen
// NewKey makes a key from two different primes p and q and an exponent e. The
// secret exponent d is the inverse of e modulo (p-1)(q-1), so e must be
// coprime to (p-1)(q-1). NewKey does not check that p and q are prime.
func NewKey(p, q, e uint64) (Key, error) {
    phi := (p - 1) * (q - 1)
    d, ok := inverse(e, phi)
    if !ok {
        return Key{}, errors.New("rsa: e has no inverse modulo (p-1)(q-1)")
    }
    return Key{N: p * q, E: e, D: d}, nil
}
```

```go file=examples/F1/rsa/rsa.go region=crypt
// Encrypt turns a message 0 <= m < N into m^E mod N. Anyone can do this.
func (k Key) Encrypt(m uint64) uint64 { return modpow.Pow(m, k.E, k.N) }

// Decrypt turns c back into c^D mod N. Only the owner of D can do this.
func (k Key) Decrypt(c uint64) uint64 { return modpow.Pow(c, k.D, k.N) }
```

## 为何被认为安全

大家都知道$n$和$e$。攻击者要求$d$，就得要知道$\varphi(n)$。如果攻击者知道$\varphi(n) = n - p - q + 1$，他就知道$p + q$和$pq$，而$p$和$q$是一个一元二次方程的根。所以求$\varphi(n)$和分解$n$一样难。当$n = 3233$时，对@prop:pc-trial-division作试除，立刻就能找到$61$。如果两个素数各有300位，$n$约有600位，目前没有已知方法能在人的一生内把它分解。不过，还没有人证明分解是困难的。RSA 的安全性只是一种信念，它建立在许多人没能找到快速方法这一点上。它不是定理。

::: pitfall pit:pc-rsa-toy
不要使用本节所述方案或Go包来保护真实数据。小质数可通过试除法迅速找到。大质数也不够安全。如果爱丽丝两次发送相同短消息，就会得到相同的$c$。如果$m$较小，则$m^e$可能小于$n$，此时普通的$e$次方根可恢复$m$。实际系统会在每条消息上添加随机填充，并遵循已发布的标准。Go包顶部的注释也说了同样的话。
:::

::: check chk:pc-rsa
1. 本选择$p = 5$、$q = 11$和$e = 3$。求$n$、$\varphi(n)$和$d$。加密$m = 2$，再把结果解密。
2. 为什么$e$必须和$\varphi(n)$互素？
3. 为什么@prop:pc-rsa-correct的证明要把$p \mid m$的情况单独处理？举出一个消息$m$，满足$0 < m < 3233$，且能被61整除。
:::
