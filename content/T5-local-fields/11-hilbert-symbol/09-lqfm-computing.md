---
title: 计算
---

公式与分类是简短的程序。第一个程序找出符号。

::: algorithm alg:lqfm-hilbert (希尔伯特符号)
输入：非零整数$a$和$b$，以及$\mathbb{Q}$的一个位$v$。输出：$(a, b)_v$。

1. 如果$v = \infty$，当$a < 0$且$b < 0$时返回$-1$，否则返回$1$。
2. 设$v = p$。尽可能多次地除以$p$，并写成$a = p^\alpha u$和$b = p^\beta w$。
3. 如果$p = 2$，求$u$和$w$模$8$，并返回@eq:lqfm-two的符号。
4. 如果$p$是奇数，从$s = (-1)^{\alpha\beta(p - 1)/2}$开始。如果$\beta$是奇数，将$s$乘以$\left(\frac up\right)$。如果$\alpha$是奇数，将$s$乘以$\left(\frac wp\right)$。返回$s$。
:::

符号$\left(\frac up\right)$是$u^{(p - 1)/2}$模$p$的类，重复平方大约需要$\log_2 p$步。对分数我们用$\left( \frac mn, b \right) = (mn, b)$。数$a$和$b$不必分解。但要找出$\mathbb{Q}$上一个方程的所有坏位，我们需要整除系数的素数。

```go file=examples/T5/hilbert/hilbert.go region=symbol
// Symbol returns the Hilbert symbol (a, b) at the place p.
func Symbol(a, b, p int64) int {
    if p == Inf {
        if a < 0 && b < 0 {
            return -1
        }
        return 1
    }
    v, u := split(a, p)
    w, t := split(b, p)
    if p == 2 {
        e := func(u int64) int { return int(u&3) / 2 }       // 0 for 1, 5 and 1 for 3, 7
        o := func(u int64) int { return (int(u&7) + 1) / 4 } // even for 1, 7 and odd for 3, 5
        return sign(e(u)*e(t) + v*o(t) + w*o(u))
    }
    s := sign(v * w * int((p-1)/2))
    if w%2 == 1 {
        s *= legendre(u, p)
    }
    if v%2 == 1 {
        s *= legendre(t, p)
    }
    return s
}
```

第二个程序判断一个形式是否有零点。它只需要秩、$d$和$\varepsilon$。

::: algorithm alg:lqfm-isotropic (这个形式有没有零点？)
输入：非零整数$a_1, \dots, a_n$和一个素数$p$。输出：如果$Q = \langle a_1, \dots, a_n \rangle$在$\mathbb{Q}_p$上有非平凡零点，则为“是”，否则为“否”。

1. 若$n = 1$，返回否。若$n \geq 5$，返回是。
2. 从$d = 1$和$\varepsilon = 1$开始。对$i = 1, \dots, n$，用$\varepsilon \cdot (d, a_i)_p$替换$\varepsilon$，然后用$d\,a_i$的类替换$d$。
3. 如果$n = 2$，恰好当$d = -1$等于$\mathbb{Q}_p^\times/\mathbb{Q}_p^{\times 2}$中的指定值时返回“是”。
4. 如果$n = 3$，恰好当$\varepsilon = (-1, -d)_p$时返回“是”。
5. 若$n = 4$，则对$d \neq 1$或$\varepsilon = (-1, -1)_p$返回“是”。
:::

第二步是正确的，因为$\prod_{i < j}(a_i, a_j)$是符号$(a_1 \cdots a_{j - 1}, a_j)$的乘积。除第一个符号$(1, a_1) = 1$外，需要$n - 1$个符号，而不是$\frac{n(n - 1)}2$个。在程序`Class`中，返回的是平方类中一个小数，所以两个类相等当且仅当这些数相等。

```go file=examples/T5/hilbert/hilbert.go region=isotropic
// Invariants returns the class of the discriminant and the Hasse invariant.
func Invariants(a []int64, p int64) (d int64, eps int) {
    d, eps = 1, 1
    for _, c := range a {
        eps *= Symbol(d, c, p)
        d = Class(d*Class(c, p), p)
    }
    return d, eps
}

// Isotropic says if the form has a zero over Q_p, for a prime p.
func Isotropic(a []int64, p int64) bool {
    d, eps := Invariants(a, p)
    switch len(a) {
    case 0, 1:
        return false
    case 2:
        return d == Class(-1, p)
    case 3:
        return eps == Symbol(-1, -d, p)
    case 4:
        return d != 1 || eps == Symbol(-1, -1, p)
    }
    return true
}
```

相同的两个数决定两个形式是否等价，依据@thm:lqfm-classification。

## 求一个零点

$\mathbb{Q}_p$中的零点有无限多位数字，所以我们只问前几位。一个同余式的解何时足够好？

::: proposition prop:lqfm-lifting (从同余式到零点) {lean="none: the proof needs Hensel's lemma in several unknowns, which Mathlib does not have"}
设$a_1, \dots, a_n \in \mathbb{Z}_p$的赋值为$0$或$1$，设$Q = \langle a_1, \dots, a_n \rangle$，且当$p$为奇数时令$m = 3$，当$p = 2$时令$m = 5$。设$x \in \mathbb{Z}_p^n$满足$Q(x) \equiv 0 \pmod{p^m}$，且设$x_j$是一个单位。则存在$\xi \in \mathbb{Z}_p$，满足$\xi \equiv x_j \pmod{p^{m - 2}}$，使得把$x_j$换成$\xi$时$Q$成为$0$。

所以$Q$在$\mathbb{Q}_p$上是各向同性的，当且仅当同余式$Q(x) \equiv 0 \pmod{p^m}$有一个坐标为单位元的解。
:::

::: proof
设$f(t) = a_jt^2 + \sum_{i \neq j}a_ix_i^2$。则$f'(x_j) = 2a_jx_j$有赋值$s$，对奇数$p$有$s \leq 1$，对$p = 2$有$s \leq 2$。两种情况下都有$2s < m$，所以$\lvert f(x_j) \rvert < \lvert f'(x_j) \rvert^2$。由@prop:lhen-newton存在根$\xi$，满足$v_p(\xi - x_j) = v_p(f(x_j)) - s \geq m - 2$。

如果$Q$在$\mathbb{Q}_p^n$中有非平凡零点，我们把它乘以$p$的某个幂，使所有坐标都在$\mathbb{Z}_p$中且其中一个坐标是单位。这就是该同余式的一个解。
:::

每种形式都可化为这种形状：从各项中提取$p$的平方。该命题给出了一个无需符号的零点检验方法。据此，我们对秩不超过$4$的所有形式，在$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$上测试了程序。对于$p = 2$，搜索很短，因为模$32$的平方只可能是$0, 1, 4, 9, 16, 17, 25$中的数。对于奇素数$p$，我们在@cor:lqfm-two-parts的两个单位形式中模$p$搜索。再求出所需精度的平方根，任务即完成。

::: example ex:lqfm-find-zero (一个零除以$\mathbb{Q}_2$)
设$Q = x^2 + 3y^2 + 5z^2$定义在$\mathbb{Q}_2$上。判别式为$15$，其类为$7 = -1$。哈塞不变量为$\varepsilon = (1, 3)(1, 5)(3, 5) = 1$。存在零点的条件是$\varepsilon = (-1, -d) = (-1, 1) = 1$，因此有零点。

我们尝试小数值。取$y = 1$和$z = 2$时，需要$x^2 = -3 - 20 = -23$。由于$-23 \equiv 1 \pmod 8$，它是平方数，所以$(\sqrt{-23}, 1, 2)$是零点。我们用牛顿法求根。初始值为$x_0 = 3$，此时$x_0^2 + 23 = 32$。迭代公式为$x_{i + 1} = x_i - \frac{x_i^2 + 23}{2x_i}$：

| 步骤 | $i = 0$ | $i = 1$ | $i = 2$ | $i = 3$ |
| --- | --- | --- | --- | --- |
| $v_2(x_i^2 + 23)$的值 | $5$ | $8$ | $14$ | $26$ |
| 正确模数 | $2^4$ | $2^7$ | $2^{13}$ | $2^{25}$ |

例如 $x_1 = 3 - \frac{32}6 = -\frac73 \equiv 83 \pmod{2^7}$，和 $83^2 + 23 = 6912 = 2^8 \cdot 27$。模 $2^{13}$，根是 $5075$。
:::

函数`Root`在`examples/T5/hilbert`中按给定精度求平方根。对于奇素数$p$，它使用牛顿法；对于$p = 2$，它逐位求各位数字。函数`Zero`组合各部分，返回模$p^n$的零点。对于$\langle 1, 1, 1, 1, 1 \rangle$，在$\mathbb{Q}_2$上只需一次平方根运算，如@ex:lqfm-sums-of-squares所示。

::: pitfall pit:lqfm-rational-zero ($\mathbb{Q}_p$中的零点不是有理零点)
$x^2 + 3y^2 + 5z^2$的零点$(\sqrt{-23}, 1, 2)$有整数近似值：$5075^2 + 3 + 20$能被$2^{14}$整除。但该形式没有有理零点，因为它在$\mathbb{R}^3$的每个非零向量上都为正。有限位数无法证明有理零点存在。
:::

::: check chk:lqfm-computing
1. 在$p = 3$、$p = 5$和$p = 7$处，求$(2 \cdot 3^4 \cdot 7, 3^2 \cdot 5)$需要多少个勒让德符号@alg:lqfm-hilbert？求这三个值。
2. 求$x^2 + y^2 + 3z^2$在$\mathbb{Q}_7$上的零点，精度为$7^2$。
3. 用形式$\langle 2, 6 \rangle$说明：将$m = 5$换成$m = 3$后，@prop:lqfm-lifting对$p = 2$不成立。
:::
