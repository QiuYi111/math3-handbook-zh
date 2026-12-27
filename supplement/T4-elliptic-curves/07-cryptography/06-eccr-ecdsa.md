---
title: 签名
---

> 本节为节选，部分内容未收录。

签名让任何人都能检查一条消息是否来自秘密的持有者，而无需得知该秘密。曲线上广泛使用的方案是 ElGamal 签名的一种变体，由 NIST 标准化 [@fips1864]。

## 算法

固定$\mathbb{F}_p$上的曲线$E$和阶为素数$N$的点$G$。先把消息哈希为一个模$N$的整数$h$；对 Go 中的玩具群，$h$是消息的 SHA-256 值对$N$取模。对点$R$，把$x(R)$当作$[0, p - 1]$中的整数。

::: definition def:eccr-ecdsa (ECDSA 签名方案)
在**椭圆曲线数字签名算法**中，秘密密钥是满足$1 \leq d < N$的整数$d$，公钥是$Q = dG$。

1. 要对$h$签名，随机选取满足$1 \leq k < N$的随机数$k$。令$r = x(kG) \bmod N$和$s = k^{-1}(h + rd) \bmod N$。如果$r = 0$或$s = 0$，则选取新的$k$。签名为$(r, s)$。
2. 要验证$h$上的$(r, s)$，检查$1 \leq r, s < N$是否成立。取$w = s^{-1} \bmod N$、$u_1 = hw \bmod N$和$u_2 = rw \bmod N$。当$X = u_1 G + u_2 Q$是仿射点且$x(X) \bmod N = r$时，接受签名。
:::

::: proposition prop:eccr-ecdsa-correct (签名可以验证)
由@def:eccr-ecdsa使用秘密$d$生成的签名$(r, s)$能通过公开密钥$Q = dG$的验证。
:::

证明是@exr:eccr-ecdsa-proof。就目前所知，只有持有$d$的人才能生成$s$：还没有人知道比求解离散对数更快的伪造方法。

::: example ex:eccr-ecdsa-small (对$\mathbb{F}_{97}$的签名)
取$\mathbb{F}_{97}$上的$y^2 = x^3 + x + 4$。它有 89 个点，而 89 是素数，所以$G = (0, 2)$的阶为$N = 89$。令$d = 13$，于是$Q = 13G = (41, 75)$。

用$k = 20$对$h = 50$签名：$kG = (61, 58)$，所以$r = 61$。然后$k^{-1} = 49$，因为$20 \cdot 49 = 980 = 11 \cdot 89 + 1$。所以$s = 49(50 + 61 \cdot 13) = 49 \cdot 843 \equiv 49 \cdot 42 = 2058 \equiv 11 \pmod{89}$。签名为$(61, 11)$。

验证：$w = 11^{-1} = 81$，因为$11 \cdot 81 = 891 = 10 \cdot 89 + 1$。然后计算$u_1 = 50 \cdot 81 \bmod 89 = 45$和$u_2 = 61 \cdot 81 \bmod 89 = 46$。现在计算$45G = (4, 13)$和$46Q = (38, 20)$，它们的和是$(61, 58)$。其$x$坐标为$61 = r$，所以签名通过验证。
:::
















## 实际使用的曲线

如今，大多数椭圆曲线流量都使用两条曲线。

NIST 的 P-256 曲线是定义在$\mathbb{F}_p$上的$y^2 = x^3 - 3x + b$，其中
$$ p = 2^{256} - 2^{224} + 2^{192} + 2^{96} - 1, $$ {#eq:eccr-p256}
以及固定的 256 位$b$[@fips1864]。群$E(\mathbb{F}_p)$的阶为素数$N$，所以余因子为 1。选择$a = -3$可在@eq:eccr-jacobian-double的倍点公式中省去一次乘法。$p$的特殊形式使模$p$约简很便宜。

Bernstein 的 Curve25519 是定义在$\mathbb{F}_p$上的$y^2 = x^3 + 486662x^2 + x$，其中$p = 2^{255} - 19$[@bernstein2006]。它采用蒙哥马利形式，专为只使用$x$坐标的@sec:eccr-scalar梯子法而设计。它的群有$8\ell$个点，其中
$$ \ell = 2^{252} + 27742317777372353535851937790883648493 $$ {#eq:eccr-25519}
是素数，基点的$x = 9$，阶为$\ell$。它的常数由公开规则选出，即满足所需性质的最小$A$。这消除了人们对常数来自来路不明的种子的曲线所存有的疑虑。

点不必完整发送。给定$x$，方程将$y^2 = c$确定为$c = x^3 + ax + b$，所以$y$是两个平方根之一。这两个平方根是$y$和$p - y$，一个为偶数，一个为奇数。因此，$x$和$y$的奇偶性就能确定这个点，只需 32 字节和一个比特，而不是 64 字节。对于 P-256，$p \equiv 3 \pmod 4$，接收方如下求出平方根：
$$ z = c^{(p + 1)/4} \bmod p . $$ {#eq:eccr-sqrt}
确实，$c$是平方数，所以由欧拉判别法（@thm:qres-euler-criterion）得$c^{(p - 1)/2} = 1$，并且$z^2 = c \cdot c^{(p - 1)/2} = c$。接收方保留$z$或$p - z$，即奇偶性与所发送相符的那一个。对于 P-256 的基点，平方根$z$就是$y$本身，它是奇数。

以下是 Go 中的玩具版本。它的群是定义在 61 位素数$2^{61} - 1$上的曲线，其点数是一个素数。

```go file=examples/T4/ecc/toy.go region=ecdsa
// Sign signs the hash h with the secret d and the nonce k, which must be
// random in [1, N - 1] and never used twice: r = x(kG) mod N and
// s = (h + rd)/k mod N.
func (g Group) Sign(d, h, k *big.Int) (Signature, error) {
    r := new(big.Int).Mod(g.Mul(k, g.G).X, g.N)
    s := new(big.Int).Mul(r, d)
    s.Add(s, h).Mul(s, new(big.Int).ModInverse(k, g.N)).Mod(s, g.N)
    if r.Sign() == 0 || s.Sign() == 0 {
        return Signature{}, ErrBadNonce
    }
    return Signature{r, s}, nil
}

// Verify checks a signature of h for the public key Q: with w = 1/s,
// the point (hw)G + (rw)Q must have x-coordinate r modulo N.
func (g Group) Verify(Q Point, h *big.Int, sig Signature) bool {
    if sig.R.Sign() <= 0 || sig.R.Cmp(g.N) >= 0 || sig.S.Sign() <= 0 || sig.S.Cmp(g.N) >= 0 {
        return false
    }
    w := new(big.Int).ModInverse(sig.S, g.N)
    u1 := new(big.Int).Mul(h, w)
    u2 := new(big.Int).Mul(sig.R, w)
    X, err := g.E.Add(g.Mul(u1, g.G), g.Mul(u2, Q))
    if err != nil || X.Inf {
        return false
    }
    return new(big.Int).Mod(X.X, g.N).Cmp(sig.R) == 0
}
```

::: pitfall pit:eccr-toy-not-secure (玩具代码并不安全)
Go 中的玩具群并不安全。其阶接近$2^{61}$，所以@sec:eccr-attacks的 rho 方法大约在$2^{31}$步内就能找到密钥，在笔记本电脑上只需几分钟。代码还会泄漏计时信息，并且由调用方提供随机数。只用它来检验公式，绝不要用它来签名任何东西。
:::

::: check chk:eccr-ecdsa
1. 在@ex:eccr-ecdsa-small中，检查由$k^{-1} = 49$、$h = 50$、$r = 61$和$d = 13$是否可以得到$s = 11$。
2. 为什么验证会拒绝$s = 0$，而$w$会是什么？

:::
