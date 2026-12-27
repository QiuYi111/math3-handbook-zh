---
title: 幂级数是全纯的
---

设函数$f$定义在开集$U \subseteq \mathbb{C}$上。当复数$h \ne 0$趋于$0$时，若差商$(f(z + h) - f(z))/h$有极限，则称该函数在$z \in U$处复可导（@def:hol-complex-differentiable）。若函数在$U$的每一点都复可导，则称它在$U$上是全纯函数（@def:hol-holomorphic）。本节证明：幂级数的和在其收敛圆盘内是全纯的。其导数等于逐项求导后所得级数的和，与 N1（@thm:power-series-differentiable）中实幂级数的情形相同。

## 求导后的级数

级数$\sum_{n \ge 1} n a_n (z - c)^{n-1}$是级数@eq:cps-power-series的导出级数。它的收敛半径等于原级数的收敛半径。

::: lemma lem:cps-derived-radius (导出级数具有相同的半径)
级数$\sum a_n (z - c)^n$、$\sum_{n \ge 1} n a_n (z - c)^{n-1}$和$\sum_{n \ge 2} n(n - 1) a_n (z - c)^{n-2}$具有相同的收敛半径。
:::

::: proof
将级数乘以$z - c$不改变其收敛的点集$z \ne c$，所以求导后的级数具有$\sum n a_n (z - c)^n$的半径。由于$n^{1/n} = e^{(\ln n)/n} \to 1$，得
$$ \limsup_{n \to \infty} |n a_n|^{1/n} = \limsup_{n \to \infty} n^{1/n} |a_n|^{1/n} = \limsup_{n \to \infty} |a_n|^{1/n} , $$
而@thm:cps-cauchy-hadamard给出相同的半径。二阶求导级数是一阶求导级数的求导级数。
:::

::: lean lem:cps-derived-radius
:::

## 逐项求导

N1 中对实级数的证明使用了中值定理，但复函数没有带等式的相应中值定理。我们改用二项式公式。

::: theorem thm:cps-holomorphic (幂级数是全纯的)
设$f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n$的收敛半径为$R > 0$。则$f$在圆盘$D(c, R)$上是全纯的，且
$$ f'(z) = \sum_{n=1}^{\infty} n a_n (z - c)^{n-1} \qquad \text{for } |z - c| < R . $$ {#eq:cps-derived}
:::

::: proof
取$c = 0$，并令$g(z)$为求导后级数的和。由@lem:cps-derived-radius知，它在$D(0, R)$上收敛。固定$z$，满足$|z| < R$；取$r$，满足$|z| < r < R$；再令$0 < |h| \le r - |z|$。由二项式公式，
$$ (z + h)^n - z^n - n z^{n-1} h = \sum_{k=2}^{n} \binom{n}{k} z^{n-k} h^k . $$
对$k \ge 2$，有$\binom{n}{k} = \frac{n(n-1)}{k(k-1)} \binom{n-2}{k-2} \le \frac{n(n-1)}{2} \binom{n-2}{k-2}$。因此右边的模至多为
$$ \frac{n(n-1)}{2} |h|^2 \sum_{j=0}^{n-2} \binom{n-2}{j} |z|^{n-2-j} |h|^{j} = \frac{n(n-1)}{2} |h|^2 \big( |z| + |h| \big)^{n-2} \le \frac{n(n-1)}{2} |h|^2 r^{n-2} . $$
乘以$a_n$，再对$n$求和，然后除以$h$：
$$ \left| \frac{f(z + h) - f(z)}{h} - g(z) \right| \le \frac{|h|}{2} \sum_{n=2}^{\infty} n(n - 1) |a_n| r^{n-2} . $$
右边的和是有限的，因为二阶求导级数在$r < R$处绝对收敛（@lem:cps-derived-radius）。所以当$h \to 0$时，左边趋于$0$，从而$f'(z) = g(z)$。
:::

::: lean thm:cps-holomorphic
:::

导出级数仍然是一个半径为$R$的幂级数。因此，我们可以反复应用该定理。

::: corollary cor:cps-smooth (所有导数)
设幂级数的和$f$的收敛半径为$R > 0$。则它在$D(c, R)$上具有各阶复导数，并且
$$ f^{(k)}(z) = \sum_{n=k}^{\infty} n(n - 1) \cdots (n - k + 1) \, a_n (z - c)^{n-k} . $$
:::

::: lean cor:cps-smooth
:::

这些系数是这些导数在中心点处的值除以阶乘，因此该级数决定了它的系数。

::: proposition prop:cps-coefficients (系数)
设$f(z) = \sum a_n (z - c)^n$的收敛半径为$R > 0$。

1. 对每一个$n$，$a_n = f^{(n)}(c)/n!$。
2. 设$g(z) = \sum b_n (z - c)^n$的半径为正数。假定$f(z_k) = g(z_k)$对点列$z_k \ne c$成立，且满足$z_k \to c$。则$a_n = b_n$对所有$n$成立。
:::

::: proof
在@cor:cps-smooth中取$z = c$。所有满足$n > k$的项都消失，满足$n = k$的项为$k! \, a_k$。这就证明了第 1 部分。

对第二部分，设$d_n = a_n - b_n$，并假设某个$d_n$不等于$0$。设$m$是最小的这样的$n$。在$c$附近，
$$ f(z) - g(z) = (z - c)^m \, q(z) , \qquad q(z) = \sum_{n=m}^{\infty} d_n (z - c)^{n-m} . $$
幂级数$q$有正的收敛半径，所以在$c$处连续，且$q(c) = d_m \ne 0$。于是当$z$接近$c$时，有$q(z) \ne 0$。对接近$c$的$z \ne c$，得到$f(z) \ne g(z)$，这与$k$充分大时的$f(z_k) = g(z_k)$矛盾。
:::

::: lean prop:cps-coefficients
:::

第 2 部分比 N1（@cor:ps-uniqueness）中的唯一性定理更强。第 4 章将其推广到区域上，称为恒等定理。

::: pitfall pit:cps-real-series
收敛半径为$R$的实幂级数，是具有相同系数的复幂级数在实轴上的限制；后者在圆盘$D(c, R)$上收敛。因此，实级数的和可以延拓为圆盘上的全纯函数。仅在实轴上光滑，不足以保证这样的延拓。实函数$e^{-1/x^2}$在$0$处取值为$0$，它光滑，但在$0$处没有与之相等的幂级数。其延拓$e^{-1/z^2}$在$0$附近无界，因为在$z = it$处它等于$e^{1/t^2}$。
:::

::: check chk:cps-holomorphic
1. 通过求几何级数的导数，求$\sum_{n \ge 1} n z^{n-1}$在$|z| < 1$上的和。
2. 设 $f(z) = \sum_{n \ge 0} z^{2n}/(2n)!$。将 $f''(z)$以级数形式计算，并与 $f$比较。
3. 不求级数的和，证明$f(z) = \sum_{n \ge 0} z^n/2^n$满足$f^{(5)}(0) = 120/32$。
:::
