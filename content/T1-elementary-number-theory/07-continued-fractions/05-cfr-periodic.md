---
title: 二次无理数
---

$\varphi$和$\sqrt 2$的连分数展开是循环的。本节说明，循环的连分数展开恰好对应于二次方程的根。

::: definition def:cfr-quadratic-irrational (二次无理数)
**二次无理数**是指满足$A x^2 + B x + C = 0$的无理实数$x$，其中$A$、$B$、$C$为整数且不全为零。等价地，二次无理数是形如$x = (P + \sqrt d)/Q$的数，其中$P$、$Q \neq 0$为整数，$d > 0$为不是完全平方数的正整数。它的共轭是$x' = (P - \sqrt d)/Q$。
:::

两种形式由求根公式等价。形如$r + s\sqrt d$的数与有理数$r$和$s$的和、积与商仍具有相同形式，并且共轭运算与这些运算相容。因此，对每个二次无理数$x$以及满足$ae - bc \neq 0$的整数，$(ax + b)/(cx + e)$都是二次无理数。

若存在$m \geq 0$和$k \geq 1$，使得对一切$n \geq m$都有$a_{n+k} = a_n$，则称展开式为**循环连分数**。记作$[a_0; \dots, a_{m-1}, \overline{a_m, \dots, a_{m+k-1}}]$，满足条件的最小$k$称为周期长度。若$m = 0$，则展开式是纯循环的。例如$\sqrt 2 = [1; \overline{2}]$和$\varphi = [\overline{1}]$。

::: proposition prop:cfr-euler-periodic (周期展开是二次的)
若$x$的连分数展开是循环的，则$x$是二次无理数。
:::

::: proof
展开式是无限的，所以$x$是无理数。设$y = x_m = [\overline{a_m, \dots, a_{m+k-1}}]$。则$y = [a_m; \dots, a_{m+k-1}, y]$。由@thm:cfr-recurrence得$y = (y P + P')/(y Q + Q')$，其中$P, P', Q, Q'$为整数且$Q > 0$。因此$Q y^2 + (Q' - P) y - P' = 0$，且$y$是二次无理数。再由@thm:cfr-recurrence得$x = (y p_{m-1} + p_{m-2})/(y q_{m-1} + q_{m-2})$，这些系数的行列式为$\pm 1$。所以$x$也是二次无理数。
:::

## 拉格朗日定理

逆命题更难。其证明只用整数进行展开。将$(P + \sqrt D)/Q$的分子和分母同乘以$|Q|$，得到$x = (P_0 + \sqrt d)/Q_0$的形式，其中$Q_0 \mid d - P_0^2$，且$d = D Q^2$。

::: proposition prop:cfr-sqrt-algorithm (整数的展开)
设$x = (P_0 + \sqrt d)/Q_0$，其中$d > 0$为正整数且不是完全平方数，$Q_0 \neq 0$，$Q_0 \mid d - P_0^2$。定义
$$
a_k = \left\lfloor \frac{P_k + \sqrt d}{Q_k} \right\rfloor, \qquad P_{k+1} = a_k Q_k - P_k, \qquad Q_{k+1} = \frac{d - P_{k+1}^2}{Q_k} .
$$
则$P_k$和$Q_k$都是整数，满足$Q_k \neq 0$和$Q_k \mid d - P_k^2$，且$x_k = (P_k + \sqrt d)/Q_k$是$x$的完全商。若$Q_k > 0$，则$a_k = \lfloor (P_k + \lfloor \sqrt d \rfloor)/Q_k \rfloor$。
:::

::: proof
设命题对$k$成立。则$P_{k+1} \equiv -P_k \pmod{Q_k}$，因此$d - P_{k+1}^2 \equiv d - P_k^2 \equiv 0 \pmod{Q_k}$，且$Q_{k+1}$是整数。它不为0，因为$d$不是完全平方数。它整除$d - P_{k+1}^2 = Q_k Q_{k+1}$。接下来，
$$
\frac{1}{x_k - a_k} = \frac{Q_k}{\sqrt d - P_{k+1}} = \frac{Q_k (\sqrt d + P_{k+1})}{d - P_{k+1}^2} = \frac{P_{k+1} + \sqrt d}{Q_{k+1}} .
$$
对最后一个结论，设$r = \lfloor \sqrt d \rfloor$，则$r < \sqrt d < r + 1$。若有整数$j$满足$(P_k + r)/Q_k < j \leq (P_k + \sqrt d)/Q_k$，就会得到一个整数$j Q_k$，严格位于$P_k + r$和$P_k + r + 1$之间。
:::

::: theorem thm:cfr-lagrange-periodic (拉格朗日定理)
每一个二次无理数的展开都是周期性的。
:::

::: proof
将$x = (P_0 + \sqrt d)/Q_0$写成@prop:cfr-sqrt-algorithm的形式。对$x = [a_0; \dots, a_{k-1}, x_k]$进行共轭运算得到$x' = (x_k' p_{k-1} + p_{k-2})/(x_k' q_{k-1} + q_{k-2})$。解出$x_k'$，
$$
x_k' = -\frac{q_{k-2}}{q_{k-1}} \cdot \frac{x' - p_{k-2}/q_{k-2}}{x' - p_{k-1}/q_{k-1}} .
$$
当$k \to \infty$时，所有连分数近似值都趋近于$x \neq x'$，因此最后的分数趋近于1。所以对所有足够大的$k$，有$x_k' < 0$。对这些$k$，有$x_k > 1 > 0 > x_k'$。再由$x_k - x_k' = 2\sqrt d/Q_k > 0$得$Q_k > 0$。另外，由$x_k x_k' = (P_k^2 - d)/Q_k^2 < 0$得$|P_k| < \sqrt d$。并且$Q_k \leq Q_k Q_{k+1} = d - P_{k+1}^2 \leq d$。因此，当$k$足够大时，数对$(P_k, Q_k)$只取有限多个值，所以某个数对会重复出现：$(P_j, Q_j) = (P_{j+l}, Q_{j+l})$，其中$l \geq 1$。于是$x_j = x_{j+l}$；又因为每个完全商确定了它之后的所有完全商，所以对所有$n \geq j$都有$a_{n+l} = a_n$。
:::

欧拉在1737年证明了循环展开式对应于二次方程的解[@euler1744]，拉格朗日在1770年证明了其逆命题[@lagrange1770a]。

## 纯周期展开式

哪些二次无理数具有纯循环展开式？若$x > 1$且$-1 < x' < 0$，则称$x$为约化的。伽罗瓦在他的第一篇论文（1829年）中回答了这个问题[@galois1829]。

::: proposition prop:cfr-galois (伽罗瓦定理)
二次无理数$x$具有纯循环展开式，当且仅当它是约化的。此时，若$x = [\overline{a_0; a_1, \dots, a_{k-1}}]$，则数$-1/x'$具有倒序的循环节$[\overline{a_{k-1}; \dots, a_1, a_0}]$。
:::

证明见@exr:cfr-galois。图@fig:cfr-reduced显示了约化数在$(x, x')$平面中形成的带状区域。

::: figure fig:cfr-reduced {fig=t1-cfr-reduced width=0.95}
二次无理数$x$对应于点$(x, x')$。纯循环的二次无理数，例如$\varphi$、$1 + \sqrt 2$和$2 + \sqrt 7$，位于阴影带$x > 1$、$-1 < x' < 0$内。数$\sqrt 2$、$\sqrt 7$、$2 + \sqrt 3$和$\sqrt{13}/2$在带外，它们的展开式只从$a_1$开始才循环。
:::

## $d$的平方根

设$d > 0$不是完全平方数，$a_0 = \lfloor \sqrt d \rfloor$。数$a_0 + \sqrt d$是约化的，因为它的共轭$a_0 - \sqrt d$在$(-1, 0)$内。由伽罗瓦定理，它是纯循环的，第一个部分商是$2a_0$。减去$a_0$得
$$
\sqrt d = [a_0; \overline{a_1, a_2, \dots, a_{k-1}, 2a_0}] .
$$
这里$-1/(a_0 - \sqrt d) = 1/(\sqrt d - a_0) = x_1 = [\overline{a_1; \dots, a_{k-1}, 2a_0}]$，由伽罗瓦定理它等于$[\overline{a_{k-1}; \dots, a_1, 2a_0}]$。比较这两个展开式，$(a_1, \dots, a_{k-1})$正着读和倒着读相同。递推关系@prop:cfr-sqrt-algorithm从$P_0 = 0$和$Q_0 = 1$开始，循环节在第一个满足$Q_k = 1$的$k \geq 1$处结束，此时$a_k = 2a_0$。Go 函数`Sqrt`只用整数：

```go file=examples/T1/contfrac/contfrac.go region=sqrt
// Sqrt returns a_0 and one period of the expansion of the square root of d,
// for d > 0 not a square, by the recurrence m' = d_k a_k - m,
// d' = (d - m'^2)/d_k, a' = floor((a_0 + m')/d'), in integers only. The
// period ends at the first partial quotient 2 a_0.
func Sqrt(d int64) (int64, []int64) {
    a0 := int64(math.Sqrt(float64(d)))
    for a0*a0 > d {
        a0--
    }
    for (a0+1)*(a0+1) <= d {
        a0++
    }
    if a0*a0 == d {
        return a0, nil
    }
    var period []int64
    m, dk, a := int64(0), int64(1), a0
    for a != 2*a0 {
        m = dk*a - m
        dk = (d - m*m) / dk
        a = (a0 + m) / dk
        period = append(period, a)
    }
    return a0, period
}
```

它给出$\sqrt 3 = [1; \overline{1, 2}]$、$\sqrt 7 = [2; \overline{1, 1, 1, 4}]$、$\sqrt{13} = [3; \overline{1, 1, 1, 1, 6}]$、$\sqrt{19} = [4; \overline{2, 1, 3, 1, 2, 8}]$和$\sqrt{61} = [7; \overline{1, 4, 3, 1, 2, 2, 1, 3, 4, 1, 14}]$。图@fig:cfr-sqrt-periods显示了周期长度。测试对$d \leq 1000$检查：每个循环节在$2a_0$之前都是回文，且第一个循环节末尾的连分数近似值$p_{k-1}/q_{k-1}$满足$p_{k-1}^2 - d q_{k-1}^2 = (-1)^k$。第8章证明这一点，并用来解佩尔方程。

::: figure fig:cfr-sqrt-periods {fig=t1-cfr-sqrt-periods width=0.95}
周期长度$k$，即$\sqrt d$的周期长度，对非平方数$d \leq 200$作图。奇数长度为橙色，偶数长度为蓝色。最长周期为22，出现在$d = 166$；$d = 61$的周期长度为11。
:::

::: check chk:cfr-periodic
1. 求$[\overline{2; 1}]$的值，写成$(P + \sqrt d)/Q$的形式。
2. 运行@prop:cfr-sqrt-algorithm的递推关系式，共$\sqrt{14}$次。
3. $(1 + \sqrt{13})/2$是否可约？伽罗瓦定理对其扩张有何说法？
:::
