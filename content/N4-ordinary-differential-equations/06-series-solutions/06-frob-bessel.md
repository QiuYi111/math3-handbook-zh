---
title: 贝塞尔方程
---

方程
$$ x^2 y'' + x y' + (x^2 - \nu^2) \, y = 0 , \qquad x > 0 , $$ {#eq:frob-bessel}
其中$\nu \ge 0$是常数，此方程称为阶数为$\nu$的**贝塞尔方程**。通常把变量写作$x$。在极坐标或柱坐标中分离拉普拉斯算子时会出现它，例如@sec:frob-bessel-zeros。它在$\mathbb{R}$中唯一的奇点是$0$，由@ex:frob-singular-kinds可知它是正则奇点，指示多项式为$F(r) = r^2 - \nu^2$，指数为$\pm \nu$。

## 第一类贝塞尔函数

这里$p = 1$，$q = x^2 - \nu^2$，所以除$p_0$和$q_0$外，唯一的系数是$q_2 = 1$。指数$r$的递推式@eq:frob-frobenius-recurrence为
$$ F(r + k) \, a_k = -a_{k-2} , \qquad F(r + k) = (r + k)^2 - \nu^2 , $$
其中$a_{-1} = 0$。对$r = \nu$得$F(\nu + 1) a_1 = 0$，而$F(\nu + 1) = 2\nu + 1 > 0$，所以$a_1 = 0$，所有奇数下标系数都为零。对偶数下标$F(\nu + 2m) = 4m(m + \nu)$，所以
$$ a_{2m} = -\frac{a_{2m-2}}{4 m (m + \nu)} = \frac{(-1)^m \, a_0}{4^m \, m! \, (\nu + 1)(\nu + 2) \cdots (\nu + m)} . $$
乘积$(\nu + 1) \cdots (\nu + m)$等于$\Gamma(\nu + m + 1)/\Gamma(\nu + 1)$，依据是$\Gamma(s + 1) = s \Gamma(s)$。取$a_0 = 1/(2^\nu \Gamma(\nu + 1))$可以让公式更简洁。

::: definition def:frob-bessel (第一类贝塞尔函数)
对实数$\nu$，阶为$\nu$的**贝塞尔函数**（第一类）为
$$ J_\nu(x) = \sum_{m \ge 0} \frac{(-1)^m}{m! \, \Gamma(m + \nu + 1)} \Big( \frac{x}{2} \Big)^{2m + \nu} , \qquad x > 0 , $$ {#eq:frob-bessel-series}
其中，当$m + \nu + 1$等于$0$或为负整数时，$1/\Gamma(m + \nu + 1)$按$0$理解。
:::

::: lean def:frob-bessel
:::

对$1/\Gamma$的约定与极限一致，因为当$s$趋于$0$或负整数时，$|\Gamma(s)| \to \infty$。当$\nu = 0$和$\nu = 1$时，
$$ J_0(x) = 1 - \frac{x^2}{4} + \frac{x^4}{64} - \frac{x^6}{2304} + \cdots , \qquad J_1(x) = \frac{x}{2} - \frac{x^3}{16} + \frac{x^5}{384} - \cdots . $$

::: theorem thm:frob-bessel-series (贝塞尔函数的级数)
对每个实数$\nu$，级数@eq:frob-bessel-series对所有$x > 0$收敛，且$J_\nu$是阶为$|\nu|$的贝塞尔方程@eq:frob-bessel的解。若$\nu \ge 0$不是整数，则$J_\nu$与$J_{-\nu}$在$(0, \infty)$上构成基本解系。若$n$是整数，则$J_{-n} = (-1)^n J_n$。
:::

::: proof
写出$J_\nu = \sum_m d_m x^{2m + \nu}$的$d_m = (-1)^m / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$。当$d_m \ne 0$和$d_{m+1} \ne 0$时，$|d_{m+1}/d_m| = 1/(4(m + 1)(m + \nu + 1))$，它趋近于$0$，因此由比值判别法可知，该级数对所有$x$都收敛。逐项地，
$$ x^2 J_\nu'' + x J_\nu' - \nu^2 J_\nu = \sum_m \big( (2m + \nu)^2 - \nu^2 \big) d_m x^{2m + \nu} = \sum_m 4m(m + \nu) \, d_m x^{2m+\nu} , $$
且$x^2 J_\nu = \sum_m d_{m-1} x^{2m + \nu}$。所以，当对所有$m \ge 1$有$4m(m + \nu) d_m = -d_{m-1}$时，方程成立。对$m + \nu \ne 0$，这由$\Gamma(m + \nu + 1) = (m + \nu) \Gamma(m + \nu)$得出。若$m + \nu = 0$，则$1/\Gamma(m + \nu) = 0$，因此$d_{m-1} = 0$，且两边都是$0$。该方程的阶为$|\nu|$，因为其中只出现$\nu^2$。

设$\nu > 0$不是整数。则$\Gamma(1 - \nu)$是有限的且不为$0$，且当$x \to 0$时，
$$ J_\nu(x) \sim \frac{(x/2)^\nu}{\Gamma(\nu + 1)} \to 0 , \qquad J_{-\nu}(x) \sim \frac{(x/2)^{-\nu}}{\Gamma(1 - \nu)} \to \pm \infty . $$
有界函数和无界函数不是彼此的倍数，所以这两个解线性无关。对$\nu = -n$，$m < n$的项消失，而$m = n + l$的项，
$$ J_{-n}(x) = \sum_{l \ge 0} \frac{(-1)^{n + l}}{(n + l)! \, l!} \Big( \frac{x}{2} \Big)^{2l + n} = (-1)^n J_n(x) . $$
:::

对非整数的$\nu$，若指数$\pm\nu$相差一个整数，也就是$\nu = \frac12, \frac32, \dots$，该定理给出两个不含对数的独立解。$c = 0$的情形就是@prop:frob-log-case中的情形：奇数系数为零，而奇数步$k = 2\nu$两边都是$0$。

$\nu = \frac12$的情形是初等的。@exr:lvar-normal-form求出了解$x^{-1/2} \sin x$和$x^{-1/2} \cos x$，级数给出各因式。

::: proposition prop:frob-bessel-half (半阶贝塞尔函数)
对于$x > 0$，
$$ J_{1/2}(x) = \sqrt{\frac{2}{\pi x}} \, \sin x , \qquad J_{-1/2}(x) = \sqrt{\frac{2}{\pi x}} \, \cos x . $$
:::

::: proof
我们证明第一个公式；第二个是@exr:frob-bessel-half。由$\Gamma(\frac12) = \sqrt{\pi}$和$\Gamma(s + 1) = s \Gamma(s)$，
$$ \Gamma\big( m + \tfrac32 \big) = \tfrac{2m + 1}{2} \cdot \tfrac{2m - 1}{2} \cdots \tfrac12 \sqrt{\pi} = \frac{(2m + 1)!}{2^{2m+1} \, m!} \sqrt{\pi} , $$
因为$(2m + 1)(2m - 1) \cdots 1 = (2m + 1)!/(2^m m!)$。所以$m! \, \Gamma(m + \frac32) = (2m + 1)! \sqrt{\pi} / 2^{2m+1}$，而@eq:frob-bessel-series中$\nu = \frac12$情形下$m$的项是
$$ \frac{(-1)^m \, 2^{2m+1}}{(2m + 1)! \sqrt{\pi}} \cdot \frac{x^{2m + 1/2}}{2^{2m + 1/2}} = \sqrt{\frac{2}{\pi x}} \cdot \frac{(-1)^m x^{2m+1}}{(2m + 1)!} . $$
$m$的和是$\sqrt{2/(\pi x)} \sin x$。
:::

## 递推关系式

::: proposition prop:frob-bessel-recurrence (贝塞尔函数的递推关系)
对于实数 $\nu$ 和 $x > 0$，
$$ \big( x^\nu J_\nu(x) \big)' = x^\nu J_{\nu - 1}(x) , \qquad \big( x^{-\nu} J_\nu(x) \big)' = -x^{-\nu} J_{\nu + 1}(x) . $$ {#eq:frob-bessel-derivative}
因此
$$ J_{\nu - 1} + J_{\nu + 1} = \frac{2\nu}{x} J_\nu , \qquad J_{\nu - 1} - J_{\nu + 1} = 2 J_\nu' , $$ {#eq:frob-bessel-three-term}
特别地，$J_0' = -J_1$。
:::

::: proof
由@eq:frob-bessel-series，$x^\nu J_\nu = \sum_m (-1)^m x^{2m + 2\nu} / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$。对第$m$项求导，得到因子$2(m + \nu)$，且$(m + \nu)/\Gamma(m + \nu + 1) = 1/\Gamma(m + \nu)$，当$m + \nu = 0$时也成立。所以
$$ \big( x^\nu J_\nu \big)' = \sum_m \frac{(-1)^m \, x^{2m + 2\nu - 1}}{2^{2m + \nu - 1} \, m! \, \Gamma(m + \nu)} = x^\nu \sum_m \frac{(-1)^m}{m! \, \Gamma(m + \nu)} \Big( \frac{x}{2} \Big)^{2m + \nu - 1} = x^\nu J_{\nu - 1} . $$
同样，$x^{-\nu} J_\nu = \sum_m (-1)^m x^{2m} / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$。第$m = 0$项是常数。当$m \ge 1$时，该项的导数是
$$ \frac{(-1)^m \, x^{2m - 1}}{2^{2m + \nu - 1} (m - 1)! \, \Gamma(m + \nu + 1)} = -x^{-\nu} \frac{(-1)^{m-1}}{(m - 1)! \, \Gamma(m - 1 + \nu + 2)} \Big( \frac{x}{2} \Big)^{2(m-1) + \nu + 1} , $$
即$-x^{-\nu} J_{\nu + 1}$中$m - 1$的项。将@eq:frob-bessel-derivative中的导数展开，得到$J_\nu' + \frac{\nu}{x} J_\nu = J_{\nu - 1}$和$J_\nu' - \frac{\nu}{x} J_\nu = -J_{\nu + 1}$。这两个方程相加、相减，得到@eq:frob-bessel-three-term。当$\nu = 0$时，第二个方程给出$J_0' = -J_1$。
:::

由@eq:frob-bessel-three-term的第一个关系式，可以用$J_n$和$J_{n-1}$计算$J_{n+1}$。结合@prop:frob-bessel-half，可用$\sin$、$\cos$和$x$的幂表示所有$J_{n + 1/2}$。@fig:frob-bessel-j画出$J_0$、$J_1$和$J_2$。

::: figure fig:frob-bessel-j {fig=n4-frob-bessel-j width=0.9}
贝塞尔函数$J_0$（实线）、$J_1$（虚线）和$J_2$（点线），$0 \le x \le 20$。$J_0(0) = 1$，而当$n \ge 1$时，$J_n$的起始行为类似$(x/2)^n / n!$。振幅按$x^{-1/2}$衰减，相邻零点的间距趋于$\pi$。
:::

## 生成函数

::: example ex:frob-generating (母函数)
对于$x > 0$和$z \ne 0$，
$$ \exp\Big( \frac{x}{2} \Big( z - \frac{1}{z} \Big) \Big) = \sum_{n = -\infty}^{\infty} J_n(x) \, z^n . $$ {#eq:frob-generating}
为说明这一点，将级数$e^{xz/2} = \sum_{j \ge 0} (x/2)^j z^j / j!$和$e^{-x/(2z)} = \sum_{m \ge 0} (-1)^m (x/2)^m z^{-m} / m!$相乘。二者都绝对收敛，所以可按$z$的幂次重新排列。对$n \ge 0$，$z^n$的幂来自$j = n + m$，其系数为
$$ \sum_{m \ge 0} \frac{(-1)^m}{m! \, (n + m)!} \Big( \frac{x}{2} \Big)^{n + 2m} = J_n(x) . $$
对$n < 0$，把$z$换成$-1/z$后左边不变，所以$z^{n}$的系数是$(-1)^n J_{-n} = J_n$。取$z = 1$，左边为$1$。奇数项两两抵消，因为对奇数$n$有$J_{-n} = -J_n$，并且
$$ 1 = J_0(x) + 2 J_2(x) + 2 J_4(x) + 2 J_6(x) + \cdots . $$ {#eq:frob-bessel-sum}
:::

## 计算$J_n$

级数@eq:frob-bessel-series适合小的$x$。当$x = 20$时，其最大项约为$7.6 \cdot 10^6$，而$J_0(20) = 0.167$，所以浮点运算会丢失约七位数字。递推式@eq:frob-bessel-three-term可以避免这个问题，但必须沿正确的方向进行。

::: pitfall pit:frob-forward-recurrence (向上递推)
关系式$J_{n+1} = \frac{2n}{x} J_n - J_{n-1}$是关于$n$的二阶线性递推，下面第二类贝塞尔函数也满足它。当$n > x$时，函数$J_n(x)$随$n$增大而迅速减小，而第二类解则增长。$J_0$和$J_1$中的误差是增长解的一个小倍数，会淹没$J_n$。取$x = 1$，从双精度下$J_0(1)$和$J_1(1)$的精确值出发，向上递推得到的$J_8(1)$只有三位正确数字，而$J_{10}(1) = -6.9 \cdot 10^{-9}$取代了$2.6 \cdot 10^{-10}$，符号错误。
:::

向下时情况相反：随着$n$减小，函数$J_n$增长，其他函数衰减。所以从一个很大的$m$开始，令$J_{m+1} = 0$和$J_m$等于一个极小的数，向下递推到$n = 0$，得到近似与$J_m(x), \dots, J_0(x)$成正比的值。未知的比例因子由@eq:frob-bessel-sum确定。

::: algorithm alg:frob-bessel (用向下递推计算贝塞尔函数)
1. 输入：阶数$n \ge 0$和$x > 0$
2. 若$x^2 < 4(n + 1)$：返回@eq:frob-bessel-series的和，直到项低于舍入误差为止
3. 选取远大于$\max(n, x)$的偶数$m$，并设$f_{m+1} = 0$和$f_m = 10^{-300}$
4. 对$k = m, m - 1, \dots, 1$：设$f_{k-1} = \frac{2k}{x} f_k - f_{k+1}$；若数值大于$10^{250}$，就把所有存储的数值除以$10^{250}$
5. 返回 $f_n / (f_0 + 2 f_2 + 2 f_4 + \cdots + 2 f_m)$
:::

程序包`series`中的函数`BesselJ`取$m = \max(n, x) + 20 + \sqrt{40 \max(n, x)}$，将其向上取整为偶数，并且只保留最后两个值和累加和：$f_n$和该累加和：

```go file=examples/N4/series/series.go region=bessel
m := int(math.Max(float64(n), x)) + 20 + int(math.Sqrt(40*math.Max(float64(n), x)))
m += m % 2
next, cur := 0.0, 1e-300
norm, jn := 0.0, 0.0
for k := m; k > 0; k-- {
    prev := 2*float64(k)/x*cur - next
    next, cur = cur, prev
    if k-1 == n {
        jn = cur
    }
    if (k-1)%2 == 0 && k-1 > 0 {
        norm += 2 * cur
    }
    if math.Abs(cur) > 1e250 {
        next, cur, norm, jn = next*1e-250, cur*1e-250, norm*1e-250, jn*1e-250
    }
}
norm += cur
return jn / norm
```

它的测试将$J_n(x)$（$n \le 5$，$x \le 20$）与精确算术下的级数值比较，后者用$60$位有效数字。所有结果都一致到$10^{-14}$。

## 整数阶时的第二个解

当$\nu = n$是整数时，指数$\pm n$相差整数$2n$；当$n = 0$时，两者重合。由@prop:frob-log-case，第二个解含有$J_n(x) \ln x$。对$n = 0$，形式为$y_2 = J_0 \ln x + \sum_{k \ge 1} b_k x^k$，@exr:frob-bessel-y0求出$b_2 = \frac14$和$b_4 = -\frac{3}{128}$。通常的做法是加上$J_0$的倍数，并引入一个因子：
$$ Y_0(x) = \frac{2}{\pi} \Big[ \Big( \ln \frac{x}{2} + \gamma \Big) J_0(x) + \sum_{m \ge 1} \frac{(-1)^{m+1} H_m}{(m!)^2} \Big( \frac{x}{2} \Big)^{2m} \Big] , $$ {#eq:frob-y0}
其中$H_m = 1 + \frac12 + \cdots + \frac1m$，$\gamma = 0.5772\ldots$是欧拉常数 [@olver2026, 10.8.2]。这些常数使$Y_0(x)$在$x$较大时接近$\sqrt{2/(\pi x)} \sin(x - \pi/4)$，它正是@sec:frob-bessel-zeros中$J_0$的大$x$形式的平移版本。

阶为$0$的解的导数，满足阶为$1$的方程。事实上，若$x y'' + y' + x y = 0$，求导得$x y''' + 2 y'' + x y' + y = 0$，再用方程本身的$u = y'$和$y = -u' - u/x$，
$$ x u'' + u' + \Big( x - \frac{1}{x} \Big) u = 0 , $$
这就是@eq:frob-bessel，把$\nu = 1$除以$x$。取$y = J_0$时，又得到$-J_1$。函数$Y_1 = -Y_0'$是阶为$1$的第二个解。它在$0$附近的行为像$-2/(\pi x)$，所以与$J_1$线性无关。一般地，$Y_n$由类似@eq:frob-y0的公式定义，$Y_n$满足与$J_n$相同的递推关系 [@olver2026, 10.8]。这些就是第二类贝塞尔函数。@fig:frob-bessel-y画出$Y_0$和$Y_1$。

::: figure fig:frob-bessel-y {fig=n4-frob-bessel-y width=0.9}
第二类贝塞尔函数$Y_0$（实线）和$Y_1$（虚线），$0 < x \le 20$。在$0$附近，$Y_0$趋于$-\infty$，行为像$\frac{2}{\pi} \ln x$，而$Y_1$趋于$-\frac{2}{\pi x}$。当$x$较大时，它们像$J_0$和$J_1$那样振荡，相位相差四分之一周期。
:::

::: check chk:frob-bessel
1. 求$J_2$由@eq:frob-bessel-series展开的前三项，并在$x^2$阶范围内验证$J_0 + J_2 = \frac{2}{x} J_1$。
2. 利用@eq:frob-bessel-derivative证明$\int x J_0(x) \, dx = x J_1(x) + C$。
3. 求$J_{1/2}$和$J_{-1/2}$的所有正零点，并验证它们交替出现。
:::
