---
title: 计算洛朗级数
---

积分@eq:laur-coefficients很少是求洛朗级数的最佳方法。由@prop:laur-uniqueness，任何在环域上收敛到$f$的级数都是该函数的洛朗级数。因此，我们可以从几何级数、指数级数以及已知级数的乘积和商来构造它。

## 一个函数在三个环域上

::: example ex:laur-three-annuli (一个函数的三个级数表示)
部分分式得到 $f(z) = \frac{1}{z(z - 1)} = \frac{1}{z - 1} - \frac{1}{z}$。该函数在 $\mathbb{C} \setminus \{0, 1\}$上是全纯的。

1. 在$0 < |z| < 1$上$\frac{1}{z - 1} = -\sum_{n \ge 0} z^n$，所以
$$ f(z) = -\frac{1}{z} - 1 - z - z^2 - \cdots . $$
2. 在$|z| > 1$上$\frac{1}{z - 1} = \frac{1}{z} \cdot \frac{1}{1 - 1/z} = \sum_{n \ge 1} z^{-n}$。项$z^{-1}$相互抵消，且
$$ f(z) = \frac{1}{z^2} + \frac{1}{z^3} + \frac{1}{z^4} + \cdots . $$
3. 在$0 < |z - 1| < 1$上令$u = z - 1$。于是$\frac{1}{z} = \frac{1}{1 + u} = \sum_{n \ge 0} (-1)^n u^n$，且
$$ f(z) = \frac{1}{z - 1} - 1 + (z - 1) - (z - 1)^2 + \cdots . $$
:::

这三个级数是$f$在@fig:laur-opening的三个环域上的洛朗级数。第一个只有一个负幂，第二个只有负幂，第三个又只有一个负幂。负幂反映了内圆内各点的情况：第一种情形是点$0$，第二种情形是$0$和$1$两点，第三种情形是点$1$。

## 指数的级数

::: example ex:laur-exp-inverse (函数 $e^{1/z}$)
将$w = 1/z$代入指数级数。对所有$z \ne 0$，
$$ e^{1/z} = \sum_{n = 0}^{\infty} \frac{1}{n! \, z^n} = 1 + \frac{1}{z} + \frac{1}{2 z^2} + \frac{1}{6 z^3} + \cdots . $$
这是$A(0; 0, \infty)$上的洛朗级数。它有无穷多个负次幂。@sec:laur-essential展示了由于$e^{1/z}$在$0$附近的行为有多么奇特。
:::

::: example ex:laur-product (级数的乘积)
在$0 < |z| < \infty$上，将$e^z$的级数除以$z^3$得到
$$ \frac{e^z}{z^3} = \frac{1}{z^3} + \frac{1}{z^2} + \frac{1}{2z} + \frac16 + \frac{z}{24} + \cdots . $$
系数$c_{-1} = 1/2$也是$\frac{1}{2\pi i} \oint_{C(0, 1)} e^z z^{-3} \, dz$，由@eq:laur-coefficients取$n = -1$得到。因此，该级数无需参数化就能计算出这个积分。第6章在此基础上给出一种方法。
:::

## 伯努利数

函数$g(z) = (e^z - 1)/z$是级数$\sum_{n \ge 0} z^n/(n + 1)!$（当$z \ne 0$时）的和。我们给它取值$g(0) = 1$，即级数在$0$处的值，因此$g$是整函数。它的零点是$e^z - 1$的零点中除$0$以外的那些，也就是满足$k \ne 0$的点$2\pi i k$（@thm:cps-exp-periodic）。因此$1/g(z) = z/(e^z - 1)$在圆盘$D(0, 2\pi)$上全纯，@thm:cif-analytic给出它在该圆盘上的泰勒级数。其系数就是伯努利数$B_n$：
$$ \frac{z}{e^z - 1} = \sum_{n = 0}^{\infty} \frac{B_n}{n!} \, z^n \quad (|z| < 2\pi) . $$ {#eq:laur-bernoulli}

::: proposition prop:laur-bernoulli (伯努利数)
1. 级数@eq:laur-bernoulli的收敛半径为$2\pi$。
2. $B_0 = 1$，以及对每个$n \ge 1$的$\sum_{k = 0}^{n} \binom{n + 1}{k} B_k = 0$。
3. $B_1 = -\frac12$，以及对每个奇数$n \ge 3$的$B_n = 0$。
4. 对于$0 < |z| < \pi$，结合$\cot z = \cos z / \sin z$，
$$ \cot z = \sum_{k = 0}^{\infty} \frac{(-4)^k B_{2k}}{(2k)!} \, z^{2k - 1} = \frac{1}{z} - \frac{z}{3} - \frac{z^3}{45} - \cdots . $$ {#eq:laur-cot}
:::

::: proof
1. 半径至少为$2\pi$。若更大，则在$2\pi i$处函数和会连续，因而在其附近有界。但$|z/(e^z - 1)| \to \infty$当$z \to 2\pi i$。

2. 将@eq:laur-bernoulli乘以$g(z)$。两个级数的乘积按N1（@thm:cauchy-product）的柯西乘积计算，等于$1$。取$z^n$的系数（当$n \ge 1$时）可得
$$ \sum_{k = 0}^{n} \frac{B_k}{k!} \cdot \frac{1}{(n + 1 - k)!} = 0 . $$
乘以 $(n + 1)!$。常数项得到 $B_0 = 1$。

3. 第二部分结合$n = 1$得到$B_0 + 2B_1 = 0$，因此$B_1 = -\frac12$。然后
$$ \frac{z}{e^z - 1} + \frac{z}{2} = \frac{z}{2} \cdot \frac{e^z + 1}{e^z - 1} . $$
将$z$换为$-z$，并把分数的分子和分母同乘以$-e^z$。右边不变，因此它是偶函数。它的级数中没有奇次幂；除$n = 1$处外，其系数与@eq:laur-bernoulli的系数相同。所以当$n \ge 3$为奇数时，$B_n = 0$。

4. 将$z = 2iw$代入第3部分的偶函数。由于$e^{2iw} + 1 = 2 e^{iw} \cos w$和$e^{2iw} - 1 = 2i e^{iw} \sin w$（@eq:cps-sin-cos-exp），它变成$iw \cos w / (i \sin w) = w \cot w$。它的级数是$\sum_k B_{2k} (2iw)^{2k}/(2k)!$，当$|2iw| < 2\pi$时成立，即$|w| < \pi$。再除以$w$。
:::

::: lean prop:laur-bernoulli
:::

第2部分可逐个算出这些数。取$n = 2$得$1 - \frac32 + 3B_2 = 0$，所以$B_2 = \frac16$。取$n = 4$得$B_4 = -\frac{1}{30}$，接着得$B_6 = \frac{1}{42}$。由此得到$\cot z$在去心圆盘$0 < |z| < \pi$上的洛朗级数@eq:laur-cot。在数论中，同样的这些数给出和式$1^m + 2^m + \dots + N^m$，第12章则用它们求出和式$\sum 1/n^{2k}$。

## 从圆上的值求系数

积分@eq:laur-coefficients也可以计算。令$\zeta = a + \rho e^{it}$，于是
$$ c_n = \frac{1}{2\pi \rho^n} \int_0^{2\pi} f(a + \rho e^{it}) \, e^{-int} \, dt . $$
这是第4章的泰勒系数公式，现在对所有$n \in \mathbb{Z}$都成立。用$N$个点和$\omega = e^{2\pi i/N}$的梯形法则把它换成一个有限和。

::: algorithm alg:laur-coefficients (从圆上的值求洛朗系数)
输入：在$A(a; r, R)$上全纯的函数$f$；满足$r < \rho < R$的半径$\rho$；取节点数$N$和界$m$，且满足$2m < N$。

1. 对于$k = 0, \dots, N - 1$，计算$v_k = f(a + \rho \omega^k)$。
2. 对于$n = -m, \dots, m$，计算$\tilde c_n = \frac{1}{N \rho^n} \sum_k v_k \omega^{-kn}$。
3. 返回 $\tilde c_{-m}, \dots, \tilde c_m$。
:::

下面的 Go 函数完成第1步和第2步。它先计算$\omega$的幂，且事先把指数$-jk$对$N$取模。

```go file=examples/N5/laurent/laurent.go region=coefficients
vals := make([]complex128, n)
for k := 0; k < n; k++ {
    vals[k] = f(a + cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(n)))
}
c := make([]complex128, 2*m+1)
for j := -m; j <= m; j++ {
    var s complex128
    for k := 0; k < n; k++ {
        e := ((-j*k)%n + n) % n // the exponent -jk reduced modulo N
        s += vals[k] * cmplx.Rect(1, 2*math.Pi*float64(e)/float64(n))
    }
    c[j+m] = s / complex(float64(n)*math.Pow(rho, float64(j)), 0)
}
```

误差的形式与第4章相同（@prop:cif-trapezoid-error）。把洛朗级数代入求和式。当$j$被$N$整除时，幂$\omega^{kj}$之和为$N$；否则为$0$。所以
$$ \tilde c_n = \sum_{l \in \mathbb{Z}} c_{n + lN} \, \rho^{lN} = c_n + c_{n + N} \rho^N + c_{n - N} \rho^{-N} + \cdots . $$ {#eq:laur-aliasing}
在环域中选取$\rho_1 < \rho < \rho_2$。由@eq:laur-estimate可知，$|c_{n + lN} \rho^{lN}| \le M(\rho_2) \rho_2^{-n} (\rho/\rho_2)^{lN}$对$l \ge 1$成立，对$l \le -1$有类似的上界，其中因子为$\rho_1/\rho$。因此误差按$N$的幂呈几何级数衰减。按半径的比值衡量，最佳圆位于环域的中部附近。

::: example ex:laur-coefficients-numeric (算法的测试)
对于$f(z) = 1/(z(z - 1))$，程序取$N = 64$，在圆$|z| = 0.5$上得到系数$\tilde c_{-1} = \tilde c_0 = \tilde c_1 = -1$和$\tilde c_{-2} = 0$，误差小于$10^{-15}$。在圆$|z| = 2$上得到$\tilde c_{-2} = \tilde c_{-3} = 1$和$\tilde c_{-1} = \tilde c_0 = 0$。在$|z - 1| = 0.5$上得到$\tilde c_{-1} = 1$、$\tilde c_0 = -1$和$\tilde c_1 = 1$。这些正是@ex:laur-three-annuli的系数。@eq:laur-aliasing的混叠误差约为$2^{-64}$，所以舍入误差更大。
:::

::: check chk:laur-examples
1. 求$1/(z(z - 1))$在$|z - 1| > 1$上的洛朗级数。
2. 由$\sin z$的级数求$1/\sin^2 z$在$0 < |z| < \pi$上的洛朗级数的前三项。
3. 由@ex:laur-exp-inverse求$\frac{1}{2\pi i} \oint_{C(0, 1)} z^2 e^{1/z} \, dz$。
:::
