---
title: 费马检验及其失效
---

由费马定理（@thm:fermat-little），素数$n$对每个满足$1 \leq a \leq n - 1$的$a$都有$a^{n-1} \equiv 1 \pmod n$。因此，只要有一个满足$a^{n-1} \not\equiv 1$的基$a$，就能证明$n$是合数，而不必找出因子。

::: algorithm alg:prt-fermat (费马检验)
1. 给定$n \geq 5$和轮数$t$
2. 重复$t$次
3. | 随机选取一个满足$2 \leq a \leq n - 2$的$a$
4. | 如果$a^{n-1} \bmod n \neq 1$，返回“合数”
5. 返回“很可能是素数”
:::

```go file=examples/T1/primality/primality.go region=fermat
// Fermat reports whether n >= 2 passes the Fermat test to the base a, that
// is, whether a^(n-1) ≡ 1 (mod n). A prime n passes for every a with
// gcd(a, n) = 1. A composite n that passes is a pseudoprime to the base a.
func Fermat(n, a uint64) bool {
    return modarith.PowMod(a, n-1, n) == 1
}
```

答案“合数”总是正确的。答案“很可能是素数”可能出错，本节其余部分说明这是怎样发生的。

## 伪素数

::: definition def:prt-pseudoprime (伪素数)
设$a \geq 2$。满足$a^{n-1} \equiv 1 \pmod n$的合数$n$称为以$a$为底数的**伪素数**。
:::

1820 年，萨吕斯（Sarrus）注意到$341 = 11 \cdot 31$是以 2 为底数的伪素数 [@sarrus1820]。事实上$2^{10} = 1024 = 3 \cdot 341 + 1$，所以$2^{340} = (2^{10})^{34} \equiv 1 \pmod{341}$。用底数 3 就能识破它，因为$3^{340} \equiv 56 \pmod{341}$。伪素数很稀少。在$10^6$以下有 78498 个素数，而以 2 为底数的伪素数只有 245 个，如@fig:prt-pseudoprimes所示。

::: figure fig:prt-pseudoprimes {fig=t1-prt-pseudoprimes width=0.85}
在$10^2 \leq x \leq 10^6$的范围内，素数个数、以 2 为底数的伪素数个数和 Carmichael 数个数随$x$变化的曲线（对数刻度）。到$10^6$为止，这三个数分别是 78498、245 和 43。最小的以 2 为底数的伪素数是 341，在$10^4$以下共有 22 个。
:::

如果$n$对某个单位$b$通不过费马检验，那么它至少对一半的单位都通不过。事实上，如果$a$是一个「骗子」，即$a^{n-1} \equiv 1$，那么$(ab)^{n-1} \equiv b^{n-1} \not\equiv 1$。所以$a \mapsto ab$把骗子一一对应到另外的单位上，骗子至多有$\varphi(n)/2$个。这样@alg:prt-fermat每多做一轮，出错的机会就减半。麻烦在于，有些合数根本没有这样的$b$。

## Carmichael 数

::: definition def:prt-carmichael (Carmichael 数)
**Carmichael 数**是指这样的合数$n$：对每个满足$\gcd(a, n) = 1$的$a$，都有$a^{n-1} \equiv 1 \pmod n$。
:::

由@def:ord-carmichael，合数$n$是 Carmichael 数，当且仅当$\lambda_C(n) \mid n - 1$。Korselt 在 1899 年发现了下面的检验，即**Korselt 判别法**，当时还没有任何一个这样的数被找到 [@korselt1899]。

::: theorem thm:prt-korselt (Korselt 判别法)
合数$n$是 Carmichael 数，当且仅当$n$无平方因子，且对每个素数$p \mid n$都有$p - 1 \mid n - 1$。
:::

::: proof
由@prop:ord-carmichael-formula，$\lambda_C(n)$是那些恰好整除$n$的素数幂$p^e$所对应的$\lambda_C(p^e)$的最小公倍数。因此，$\lambda_C(n) \mid n - 1$当且仅当每个$\lambda_C(p^e)$都整除$n - 1$。

设$n$为偶数。偶合数$n$必被 4 整除，或被某个奇素数$p$整除，于是$\lambda_C(4) = 2$，或对$e \geq 3$有$\lambda_C(2^e) = 2^{e-2}$，或$\lambda_C(p^e) = p^{e-1}(p - 1)$为偶数。所以$\lambda_C(n)$为偶数，不整除奇数$n - 1$，故$n$不是 Carmichael 数。Korselt 条件也不成立：要么$n$不是无平方因子的，要么$p - 1$为偶数且不整除$n - 1$。

设$n$为奇数。每个$\lambda_C(p^e) = p^{e-1}(p - 1)$整除$n - 1$，当且仅当$e = 1$且$p - 1 \mid n - 1$，因为$p \mid n$不能整除$n - 1$。
:::

数$561 = 3 \cdot 11 \cdot 17$无平方因子，且$2$、$10$和$16$都整除$560$。所以 561 是 Carmichael 数，也是最小的一个。Carmichael 在 1910 年公布了它 [@carmichael1910]，接下来的两个是$1105 = 5 \cdot 13 \cdot 17$和$1729 = 7 \cdot 13 \cdot 19$。Korselt 判别法还表明，Carmichael 数是奇数，并且至少有三个素因子（@exr:prt-carmichael-shape）。在$10^6$以下共有 43 个。1994 年，Alford、Granville 和 Pomerance 证明了这样的数有无穷多个，而且事实上对所有充分大的$x$，在$x$以下多于$x^{2/7}$个 [@alford1994]。

对于 Carmichael 数，费马检验只有在底数$a$满足$\gcd(a, n) > 1$时才回答「是合数」。如果$n$的素因子都很大，这样的底数就很少见，于是检验几乎总是回答「很可能是素数」。接下来两节会补救这一点。

::: check chk:prt-fermat
1. 15 是以 4 为基的伪素数吗？是以 2 为基的呢？
2. 用 Korselt 判别法判断$2821 = 7 \cdot 13 \cdot 31$是否为 Carmichael 数。
3. 计算$\lambda_C(561)$，并检验它整除 560。
:::
