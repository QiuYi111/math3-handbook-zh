---
title: 图内尔定理
---

秩很难计算，而且2-下降可能失败，例如$n = 17$在@sec:tdsc-selmer中的情况。1983年，图内尔找到了一个检验方法，它只统计两个含三个未知数的整数方程的解数［@tunnell1983］。

::: definition def:cnum-tunnell-counts (图内尔的计数)
对整数$m \geq 1$，令
$$ A(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 2y^2 + 8z^2 = m \} , \qquad B(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 2y^2 + 32z^2 = m \} , $$
$$ C(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 4y^2 + 8z^2 = m \} , \qquad D(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 4y^2 + 32z^2 = m \} . $$
:::

每个计数都是有限的，因为$|x|$、$|y|$和$|z|$最多为$\sqrt m$。符号起作用：一个具有$k$个非零坐标的解对应于$2^k$个三元组。

::: theorem thm:cnum-tunnell (图内尔定理（陈述）)
设$n \geq 1$为一个无平方因子整数。

1. 若$n$为奇数且同余，则$A(n) = 2B(n)$。
2. 若$n$为偶数且同余，则$C(n/2) = 2D(n/2)$。
3. 假设弱形式的贝赫和斯维讷多耶猜想对$E_n$成立：即秩等于L函数在$s = 1$处的零点阶。那么命题1和2的逆命题成立。
:::

这就是**图内尔定理**。反过来读，第1和第2部分给出一个无条件检验：若$A(n) \neq 2B(n)$对奇数$n$成立，或$C(n/2) \neq 2D(n/2)$对偶数$n$成立，则$n$不是同余数。

我们不证明它，这里给出思路［@koblitz1993，第IV章］。图内尔构造了两个权为$3/2$的模形式，它们在$n$和$n/2$处的系数相差一个因子，分别为$A(n) - 2B(n)$和$C(n/2) - 2D(n/2)$。沃尔德斯普格分数的一个定理把该系数的平方和第12章中L函数的值$L(E_n, 1)$联系起来。因此，系数为零，当且仅当$L(E_n, 1) = 0$。若$L(E_n, 1) \neq 0$，科茨和威尔斯关于复乘曲线的定理给出秩为0，所以由@thm:cnum-congruent-rank，$n$不是同余数。若$L(E_n, 1) = 0$，猜想预测秩为正。

数值来自θ函数级数。将三个级数的乘积展开，$q^m$的系数为
$$ \sum_{x \in \mathbb{Z}} q^{x^2} \sum_{y \in \mathbb{Z}} q^{2y^2} \sum_{z \in \mathbb{Z}} q^{8z^2} = \sum_{m \geq 0} A(m)\, q^m $$
是$A(m)$。取$q = e^{-\pi t}$（$t > 0$），左边为$\theta(t)\,\theta(2t)\,\theta(8t)$，这是N5的θ函数（@def:gz-theta）。每个θ因子的权为$1/2$，这就是权$3/2$的来历。

## 手工计数

当$n = 1$时，方程$x^2 + 2y^2 + 8z^2 = 1$的解只有$(\pm 1, 0, 0)$，方程$x^2 + 2y^2 + 32z^2 = 1$的解也一样。因此$A(1) = B(1) = 2$，且$A(1) \neq 2B(1)$。这又是费马定理：1 不是同余数。

对于$n = 17$，按$z$列出$x^2 + 2y^2 + 8z^2 = 17$。

- $z = 0$：$x^2 + 2y^2 = 17$需要$y = \pm 2$和$x = \pm 3$，共得到4个解。
- $z = \pm 1$: $x^2 + 2y^2 = 9$给出$(\pm 3, 0)$和$(\pm 1, \pm 2)$，所以有$2 \cdot (2 + 4) = 12$个解。

所以 $A(17) = 16$。在$B(17)$中只有 $z = 0$ 可行，因为 $32 > 17$，而且 $B(17) = 4$。由于 $16 \neq 8$，17 不是同余数。这正是@sec:tdsc-selmer所承诺的：$E_{17}$ 的秩为 0，尽管其塞尔默群有 16 个元素。@fig:cnum-ellipsoid 展示了这 16 个解。

::: figure fig:cnum-ellipsoid {fig=t4-cnum-ellipsoid width=0.8}
椭球$x^2 + 2y^2 + 8z^2 = 17$及其16个整数点，图示为其三个主椭圆上的投影。四个点$(\pm 3, \pm 2, 0)$位于椭圆$z = 0$上。四个点$(\pm 3, 0, \pm 1)$和八个点$(\pm 1, \pm 2, \pm 1)$位于它的上方和下方。
:::

当$n = 5$时，$x^2 + 2y^2 = 5$无解，而$8z^2 \leq 5$迫使$z = 0$。所以$A(5) = B(5) = 0$，等式成立，这对同余数5来说是必然的。这是一个普遍事实的例子。

::: proposition prop:cnum-tunnell-zero (类 5、6 和 7)
若$n$为奇数，且$n \equiv 5$或$7 \pmod 8$（模8），则$A(n) = B(n) = 0$。若$n \equiv 6 \pmod 8$，则$C(n/2) = D(n/2) = 0$。
:::

::: proof
设$n$为奇数。在$x^2 + 2y^2 + 8z^2 = n$或$x^2 + 2y^2 + 32z^2 = n$的解中，数$x$为奇数，所以$x^2 \equiv 1 \pmod 8$。又因$y^2 \equiv 0, 1, 4 \pmod 8$，有$2y^2 \equiv 0$或$2 \pmod 8$。于是$n \equiv 1$或$3 \pmod 8$。若$n \equiv 6 \pmod 8$，则$n/2 \equiv 3 \pmod 4$，而$x^2 + 4y^2 + 8z^2$和$x^2 + 4y^2 + 32z^2$$\equiv x^2 \equiv 0$或$1 \pmod 4$。
:::

因此，该准则对每一个无平方因子数$n \equiv 5, 6, 7 \pmod 8$都成立，因为@thm:cnum-parity的奇偶性可以预测。此检验仅在$n \equiv 1, 2, 3 \pmod 8$时具有内容。

::: example ex:cnum-ten (数 10)
取 $n = 10$，得 $n/2 = 5$。在 $x^2 + 4y^2 + 8z^2 = 5$中，项 $8z^2$迫使 $z = 0$，而 $x^2 + 4y^2 = 5$迫使 $y = \pm 1$和 $x = \pm 1$。所以 $C(5) = 4$。相同的四个三元组解 $x^2 + 4y^2 + 32z^2 = 5$，且没有其他解，因此 $D(5) = 4$。然后 $C(5) = 4 \neq 8 = 2D(5)$，而 @thm:cnum-tunnell的第二部分表明 10 不是同余的。第五章通过 2-降法得出了相同结论：$E_{10}$的 Selmer 秩为 0。此处的计数占用几行，且降维检验了 64 个候选配对。
:::

## 不超过 50 的表格

::: proposition prop:cnum-tunnell-table (小于或等于50的无平方因子数)
在这31个无平方因子的$n \leq 50$中，同余数是这19个数：
$$ 5, 6, 7, 13, 14, 15, 21, 22, 23, 29, 30, 31, 34, 37, 38, 39, 41, 46, 47 , $$
它们正是满足准则@thm:cnum-tunnell的那些。
:::

17个数$n \equiv 5, 6, 7 \pmod 8$在@prop:cnum-tunnell-zero处的计数均为0。其余14个数的计数如下：奇数$n$和$C(n/2)$为$A(n)$和$B(n)$，偶数$n$为$D(n/2)$。

| $n$ | $n \bmod 8$ | 计数 | 判据 | $n$ | $n \bmod 8$ | 计数 | 判据 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2, 2 | 不成立 | 26 | 2 | 12, 4 | 不成立 |
| 2 | 2 | 2, 2 | 不成立 | 33 | 1 | 16, 12 | 不成立 |
| 3 | 3 | 4, 4 | 不成立 | 34 | 2 | 8, 4 | 成立 |
| 10 | 2 | 4, 4 | 不成立 | 35 | 3 | 24, 8 | 不成立 |
| 11 | 3 | 12, 4 | 不成立 | 41 | 1 | 32, 16 | 成立 |
| 17 | 1 | 16, 4 | 不成立 | 42 | 2 | 8, 0 | 不成立 |
| 19 | 3 | 12, 4 | 不成立 | 43 | 3 | 12, 12 | 不成立 |

::: proof
这些计数由下面的 @alg:cnum-tunnell 算出。对准则不成立的 12 个数，@thm:cnum-tunnell 表明 $n$ 不是同余数。对准则成立的 19 个数，用 @alg:cnum-search 并取 $H = 200$，可找到满足 $y \neq 0$ 的点，但 $n = 47$ 除外。此时取 @sec:tdsc-selmer 中 $x = 16851025/261121$ 的点即可。由 @thm:cnum-triangles-points，每个点都给出一个三角形。
:::

所以这个证明没有用到猜想。它只在12个准则不成立的数中引用了@thm:cnum-tunnell，其中11个已在第5章用2-下降法解决。只有$n = 17$需要Tunnell定理。对于$n = 34$，$C(17) = 8$计数的是$(\pm 1, \pm 2, 0)$和$(\pm 3, 0, \pm 1)$，而$D(17) = 4$。一个面积为34的三角形来自$E_{34}$上的点$(-2, 48)$。@fig:cnum-tunnell显示了不超过200的两个计数。

::: pitfall pit:cnum-tunnell-holds (当准则成立时)
等式$A(n) = 2B(n)$并不能证明$n$是同余数。没有猜想时，@thm:cnum-tunnell对这样的$n$得不到任何结论。对于34、41和65，等式成立；我们知道它们是同余数，只是因为搜索找到了一个点。对于$n \equiv 1, 2, 3 \pmod 8$，根数是$+1$。所以如果Ш有限，由@thm:cnum-parity，这些类中的同余数$n$的秩为偶数，至少为2。找到一个点仍能解决这个问题，但没人能保证短时间的搜索一定能找到它。
:::

::: figure fig:cnum-tunnell {fig=t4-cnum-tunnell width=0.95}
当$n \leq 200$时Tunnell的计数。对于每个$n$，左边的条形是第一种计数，即$A(n)$或$C(n/2)$，右边的条形是第二种计数的两倍。有73个数的两个条形相等。它们是$n \equiv 5, 6, 7 \pmod 8$（此时两个条形都是0），以及九个数34、41、65、137、138、145、154、161和194（用点标出）。
:::

## 算法

::: algorithm alg:cnum-tunnell (兰兰的计数)
一个整数$m \geq 1$和方程$x^2 + \beta y^2 + \gamma z^2$的系数$\beta, \gamma \geq 1$。
1. $N \gets 0$
2. 对$z = 0, 1, \dots$，当$\gamma z^2 \leq m$时：
3. | 对$y = 0, 1, \dots$，当$\gamma z^2 + \beta y^2 \leq m$时：
4. | | $r \gets m - \gamma z^2 - \beta y^2$；若$r = x^2$且$x \geq 0$：$N \gets N + 2^k$，其中$k$是$(x, y, z)$中非零分量的个数
5. 返回 $N$
:::

这些循环大约需要$m/\sqrt{\beta\gamma}$步，所以$n < 1000$的全部四个计数只需片刻（@exr:cnum-compute）。

```go file=examples/T4/congruent/tunnell.go region=tunnell
// Reps counts the triples (x, y, z) of integers with x^2 + b y^2 + c z^2 = m,
// for b, c >= 1. It runs over z and y and tests whether the rest is a square.
func Reps(m, b, c int64) int64 {
    var count int64
    for z := int64(0); c*z*z <= m; z++ {
        for y := int64(0); c*z*z+b*y*y <= m; y++ {
            r := m - c*z*z - b*y*y
            x := isqrt(r)
            if x*x != r {
                continue
            }
            k := int64(1) // the sign choices of the nonzero coordinates
            for _, v := range []int64{x, y, z} {
                if v != 0 {
                    k *= 2
                }
            }
            count += k
        }
    }
    return count
}

// Counts returns the two counts of Tunnell's theorem for n >= 1: the
// representations of n by x^2 + 2y^2 + 8z^2 and x^2 + 2y^2 + 32z^2 when n is
// odd, and of n/2 by x^2 + 4y^2 + 8z^2 and x^2 + 4y^2 + 32z^2 when n is even.
func Counts(n int64) (first, second int64) {
    if n%2 == 1 {
        return Reps(n, 2, 8), Reps(n, 2, 32)
    }
    return Reps(n/2, 4, 8), Reps(n/2, 4, 32)
}

// Criterion reports whether the first count is twice the second. For
// squarefree n, Tunnell's theorem says that n is not congruent when it fails.
func Criterion(n int64) bool {
    first, second := Counts(n)
    return first == 2*second
}

```

::: check chk:cnum-tunnell
1. 计算$A(3)$和$B(3)$，并判断3是否为同余数。
2. 为什么$n = 13$时$A(n) = 0$，却不需要任何搜索？
3. 对于$n = 42$，求$C(21)$和$D(21)$。
:::
