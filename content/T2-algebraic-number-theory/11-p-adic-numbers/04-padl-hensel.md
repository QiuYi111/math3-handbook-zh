---
title: Hensel引理
---

在@sec:padl-opening中，$\sqrt2$的每一位新数字都来自一个线性同余式。牛顿法同样如此，但步骤更少。

## p-进整数中的牛顿法

::: theorem thm:padl-hensel (亨塞尔引理)
设 $f(x) \in \mathbb{Z}_p[x]$，$a \in \mathbb{Z}_p$，满足
$$ \lvert f(a) \rvert_p < \lvert f'(a) \rvert_p^2 . $$ {#eq:padl-hensel}
则恰有一个根$\xi \in \mathbb{Z}_p$满足$f(x)$和$\lvert \xi - a \rvert_p < \lvert f'(a) \rvert_p$。它满足$\lvert \xi - a \rvert_p = \lvert f(a)/f'(a) \rvert_p$和$\lvert f'(\xi) \rvert_p = \lvert f'(a) \rvert_p$。令$t = \lvert f(a) \rvert_p/\lvert f'(a) \rvert_p^2 < 1$。序列
$$ a_0 = a , \qquad a_{n + 1} = a_n - \frac{f(a_n)}{f'(a_n)} $$ {#eq:padl-newton}
有定义，且对所有$n$都有$\lvert \xi - a_n \rvert_p \leq \lvert f'(a) \rvert_p\, t^{2^n}$。
:::

::: lean thm:padl-hensel
:::

这是**p-进整数上的亨塞尔引理**。最常见的情形是$\lvert f'(a) \rvert_p = 1$。此时条件说明：在模$p$下，$a$是根，且$f'(a) \not\equiv 0 \pmod p$（N3，@exr:cmpl-hensel-lemma）。

::: proof
设 $d = \lvert f'(a) \rvert_p$，则 $0 < d \leq 1$。我们省略绝对值符号的下标$p$。对$x, h \in \mathbb{Z}_p$，$f(x + h)$关于$h$的幂级数展开的系数属于$\mathbb{Z}_p$，所以
$$ f(x + h) = f(x) + f'(x)h + g h^2 , \qquad f'(x + h) = f'(x) + g_1h $$ {#eq:padl-taylor}
其中$g, g_1 \in \mathbb{Z}_p$依赖于$x$和$h$。

*一步。* 令$h = -f(a)/f'(a)$。则$\lvert h \rvert = td < d \leq 1$，所以$a_1 = a + h$属于$\mathbb{Z}_p$。由@eq:padl-taylor，$f(a_1) = gh^2$，所以$\lvert f(a_1) \rvert \leq t^2d^2$。又$\lvert f'(a_1) \rvert = \lvert f'(a) + g_1h \rvert = d$，因为$\lvert g_1h \rvert < d$。因此$a_1$满足同样的假设，$d$不变，只是把$t$换成$t^2$或更小的值。

*所有步骤。* 由归纳法可知序列有定义，且$\lvert f'(a_n) \rvert = d$，$\lvert f(a_n) \rvert \leq d^2t^{2^n}$，$\lvert a_{n + 1} - a_n \rvert \leq dt^{2^n}$。所以$(a_n)$是柯西序列，其极限$\xi$属于$\mathbb{Z}_p$。函数$f$连续，所以$f(\xi) = 0$和$\lvert f'(\xi) \rvert = d$。对$m > n$，强三角不等式给出$\lvert a_m - a_n \rvert \leq dt^{2^n}$，而$m \to \infty$给出了$\lvert \xi - a_n \rvert$的界。

*距离。* 若$t = 0$，则$\xi = a$。否则$\lvert a_1 - a \rvert = td$且$\lvert \xi - a_1 \rvert \leq dt^2 < td$。由@eq:padl-isosceles得$\lvert \xi - a \rvert = td$，这等于$\lvert f(a)/f'(a) \rvert$。

*仅有一个根。* 设$\xi$和$\xi + h$为距离小于$d$的$a$的根。则$\lvert h \rvert < d$。由@eq:padl-taylor在$\xi$处得$f'(\xi)h = -gh^2$。左边的绝对值为$d\lvert h \rvert$，右边至多为$\lvert h \rvert^2$。对于$h \neq 0$，这得到$d \leq \lvert h \rvert$，矛盾。
:::

::: example ex:padl-newton (倍增的数字)
对于$\mathbb{Z}_7$中的$f(x) = x^2 - 2$和$a = 3$，有$d = 1$和$t = \frac17$。该序列是$3$、$\frac{11}{6}$、$\frac{193}{132}, \dots$，误差不超过$7^{-1}, 7^{-2}, 7^{-4}, 7^{-8}, \dots$。因此前$1$、$2$、$4$、$8$位数字是正确的（@fig:padl-newton）。对于实数，牛顿法只能近似性地使正确的小数位数翻倍。这里位数是精确的。
:::

::: figure fig:padl-newton {fig=t2-padl-newton width=0.95}
$\sqrt2 \in \mathbb{Z}_7$的前几个牛顿近似在 $7$ 进制下的数字，最低位在左边。填充的格子是第一个错误之前的数字。它们的个数是$1$、$2$、$4$、$8$。
:::

::: algorithm alg:padl-newton (用牛顿法求$\mathbb{Z}_p$中的根) {lean="none: the specification of the iteration of Newton is its quadratic convergence modulo powers of p, and the Hensel lemma of Mathlib gives only the root"}
输入：整系数多项式$f(x)$，满足@eq:padl-hensel的整数$a$，以及$n$。输出：多项式@thm:padl-hensel的根$\xi$，在模$p^n$下。

```go file=examples/T2/padic/padic.go region=newton
// Root returns modulo p^n the root of f that belongs to a, by Newton's
// method. The hypothesis is |f(a)| < |f'(a)|^2, else ok is false.
func Root(f []int64, a, p int64, n int) (root *big.Int, ok bool) {
    x, g := big.NewInt(a), derivative(f)
    c := val(eval(g, x), p)
    if val(eval(f, x), p) <= 2*c {
        return nil, false
    }
    pc, q := pow(p, c), pow(p, n+c)
    for {
        y, d := eval(f, x), eval(g, x)
        if val(y, p) >= n+c { // the distance to the root is at most p^-n
            return x.Mod(x, pow(p, n)), true
        }
        y.Quo(y, pc)
        d.Quo(d, pc)
        y.Mul(y, d.ModInverse(d, q))
        x.Mod(x.Sub(x, y), q)
    }
}
```
:::

程序必须除以$f'(a_k)$，而它能被$p^c$整除，且带有$c = v_p(f'(a))$。因此它在计算时使用比返回结果多$c$的位数。

## 平方数

::: proposition prop:padl-squares ($\mathbb{Q}_p$中的平方数) {lean="none: the square classes of the p-adic numbers need the lemma of Hensel with case work at 2, a long proof that Mathlib does not have"}
设$x = p^ku$，其中$k \in \mathbb{Z}$且$u \in \mathbb{Z}_p$是单位。

1. 当$p$为奇素数时，$x$是$\mathbb{Q}_p$中的平方数，当且仅当$k$为偶数且$u$是模$p$的平方数。
2. 当$p = 2$时，$x$是$\mathbb{Q}_2$中的平方数，当且仅当$k$为偶数且$u \equiv 1 \pmod 8$。

因此，$\mathbb{Q}_p^\times$ 模平方有$4$个元素（$p$为奇数时），以及$8$个元素（$p = 2$时）。
:::

证明见@exr:padl-squares。对于$p = 2$，根由$a = 1$求得，其中$f(x) = x^2 - u$。这里$f'(1) = 2$不是单位，而条件@eq:padl-hensel是$\lvert 1 - u \rvert_2 < \frac14$。这是模$8$的条件。@fig:padl-squares比较了$\mathbb{Z}_7$和$\mathbb{Z}_2$。

::: figure fig:padl-squares {fig=t2-padl-squares width=0.95}
$\mathbb{Z}_7$中的单位按第一位数字分类，$\mathbb{Z}_2$中的单位按前三位数字分类。填满的类由平方数组成，其余类不含平方数。对$p = 7$，第一位数字决定；对$p = 2$，需要三位数字。
:::

没有域 $\mathbb{Q}_p$ 有顺序。事实上，根据命题，$1 - p^3$ 是一个平方 $y^2$。因此，$y^2 + 1 + \dots + 1 = 0$ 是 $p^3 - 1$ 项之和，每一项都是 $1$，而在有序域中，非零平方的和是正的。

::: pitfall pit:padl-mod-2
模 $p$ 的解在导数为零时并不足够。同余式 $x^2 \equiv 3 \pmod 2$ 有解 $1$，但 $3$ 在 $\mathbb{Q}_2$ 中不是平方数，因为 $3 \not\equiv 1 \pmod 8$。始终将 $\lvert f(a) \rvert_p$ 与 $\lvert f'(a) \rvert_p^2$ 进行比较。
:::

## 单位根

::: proposition prop:padl-roots-of-unity (单位根的$(p - 1)$次根) {lean="none: Mathlib has no Teichmüller lift into the p-adic integers, and the count of the roots of unity of order p minus 1 through the lemma of Hensel is long"}
方程 $x^{p - 1} = 1$在 $\mathbb{Q}_p$ 中恰好有 $p - 1$ 个解。这些解都是单位，且在每个非零模 $p$ 的同余类中恰好有一个。
:::

::: proof
一个解具有 $\lvert x \rvert_p^{p - 1} = 1$，因此它是单位。设 $f(x) = x^{p - 1} - 1$ 和 $a \in \{1, \dots, p - 1\}$。由费马小定理得 $f(a) \equiv 0 \pmod p$，且 $f'(a) = (p - 1)a^{p - 2}$ 是单位。由 @thm:padl-hensel 知，在 $a$ 的同余类中恰好有一个根。
:::

在$\mathbb{Q}_5$中，四个解是$\pm1$以及$-1$的两个平方根。属于$2$类的那个解的数字以$2, 1, 2, 1$开头。

::: check chk:padl-hensel
1. 对于哪些素数$3$、$5$、$7$、$11$，方程$x^2 = 5$在$\mathbb{Q}_p$中有解？
2. 多项式$f(x) = x^2 - 17$有$f(1) = -16$。@thm:padl-hensel关于在$\mathbb{Z}_2$中由$a = 1$给出的根说了什么？它距离$1$有多远？
3. 证明每一个单位 $u \in \mathbb{Z}_3$ 且具有 $u \equiv 1 \pmod 9$ 的元素在 $\mathbb{Z}_3$ 中是立方数。$4$ 在 $\mathbb{Z}_3$ 中是立方数吗？
:::
