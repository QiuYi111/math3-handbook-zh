---
title: 积分方程
---

在积分方程中，未知量是出现在积分号下的一个函数。在两种标准形式中，积分区间是固定的，或者其上限是变量。

::: definition def:cmap-integral-equation (第二类积分方程)
设$g \in C[a, b]$，$\lambda \in \mathbb{R}$。设$k$是正方形$[a, b]^2$上的连续函数。关于未知函数$f \in C[a, b]$的**弗雷德霍姆积分方程**为
$$ f(x) = g(x) + \lambda \int_a^b k(x, y) f(y) \, dy \qquad (a \le x \le b) . $$ {#eq:cmap-fredholm}
设$k$是三角形$\Delta = \{ (t, s) : a \le s \le t \le b \}$上的连续函数。伏尔泰拉积分方程为
$$ f(t) = g(t) + \lambda \int_a^t k(t, s) f(s) \, ds \qquad (a \le t \le b) . $$ {#eq:cmap-volterra}
函数$k$是该方程的核。
:::

“第二类”是指未知函数也出现在积分号外。第一类方程（如$\int_a^b k(x, y) f(y) \, dy = g(x)$）的情况要差得多。

## 核很小的弗雷德霍姆方程

设$K$为在$C[a, b]$上的积分算子$Kf(x) = \int_a^b k(x, y) f(y) \, dy$，以最大范数衡量。@sec:nsp-operators证明了$K$是有界线性映射，且
$$ \lVert K \rVert \le \max_{x} \int_a^b |k(x, y)| \, dy \le M (b - a) , \qquad M = \max |k| . $$
方程@eq:cmap-fredholm即$f - \lambda K f = g$，也就是方程@eq:cmap-linear中取$T = \lambda K$。所以由@prop:cmap-neumann，当$|\lambda| \, \lVert K \rVert < 1$时它有且仅有一个解，解为
$$ f = \sum_{n = 0}^\infty \lambda^n K^n g = g + \lambda K g + \lambda^2 K^2 g + \cdots . $$
迭代$f_{n+1} = g + \lambda K f_n$算出的正是部分和。

::: example ex:cmap-fredholm (秩为 1 的核)
取$k(x, y) = xy$在$[0, 1]^2$上，并取$g = 1$，方程为$f(x) = 1 + \lambda \int_0^1 x y f(y) \, dy$。这里$\lVert K \rVert = \tfrac12$，所以由压缩映射原理，当$|\lambda| < 2$时有解。方程表明$f(x) = 1 + \lambda c x$，其中数$c = \int_0^1 y f(y) \, dy$。把这个形式代入$c$的定义：
$$ c = \int_0^1 y (1 + \lambda c y) \, dy = \tfrac12 + \tfrac{\lambda c}{3} , \qquad c = \frac{3}{2(3 - \lambda)} . $$
所以对每个$\lambda \ne 3$，都恰有一个解$f(x) = 1 + 3 \lambda x / \big( 2 (3 - \lambda) \big)$。级数的各项为$K^n 1 = x/(2 \cdot 3^{n-1})$（$n \ge 1$），所以当$|\lambda| < 3$时诺伊曼级数收敛，超出了压缩映射原理的范围$|\lambda| < 2$。
:::

所以条件$|\lambda| \, \lVert K \rVert < 1$是充分条件，但不是必要条件；当$|\lambda| > 3$时解存在，级数却发散。弗雷德霍姆用其他方法对所有不在一个离散集合中的$\lambda$找到了解。N7 讲述他的理论。

## 伏尔泰拉方程

对伏尔泰拉方程，该方法对每个$\lambda$都适用。设$V$为核为$k$的伏尔泰拉算子：
$$ Vf(t) = \int_a^t k(t, s) f(s) \, ds . $$
$\lambda V$的范数可以很大，但它的幂很小。

::: theorem thm:cmap-volterra (伏尔泰拉方程)
设$k$在三角形$\Delta$上连续，且满足$M = \max_\Delta |k|$。则$V$是$C[a, b]$上的有界线性映射，且
$$ |V^n f(t)| \le \frac{M^n (t - a)^n}{n!} \, \lVert f \rVert_\infty \qquad (a \le t \le b, \ n \ge 0) . $$ {#eq:cmap-volterra-bound}
对于每一个$g \in C[a, b]$和每一个$\lambda \in \mathbb{R}$，方程@eq:cmap-volterra有且仅有一个解$f \in C[a, b]$。对于每一个$f_0 \in C[a, b]$，迭代序列$f_{n+1} = g + \lambda V f_n$在$[a, b]$上一致收敛于它。
:::

::: proof
首先，$Vf$是连续的。三角形$\Delta$是紧集，所以由@thm:mcont-heine-cantor，$k$在它上面一致连续。设$\varepsilon > 0$，取$\delta > 0$，使得当$|t' - t| < \delta$且两点都在$\Delta$中时，有$|k(t', s) - k(t, s)| < \varepsilon$。对满足$t' - t < \delta$的$a \le t < t' \le b$，
$$ |Vf(t') - Vf(t)| \le \int_a^t |k(t', s) - k(t, s)| \, |f(s)| \, ds + \int_t^{t'} |k(t', s)| \, |f(s)| \, ds \le \big( (b - a) \varepsilon + M \delta \big) \lVert f \rVert_\infty . $$
右边在$\varepsilon$和$\delta$较小时很小。映射$V$是线性的，且$|Vf(t)| \le M (t - a) \lVert f \rVert_\infty$，因此$V$有界。

不等式@eq:cmap-volterra-bound对$n = 0$成立。若它对$n$成立，则
$$ |V^{n+1} f(t)| \le \int_a^t M \, \frac{M^n (s - a)^n}{n!} \, \lVert f \rVert_\infty \, ds = \frac{M^{n+1} (t - a)^{n+1}}{(n + 1)!} \, \lVert f \rVert_\infty . $$
所以$\lVert (\lambda V)^n \rVert \le c_n$，其中$c_n = (|\lambda| M (b - a))^n / n!$。级数$\sum c_n$收敛到$e^{|\lambda| M (b - a)}$。由@prop:cmap-neumann，$I - \lambda V$是$C[a, b]$的双射，因此恰有一个解$f$。

对于迭代项，归纳法可得 $f_n = \sum_{k < n} (\lambda V)^k g + (\lambda V)^n f_0$。第一项收敛于 $f$，第二项的范数至多为 $c_n \lVert f_0 \rVert_\infty \to 0$。
:::

映射$F(h) = g + \lambda V h$在最大范数下不必是压缩映射。其幂次为：$F^n(h) - F^n(h') = (\lambda V)^n (h - h')$，因此当$c_n < 1$成立时，$F^n$是压缩映射。@exr:cmap-power-contraction表明，具有压缩幂次的映射有唯一的不动点。@sec:cmap-picard找到了一个范数，使得$F$本身是压缩映射。

::: example ex:cmap-volterra-cosh (Volterra方程的迭代)
取 $f(t) = 1 + \int_0^t (t - s) f(s) \, ds$ 与 $[0, b]$，得 $\lambda = 1$ 和 $k(t, s) = t - s$。由 $f_0 = 1$，
$$ f_1(t) = 1 + \int_0^t (t - s) \, ds = 1 + \frac{t^2}{2} , \qquad f_2(t) = 1 + \frac{t^2}{2} + \frac{t^4}{24} , $$
并由归纳法得 $f_n(t) = \sum_{k \le n} t^{2k}/(2k)!$。极限为 $\cosh t$。将积分写成 $t \int_0^t f(s) \, ds - \int_0^t s f(s) \, ds$。由 @thm:ftc-first，方程的解满足 $f'(t) = \int_0^t f(s) \, ds$ 和 $f'' = f$，其中 $f(0) = 1$ 和 $f'(0) = 0$。因此，Volterra方程是积分形式的初值问题。
:::

::: check chk:cmap-integral-equations
1. 证明$f(x) = \tfrac12 \int_0^1 \sin(x + y) f(y) \, dy + x$在$[0, 1]$上有且仅有一个连续解。
2. 求$f(t) = 1 + \int_0^t f(s) \, ds$从$f_0 = 1$出发的前两个迭代值，以及解。
3. 对$[0, 1]$上核为$k = 1$的伏尔泰拉算子，求$V^n 1$和$\lVert V^n \rVert$。
:::
