---
title: 分圆多项式
---

$\zeta_n$的最小多项式必须以$\zeta_n$为根，且它的每个根都是$\zeta_n$的共轭。一个自然的猜测是$x - \zeta$在 primitive $n$ 次单位根$\zeta$上的乘积。本节构造这个乘积，并证明它的系数为整数。

## 定义与乘积公式

::: definition def:cycl-cyclotomic-polynomial (分圆多项式)
设 $n \geq 1$。第 $n$ 个**分圆多项式**是
$$ \Phi_n(x) = \prod_{\substack{1 \leq a \leq n \\ \gcd(a, n) = 1}} (x - \zeta_n^a) , $$
$x - \zeta$在$\mathbb{C}$中 primitive $n$ 次单位根$\zeta$上的乘积。
:::

::: lean def:cycl-cyclotomic-polynomial
:::

所以$\Phi_n$是首一的，次数为$\varphi(n)$。对于素数 $p$，除 1 外的每个$p$次单位根都是 primitive 的，所以
$$ \Phi_p(x) = \frac{x^p - 1}{x - 1} = x^{p-1} + x^{p-2} + \dots + x + 1 . $$
这是A4的多项式（@prop:irrt-cyclotomic-prime）。另外还有$\Phi_1 = x - 1$、$\Phi_2 = x + 1$和$\Phi_4 = (x - i)(x + i) = x^2 + 1$。

::: proposition prop:cycl-product (乘积公式)
对于每一个 $n \geq 1$，
$$ x^n - 1 = \prod_{d \mid n} \Phi_d(x) . $$
:::

::: proof
在$\mathbb{C}$中，$x^n - 1$是$x - a$在$n$个单位根$a$上的乘积。每个根$a$的阶为$d$，且与$d \mid n$互素，因此$a$是一个原始$d$次单位根。反之，每个阶为$d$且与$d \mid n$互素的原始单位根都是一个$n$次单位根。按$a$的阶对因子$x - a$分组，得到$\Phi_d$的乘积。
:::

::: lean prop:cycl-product
:::

比较次数得到$\sum_{d \mid n} \varphi(d) = n$，即为@prop:cos-phi-sum再次出现。对于$n = 12$，公式表示为
$$ x^{12} - 1 = \Phi_1\Phi_2\Phi_3\Phi_4\Phi_6\Phi_{12} = (x - 1)(x + 1)(x^2 + x + 1)(x^2 + 1)(x^2 - x + 1)(x^4 - x^2 + 1) . $$
@fig:cycl-divisors将这些因式放到 12 的约数上。对于$d \mid 12$，多项式$x^d - 1$是$d$及其下方因式的乘积。

::: figure fig:cycl-divisors {fig=a5-cycl-divisors width=0.9}
12 的约数，按整除关系排序，每个约数$d$处标有$\Phi_d$。$d$及其下方因式相乘得$x^d - 1$。例如$x^6 - 1 = \Phi_1\Phi_2\Phi_3\Phi_6$，即 6 下方的阴影部分。
:::

## 整数系数

$\Phi_n$的定义用到复数，但例子中的系数是整数。乘积公式说明了原因。

::: theorem thm:cycl-integer-coeffs (分圆多项式的系数是整数)
对每个$n \geq 1$，$\Phi_n$是 $\mathbb{Z}[x]$ 中的首一多项式。
:::

::: proof
对$n$用强归纳法。当$n = 1$时，$\Phi_1 = x - 1$。设$n > 1$，并假设对每个$d < n$都有$\Phi_d \in \mathbb{Z}[x]$。由@prop:cycl-product，$x^n - 1 = \Phi_n g$，其中
$$ g = \prod_{d \mid n, \ d < n} \Phi_d . $$
由归纳假设，$g$是首一的，系数为整数。除以首一多项式时系数不需要做除法。所以存在$q, r \in \mathbb{Z}[x]$，使$x^n - 1 = qg + r$且$\deg r < \deg g$。在$\mathbb{C}[x]$中商和余式唯一，且$x^n - 1 = \Phi_n g + 0$。因此$\Phi_n = q$，它属于$\mathbb{Z}[x]$。
:::

::: lean thm:cycl-integer-coeffs
:::

证明是一个算法。从$x^n - 1$开始，对$n$的每一个真因数$d$，从小到大依次除以$\Phi_d$。每次除法都是精确的，并且结果仍留在$\mathbb{Z}[x]$中。

::: algorithm alg:cycl-phi (用除法求分圆多项式)
1. $f \gets x^n - 1$
2. 对每个整除$n$且满足$d < n$的因数$d$：
3. | 用此算法计算 $\Phi_d$，并将 $f$ 替换为商 $f/\Phi_d$
4. 返回 $f$，即 $\Phi_n$
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=phi
var memo = map[int]zpoly.Poly{}

// Phi returns the cyclotomic polynomial Phi_n over Z. Since x^n - 1 is the
// product of Phi_d over the divisors d of n, Phi_n is x^n - 1 divided by
// Phi_d for each proper divisor d. Each Phi_d is monic, so each division
// is exact over Z and leaves integer coefficients.
func Phi(n int) zpoly.Poly {
    if f, ok := memo[n]; ok {
        return f
    }
    f := zpoly.Monomial(1, n).Sub(zpoly.New(1)) // x^n - 1
    for d := 1; d < n; d++ {
        if n%d == 0 {
            q, r, err := zpoly.DivModMonic(f, Phi(d))
            if err != nil || !r.IsZero() {
                panic("cyclotomic: inexact division")
            }
            f = q
        }
    }
    memo[n] = f
    return f
}
```

该函数把每个$\Phi_d$存在表中，使$\Phi_d$只计算一次。系数来自 A4 包中`zpoly`的大整数。测试`TestTable`检查下面的表，`TestProduct`检验次数$\varphi(n)$以及$n \leq 60$的乘积公式。

| $n$ | $\Phi_n(x)$ | $n$ | $\Phi_n(x)$ |
| --- | --- | --- | --- |
| 1 | $x - 1$ | 7 | $x^6 + x^5 + x^4 + x^3 + x^2 + x + 1$ |
| 2 | $x + 1$ | 8 | $x^4 + 1$ |
| 3 | $x^2 + x + 1$ | 9 | $x^6 + x^3 + 1$ |
| 4 | $x^2 + 1$ | 10 | $x^4 - x^3 + x^2 - x + 1$ |
| 5 | $x^4 + x^3 + x^2 + x + 1$ | 11 | $x^{10} + x^9 + \dots + x + 1$ |
| 6 | $x^2 - x + 1$ | 12 | $x^4 - x^2 + 1$ |

表中有两个普遍成立的规律。对于素数幂，$\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$成立，如$\Phi_8 = \Phi_2(x^4)$和$\Phi_9 = \Phi_3(x^3)$。对于奇数$m > 1$，$\Phi_{2m}(x) = \Phi_m(-x)$成立，如$\Phi_6$和$\Phi_{10}$。两者都可由比较根得到，如练习@exr:cycl-small-phi所问。

每个满足$n \geq 2$的$\Phi_n$都是回文多项式：系数正读反读相同。将$x = 0$代入乘积公式：当$\Phi_1(0) = -1$时$-1 = \prod_{d \mid n} \Phi_d(0)$。对$n$归纳得：当$n \geq 2$时$\Phi_n(0) = 1$。反转多项式$x^{\varphi(n)}\Phi_n(1/x)$的首项系数为 1，其根是 primitive 根的倒数。这些仍是 primitive 根，所以反转多项式就是$\Phi_n$。

## 较大的系数

表中每个系数都是$0$、$1$或$-1$。这个规律持续很久（@fig:cycl-phi-table），然后被打破。

::: figure fig:cycl-phi-table {fig=a5-cycl-phi-table width=0.95}
$n \leq 30$ 的$\Phi_n$系数，每行对应一个$n$，从最左边的常数项开始。深色格为$1$，浅色格为$-1$，空格为 0。下面给出$\Phi_{105}$ 的首批系数，其中$x^7$ 处的$-2$已标出。
:::

::: proposition prop:cycl-phi105 (绝对值为2的系数) {lean="none: the statement is a computation of the coefficients of a polynomial of degree 48, which is left to a later pass"}
$\Phi_{105}$在$x^7$和$x^{41}$处的系数都是$-2$。
:::

::: proof
设$N$为$x^m - 1$关于$m = 105, 3, 5, 7$的乘积，$D$为$m = 1, 15, 21, 35$的乘积。由@prop:cycl-product知，每个$x^m - 1$都是$\Phi_d$与$d \mid m$的乘积。105的任一真因数$d$，在分子中整除的项数与在分母中整除的项数相同。例如$d = 3$能整除上面的105和3，也能整除下面的15和21。因此$\Phi_{105} = N/D$。

现在模$x^8$计算。此时，当$m \geq 8$时$x^m - 1 \equiv -1$。符号相互抵消，于是
$$ \Phi_{105} \equiv \frac{(1 - x^3)(1 - x^5)(1 - x^7)}{1 - x} \equiv (1 - x^3 - x^5 - x^7)(1 + x + \dots + x^7) \pmod{x^8} . $$
右边的$x^7$的系数是$1 - 1 - 1 - 1 = -2$。由于$\Phi_{105}$是次数为$\varphi(105) = 48$的回文多项式，$x^{48 - 7} = x^{41}$的系数也是$-2$。
:::

同样的计算给出$\Phi_{105} = 1 + x + x^2 - x^5 - x^6 - 2x^7 - \dots$。数$105 = 3 \cdot 5 \cdot 7$是具有三个不同奇质因数的最小$n$。测试`TestPhi105`检验：每个满足$n < 105$的$\Phi_n$，其系数都属于$\{-1, 0, 1\}$；且$\Phi_{105}$只在$x^7$和$x^{41}$处系数为$-2$。

::: check chk:cycl-polynomials
1. 用乘积公式由$x^{15} - 1$计算$\Phi_{15}$。
2. 当$n = 2, 3, 4, 6$时，$\Phi_n(1)$是多少？
3. 为何@thm:cycl-integer-coeffs的证明需要除式$g$为首一多项式？
:::
