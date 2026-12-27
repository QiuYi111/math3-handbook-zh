---
title: 从级数到积分
---

设$f$在$\mathbb{R}$上可积，且$L > 0$。在$[-\frac{L}{2}, \frac{L}{2}]$上，$f$的周期为$L$的级数系数为
$$ c_n = \frac{1}{L} \int_{-L/2}^{L/2} f(x) \, e^{-2\pi i n x / L} \, dx , \qquad n \in \mathbb{Z} . $$
当$L = 2\pi$时，这些是@def:fser-fourier-coefficient的系数$\hat f(n)$。对实数$\xi$，记$F_L(\xi) = \int_{-L/2}^{L/2} f(x) e^{-2\pi i x \xi} \, dx$。则$L c_n = F_L(\frac{n}{L})$；形式上，对$|x| < \frac{L}{2}$，级数写为
$$ f(x) = \sum_{n \in \mathbb{Z}} F_L\Big(\frac{n}{L}\Big) \, e^{2\pi i (n/L) x} \, \frac{1}{L} . $$ {#eq:ftr-riemann-sum}

右边是一个步长为$\frac{1}{L}$的黎曼和。当$L \to \infty$时，$F_L$趋于$f(x) e^{-2\pi i x \xi}$在全直线上的积分，而这个和提示了该函数乘以$e^{2\pi i x \xi}$后对所有$\xi$的积分。对$f(x) = e^{-|x|}$，二者都有显式表达。将@ex:ftr-four第2部分的计算中的$[0, \infty)$换成$[0, \frac{L}{2}]$，得到
$$ L c_n = \big( 1 - (-1)^n e^{-L/2} \big) \, \frac{2}{1 + 4\pi^2 \xi^2} , \qquad \xi = \frac{n}{L} , $$
它正是除因子$1 - (-1)^n e^{-L/2}$外@fig:ftr-opening的曲线。傅里叶通过类似的“从和到积分”的过渡得到了这个积分。第5.6节把@eq:ftr-riemann-sum的极限变成一个定理。

::: definition def:ftr-fourier-transform (傅里叶变换)
设$f \in L^1(\mathbb{R}^n)$。$f$的**傅里叶变换**是$\mathbb{R}^n$上的函数
$$ \hat f(\xi) = \int_{\mathbb{R}^n} f(x) \, e^{-2\pi i x \cdot \xi} \, dx , \qquad \xi \in \mathbb{R}^n , $$ {#eq:ftr-transform}
其中 $x \cdot \xi = x_1 \xi_1 + \dots + x_n \xi_n$。
:::

::: lean def:ftr-fourier-transform
:::

对每个$\xi$，该积分绝对收敛，因为$|e^{-2\pi i x \cdot \xi}| = 1$。变量$\xi$是频率，$\hat f(\xi)$衡量函数$f$含有多少波$e^{2\pi i x \cdot \xi}$的成分。几乎处处相等的函数有相同的变换。我们用$\mathbf{1}_A$表示集合$A$的示性函数。

::: example ex:ftr-four (四种变换)
1. 设 $f = \mathbf{1}_{[-1/2, 1/2]}$。则 $\hat f(0) = 1$，且对 $\xi \ne 0$
$$ \hat f(\xi) = \int_{-1/2}^{1/2} e^{-2\pi i x \xi} \, dx = \frac{e^{\pi i \xi} - e^{-\pi i \xi}}{2\pi i \xi} = \frac{\sin \pi \xi}{\pi \xi} . $$
2. 设$f(x) = e^{-|x|}$。直线的两半给出共轭的积分，所以
$$ \hat f(\xi) = 2 \operatorname{Re} \int_0^\infty e^{-(1 + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{1 + 2\pi i \xi} = \frac{2}{1 + 4\pi^2 \xi^2} . $$
3. 设$f(x) = e^{-\pi x^2}$。则$\hat f(\xi) = e^{-\pi \xi^2}$，所以$f$是它自身的变换。第5.4节证明了这一点。
4. 设$f(x) = \frac{1}{\pi (1 + x^2)}$，即柯西密度。由@ex:res-cauchy-fourier取$a = -2\pi \xi$，得
$$ \hat f(\xi) = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{e^{-2\pi i x \xi}}{1 + x^2} \, dx = e^{-2\pi |\xi|} . $$
:::

@fig:ftr-pairs画出了这四对函数。每个函数在$0$处的变换等于该函数的积分：分别为$1$、$2$、$1$和$1$。第2部分和第4部分的变换，分别正是第4部分和第2部分函数乘以一个尺度因子，这是第5.6节所证明的对称性的第一个迹象。

::: figure fig:ftr-pairs {fig=n8-ftr-pairs width=0.95}
四个函数$f$（实线）及其变换$\hat f$（虚线），画在$[-3, 3]$上。(a)$[-\frac12, \frac12]$的示性函数与$\frac{\sin \pi \xi}{\pi \xi}$。(b)$e^{-|x|}$与$\frac{2}{1 + 4\pi^2 \xi^2}$。(c)$e^{-\pi x^2}$，它等于自身的变换，因此两条曲线重合。(d)柯西密度$\frac{1}{\pi (1 + x^2)}$与$e^{-2\pi |\xi|}$。
:::

示性函数的跳跃，表现为其变换的缓慢衰减，如$\frac{1}{|\xi|}$那样。$e^{-|x|}$在拐角处产生衰减$\frac{1}{\xi^2}$，而光滑的高斯函数产生的变换比任何幂函数都衰减得快。在圆上这是第1.4节的规律，第5.3节在$\mathbb{R}^n$上证明它。

指数中的常数$2\pi$是一种选择。N5 计算过形如$\int f(x) e^{-i \xi x} \, dx$的积分，按@eq:ftr-transform的记号写作$\hat f(\frac{\xi}{2\pi})$。例如，由@prop:res-gaussian-fourier得$\int e^{-x^2} e^{-i \xi x} \, dx = \sqrt{\pi} \, e^{-\xi^2/4}$。取$g(x) = e^{-x^2}$，这就表示$\hat g(\eta) = \sqrt{\pi} \, e^{-\pi^2 \eta^2}$，其中$\eta = \frac{\xi}{2\pi}$。概率论使用$\int e^{itx} f(x) \, dx = \hat f(-\frac{t}{2\pi})$，第5.8节把两者联系起来。@eq:ftr-transform的选择与 Stein 和 Shakarchi 以及 Mathlib 相同。它使逆变换公式前不出现常数，并使$e^{-\pi x^2}$是它自身的变换。

N5 第6章的注释说，其中的傅里叶积分会在 N8 中重新出现；在 N8 中一般地研究变换。@ex:ftr-four的第3部分和第4部分就是其中两个，第5.7节用 Dirichlet 积分来反演矩形函数。

::: check chk:ftr-examples
1. 计算$\mathbf{1}_{[0, 1]}$的变换，并验证其在$0$处的值。
2. 利用@prop:res-gaussian-fourier，按@eq:ftr-transform的记号写出$e^{-x^2}$的变换，并将它在$0$处的值与@thm:gaussian-integral核对。
3. 当$L = 4$时，对偶数$n$，因子$1 - (-1)^n e^{-L/2}$为$0.8647$。对奇数$n$又是什么？为什么@fig:ftr-opening中的点交替落在曲线下方和上方？
:::
