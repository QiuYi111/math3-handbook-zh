---
title: 用连分数表示的欧几里得算法
---

对 67 和 29 使用欧几里得算法的过程如下：
$$
\begin{aligned} 67 &= 2 \cdot 29 + 9, & 29 &= 3 \cdot 9 + 2, & 9 &= 4 \cdot 2 + 1, & 2 &= 2 \cdot 1 + 0 . \end{aligned}
$$
每一步都得到 $\frac{a}{b} = q + \frac{r}{b} = q + 1 \big/ \frac{b}{r}$。所以 $\frac{67}{29} = 2 + 1 \big/ \frac{29}{9}$，然后 $\frac{29}{9} = 3 + 1 \big/ \frac{9}{2}$，然后 $\frac{9}{2} = 4 + \frac{1}{2}$。综合起来，就得到本章开头的展开式。

::: definition def:cfr-continued-fraction (连分数)
设$a_0$为一个实数，设$a_1, \dots, a_n$为实数，且满足$a_i \geq 1$。**连分数**$[a_0; a_1, \dots, a_n]$的值通过关于$n$的递推定义：
$$
[a_0] = a_0, \qquad [a_0; a_1, \dots, a_n] = a_0 + \frac{1}{[a_1; a_2, \dots, a_n]} .
$$
若所有$a_i$均为整数，则称为简单连分数。
:::

递推关系也给出$[a_0; a_1, \dots, a_n] = [a_0; \dots, a_{n-2}, a_{n-1} + 1/a_n]$，用关于$n$的归纳法。因此$67/29 = [2; 3, 4, 2]$。所有项都是整数的连分数是有理数。反过来，每个实数都有一个展开式，求法是把数拆成整数部分和其余部分，再把其余部分取倒数放回去。

::: definition def:cfr-partial-quotient (部分商)
设 $x$ 为一个实数。定义 $x_0 = x$。对于 $k \geq 0$，令 $a_k = \lfloor x_k \rfloor$，若 $x_k \neq a_k$，则令 $x_{k+1} = 1/(x_k - a_k)$。整数 $a_k$ 是 $x$ 的**部分商**，数 $x_k$ 是其完全商。若某个 $x_n$ 为整数，则过程在此终止。
:::

由于$0 < x_k - a_k < 1$，每个$x_{k+1} > 1$，所以对$k \geq 1$，$a_k \geq 1$。由定义得$x_k = a_k + 1/x_{k+1}$，所以
$$
x = [a_0; a_1, \dots, a_{k-1}, x_k]
$$
对每个使$x_k$有定义的$k$。对于有理数$x = a/b$，其中$b > 0$，这些步骤就是欧几里得算法的步骤。$a/b$的整数部分是除法$a = qb + r$的商$q$，并且$1/(a/b - q) = b/r$。

::: algorithm alg:cfr-expand (有理数的展开)
1. 给定整数 $a$ 和 $b > 0$
2. 当 $b \neq 0$ 时
3. | 设 $q = \lfloor a/b \rfloor$ 和 $r = a - qb$
4. | 输出 $q$
5. | 将$(a, b)$替换为$(b, r)$
:::

向下取整对负数很重要：$-7/3 = -3 + 2/3$，所以$-7/3 = [-3; 1, 2]$。Go 包`contfrac`按此算法实现。Go 对整数除法向零取整，所以代码会修正负的$a$除以正数时的商。

```go file=examples/T1/contfrac/contfrac.go region=expand
// Expand returns the partial quotients of a/b for b > 0, by Euclid's
// algorithm. The last partial quotient is at least 2 unless a/b is an integer.
func Expand(a, b int64) []int64 {
    var out []int64
    for b != 0 {
        q := a / b
        if a%b != 0 && a < 0 {
            q-- // Go rounds toward zero; we want the floor
        }
        out = append(out, q)
        a, b = b, a-q*b
    }
    return out
}
```

::: proposition prop:cfr-rational-finite (有限展开的恰好是有理数)
实数$x$的展开终止，当且仅当$x$是有理数。每个有理数恰好有两种有限简单连分数展开。按@def:cfr-partial-quotient的展开以$a_n \geq 2$结尾，或者$n = 0$；另一种展开是$[a_0; a_1, \dots, a_n - 1, 1]$。
:::

::: proof
如果$x = a/b$是有理数，这些步骤就是对$a$和$b$施行欧几里得算法，余数不断变小，最终为0。如果$x$是无理数，那么每个$x_k$都是无理数，因为$x_k = a_k + 1/x_{k+1}$。所以没有$x_k$是整数，展开不会终止。如果它在$x_n = a_n$处终止，且$n \geq 1$，那么$a_n = x_n > 1$，所以$a_n \geq 2$。恒等式$a_n = (a_n - 1) + 1/1$给出另一种展开。

为证明唯一性，设$x = [b_0; b_1, \dots, b_m]$，其中$b_i$是整数，对$i \geq 1$，$b_i \geq 1$，并且当$m \geq 1$时，$b_m \geq 2$。则$y = [b_1; \dots, b_m] > 1$，可由关于$m$的归纳法得到。所以$x = b_0 + 1/y$，其中$0 < 1/y < 1$，并且$b_0 = \lfloor x \rfloor = a_0$和$y = x_1$。再关于$m$归纳，得到$(b_1, \dots, b_m) = (a_1, \dots, a_n)$。以1结尾的展开，合并最后两项后，末项变为$\geq 2$，所以没有其他展开。
:::

::: check chk:cfr-finite
1. 将$43/19$和$19/43$展开为连分数。两者展开有何不同？
2. 计算$[1; 2, 3, 4]$的值。
3. 给出$5/3$的两种有限展开式。
:::
