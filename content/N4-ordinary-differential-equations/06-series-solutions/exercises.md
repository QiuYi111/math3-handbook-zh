---
title: 练习
---

::: exercise exr:frob-airy-recurrence {level=1}
1. 证明@eq:frob-airy-series的$y_1$和$y_2$项的级数系数是
$$ a_{3m} = \frac{1}{2 \cdot 3 \cdot 5 \cdot 6 \cdots (3m - 1)(3m)} , \qquad a_{3m+1} = \frac{1}{3 \cdot 4 \cdot 6 \cdot 7 \cdots (3m)(3m + 1)} , $$
且所有其他系数都是 $0$。
2. 用比值法证明，两个级数对所有 $t$ 都收敛。
3. 由罗德里格公式$t = 1$计算$6$和$\mathrm{Ai} = c_1 y_1 - c_2 y_2$，并与$\mathrm{Ai}(1) = 0.135292$中的表对比。
:::

::: exercise exr:frob-rodrigues-small {level=1}
1. 由$P_2$证明$P_3$，并证明@eq:frob-rodrigues的首项系数是@sec:frob-legendre。
2. 由@eq:frob-rodrigues可得$P_n(-t) = (-1)^n P_n(t)$，且$P_n$的首项系数为$\frac{(2n)!}{2^n (n!)^2}$。
:::

::: exercise exr:frob-indicial-three {level=1}
找出$\mathbb{R}$中的奇点，证明它们是正规奇点，并求出每个奇点处的指数。

1. 超几何方程 $t(1 - t) y'' + \big( c - (a + b + 1) t \big) y' - ab \, y = 0$，其中包含实常数 $a$、$b$、$c$。
2. 不求解方程，利用$t y'' + (1 - t) y' + \lambda y = 0$求给定点处幂级数解的收敛半径的下界。
:::

::: exercise exr:frob-radius {level=1}
不求解方程，从@thm:frob-analytic找出在给定点处幂级数解的收敛半径的下界。

1. 在$(4 - t^2) y'' + t y = 0$，以及在$0$，和在$1$。
2. $(1 + t^3) y'' + y = 0$在$0$。
3. $e^t y'' + y = 0$在$0$。
:::

::: exercise exr:frob-bessel-half {level=1}
1. 证明@prop:frob-bessel-half中$J_{-1/2}$的公式。
2. 证明@eq:frob-bessel-three-term的正零点恰好是$J_{3/2}(x) = \sqrt{\frac{2}{\pi x}} \big( \frac{\sin x}{x} - \cos x \big)$的正解。
3. 证明$J_{3/2}$的正零点是$\tan x = x$的正解。
:::

::: exercise exr:frob-bessel-recurrence {level=2}
1. 用$J_0$和$J_1$表示$J_0''$，用$J_0$和$J_1$表示$J_3$。
2. 证明 $\int x^3 J_0(x) \, dx = x^3 J_1(x) - 2x^2 J_2(x) + C$。
:::

::: exercise exr:frob-hermite-recurrence {level=2}
设 $H_n(t) = (-1)^n e^{t^2} \frac{d^n}{dt^n} e^{-t^2}$ 对于 $n \ge 0$。

1. 证明$H_{n+1} = 2t H_n - H_n'$，并得出$H_n$是一个次数为$n$、首项系数为$2^n$的多项式。
2. 对$\frac{d}{dt} e^{-t^2} = -2t e^{-t^2}$求导$n$次，证明$H_{n+1} = 2t H_n - 2n H_{n-1}$对$n \ge 1$成立。得出$H_n' = 2n H_{n-1}$。
3. 证明$H_n$满足 Hermite 方程@eq:frob-hermite，且以$\mu = n$为参数，因此该$H_n$是@sec:frob-hermite-airy阶的 Hermite 多项式。
:::

::: exercise exr:frob-irregular {level=2}
再考虑方程 $t^2 y'' + (3t - 1) y' + y = 0$ 的 @ex:frob-singular-kinds，它在 $0$ 处有一个奇点。

1. 证明$y_1(t) = t^{-1} e^{-1/t}$在$(0, \infty)$上是解，并且$y_1(t)/t^r \to 0$等于$t \to 0^+$对每一个实数$r$成立。
2. 求出第二个解 $y_2$，以 @prop:lvar-reduction 和 $t_0 = 1$ 为积分形式。
3. 证明当$t \to 0^+$趋近于无穷大时，$y_2(t)$趋于一个非零极限。
:::

::: exercise exr:frob-legendre-second {level=2}
对于$\lambda = 2$，即$n = 1$，勒让德方程的解为$P_1 = t$。由@eq:frob-legendre-recurrence中的$a_0 = 1$求出偶数级数解，将其化为闭合形式，并与@ex:lvar-legendre-q中的$Q_1$比较。
:::

::: exercise exr:frob-analytic-direct {level=2}
设$A$为常数$n \times n$矩阵。

1. 证明@eq:frob-system-recurrence可得$\mathbf{x}_k = A^k \mathbf{x}_0 / k!$。
2. 计算$M = \lVert A \rVert$时的@thm:frob-analytic：用浮点数对$r > 0$求和，并用$r \to \infty$或你自己的$\lVert \mathbf{x}(t) \rVert \le C(|t|)$版本计算。在$\lVert e^{tA} \mathbf{x}_0 \rVert \le e^{\lVert A \rVert |t|} \lVert \mathbf{x}_0 \rVert$处，级数会损失多少位有效数字？
:::

::: exercise exr:frob-j0-compute {level=2 compute=true}
1. 计算 $J_0(x)$ 在 $x = 1, 5, 10, 20$ 中，通过浮点数求和 @eq:frob-bessel-series，以及通过 `BesselJ` 或你自己的 @alg:frob-bessel 版本。在 $x = 20$ 处级数丢失了多少位数字？
2. 用二分法求$J_0$的前三个正零点，精确到$10$位数字，并与@sec:frob-bessel-zeros表中的数值以及近似值$(k - \frac14)\pi$进行比较。
:::

::: exercise exr:frob-lean {level=2 lean=true}
在Lean中证明$P_2(t) = \frac12 (3t^2 - 1)$对所有实数$t$都是Legendre方程$(1 - t^2) y'' - 2t y' + 6 y = 0$的解，其导数表示为`deriv`。
:::

::: lean exr:frob-lean
:::

::: exercise exr:frob-legendre-norm {level=3}
证明$u = (t^2 - 1)^n$对$n \ge 1$成立。

1. 分部积分$u^{(k)}(\pm 1) = 0$次，证明$0 \le k < n$。
2. 分部积分$n$次，证明$\int_{-1}^1 \big( u^{(n)} \big)^2 \, dt = (2n)! \int_{-1}^1 (1 - t^2)^n \, dt$。
3. 设 $I_n = \int_{-1}^1 (1 - t^2)^n \, dt$。证明 $I_n = \frac{2n}{2n + 1} I_{n-1}$，并得出 $I_n = \frac{2^{2n+1} (n!)^2}{(2n + 1)!}$，且可知 @eq:frob-legendre-norm 成立。
:::

::: exercise exr:frob-generating {level=3}
设$x > 0$。

1. 对@eq:frob-generating关于$z$求导，并对整数$\nu$推导出@eq:frob-bessel-three-term中的第一个关系式。
2. 将$z = e^{i\theta}$代入@eq:frob-generating，并证明贝塞尔积分
$$ J_n(x) = \frac{1}{\pi} \int_0^{\pi} \cos(n\theta - x \sin\theta) \, d\theta , \qquad n \ge 0 . $$
利用界$|J_n(x)| \le \frac{(x/2)^n}{n!} e^{x^2/4}$，说明求和与积分可以交换。
3. 推出对所有$n$和$x$，$|J_n(x)| \le 1$成立。
:::

::: exercise exr:frob-bessel-y0 {level=3}
1. 将$y_2 = J_0(x) \ln x + \sum_{k \ge 1} b_k x^k$代入$0$阶的贝塞尔方程。证明：当$k$为奇数时$b_k = 0$成立；$b_2 = \frac14$和$b_4 = -\frac{3}{128}$成立；并且
$$ b_{2m} = \frac{(-1)^{m+1} H_m}{4^m (m!)^2} , \qquad H_m = 1 + \frac12 + \cdots + \frac1m . $$
2. 证明$Y_0 = \frac{2}{\pi} \big( y_2 + (\gamma - \ln 2) J_0 \big)$，其中$Y_0$如@eq:frob-y0所定义。
:::

::: exercise exr:frob-hermite-orthogonal {level=3}
1. 将埃尔米特方程写成把$\mu = n$替换为$\big( e^{-t^2} H_n' \big)' + 2n e^{-t^2} H_n = 0$的形式，并证明当$m \ne n$时$\int_{-\infty}^{\infty} H_m H_n e^{-t^2} \, dt = 0$成立。
2. 使用公式@exr:frob-hermite-recurrence及分部积分法，证明$\int_{-\infty}^{\infty} H_n^2 e^{-t^2} \, dt = 2^n n! \sqrt{\pi}$。
:::

::: exercise exr:frob-frobenius-paper {level=4 source=frobenius1873}
@frobenius1873将$r$视为变量。对于重根，他像@sec:frob-method末尾那样，将$Y(t, r)$对$r$求导。对于相差正整数$N$的根，他先乘上一个在较小根处为零的因子，从而消去分母$F(r + k)$。

1. 对于$0$阶的贝塞尔方程，证明当$a_0 = 1$时，递推关系给出：当$k$为奇数时$a_{2m}(r) = (-1)^m \prod_{j=1}^m (r + 2j)^{-2}$和$a_k(r) = 0$成立。计算$a_{2m}'(0)$，并与@exr:frob-bessel-y0中的$b_{2m}$比较。
2. 对于@ex:frob-log-needed的方程$t^2 y'' - t y = 0$，设$a_k(r)$由@eq:frob-frobenius-recurrence在$a_0 = 1$时得到，并设$Z(t, r) = r \, Y(t, r)$。证明$t^2 Z_{tt} - t Z = r^2 (r - 1) t^r$、$Z(t, 0) = y_1(t)$和$\frac{\partial Z}{\partial r}(t, 0) = y_1(t) \ln t + 1 - t - \frac54 t^2 + \cdots$。验证该解如例中所示具有$c = 1$。
:::

::: exercise exr:frob-watson-paper {level=4 source=watson1922}
贝塞尔在开普勒行星运动问题中遇到了函数$J_n$[@watson1922, 第17.2节]。偏心率为$0 < e < 1$的椭圆轨道上的行星，其近点角为$E$，平近点角为$M$，平近点角随时间成比例增长，二者由开普勒方程$M = E - e \sin E$联系。

1. 证明$E$是$M$的增函数，具有$E(M + 2\pi) = E(M) + 2\pi$、$E(-M) = -E(M)$、$E(0) = 0$和$E(\pi) = \pi$。
2. 函数$E - M = e \sin E$是奇函数，关于$M$的周期为$2\pi$。利用分部积分和@exr:frob-generating的贝塞尔积分，证明其傅里叶正弦系数为$\frac{2}{n} J_n(ne)$，因此
$$ E = M + \sum_{n \ge 1} \frac{2}{n} J_n(ne) \sin(nM) . $$
3. 数值检验$e = \frac12$和$M = 1$，其中$E = 1.49870$。
:::
