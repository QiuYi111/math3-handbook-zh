---
title: 点的计数
---

本章中$q = p^k$，其中$p$是素数，$E$是$\mathbb{F}_q$上的椭圆曲线（@def:glaw-elliptic-curve）。群$E(\mathbb{F}_q)$是有限的。每个$x \in \mathbb{F}_q$至多给出两个点，所以$\#E(\mathbb{F}_q) \le 2q + 1$。本节计算素域上的点数。

## Legendre 符号的计数

对于奇素数$p$和整数$a$，记$\left(\frac{a}{p}\right)$为勒让德符号（@def:qres-legendre）。当$p \mid a$时，它为$0$；否则，当$a$是或不是模$p$的平方时，它分别为$1$或$-1$。非零平方$a$恰好有两个平方根。

::: proposition prop:ecff-legendre-count (Legendre 符号的计数)
设$p$为奇素数，$E$为定义在$\mathbb{F}_p$上的椭圆曲线，其方程为$[a_1, a_2, a_3, a_4, a_6]$。令$f(x) = 4x^3 + b_2x^2 + 2b_4x + b_6$，其中$b_2, b_4, b_6$如@def:glaw-discriminant所述。则
$$ \#E(\mathbb{F}_p) = p + 1 + \sum_{x \in \mathbb{F}_p} \left(\frac{f(x)}{p}\right) . $$ {#eq:ecff-legendre-count}
对于$y^2 = x^3 + ax + b$，其和为$\left(\frac{x^3 + ax + b}{p}\right)$。
:::

::: proof
将方程乘以 4，并对左边配方。取@def:glaw-discriminant中的$b_2 = a_1^2 + 4a_2$、$b_4 = 2a_4 + a_1a_3$和$b_6 = a_3^2 + 4a_6$，方程变为
$$ (2y + a_1x + a_3)^2 = 4x^3 + b_2x^2 + 2b_4x + b_6 = f(x) . $$
因为 2 可逆，对每个固定的$x$，$y \mapsto 2y + a_1x + a_3$是$\mathbb{F}_p$的双射。因此第一个坐标为$x$的仿射点的个数，等于$Y^2 = f(x)$的解$Y$的个数。当$f(x)$是非零平方时有两个解，当$f(x) = 0$时有一个解，其余情形没有解。每种情形下的个数都是$1 + \left(\frac{f(x)}{p}\right)$。对$x$的$p$个值求和，再加上$O$，得到@eq:ecff-legendre-count。当$y^2 = x^3 + ax + b$时，$f = 4(x^3 + ax + b)$，且$\left(\frac{4}{p}\right) = 1$（@prop:qres-multiplicative）。
:::

在$\mathbb{F}_5$上，$y^2 = x^3 + x + 1$中$x^3 + x + 1$在$x = 0, 1, 2, 3, 4$处的值是$1, 3, 1, 1, 4$，如@ex:glaw-f5-points所示。模 5 的平方是$1$和$4$，所以符号为$1, -1, 1, 1, 1$。和为 3，且$\#E(\mathbb{F}_5) = 6 + 3 = 9$。

符号$\left(\frac{f(x)}{p}\right)$的表现大致像随机符号。因此，与$p$相比，该和应该很小，并且$\#E(\mathbb{F}_p)$应该接近$p + 1$。本章其余部分度量这个误差。

对$\mathbb{F}_q$上的椭圆曲线$E$，误差是$a = q + 1 - \#E(\mathbb{F}_q)$。对整系数曲线和良好约化素数$p$（@def:tors-good-reduction），我们记$a_p = p + 1 - \#\tilde{E}(\mathbb{F}_p)$。由@eq:ecff-legendre-count，对奇数$p$有$a_p = -\sum_x \left(\frac{f(x)}{p}\right)$。@sec:ecff-frobenius给出了$a$的正式名称：弗罗贝尼乌斯迹。

## 两张表

取$y^2 = x^3 - x$和$y^2 = x^3 + 1$。它们的判别式分别为$64$和$-432$，因此当$p$为奇数时，第一个是定义在$\mathbb{F}_p$上的椭圆曲线，第二个则是定义在$p \ge 5$上的椭圆曲线。表格列出了$\#E(\mathbb{F}_p)$和$a_p$在$p \le 23$中的值。

| $p$ | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| $\#E(\mathbb{F}_p)$，其中$x^3 - x$为多项式 | 4 | 8 | 8 | 12 | 8 | 16 | 20 | 24 |
| $a_p$，其中$x^3 - x$为多项式 | 0 | $-2$ | 0 | 0 | 6 | 2 | 0 | 0 |
| $\#E(\mathbb{F}_p)$，对$x^3 + 1$ | | 6 | 12 | 12 | 12 | 18 | 12 | 24 |
| $a_p$，对$x^3 + 1$ | | 0 | $-4$ | 0 | 2 | 0 | 8 | 0 |

有两个明显规律。对于$y^2 = x^3 - x$，当$p = 3, 7, 11, 19, 23$即满足$p \equiv 3 \pmod 4$的素数时，点数为$p + 1$。对于$y^2 = x^3 + 1$，当$p = 5, 11, 17, 23$即满足$p \equiv 2 \pmod 3$的素数时，点数为$p + 1$。@sec:ecff-supersingular证明了这两个规律。在其他素数处，误差从不大：$|a_p| \le 8$，其中$p \le 23$。哈塞界$|a_p| \le 2\sqrt{p}$允许$|a_{19}| \le 8.7$，而$a_{19} = 8$已接近它。

这些值也给出了约化曲线在$\mathbb{Q}$上的点数。对于$y^2 = x^3 + 1$，@ex:tors-x3-plus-1-reduction在$p = 5$处找到 6 个点，在$p = 7$处找到 12 个点，与表中一致。

## 算法

::: algorithm alg:ecff-count (用勒让德符号表示的点)
输入：奇素数$p$和整数$a_1, a_2, a_3, a_4, a_6$。
1. 计算 $b_2$、$b_4$、$b_6$ 和 $f(x) = 4x^3 + b_2x^2 + 2b_4x + b_6$的系数模 $p$。
2. $n \gets p + 1$
3. 对于$x = 0, 1, \dots, p - 1$：
4. | $n \gets n + \left(\frac{f(x)}{p}\right)$，由欧拉准则
5. 返回 $n$
:::

由@thm:qres-euler-criterion，每个符号需要一次模$p$的幂运算，所以该算法需要$O(p \log p)$次乘法。这对$p$不超过约$10^7$的情形足够好。@sec:ecff-structure能快得多地求出一个点的阶，而勒内·斯科夫在 1985 年提出了一个运行时间是$\log p$的多项式的算法，本书不讨论。

```go file=examples/T4/ecfp/count.go region=count
// Count is #E(F_p) for a prime p. For odd p, completing the square gives
// (2y + a1 x + a3)^2 = 4x^3 + b2 x^2 + 2 b4 x + b6, so each x adds
// 1 + (f(x)/p) points and #E(F_p) = p + 1 + sum of (f(x)/p). For p = 2 it
// tries the four pairs (x, y).
func (c Curve) Count(p int64) int64 {
    if p == 2 {
        return c.countSmall(p)
    }
    c2, c1, c0 := c.cubic(p)
    n := p + 1
    for x := range p {
        f := mod(((4*x+c2)*x%p+c1)*x+c0, p) // Horner: 4x^3 + c2 x^2 + c1 x + c0
        n += int64(qres.Legendre(uint64(f), uint64(p)))
    }
    return n
}
```

当同时考察许多素数时，`Traces`用一张模$p$的平方表来代替符号。第12章称为导数为37的曲线是$y^2 + y = x^3 - x$，它有$a_2 = -2$、$a_3 = -3$、$a_5 = -2$、$a_7 = -1$和$a_{11} = -5$。它的判别式为37，所以37是唯一的不良素数。@fig:ecff-counts画出了$a_p/(2\sqrt{p})$在小于$10^4$的好素数处的取值。每个值都落在$[-1, 1]$内，这是哈塞界。

::: figure fig:ecff-counts {fig=t4-ecff-counts width=0.9}
$y^2 + y = x^3 - x$的比值$a_p/(2\sqrt{p})$，在 1228 个小于$p < 10^4$且不等于37的素数处各画一个点。所有点都在直线$-1$和$1$之间。
:::

::: check chk:ecff-counting
1. 计算$y^2 = x^3 + 2$在$\mathbb{F}_5$上的点数，使用@eq:ecff-legendre-count。
2. 为什么@prop:ecff-legendre-count的证明对$p = 2$不成立？
3. 从表格中找出$y^2 = x^3 - x$对应的$a_5$，并将其与界限$2\sqrt{5}$进行对比。
:::
