---
title: 素性的证明
---

到目前为止的检验都是用来证明一个数是合数的。要证明$n$是素数，只要找到一个阶为$n - 1$的单位即可，因为这时$1, \dots, n - 1$全都是单位。当$n - 1$的因子已知时，可以用第 2 章的阶来检验这一点。

## Lucas 和 Pocklington

::: theorem thm:prt-lucas (Lucas 检验)
设$n \geq 2$，并设$a$是一个整数，满足$a^{n-1} \equiv 1 \pmod n$，且对每个素数$q \mid n - 1$都有$a^{(n-1)/q} \not\equiv 1 \pmod n$。那么$n$是素数。
:::

::: proof
第一个同余式使$a$成为单位。由@prop:ord-divides，它的阶整除$n - 1$，但不整除$(n - 1)/q$中的任何一个，所以这个阶是$n - 1$，如@prop:ord-test所示。由@prop:euler-theorem，这个阶也整除$\varphi(n)$，所以$n - 1 \leq \varphi(n)$。于是每个满足$1 \leq k \leq n - 1$的$k$都与$n$互素，从而$n$是素数。
:::

这就是**Lucas 检验**，Lucas 在 1876 年给出@lucas1878。它需要$n - 1$的素因子，而对于特意构造出这些因子的数，例如$k \cdot 2^m + 1$，这些因子是已知的。部分分解就够了。

::: theorem thm:prt-pocklington (Pocklington 检验)
设$n - 1 = FR$，其中$F \geq \sqrt n$，且$F$的素因子已知。假设对每个素数$q \mid F$，都存在$a_q$，满足$a_q^{n-1} \equiv 1 \pmod n$和$\gcd(a_q^{(n-1)/q} - 1, n) = 1$。那么$n$是素数。
:::

::: proof
设$p$是$n$的一个素因子，并设$q^e$恰好整除$F$。由于$p \nmid a_q^{(n-1)/q} - 1$，$a_q$模$p$的阶整除$n - 1$，但不整除$(n - 1)/q$。所以$q^e$整除这个阶，而这个阶又整除$p - 1$。因此$F \mid p - 1$，且$p > F \geq \sqrt n$。由@prop:pc-trial-division，合数$n$有一个素因子$p \leq \sqrt n$，所以$n$是素数。
:::

Pocklington 在 1914 年发表了这一检验@pocklington1914。一旦$p - 1$中约一半位数的因子已知，它就能证明素数$p$的素性。

对@sec:rcp-applications中的费马数$F_n = 2^{2^n} + 1$，$F_n - 1$是 2 的幂，所以一个底数就够了。

::: proposition prop:prt-pepin (Pépin 检验)
设$n \geq 1$。那么$F_n$是素数，当且仅当$3^{(F_n - 1)/2} \equiv -1 \pmod{F_n}$。
:::

::: proof
@sec:rcp-applications证明了素数$F_n$时的同余式。反过来，如果它成立，那么$3^{F_n - 1} \equiv 1$。$F_n - 1 = 2^{2^n}$唯一的素因子是 2，且$3^{(F_n - 1)/2} \equiv -1 \not\equiv 1$。所以由@thm:prt-lucas，$F_n$是素数。
:::

Pépin 在 1877 年给出了这一检验@pepin1877。它需要做$2^n - 1$次平方运算，每次都对$F_n$取模。**Fermat 数**$F_0, \dots, F_4$是素数；目前还不知道其他 Fermat 素数。

## Mersenne 数

由@prop:arf-mersenne-prime-exponent，$M_p = 2^p - 1$只有在$p$为素数时才可能是素数。这里$M_p + 1$是 2 的幂。卢卡斯提出了一种检验，莱默于 1930 年将其整理成最终形式，该检验用到了这一点[@lucas1878；@lehmer1930]。

::: theorem thm:prt-lucas-lehmer (Lucas-Lehmer 检验)
设$p$是奇素数。设$s_0 = 4$，并对$k \geq 0$设$s_{k+1} = s_k^2 - 2$。那么$M_p$是素数，当且仅当$M_p \mid s_{p-2}$。
:::

::: proof
我们证明$M_p \mid s_{p-2}$使$M = M_p$成为素数。@exr:prt-ll-converse证明逆命题。设$\omega = 2 + \sqrt 3$和$\bar\omega = 2 - \sqrt 3$，所以$\omega \bar\omega = 1$。由归纳法，$s_k = \omega^{2^k} + \bar\omega^{2^k}$，因为
$$
\big(\omega^{2^k} + \bar\omega^{2^k}\big)^2 - 2 = \omega^{2^{k+1}} + \bar\omega^{2^{k+1}} + 2(\omega \bar\omega)^{2^k} - 2 .
$$
假设$M$是合数，并设$q$是它的最小素因子，所以$q^2 \leq M$，且$q$是奇数。设$X$是满足$a, b \in \mathbb{Z}_q$的$a + b\sqrt 3$组成的集合，乘法按$(\sqrt 3)^2 = 3$的规则进行。它是一个有$q^2$个元素的环，所以其中至多有$q^2 - 1$个是单位。由于$q \mid s_{p-2}$，在$X$中
$$
\omega^{2^{p-2}} = -\bar\omega^{2^{p-2}}, \qquad \text{so} \qquad \omega^{2^{p-1}} = -(\omega \bar\omega)^{2^{p-2}} = -1 .
$$
所以$\omega$是$X$中的单位，且$\omega^{2^p} = 1$，$\omega^{2^{p-1}} \neq 1$，由@prop:ord-divides的论证，它的阶是$2^p$。它的幂$\omega, \omega^2, \dots, \omega^{2^p}$是互不相同的单位，所以$2^p \leq q^2 - 1 < M = 2^p - 1$，矛盾。
:::

::: algorithm alg:prt-lucas-lehmer (Lucas-Lehmer 检验)
1. 给定奇素数$p$，设$M = 2^p - 1$和$s = 4$
2. 重复$p - 2$次：用$(s^2 - 2) \bmod M$替换$s$
3. 如果$s = 0$，返回“素数”，否则返回“合数”
:::

```go file=examples/T1/primality/primality.go region=lucas-lehmer
// LucasLehmer reports whether the Mersenne number M = 2^p - 1 is prime, for
// an odd prime p. It computes s_0 = 4 and s_(k+1) = s_k^2 - 2 modulo M, and
// M is prime exactly when s_(p-2) ≡ 0 (mod M).
func LucasLehmer(p uint) bool {
    two := big.NewInt(2)
    m := new(big.Int).Lsh(big.NewInt(1), p)
    m.Sub(m, big.NewInt(1))
    s := big.NewInt(4)
    for range p - 2 {
        s.Mul(s, s).Sub(s, two).Mod(s, m)
    }
    return s.Sign() == 0
}
```

这就是**Lucas-Lehmer 检验**。@fig:prt-lucas-lehmer对$p = 7$和$p = 11$运行它。该检验需要做$p - 2$次平方运算，每次运算的对象都是$p$比特的数；而模$2^p - 1$的约简只需一次移位和一次加法。

::: figure fig:prt-lucas-lehmer {fig=t1-prt-lucas-lehmer width=0.9}
Lucas-Lehmer 检验。左：模$M_7 = 127$的项$s_0, \dots, s_5 = 4, 14, 67, 42, 111, 0$，画在由 127 个剩余类组成的圆上；$s_5 = 0$，所以 127 是素数。右：模$M_{11} = 2047 = 23 \cdot 89$的项$s_0, \dots, s_9$，最后一项是$1736 \neq 0$。
:::

自 1952 年罗宾逊用计算机找到$M_{521}$以来，大多数破纪录的质数都是通过这一检验找到的梅森质数，如@fig:prt-record-primes所示。大互联网梅森质数搜索自 1996 年起一直在用这一检验。2024 年 10 月，卢克·杜兰特找到了$M_{136279841}$，它有 41,024,320 位数字[@gimps]。

::: figure fig:prt-record-primes {fig=t1-prt-record-primes width=0.85}
已知最大质数的位数，1952 年至 2024 年，对数刻度。除一个以外，所有记录都是梅森质数；例外是 1989 年的$391581 \cdot 2^{216193} - 1$。GIMPS 从 1996 年 11 月的$M_{1398269}$起找到的记录，用第二种颜色表示。
:::

## 多项式时间内的素性判定

2002 年，阿格拉瓦尔、卡亚尔和萨克塞纳找到了一个检验，它不需要随机性，也不依赖未经证明的假设，就能判定一个数是否是素数[@agrawal2004]。它的数字运算次数至多是位数的一个幂。它依赖于恒等式$(x + a)^n \equiv x^n + a$模$n$。该恒等式对素数$n$成立，检验时只需对小$r$在模$x^r - 1$下进行核验。他们的检验是理论上的里程碑，但在实践中，它比上面的检验慢得多。

::: check chk:prt-proofs
1. 已知$5^{48} \equiv 96$和$5^{32} \equiv 35 \pmod{97}$，通过用$a = 5$进行@thm:prt-lucas来证明 97 是质数。已知$3^{48} \equiv 1$，为什么$a = 3$会失败？
2. 计算$s_0, \dots, s_3$模$M_5 = 31$，并得出结论。
3. 佩潘检验对$F_{20}$需要多少次平方？
:::
