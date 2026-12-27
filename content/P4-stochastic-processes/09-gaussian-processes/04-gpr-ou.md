---
title: 奥恩斯坦-乌伦贝克过程
---

流体中的一粒小颗粒从四面八方受到分子的撞击。由于摩擦作用，其速度被拉回$0$，同时受到撞击的推动。一个简单的模型具有恒定的平均值$0$、恒定的方差，以及呈指数衰减的协方差。

::: definition def:gpr-ou (奥恩斯坦-乌伦贝克过程)
设$\sigma > 0$和$\lambda > 0$，设$T$为$[0, \infty)$或$\mathbb{R}$。方差为$\sigma^2$、速率为$\lambda$的**奥恩斯坦-乌伦贝克过程**是中心高斯过程$(X_t)_{t \in T}$，其
$$ \operatorname{Cov}(X_s, X_t) = \sigma^2 e^{-\lambda |s - t|} . $$ {#eq:gpr-ou}
:::

::: lean def:gpr-ou
:::

由@prop:gpr-stationary可知它是平稳的。许多书还让过程从固定点$x_0$开始，这时它不是平稳的。本节中$\mathcal{F}_s = \sigma(X_u : u \in T, u \le s)$是$X$在时刻$s$的过去。如果对所有$s < t$∈$T$，给定$\mathcal{F}_s$时$X_t$的条件分布就等于给定$X_s$时的条件分布，则该过程具有马尔可夫性质。

::: proposition prop:gpr-ou-time-change (两种描述) {lean="none: this library has only the covariance, not the continuous paths and part 2"}
1. 设$B$为布朗运动，$\sigma > 0$和$\lambda > 0$。则
$$ X_t = \sigma e^{-\lambda t} B(e^{2 \lambda t}) \qquad (t \in \mathbb{R}) $$
是奥恩斯坦-乌伦贝克过程，且其路径几乎必然连续。
2. 设$X$是$T$上的奥恩斯坦-乌伦贝克过程，设$s \in T$和$h > 0$。则
$$ X_{s+h} = e^{-\lambda h} X_s + W , \qquad W \sim \mathcal{N}\big( 0, \sigma^2 (1 - e^{-2 \lambda h}) \big) , $$ {#eq:gpr-ou-step}
其中$W$与$\mathcal{F}_s$独立。因此，给定$\mathcal{F}_s$时$X_{s+h}$的条件分布只依赖于$X_s$，并且$X$具有马尔可夫性质。
:::

::: proof
1. $X$在有限多个时间点上的取值是高斯向量的线性映射，因此$X$是一个中心高斯过程（@prop:lind-gaussian-linear）。对于$s \le t$，其协方差为$\sigma^2 e^{-\lambda(s + t)} \min(e^{2 \lambda s}, e^{2 \lambda t}) = \sigma^2 e^{-\lambda (t - s)}$。路径在$B$的路径连续的地方也是连续的。

2. 设 $W = X_{s+h} - e^{-\lambda h} X_s$。对于 $u \le s$
$$ \operatorname{Cov}(W, X_u) = \sigma^2 \big( e^{-\lambda (s + h - u)} - e^{-\lambda h} e^{-\lambda (s - u)} \big) = 0 . $$
对于$u_1, \ldots, u_n \le s$，向量$(W, X_{u_1}, \ldots, X_{u_n})$是高斯型的，因此$W$与$(X_{u_1}, \ldots, X_{u_n})$（@prop:lind-uncorrelated-independent）相互独立。由有限个$X_u$构成且满足$u \le s$的事件形成一个π-系统，该系统生成$\mathcal{F}_s$。由@thm:indep-pi-system可知，$W$与$\mathcal{F}_s$相互独立。其方差为$\sigma^2 (1 - 2 e^{-2 \lambda h} + e^{-2 \lambda h})$。

$X_s$是$\mathcal{F}_s$-可测的，且$W$与$\mathcal{F}_s$独立，因此给定$\mathcal{F}_s$时$X_{s+h}$的条件分布是$\mathcal{N}(e^{-\lambda h} X_s, \sigma^2(1 - e^{-2 \lambda h}))$。
:::

第2部分的证明使用了不相关的变量相互独立这一性质。这是因为所有变量都是某个高斯向量的坐标。对于不是联合高斯的正态变量而言，这一性质不成立。

递推@eq:gpr-ou-step可在网格上做精确模拟，误差不受步长$h$大小的影响。它也描述了从固定起点出发的过程。若$X_0 = x_0$且变量$W$如前所述，则$X_t \sim \mathcal{N}(e^{-\lambda t} x_0, \sigma^2 (1 - e^{-2 \lambda t}))$。该分布趋于$\mathcal{N}(0, \sigma^2)$（@fig:gpr-ou）。从分布$\mathcal{N}(0, \sigma^2)$开始，并与之后的$W$独立，就得到@def:gpr-ou中的平稳过程。

::: figure fig:gpr-ou {fig=p4-gpr-ou width=1.0}
用numpy种子$4$生成的三条@eq:gpr-ou-step模拟路径，$\sigma = \lambda = 1$，起点分别为$4$、$0$和$-4$。虚线是均值$\pm 4 e^{-t}$。带状区域是平稳分布的区间$\pm 1.96$。
:::

## 唯一的平稳高斯马尔可夫过程

除$0$以外，满足$\rho(a + b) = \rho(a) \rho(b)$的连续函数只有指数函数；而马尔可夫性质迫使函数满足这个方程。过程$X$在概率意义下连续，是指对每个$t$和每个$\varepsilon > 0$，当$h \to 0$时$\mathbb{P}(|X_{t+h} - X_t| > \varepsilon) \to 0$。

::: proposition prop:gpr-doob (平稳高斯马尔可夫过程) {lean="none: the functional equation for the correlation needs an argument on measurable solutions, which is not in Lean yet"}
设$(X_t)_{t \ge 0}$为一个平稳高斯过程，具有马尔可夫性质且在概率意义下连续。则存在$\sigma \ge 0$和$\lambda \ge 0$，满足$\operatorname{Cov}(X_s, X_t) = \sigma^2 e^{-\lambda |s - t|}$对所有$s, t \ge 0$成立。
:::

::: proof
计划：证明协方差是连续的，将马尔可夫性质转化为关于协方差的方程，并求解该方程。

我们减去常数均值，这不会改变假设或协方差 $r$。如果 $r(0) = 0$，则取 $\sigma = 0$。令 $r(0) > 0$ 和 $\rho = r / r(0)$。

*连续性。* 变量$X_h - X_0$服从正态分布，均值为$0$，方差为$v_h = 2(r(0) - r(h))$。对标准正态变量$Z$，有$\mathbb{P}(|X_h - X_0| > \varepsilon) = \mathbb{P}(\sqrt{v_h} |Z| > \varepsilon)$，而它趋于$0$当且仅当$v_h \to 0$。因此当$h \to 0$时$r(h) \to r(0)$。由平稳性和@lem:gpr-mean-square可知，$r$在$[0, \infty)$上连续。

*方程。* 设$a, b > 0$。由马尔可夫性质得$\mathbb{E}[X_{a+b} \mid \mathcal{F}_a] = \mathbb{E}[X_{a+b} \mid X_a]$。由@prop:cexp-gaussian和$\operatorname{Var} X_a = r(0) > 0$可知，右边为$\rho(b) X_a$。乘以$\mathcal{F}_a$-可测变量$X_0$并取期望，得到$r(a + b) = \rho(b) r(a)$，即
$$ \rho(a + b) = \rho(a) \rho(b) . $$

*求解。* 首先$\rho(a) = \rho(a/2)^2 \ge 0$。若对某个$a > 0$有$\rho(a) = 0$，则对所有$n$都有$\rho(a / 2^n) = 0$，这与$\rho(h) \to 1$矛盾。所以$\rho > 0$，且$q = -\ln \rho$连续，并满足$q(a + b) = q(a) + q(b)$。于是得$q(a) = \lambda a$，其中$\lambda = q(1)$，先对有理数$a$成立，再对所有$a$成立。由$|\rho| \le 1$，得$\lambda \ge 0$。取$\sigma^2 = r(0)$。
:::

对于$\sigma > 0$和$\lambda > 0$，这就是奥恩斯坦-乌伦贝克过程。对于$\sigma > 0$和$\lambda = 0$，有$\mathbb{E}[(X_t - X_0)^2] = 0$，所以对每个$t$，$X_t = X_0$几乎必然成立。概率连续性不能省略。@pit:gpr-white-noise中的独立变量是平稳的、高斯的，并具有马尔可夫性，但其协方差不是这种形式。

$\sigma^2 = 1$的平方指数核是平稳的、高斯的，且概率连续，但不是指数型的。因此它不是马尔可夫的：过去关于未来的全部信息，并不都包含在$t$处的值里。过去还显示了斜率。

::: check chk:gpr-ou
1. 方差参数为$\sigma = 1$的奥恩斯坦-乌伦贝克过程满足$\operatorname{Cov}(X_0, X_1) = \frac12$。求$\lambda$，以及给定$X_1 = 1$和$X_0 = 5$时$X_2$的分布。
2. $r(h) = \frac12 (e^{-|h|} + e^{-2|h|})$是平稳高斯马尔可夫过程的协方差吗？它是协方差吗？
:::
