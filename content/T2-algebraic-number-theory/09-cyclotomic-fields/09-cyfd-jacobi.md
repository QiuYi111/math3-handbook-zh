---
title: 雅可比和与一条三次曲线
---

费马方程$x^3 + y^3 = 1$只有两个有理点。在有限域$\mathbb{F}_p$上它大约有$p$个点，与$p$相差一个数。本节我们用单位根之和求出这个差，并再次使用环$\mathbb{Z}[\omega]$。本节中，$p$是有限域的特征素数，$\mathbb{Z}[\omega]$中的单位根阶为$3$。

## 特征与和

$\mathbb{F}_p^\times$的一个特征是从这个群到$\mathbb{C}^\times$的同态$\chi$，取值是单位根。平凡特征$\chi_0$处处取值$1$。对$\chi \neq \chi_0$，我们通过$\chi_0(0) = 1$和$\chi(0) = 0$把特征延拓到$0$。对$\chi \neq \chi_0$，有$\sum_t \chi(t) = 0$。$\chi \neq \chi_0$的高斯和为$g(\chi) = \sum_{t \in \mathbb{F}_p}\chi(t)\zeta_p^t$。在T1中，它是为勒让德符号 (T1, @def:rcp-gauss-sum) 定义的。

::: definition def:cyfd-jacobi (雅可比和)
$\mathbb{F}_p^\times$上两个特征$\chi$和$\psi$的**雅可比和**是
$$ J(\chi, \psi) = \sum_{t \in \mathbb{F}_p}\chi(t)\psi(1 - t) . $$ {#eq:cyfd-jacobi}
:::

::: lean def:cyfd-jacobi
:::

如果$\chi$和$\psi$的值是$n$次单位根，那么$J(\chi, \psi)$是$\mathbb{Z}[\zeta_n]$中的分圆整数。它的绝对值在所有情形下都已知。

::: proposition prop:cyfd-jacobi (雅可比和的值)
设$\chi$和$\psi$是$\mathbb{F}_p^\times$的非平凡特征。

（a）$J(\chi_0, \chi_0) = p$和$J(\chi_0, \chi) = J(\chi, \chi_0) = 0$。

(b) $J(\chi, \bar\chi) = -\chi(-1)$.

(c) $g(\chi)g(\bar\chi) = \chi(-1)p$和$\lvert g(\chi) \rvert = \sqrt p$。

(d) 若$\chi\psi \neq \chi_0$，则$g(\chi)g(\psi) = J(\chi, \psi)\,g(\chi\psi)$和$\lvert J(\chi, \psi) \rvert = \sqrt p$。
:::

::: lean prop:cyfd-jacobi
:::

@exr:cyfd-jacobi要求给出证明。所有部分都是交换求和次序。@fig:cyfd-jacobi展示了阶为$3$的特征的第 (d) 部分。

## 点的计数

设$p \equiv 1 \pmod 3$，并设$\chi$是一个阶为$3$的特征。满足$x^3 = a$的$x \in \mathbb{F}_p$的个数是
$$ \chi_0(a) + \chi(a) + \bar\chi(a) . $$ {#eq:cyfd-cube-count}
对$a = 0$，个数是$1$。对$a \neq 0$，它是$3$或$0$。若$a$是立方数，则三项都是$1$，且恰有三个立方根，因为$\mathbb{F}_p$含三个单位立方根。若$a$不是立方数，则$\chi(a)$是$\omega$或$\omega^2$，三者和为$1 + \omega + \omega^2 = 0$。

::: theorem thm:cyfd-cubic-count (三次曲线的点) {lean="none: the count of the points modulo p through the form of 4p as A squared plus 27 times B squared is a long computation with cubic characters that Mathlib does not have"}
设$p \equiv 1 \pmod 3$是素数。存在整数$A$和$B$，使
$$ 4p = A^2 + 27B^2 \quad \text{and} \quad A \equiv 1 \pmod 3 . $$ {#eq:cyfd-four-p}
它们唯一确定$A$和$\lvert B \rvert$。满足$x^3 + y^3 = 1$的数对$(x, y) \in \mathbb{F}_p^2$的个数是$p - 2 + A$。
:::

::: proof
*计数。* 由@eq:cyfd-cube-count，点的个数是
$$ \sum_{t \in \mathbb{F}_p}\bigl(\chi_0(t) + \chi(t) + \bar\chi(t)\bigr)\bigl(\chi_0(1 - t) + \chi(1 - t) + \bar\chi(1 - t)\bigr) . $$
这是九个雅可比和之和。由@prop:cyfd-jacobi，项$J(\chi_0, \chi_0)$为$p$，其余四个含$\chi_0$的项为$0$。有$\chi(-1) = \chi((-1)^3) = \chi(-1)^3 = 1$，所以$J(\chi, \bar\chi)$和$J(\bar\chi, \chi)$为$-1$。剩下两项$J = J(\chi, \chi)$和$J(\bar\chi, \bar\chi) = \bar J$。因此点的个数为$p - 2 + J + \bar J$。令$A = J + \bar J$。

*同余式。* 由@prop:cyfd-jacobi，有$g(\chi)^2 = J\,g(\bar\chi)$和$g(\chi)g(\bar\chi) = p$。所以$g(\chi)^3 = pJ$。在所有代数整数构成的环中模$3$，三次幂映射是加性的，所以
$$ g(\chi)^3 \equiv \sum_{t \neq 0}\chi(t)^3\zeta_p^{3t} = \sum_{t \neq 0}\zeta_p^{3t} = -1 \pmod 3 . $$
由$p \equiv 1 \pmod 3$得$J \equiv -1 \pmod 3$。所以$\frac{J+1}{3}$是$\mathbb{Q}(\omega)$中的代数整数，且在$\mathbb{Z}[\omega]$中。写成$J = a + b\omega$，其中$a$和$b$是整数。则$a \equiv -1$且$b \equiv 0 \pmod 3$。所以$A = J + \bar J = 2a - b \equiv 1 \pmod 3$。令$b = 3B$。由$\lvert J \rvert^2 = p$得
$$ 4p = 4(a^2 - ab + b^2) = (2a - b)^2 + 3b^2 = A^2 + 27B^2 . $$

*唯一性。* 设$4p = A^2 + 27B^2$。则$A$和$B$奇偶性相同。所以
$$ \pi = \frac{A + 3B\sqrt{-3}}{2} = \frac{A + 3B}{2} + 3B\omega $$
它属于$\mathbb{Z}[\omega]$，且$\operatorname{N}(\pi) = p$。模$3$时，它同余于一个整数，这个整数不是$0$，因为$3 \nmid p$。所以$\pi \equiv \pm1 \pmod 3$。设$\pi'$以同样方式来自第二个解$A', B'$。这两个数都生成$p$上的一个素理想，而这样的素理想只有两个，即$(\pi)$和$(\bar\pi)$。我们可以改变$B'$的符号，故设$(\pi') = (\pi)$。则$\pi' = u\pi$乘以单位$u$，且$u \equiv \pm1 \pmod 3$。由@lem:cyfd-unit-three得$u = \pm1$，所以$A' = \pm A$且$B' = \pm B$。若$A \equiv A' \equiv 1 \pmod 3$，则$A' = A$。
:::

::: figure fig:cyfd-jacobi {fig=t2-cyfd-jacobi width=0.95}
特征阶为$3$时，$p = 7$、$13$和$19$在环$\mathbb{Z}[\omega]$中的雅可比和$J(\chi, \chi)$。它位于半径为$\sqrt p$的圆上。数$A$是它实部的两倍。
:::

::: example ex:cyfd-counts (五个计数)
| $p$ | $7$ | $13$ | $19$ | $31$ | $37$ |
|---|---|---|---|---|---|
| $A$ | $1$ | $-5$ | $7$ | $4$ | $-11$ |
| $\lvert B \rvert$ | $1$ | $1$ | $1$ | $2$ | $1$ |
| 点 | $6$ | $6$ | $24$ | $33$ | $24$ |

对$p = 7$，立方数是$0, 1, 6$。其中两个之和为$1$的情形只有$0 + 1$和$1 + 0$，每种情形给出$3$个点。对$p = 13$，点的个数仍是$6$，远小于$13$。我们数的是仿射点，即数对$(x, y)$。 projective curve$x^3 + y^3 = z^3$在$z = 0$时有三个额外的点，所以共有$p + 1 + A$个点。
:::

由$4p = A^2 + 27B^2$得$\lvert A \rvert < 2\sqrt p$，所以点的个数与$p - 2$之差小于$2\sqrt p$（@fig:cyfd-counts）。若$p \equiv 2 \pmod 3$，则每个元素恰有一个立方根，点的个数恰为$p$。若$p = 3$，方程为$x + y = 1$，共有$3$个点。

::: figure fig:cyfd-counts {fig=t2-cyfd-counts width=0.95}
对小于$200$的素数$p \equiv 1 \pmod 3$，$x^3 + y^3 = 1$的点数减去$p - 2$的值。这个值是$A$。各曲线是$\pm2\sqrt p$。
:::

::: algorithm alg:cyfd-jacobi (雅可比和与点数) {lean="none: the output of the algorithm rests on the count of points through a Jacobi sum, which Mathlib does not have"}
输入：素数$p \equiv 1 \pmod 3$。输出：满足$J(\chi, \chi) = a + b\omega$的整数$a, b$，其中特征在最小原根$h$处取$\chi(h) = \omega$。由此得到点的个数、$A$和$B$。

```go file=examples/T2/cyclotomic/cyclotomic.go region=jacobi
// Jacobi returns a and b with J(chi, chi) = a + b*omega for a cubic character
// chi of F_p. The prime p must be 1 modulo 3.
func Jacobi(p int64) (a, b int64) {
    g := PrimitiveRoot(p)
    ind := make([]int64, p) // chi(x) = omega^ind[x]
    for k, x := int64(0), int64(1); k < p-1; k++ {
        ind[x] = k % 3
        x = x * g % p
    }
    var n [3]int64 // n[i] counts the t with chi(t)chi(1-t) = omega^i
    for t := int64(2); t < p; t++ {
        n[(ind[t]+ind[p+1-t])%3]++
    }
    return n[0] - n[2], n[1] - n[2] // omega^2 = -1 - omega
}

// CubicCount returns the number of points of x^3 + y^3 = 1 over F_p, and the
// integers A and B with 4p = A^2 + 27B^2 and A = 1 modulo 3.
func CubicCount(p int64) (points, A, B int64) {
    a, b := Jacobi(p)
    A, B = 2*a-b, b/3
    return p - 2 + A, A, B
}
```
:::

直接数所有数对需要$p^2$步，而这个程序约需$p$步。

## 什么时候 2 是立方数？

这个计数具有对称性，它回答了第四章中的一个问题（@sec:ramk-shapes）。

::: corollary cor:cyfd-two-cube ($2$的立方特征) {lean="none: the proof uses the count of points through a Jacobi sum, which Mathlib does not have"}
设$p \equiv 1 \pmod 3$。则$2$模$p$是立方数，当且仅当存在整数$c$和$d$使$p = c^2 + 27d^2$。
:::

::: proof
映射$(x, y) \mapsto (y, x)$把点映为点。所以点的个数与不动点的个数同奇偶，不动点是满足$2x^3 = 1$的$x$。若$2$是立方数，这个数为$3$；若不是，则为$0$。所以$2$是立方数，当且仅当$p - 2 + A$是奇数，即$A$是偶数。此时$B$也是偶数，且$p = (A/2)^2 + 27(B/2)^2$。反过来，设$p = c^2 + 27d^2$。则$4p = (2c)^2 + 27(2d)^2$，由唯一性可知$A = \pm2c$是偶数。
:::

这样的素数最初是$31 = 2^2 + 27$、$43 = 4^2 + 27$、$109 = 1 + 27 \cdot 4$和$127 = 10^2 + 27$。例如$4^3 = 64 \equiv 2 \pmod{31}$。

## 雅可比和的素理想

数$J = J(\chi, \chi)$的范数为$p$，所以$(J)$是$p$上两个素理想之一。是哪一个？由特征决定。对于$p$上的素理想$\mathfrak{p}$，剩余域$\mathbb{Z}[\omega]/\mathfrak{p}$为$\mathbb{F}_p$，且在其中有$1, \omega, \omega^2$互不相同。对$a \not\equiv 0$，幂$a^{(p-1)/3}$是$1$在$\mathbb{F}_p$中的一个立方根。因此恰好有一个特征满足
$$ \chi(a) \equiv a^{(p-1)/3} \pmod{\mathfrak{p}} \quad \text{for all } a \in \mathbb{F}_p . $$ {#eq:cyfd-cubic-symbol}

::: proposition prop:cyfd-jacobi-prime (指数为 3 的因子) {lean="none: the factorization of the Jacobi sum in the Eisenstein integers needs the factorization of p there together with a cubic character, a long argument that Mathlib does not have"}
对特征@eq:cyfd-cubic-symbol，有$(J(\chi, \chi)) = \mathfrak{p}$。
:::

::: proof
设$m = \frac{p-1}{3}$。则$J(\chi, \chi) \equiv \sum_{t \in \mathbb{F}_p}t^m(1 - t)^m \pmod{\mathfrak{p}}$。这是某$2m < p - 1$次多项式取值之和。对$0 \leq j < p - 1$，$\mathbb{F}_p$上的和$\sum_t t^j$为$0$。对$j = 0$，它是$p$；对$j > 0$，若把$t$换成$ht$（$h$为本原根），则它乘以$h^j \neq 1$。所以$J(\chi, \chi) \in \mathfrak{p}$。理想$(J(\chi, \chi))$的范数为$p$，故它是$\mathfrak{p}$。
:::

所以雅可比和是$\mathfrak{p}$的一个生成元，可由一个公式得到。对更大的$n$，设$\chi$和$\psi$是阶整除$n$的特征，且$\chi$、$\psi$和$\chi\psi$都非平凡。则$\mathbb{Z}[\zeta_n]$中的理想$(J(\chi, \psi))$是$\mathfrak{p}$的共轭的乘积，一般多于一个。我们不加证明地陈述。它是理想类之间的关系，下一节再进一步说明。

::: check chk:cyfd-jacobi
1. 直接从定义计算$J(\chi, \chi)$，其中$p = 7$，且特征满足$\chi(3) = \omega$。
2. 求$p = 61$时的$A$和$\lvert B \rvert$，以及点的个数。
3. $x^3 + y^3 = 1$在$\mathbb{F}_{11}$上有多少个点？
:::
