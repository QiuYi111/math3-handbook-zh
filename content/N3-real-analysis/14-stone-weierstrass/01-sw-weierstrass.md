---
title: 再次讨论魏尔斯特拉斯定理
---

N1 证明了在$[a, b]$上的每一个连续函数都是多项式的一致极限（@thm:weierstrass-approximation）。该证明使用了@def:bernstein-polynomial的伯恩斯坦多项式。本节给出另一种证明，用积分代替求和。

## 伯恩斯坦证明的思路

伯恩斯坦多项式$B_n f(x) = \sum_k f(k/n)\, b_{n,k}(x)$是$f$的值的平均，权重为$b_{n,k}(x) \ge 0$，总权重为$1$。当$n$较大时，几乎所有的权重集中在$k/n$附近$x$的点上。因此$B_n f(x)$接近于$f$在$x$附近的值的平均，而这些值在$f$一致连续时接近于$f(x)$。每个权重是$x$的多项式，所以$B_n f$是多项式。

同样的思路也适用于积分。我们以一个权重函数（核函数）对 $f$ 在 $x$ 附近进行平均，该核函数的质量集中在 $0$。如果核函数是多项式，则平均值是 $x$ 的多项式。

## 朗道核

对于$n \ge 1$设
$$ Q_n(t) = c_n (1 - t^2)^n \quad (-1 \le t \le 1) , \qquad c_n = \Big( \int_{-1}^{1} (1 - t^2)^n \, dt \Big)^{-1} . $$ {#eq:sw-landau}
这些都是[朗道核]{.idx}。@fig:sw-landau展示了其中三个。它们是次数为$2n$的多项式，常数$c_n$使得积分等于$1$。

::: figure fig:sw-landau {fig=n3-sw-landau width=0.85}
在$[-1, 1]$上的朗道核$Q_2$、$Q_8$和$Q_{32}$。每个核的积分都是$1$。峰值分别为$c_2 = 0.9375$、$c_8 = 1.6692$和$c_{32} = 3.2288$；当$n$增大时，质量集中在$t = 0$附近。
:::

::: lemma lem:sw-landau-kernel (朗道核的集中性)
1. 在$[-1, 1]$上，$Q_n \ge 0$，并且$\int_{-1}^{1} Q_n = 1$。
2. $c_n < \sqrt n$.
3. 对于$0 < \delta < 1$和$\delta \le |t| \le 1$，有$Q_n(t) \le \sqrt n\, (1 - \delta^2)^n$。当$n \to \infty$时，该界趋于$0$。
:::

::: proof
第1部分由$c_n$的选取得出。对于第2部分，伯努利不等式（@ex:mvt-bernoulli）在$|t| \le 1$时给出$(1 - t^2)^n \ge 1 - nt^2$。当$|t| < 1/\sqrt n$时，右边为正。所以
$$ \int_{-1}^{1} (1 - t^2)^n \, dt \ge 2 \int_0^{1/\sqrt n} (1 - nt^2) \, dt = \frac{4}{3\sqrt n} > \frac{1}{\sqrt n} , $$
并且$c_n < \sqrt n$。对于第3部分，函数$(1 - t^2)^n$在$|t|$上递减，所以$Q_n(t) \le c_n (1 - \delta^2)^n < \sqrt n\, (1 - \delta^2)^n$。令$q = 1 - \delta^2 < 1$。数列$\sqrt n\, q^n$相邻两项之比趋于$q$，所以各项趋于$0$。
:::

::: theorem thm:sw-weierstrass (用朗道核证明魏尔斯特拉斯定理)
设$f$在$[0, 1]$上连续，且$f(0) = f(1) = 0$；在$[0, 1]$之外令$f = 0$。对于$0 \le x \le 1$，令
$$ P_n(x) = \int_{-1}^{1} f(x + t)\, Q_n(t) \, dt . $$
则$P_n$是次数不超过$2n$的多项式，且在$[0, 1]$上一致有$P_n \to f$。所以$[a, b]$上的每个连续函数都是多项式的一致极限。
:::

::: proof
延拓后的$f$在$\mathbb{R}$上连续，因为$f(0) = f(1) = 0$。由@thm:mcont-heine-cantor可知它在$[-1, 2]$上一致连续，且$|f| \le M$在$M = \lVert f \rVert_\infty$上成立。

首先，$P_n$是多项式。固定$x \in [0, 1]$，并作代换$u = x + t$。除非$0 \le u \le 1$成立，否则被积函数为零；而$[0, 1]$位于$[x - 1, x + 1]$内，所以
$$ P_n(x) = \int_0^1 f(u)\, Q_n(u - x) \, du . $$
将$Q_n(u - x) = c_n \big(1 - (u - x)^2\big)^n$展开为$\sum_{j=0}^{2n} g_j(u)\, x^j$，其中$g_j$是多项式。于是$P_n(x) = \sum_j a_j x^j$，其中$a_j = \int_0^1 f(u) g_j(u) \, du$。

接下来讨论收敛性。设$\varepsilon > 0$，并选取$\delta \in (0, 1)$，使得当$|y - z| < \delta$且$y, z \in [-1, 2]$时，$|f(y) - f(z)| < \varepsilon/2$。由于$\int Q_n = 1$，
$$ |P_n(x) - f(x)| = \Big| \int_{-1}^{1} \big( f(x + t) - f(x) \big) Q_n(t) \, dt \Big| \le \int_{|t| < \delta} \frac\varepsilon2 Q_n(t) \, dt + \int_{\delta \le |t| \le 1} 2M Q_n(t) \, dt . $$
第一个积分至多为$\varepsilon/2$，且由@lem:sw-landau-kernel可知，第二个积分至多为$4M\sqrt n\,(1 - \delta^2)^n$。这对所有大的$n$而言小于$\varepsilon/2$，且该上界与$x$无关。

对于一般的$g \in C[0, 1]$，函数$f(x) = g(x) - g(0) - x\big(g(1) - g(0)\big)$在$0$和$1$处为零。接近$f$的多项式，加上线性函数$g(0) + x(g(1) - g(0))$，都接近$g$。区间$[a, b]$通过证明@thm:weierstrass-approximation中的变量替换趋于$[0, 1]$。
:::

::: lean thm:sw-weierstrass
:::

对于帐篷函数 $f(x) = \frac12 - |x - \frac12|$，$P_n$ 在 $x = \frac12$ 处产生最大误差，$n = 8$、$32$、$128$ 和 $512$ 的值分别为 $0.1839$、$0.0978$、$0.0496$ 和 $0.0249$。四倍的次数会使误差减半，这一点与 N1 中的伯恩斯坦多项式一致。相同次数的伯恩斯坦多项式 $2n$ 的误差大约为一半。

::: pitfall pit:sw-landau-ends
这个证明形式需要条件$f(0) = f(1) = 0$。对于$f = 1$在$[0, 1]$上的$0$延拓在$0$和$1$处发生跃变。则$P_n(0) = \int_0^1 Q_n = \frac12$对所有$n$成立，而$P_n$在端点处不趋于$f$。
:::

::: check chk:sw-weierstrass
1. 计算 $c_1$，并求出当 $f(x) = x(1 - x)$ 时的多项式 $P_1$。
2. 积分$\int_{-1}^{1} Q_n = 1$在证明中被使用，是因为它表示了函数在某个区间上的累积效果，常用于描述变量变化的总量。它出现在证明的中间步骤中，用来建立函数之间的关系或验证某个性质成立。
3. 伯恩斯坦权重 $b_{n,k}(x)$ 的哪一性质在 @lem:sw-landau-kernel 的第3部分中起作用？
:::
