---
title: 不可约多项式
---

A4证明了$x^{p^n} - x$是$\mathbb{F}_p$上次数整除$n$的首一不可约多项式的乘积（@prop:irrt-frobenius-product），并数出了它们的个数。有了域$\mathbb{F}_{p^n}$，这个乘积公式只需几行就能证明。同样的想法给出了一个快速的不可约性检验法。

## x^(p^n) − x 的因式

::: theorem thm:ffld-factor-xq (x^(p^n) − x 的因式分解)
设$p$是质数，且$n \geq 1$。在$\mathbb{F}_p[x]$中，
$$ x^{p^n} - x = \prod g , $$
其中$g$取遍$\mathbb{F}_p$上次数整除$n$的首一不可约多项式，每个只取一次。
:::

::: proof
由@prop:ffld-roots-xq可知，$x^{p^n} - x$是$x - a$在$a \in \mathbb{F}_{p^n}$上的乘积。按$a$关于$\mathbb{F}_p$的最小多项式对因式分组。由@prop:ffld-conjugates知，每组都是一个首一不可约$g$，其次数整除$n$，且各组互不相交。因此，$x^{p^n} - x$是若干个互异的此类$g$的乘积。

反过来，设$g$是首一不可约多项式，次数为$d$，且整除$n$。那么$\mathbb{F}_p[x]/(g)$是一个有$p^d$个元素的域。$x$所在的类在其中满足$x^{p^d} = x$，所以$g$整除$x^{p^d} - x$。并且$x^{p^d} - x$整除$x^{p^n} - x$，就像@thm:ffld-subfields证明中那样。所以$g$出现在乘积中。
:::

::: lean thm:ffld-factor-xq
:::

比较次数，就得到高斯公式$\sum_{d \mid n} d\,N_p(d) = p^n$（见@thm:irrt-count），其中$N_p(d)$是次数为$d$的首一不可约多项式的个数。用莫比乌斯反演可以解出它：
$$ N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d)\, p^{n/d} . $$
这里$\mu$是莫比乌斯函数：当$d$含有1以外的平方因子时，$\mu(d) = 0$；当$d$是$k$个不同质数的乘积时，$\mu(d) = (-1)^k$。当$p = 2$、$n = 10$时，满足$\mu(d) \neq 0$的因数是1、2、5和10，所以$N_2(10) = (2^{10} - 2^5 - 2^2 + 2)/10 = 99$。当$p = 3$、$n = 5$时，$N_3(5) = (3^5 - 3)/5 = 48$。主项$p^n/n$占主导，而@fig:ffld-irreducible-count显示了其他项衰减得多快。

::: figure fig:ffld-irreducible-count {fig=a5-ffld-irreducible-count width=0.95}
$N_2(n)$是$\mathbb{F}_2$上次数为$n$的首一不可约多项式的个数，其中$n = 1, \dots, 20$。左图：用点表示$\log_2 N_2(n)$，并与曲线$\log_2(2^n/n)$对比。右图：比值$nN_2(n)/2^n$在$n = 2$处为$1/2$，并趋近于1。例如$N_2(10) = 99$和$N_2(20) = 52377$。
:::

在$n$上，次数为$n$的首一多项式中大约有一个是不可约的。所以，如果每次尝试都能快速检验，那么随机寻找一个次数为$n$的不可约多项式大约需要$n$次尝试。

## 在更大的域上

把$\mathbb{F}_p$换成任意有限域，定理依然成立，证明相同。在$\mathbb{F}_{p^m}$上，多项式$x^{p^{mk}} - x$是$\mathbb{F}_{p^m}$上次数整除$k$的首一不可约多项式的乘积。

::: example ex:ffld-x16-over-f4 (x^16 − x 在四元域上的因式)
在$\mathbb{F}_2$上，$x^{16} - x$有@fig:ffld-xq-factor中的六个因式。在$\mathbb{F}_4$上，它是$\mathbb{F}_4$上次数为1和2的首一不可约多项式的乘积。次数为1的有4个，次数为2的有$(16 - 4)/2 = 6$个，且$4 + 12 = 16$。$\mathbb{F}_2$上的每个四次多项式在$\mathbb{F}_4$上都分解为两个二次多项式。例如$x^4 + x + 1 = (x^2 + x + \alpha)(x^2 + x + \alpha + 1)$，其中$\alpha^2 = \alpha + 1$在$\mathbb{F}_4$中。
:::

## Rabin 检验

次数为$n$的多项式$f$不可约，当且仅当它没有次数在1到$n/2$之间的因式。用所有这样的因式逐一试除需要指数时间。定理给出了更好的办法：$f$的次数整除$k$的因式就是$\gcd(f, x^{p^k} - x)$的因式。而$x^{p^k}$模$f$需要$k$次以求$p$为底的幂运算，每次只需几次模$f$的乘法。

::: proposition prop:ffld-rabin (Rabin 检验)
设$f \in \mathbb{F}_p[x]$是首一的，次数为$n \geq 1$。则$f$不可约，当且仅当

1. $f$整除$x^{p^n} - x$，并且
2. 对每个整除$n$的质数$\ell$，都有$\gcd(f, x^{p^{n/\ell}} - x) = 1$。
:::

::: proof
设$f$不可约。条件1由@thm:ffld-factor-xq成立。对于条件2，这个最大公因数整除$f$，所以它是1或$f$。如果它是$f$，那么$f$整除$x^{p^{n/\ell}} - x$，由定理可知$n$整除$n/\ell$。这不可能。

反过来，设条件1和条件2都成立。由条件1和定理，$f$是若干个互异不可约多项式的乘积，它们的次数都整除$n$。假设其中有一个$g$，次数为$d < n$。那么$n/d > 1$有一个质因子$\ell$，且$d$整除$n/\ell$。所以$g$整除$x^{p^{n/\ell}} - x$和$f$，与条件2矛盾。所以每个因式的次数都是$n$，于是$f$不可约。
:::

::: lean prop:ffld-rabin
:::

::: algorithm alg:ffld-rabin (Rabin 不可约性检验)
1. $h \gets x^{p^n} \bmod f$，做法是求$n$次$p$次幂，再模$f$
2. 如果$h \neq x$：返回“可约”
3. 对每个整除$n$的质数$\ell$：
4. | $h \gets x^{p^{n/\ell}} \bmod f$
5. | 如果$\gcd(f, h - x) \neq 1$：返回“可约”
6. 返回“不可约”
:::

```go file=examples/A5/gf/gf.go region=rabin
if !frobPow(f, n).Sub(x).Mod(f).IsZero() {
    return false // f does not divide x^(p^n) - x
}
for _, l := range PrimeFactors(n) {
    h := frobPow(f, n/l).Sub(x) // x^(p^(n/l)) - x, modulo f
    if fpoly.GCD(f, h).Deg() > 0 {
        return false // f has a factor of degree dividing n/l
    }
}
return true
```

两个条件缺一不可。多项式$x^4 + x = x(x + 1)(x^2 + x + 1)$在$\mathbb{F}_2$上整除$x^{16} - x$，所以它满足条件1，但$\gcd(x^4 + x, x^4 - x) = x^4 + x$。多项式$x^4 + 1 = (x + 1)^4$不满足条件1：模$f$时，$x^4 = 1$，所以$x^{16} = 1 \neq x$。

::: example ex:ffld-rabin-quartic (Rabin 检验一个四次多项式)
设$f = x^4 + x^3 + x^2 + x + 1$是$\mathbb{F}_2$上的多项式，则$n = 4$，唯一的质数是$\ell = 2$。由于模$f$有$x^5 = 1$，所以$x^{16} = x$，条件1成立。接下来模$f$有$x^4 = x^3 + x^2 + x + 1$，所以$h - x = x^3 + x^2 + 1$。欧几里得算法依次得到余数$x^2 + 1$，然后$x$，再然后$1$，所以最大公因数为1。因此$f$不可约。
:::

软件包`gf`对$\mathbb{F}_2$上所有次数不超过8的首一多项式运行该检验，并与A4的检验结果比较。它找出了$\mathbb{F}_2$上99个次数为10的不可约多项式，以及$\mathbb{F}_3$上48个次数为5的不可约多项式。

::: check chk:ffld-irreducible
1. 用莫比乌斯公式计算$N_2(6)$和$N_3(4)$。
2. 在$\mathbb{F}_2$上，$x^{64} - x$的哪些因式次数为3？每种次数的因式各有多少个？
3. 为什么Rabin检验只需检查整除$n$的质数$\ell$，而不必检查$n$的每个真因数？
:::
