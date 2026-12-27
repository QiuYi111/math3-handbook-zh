---
title: 正多边形
---

内接于单位圆的正$n$边形有一个顶点在 1 处，其顶点为$1, \zeta, \zeta^2, \dots, \zeta^{n-1}$，其中$\zeta = \zeta_n = e^{2\pi i/n}$。一旦构造出$\zeta$，由@prop:rcc-field可构造它的各次幂，于是每个顶点都可构造。所以正$n$边形可构造，当且仅当$\zeta_n$是可构造数（或$\cos(2\pi/n)$是可构造数，@sec:rcc-trisect）。古希腊人构造了$n$边形，对应$n = 3, 4, 5, 6, 8, 10, 15$以及这些数的所有倍数。本节说明七边形为什么不在表中。

## 正五边形

::: proposition prop:rcc-pentagon (72°的余弦)
$$ \cos 72^\circ = \frac{\sqrt 5 - 1}{4} . $$
所以正五边形是可构造的。
:::

::: proof
设$\zeta = e^{2\pi i/5}$。由于$\zeta^5 = 1$且$\zeta \neq 1$，用$\zeta^5 - 1$除以$\zeta - 1$得$1 + \zeta + \zeta^2 + \zeta^3 + \zeta^4 = 0$。令$\eta = \zeta + \zeta^4 = 2\cos 72^\circ$，$\eta' = \zeta^2 + \zeta^3 = 2\cos 144^\circ$。则$\eta + \eta' = -1$，且
$$ \eta\eta' = \zeta^3 + \zeta^4 + \zeta^6 + \zeta^7 = \zeta^3 + \zeta^4 + \zeta + \zeta^2 = -1 . $$
所以$\eta$和$\eta'$是$x^2 + x - 1$的根，这两个根是$\frac{-1 \pm \sqrt 5}{2}$。由于$\cos 72^\circ > 0$，得$\eta = \frac{\sqrt 5 - 1}{2}$，又$\cos 72^\circ = \eta/2$。
:::

::: lean prop:rcc-pentagon
:::

证明把根$\zeta^k$成对分组，并求出了各组之和所满足的二次方程。高斯把这种分组发展成一种方法，第7章用它处理17边形。@fig:rcc-pentagon把公式变成了一种构造方法。

::: figure fig:rcc-pentagon {fig=a5-rcc-pentagon width=0.75}
由公式得到的五边形。（1）点$M = -\frac12$是 0 和$-1$的中点。（2）以$M$为圆心、过$i$的圆的半径为$\frac{\sqrt 5}{2}$，它与正实轴交于$\eta = \frac{\sqrt 5 - 1}{2}$。（3）过$\eta/2 = \cos 72^\circ$且垂直于实轴的直线与单位圆交于$\zeta$和$\zeta^4$。（4）长度为$\lvert\zeta - 1\rvert$的弧给出其余的顶点。
:::

## 正七边形

::: proposition prop:rcc-heptagon (正七边形不可构造)
数$2\cos(2\pi/7)$是$x^3 + x^2 - 2x - 1$的根，而$\mathbb{Q}$在$\cos(2\pi/7)$上的次数为 3，且正七边形不可作图。
:::

::: proof
设$\zeta = e^{2\pi i/7}$，因此$1 + \zeta + \dots + \zeta^6 = 0$。令$\eta_1 = \zeta + \zeta^6$，$\eta_2 = \zeta^2 + \zeta^5$，$\eta_3 = \zeta^3 + \zeta^4$。则$\eta_k = 2\cos(2\pi k/7)$，$\eta_1 + \eta_2 + \eta_3 = -1$。展开并把指数对 7 取模，
$$ \eta_1\eta_2 = \eta_1 + \eta_3, \qquad \eta_2\eta_3 = \eta_1 + \eta_2, \qquad \eta_1\eta_3 = \eta_2 + \eta_3 . $$
例如$\eta_1\eta_2 = \zeta^3 + \zeta^6 + \zeta^8 + \zeta^{11} = \zeta^3 + \zeta^6 + \zeta + \zeta^4$。三个乘积之和为$2(\eta_1 + \eta_2 + \eta_3) = -2$。最后$\eta_1\eta_2\eta_3 = (\eta_1 + \eta_3)\eta_3 = \eta_2 + \eta_3 + \eta_3^2$，$\eta_3^2 = \zeta^6 + 2 + \zeta^8 = \eta_1 + 2$。所以乘积为$\eta_1 + \eta_2 + \eta_3 + 2 = 1$。由韦达公式（@eq:splf-vieta），$\eta_k$是下列方程的根：
$$ x^3 + x^2 - 2x - 1 . $$
如果它有有理根，只能是有理根$\pm 1$，但这些只能得出$-1$和$1$。所以由@thm:irrt-degree-three，这个三次多项式不可约，$\eta_1$的次数为 3。由@thm:rcc-wantzel，$\cos(2\pi/7) = \eta_1/2$不可构造。
:::

::: lean prop:rcc-heptagon
:::

@fig:rcc-heptagon把三个数$\eta_k/2$画成了竖直弦在实轴上的端点。

::: figure fig:rcc-heptagon {fig=a5-rcc-heptagon width=0.6}
单位圆上正七边形的七个顶点$\zeta^k$。从$\zeta^k$到$\zeta^{7-k}$的弦是竖直的，与实轴交于$\cos(2\pi k/7) = \eta_k/2$。三个数$\eta_1, \eta_2, \eta_3$是不可约三次方程$x^3 + x^2 - 2x - 1$的根。
:::

## 费马素数与高斯定理

对哪些$n$，正$n$边形是可构造的？这取决于$\zeta_n$的次数；当它是素数幂时，答案已经知道。

::: lemma lem:rcc-prime-power (素数幂阶单位根的次数)
设$p$为素数，$a \geq 1$，$\zeta = e^{2\pi i/p^a}$。则$\zeta$在$\mathbb{Q}$上的次数为$p^{a-1}(p - 1)$。
:::

::: proof
设$y = x^{p^{a-1}}$，其中
$$ \Phi(x) = \frac{x^{p^a} - 1}{x^{p^{a-1}} - 1} = 1 + y + y^2 + \dots + y^{p-1} , $$
是$\mathbb{Z}[x]$中一个次数为$p^{a-1}(p - 1)$的首一多项式。由于$\zeta^{p^a} = 1$且$\zeta^{p^{a-1}} \neq 1$，$\zeta$是$\Phi$的根。我们对$\Phi(x + 1)$应用艾森斯坦判别法，证明$\Phi$不可约；由@prop:irrt-shift可知这就够了。模$p$时，对每个$b$都有$(x - 1)^{p^b} \equiv x^{p^b} - 1$，因为$p$次幂的中间二项式系数能被$p$整除。所以模$p$时，
$$ \Phi(x) \equiv \frac{(x - 1)^{p^a}}{(x - 1)^{p^{a-1}}} = (x - 1)^{p^{a-1}(p-1)}, \qquad \Phi(x + 1) \equiv x^{p^{a-1}(p-1)} . $$
所以$\Phi(x + 1)$除首项外，每个系数都能被$p$整除。常数项是$\Phi(1) = p$，因为在$x = 1$处有$y = 1$，而$p^2$不整除它。由@thm:irrt-eisenstein，$\Phi(x + 1)$不可约，因此$\Phi$也不可约。所以$\Phi$是$\zeta$的最小多项式。
:::

::: lean lem:rcc-prime-power
:::

当$a = 1$时，这就是 A4 中$1 + x + \dots + x^{p-1}$的不可约性（@prop:irrt-cyclotomic-prime）。正多边形所允许的素数具有特殊的形式。

::: definition def:rcc-fermat-prime (费马素数)
**费马素数**是指形如$2^{2^k} + 1$的素数，其中$k \geq 0$。
:::

::: lean def:rcc-fermat-prime
:::

当$k = 0, 1, 2, 3, 4$时，数$2^{2^k} + 1$依次为 3、5、17、257 和 65537，都是素数。费马猜测这样的数全是素数。欧拉发现$2^{32} + 1 = 641 \cdot 6700417$。目前还不知道其他的费马素数。

::: theorem thm:rcc-polygon-necessary (哪些正多边形可构造：必要条件) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
若正$n$边形可构造，则
$$ n = 2^k p_1 p_2 \cdots p_r $$
其中$k \geq 0$，$p_1, \dots, p_r$是互不相同的费马素数。
:::

::: proof
设$\zeta_n$可构造，$p^a$是整除$n$的素数幂。则$\zeta_n^{n/p^a} = e^{2\pi i/p^a}$可构造，所以由@lem:rcc-prime-power和@thm:rcc-wantzel，$p^{a-1}(p - 1)$是 2 的幂。对奇素数$p$，这就迫使$a = 1$，进而$p - 1 = 2^m$。所以每个奇素数的平方都不整除$n$，并且每个奇素数都形如$2^m + 1$。

剩下要证明$m$是 2 的幂。假设$m = st$，其中$t > 1$。因为对奇数$t$，$u + 1$整除$u^t + 1$，所以$2^s + 1$整除$2^{st} + 1$，并且$1 < 2^s + 1 < 2^m + 1$。于是$2^m + 1$不是素数。所以$m$没有奇因子$t > 1$，$m$是 2 的幂。
:::

高斯在 1801 年的《算术研究》[@gauss1801]中证明了逆命题：对每个这样的$n$，$n$边形都可作。正五边形对应$p = 5$，@ex:rcc-gauss-17对应$p = 17$。第 7 章用$\mathbb{Q}(\zeta_n)$的伽罗瓦群证明这个逆命题。@exr:rcc-phi-power-two表明，关于$n$的条件就是$\varphi(n)$是 2 的幂，其中$\varphi$是欧拉 φ 函数。@fig:rcc-polygons标出了满足条件的$n \leq 100$。

::: figure fig:rcc-polygons {fig=a5-rcc-polygons width=0.95}
从 3 到 100 中使正$n$边形可构造的$n$，在十行十列的网格中用阴影方格表示。共有 24 个：3、4、5、6、8、10、12、15、16、17、20、24、30、32、34、40、48、51、60、64、68、80、85 和 96。
:::

这个测试在电脑上运行很快。

::: algorithm alg:rcc-polygon-test (高斯的正 n 边形判别法)
1. 只要$n$是偶数，就把它除以 2
2. 对剩下的部分中每个奇素因子$p$
3. |若$p^2$整除它，或$p - 1$不是 2 的幂，就判为不通过
4. 通过
:::

```go file=examples/A5/construct/construct.go region=polygon
// Constructible reports whether the regular n-gon passes the test of
// Gauss: n is a power of 2 times a product of distinct Fermat primes.
func Constructible(n int) bool {
    if n < 3 {
        return false
    }
    for n%2 == 0 {
        n /= 2
    }
    for p := 3; n > 1; p += 2 {
        if n%p != 0 {
            continue
        }
        n /= p
        if n%p == 0 || !FermatPrime(p) {
            return false
        }
    }
    return true
}

```

测试`TestPhiAgrees`检验它是否在$n \leq 300$的每个取值上都与“$\varphi(n)$是 2 的幂”一致；其中 37 个$n$通过了。

::: check chk:rcc-polygons
1. 正12边形、正14边形、正20边形和正51边形中，哪些是可构造的？
2. 用@lem:rcc-prime-power求$e^{2\pi i/9}$和$e^{2\pi i/25}$的次数。
3. 证明$2^2 + 1$整除$2^6 + 1$，$2^4 + 1$整除$2^{12} + 1$。为什么 65 和 4097 不是费马素数？
:::
