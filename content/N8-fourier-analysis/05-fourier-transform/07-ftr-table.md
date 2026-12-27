---
title: 变换表
---

第5.1节直接计算了四个变换。现在用反演定理来验证它们：把表中的一行变成另一行，并在直线上和$\mathbb{R}^n$上补充新的行。

## 四个例子的反演

高斯函数是其自身的变换，因此@thm:ftr-inversion仅证实了$(e^{-\pi \xi^2})^\vee = e^{-\pi x^2}$。函数$e^{-|x|}$是连续的，其变换$\frac{2}{1 + 4\pi^2 \xi^2}$是可积的。@thm:ftr-inversion的第二部分给出，对每一个$x$，
$$ e^{-|x|} = \int_{-\infty}^{\infty} \frac{2}{1 + 4\pi^2 \xi^2} \, e^{2\pi i x \xi} \, d\xi . $$ {#eq:ftr-exp-inverted}
把$\xi = \frac{t}{2\pi}$和$x = -2\pi s$放在一起。结果就是$\int \frac{1}{\pi(1 + t^2)} e^{-2\pi i s t} \, dt = e^{-2\pi |s|}$，即@ex:ftr-four的柯西行。第5.1节曾用留数定理（@ex:res-cauchy-fourier）得到这一行；在这里，它由$e^{-|x|}$的那一行推出，无需围道。一般地，若$f$和$\hat f$可积，则$\hat f$的变换几乎处处等于$f(-x)$，因此表中每一行都给出另一行。

方框$\chi = \mathbf{1}_{[-1/2, 1/2]}$则不同。它的变换$\frac{\sin \pi \xi}{\pi \xi}$不可积，而且也不可能可积：由@thm:ftr-inversion的第2部分可知，若它可积，$\chi$就会几乎处处与一个连续函数相等。反演积分作为广义积分仍然收敛。我们规定$\chi$在$\pm \frac12$处的值为$\frac12$。

::: proposition prop:ftr-dirichlet-integral (方框的反演) {lean="none: an improper integral of the sinc function against a wave; Mathlib has no such limit"}
对任意实数$x$，
$$ \lim_{R \to \infty} \int_{-R}^{R} \frac{\sin \pi \xi}{\pi \xi} \, e^{2\pi i x \xi} \, d\xi = \begin{cases} 1 , & |x| < \frac12 , \\ \frac12 , & |x| = \frac12 , \\ 0 , & |x| > \frac12 . \end{cases} $$
:::

::: proof
被积函数的虚部关于$\xi$是奇函数，所以它在$[-R, R]$上的积分为$0$。在实部中，$\sin \pi \xi \cos 2\pi x \xi = \frac12 \big( \sin \pi(1 + 2x)\xi + \sin \pi(1 - 2x)\xi \big)$。对于实数$a \ne 0$，作代换$u = \pi |a| \xi$得
$$ \int_{-R}^{R} \frac{\sin \pi a \xi}{\pi \xi} \, d\xi = \frac{2}{\pi} \operatorname{sgn}(a) \int_0^{\pi |a| R} \frac{\sin u}{u} \, du \longrightarrow \operatorname{sgn}(a) $$
由@prop:res-dirichlet-integral可知，当$a = 0$时该积分为$0$。所以极限是$\frac12 \big( \operatorname{sgn}(1 + 2x) + \operatorname{sgn}(1 - 2x) \big)$，它取上述三个值。
:::

所以方框在每一点都被还原，跳跃点处取两侧极限的平均值。这是狄利克雷–若尔当判别法（@thm:fejr-jordan）在直线上的版本。狄利克雷积分只是条件收敛的。N5中的证明需要借助若尔当引理（@thm:res-jordan-lemma），把大半个圆上的界中的因子$R$去掉。取$R = 100$时，@alg:ftr-inverse的梯形法则在$x = 0$、$\frac12$、$1$处分别得到$0.9980$、$0.4995$、$0.00068$。在跳跃点附近，截断积分会过冲，如同@thm:fejr-gibbs中的吉布斯现象。

## 三角形函数

设 $\Lambda(x) = \max(1 - |x|, 0)$。积分 $(\chi * \chi)(x)$是曲线 $[-\frac12, \frac12] \cap [x - \frac12, x + \frac12]$的长度，即 $\Lambda(x)$。由 @thm:ftr-convolution，
$$ \hat \Lambda(\xi) = \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 . $$
这个变换是可积的，因为它至多为$\min(1, \frac{1}{\pi^2 \xi^2})$，且$\Lambda$是连续的。@thm:ftr-inversion的第2部分在$x = 0$处给出
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 d\xi = \Lambda(0) = 1 . $$ {#eq:ftr-sinc-square}
@alg:ftr-inverse在$[-1000, 1000]$上的结果与$1 - 1.0 \cdot 10^{-4}$相差无几。缺失的尾部接近$\frac{1}{1000 \pi^2} = 1.0 \cdot 10^{-4}$，因为$\sin^2$的平均值是$\frac12$。第6章把@eq:ftr-sinc-square解读为$\lVert \hat \chi \rVert_2^2 = \lVert \chi \rVert_2^2$。

## 变换表

下面的算法在每一对上运行@alg:ftr-quadrature的求积，并记录最大误差。

::: algorithm alg:ftr-table (检验一张变换表)
1. 输入：数对$(f, \hat f)$，每个数对带半宽$A$和步数$M$
2. 对每个数对和每个$\xi = 0, 0.25, \dots, 2.25$，用@alg:ftr-quadrature计算$T(\xi)$
3. 对每个数对，返回$|T(\xi) - \hat f(\xi)|$的最大值
:::

```go file=examples/N8/ftrans/ftrans.go region=table
errs := make([]float64, len(Pairs))
for i, p := range Pairs {
    for k := 0; k < 10; k++ {
        xi := 0.25 * float64(k)
        e := cmplx.Abs(Transform(p.F, xi, p.A, p.M) - complex(p.Hat(xi), 0))
        errs[i] = math.Max(errs[i], e)
    }
}
return errs
```

| $f(x)$ | $\hat f(\xi)$ | $A$ | $M$ | 最大误差 |
|:--|:--|--:|--:|--:|
| $\chi(x)$ | $\frac{\sin \pi \xi}{\pi \xi}$ | $1$ | $2000$ | $1.7 \cdot 10^{-6}$ |
| $e^{-\lvert x \rvert}$ | $\frac{2}{1 + 4\pi^2 \xi^2}$ | $40$ | $80000$ | $1.7 \cdot 10^{-7}$ |
| $e^{-\pi x^2}$ | $e^{-\pi \xi^2}$ | $40$ | $80000$ | 误差小于$10^{-14}$ |
| $\frac{1}{\pi(1 + x^2)}$ | $e^{-2\pi \lvert \xi \rvert}$ | $10^4$ | $2 \cdot 10^6$ | $6.4 \cdot 10^{-5}$ |
| $\Lambda(x)$ | $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$ | $1$ | $2000$ | $3.3 \cdot 10^{-7}$ |

四行的步长都是$h = 0.001$，柯西行的步长是$0.01$。$\chi$、$e^{-|x|}$和$\Lambda$的角点和跳跃带来的误差为$h^2$阶。柯西行的误差来自在$\xi = 0$处截断的尾部$\frac{2}{\pi A} = 6.4 \cdot 10^{-5}$。高斯函数光滑且衰减快，误差在舍入误差的量级；第7章会解释原因。N5第6章的傅里叶积分——高斯函数、柯西对和狄利克雷积分——现在都是同一张表中的行。

## $\mathbb{R}^n$中的两个变换

::: example ex:ftr-exp-rn ($\mathbb{R}^n$上的函数$e^{-|x|}$)
取$2\pi \xi = \beta \ge 0$时，柯西行给出$e^{-\beta} = \int \frac{e^{-i\beta t}}{\pi(1 + t^2)} \, dt$。记$\frac{1}{1 + t^2} = \int_0^\infty e^{-u(1 + t^2)} \, du$。由@thm:fub-fubini及高斯函数的变换$\int e^{-ut^2} e^{-i\beta t} \, dt = \sqrt{\pi / u} \, e^{-\beta^2/(4u)}$，
$$ e^{-\beta} = \frac{1}{\sqrt \pi} \int_0^\infty \frac{e^{-u}}{\sqrt u} \, e^{-\beta^2/(4u)} \, du . $$ {#eq:ftr-subordination}
取$\beta = |x|$时，$e^{-|x|}$在$\mathbb{R}^n$上的变换是高斯函数的正混合。由@thm:ftr-gaussian的第2部分，取$\delta = \frac{1}{4\pi u}$，$e^{-|x|^2/(4u)}$的变换是$(4\pi u)^{n/2} e^{-4\pi^2 u |\xi|^2}$。Tonelli定理（@thm:fub-tonelli）表明二重积分绝对收敛。所以Fubini定理（@thm:fub-fubini）可以把变换移入$u$的积分内，再由Gamma积分得
$$ \widehat{e^{-|x|}}(\xi) = \frac{2^n \pi^{(n-1)/2} \, \Gamma\big(\frac{n+1}{2}\big)}{(1 + 4\pi^2 |\xi|^2)^{(n+1)/2}} . $$ {#eq:ftr-exp-rn}
当$n = 1$时，结果是$\frac{2}{1 + 4\pi^2 \xi^2}$。在$\xi = 0$处为$2$，对$n = 1, 2, 3$分别为$2\pi$和$8\pi$，即$e^{-|x|}$的积分；当$n = 3$时，积分为$4\pi \int_0^\infty r^2 e^{-r} \, dr = 8\pi$。
:::

第二个变换是单位球$B$的变换。它需要贝塞尔函数$J_\nu(z) = \sum_{k \ge 0} \frac{(-1)^k (z/2)^{2k + \nu}}{k! \, \Gamma(k + \nu + 1)}$（$\nu > -1$，$z > 0$）。$B$的指示函数是径向的，所以它的变换也是径向的（@prop:ftr-radial）。当$\xi \ne 0$时，
$$ \widehat{\mathbf{1}_B}(\xi) = |\xi|^{-n/2} J_{n/2}(2\pi |\xi|) . $$ {#eq:ftr-ball}
我们不加证明地给出这一点。Stein与Weiss在[@steinweiss1971，第IV章]中由一般径向函数的变换推导出它；这里用到的关于$J_\nu$的事实见[@watson1922]和[@olver2026，第10章]。

有两个检验很容易。当$n = 1$时，$J_{1/2}(z) = \sqrt{2/(\pi z)} \sin z$，由@eq:ftr-ball得$\frac{\sin 2\pi \xi}{\pi \xi}$，这由@prop:ftr-rules的第3部分可知是$\mathbf{1}_{[-1, 1]}$的变换。当$\xi \to 0$时，级数的第一项给出$\frac{\pi^{n/2}}{\Gamma(n/2 + 1)}$，即$B$的体积。

对于圆盘（$n = 2$），在$(\rho, 0)$处的变换为$\int_{-1}^{1} 2\sqrt{1 - x^2} \cos(2\pi \rho x) \, dx$，先沿弦$x_1 = x$积分即得。借助$J_1$的泊松积分[@olver2026，第10.9节]，它化为$\frac{J_1(2\pi\rho)}{\rho}$；Go程序在$25$个点上检验了两者一致。@fig:ftr-ball画出了这个变换。它的第一个零点在$\rho = \frac{j_{1,1}}{2\pi} = 0.6098$，其中$j_{1,1} = 3.8317060$是$J_1$的第一个正零点。它的最小值是$-0.4156$，在$\rho = 0.817$附近。

大参数下的形式$J_\nu(z) \approx \sqrt{2/(\pi z)} \cos(z - \frac{\nu\pi}{2} - \frac{\pi}{4})$[@olver2026，第10.17节]给出包络$\frac{1}{\pi} |\xi|^{-(n+1)/2}$。球的变换在任何维数下都不可积，因为@thm:ftr-inversion的第2部分要求不连续函数的变换可积。

::: figure fig:ftr-ball {fig=n8-ftr-ball width=0.95}
(a) 单位圆盘（实线）的变换$\frac{J_1(2\pi\rho)}{\rho}$，在$0$处的值为$\pi$，零点在$0.6098$和$1.1166$，包络$\pm \frac{1}{\pi} \rho^{-3/2}$（虚线）。(b) $e^{-|x|}$的变换@eq:ftr-exp-rn，已除以其在$0$、$(1 + 4\pi^2 \rho^2)^{-(n+1)/2}$处的值，$n = 1$为实线、$2$为虚线、$3$为点线。
:::

::: check chk:ftr-table
1. 利用柯西行和@prop:ftr-rules的第3部分，求当$a > 0$时$\frac{1}{a^2 + x^2}$的变换。
2. 利用三角形函数计算$\int_{-\infty}^{\infty} \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2 \cos \pi \xi \, d\xi$。
3. 利用@eq:ftr-ball和$J_{3/2}$的级数，求$\mathbb{R}^3$中单位球的体积。
:::
