---
title: 用测试函数判断瞬态性
---

要用@thm:drift-recurrence-superharmonic证明非常返，需要一个在每个状态上都超调和的函数。只检查远处的不等式、忽略原点附近的有限个状态，会更容易。本节说明有限集不会造成影响。

::: proposition prop:drift-transience-criterion (用检验函数证明非常返) {lean="none: the proof rests on superharmonic functions along a path, which is not in Lean yet"}
设$P$不可约。它为瞬态当且仅当存在一个有限非空集合$F \subseteq S$和一个有界函数$f : S \to \mathbb{R}$，该函数在$S \setminus F$上为超调和函数，且满足$f(x_0) < \min_F f$对某个$x_0 \notin F$成立。
:::

::: proof
给定$F$、$f$和$x_0$，假设$P$常返。设$|f| \le M$和$V = f + M \ge 0$。由常返性，在$\mathbb{P}_{x_0}$下几乎必然有$\tau_F < \infty$。所以由@eq:drift-stopped得
$$ \min_F V \le \mathbb{E}_{x_0}\big[V(X_{\tau_F})\big] \le V(x_0) < \min_F V , $$
矛盾。

反之，设$P$非常返。固定状态$a$，令$F = \{a\}$和$f(x) = \mathbb{P}_x(\tau_a < \infty)$。这个$f$在$a$之外有界且调和，且$f(a) = 1$。若$f = 1$，则$\mathbb{P}_a(\tau_a^+ < \infty) = Pf(a) = 1$，于是$a$常返。所以对某个$x_0 \ne a$有$f(x_0) < 1$。
:::

对于$f \ge 0$，不等式@eq:drift-stopped给出了从任意状态到达$F$的概率界限：
$$ \mathbb{P}_x(\tau_F < \infty) \le \frac{f(x)}{\min_F f} . $$ {#eq:drift-escape}

## 空间中的随机游走

P1 证明了：$\mathbb{Z}^3$上的简单随机游走是瞬态的，并给出了各长度的路径数上界（@thm:polya-recurrence）。在@fig:drift-zd中，回到$0$的模拟游走所占比例在$d = 3$时趋于稳定。一个测试函数无需计数就证明了这一点，且同时对每个维数$d \ge 3$成立。

::: figure fig:drift-zd {fig=p4-drift-zd width=1.0}
在$\mathbb{Z}^d$上从$0$出发的$20\,000$条简单随机游走中，到时刻$n$已回到$0$的比例，对于$d = 1$、$2$和$3$，来自 numpy 种子$11$。在$n = 10^4$时，这些比例分别为$0.99$、$0.74$和$0.34$。虚线表示空间中的返回概率$0.3405$（P1，第12.5节）。
:::

这个函数从何而来？对于$\mathbb{Z}^d$上的游走，
$$ Pf(x) - f(x) = \frac{1}{2d} \sum_{i=1}^{d} \big( f(x + e_i) + f(x - e_i) - 2 f(x) \big) , $$ {#eq:drift-discrete-laplacian}
其中$e_1, \ldots, e_d$是单位向量。每一项都是二阶差分；当$f$变化缓慢时，它接近于$\partial_i^2 f(x)$。因此$Pf - f$接近于$\frac{1}{2d}$乘以$f$的拉普拉斯算子。对于$\mathbb{R}^d \setminus \{0\}$上的$g(z) = |z|^{-\alpha}$，我们有
$$ \partial_i^2 g(z) = -\alpha |z|^{-\alpha - 2} + \alpha (\alpha + 2) z_i^2 |z|^{-\alpha - 4} , \qquad \sum_{i=1}^{d} \partial_i^2 g(z) = \alpha (\alpha + 2 - d) |z|^{-\alpha - 2} . $$ {#eq:drift-power-laplacian}
对于$0 < \alpha < d - 2$，和为负数，这为近似误差留出了余地。

::: proposition prop:drift-zd (格点上的简单随机游走) {lean="none: the proof needs a Taylor estimate of a power of the norm along the simple walk on the lattice, a long estimate that is not in Lean yet"}
设$d \ge 3$和$0 < \alpha < d - 2$，例如取$\alpha = (d - 2)/2$。设$f(x) = |x|^{-\alpha}$，其中$x \in \mathbb{Z}^d$且$x \ne 0$，并令$f(0) = 1$。存在一个数$R$，使得$f$在$\{x : |x| \ge R\}$上关于简单随机游走是超调和的。特别地，该游走是瞬态的。
:::

::: proof
设$|x| \ge 2$并固定$i$。满足$|t| \le 1$的点$x + te_i$满足$|x + te_i| \ge |x| - 1 \ge |x|/2$。设$\phi(t) = g(x + te_i) + g(x - te_i)$。则$\phi'(0) = 0$，因此泰勒公式给出一个$\theta \in (0, 1)$。
$$ f(x + e_i) + f(x - e_i) - 2 f(x) = \phi(1) - \phi(0) = \tfrac12 \phi''(\theta) = \tfrac12 \big( \partial_i^2 g(x + \theta e_i) + \partial_i^2 g(x - \theta e_i) \big) . $$
$g$的三阶导数在$0$之外连续，并且是$-\alpha - 3$次齐次的。因此它们的绝对值至多为$C |z|^{-\alpha - 3}$，其中$C$是它们在单位球面上的最大绝对值。由中值定理，右边与$\partial_i^2 g(x)$的差至多为$C (|x|/2)^{-\alpha - 3}$。我们对$i$求和，并利用@eq:drift-power-laplacian：
$$ Pf(x) - f(x) = \frac{1}{2d} \Big( \alpha (\alpha + 2 - d) |x|^{-\alpha - 2} + \varepsilon(x) \Big) , \qquad |\varepsilon(x)| \le d \, C \, 2^{\alpha + 3} |x|^{-\alpha - 3} . $$
第一项为负，并且当$|x| \to \infty$时，比值$|\varepsilon(x)| / |x|^{-\alpha - 2}$趋于$0$。因此，当$|x| \ge R$且$R \ge 2$足够大时，$Pf(x) < f(x)$。

设$F = \{x \in \mathbb{Z}^d : |x| < R\}$。这个集合是有限的，并且包含$0$。我们有$0 < f \le 1$，且$\min_F f \ge R^{-\alpha} > 0$。由于当$|x| \to \infty$时$f(x) \to 0$，存在某个$x_0 \notin F$满足$f(x_0) < \min_F f$。由@prop:drift-transience-criterion可知，该游走是瞬态的。
:::

$f(0) = 1$的值是一种选择。它只在$0$及其$2d$个邻点处改变漂移，而这些点都在$F$中。对于$d = 3$和$\alpha = \frac12$，第3.5节的 Go 函数`Drift`在每个满足$|x_i| \le 40$的点处求得$Pf < f$，但$0$和六个点$\pm 2 e_i$除外。在$0$处有$Pf = f$，在$\pm 2 e_i$处差值$Pf - f$约为$0.0016$（@fig:drift-test-function）。

::: figure fig:drift-test-function {fig=p4-drift-test-function width=1.0 panels=2}
$\mathbb{Z}^3$上游走的测试函数。(a) 函数$|x|^{-1/2}$（其中$f(0) = 1$）在点$(x_1, x_2, 0)$上的取值。除点$\pm 2 e_i$外，它是超调和的；这些点用圆点标出，其中标出了$0$和其中三个点。(b) 对于$|x|^{-1}$，$Pf - f$的符号随区域而变：实心点表示为正，空心点表示负，中心处为$0$。
:::

::: pitfall pit:drift-critical-power (调和幂)
函数$|z|^{2 - d}$在$\mathbb{R}^d \setminus \{0\}$上是调和的，看起来是自然的选择。但对于$\alpha = d - 2$，证明中的主要项是$0$，而误差的符号就是$Pf - f$的符号。对于$d = 3$，这个差值在$(4, 0, 0)$处约为$0.00058$，在$(2, 2, 2)$处约为$-0.00074$。在轴上，它在每个$n \ge 2$处都为正，因为
$$ \frac{1}{n + 1} + \frac{1}{n - 1} + \frac{4}{\sqrt{n^2 + 1}} \ge \frac2n \Big( 1 + \frac{1}{n^2} + \frac{1}{n^4} \Big) + \frac4n \Big( 1 - \frac{1}{2 n^2} \Big) > \frac6n . $$
所以$|x|^{-1}$在任何有限集外都不是超调和的（@fig:drift-test-function(b)），且证明需要$\alpha < d - 2$。
:::

::: check chk:drift-transience
1. $\mathbb{N}$上参数为$p = 0.6$的游走是瞬态的。给出一个集合$F$和一个函数$f$，使它们满足@prop:drift-transience-criterion。
2. @prop:drift-zd的证明在$d = 2$中为何失效？
3. 为什么条件$f(x_0) < \min_F f$必须包含在@prop:drift-transience-criterion中？
:::
