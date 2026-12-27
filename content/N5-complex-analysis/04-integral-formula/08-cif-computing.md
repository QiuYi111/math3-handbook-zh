---
title: 用公式进行计算
---

公式@eq:cif-coefficients把导数化为积分。直接用数值计算导数很困难，因为差商是用一个很小的步长去除一个很小的差值。而沿圆周的积分对函数值取平均，这样就不会丢失有效数字。本节利用圆周上$f$的值来计算泰勒系数，并求出误差。

## 离散公式

在@eq:cif-coefficients中令$\zeta = a + r e^{it}$。于是$d\zeta = i r e^{it} \, dt$，且
$$ a_n = \frac{1}{2\pi r^n} \int_0^{2\pi} f(a + r e^{it}) \, e^{-int} \, dt . $$
被积函数是周期性的。第三章已经说明，对这类积分，梯形法则@eq:cint-trapezoid是自然的方法。取$N$个等距步长，并令$\omega = e^{2\pi i/N}$，得到
$$ \tilde a_n = \frac{1}{N r^n} \sum_{k = 0}^{N - 1} f(a + r \omega^k) \, \omega^{-kn} \quad (0 \le n < N) . $$ {#eq:cif-discrete}
这个和是$N$个值$f(a + r\omega^k)$的离散傅里叶变换。它一次给出全部$N$个系数。

::: algorithm alg:cif-coefficients (由圆周上的值求泰勒系数)
输入：函数$f$、中心$a$、半径$r > 0$、点的个数$N$，以及指标$m < N$。

1. 对$k = 0, \dots, N - 1$，计算$v_k = f(a + r \omega^k)$。
2. 对$n = 0, \dots, m$，计算$\tilde a_n = \frac{1}{N r^n} \sum_k v_k \omega^{-kn}$。
3. 返回$\tilde a_0, \dots, \tilde a_m$。导数$f^{(n)}(a)$近似等于$n! \, \tilde a_n$。
:::

下面的 Go 函数完成第 1 步和第 2 步。它在计算$\omega^{-jk}$之前，先将指数$jk$对$N$取模，所以角度保持较小。

```go file=examples/N5/cauchy/cauchy.go region=coefficients
vals := make([]complex128, n)
for k := 0; k < n; k++ {
    vals[k] = f(c + complex(r, 0)*cmplx.Rect(1, 2*math.Pi*float64(k)/float64(n)))
}
a := make([]complex128, m+1)
for j := 0; j <= m; j++ {
    var s complex128
    for k := 0; k < n; k++ {
        s += vals[k] * cmplx.Rect(1, -2*math.Pi*float64(j*k%n)/float64(n))
    }
    a[j] = s / complex(float64(n)*math.Pow(r, float64(j)), 0)
}
```

直接求和约需$N (m + 1)$次运算。快速傅里叶变换计算全部$N$个系数约需$N \log N$次运算。但当$N$较小时，直接求和已经足够。

## 混叠误差

@eq:cif-discrete的误差有精确的表达式。系数$a_n$与系数$a_{n + N}, a_{n + 2N}, \dots$共享$N$个采样点，求和无法区分它们。这种现象称为[混叠]{.idx}。

::: proposition prop:cif-trapezoid-error (离散公式的误差) {lean="none: needs the exchange of a power series with the sums over the roots of unity; the proof is long"}
设$f$在$D(a, R)$上全纯，设$0 < r < \rho < R$，并设$M = \max_{C(a, \rho)} |f|$。设$f(z) = \sum_m a_m (z - a)^m$。则对$0 \le n < N$，
$$ \tilde a_n = \sum_{j = 0}^{\infty} a_{n + jN} \, r^{jN}, \qquad |\tilde a_n - a_n| \le \frac{M}{\rho^n} \, \frac{q^N}{1 - q^N}, \quad q = \frac{r}{\rho} . $$ {#eq:cif-aliasing}
:::

::: proof
由@thm:cif-analytic，有$f(a + r\omega^k) = \sum_m a_m r^m \omega^{km}$，且该级数绝对收敛。将其代入@eq:cif-discrete，并交换有限和与级数的求和顺序：
$$ \tilde a_n = \frac{1}{r^n} \sum_{m = 0}^{\infty} a_m r^m \cdot \frac{1}{N} \sum_{k = 0}^{N - 1} \omega^{k(m - n)} . $$
如果$N$整除$m - n$，则内层平均中的每一项都是$1$，因此该平均值为$1$。否则，$w = \omega^{m - n} \ne 1$且$w^N = 1$，因此几何和$\sum_k w^k = (w^N - 1)/(w - 1)$为$0$。由于$m \ge 0$和$0 \le n < N$，满足$N \mid m - n$的$m$恰为$m = n + jN$，其中$j \ge 0$。这就得到第一个公式。由@thm:cif-estimates，有$|a_{n + jN}| \le M \rho^{-n - jN}$，因此
$$ |\tilde a_n - a_n| \le \sum_{j = 1}^{\infty} M \rho^{-n} \Big( \frac{r}{\rho} \Big)^{jN} = \frac{M}{\rho^n} \, \frac{q^N}{1 - q^N} . $$
:::

因此，误差按几何级数随$N$衰减，公比为$q = r/\rho$，其中$\rho$可以是小于收敛半径的任意半径。对于$f(z) = 1/(1 - z)$和$a = 0$，每个$a_m$都是$1$，而@eq:cif-aliasing的第一个公式恰好给出$\tilde a_n = 1/(1 - r^N)$。取$r = 0.5$和$N = 16$时，误差约为$1.5 \cdot 10^{-5}$。

::: example ex:cif-trapezoid (有两个极点的函数)
设$f(z) = e^z/(1 + z^2)$。它在单位圆盘上全纯，在$\pm i$处有极点，因此它在$0$处的收敛半径为$1$。由$(1 + z^2) f(z) = e^z$可得，系数满足$a_n + a_{n-2} = 1/n!$，并且系数依次为
$$ 1, \quad 1, \quad -\tfrac12, \quad -\tfrac56, \quad \tfrac{13}{24}, \quad \tfrac{101}{120}, \quad -\tfrac{389}{720} . $$
取$r = 0.5$时，Go 程序对$N = 8$给出系数$a_2$的误差为$2.1 \cdot 10^{-3}$，对$N = 16$给出误差$8.2 \cdot 10^{-6}$，对$N = 32$给出误差$1.3 \cdot 10^{-10}$。每将$N$加倍一次，因子$q^N$就平方一次，这与@eq:cif-aliasing在$q$接近$r$时的预测一致。取$r = 0.8$时，对$N = 64$的误差仍为$3.4 \cdot 10^{-7}$。@fig:cif-trapezoid-error展示了这两种情形。
:::

::: figure fig:cif-trapezoid-error {fig=n5-cif-trapezoid-error width=0.7}
系数$a_2$的误差$e_N$来自$e^z/(1 + z^2)$，由圆$|z| = r$上的$N$个值算出，分别取$r = 0.5$和$r = 0.8$。虚线的斜率为$\log_{10} r$，即$r^N$从@eq:cif-aliasing起的衰减速率（随$\rho$接近$1$时的变化率）。取$r = 0.5$时，误差在$10^{-16}$附近不再下降，这就是舍入误差的大小。
:::

## 舍入误差

离散公式还有第二种误差。每个值$f(a + r\omega^k)$的舍入误差约为$\varepsilon \max_{C(a, r)} |f|$，其中在双精度下$\varepsilon \approx 1.1 \cdot 10^{-16}$。式@eq:cif-discrete中的和是平均值，因此不会放大这一误差，但因子$1/r^n$会将其放大。因此，$\tilde a_n$中的舍入误差约为
$$ \frac{\varepsilon}{r^n} \max_{C(a, r)} |f| . $$ {#eq:cif-rounding}
这正是柯西估计@eq:cif-estimates，只是用$\varepsilon$代替了$1$。半径小会使混叠误差变小，但舍入误差变大；半径大则相反。

::: example ex:cif-best-radius ($e^z$的最佳半径)
设$f = \exp$，$a = 0$，$n = 20$，$N = 64$，于是$a_{20} = 1/20! \approx 4.1 \cdot 10^{-19}$。由@eq:cif-rounding得到的相对舍入误差为$\varepsilon \, e^r \, 20!/r^{20}$。它的对数$r - 20 \ln r$在$r = 20$处取最小值，此时斯特林公式给出$e^{20} \, 20!/20^{20} \approx \sqrt{40\pi} \approx 11$。Go 程序算出的相对误差如下：

| $r$ | $0.1$ | $1$ | $5$ | $10$ | $20$ | $40$ |
|---|---|---|---|---|---|---|
| 误差 | $7.8 \cdot 10^{21}$ | $1.5 \cdot 10^{2}$ | $9.1 \cdot 10^{-11}$ | $4.3 \cdot 10^{-14}$ | $2.5 \cdot 10^{-15}$ | $2.5 \cdot 10^{-6}$ |

当$r = 0.1$时，结果完全是噪声。在$r = 20$附近，误差接近$11 \varepsilon$。当$r = 40$时，@eq:cif-aliasing中的混叠项$a_{84} r^{64}$又出现了，且$40^{64} \, 20!/84! \approx 2.5 \cdot 10^{-6}$。
:::

所以，第$n$个系数的最佳半径，接近圆周上$|f|$与$r^n$增长速度相同的那个半径。对整函数来说，这个半径随$n$增大。对收敛半径为有限值$R$的函数，当$r$接近$R$时，误差保持在$\varepsilon \max |f| / r^n$附近；当$R < 1$时，高阶系数会丢失有效数字。作变量代换$z = R w$，可以把问题移到单位圆盘上。

::: pitfall
柯西公式并不能让数值求导变得没有代价。半径必须位于$f$全纯的圆盘内，且$N$必须大于你想要的最高系数。对$m \ge N$，Go 函数会返回错误，因为和式@eq:cif-discrete只能给出$N$个不同的系数。
:::

::: check chk:cif-computing
1. 由@eq:cif-discrete计算$\tilde a_0$和$\tilde a_1$，其中$f(z) = z^2$，$a = 0$，$r = 1$，$N = 2$。$a_2$与哪个系数发生混叠？
2. 对$f(z) = 1/(2 - z)$，$a = 0$，$r = 1$，要使$a_0$中的误差小于$10^{-10}$，$N$必须多大？
3. 为什么半径$r = 0.1$对$e^z$的$a_{20}$来说是个糟糕的选择，尽管@eq:cif-aliasing给出的混叠误差很小？
:::
