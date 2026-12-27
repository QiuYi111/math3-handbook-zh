---
title: 路径积分
---

沿曲线对函数的积分，将每个函数值$f(z)$乘以曲线上的一小段步长$dz$，然后相加。本节定义该积分，将其与N2的线积分联系起来，并证明本章大多数证明所使用的估计式。

## 定义

::: definition def:cint-contour-integral (路径积分)
设$\gamma \colon [a, b] \to \mathbb{C}$为分段光滑曲线，设$f$为其迹$\gamma^*$上的连续复函数。$f$沿$\gamma$的**路径积分**为
$$ \int_\gamma f(z) \, dz = \int_a^b f(\gamma(t)) \, \gamma'(t) \, dt . $$ {#eq:cint-contour-integral}
复函数$g = g_1 + i g_2$在$[a, b]$上的积分是$\int_a^b g = \int_a^b g_1 + i \int_a^b g_2$。如果$\gamma$只在各段$[t_{j-1}, t_j]$上光滑，则右端是各段上积分之和。当$\gamma$为闭曲线时，我们也写作$\oint_\gamma f(z) \, dz$。
:::

::: lean def:cint-contour-integral
:::

被积函数在每一段上都连续，因此积分存在。复函数在区间上的微积分基本定理成立，适用于两部分。

记$f = u + iv$和$\gamma = x + iy$。则$f(\gamma) \gamma' = (u x' - v y') + i (v x' + u y')$，因而
$$ \int_\gamma f(z) \, dz = \int_\gamma (u \, dx - v \, dy) + i \int_\gamma (v \, dx + u \, dy) . $$ {#eq:cint-real-parts}
右边的两个积分是向量场$(u, -v)$和$(v, u)$（@def:line-integral-vector）的线积分。规则$dz = dx + i \, dy$是记忆这个公式的办法。

::: proposition prop:cint-reparametrization (路径积分的法则)
设$\gamma$、$\gamma_1$和$\gamma_2$为分段光滑曲线，设$f$和$g$在其轨迹上连续。

1. 积分是线性的：$\int_\gamma (\alpha f + \beta g) \, dz = \alpha \int_\gamma f \, dz + \beta \int_\gamma g \, dz$对于$\alpha, \beta \in \mathbb{C}$。
2. 重参数化不会改变积分。
3. 反向曲线改变符号：$\int_{-\gamma} f \, dz = -\int_\gamma f \, dz$。
4. 如果$\gamma_1$结束于$\gamma_2$开始之处，则$\int_{\gamma_1 + \gamma_2} f \, dz = \int_{\gamma_1} f \, dz + \int_{\gamma_2} f \, dz$。
:::

::: proof
第一部分成立，因为对$[a, b]$的积分是线性的。第二和第三部分由@eq:cint-real-parts和@thm:line-integral-reparametrization得出，或直接由代换$t = \varphi(s)$得到，其中第三部分使用$\varphi(s) = a + b - s$。第四部分成立，因为连接曲线在第一个区间上是$\gamma_1$，在下一个区间上是$\gamma_2$的平移。
:::

::: lean prop:cint-reparametrization
:::

## 圆上的幂

::: proposition prop:cint-circle-powers (幂函数在圆上的积分)
设 $c \in \mathbb{C}$、$r > 0$ 和 $n \in \mathbb{Z}$。则
$$ \oint_{C(c, r)} (z - c)^n \, dz = \begin{cases} 2\pi i , & n = -1 , \\ 0 , & n \ne -1 . \end{cases} $$ {#eq:cint-circle-powers}
:::

::: proof
在圆$z = c + r e^{it}$上，所以$(z - c)^n = r^n e^{int}$和$dz = i r e^{it} \, dt$。这个积分是
$$ i r^{n+1} \int_0^{2\pi} e^{i(n+1)t} \, dt = i r^{n+1} \int_0^{2\pi} \big( \cos (n+1)t + i \sin (n+1)t \big) \, dt . $$
对于$n = -1$，被积函数是$1$，积分是$2\pi i$。对于$n \ne -1$，余弦和正弦的$(n+1)t$经过了$|n+1|$个完整周期，两个积分都是$0$。
:::

::: lean prop:cint-circle-powers
:::

该值与半径无关。@fig:cint-circle-powers展示了结果，以及从$c + r$到$c + r e^{it}$的弧段上的积分，作为一点以$t$运动的情形。

::: figure fig:cint-circle-powers {fig=n5-cint-circle-powers width=0.85}
（a）$z^n$在单位圆上对$n = -3, \dots, 3$的积分。每个积分的实部为$0$，虚部在$n = -1$时为$2\pi \approx 6.283$，否则为$0$。（b）$z^n$沿从$1$到$e^{it}$的单位圆弧的积分，其中$t$从$0$取到$2\pi$。当$n = 0, 1, 2$时，积分为$(e^{i(n+1)t} - 1)/(n + 1)$，它绕半径为$1/(n+1)$的圆转了$n + 1$圈，并在$0$处结束。当$n = -1$时，积分为$it$，并在$2\pi i$处结束。
:::

::: example ex:cint-path-dependence (一条闭合曲线，其积分不为零)
设 $f(z) = \bar z$。在单位圆上 $\bar z = e^{-it}$，因此 $\oint_{C(0,1)} \bar z \, dz = \int_0^{2\pi} e^{-it} \, i e^{it} \, dt = 2\pi i$。这条闭合曲线的积分不为零，尽管 $\bar z$ 在每处都连续。
:::

函数$\bar z$没有复导数（@prop:hol-conjugate-nowhere），本章的定理表明这就是原因。

## 按长度估算

::: lemma lem:cint-modulus-integral (一个积分的模)
设$g \colon [a, b] \to \mathbb{C}$为分段连续的，则$\big| \int_a^b g(t) \, dt \big| \le \int_a^b |g(t)| \, dt$。
:::

::: proof
设 $I = \int_a^b g$。若 $I = 0$，则无需证明。否则设 $w = |I| / I$，一个具有 $|w| = 1$ 的数。则
$$ |I| = w I = \int_a^b w g(t) \, dt = \int_a^b \operatorname{Re} \big( w g(t) \big) \, dt \le \int_a^b |w g(t)| \, dt = \int_a^b |g(t)| \, dt . $$
第三步成立，因为$wI$是实数，所以积分的虚部为$0$。
:::

::: lean lem:cint-modulus-integral
:::

::: theorem thm:cint-estimate (长度估算)
设$\gamma$为分段光滑曲线，设$f$在$\gamma^*$上连续，且对所有$z \in \gamma^*$有$|f(z)| \le M$。则
$$ \Big| \int_\gamma f(z) \, dz \Big| \le M \, L(\gamma) . $$ {#eq:cint-estimate}
:::

::: proof
在每一块上用@lem:cint-modulus-integral。
$$ \Big| \int_\gamma f(z) \, dz \Big| \le \int_a^b |f(\gamma(t))| \, |\gamma'(t)| \, dt \le M \int_a^b |\gamma'(t)| \, dt = M \, L(\gamma) . $$
:::

::: lean thm:cint-estimate
:::

我们称@eq:cint-estimate为**长度估计**。$M$的最佳选择是$|f|$在紧集$\gamma^*$上的最大值，由@thm:mcont-extreme-value可知该最大值存在。

::: example ex:cint-estimate (一个大圆)
设 $R > 1$。在圆 $|z| = R$ 上有 $|z^2 + 1| \ge |z|^2 - 1 = R^2 - 1$。因此
$$ \Big| \oint_{C(0, R)} \frac{dz}{z^2 + 1} \Big| \le \frac{2\pi R}{R^2 - 1} \to 0 \qquad (R \to \infty) . $$
@sec:cint-homotopy中的变形定理表明，这个积分对所有$R > 1$都相同。趋近于$0$的常数就是$0$，因此对每个$R > 1$，该积分都是$0$。
:::

## 积分下的极限

::: proposition prop:cint-uniform-limit (均匀极限)
设$\gamma$为分段光滑曲线，设$f_n$在$\gamma^*$上为连续函数，且在$\gamma^*$上一致收敛于$f$。则$\int_\gamma f_n \, dz \to \int_\gamma f \, dz$。若函数列$\sum_n g_n$在$\gamma^*$上一致收敛，且各项为连续函数，则$\int_\gamma \sum_n g_n \, dz = \sum_n \int_\gamma g_n \, dz$。
:::

::: proof
极限$f$由@thm:nsp-uniform-limit可知是连续的。设$M_n = \max_{\gamma^*} |f_n - f|$，它趋于$0$。由长度估计得$|\int_\gamma f_n \, dz - \int_\gamma f \, dz| \le M_n L(\gamma) \to 0$。对于级数，把这一结论用到部分和上即可。
:::

::: lean prop:cint-uniform-limit
:::

::: example ex:cint-coefficients (幂级数的系数)
设$f(z) = \sum_{n \ge 0} a_n z^n$的收敛半径为$R$，且$0 < r < R$。级数在圆周$|z| = r$（@thm:cps-cauchy-hadamard）上一致收敛。对于$k \ge 0$，$f(z)/z^{k+1} = \sum_n a_n z^{n - k - 1}$的级数也在该处一致收敛。由@prop:cint-uniform-limit和@prop:cint-circle-powers，仅余项$n = k$存活：
$$ a_k = \frac{1}{2\pi i} \oint_{C(0, r)} \frac{f(z)}{z^{k+1}} \, dz . $$ {#eq:cint-coefficients}
:::

所以，一个幂级数在一个圆上的值决定了它的所有系数。第四章将这一公式从幂级数推广到所有全纯函数。

## 计算圆上的积分

在圆$C(c, r)$上，取$N$个等间距的点$z_k = c + r \omega^k$，其中包含$\omega = e^{2\pi i/N}$和$k = 0, \dots, N - 1$。周期函数$f(c + re^{it}) \, i r e^{it}$在$[0, 2\pi]$上的梯形法则给出
$$ T_N = \frac{2\pi i}{N} \sum_{k=0}^{N-1} f(z_k) (z_k - c) . $$ {#eq:cint-trapezoid}

::: algorithm alg:cint-trapezoid (用梯形法则计算圆周上的轮廓积分)
1. 给定$f$，中心$c$，半径$r$以及点的数量$N$
2. 设 $s = 0$
3. 对于$k = 0, 1, \dots, N - 1$
4. | 集合 $w = r e^{2\pi i k/N}$ 并加上 $f(c + w) \, w$ 到 $s$
5. 返回 $T_N = 2\pi i s / N$
:::

程序逐行执行。

```go file=examples/N5/contour/contour.go region=circle
var s complex128
for k := 0; k < n; k++ {
    w := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(n))
    s += f(c+w) * w
}
return s * complex(0, 2*math.Pi/float64(n))
```

对于$f(z) = (z - c)^m$，和@eq:cint-trapezoid为$\frac{2\pi i}{N} r^{m+1} \sum_k \omega^{k(m+1)}$。当$N$整除$m + 1$时，$\omega^{m+1}$的各次幂之和为$N$，否则为$0$，与第一章单位根的情形相同。设$f(z) = \sum_{m \ge 0} a_m (z - c)^m$在半径为$\rho > r$的圆盘上。精确积分是$0$，而梯形公式给出
$$ T_N = 2\pi i \sum_{j \ge 1} a_{jN - 1} \, r^{jN} . $$ {#eq:cint-trapezoid-error}
若$|a_m| \le K / \rho^m$对所有$m$成立，则误差最多为$2\pi K \rho \, q^N / (1 - q^N)$，且具有$q = r/\rho < 1$。它随$N$呈几何衰减。

对于单位圆上的$f(z) = 1/(z - 2)$，$a_m = -2^{-m-1}$，而@eq:cint-trapezoid-error得出$T_N = -2\pi i / (2^N - 1)$。$N = 10$、$20$和$40$的误差约为$6.1 \cdot 10^{-3}$、$6.0 \cdot 10^{-6}$和$5.7 \cdot 10^{-12}$。@exr:cint-trapezoid-compute要求这样的运行。

::: check chk:cint-contour-integral
1. 根据定义计算 $\int_{[0, 1 + i]} z^2 \, dz$。
2. 用长度估计（取$|e^{w}| = e^{\operatorname{Re} w}$）来估计$\big| \int_{[0, 1 + i]} e^{z^2} \, dz \big|$的上界。
3. 计算 $\oint_{C(1, 2)} \frac{dz}{(z - 1)^3}$ 和 $\oint_{C(1, 2)} \frac{3}{z - 1} \, dz$。
:::
