---
title: 斯蒂尔-刘维尔问题
---

一根在张力为$T$、单位长度密度为$\rho(t)$的弦，其运动由波动方程$\rho \, u_{\tau\tau} = T u_{tt}$描述，其中$\tau$表示时间，$t$表示位置。一种模式是保持形状的运动$u = y(t) \cos(\omega \tau)$。它给出$-T y'' = \omega^2 \rho \, y$，因此$y$满足$-y'' = \lambda w y$，且具有$w = \rho / T$和$\lambda = \omega^2$。一根导热系数为$k(t)$、单位长度热容为$c(t)$的杆，其温度模式同样满足$-(k y')' = \lambda c \, y$。两者都是同一类方程的实例。

## 方程及条件

::: definition def:strm-problem (斯图姆-刘维尔问题)
设$p$、$q$和$w$是定义在$[a, b]$上的实值函数。一个**Sturm-Liouville问题**是特征值问题。
$$ -(p y')' + q y = \lambda w y \quad \text{on } [a, b] , $$ {#eq:strm-equation}
$$ \cos\alpha \; y(a) - \sin\alpha \; p(a) y'(a) = 0 , \qquad \cos\beta \; y(b) - \sin\beta \; p(b) y'(b) = 0 , $$ {#eq:strm-conditions}
利用$0 \le \alpha < \pi$和$0 < \beta \le \pi$。当问题有解$y \ne 0$时，数$\lambda$是一个特征值，对应的特征函数为$\lambda$。
:::

::: lean def:strm-problem
:::

我们记$L y = -(p y')' + q y$，因此方程为$L y = \lambda w y$。函数$p$是刚度，$q$是回复力，$w$是重量，即弦的密度。取$p = w = 1$、$q = 0$和$L y = -y''$时，这就是@def:bvp-eigenvalue的问题。条件@eq:strm-conditions是分离条件@eq:bvp-separated，其中$\gamma_a = \gamma_b = 0$，即每端用一个角度表示。分离条件中系数的向量不为零，因此在$[0, \pi)$中恰好有一个$\alpha$使它成为$(\cos\alpha, -\sin\alpha)$的倍数。对于端点$b$，我们在$(0, \pi]$中取角度$\beta$，理由见@sec:strm-oscillation。狄利克雷条件$y(a) = 0$是$\alpha = 0$，而$y(b) = 0$是$\beta = \pi$。诺伊曼条件$y'(a) = 0$和$y'(b) = 0$是$\alpha = \beta = \frac{\pi}{2}$。条件$p(b) y'(b) + c \, y(b) = 0$中$c > 0$，得$\cot\beta = -c$，所以$\beta$落在$(\frac{\pi}{2}, \pi)$中。

::: definition def:strm-regular (常规问题)
一个斯蒂尔姆-刘维尔问题，当$[a, b]$是有界闭区间，$p$在$[a, b]$上属于$C^1$类且满足$p > 0$，并且$q$和$w$在$[a, b]$上连续且满足$w > 0$时，称为**正则斯蒂尔姆-刘维尔问题**。否则称为奇异问题。
:::

::: lean def:strm-regular
:::

一个正规问题没有奇点。以形式$y'' + \frac{p'}{p} y' + \frac{\lambda w - q}{p} y = 0$表示时，系数在$[a, b]$上连续，因此根据@thm:lvar-global，每一个初值问题在整个$[a, b]$上有且仅有一个解，且属于类$C^2$。在本章的其余部分，每个问题都是正规的，除非特别称为奇点问题。

## 每一个方程都有这种形式

方程$y'' + P_1 y' + P_0 y + \lambda R y = 0$在乘以$p = \exp \int P_1 \, dt$后化为形式@eq:strm-equation。由于$p' = P_1 p$，
$$ p y'' + P_1 p \, y' = (p y')' , $$
方程变为 $(p y')' + p P_0 \, y + \lambda p R \, y = 0$。因此 $q = -p P_0$ 和 $w = p R$。因子 $p$ 是第7章中的积分因子，它将方程化为自共轭形式 @eq:bvp-self-adjoint。当 $R > 0$ 在 $[a, b]$ 上成立时，问题为正规问题。

第六章中的两个方程显示了奇点问题。贝塞尔方程$x^2 y'' + x y' + (\lambda x^2 - \nu^2) y = 0$除以$x$得到
$$ (x y')' - \frac{\nu^2}{x} y + \lambda x y = 0 , $$
其中$p = x$，$q = \nu^2 / x$和$w = x$。在满足$0 < c$的区间$[c, d]$上，它是正则的。在$[0, 1]$上它是奇异的，因为$p(0) = 0$且$q$无界。勒让德方程$\big( (1 - x^2) y' \big)' + \lambda y = 0$在$[-1, 1]$上有$p = 1 - x^2$，它在两端都为零。这样的问题需要另一类条件。@sec:frob-legendre发现只有勒让德多项式在两端保持有界，因此有界特征函数是$P_n$，特征值为$\lambda = n(n + 1)$。@exr:strm-forms把另外三个类似的方程化为形式@eq:strm-equation。

## 一根密度可变的弦

::: example ex:strm-euler (一根一端较重的绳子)
设$w(t) = 1/(1 + t)^2$在$[0, 1]$上，满足$y(0) = y(1) = 0$。方程$-y'' = \lambda w y$是$(1 + t)^2 y'' + \lambda y = 0$，是一个关于$s = 1 + t$的欧拉方程，如第5章所述。试函数$y = s^r$得$r(r - 1) + \lambda = 0$，因此$r = \frac12 \pm \sqrt{\frac14 - \lambda}$。

对于$\lambda < \frac14$，解为$c_1 s^{r_1} + c_2 s^{r_2}$，具有两个实指数$r_1 \ne r_2$。在$s = 1$和$s = 2$处的条件给出$c_1 + c_2 = 0$和$c_1 (2^{r_1} - 2^{r_2}) = 0$，因此$y = 0$。对于$\lambda = \frac14$，解为$\sqrt{s} \, (c_1 + c_2 \ln s)$，再次只有$y = 0$满足两个条件。对于$\lambda > \frac14$，设$\mu = \sqrt{\lambda - \frac14}$。解为$\sqrt{s} \, \big( c_1 \cos(\mu \ln s) + c_2 \sin(\mu \ln s) \big)$，且$y(0) = 0$给出$c_1 = 0$。然后$y(1) = c_2 \sqrt{2} \sin(\mu \ln 2) = 0$需要$\mu \ln 2 = k\pi$。所以特征值和特征函数为
$$ \lambda_k = \frac14 + \Big( \frac{k\pi}{\ln 2} \Big)^2 , \qquad y_k(t) = \sqrt{1 + t} \, \sin\Big( \frac{k\pi \ln(1 + t)}{\ln 2} \Big) , \qquad k \ge 1 . $$ {#eq:strm-euler}
前四个特征值是 $20.79$、$82.42$、$185.13$ 和 $328.93$。函数 $y_k$ 在 $(0, 1)$ 内的零点是满足 $\ln(1 + t) = \frac{j}{k} \ln 2$ 的点，即 $t = 2^{j/k} - 1$ 对于 $j = 1, \dots, k - 1$。
:::

@fig:strm-opening展示了四种模式。密度从左端的$1$降至右端的$\frac14$，且这些模式的零点位于$\frac{j}{k}$零点的左侧，而$\sin k\pi t$的零点在右侧。特征值介于密度为$1$和$\frac14$的均匀弦之间的特征值之间：$k^2 \pi^2 < \lambda_k < 4 k^2 \pi^2$。@sec:strm-rayleigh解释了为何对于介于$\frac14$与$1$之间的任意密度，此类界限均成立。

这个例子具有本章一般性证明的三个特征。特征值是实数，且构成一个递增序列，趋向于无穷大。第$k$个特征函数在区间内有$k - 1$个零点。而$\lambda_k$的增长趋势类似于$k^2$：其中$\lambda_k / k^2 \to \pi^2 / (\ln 2)^2$，其中$\ln 2 = \int_0^1 \sqrt{w / p} \, dt$。

::: check chk:strm-problems
1. 将$y'' + 2 y' + \lambda y = 0$化为斯图姆-刘维尔形式。
2. 求在条件$y'(a) = 0$和$y(b) = 0$下的角度$\alpha$和$\beta$。
3. 问题$-(t y')' = \lambda y$在$[0, 1]$上是正规的吗？在$[1, 2]$上呢？
:::
