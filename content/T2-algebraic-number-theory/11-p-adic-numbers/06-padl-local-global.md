---
title: 局部与全局
---

## 处处有解的圆锥曲线

若 $\mathbb{Q}$ 上的一个方程在 $\mathbb{Q}$ 中有解，那么它在 $\mathbb{R}$ 中以及每个 $\mathbb{Q}_p$ 中都有解，因为这些域都包含 $\mathbb{Q}$。我们把完备化中的解称为*局部*解，把 $\mathbb{Q}$ 中的解称为*全局*解。局部问题更容易，因为符号和同余就能决定它。对圆锥曲线来说，局部答案合起来就给出全局答案。

::: theorem thm:padl-ternary (圆锥曲线) {lean="none: the proof uses the theorem of Legendre on ternary quadratic equations, which Mathlib does not have"}
设$a$、$b$、$c$为非零有理数。方程
$$ ax^2 + by^2 + cz^2 = 0 $$ {#eq:padl-conic}
当且仅当它在$\mathbb{R}$中以及在每个$\mathbb{Q}_p$（$p$为素数）中都有这样的解时，它在$\mathbb{Q}$中才有解，且$x, y, z$不全为零。
:::

::: proof
其中一个方向已在上文所示。现在假设在$\mathbb{R}$及每一个$\mathbb{Q}_p$中都存在非零解。

*约化。* 以下步骤既不改变局部问题，也不改变全局问题。

- 将方程乘以一个公分母。所以$a, b, c$为整数。
- 如果$d^2$整除$a$，则将$a$替换为$a/d^2$，并将$x$替换为$dx$。对$b$和$c$也做同样的操作。因此$a, b, c$是无平方因子的。
- 如果素数$p$整除$a$、$b$和$c$，则将方程除以$p$。
- 如果$p$整除$a$和$b$，但不能整除$c$，则将$z$替换为$pz$，并除以$p$。新的系数是$a/p$、$b/p$和$pc$。它们是无平方因子的，且$\lvert abc \rvert$缩小了$p$倍。对其他数对也成立。

经过有限步之后，$a$、$b$、$c$都是无平方因子且两两互质的整数。

*勒让德条件。* 解在$\mathbb{R}$中表明，$a$、$b$、$c$并非全同号。设$p$为整除$a$的素数，设$(x, y, z)$为$\mathbb{Q}_p$中的非零解。我们将它乘以$p$的某次幂，使得$\max(\lvert x \rvert_p, \lvert y \rvert_p, \lvert z \rvert_p) = 1$成立。则$by^2 + cz^2 \equiv 0 \pmod p$成立，且$p$不能整除$bc$。

假设$p$整除$z$。那么它也整除$y$，所以$p^2$整除$ax^2 = -by^2 - cz^2$。由于$a$无平方因子，$p$整除$x$，且最大值不为$1$。所以$z$是单位，且$-bc \equiv (by/z)^2 \pmod p$。因此$-bc$对$\lvert a \rvert$的每个素因子来说都是模平方数。由于$a$无平方因子，中国剩余定理表明$-bc$是模$\lvert a \rvert$的平方数。同样地，$-ca$是模$\lvert b \rvert$的平方数，$-ab$是模$\lvert c \rvert$的平方数。由@thm:qfld-legendre可知，在整数中存在非零解。
:::

证明使用了$\mathbb{R}$和$\mathbb{Q}_p$中关于素数$p$的解，这些素数整除约化乘积$abc$。对于$p = 2$，条件为空，因为每个整数对$2$都是平方剩余。因此，检验只需考虑$\mathbb{R}$以及整除$abc$的奇素数。

::: algorithm alg:padl-legendre (圆锥曲线上没有点的位) {lean="none: the specification of the algorithm is the local criterion for conics, whose proof uses the theorem of Legendre that Mathlib does not have"}
输入：非零整数$a$、$b$、$c$，无平方因子且两两互质。输出：使得@eq:padl-conic在$\mathbb{Q}_p$中只有零解的奇素数$p$；如果$\mathbb{R}$中也是如此，则再输出$0$。当且仅当此列表为空时，方程有非零有理解。

```go file=examples/T2/padic/padic.go region=legendre
// Fails returns the places of Q where a x^2 + b y^2 + c z^2 = 0 has only the
// zero solution. The place 0 is the real field, and the place 2 is left out.
// The coefficients are nonzero, squarefree and pairwise coprime.
func Fails(a, b, c int64) []int64 {
    var bad []int64
    if (a > 0) == (b > 0) && (b > 0) == (c > 0) {
        bad = append(bad, 0)
    }
    for _, t := range [][2]int64{{a, -b * c}, {b, -c * a}, {c, -a * b}} {
        for _, p := range oddPrimes(t[0]) {
            if !isSquare(t[1], p) {
                bad = append(bad, p)
            }
        }
    }
    return bad
}
```
:::

列表是正确的。对整除$a$的$p$，证明表明该条件是必要的。如果$-bc$是模$p$的平方数，则$x = 0$和$y^2/z^2 = -c/b$由@prop:padl-squares给出一个解。对不整除$abc$的奇素数$p$，总有解。确实，$ax^2$和$-c - by^2$在模$p$下各取$(p + 1)/2$个值，因此它们有共同值。这给出了模$p$的一个解，其中$z = 1$，且$x$或$y$是单位，再由@thm:padl-hensel将它提升。

例如 $3x^2 + 5y^2 - 7z^2 = 0$ 的列表是 $3, 7$。模 $3$ 时需要 $5 \cdot 7 = 35 \equiv 2$ 是平方数，模 $5$ 时需要 $21 \equiv 1$ 是平方数，模 $7$ 时需要 $-15 \equiv 6$ 是平方数。只有第二个条件成立。方程 $5x^2 + 7y^2 - 3z^2 = 0$ 的列表为空，解为 $(1, 1, 2)$。程序通过搜索所有系数满足 $\lvert a \rvert, \lvert b \rvert, \lvert c \rvert \leq 20$ 来验证 @thm:padl-ternary。

## 一般原则

所有地方的解应构成一个全局解的想法，称为「局部-整体原理」，也称「哈塞原理」。对于二次型，无论变量个数多少，该原理都成立。

::: theorem thm:padl-hasse-minkowski (哈塞与闵可夫斯基的陈述) {lean="none: the theorem of Hasse and Minkowski needs the theory of quadratic forms over the p-adic numbers, which Mathlib does not have"}
设$Q(x_1, \dots, x_n) = \sum_{i, j} a_{ij}x_ix_j$，其中$a_{ij} = a_{ji} \in \mathbb{Q}$。方程$Q(x_1, \dots, x_n) = 0$在$\mathbb{Q}^n$中有非零解，当且仅当它在$\mathbb{R}^n$中有非零解，并且对每个素数$p$，它在$\mathbb{Q}_p^n$中也有非零解。
:::

这就是**哈塞-闵可夫斯基定理**。在$\mathbb{Q}$上，每个二次型在适当的坐标下都是$\sum a_iX_i^2$。所以只要没有$a_i$为$0$，@thm:padl-ternary就是情形$n = 3$。如果某个$a_i$为$0$，则各处都有解。当$n = 2$时，定理说的是：有理数如果每个位处都是平方数，那么它就是平方数；这由$\lvert x \rvert_p = p^{-v_p(x)}$和符号可得。当$n \geq 4$时，证明见[@serre1973]，其中使用了狄利克雷关于等差数列中素数的定理。

对其他方程，该原理可能失效。先看一个变量的情形。

::: example ex:padl-three-quadratics (每个位处都有根，但在$\mathbb{Q}$中没有根)
设 $f(x) = (x^2 - 13)(x^2 - 17)(x^2 - 221)$，其中 $221 = 13 \cdot 17$。它在 $\mathbb{R}$中有根。设 $p$为除 $2, 13, 17$外的素数。两个不是模 $p$平方的数的乘积是模 $p$的平方，因此 $13, 17, 221$中有一个是模 $p$的平方。由 @prop:padl-squares知，它在 $\mathbb{Q}_p$中是平方。对于 $p = 2$，有 $17 \equiv 1 \pmod 8$；对于 $p = 13$，有 $17 \equiv 2^2$，对于 $p = 17$，有 $13 \equiv 8^2$。所以 $f(x)$在每一个地方都有根。它在 $\mathbb{Q}$中没有根，因为 $13$、$17$和 $221$都不是平方。
:::

这个多项式是可约的。塞尔默曾给出一个曲线的例子。方程$3x^3 + 4y^3 + 5z^3 = 0$在$\mathbb{R}$中和每个$\mathbb{Q}_p$中都有非零解，但在$\mathbb{Q}$中没有@selmer1951。这里不证明。

::: check chk:padl-local-global
1. 将$6x^2 + 10y^2 - 15z^2 = 0$化简为系数互素且无平方因子的形式。
2. 在哪些位处，$x^2 + y^2 = 3z^2$只有零解？
:::
