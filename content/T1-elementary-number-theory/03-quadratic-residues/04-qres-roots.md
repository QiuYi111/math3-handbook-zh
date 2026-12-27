---
title: 模 p 开平方
---

欧拉准则告诉我们，$x^2 \equiv a \pmod p$有解，但并未说明解是什么。尝试$x = 1, 2, \dots$最多需要$p/2$步，对于100位的素数而言毫无用处。本节通过约$(\log_2 p)^2$次乘法找到该根。

## 模 4 余 3 的素数

对于一半的素数，一个幂就足够了。

::: proposition prop:qres-root-3-mod-4 (模 p = 3 mod 4 的平方根)
设$p \equiv 3 \pmod 4$为素数，$a$是模$p$的二次剩余。则$x = a^{(p+1)/4}$满足$x^2 \equiv a \pmod p$。
:::

::: proof
指数$(p + 1)/4$是整数。由欧拉准则，$x^2 = a^{(p+1)/2} = a \cdot a^{(p-1)/2} \equiv a \cdot 1$。
:::

模 23，$2$是一个剩余，因为$23 \equiv 7 \pmod 8$。然后$x = 2^6 = 64 \equiv 18$，且$18^2 = 324 = 14 \cdot 23 + 2$。另一个根是$-18 \equiv 5$。

对于$p \equiv 1 \pmod 4$，指数$(p + 1)/4$不是整数，而且目前还不知道有哪些单个$a$的幂对所有这类$p$都有效。障碍在于$p - 1$中的因数2。写出
$$
p - 1 = 2^s q \quad \text{with } q \text{ odd}.
$$
然后$p \equiv 3 \pmod 4$是情况$s = 1$。$s$越大，所需的工作就越多。

## 托内利-沙恩斯算法

想法是从一个猜测开始 $x$，其平方是 $a$ 乘以一个误差 $t$，并不断缩小误差。取 $x = a^{(q+1)/2}$ 和 $t = a^q$。然后 $x^2 = a^{q+1} = a t$。误差 $t$ 从某种意义上说是 2 的幂：$t^{2^{s-1}} = a^{(p-1)/2} \equiv 1$，因此 $t$ 的阶是 2 的幂。如果 $t \equiv 1$，则 $x$ 是一个平方根。否则我们将 $x$ 乘以一个单位 $b$，并将 $t$ 乘以 $b^2$。这保持了 $x^2 \equiv a t$，并且通过合理选择 $b$，$t$ 的阶会下降。单位 $b$ 来自一个二次非剩余 $z$。该方法是 **Tonelli-Shanks 算法**。

::: algorithm alg:qres-sqrt (托内利-沙恩斯算法)
1. 给定一个奇素数$p$、一个二次剩余$a$、一个二次非剩余$z$，以及$p - 1 = 2^s q$，其中$q$是奇数
2. 令$m = s$、$c = z^q$、$t = a^q$和$x = a^{(q+1)/2}$，皆模$p$
3. 当 $t \not\equiv 1$
4. | 反复平方$t$，求满足$t^{2^i} \equiv 1$的最小$i \geq 1$
5. | 让 $b = c^{2^{m-i-1}}$
6. | 将$x$替换为$x b$，将$c$替换为$b^2$，将$t$替换为$t b^2$，并将$m$替换为$i$
7. 返回 $x$
:::

::: theorem thm:qres-tonelli-shanks (托内利-沙恩斯算法是正确的)
设 $p$ 为奇素数，且 $p - 1 = 2^s q$，$q$ 为奇数，设 $a$ 为模 $p$ 的剩余，$z$ 为非剩余。于是 @alg:qres-sqrt 至多经过 $s - 1$ 轮循环后停止，并返回 $x$，且 $x^2 \equiv a \pmod p$。它至多使用 $s^2 + 6 \log_2 p$ 次模 $p$ 乘法。
:::

::: proof
我们证明，在每一轮开始时，有三个事实成立：(a) $x^2 \equiv a t$；(b) $c$的阶为$2^m$；(c) $t$的阶整除$2^{m-1}$。

一开始，(a) 如上所示。对于 (b)，$c^{2^{s-1}} = z^{(p-1)/2} \equiv -1$由欧拉准则可知，且 $c^{2^s} = z^{p-1} \equiv 1$，因此 $c$的阶恰好是 $2^s$。对于 (c)，$t^{2^{s-1}} = a^{(p-1)/2} \equiv 1$。

现在进行一轮$t \not\equiv 1$的操作。由（c），$t$的阶为$2^i$，且具有$1 \leq i \leq m - 1$，因此第4步找到这个$i$，并得到$m - i - 1 \geq 0$。由（b）和@prop:ord-order-of-power，$b$的阶为$2^{i+1}$，所以新的$c = b^2$的阶为$2^i$，这符合（b）对新的$m = i$的情况。接下来，（a）再次成立，因为$(x b)^2 = x^2 b^2 \equiv a \cdot t b^2$。对于（c），单位$t^{2^{i-1}}$和$(b^2)^{2^{i-1}}$的阶均为2，因此两者都是$\equiv -1$，因为$-1$是除1以外唯一的$x^2 \equiv 1$根。所以$(t b^2)^{2^{i-1}} \equiv (-1)(-1) = 1$，新$t$的阶整除$2^{i-1}$。

$m$的值每轮至少减少1，从$s$开始。一轮需要$m \geq 2$，因此最多有$s - 1$轮，当循环结束时，$t \equiv 1$和（a）得到$x^2 \equiv a$。一轮在第4步消耗$i$次平方运算，第5步消耗$m - i - 1$次，以及三个乘积，共$m + 2$次。各轮中$m$的值是从小到大从$s$到2的不同数值，因此各轮最多消耗$\sum_{m=2}^{s} (m + 2) = (s - 1)(s + 6)/2 \leq s^2$。第2步中的三个幂次最多各消耗$2 \log_2 p$个乘积，通过重复平方实现。
:::

::: example ex:qres-tonelli-41 (求5模41的平方根)
这里 $p - 1 = 40 = 2^3 \cdot 5$，所以 $s = 3$ 和 $q = 5$。最小非剩余是 $z = 3$，因为 $3^{20} = (3^4)^5 \equiv (-1)^5$。从 $c = 3^5 = 243 \equiv 38$、$t = 5^5 \equiv 9$ 和 $x = 5^3 = 125 \equiv 2$ 开始。确实 $x^2 = 4 \equiv 5 \cdot 9 = 45$。轮次在 @fig:qres-tonelli 中进行。第一轮中，$t = 9$ 的阶为 4，因此 $i = 2$，$b = c = 38$，以及 $x = 2 \cdot 38 \equiv 35$、$c = 38^2 \equiv 9$、$t = 9 \cdot 9 \equiv 40$。第二轮中，$t \equiv -1$ 的阶为 2，因此 $i = 1$，$b = c = 9$，$x = 35 \cdot 9 = 315 \equiv 28$ 和 $t = 40 \cdot 81 \equiv 1$。所以 $x = 28$，而且确实 $28^2 = 784 = 19 \cdot 41 + 5$。
:::

::: figure fig:qres-tonelli {fig=t1-qres-tonelli width=0.95}
托内利-沙恩斯算法求$x^2 \equiv 5 \pmod{41}$的每一轮。每轮把$x$乘以$b$，把$t$乘以$b^2$；误差项$t$的阶从4降到2，再降到1。
:::

包`qres`实现了该算法，包含@prop:qres-root-3-mod-4的快捷方式用于$p \equiv 3 \pmod 4$，最小非剩余为$z$。测试对每个小于2000的素数模下的每一个剩余值都检验根。

```go file=examples/T1/qres/qres.go region=sqrt
    if p%4 == 3 {
        return modarith.PowMod(a, (p+1)/4, p), true
    }
    q, m := p-1, 0
    for q%2 == 0 {
        q /= 2
        m++ // p - 1 = 2^m q with q odd
    }
    c := modarith.PowMod(LeastNonresidue(p), q, p) // order 2^m
    t := modarith.PowMod(a, q, p)                  // the error
    x := modarith.PowMod(a, (q+1)/2, p)            // x^2 ≡ a t
    for t != 1 {
        i, u := 0, t
        for u != 1 {
            u = modarith.MulMod(u, u, p)
            i++ // t has order 2^i, and i < m
        }
        b := c
        for j := 0; j < m-i-1; j++ {
            b = modarith.MulMod(b, b, p) // b has order 2^(i+1)
        }
        x = modarith.MulMod(x, b, p)
        c = modarith.MulMod(b, b, p) // order 2^i
        t = modarith.MulMod(t, c, p) // order below 2^i
        m = i
    }
    return x, true
```

## 非剩余

算法需要一个二次非剩余$z$。一半的单位是二次非剩余，所以随机取的$z$是二次非剩余的概率为$1/2$，可用欧拉判别法检验。平均试两次就够了。但截至2026年12月，还没有经过同行评审的证明，能说明存在一种方法：对每个素数，耗时关于$\log p$是多项式级的，而且不用随机性。OpenAI在2026年10月4日发布的一篇预印本声称，存在这样的方法，可求模$p$的多项式的因子@openai2026s。它也能找到一个二次非剩余：先取$-1$的平方根，再取这个平方根的平方根，如此继续，直到取不出平方根为止。本章不采用这篇预印本。搜索$z = 2, 3, \dots$时，由@prop:qres-least-nonresidue可知，在$\sqrt p + 1$以下会停止；当$p$很大时，这太慢了。如果广义黎曼猜想成立，最小二次非剩余小于$2 (\ln p)^2$@bach1990，搜索就会很快。对于$p \equiv 3$或$5 \pmod 8$，$z = 2$可用，依据是@thm:qres-supplements。

意大利数学家奇波拉在1903年给出了另一种方法。选择$t$，使$t^2 - a$是二次非剩余；把$u + v\omega$当作像复数那样运算的数对，其中$\omega^2 = t^2 - a$。那么$(t + \omega)^{(p+1)/2} \equiv x$是方程$a$的一个平方根。它的花费不随$s$增大，但同样需要一个二次非剩余。

::: check chk:qres-roots
1. 用@prop:qres-root-3-mod-4求3模23的平方根。
2. 对于$p = 17$，求$s$和$q$。托内利-沙恩斯算法最多需要多少轮？
3. 如果$z$是一个剩余，算法为什么会失效？想想$c$的阶。
:::
