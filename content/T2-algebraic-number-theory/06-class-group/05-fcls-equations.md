---
title: 再谈方程
---

第3章以方程$y^2 + 5 = x^3$和$y^2 + 26 = x^3$（@sec:idfn-equations）收尾。类数决定了方程的解在理想中如何体现。现在我们知道许多域的类数，可以一次处理一整个族。本节中，我们按许多书中的写法，把方程写成
$$ x^2 + d = y^3 , $$
如同大多数书籍一样。因此，此处变量$y$被立方，而在第三章中则是$x$。

## 定理

::: theorem thm:fcls-cubes (方程$x^2 + d = y^3$) {lean="none: the equation x squared plus d equals y cubed needs the factorization of ideals in an imaginary quadratic field whose class number is prime to 3 and a case analysis, which Mathlib does not have"}
设$d > 1$无平方因子，且$d \not\equiv 3 \pmod 4$，令$3 \nmid h_K$对$K = \mathbb{Q}(\sqrt{-d})$成立。则方程$x^2 + d = y^3$有整数解，当且仅当$d = 3a^2 + 1$或$d = 3a^2 - 1$，其中$a$为正整数。此时恰有两个解：
$$ x = \pm a(a^2 - 3d), \qquad y = a^2 + d . $$ {#eq:fcls-cubes-solution}
:::

::: proof
由于 $-d \equiv 2$ 或 $3 \pmod 4$，我们有 $\mathcal{O}_K = \mathbb{Z}[\sqrt{-d}]$（@ex:nfld-quadratic）。设 $x^2 + d = y^3$，并令 $\delta = x + \sqrt{-d}$ 和 $\delta' = x - \sqrt{-d}$。因此 $\delta\delta' = y^3$。

*数$y$是奇数。* 若$y$是偶数，则$x^2 \equiv -d \equiv 2$或$3 \pmod 4$，而这两个数都不是模$4$的平方。

*理想$(\delta)$与$(\delta')$互素。* 设素数$p$之上的素理想$\mathfrak{p}$同时整除两者。则$\mathfrak{p}$含$y^3$和$\delta - \delta' = 2\sqrt{-d}$，所以$p$整除$y$和$\operatorname{N}(2\sqrt{-d}) = 4d$。因为$y$是奇数，$p$是奇数且整除$d$。于是$p$整除$x^2 = y^3 - d$，故$p^2$整除$x^2$和$y^3$，于是$p^2 \mid d$。但$d$无平方因子。

一个立方根。互素的理想 $(\delta)$ 和 $(\delta')$ 的乘积是 $(y)^3$。因此，对理想 $\mathfrak{a}$（@prop:idfn-product-power）有 $(\delta) = \mathfrak{a}^3$。理想 $\mathfrak{a}^3$ 是主理想的，且 $3$ 与 $h_K$ 互素。所以 $\mathfrak{a}$ 是主理想（@lem:idfn-power-principal）。这是唯一一处证明使用类数的地方。令 $\mathfrak{a} = (\gamma)$。则 $\delta$ 是单位乘以 $\gamma^3$。由于 $d > 1$，单位 $u + v\sqrt{-d}$ 属于 $\mathbb{Z}[\sqrt{-d}]$ 有 $u^2 + dv^2 = 1$，所以 $v = 0$。单位是 $1$ 和 $-1$，两者都是立方。因此我们可以选择 $\gamma = a + b\sqrt{-d}$，使得 $\delta = \gamma^3$。

*两个系数。* 我们展开：
$$ x + \sqrt{-d} = (a + b\sqrt{-d})^3 = a(a^2 - 3b^2d) + b(3a^2 - b^2d)\sqrt{-d} . $$
所以$b(3a^2 - b^2d) = 1$，且$b = \pm1$。当$b = 1$时，得到$d = 3a^2 - 1$；当$b = -1$时，得到$d = 3a^2 + 1$。在两种情况下都有$x = a(a^2 - 3d)$和$y = \operatorname{N}(\gamma) = a^2 + d$。如果$a = 0$，则$d = 1$或$d = -1$，这被排除了。

反过来，设$d = 3a^2 \mp 1$，其中$a > 0$，并设$b = \pm 1$取相应的符号。则$(a + b\sqrt{-d})^3 = x + \sqrt{-d}$，其中$x = a(a^2 - 3d)$，而取范数得$x^2 + d = (a^2 + d)^3$。

*解的个数。* 数$d$不能同时取这两种形式，因为一种形式是$1$，另一种是$2$模$3$。在每种形式中，$d$决定$a^2$。所以唯一的选择是$a$和$-a$，它们给出$x$的两种符号。数$x$不是$0$，因为$a^2 = 3d$与$d > a^2$矛盾。
:::

所以类数取代了唯一分解。证明并不需要$h_K = 1$。它只需要没有类的阶为$3$，而由柯西定理（@thm:act-cauchy），这等价于$3 \nmid h_K$。

::: example ex:fcls-cubes (四个方程)
1. 对于$d = 5$，我们有$h_K = 2$。数$5$不具有$3a^2 \pm 1$的形式，所以$x^2 + 5 = y^3$无解。这是第三章的第一个方程。
2. 对于$d = 13$，我们有$h_K = 2$和$13 = 3 \cdot 2^2 + 1$。所以$a = 2$、$y = 4 + 13 = 17$和$x = \pm2(4 - 39) = \mp70$。唯一的解是$(\pm70, 17)$，并且$4900 + 13 = 4913 = 17^3$。
3. 对于$d = 14$我们有$h_K = 4$（@ex:fcls-minus-14）。无解。
4. 对于$d = 74$，我们有$h_K = 10$和$74 = 3 \cdot 5^2 - 1$。所以$a = 5$、$y = 99$和$x = \pm5(25 - 222) = \mp985$。唯一的解是$(\pm985, 99)$。
:::

@fig:fcls-cubes展示了$d = 13$和$d = 74$的曲线。每条曲线都有无穷多个实数点，而该定理指出，其中仅有两个点的坐标是整数。

::: figure fig:fcls-cubes {fig=t2-fcls-cubes width=0.95}
曲线$x^2 + 13 = y^3$和$x^2 + 74 = y^3$，其中横轴为$y$轴，并标出其整数点。由@thm:fcls-cubes可知，图中以外没有整数点。
:::

## 这个程序

::: algorithm alg:fcls-cubes ($x^2 + d = y^3$的整数解) {lean="none: the algorithm rests on the theorem for x squared plus d equals y cubed, whose proof needs a factorization of ideals that Mathlib does not have"}
输入：一个无平方因子整数$d > 1$。输出：方程@eq:fcls-cubes-solution满足$x \geq 0$的解，以及@thm:fcls-cubes是否说明没有其他解。

```go file=examples/T2/classgroup/classgroup.go region=cubes
// Cubes returns the solutions x >= 0, y of x^2 + d = y^3 that come from
// d = 3a^2 + 1 or d = 3a^2 - 1, for squarefree d > 1: y = a^2 + d and
// x = |a(a^2 - 3d)|. It reports whether the list is complete by thm:fcls-cubes,
// that is, whether d is not 3 modulo 4 and 3 does not divide the class number
// of Q(sqrt -d).
func Cubes(d int64) (sol [][2]int64, complete bool) {
    for a := int64(1); 3*a*a-1 <= d; a++ {
        if d == 3*a*a+1 || d == 3*a*a-1 {
            x := a * (a*a - 3*d)
            sol = append(sol, [2]int64{max(x, -x), a*a + d})
        }
    }
    return sol, d%4 != 3 && len(Classes(-d))%3 != 0
}
```
:::

有$79$个无平方因子数$d$满足$1 < d \leq 200$和$d \not\equiv 3 \pmod 4$。其中$63$个满足$3 \nmid h_K$，因此该定理给出了方程的解。在这些数中，只有$d = 2, 13, 74, 146, 193$有解：

| $d$ | $h_K$ | $a$ | $x$ | $y$ |
| --- | --- | --- | --- | --- |
| $2$ | $1$ | $1$ | $\pm5$ | $3$ |
| $13$ | $2$ | $2$ | $\pm70$ | $17$ |
| $74$ | $10$ | $5$ | $\pm985$ | $99$ |
| $146$ | $16$ | $7$ | $\pm2723$ | $195$ |
| $193$ | $4$ | $8$ | $\pm4120$ | $257$ |

第一行是费马和欧拉定理，T1 用带余除法证明了它（@prop:dio-mordell-minus-two）。

## 被排除的情况

两个假设都不能去掉，正如$d = 26$和$d = 11$所表明的。在满足$16$的$79$个数中，前几个是$d = 26$、$29$和$38$，它们的类数能被$3$整除。此时理想$\mathfrak{a}$不一定是主理想。对于$d = 26$还有额外的解，而@exr:fcls-fails-26找出了出错的步骤。

对于$d \equiv 3 \pmod 4$，环$\mathcal{O}_K$比$\mathbb{Z}[\sqrt{-d}]$大，$\gamma$的坐标可以是半整数。设$d \equiv 3 \pmod 8$和$d > 3$。则模$8$的同余式表明$y$是奇数，单位仍为$1$和$-1$，只有最后一步发生变化。

::: example ex:fcls-eleven (方程 $x^2 + 11 = y^3$)
这里 $h_K = 1$。如果 $y$是偶数，则 $x^2 \equiv -11 \equiv 5 \pmod 8$，这不可能。所以 $y$是奇数，理想 $(\delta)$和 $(\delta')$如前互素，且 $\delta = \gamma^3$与 $\gamma = \frac12(u + v\sqrt{-11})$，其中 $u$和 $v$要么都是偶数，要么都是奇数。$\sqrt{-11}$的系数给出
$$ v(3u^2 - 11v^2) = 8 . $$
所以$v$整除$8$。当$v = 1, 4, 8, -2, -4, -8$时，得到$3u^2 = 19, 178, 705, 40, 174, 703$，这些数中没有一个是三倍平方数。当$v = -1$时，得到$3u^2 = 3$，所以$u = \pm1$、$y = \operatorname{N}(\gamma) = 3$和$x = \pm4$。当$v = 2$时，得到$3u^2 = 48$，所以$u = \pm4$、$y = 15$和$x = \pm58$。因此整数解是$(\pm4, 3)$和$(\pm58, 15)$。第二组解由$11 = 3 \cdot 2^2 - 1$经@eq:fcls-cubes-solution得到，第一组解来自半整数。
:::

若$d \equiv 7 \pmod 8$，则$y$可以是偶数，$(\delta)$和$(\delta')$不必互素。对于$d = 7$，有解$(\pm1, 2)$和$(\pm181, 32)$。这种情况需要一个立方与一个在$2$上的理想之积，我们略去不表。

::: check chk:fcls-equations
1. 哪些$d \leq 30$满足@thm:fcls-cubes的所有假设且有解？@sec:fcls-opening的表格给出了类数。
2. 证明中哪里用到了$d$是无平方因子数？
3. 对于$d = 1$，求解$x^2 + 1 = y^3$的所有整数解。证明中的哪些步骤发生了变化？
:::
