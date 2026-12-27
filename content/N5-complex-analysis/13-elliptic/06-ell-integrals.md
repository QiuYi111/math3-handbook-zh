---
title: 椭圆积分与算术-几何平均数
---

本节说明$\wp$如何反演一个椭圆积分，以及高斯的算术-几何平均如何计算周期。

## 反演一个积分

::: definition def:ell-elliptic-integral (椭圆积分)
**椭圆积分**是形如$\int R(t, \sqrt{p(t)}) \, dt$的积分，其中$R$是两个变量的有理函数，$p$是次数为$3$或$4$且根互异的多项式。
:::

::: lean def:ell-elliptic-integral
:::

@eq:conf-k中的积分$K$就是一个例子，这里$p(t) = (1 - t^2)(1 - k^2 t^2)$。令$t = \sin \varphi$，它变为
$$ K(k) = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad E(k) = \int_0^{\pi/2} \sqrt{1 - k^2 \sin^2 \varphi} \, d\varphi , $$ {#eq:ell-legendre-k}
这是第一类和第二类完全椭圆积分，采用勒让德的记号。椭圆$x = a \sin \varphi$，$y = b \cos \varphi$，其中$a \ge b$，离心率$e = \sqrt{1 - b^2/a^2}$，它的周长是$4 \int_0^{\pi/2} \sqrt{a^2 \cos^2 \varphi + b^2 \sin^2 \varphi} \, d\varphi = 4 a E(e)$。

函数$\wp$反演满足$p(t) = 4t^3 - g_2 t - g_3$的积分。取一个矩形格，其中$\omega_1 > 0$和$\omega_2 \in i \mathbb{R}$。如@fig:ell-wp-real所示，$\wp$在$(0, \frac{\omega_1}{2}]$上是实值的，从$+\infty$降到$e_1$，所以在$\wp' < 0$处成立。由@eq:ell-differential-equation可知，$\wp' = -\sqrt{4 \wp^3 - g_2 \wp - g_3}$在这个区间上成立。当$0 < z \le \frac{\omega_1}{2}$时，作代换$t = \wp(s)$得到
$$ z = \int_{\wp(z)}^{\infty} \frac{dt}{\sqrt{4t^3 - g_2 t - g_3}} , \qquad \frac{\omega_1}{2} = \int_{e_1}^{\infty} \frac{dt}{\sqrt{4t^3 - g_2 t - g_3}} . $$ {#eq:ell-inversion}
所以$z \mapsto \wp(z)$是该积分的反函数，半周期是一个完全椭圆积分。

## 单摆

一个长度为$L$的单摆满足$\theta'' = -\frac{g}{L} \sin \theta$，其中$\theta$是偏离竖直方向的角度，$g$是重力加速度。对于小角度$\sin \theta \approx \theta$，其周期为$T_0 = 2\pi \sqrt{L/g}$，与振幅无关。对于大角度，这一结论不成立。

让单摆来回摆动于$-\theta_0$与$\theta_0$之间。将方程乘以$\theta'$并积分。由于$\theta' = 0$在$\theta = \theta_0$时，
$$ \theta'^2 = \frac{2g}{L} (\cos \theta - \cos \theta_0) = \frac{4g}{L} \left( k^2 - \sin^2 \frac{\theta}{2} \right) , \qquad k = \sin \frac{\theta_0}{2} . $$
四分之一周期是从$\theta = 0$到$\theta = \theta_0$的时间，即$\int_0^{\theta_0} d\theta / \theta'$。代入$\sin \frac{\theta}{2} = k \sin \varphi$。然后得到$\frac12 \cos \frac{\theta}{2} \, d\theta = k \cos \varphi \, d\varphi$和$k^2 - \sin^2 \frac{\theta}{2} = k^2 \cos^2 \varphi$，所以
$$ \frac{d\theta}{\theta'} = \sqrt{\frac{L}{g}} \, \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad T = 4 \sqrt{\frac{L}{g}} \, K \left( \sin \frac{\theta_0}{2} \right) . $$ {#eq:ell-pendulum}
@fig:ell-pendulum将$T$与$T_0$进行比较。

::: figure fig:ell-pendulum {fig=n5-ell-pendulum width=0.65}
摆摆动到角$\theta_0$时的周期$T$，除以小摆动周期$T_0$。比值为$\frac{2}{\pi} K(\sin \frac{\theta_0}{2})$。在$30^\circ$处它为$1.0174$，在$90^\circ$处它为$1.1803$；当$\theta_0$趋近于$180^\circ$时，它无限增大。
:::

## 算术-几何平均数

::: definition def:ell-agm (算术-几何平均数)
对于$a \ge b > 0$，令$a_0 = a$，$b_0 = b$，并且
$$ a_{n+1} = \frac{a_n + b_n}{2} , \qquad b_{n+1} = \sqrt{a_n b_n} . $$ {#eq:ell-agm}
两个数列的公共极限$M(a, b)$是$a$和$b$的**算术-几何平均数**。
:::

::: lean def:ell-agm
:::

极限存在。由算术平均数和几何平均数之间的不等式，$b_n \le b_{n+1} \le a_{n+1} \le a_n$。所以$(a_n)$下降，$(b_n)$上升，两者都收敛。另外
$$ a_{n+1} - b_{n+1} = \frac{(\sqrt{a_n} - \sqrt{b_n})^2}{2} = \frac{(a_n - b_n)^2}{2 (\sqrt{a_n} + \sqrt{b_n})^2} \le \frac{(a_n - b_n)^2}{8 b} , $$ {#eq:ell-agm-quadratic}
所以两个极限相等，且每一步正确的数字大致翻倍。@fig:ell-agm展示了$a = \sqrt 2$和$b = 1$的前几步。

::: figure fig:ell-agm {fig=n5-ell-agm width=0.7}
$\sqrt2$和$1$的算术-几何平均数。第$n$行显示区间$[b_n, a_n]$。区间的长度依次为$0.414$、$0.018$、$3.3 \cdot 10^{-5}$和$1.2 \cdot 10^{-10}$，最后一行是点$M(\sqrt 2, 1) = 1.19814023$。
:::

::: theorem thm:ell-agm-period (高斯) {lean="none: needs the substitution of Gauss in an elliptic integral and a limit under the integral; the proof is long"}
对于$a \ge b > 0$，
$$ \int_0^{\pi/2} \frac{d\varphi}{\sqrt{a^2 \cos^2 \varphi + b^2 \sin^2 \varphi}} = \int_0^{\infty} \frac{dt}{\sqrt{(t^2 + a^2)(t^2 + b^2)}} = \frac{\pi}{2 M(a, b)} . $$ {#eq:ell-agm-period}
:::

::: proof
代入$t = b \tan \varphi$可将第一个积分转化为第二个。将第二个称为$J(a, b)$。我们证明$J(a, b) = J(a_1, b_1)$。

在$J(a_1, b_1)$中作代换$t = \frac12 (s - \frac{ab}{s})$。当$s$取遍$(0, \infty)$时，$t$恰好取遍$\mathbb{R}$一次，并且$dt = \frac{1}{2s} (s + \frac{ab}{s}) \, ds$。简单计算可得
$$ t^2 + a_1^2 = \frac{(s^2 + a^2)(s^2 + b^2)}{4 s^2} , \qquad t^2 + b_1^2 = \frac14 \left( s + \frac{ab}{s} \right)^2 . $$
所以
$$ \frac{dt}{\sqrt{(t^2 + a_1^2)(t^2 + b_1^2)}} = \frac{2 \, ds}{\sqrt{(s^2 + a^2)(s^2 + b^2)}} . $$
$J$的被积函数关于$t$是偶函数，因此$2 J(a_1, b_1) = \int_{-\infty}^{\infty} = 2 J(a, b)$。

由归纳法，对所有$n$都有$J(a, b) = J(a_n, b_n)$。因为$b_n \le a_n$，$J(a_n, b_n)$的被积函数介于$(t^2 + a_n^2)^{-1}$和$(t^2 + b_n^2)^{-1}$之间。利用$\int_0^\infty \frac{dt}{t^2 + c^2} = \frac{\pi}{2c}$可得$\frac{\pi}{2 a_n} \le J(a, b) \le \frac{\pi}{2 b_n}$。当$n \to \infty$时，两个界都趋于$\frac{\pi}{2 M(a, b)}$。
:::

取$a = 1$和$b = k' = \sqrt{1 - k^2}$，@eq:ell-agm-period中的第一个积分就是@eq:ell-legendre-k的$K(k)$，因为$\cos^2 \varphi + k'^2 \sin^2 \varphi = 1 - k^2 \sin^2 \varphi$。所以
$$ K(k) = \frac{\pi}{2 M(1, \sqrt{1 - k^2})} . $$ {#eq:ell-k-agm}
这是@alg:conf-schwarz-christoffel用来检查的值。对于@exr:conf-lemniscate中的双纽线常数$\varpi$，有$\varpi = \sqrt2 \, K(\frac{1}{\sqrt 2}) = \pi / M(\sqrt 2, 1)$。

该定理还给出了$\wp$的周期。在@eq:ell-inversion中作代换$t = e_1 + s^2$。利用@eq:ell-roots和$4t^3 - g_2 t - g_3 = 4 s^2 (s^2 + e_1 - e_2)(s^2 + e_1 - e_3)$，可得
$$ \frac{\omega_1}{2} = \int_0^\infty \frac{ds}{\sqrt{(s^2 + e_1 - e_2)(s^2 + e_1 - e_3)}} = \frac{\pi}{2 M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})} . $$ {#eq:ell-half-period}
对于正方形格，$e_2 = 0$且$e_3 = -e_1$，所以$\frac12 = \frac{\pi}{2 \sqrt{e_1} M(\sqrt2, 1)}$。这给出$e_1 = \varpi^2 \approx 6.875186$，即@fig:ell-wp-real中的值。

## 计算

格点和@eq:ell-wp收敛缓慢，但有误差界。@eq:ell-wp-term用$|\omega| \ge 2|z|$界定了各项，而@prop:ell-lattice-sum的自变量界定了余项。

::: algorithm alg:ell-wp (由格和定义的函数 ℘)
1. 给定$\omega_1, \omega_2$、一个点$z \notin \Lambda$和截断参数$n$，满足$2|z| \le n h$
2. 在$\omega = m \omega_1 + k \omega_2$上对满足$\max(|m|, |k|) \le n$的@eq:ell-wp和@eq:ell-wp-prime的项求和
3. 用满足$\max(|m|, |k|) > n$的项来界定其余部分：第$j$圈有$4j$对$\pm \omega$，每对满足$|\omega| \ge j h$
4. 返回两个和以及两个界限
:::

误差为阶$n^{-2}$，因此每多一位数字所需的工作量是原来的十倍。

```go file=examples/N5/elliptic/elliptic.go region=wp
// Wp returns the values of the Weierstrass function and of its derivative at
// z, summed over the lattice points m W1 + k W2 with max(|m|, |k|) <= n, and
// a bound for the error of each sum. The point z must not be a lattice point.
func (L Lattice) Wp(z complex128, n int) (p, dp complex128, errP, errD float64, err error) {
    h := L.height()
    if h == 0 {
        return 0, 0, 0, 0, ErrDegenerate
    }
    if 2*cmplx.Abs(z) > float64(n)*h {
        return 0, 0, 0, 0, ErrTooLarge
    }
    p = 1 / (z * z)
    dp = -2 / (z * z * z)
    for m := -n; m <= n; m++ {
        for k := -n; k <= n; k++ {
            if m == 0 && k == 0 {
                continue
            }
            w := complex(float64(m), 0)*L.W1 + complex(float64(k), 0)*L.W2
            d := z - w
            p += 1/(d*d) - 1/(w*w)
            dp += -2 / (d * d * d)
        }
    }
    // The terms for w and -w together are at most 104/9 |z|^2/|w|^4 and
    // 832/27 |z|/|w|^4 when |w| >= 2|z|; ring j has 4j pairs, |w| >= j h.
    a := cmplx.Abs(z)
    tail := 1 / (2 * math.Pow(float64(n), 2) * math.Pow(h, 4))
    errP = 4 * 104.0 / 9 * a * a * tail
    errD = 4 * 832.0 / 27 * a * tail
    return p, dp, errP, errD, nil
}
```

算术-几何平均数要快得多。@eq:ell-half-period需要求出根$e_j$，然后只需几步@eq:ell-agm。

::: algorithm alg:ell-agm (用算术-几何平均数求周期)
1. 给定$4x^3 - g_2 x - g_3$的实根$e_1 > e_2 > e_3$
2. 设定$a = \sqrt{e_1 - e_3}$和$b = \sqrt{e_1 - e_2}$
3. 重复$(a, b) \leftarrow (\frac{a + b}{2}, \sqrt{ab})$，直到$a$和$b$在工作精度下一致
4. 返回 $\frac{\omega_1}{2} = \frac{\pi}{2a}$
:::

```go file=examples/N5/elliptic/elliptic.go region=agm
// AGM returns the arithmetic-geometric mean of a > 0 and b > 0 and the
// number of steps until the two means agree to the precision of float64.
func AGM(a, b float64) (m float64, steps int) {
    for steps = 0; steps < 64; steps++ {
        if math.Abs(a-b) <= 4e-16*a {
            break
        }
        a, b = (a+b)/2, math.Sqrt(a*b)
    }
    return a, steps
}

// RealHalfPeriod returns the integral of 1/sqrt(4(x-e1)(x-e2)(x-e3)) over
// [e1, infinity), for real roots e1 > e2 > e3. It is the real half period
// of the lattice whose cubic has these roots.
func RealHalfPeriod(e1, e2, e3 float64) float64 {
    m, _ := AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
    return math.Pi / (2 * m)
}
```

对于$M(\sqrt2, 1)$，循环在$4$步后停止，得到$1.1981402347355923$。对于正方形格和$n = 200$，格和给出$e_1 = 6.875180$，误差界为$1.5 \cdot 10^{-4}$；真实值为$\varpi^2 = 6.875186$。用这个$e_1$，程序得到半周期$0.5000002$。

::: check chk:ell-integrals
(a) 对$a = 2$、$b = 1$计算$a_1, b_1, a_2, b_2$，并把$M(2, 1)$给出到三位有效数字。(b) 当$\theta_0 = 60^\circ$时，如果$K(\frac12) = 1.68575$，@eq:ell-pendulum对$T/T_0$给出什么？(c) 用@eq:ell-agm-period证明：对于$c > 0$，$M(ca, cb) = c M(a, b)$。
:::
