---
title: 完备性的第二种证明
---

设$\mathcal{T}_N$为次数至多为$N$的三角多项式空间，由正交规范向量$e_{-N}, \dots, e_N$张成。对$f \in L^2(\mathbb{T})$，部分和$S_N f = \sum_{|n| \le N} \langle e_n, f \rangle e_n$是$f$在$\mathcal{T}_N$上的正交投影。因此$f - S_N f$与$\mathcal{T}_N$正交，并且对每个$P \in \mathcal{T}_N$，勾股定理给出
$$ \lVert f - P \rVert_2^2 = \lVert f - S_N f \rVert_2^2 + \lVert S_N f - P \rVert_2^2 , \qquad \lVert f \rVert_2^2 = \sum_{|n| \le N} |\hat f(n)|^2 + \lVert f - S_N f \rVert_2^2 . $$ {#eq:ltwo-projection}
第一个恒等式说明$S_N f$是$f$在$\mathcal{T}_N$中的最佳逼近。第二个给出了贝塞尔不等式$\sum_n |\hat f(n)|^2 \le \lVert f \rVert_2^2$（见A2中的@prop:hilb-bessel和@prop:cip-bessel）。当且仅当$\lVert f - S_N f \rVert_2 \to 0$时，等号成立。

N7 利用三角多项式的稠密性得到这个极限，而这一稠密性来自 Stone-Weierstrass 定理。第 2 章直接给出一个接近$f$的三角多项式：由@eq:fejr-fejer-mean，@def:fejr-cesaro-mean的 Fejér 平均$\sigma_N f$属于$\mathcal{T}_N$。

::: theorem thm:ltwo-parseval-fejer (由费耶尔平均得到帕塞瓦尔恒等式)
设 $f \in L^2(\mathbb{T})$。

1. $\lVert f - S_N f \rVert_2 \le \lVert f - \sigma_N f \rVert_2$，且两者都趋近于$0$。
2. $\lVert f \rVert_2^2 = \sum_{n \in \mathbb{Z}} |\hat f(n)|^2$.
3. 若$\hat f(n) = 0$对每一个$n$成立，则$f = 0$几乎处处成立。因此系统$(e_n)_{n \in \mathbb{Z}}$在$L^2(\mathbb{T})$中是完备的。
:::

::: proof
第一部分：不等式是@eq:ltwo-projection与$P = \sigma_N f$的第一个恒等式。费耶尔定理的第二部分（@thm:fejr-fejer），结合$p = 2$，得到$\lVert f - \sigma_N f \rVert_2 \to 0$。第二部分由第一部分和@eq:ltwo-projection的第二个恒等式推出。第三部分由第二部分推出。
:::

::: lean thm:ltwo-parseval-fejer
:::

证明只需说明费耶核是良核（@def:fejr-good-kernel），这一点由@prop:fejr-fejer-formula所示。A2 第8.7节绘制了锯齿波的和$|c_k|^2$，这些和始终低于$\frac{\pi^2}{12}$（@fig:cip-bessel-bars），并留待分析证明它们能达到该值。第二部分就是这个证明。

@fig:ltwo-fejer比较了方波$f$的两种误差。$S_N f$的误差平方等于$|n| > N$中系数的能量。$f - \sigma_N f$的系数在$|n| \le N$时为$\frac{|n|}{N + 1} \hat f(n)$，在$|n| > N$时为$\hat f(n)$，因此其误差更大。

::: figure fig:ltwo-fejer {fig=n8-ltwo-fejer width=0.95}
(a) 方波$f$的误差$\lVert f - S_N f \rVert_2$（点）和$\lVert f - \sigma_N f \rVert_2$（圆圈），其中$N = 1, \dots, 40$。在$N = 1$处，它们分别为$0.4352$和$0.6262$。(b) 相同的误差乘以$\sqrt N$，直到$N = 400$，它们趋于$\frac{2}{\pi} \approx 0.6366$和$\frac{2\sqrt2}{\pi} \approx 0.9003$。
:::

所以对方波而言，两种误差都像$N^{-1/2}$一样衰减，而费耶平均的误差要多乘一个接近$\sqrt2$的因子。相应地，它对连续的$f$一致收敛，而$S_N f$不是如此（@thm:fejr-divergent）。

内积也有一个级数。帕塞瓦尔恒等式是$f$在$g = f$时的特例。

::: proposition prop:ltwo-polarized (内积的帕塞瓦尔恒等式)
设$f, g \in L^2(\mathbb{T})$。则$\sum_n |\hat f(n)| \, |\hat g(n)| \le \lVert f \rVert_2 \lVert g \rVert_2$，且
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f(\theta)} \, g(\theta) \, d\theta = \sum_{n \in \mathbb{Z}} \overline{\hat f(n)} \, \hat g(n) . $$ {#eq:ltwo-polarized}
:::

::: proof
这个界是序列的柯西-施瓦茨不等式与贝塞尔不等式的结合。由正交规范性，$\langle S_N f, S_N g \rangle = \sum_{|n| \le N} \overline{\hat f(n)} \hat g(n)$。由@thm:ltwo-parseval-fejer的第一部分，$S_N f \to f$和$S_N g \to g$在$L^2(\mathbb{T})$中成立。内积由柯西-施瓦茨不等式可知是连续的，所以左边趋于$\langle f, g \rangle$。
:::

::: lean prop:ltwo-polarized
:::

@exr:ltwo-polarized改用极化，从@eq:ltwo-parseval推出@eq:ltwo-polarized，正如@thm:hilb-parseval的第4部分所做的那样。

::: check chk:ltwo-completeness
1. 为什么$\lVert f - S_N f \rVert_2$是$N$的减函数？
2. 用@eq:ltwo-polarized由系数计算$\frac{1}{2\pi} \int_{-\pi}^{\pi} |\theta| \operatorname{sign} \theta \, d\theta$。为什么不用这些系数，答案就已经很清楚了？
3. 证明@thm:ltwo-parseval-fejer时用了费耶核的哪个性质，而狄利克雷核不具备这个性质？
:::
