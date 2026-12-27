---
title: 借助机器计算整数上的纤维
---

## 纤维的形状

设$f \in \mathbb{Z}[x]$且$X = \operatorname{Spec}\mathbb{Z}[x]/(f)$。凡$p$上的纤维是$\operatorname{Spec}\mathbb{F}_p[x]/(\bar f)$，其中$\bar f$是$f$模$p$的约化。在@sec:aff-fibres中，我们由$\bar f$的不可约因子求出了它的点。我们往往只需知道纤维的形状：有多少个点具有剩余域$\mathbb{F}_{p^d}$和重数$e$？取值在$\mathbb{F}_{p^d}$中的点无需分解即可回答这一问题。在$\mathbb{F}_{p^d}$中的元素是$x^{p^d} - x$的根，而该式没有重根。所以$\gcd(\bar f, x^{p^d} - x)$是$\bar f$的那些次数整除$d$的不同首一不可约因子的乘积。

::: algorithm alg:fpr-fibre (纤维的形状)
*输入：* $f \in \mathbb{Z}[x]$，一个素数$p$，且$\bar f \ne 0$。*输出：* 对所有$d$和$e$，剩余域为$\mathbb{F}_{p^d}$、重数为$e$的$\operatorname{Spec}\mathbb{F}_p[x]/(\bar f)$中点的个数$n_{d, e}$。

1. 令$g = \bar f$，$d = 1$。
2. 如果$g$是常数，就停止。计算$x^{p^d}$模$g$，并计算$h = \gcd(g, x^{p^d} - x)$。
3. 对$e = 1, 2, \dots$，只要$h$不是常数：把$g$换成$g/h$，令$h' = \gcd(g, h)$，$n_{d, e} = (\deg h - \deg h')/d$，并把$h$换成$h'$。
4. 把$1$加到$d$上，然后转到第 2 步。
:::

*为何正确。* 当步骤2开始时，$g$没有次数低于$d$的因子。因此，$h$是各不同次数为$d$的因子的乘积。在步骤3中，经过$e$次除法后，$h'$是那些出现次数超过$e$次的因子的乘积。因此，$\deg h - \deg h'$等于$d$乘以恰好出现$e$次的因子个数。步骤3结束时，所有次数为$d$的因子已从$g$中移除。对每个$d$，除法至多进行$\deg f$次；而$x^{p^d}$从$x^{p^{d-1}}$出发，需要大约$\log p$次模$g$的乘法。

```go file=examples/G13/fibres/fibres.go region=fibre
g := R.Reduce(f)
x := []int{0, 1}
minusX, frob := []int{0, -1}, x
for d := 1; deg(g) > 0; d++ {
    frob = powMod(R, frob, p, g) // x^(p^d) modulo g
    h := gcd(R, g, R.Add(frob, minusX))
    for e := 1; deg(h) > 0; e++ { // h: the factors of degree d that occur e times or more
        g, _ = R.DivMod(g, h)
        next := gcd(R, g, h)
        if n := (deg(h) - deg(next)) / d; n > 0 {
            out = append(out, Points{Deg: d, Mult: e, N: n})
        }
        h = next
    }
}
```

## 所有素数上的三次多项式

设 $f = x^3 - x - 1$。该程序给出 @fig:fpr-cubic-fibres 中的纤维。

| $p$ | $x^3 - x - 1$ 模 $p$ | 纤维 |
| --- | --- | --- |
| $2$ | 不可约 | 一个剩余域为$\mathbb{F}_8$的点 |
| $5$ | $(x - 2)(x^2 + 2x + 3)$ | 一个剩余域为$\mathbb{F}_5$的点，一个剩余域为$\mathbb{F}_{25}$的点 |
| $23$ | $(x - 3)(x - 10)^2$ | 两个剩余域为$\mathbb{F}_{23}$的点，其中一个是二重点 |
| $59$ | $(x - 4)(x - 13)(x - 42)$ | 三个剩余域为$\mathbb{F}_{59}$的点 |

::: figure fig:fpr-cubic-fibres {fig=g13-fpr-cubic-fibres width=1.0}
在素数上构造的方案$\operatorname{Spec}\mathbb{Z}[x]/(x^3 - x - 1)$，到 $59$为止。小圆点表示剩余域为 $\mathbb{F}_p$的点。带数字的环表示剩余域次数为该数字的点。在$23$上有一个二重点。
:::

在所有纤维中，次数乘以重数的和为$3$。为了从几何角度看，我们将纤维基变到$\overline{\mathbb{F}}_p$。这时剩余次数就消失了。几何纤维在$p \ne 23$时有三个点，在$p = 23$时不是约化的。$\bar f$有二重根，当且仅当$p$整除$f$的判别式，该判别式为$4 - 27 = -23$。域$\mathbb{F}_p$是完美域，因此由@prop:fpr-perfect可知，纤维是约化的，当且仅当几何纤维是约化的。所以$23$是唯一一个纤维非约化的素数。

三种形状中，哪一种在素数$p$上出现？可以证明，$p$上的任何同余条件都不能回答这个问题；原因是伽罗瓦群$S_3$不是阿贝尔群。我们不用这一点。在@exr:fpr-frequencies中，你来数这些形状。

## 在有限环中取值计数点

对于圆，我们求模 $m$ 的解。这是关于$C(\mathbb{Z}/m)$的问题，而不是关于纤维的问题。检验所有数对$(x, y)$需要$m^2$步。按$x^2$的值排序更好。

::: algorithm alg:fpr-count (两个平方和方程的解)
*输入：* $m \ge 1$。*输出：* 满足$x^2 + y^2 = 1$的$(x, y)$在$\mathbb{Z}/m$中的个数。

1. 对每个$s \in \mathbb{Z}/m$，设$r_s$为满足$x^2 = s$的$x$的个数。遍历所有$x$，就得到所有$r_s$。
2. 返回 $\sum_s r_s\,r_{1 - s}$。
:::

*为何正确。* 方案$C$是一个纤维积：它由$\mathbb{A}^1_{\mathbb{Z}}$中的两个点构成的对组成，满足$x^2$和$1 - y^2$相等。因此，$C(\mathbb{Z}/m)$是集合$\mathbb{Z}/m$的两个副本在$\mathbb{Z}/m$（@eq:fpr-functor）上的纤维积，我们逐个纤维计数。该算法需要$2m$步。

```go file=examples/G13/fibres/fibres.go region=count
roots := make([]int, m) // roots[s] is the number of x in Z/m with x^2 = s
for x := range m {
    roots[x*x%m]++
}
n := 0
for s := range m {
    n += roots[s] * roots[(1-s+m)%m]
}
return n
```

这些数字见@sec:fpr-opening中的表。设$N(m)$为模$m$的解的个数。由中国剩余定理，当$m$与$n$互素时，有$N(mn) = N(m)N(n)$。例如，$N(12) = N(4)N(3) = 8 \cdot 4 = 32$。程序还给出$2 \le k \le 11$时的$N(2^k) = 2^{k + 1}$。

::: check chk:fpr-computing
1. 手算@alg:fpr-fibre，取$f = x^4 + 2x^2 + 1$和$p = 3$。
2. 求$\operatorname{Spec}\mathbb{Z}[x]/(2x - 1)$在$2$及$3$处的纤维。
3. 有多少个取值在$\mathbb{F}_{125}$中的点属于$\operatorname{Spec}\mathbb{Z}[x]/(x^3 - x - 1)$在$5$处的纤维？有多少个取值在$\mathbb{F}_{25}$中的点属于该纤维？
4. 从上述陈述中找出$N(1000)$和$N(5^k) = 5^{k - 1}N(5)$。
:::
