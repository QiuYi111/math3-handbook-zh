---
title: 米勒–拉宾检验
---

模素数$p$，1 的平方根只有$\pm 1$，因为$p \mid (x - 1)(x + 1)$推出$p \mid x - 1$或$p \mid x + 1$。米勒–拉宾检验在费马检验本来就会计算的幂中，寻找 1 的另一个平方根。

设$n$为奇数，写成$n - 1 = 2^s d$，其中$d$为奇数。对底数$a$，链
$$
a^d, \ a^{2d}, \ a^{4d}, \ \dots, \ a^{2^s d} = a^{n-1} \pmod n
$$
中的每一项都是前一项的平方。若$n$是素数，由费马定理，链的末端是 1；并且要么$a^d \equiv 1$，要么 1 前面的那一项是$-1$（@exr:prt-chain-prime）。

::: definition def:prt-strong-pseudoprime (强伪素数)
设$n$为奇合数，$n - 1 = 2^s d$，其中$d$为奇数，并设$1 \leq a \leq n - 1$。若$a^d \equiv 1 \pmod n$，或者存在满足$0 \leq r < s$的$r$，使$a^{2^r d} \equiv -1 \pmod n$，则称$n$是底数$a$的**强伪素数**；这时也说$a$是$n$的强说谎者。
:::

**米勒–拉宾检验**对随机底数检验这一条件。

::: algorithm alg:prt-miller-rabin (米勒–拉宾检验)
1. 给定奇数$n \geq 5$和轮数$t$
2. 写成$n - 1 = 2^s d$，其中$d$为奇数
3. 重复$t$次
4. | 随机选取$a$，满足$2 \leq a \leq n - 2$，并令$x = a^d \bmod n$
5. | 若$x = 1$或$x = n - 1$，则转入下一轮
6. | 重复$s - 1$次：把$x$换成$x^2 \bmod n$，若$x = n - 1$，则转入下一轮
7. | 返回“合数”
8. 返回“很可能是素数”
:::

检验回答“合数”时，可能出现两种情况：链没经过$-1$就到了 1，或者链始终没到 1。第一种情况下，检验找到满足$x^2 \equiv 1$和$x \not\equiv \pm 1$的$x$，所以$\gcd(x - 1, n)$是$n$的真因子。正如@fig:prt-opening中的 561 那样。下面的 Go 版本用固定底数，本节末尾会解释。

```go file=examples/T1/primality/primality.go region=miller-rabin
// Strong reports whether the odd n >= 3 passes the Miller-Rabin test to the
// base a, with 1 <= a < n. Write n - 1 = 2^s d with d odd. Then n passes
// when a^d ≡ 1 or a^(2^r d) ≡ -1 (mod n) for some r < s.
func Strong(n, a uint64) bool {
    d, s := n-1, 0
    for d%2 == 0 {
        d /= 2
        s++
    }
    x := modarith.PowMod(a, d, n)
    if x == 1 || x == n-1 {
        return true
    }
    for r := 1; r < s; r++ {
        x = modarith.MulMod(x, x, n)
        if x == n-1 {
            return true
        }
        if x == 1 {
            return false // a square root of 1 that is not ±1
        }
    }
    return false
}

// bases are the first twelve primes. No composite n < 3.18 × 10^23 passes
// the test to all twelve, so they decide every n < 2^64.
var bases = []uint64{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}

// IsPrime reports whether n is prime, for every n < 2^64.
func IsPrime(n uint64) bool {
    if n < 2 {
        return false
    }
    for _, p := range bases {
        if n%p == 0 {
            return n == p
        }
    }
    for _, a := range bases {
        if !Strong(n, a) {
            return false
        }
    }
    return true
}
```

底数 2 的最小强伪素数是$2047 = 23 \cdot 89$。这里$2046 = 2 \cdot 1023$且$2^{11} = 2048 \equiv 1$，所以$2^{1023} = (2^{11})^{93} \equiv 1 \pmod{2047}$。底数 3 能揭露它。

## 检验说谎的频率

一旦知道一个单位是诚实的，@sec:prt-fermat的论证就给出了说谎者的数目上限。对强说谎者来说，诚实的单位总是存在。

::: lemma lem:prt-half (一半的底数能揭露合数)
设$n$为奇合数。那么模$n$的单位中，强说谎者至多有$\varphi(n)/2$个。若$n = p^e$，其中$e \geq 2$，那么强说谎者至多有$p - 1$个，且$p - 1 \leq (n - 1)/4$。
:::

::: proof
设$n = p^e$，其中$e \geq 2$。强说谎者$a$满足$a^{n-1} \equiv 1$。取模$p^e$的一个原根$g$，记作$a \equiv g^i$（@thm:ord-which-n），它的阶是$\varphi = p^{e-1}(p - 1)$。那么$a^{n-1} \equiv 1$当且仅当$\varphi \mid i(n - 1)$；在$0 \leq i < \varphi$中，$i$有$\gcd(n - 1, \varphi)$个取值使它成立。由于$p \nmid n - 1$，这个数至多是$\gcd(n - 1, p - 1) \leq p - 1$。又有$4(p - 1) \leq (p - 1)(p + 1) \leq n - 1$。

否则$n = n_1 n_2$，其中$n_1, n_2 \geq 3$互素。由于$(-1)^d = -1$，存在单位$b$对某个$j < s$满足$b^{2^j d} \equiv -1$；取$j$尽可能大，并令$m = 2^j d$。每个强说谎者$a$都有$a^m \equiv \pm 1$：或者$a^d \equiv 1$，或者$a^{2^r d} \equiv -1$，其中$r \leq j$，此时$a^m$是$-1$的幂。由@thm:zn-crt-map，存在$c$满足$c \equiv b \pmod{n_1}$和$c \equiv 1 \pmod{n_2}$。则$c^m \equiv -1 \pmod{n_1}$且$c^m \equiv 1 \pmod{n_2}$，所以$c^m \not\equiv \pm 1 \pmod n$。若$a^m \equiv \pm 1$，则$(ac)^m \equiv \pm c^m \not\equiv \pm 1$。所以$a \mapsto ac$把满足$a^m \equiv \pm 1$的单位一一映入不具此性质的单位，故至多一半的单位具有此性质。
:::

真实情况更好。拉宾和莫尼耶在 1980 年各自独立证明了该界是四分之一[@rabin1980；@monier1980]。证明对$n$的每个有原根的素数幂，计算$x^{2^r d} \equiv -1$的解数，见[@crandall2005]。

::: theorem thm:prt-miller-rabin (拉宾和莫尼耶)
奇合数$n$至多有$(n - 1)/4$个强说谎者。
:::

这个界在$n = 9$处取到，它的强说谎者是 1 和 8。@fig:prt-liars表明，大多数合数的强说谎者要少得多。因此，对合数$n$做$t$轮@alg:prt-miller-rabin，它以“很可能是素数”作答的概率至多为$4^{-t}$。卡迈克尔数 561 有 10 个强说谎者，而欧拉说谎者有 80 个，费马说谎者有 320 个。

::: figure fig:prt-liars {fig=t1-prt-liars width=0.85}
$n < 2000$为奇合数时，底数集合$1 \leq a \leq n - 1$中强说谎者的比例。比例不超过$1/4$，$n = 9$达到了这个界。其次是$1891 = 31 \cdot 61$的比例$5/21$。四分之三的数的比例都低于$1/100$。图中已标出卡迈克尔数 561、1105 和 1729。
:::

## 固定底数

若$n$小于某个已知界，少数几个固定底数就能判定它是否为素数。没有合数$n < 2047$是以 2 为底的强伪素数；也没有合数$n < 341550071728321$对 17 以内的七个素数底数全都是强伪素数@jaeschke1993。Sorenson 和 Webster 在 2017 年证明：37 以内的十二个素数底数能判定每个$n < 3.18 \times 10^{23}$是否为素数；41 以内的十三个素数底数能判定每个$n < 3.31 \times 10^{24}$是否为素数@sorenson2017。所以上面的`IsPrime`对所有$n < 2^{64}$都给出素性证明。

Miller 在 1976 年证明：如果广义黎曼假设成立，那么用不超过$(\log n)^2$的常数倍的底数就能判定素性@miller1976。Rabin 把这个检验改成了上面的随机算法。它不需要任何假设，但也不能给出证明@rabin1980。

::: check chk:prt-miller-rabin
1. 计算$n = 1105$和$a = 2$的链，并利用它找出 1105 的一个真因子。
2. 验证 1 和 8 是 9 的强伪证。
3. 进行多少轮@alg:prt-miller-rabin，才能使答错的概率低于$2^{-128}$？
:::
