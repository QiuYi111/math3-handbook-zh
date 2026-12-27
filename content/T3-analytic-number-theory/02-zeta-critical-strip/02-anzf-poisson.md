---
title: 用于 theta 函数的泊松公式
---

和 $\theta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t}$在大 $t$时很容易计算。在 $t = 4$处，三项得到 $1.0000070$。在 $t = \frac14$处需要九项，我们得到 $\theta(\frac14) = 1 + 2 (0.4559381 + 0.0432139 + 0.0008514 + 0.0000035) = 2.000014$。这等于两倍的 $\theta(4)$。N5 在证明函数方程（@prop:gz-theta）时使用了关系式 $\theta(\frac1t) = \sqrt t \, \theta(t)$，并将证明留给了傅里叶分析。这里则来自泊松的一个通用公式，第四章再次使用了它。

## 一个位移的和

设$f$是定义在$\mathbb{R}$上的函数，且在远离$0$的地方取值很小。将该函数的所有整数平移相加：$F(x) = \sum_{n \in \mathbb{Z}} f(n + x)$。这个和具有周期$1$，因此我们可以尝试将其表示为波形$e(nx)$的线性组合。这些波形前的系数是什么？@fig:anzf-poisson给出了一个$f(x) = e^{-4\pi x^2}$的例子。常数项以及频率为$n = \pm 1$和$n = \pm 2$的波形已使和的误差控制在$0.001$以内。

::: figure fig:anzf-poisson {fig=t3-anzf-poisson width=0.95}
左边：$f(n + x)$的$f(x) = e^{-4\pi x^2}$（细线）及其和$F(x)$（粗线）。右边：$F(x)$（粗线）及其傅里叶和：$1$项（点线）、$2$项（虚线）和$3$项（细线）。其中波形$n$和$-n$计为一项。最大的间隔是$0.5000$、$0.0441$和$0.0009$。
:::

对于可积函数$f$，记$\hat f(\xi) = \int_{-\infty}^{\infty} f(x) \, e(-\xi x) \, dx$。对于周期为$1$的连续函数$G$，数$c_k = \int_0^1 G(x) \, e(-kx) \, dx$是它的傅里叶系数。如果这些系数较小，它们就决定了$G$。

::: lemma lem:anzf-fourier-sum (系数可求和的函数)
设$G$在$\mathbb{R}$上连续且周期为$1$，其傅里叶系数满足$\sum_k |c_k| < \infty$。则$G(x) = \sum_{k \in \mathbb{Z}} c_k \, e(kx)$对任意实数$x$成立。
:::

::: proof
由M判别法@prop:nsp-m-test，该级数一致收敛，其和函数具有周期$1$。由@prop:nsp-integral-limit可知，可将其逐项积分关于$e(-kx)$，因此其傅里叶系数为$c_k$。令$H$等于$G$减去该和。则$H$的所有傅里叶系数均为$0$，且对每个有限和$P(x) = \sum a_k e(kx)$有$\int_0^1 H \overline{P} = 0$。

设 $\varepsilon > 0$。由 @cor:sw-trigonometric，结合 $\theta = 2\pi x$，存在这样的 $P$，在处处满足 $|H - P| < \varepsilon$。因此，对每个 $\varepsilon$有 $\int_0^1 |H|^2 = \int_0^1 H (\overline{H} - \overline{P}) \le \varepsilon \max |H|$，且 $\int_0^1 |H|^2 = 0$。由于 $H$连续，故有 $H = 0$。
:::

## 公式

::: theorem thm:anzf-poisson (泊松公式)
设$f \colon \mathbb{R} \to \mathbb{C}$属于类$C^2$，且设$C$为常数，使得$|f(x)|$、$|f'(x)|$和$|f''(x)|$对所有$x$均不超过$\frac{C}{1 + x^2}$。则对任意实数$x$
$$ \sum_{n \in \mathbb{Z}} f(n + x) = \sum_{n \in \mathbb{Z}} \hat f(n) \, e(nx) , $$ {#eq:anzf-poisson}
且两个级数都绝对收敛。特别地 $\sum_n f(n) = \sum_n \hat f(n)$。
:::

::: proof
*第一步：位移之和。* 设 $F(x) = \sum_n f(n + x)$。设 $A \ge 1$ 和 $|x| \le A$。对于 $|n| \ge 2A$，有 $|n + x| \ge \frac{|n|}{2}$，所以 $f(n + x)$、$f'(n + x)$ 和 $f''(n + x)$ 的绝对值至多为 $\frac{4C}{4 + n^2}$。由M判别法，三个级数 $\sum f(n + x)$、$\sum f'(n + x)$ 和 $\sum f''(n + x)$ 在 $[-A, A]$ 上一致且绝对收敛。因此，前两个级数的部分和在 $C^1[-A, A]$ 中构成柯西序列。由@prop:nsp-derivative-limit两次使用，$F$ 属于类 $C^2$，其导数即为另外两个级数。这里 $A$ 是任意的，而 $F$ 具有周期 $1$。

*第二步：它的系数。* $F$的级数在 $[0, 1]$上一致收敛，因此由 @prop:nsp-integral-limit
$$ \int_0^1 F(x) \, e(-kx) \, dx = \sum_{n \in \mathbb{Z}} \int_0^1 f(n + x) \, e(-kx) \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n + 1} f(u) \, e(-ku) \, du = \hat f(k) . $$
这里 $u = n + x$。

*第3步：它们都很小。* 设 $k \neq 0$。在 $[0, 1]$ 上分部积分两次。边界项消失，因为 $F$、$F'$ 和 $e(-kx)$ 周期为 $1$。所以 $(2\pi i k)^2 \hat f(k) = \int_0^1 F''(x) \, e(-kx) \, dx$，且 $|\hat f(k)| \le \frac{\max |F''|}{4\pi^2 k^2}$。这些数的和是有限的，而 @lem:anzf-fourier-sum 给出了该公式。
:::

::: example ex:anzf-poisson-coth (慢速求和变得迅速)
取 $f(x) = \frac{1}{1 + x^2}$。这里 $|f'(x)| = \frac{2|x|}{(1 + x^2)^2} \le \frac{1}{1 + x^2}$，且 $|f''(x)| = \frac{|6x^2 - 2|}{(1 + x^2)^3} \le \frac{6}{1 + x^2}$，所以该定理适用。N5，第6.5节得到 $\int_{-\infty}^\infty \frac{e^{iax}}{1 + x^2} \, dx = \pi e^{-|a|}$。因此 $\hat f(n) = \pi e^{-2\pi|n|}$，且
$$ \sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2} = \pi \sum_{n \in \mathbb{Z}} e^{-2\pi|n|} = \pi \, \frac{1 + e^{-2\pi}}{1 - e^{-2\pi}} = 3.1533480\ldots $$
左边，含有$|n| > 1000$的项仍加$0.002$。右边，含有$|n| \le 2$的项给出所有打印的数字。
:::

## θ函数

::: corollary cor:anzf-theta-shift (带偏移的西塔)
对每一个$t > 0$和每一个实数$a$，
$$ \sum_{n \in \mathbb{Z}} e^{-\pi (n + a)^2 t} = \frac{1}{\sqrt t} \sum_{n \in \mathbb{Z}} e^{-\pi n^2/t} \, e(na) , $$ {#eq:anzf-theta-shift}
$$ \sum_{n \in \mathbb{Z}} (n + a) \, e^{-\pi (n + a)^2 t} = \frac{-i}{t \sqrt t} \sum_{n \in \mathbb{Z}} n \, e^{-\pi n^2/t} \, e(na) . $$ {#eq:anzf-theta-shift-odd}
对于$a = 0$，第一个公式是$\theta(\frac1t) = \sqrt t \, \theta(t)$。
:::

::: proof
设$f(x) = e^{-\pi t x^2}$。该函数及其前两阶导数是多项式乘以$e^{-\pi t x^2}$，所以该定理适用。令$u = \sqrt{\pi t} \, x$。则@prop:res-gaussian-fourier在$\frac{2\pi\xi}{\sqrt{\pi t}}$处给出$\hat f(\xi) = \frac{1}{\sqrt{\pi t}} \cdot \sqrt\pi \, e^{-\pi \xi^2/t} = \frac{1}{\sqrt t} \, e^{-\pi \xi^2/t}$。这就是第一个公式，其中$x = a$。由上述证明的第一步，其左边可在$a$中逐项求导。右边各项的导数为$O_t(|n| \, e^{-\pi n^2/t})$，所以右边也可求导。左边每一项的导数是$-2\pi t (n + a) \, e^{-\pi (n + a)^2 t}$，而右边每一项含有因子$2\pi i n$。除以$-2\pi t$得到第二个公式。
:::

::: example ex:anzf-theta-small (Theta 接近 0)
在$t = 0.01$处，$\theta(t)$中满足$|n| \le 26$的项仍留下大于$10^{-10}$的误差。由推论，$\theta(0.01) = 10 \, (1 + 2e^{-100\pi} + \cdots)$。第二项是$20 e^{-100\pi} < 10^{-135}$。所以$\theta(0.01)$是$10$，误差小于$10^{-134}$。
:::

::: pitfall pit:anzf-poisson-hypotheses (该公式需要光滑函数)
该公式在$f$发生跃变时会失效。将$f(x) = e^{-\pi x^2}$在$x = 0$处的值从$1$改为$5$。积分$\hat f(n)$保持不变，但@eq:anzf-poisson在$x = 0$处的左边增加了$4$。
:::

::: check chk:anzf-poisson
1. 利用推论求$\theta(\frac19)$，精确到小数点后四位。
2. 设$f$满足定理的条件，且设$c > 0$。公式对$\sum_n f(cn)$说明了什么？
3. @eq:anzf-theta-shift-odd左边对于$a = 0$是什么？为什么右边是相同的数值？
:::
