---
title: 一些三次及更高次的方程
---

方程$y^2 = x^3 + k$问的是：什么时候一个平方数和一个立方数相差$k$。对每个$k \neq 0$，它的整数解只有有限多个，这是莫德尔定理，超出本书范围。我们手算两个情形。

## 方程$y^2 = x^3 - 2$：

费马声称$25 + 2 = 27$是平方数加2等于立方数的唯一情形。欧拉在1770年的《代数》中给出了论证[@euler1770]。他把$y^2 + 2 = (y + \sqrt{-2})(y - \sqrt{-2})$因式分解，并按唯一分解来处理这些因子。唯一分解确实成立，但这需要证明。

环$\mathbb{Z}[\sqrt{-2}]$由数$\alpha = a + b\sqrt{-2}$组成，其中$a$和$b$是整数，范数为$N(\alpha) = a^2 + 2b^2$。范数是乘性的，单位是$\pm 1$，即范数为1的元素。和$\mathbb{Z}[i]$一样，这里也有带余除法。把$\alpha / \beta = s + t\sqrt{-2}$写成有理数$s, t$的形式，再四舍五入到最近的整数$m, n$。取$\kappa = m + n\sqrt{-2}$，余数$\rho = \alpha - \kappa\beta$满足
$$
N(\rho) \leq \left( \tfrac14 + 2 \cdot \tfrac14 \right) N(\beta) = \tfrac34 N(\beta) .
$$
所以@sec:sqs-gaussian的论证可以逐字搬用：欧几里得算法、贝祖恒等式、欧几里得引理，以及相差单位的素因子唯一分解（@exr:dio-sqrt-minus-two）。

::: proposition prop:dio-mordell-minus-two (费马、欧拉)
方程$y^2 = x^3 - 2$只有整数解$(3, 5)$和$(3, -5)$。
:::

::: proof
如果$y$是偶数，则$x$是偶数，于是$y^2 + 2 \equiv 2 \pmod 4$，而$x^3 \equiv 0 \pmod 8$。所以$y$和$x$是奇数。在$\mathbb{Z}[\sqrt{-2}]$中，
$$
(y + \sqrt{-2})(y - \sqrt{-2}) = x^3 .
$$
两个因子的公因数$\delta$整除它们的差$2\sqrt{-2} = -(\sqrt{-2})^3$。$\sqrt{-2}$的范数为2，所以它是素元。若$\delta$不是单位，则$\sqrt{-2}$整除$y + \sqrt{-2}$，于是2整除$N(y + \sqrt{-2}) = y^2 + 2$，而它是奇数。所以这两个因子互素。它们的乘积是立方，由唯一分解，每个因子都是单位乘一个立方。单位$\pm 1$本身也是立方，所以
$$
y + \sqrt{-2} = (a + b\sqrt{-2})^3 = (a^3 - 6ab^2) + (3a^2 b - 2b^3)\sqrt{-2} .
$$
比较$\sqrt{-2}$的系数，得$b(3a^2 - 2b^2) = 1$。所以$b = \pm 1$且$3a^2 - 2 = \pm 1$，从而$b = 1$且$a = \pm 1$。于是$y = a^3 - 6a = \mp 5$，$x = 3$。
:::

@fig:dio-mordell展示了这条曲线。在$x = 2^{1/3}$与$x = 4$之间，它靠近许多格点，但仅经过两个格点。

::: figure fig:dio-mordell {fig=t1-dio-mordell width=0.45}
曲线$y^2 = x^3 - 2$及其附近的格点。其中只有$(3, 5)$和$(3, -5)$在曲线上。
:::

## 方程$y^2 = x^3 + 7$：

有些情形只需用一个同余式和一个二次剩余。勒贝格于1850年用高斯整数证明了$x^m = y^2 + 1$没有满足$y \neq 0$的解[@lebesgue1850]。下一个证明以类似方式使用$y^2 + 1$。

::: proposition prop:dio-lebesgue
方程 $y^2 = x^3 + 7$在整数范围内无解。
:::

::: proof
如果$x$是偶数，则$y^2 \equiv 7 \pmod 8$，这不可能。所以$x$是奇数。两边同时加1：
$$
y^2 + 1 = x^3 + 8 = (x + 2)(x^2 - 2x + 4) .
$$
第二个因子是$(x - 1)^2 + 3$。由于$x$是奇数，$(x - 1)^2 \equiv 0 \pmod 4$，所以这个因子为正，且$\equiv 3 \pmod 4$。一个$3 \pmod 4$的正整数必有素因子$q \equiv 3 \pmod 4$，因为模4余$1 \pmod 4$的素数之积也模4余$1 \pmod 4$。于是$q$整除$y^2 + 1$，所以$-1$是$q$下的平方剩余。这与@thm:qres-supplements矛盾。
:::

## 寻找点

计算机搜索能找出$y^2 = x^3 + k$的小解，但不能证明再没有别的解。一种低成本的筛选可以加快搜索：$x^3 + k$只有在模一些小模数时都是平方，才可能是平方。

::: algorithm alg:dio-search ($y^2 = x^3 + k$的整数点)
1. 给定$k$和一个界$B$
2. 对于$x = -B, \dots, B$
3. | 设 $n = x^3 + k$；若 $n < 0$，则转至下一个 $x$
4. | 若$n$不是模64、63、65或11的平方数，则转至下一个$x$
5. | 若$n = y^2$与$y = \lfloor \sqrt n \rfloor$，则输出$(x, \pm y)$
:::

一个随机整数通过这四项检验的概率约为$1/120$，所以很少需要计算平方根。Go 函数`Search`实现了这个算法，它的测试证实$y^2 = x^3 - 2$在$|x| \leq 10^4$范围内只有$(3, \pm 5)$：

```go file=examples/T1/dio/dio.go region=search
// Search returns the integer points (x, y) of y^2 = x^3 + k with
// |x| <= bound, ordered by x and then by y. A value n = x^3 + k is
// tested for being a square only if it is a square modulo 64, 63, 65
// and 11; most values fail one of these tests and cost no square root.
func Search(k, bound int64) []Point {
    var out []Point
    for x := -bound; x <= bound; x++ {
        n := x*x*x + k
        if n < 0 {
            continue
        }
        ok := true
        for _, m := range filterMods {
            if !squareMod[m][n%m] {
                ok = false
                break
            }
        }
        if !ok {
            continue
        }
        if y := isqrt(n); y*y == n {
            if y > 0 {
                out = append(out, Point{x, -y})
            }
            out = append(out, Point{x, y})
        }
    }
    return out
}
```

搜索会带来惊喜。对$k = 17$，满足$y > 0$的解有八个，最大的是$5234^3 + 17 = 378661^2$。

## 卡塔兰猜想

8 和 9 是连续的，且都是幂。1844 年，卡塔兰提出，这种情况在别处不会发生 [@catalan1844]。换句话说，$x^p - y^q = 1$在整数$x, y, p, q \geq 2$中的唯一解是$3^2 - 2^3 = 1$。勒贝格定理对应于情况$q = 2$。普雷达·米哈伊莱斯库于 2002 年利用环论域的算术证明了这一猜想，并于 2004 年发表 [@mihailescu2004]。

::: check chk:dio-cubic
1. 计算$(1 + \sqrt{-2})^3$，并读出$y^2 = x^3 - 2$的一个解。
2. 用模 4 计算，证明当$x$为偶数时$y^2 = x^3 + 7$无解。
3. 为何正整数$\equiv 3 \pmod 4$有素因子$\equiv 3 \pmod 4$？
:::
