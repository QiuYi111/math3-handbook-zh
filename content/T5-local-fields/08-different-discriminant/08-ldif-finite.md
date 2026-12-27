---
title: 有多少个域？
---

对于素数$p$和次数$n$，$\mathbb{Q}_p$的次数为$n$的扩张只有有限多个（@thm:lunr-finitely-many）。对$\mathbb{Q}$，这不成立：二次域有无穷多个。但如果固定可能分歧的素数，差的局部界就给出判别式的界。

::: theorem thm:ldif-finite (具有给定分歧素数的域) {lean="none: Mathlib has the finiteness of number fields with bounded discriminant, but not the bound from the ramified primes"}
设$S$为有限个素数组成的集合，$n \geq 1$。对每个次数为$n$、在$S$外不分歧的数域$E$，
$$ \lvert d_E \rvert \leq \prod_{p \in S} p^{\,n(1 + \lfloor \log_p n \rfloor) - 1} . $$ {#eq:ldif-finite}
因此，次数为$n$、在$S$外不分歧的数域$E \subset \mathbb{C}$只有有限多个。
:::

::: proof
设$\mathfrak{P}$是$E$中位于$p$上的素理想，具有$e$和$f$。由@thm:ldif-exponent知，它在差中的指数至多为$e - 1 + e\,v_p(e)$。这对驯顺素理想也成立。由$p^{v_p(e)} \leq e \leq n$得$v_p(e) \leq \lfloor \log_p n \rfloor = c$。因此$f \cdot d \leq ef(1 + c) - f$成立。对所有满足$\mathfrak{P} \mid p$的素理想，$ef$之和为$n$，而$f$之和至少为$1$。由@thm:ldif-local-global可知，$p$在$d_E$中的指数至多为$n(1 + c) - 1$。在$S$之外的素数不整除$d_E$。这就证明了该界；其余的是赫尔米特定理（@thm:geon-hermite）。
:::

对$n > 1$，空集$S$不给出域（@thm:geon-ramified-prime）。

::: pitfall pit:ldif-finite (次数必须固定)
如果没有次数界，域的数量可以是无穷的。域$\mathbb{Q}(\zeta_{2^k})$中满足$k = 2, 3, \dots$的，全都在$2$外不分歧。它们的判别式无界增长，数$\lvert d_E \rvert^{1/n}$也一样无界增长：在@eq:ldif-upper中，最大的上断点是$k - 1$。
:::

## 素数 2 和 3 对应的域

我们对$S = \{2, 3\}$把定理具体化。在$S$外不分歧的二次域是$\mathbb{Q}(\sqrt c)$，其中$c = -1, \pm2, \pm3, \pm6$。它们的判别式是
$$ -3 , \quad -4 , \quad \pm8 , \quad 12 , \quad \pm24 . $$

对三次域，@eq:ldif-finite中的界是$2^5 \cdot 3^5$。我们可以做得更好。若$2$分歧，则要么$e = 3$且$d = 2$，要么存在一个位，其满足$e = 2$和$f = 1$，此时$d \leq 3$。所以$2$的指数至多为$3$。对于$3$，界$5$可由$\mathbb{Q}_3(\sqrt[3]3)$达到。所以$\lvert d_E \rvert \leq 2^3 \cdot 3^5 = 1944$。

::: example ex:ldif-two-three (九个三次域)
亨特定理指出，存在$E$中的一个整数$\alpha$，满足以下三个性质［@cohen1993，定理 6.4.2］：$\alpha \notin \mathbb{Z}$，其迹为$0$或$1$，且其共轭的绝对值平方和不超过$\frac13 + \frac2{\sqrt3}\sqrt{\frac{\lvert d_E \rvert}3}$。由于次数是$3$，$\alpha$生成$E$。当$\lvert d_E \rvert \leq 1944$时，该和小于$30$。所以$\alpha$的最小多项式是有限多个多项式之一。计算机用@alg:ldif-discriminant对所有这样的多项式求出$d_E$。在同构意义下，在$\{2, 3\}$外不分歧的三次域共有九个。

| $d_E$ | 多项式 | $d_E$ | 多项式 | $d_E$ | 多项式 |
| --- | --- | --- | --- | --- | --- |
| $81 = 3^4$ | $x^3 - 3x - 1$ | $-243 = -3^5$ | $x^3 - 3$ | $-972 = -2^2 \cdot 3^5$ | $x^3 - 6$ |
| $-108 = -2^2 \cdot 3^3$ | $x^3 - 2$ | $-324 = -2^2 \cdot 3^4$ | $x^3 - 3x - 4$ | $-972 = -2^2 \cdot 3^5$ | $x^3 - 12$ |
| $-216 = -2^3 \cdot 3^3$ | $x^3 + 3x - 2$ | $-648 = -2^3 \cdot 3^4$ | $x^3 - 3x - 10$ | $1944 = 2^3 \cdot 3^5$ | $x^3 - 9x - 6$ |

对所有这些域，$3$的指数是$3$、$4$或$5$。因此$3$在每个域中全分歧，并且@ex:ldif-exponents的三个值都会出现。没有只在$2$处分歧的三次域。判别式$d_E = -972$相同的两个域是不同的。在$\mathbb{Q}_7$中，$6 \equiv -1$是立方数，而$12 \equiv 5$不是。因此$7$在第一个域中完全分裂，在第二个域中是惰性的。@fig:ldif-finite把这些域画在一条线上。
:::

::: figure fig:ldif-finite {fig=t5-ldif-finite width=0.95}
在$2$和$3$外不分歧的$7$个二次域和$9$个三次域，按$\log\lvert d_E \rvert$排列在一条线上。判别式为正的域在线上方，其余的在下方。每一行上的粗标记是@thm:ldif-finite的界：次数$2$时为$24$，次数$3$时为$7776$。
:::

## 逐个素数计算判别式

对三次域，局部方法足够简短，可由程序完成。设$h(x)$是次数为$3$、整系数、判别式为$D$的首一不可约多项式。由@thm:nrmd-index可知，$p$在$D$和$d_E$中的指数之差是偶数。因此只需考虑满足$p^2 \mid D$的素数。

若$h(x)$在$\mathbb{Z}_p$中有一个根$c$，则$h(x) = (x - c)q(x)$且$D = \operatorname{disc}(q) \cdot q(c)^2$。因此$\mathbb{Q}_p[x]/(q) \cong \mathbb{Q}_p[x]/(x^2 - D)$，$\sqrt D$的代数，指数只取决于$D$模平方的类。

::: algorithm alg:ldif-discriminant (三次域的判别式)
输入：$h(x) = x^3 + bx^2 + cx + d$的系数，它在$\mathbb{Q}$上不可约。输出：根生成的数域$E$的$d_E$。

1. 计算$D = \operatorname{disc}h$，找出满足$p^2 \mid D$的素数$p$。对每个这样的素数，按步骤2至5计算$p$在$d_E$中的指数$s_p$。然后$d_E = D\prod_p p^{s_p - v_p(D)}$。
2. 如果$h(x)$不是模$p$的立方$(x - a)^3$，则转到第5步。如果是，则将$h(x)$替换为$h(x + a)$。现在$p$整除$b$、$c$和$d$。
3. 如果$h(x)$的牛顿多边形有多于一条边，转到步骤5。否则，令$r = v_p(d)$。如果$3 \mid r$，将$h(x)$替换为$p^{-r}h(p^{r/3}x)$，并转到步骤2。
4. 现在$L = \mathbb{Q}_p[x]/(h)$是完全分歧的。如果$p \neq 3$，则$s_p = 2$。如果$p = 3$，求$\Pi = \alpha/3^{(r - 1)/3}$在$r \equiv 1 \pmod 3$时的艾森斯坦多项式，或$\Pi = \alpha^2/3^{(2r - 1)/3}$在$r \equiv 2 \pmod 3$时的艾森斯坦多项式，其中$\alpha$是$h(x)$的根。然后由@alg:ldif-exponent得$s_p = d(L/\mathbb{Q}_3)$。
5. $h(x)$在$\mathbb{Z}_p$中有根，或模$p$不可约。对奇$p$，根据$v_p(D)$的奇偶，令$s_p$为$0$或$1$。对$p = 2$，写$D = 4^jD'$，其中$4 \nmid D'$。于是$s_2$为：$0$若$D' \equiv 1 \pmod 4$；$2$若$D' \equiv 3 \pmod 4$；$3$若$D'$为偶数。
:::

第5步中使用了最后一个多项式的$D$。第3步中的每次替换都把它除以$p^{2r}$，所以它的类不变，算法终止。若$h(x)$模$p$不可约，则$L$不分歧，且$D$是单位。对$p = 2$，$\sqrt D$的域在这种情形下也不分歧，所以$D \equiv 1 \pmod 4$，该步骤给出$0$。

::: example ex:ldif-algorithm (手算算法)
设$h(x) = x^3 - 3x - 10$，其中$D = 108 - 2700 = -2592 = -2^5 \cdot 3^4$。

*$p = 2$* 模$2$有$h(x) \equiv x^3 + x = x(x + 1)^2$。它不是立方。所以第5步适用，此时$D = 4^2 \cdot (-162)$，且$s_2 = 3$。

*$p = 3$* 模$3$有$h(x) \equiv x^3 - 1 = (x - 1)^3$。于是$h(x + 1) = x^3 + 3x^2 - 12$。点$(0, 1)$、$(2, 1)$和$(3, 0)$给出一条边，边长为$r = 1$。这是艾森斯坦多项式。在@eq:ldif-eisenstein中，$i = 1$的项缺失，$i = 2$的项为$3 + 1 = 4$，$i = 3$的项为$5$。所以$s_3 = 4$，且$d_E = -2^3 \cdot 3^4 = -648$。
:::

```go file=examples/T5/different/different.go region=cubic
// local returns the exponent of p in the discriminant of the field of a root
// of x^3 + bx^2 + cx + d.
func local(b, c, d, p int64) int {
    for {
        a := mod(-d, p) // for p = 3 the cube root of -d modulo 3 is -d
        if p != 3 {
            a = mod(-b*inverse(3, p), p)
        }
        b, c, d = b+3*a, c+2*a*b+3*a*a, d+a*(c+a*(b+a))
        r := val(d, p)
        if b%p != 0 || c%p != 0 || d%p != 0 || 3*val(b, p) < r || 3*val(c, p) < 2*r {
            return quadratic(Disc(b, c, d), p) // step 5
        }
        if r%3 == 0 {
            q := power(p, r/3)
            b, c, d = b/q, c/(q*q), d/(q*q*q)
            continue
        }
        if p != 3 {
            return 2
        }
        if r%3 == 2 { // pass to the square of the root
            b, c, d = 2*c-b*b, c*c-2*b*d, -d*d
            r *= 2
        }
        q := power(p, r/3)
        return Exponent(p, []int64{d / (q * q * q), c / (q * q), b / q, 1})
    }
}
```

函数`Discriminant`分解$D$，对满足$p^2 \mid D$的素数调用`local`，然后相乘。测试在所有$m \leq 200$的纯三次域上把它与@prop:nrmd-pure-cubic比较，并把`Exponent`与已知的二次域判别式比较。测试还把`Exponent`与第7章的伽罗瓦扩张的希尔伯特公式比较，并找出@ex:ldif-two-three中的九个域。

::: check chk:ldif-finite
1. 给出该定理对二次域和$S = \{2\}$的界。有哪些域？
2. 使用$x^3 - 9x - 6$的算法。
3. 设$E$是只在$5$处分歧的三次域。证明$\lvert d_E \rvert$为$5$或$25$。然后用@eq:geon-lower和@thm:nrmd-stickelberger排除$\pm5$和$-25$。
:::
