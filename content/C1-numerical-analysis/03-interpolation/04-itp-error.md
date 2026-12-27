---
title: 插值的误差
---

在五个点$0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$处插值$e^{x}$。在$[0, 1]$上的最大误差为$5.3 \cdot 10^{-5}$。这个数值从哪里来？用20个点会更好吗？误差公式能回答这两个问题。它的形式与泰勒余项（@thm:taylor-lagrange）相同，只是用节点多项式代替了$(x - a)^{n + 1}$。

## 误差公式

::: theorem thm:itp-error (多项式插值的误差) {lean="none: the proof needs Rolle's theorem n + 1 times for the function of the error, and it is long"}
设$f \in C^{n + 1}[a, b]$，设$x_0, \dots, x_n$为$[a, b]$上的互异点，且$p_n \in \mathcal{P}_n$在这些点上插值$f$。对每个$x \in [a, b]$，存在一个包含$x$和所有节点的最小闭区间，其中有一个$\xi$，满足
$$ f(x) - p_n(x) = \frac{f^{(n + 1)}(\xi)}{(n + 1)!} \, \ell(x) . $$ {#eq:itp-error}
:::

::: proof
在节点处两边都为$0$。否则，把$x$添加为节点$x_{n + 1}$。根据牛顿形式（@prop:itp-newton），在节点$x_0, \dots, x_n, x$处的插值为$p_n(t) + f[x_0, \dots, x_n, x] \, \ell(t)$，当$t = x$时它等于$f(x)$。因此$f(x) - p_n(x) = f[x_0, \dots, x_n, x] \, \ell(x)$；而@thm:itp-divided-mean把差商换成了$f^{(n + 1)}(\xi)/(n + 1)!$。
:::

取$[a, b]$的最大值可得上界
$$ \lVert f - p_n \rVert_\infty \le \frac{\lVert f^{(n + 1)} \rVert_\infty}{(n + 1)!} \, \lVert \ell \rVert_\infty . $$ {#eq:itp-error-bound}
第一个因子只依赖于$f$；第二个因子只依赖于节点。一个反例：对于$[-1, 1]$上的$f(x) = \lvert x \rvert$，该定理什么也说明不了，因为$f'$在$0$处不存在。@sec:itp-runge表明，在好的节点上，误差仍趋于$0$，但只是按$1/n$的速度趋近。

## 等间距节点

::: proposition prop:itp-ell-equispaced (等距节点的节点多项式) {lean="none: the proof is long: a count of the factors of the node polynomial on each subinterval"}
对于节点$x_j = a + jh$、$j = 0, \dots, n$，其中$h = (b - a)/n$，且$x \in [a, b]$，
$$ \lvert \ell(x) \rvert \le \frac{n! \, h^{n + 1}}{4} . $$
:::

::: proof
设$x \in [x_i, x_{i + 1}]$。则$\lvert (x - x_i)(x - x_{i + 1}) \rvert \le h^2/4$。当$k < i$时，有$\lvert x - x_k \rvert \le (i + 1 - k) h$；当$k > i + 1$时，有$\lvert x - x_k \rvert \le (k - i) h$。因此$\lvert \ell(x) \rvert \le \frac{h^2}{4} h^{n - 1} (i + 1)! \, (n - i)!$。最后，$(i + 1)! \, (n - i)! = (n + 1)!/\binom{n + 1}{i + 1} \le n!$，因为二项式系数至少为$n + 1$。
:::

对于$[0, 1]$上的$e^{x}$，取$n = 4$时，由@eq:itp-error-bound和该命题得到$e/(4 \cdot 5 \cdot 4^{5}) = 1.3 \cdot 10^{-4}$，而真实误差为$5.3 \cdot 10^{-5}$。取$n = 19$时，上界低于$10^{-27}$：$e^{x}$的各阶导数都不超过$e$，且$(n + 1)!$起主导作用。对于Runge函数，导数按$n! \, 5^{n}$增长，上界趋于无穷大。

## 误差主要出现在哪里

@prop:itp-ell-equispaced中的上界来自区间两端的空隙。在中间部分，$\lvert \ell \rvert$小得多，如@fig:itp-node-polynomial所示（12个节点）。

::: figure fig:itp-node-polynomial {fig=c1-itp-node-polynomial width=0.9}
节点多项式在$[-1, 1]$上的大小$\lvert \ell(x) \rvert$，按10的幂次计，分别对应12个等距节点（黑色）和12个切比雪夫点（强调色）。等距节点的拱形从中间的$3 \cdot 10^{-5}$升到两端间隙处的$6 \cdot 10^{-3}$。切比雪夫点最高的拱形在中间，达到$2^{-10} \approx 10^{-3}$，越靠近两端拱形越低。
:::

势理论使这一结论精确成立[@trefethen2019，第12章]。对于$[-1, 1]$中的$n + 1$个等距节点，以及节点间的$x$，$\lvert \ell(x) \rvert$的行为类似于$e^{n \phi(x)}$，其中
$$ \phi(x) = \frac{1}{2} \int_{-1}^{1} \log \lvert x - t \rvert \, dt = \frac{(1 + x) \log(1 + x) + (1 - x) \log(1 - x)}{2} - 1 . $$
所以$\phi(0) = -1$且$\phi(\pm 1) = \log 2 - 1$：两端间隙比中间大一个接近$2^{n}$的因子。同一个公式用于复变量$x$，可给出$f$必须解析的区域。当$f$在$\phi$经过$x$的水平曲线内部解析时，等距插值在$x$处收敛。龙格函数的极点在$\pm i/5$，且$\phi(i/5) = \phi(0.7267)$。因此，其插值在$\lvert x \rvert < 0.7267$内收敛，超出则发散。对于切比雪夫点，相应的势在$[-1, 1]$上为常数。因此，没有哪个拱形比另一个大出的因子会随$n$指数增长，并且处处有$\lvert \ell(x) \rvert \le 2^{1 - n}$。

::: pitfall pit:itp-error-unknown
界限@eq:itp-error-bound需要$\lVert f^{(n + 1)} \rVert_\infty$，这很少为人所知。不要把小$\lVert \ell \rVert_\infty$当作小误差：高阶$n + 1$导数的增长速度可能超过$(n + 1)!$，以Runge函数为例。
:::

::: check chk:itp-error
1. 用$\lVert f'' \rVert_\infty$给出$f$在$x_0$和$x_1 = x_0 + h$之间线性插值的误差界。
2. 使用@eq:itp-error估计$\sin$在$0, \frac{\pi}{4}, \frac{\pi}{2}$处的二次插值误差，条件为@prop:itp-ell-equispaced。
3. 当$f^{(n + 1)}$为常数时，误差公式对$f \in \mathcal{P}_{n + 1}$为何是精确的？
:::
