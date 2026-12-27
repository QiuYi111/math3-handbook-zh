---
title: 多变量除法
---

在$P$上固定一个单项式序。开头的例子变成一个定理和一个算法。

::: theorem thm:grob-division (多变量除法)
设$f \in P$，并设$f_1, \dots, f_s$是$P$中的非零多项式，满足$s \ge 0$。存在$q_1, \dots, q_s, r \in P$，使得
$$ f = q_1 f_1 + \dots + q_s f_s + r $$ {#eq:grob-division}
使得

1. $r$中的任何一项都不能被$\mathrm{LM}(f_1), \dots, \mathrm{LM}(f_s)$中的任何一项整除；
2. 对每个满足$q_i \ne 0$的$i$，$\mathrm{LM}(q_i f_i) \le \mathrm{LM}(f)$；并且若$r \ne 0$，则$\mathrm{LM}(r) \le \mathrm{LM}(f)$。
:::

::: proof
我们保留多项式 $p, q_1, \dots, q_s, r$ 与
$$ f = p + q_1 f_1 + \dots + q_s f_s + r . $$ {#eq:grob-invariant}
一开始$p = f$，其他人是$0$。当$p \ne 0$时，我们做一步。

- 若某个$\mathrm{LM}(f_i)$整除$\mathrm{LM}(p)$，取第一个这样的$i$，并令$t = \mathrm{LT}(p)/\mathrm{LT}(f_i)$。把$p$换成$p - t f_i$，把$q_i$换成$q_i + t$。
- 否则将$p$替换为$p - \mathrm{LT}(p)$，并将$r$替换为$r + \mathrm{LT}(p)$。

两步都保持@eq:grob-invariant。第一步中，$\mathrm{LT}(t f_i) = \mathrm{LT}(p)$，所以首项相消。因此两种情况下，新的$p$都是$0$，或其首项单项式更小。由@prop:grob-well-ordered可知下降终止，且只在$p = 0$时终止。这得到@eq:grob-division。

性质1成立，因为进入$r$的每一项都通过了检验。对于性质2，始终有$\mathrm{LM}(p) \le \mathrm{LM}(f)$。所以$r$的每一项的单项式至多为$\mathrm{LM}(f)$。并且在该步骤的$p$下，$q_i f_i$是多项式$t f_i$之和，满足$\mathrm{LM}(t f_i) = \mathrm{LM}(p) \le \mathrm{LM}(f)$。
:::

::: lean thm:grob-division
:::

证明中的过程就是**多变量除法算法**。我们称$q_1, \dots, q_s$为它的商，称$r$为其除以列表$f_1, \dots, f_s$的*余式*。若$f = 0$，则没有步骤，所有商和余式都是$0$。当$n = 1$，即$s = 1$时，这就是通常的除法。

例如，将$f = x^3 + 2xy + y$按字典序除以$f_1 = x^2 - y$和$f_2 = xy - 1$。@fig:grob-division展示了四个步骤。结果是
$$ x^3 + 2xy + y = x(x^2 - y) + 3(xy - 1) + (y + 3) . $$ {#eq:grob-division-run}

::: figure fig:grob-division {fig=a7-grob-division width=0.9}
在字典序下，将$x^3 + 2xy + y$除以$x^2 - y$和$xy - 1$。每行显示剩余部分，箭头显示其首项去了哪里：进入第一个商、第二个商，或余式。
:::

::: algorithm alg:grob-divide (多变量除法)
输入：一个多项式`f`和`fs`个非零有理系数多项式组成的列表，每个多项式按序`o`中最大单项式在前的顺序排好。输出：@thm:grob-division的商和余式。

```go file=examples/A7/groebner/groebner.go region=divide
// Divide returns the quotients and the remainder of f on division by fs.
// It tries the divisors in the order of the list, and none of them is 0.
func (o Order) Divide(f Poly, fs []Poly) (q []Poly, r Poly) {
    q = make([]Poly, len(fs))
    for len(f) > 0 {
        lead, i := f[0], 0
        for i < len(fs) && !divides(fs[i][0].E, lead.E) {
            i++
        }
        if i == len(fs) {
            r, f = append(r, lead), f[1:]
            continue
        }
        t := quo(lead, fs[i][0])
        q[i] = append(q[i], t)
        f = o.sub(f, t, fs[i])
    }
    return q, r
}
```
:::

余式取决于除数的顺序，如@eq:grob-first和@eq:grob-second所示。它也不能用来判定成员关系：$x - y$属于$(xy - 1, y^2 - 1)$，且它本身就是自己的余式。只有一个方向成立。若余式为$0$，则@eq:grob-division把$f$放入$(f_1, \dots, f_s)$。它甚至给出了更多信息，即乘积的界。

$f \ne 0$关于非零$g_1, \dots, g_s$的*标准表示*是指一个方程$f = h_1 g_1 + \dots + h_s g_s$，其中当$h_i \ne 0$时$\mathrm{LM}(h_i g_i) \le \mathrm{LM}(f)$成立。对于$f = 0$，我们取所有$h_i = 0$。因此余式$0$给出一个标准表示。在@eq:grob-hidden中，乘积的首项单项式是$xy^2 > x$，所以该方程不是$x - y$的标准表示。

::: check chk:grob-division
1. 在字典序下，依次用$xy - 1$和$x^2 - y$除$x^3 + 2xy + y$。
2. 在字典序下，按列表的两种顺序，用$x - y$和$x - z$除$x^2$。
3. @thm:grob-division对$s = 0$说了什么？当一个$f_i$是常数时呢？
:::
