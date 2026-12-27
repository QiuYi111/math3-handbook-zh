---
title: 计算区域
---

这些证明对所有高度都给出了一个窄条带。计算机可以把一个高度有界的更大的集合整个排除掉。

## 矩形内无零

由@thm:argp-argument-principle可知，当$s$沿边界绕行一圈时，包含$1$的矩形的$\zeta$的零点个数等于$\zeta(s)$绕$0$的圈数。如果对相邻样本点之间的$\zeta'$没有界，样本点本身并不能证明圈数。对@eq:anzf-zeta-em关于$K = 0$求导。余项在$\sigma > -1$上全纯，而@eq:cif-estimates在以$s$为圆心、半径为$\frac12$的圆上有界，这就给出了它的导数的界。对于$\sigma \ge 0$和$N \ge 2$，由此得到
$$ |\zeta'(s)| \le \sum_{n < N} \frac{\log n}{n^\sigma} + N^{1 - \sigma} \Big( \frac{\log N}{|s - 1|} + \frac{1}{|s - 1|^2} \Big) + \frac{\log N}{2N^\sigma} + \frac{(|s| + \frac12)(|s| + \frac32)}{6 (\sigma + \frac12) N^{\sigma + 1/2}} . $$ {#eq:anzr-derivative-bound}

::: algorithm alg:anzr-certificate (矩形内无零)
**Input:** 一个矩形，满足$\sigma \ge 0$和$t \ge 1$，以及$\zeta$的一个值的误差界$\varepsilon$。

1. 先把四条边作为边界的各段。
2. 对于中点为$m$、半长为$r$的一段，计算$\zeta(m)$，并由@eq:anzr-derivative-bound得到$|\zeta'|$在该段上的界$D$。
3. 如果$|\zeta(m)| > Dr + 3\varepsilon$，那么该段的像位于一个不包含$0$的圆盘内。把该段上的角度变化累加进去。否则，把该段分成两半，回到第2步。

**Output:** 各角度之和除以$2\pi$。这就是矩形内的零点数。
:::

```go file=examples/T3/regions/certificate.go region=certificate
m, r := (a+b)/2, cmplx.Abs(b-a)/2
v, eps := value(m)
size := cmplx.Abs(m) + r
D := DerivativeBound(math.Min(real(a), real(b)), size, math.Min(imag(a), imag(b)), int(size)+10)
if cmplx.Abs(v) > D*r+3*eps {
    va, _ := value(a)
    vb, _ := value(b)
    angle += cmplx.Phase(v/va) + cmplx.Phase(vb/v)
    pieces++
    return true
}
return r > 1e-9 && walk(a, m) && walk(m, b)
```

列表给出的是区间$a$到$b$上的函数`walk(a, b)`。如果边界上没有零点，算法就会停止。对于矩形$0.51 \le \sigma \le 1$，$1 \le t \le 50$，它用了$2323$段，找到$0$圈（@fig:anzr-argument）。对于$0.4 \le \sigma \le 1$，它用了$2005$段，找到$10$圈。这些就是第2.9节的十个零点。由关于$\sigma = \frac12$的对称性，矩形$0 \le \sigma \le 0.49$中也没有零点。

$\zeta'$的界和截断误差的界都已证明。舍入误差则没有证明：程序对一个值允许$10^{-10}$的误差，但没有证明。用区间算术进行计算可以补上这个缺口。

::: figure fig:anzr-argument {fig=t3-anzr-argument width=0.7}
矩形$0.51 \le \sigma \le 1$，$1 \le t \le 20$的边界在$\zeta$下的像。矩形的左边是实线，右边是虚线，两条短边是点线。曲线经过$0$处的交叉点附近，但并未绕过它。
:::

## 没有实数零点

对于模$q$的实特征$\chi$，设$S(x) = \sum_{n \le x} \chi(n)$。由部分求和，对$\sigma > 0$和$\chi \neq \chi_0$，
$$ L(\sigma, \chi) = \sigma \int_1^\infty S(x) \, x^{-\sigma - 1} \, dx . $$ {#eq:anzr-l-integral}
若没有$S(x)$为负数，则对所有$\sigma > 0$有$L(\sigma, \chi) > 0$。$\chi_{-7}$的和为$1, 2, 1, 2, 1, 0$。对于$\chi_5$，它们是$1, 0, -1, 0$，该检验失败。

如果失败，我们从$\frac12$到$1$逐步进行。对@eq:anzr-l-integral求导，并使用$|1 - \sigma \log x| \le 1 + \sigma \log x$。这得到
$$ |L'(\sigma, \chi)| \le \int_1^\infty |S(x)| \, (1 + \sigma \log x) \, x^{-\sigma - 1} \, dx . $$ {#eq:anzr-slope}
被积函数在$\sigma$增大时减小。因此在$\sigma$处的界对所有更大的值都成立。

::: algorithm alg:anzr-real-zeros (L 没有实零点)
**Input:** 一个基本判别式$D$，满足$q = |D|$。

1. 计算$S(1), \dots, S(q - 1)$。如果其中没有负数，就停止：对$\sigma > 0$有$L(\sigma, \chi_D) > 0$。
2. 填入$\sigma = \frac12$。
3. 用@alg:anch-l-value计算$L(\sigma, \chi_D)$的下界$v$，并计算@eq:anzr-slope右端的上界$B$。如果$v$不为正数，就以无结果停止。
4. 将$\sigma$替换为$\sigma + 0.99 \frac vB$。如果$\sigma \le 1$，则进入步骤3。

**Output:** 一个证明，说明除舍入误差外，对$\frac12 \le \sigma \le 1$有$L(\sigma, \chi_D) > 0$。
:::

```go file=examples/T3/regions/realzeros.go region=realzeros
S, low, _ := PartialSums(D)
if low >= 0 {
    return 0, math.Inf(1), true
}
chi := characters.Quadratic(D)
least = math.Inf(1)
for sigma := 0.5; sigma <= 1; values++ {
    v, bound := characters.LValue(complex(sigma, 0), chi, 3, 6)
    least = math.Min(least, real(v))
    step := (real(v) - bound - Round) / SlopeBound(S, sigma)
    if step < 1e-7 {
        return values, least, false
    }
    sigma += 0.99 * step
}
return values, least, true
```

| $\lvert D \rvert \le$ | 判别式 | 第1步就够了 | $L$的值的个数 | 一个$D$对应的最多个数 | 最少个数 |
|---|---|---|---|---|---|
| $200$ | $122$ | $42$ | $346$ | $30$ | $0.0671$ |
| $1000$ | $607$ | $158$ | $2074$ | $30$ | $0.0671$ |
| $10000$ | $6086$ | $1157$ | $27299$ | $80$ | $0.0223$ |

在前两行中，$D = -163$需要的值的个数最多，而它的最小值的个数最少。在最后一行中，这两个判别式是$D = 7213$和$D = -2787$。没有一种情况失败（@fig:anzr-real-zeros）。因此当$|D| \le 10^4$时，$L(s, \chi_D)$在$[\frac12, 1]$上没有实零点，再由@prop:anch-zeros可知它在$(0, 1)$上也没有实零点。关于舍入的说明在这里也适用。

::: figure fig:anzr-real-zeros {fig=t3-anzr-real-zeros width=0.85}
$L(\sigma, \chi_D)$在$[\frac12, 1]$上，对$122$个满足$1 < |D| \le 200$的基本判别式。粗曲线是$D = -163$。没有曲线达到$0$。图在高度$3$处截断。
:::

::: check chk:anzr-computing
1. 如果零位于矩形的一边上，@alg:anzr-certificate会怎样？
2. 求$\chi_{-8}$的部分和，并证明$L(\sigma, \chi_{-8}) > 0$对$\sigma > 0$成立。
3. 表格是否证明了$q \le 10^4$不存在例外零点？
:::
