---
title: 解析函数
---

N1 在一点处把实函数称为在该点解析，是指它在该点附近是某个幂级数的和（@def:analytic-at）。对复变量采用同样的定义，得到的就是本卷其余部分所研究的一类函数。

::: definition def:cps-analytic (解析函数)
设 $U \subseteq \mathbb{C}$ 为开集。当存在 $r > 0$ 以及复数 $a_n$ 时，函数 $f : U \to \mathbb{C}$ 在 $c \in U$ 处是**解析**的。
$$ f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n \qquad \text{for } |z - c| < r . $$
如果函数在$U$的每一点都解析，那么它就是在$U$上的**复变解析函数**。
:::

::: lean def:cps-analytic
:::

由@prop:cps-coefficients可知，$c$处的系数为$a_n = f^{(n)}(c)/n!$，因此在每一点处的级数是$f$该点的泰勒级数。

## 移动中心

下一个定理的证明把每一项幂$(z - c)^n$按新中心展开，并以另一种顺序相加各项。

::: lemma lem:cps-double-series (双重级数)
设$u_{n,k}$是复数，其中$n, k \ge 0$，且$\sum_n \sum_k |u_{n,k}| < \infty$。则下面所有内层求和都绝对收敛，且
$$ \sum_{n=0}^{\infty} \sum_{k=0}^{\infty} u_{n,k} = \sum_{k=0}^{\infty} \sum_{n=0}^{\infty} u_{n,k} . $$
:::

::: proof
对于每一项$|u_{n,k}| \ge 0$，每个迭代和等于有限和$S$在有限集合$\sum_{(n,k) \in F} |u_{n,k}|$上的上确界$F$。设$A$和$B$分别为左右两边，设$\varepsilon > 0$。选取一个有限集合$F$，满足$\sum_{F} |u_{n,k}| > S - \varepsilon$。则$A - \sum_F u_{n,k}$是位于$F$外部各项的迭代和，其模不超过$S - \sum_F |u_{n,k}| < \varepsilon$。同样的结论也适用于$B$，因此$|A - B| < 2\varepsilon$，且$A = B$。
:::

::: lean lem:cps-double-series
:::

::: theorem thm:cps-recentering (幂级数在其圆盘内是解析的。)
设$f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n$的半径为$R > 0$，且设$|b - c| = r < R$。则
$$ f(z) = \sum_{k=0}^{\infty} b_k (z - b)^k \quad \text{for } |z - b| < R - r , \qquad b_k = \sum_{n=k}^{\infty} \binom{n}{k} a_n (b - c)^{n-k} = \frac{f^{(k)}(b)}{k!} . $$ {#eq:cps-recentering}
所以$f$在其收敛圆盘上是解析的。
:::

::: proof
设 $|z - b| = s < R - r$。二项式公式给出
$$ a_n (z - c)^n = a_n \big( (z - b) + (b - c) \big)^n = \sum_{k=0}^{n} \binom{n}{k} a_n (b - c)^{n-k} (z - b)^k . $$
令$k \le n$时$u_{n,k} = \binom{n}{k} a_n (b - c)^{n-k} (z - b)^k$，$k > n$时$u_{n,k} = 0$。则
$$ \sum_n \sum_k |u_{n,k}| = \sum_n |a_n| (r + s)^n < \infty , $$
因为$r + s < R$，而且级数在其圆盘内部绝对收敛（@thm:cps-cauchy-hadamard）。由@lem:cps-double-series，我们可以先对$n$求和，得到$f(z) = \sum_k b_k (z - b)^k$。$b_k$的级数作为双重级数的一部分绝对收敛。新级数的收敛半径至少为$R - r$，因此由@prop:cps-coefficients得$b_k = f^{(k)}(b)/k!$。
:::

::: lean thm:cps-recentering
:::

关于$b$的真实半径可能大于$R - r$。@fig:cps-recentering展示了$f(z) = 1/(1 - z)$的情形，其中$c = 0$、$R = 1$、$b = -1/2$。这里
$$ \frac{1}{1 - z} = \frac{1}{\frac32 - (z + \frac12)} = \sum_{k=0}^{\infty} \left( \frac23 \right)^{k+1} \left( z + \frac12 \right)^k , $$
半径为$3/2$，而定理仅保证$1/2$。

::: figure fig:cps-recentering {fig=n5-cps-recentering width=0.65}
$\sum z^n = 1/(1 - z)$的收敛圆盘$|z| < 1$，@thm:cps-recentering对$b = -\frac12$所保证的圆盘$|z + \frac12| < \frac12$，以及关于$b$的级数的真实圆盘$|z + \frac12| < \frac32$。单位圆和大圆都经过极点$1$，小圆在$-1$处与单位圆相切。
:::

## 和、积与商

::: proposition prop:cps-analytic-operations (解析函数的运算)
设$f$和$g$在$c$处解析。则$f + g$和$f g$在$c$处解析。若$g(c) \ne 0$，则$1/g$和$f/g$在$c$处解析。
:::

::: proof
在同一个圆盘$|z - c| < r$上取$f$和$g$的级数。它们的和是$f + g$的级数，它们的柯西乘积是$f g$的级数（@thm:cauchy-product）。

对于商，设$g(z) = \sum b_n (z - c)^n$且$b_0 = g(c) \ne 0$，记$g = b_0 (1 - u)$，$u(z) = -\sum_{n \ge 1} (b_n / b_0) (z - c)^n$。设$v(t) = \sum_{n \ge 1} |b_n / b_0| t^n$，取$\rho > 0$使$v(\rho) < 1$。当$|z - c| < \rho$时，有$|u(z)| < 1$，且
$$ \frac{1}{g(z)} = \frac{1}{b_0} \sum_{m=0}^{\infty} u(z)^m . $$
每一个$u^m$都是一个幂级数，其系数的模不超过$v^m$的对应项。由于$\sum_m v(|z - c|)^m < \infty$，@lem:cps-double-series使我们能够合并$z - c$的幂，从而得到$1/g$的幂级数。然后$f/g = f \cdot (1/g)$。
:::

::: lean prop:cps-analytic-operations
:::

所以有理函数在分母不为$0$的地方是解析的；且由@thm:cps-recentering可知，$e^z$、$\sin z$和$\cos z$在$\mathbb{C}$上解析。

::: example ex:cps-log-analytic (主对数是解析的)
设$c$位于割平面$\mathbb{C}^-$中。对于$|z - c| < |c|$，置
$$ F(z) = \operatorname{Log} c + \sum_{n=1}^{\infty} \frac{(-1)^{n-1}}{n c^n} (z - c)^n . $$
由@thm:cps-holomorphic及几何级数可知，$F'(z) = 1/z$。设$D$为以$c$为中心、半径等于$c$到割线$(-\infty, 0]$的距离的圆盘。它为凸集且位于$\mathbb{C}^-$内。在$D$上，函数$F - \operatorname{Log}$的导数为$0$，且在$c$处为零，因此$F = \operatorname{Log}$在$D$上成立（@thm:hol-zero-derivative）。所以$\operatorname{Log}$在割平面内是解析的。
:::

::: corollary cor:cps-analytic-holomorphic (解析函数是全纯的)
开集$U$上的解析函数在$U$上全纯，并且它的所有导数都在$U$上解析。在每一点$c \in U$，它的幂级数就是它的泰勒级数$\sum_n f^{(n)}(c) (z - c)^n / n!$。
:::

::: proof
由@thm:cps-holomorphic可知，$f$在每个$c \in U$处是复可微的，且$f'$是在$c$附近的导数级数，仍是以$c$为展开中心的幂级数。归纳法与@prop:cps-coefficients可得其余部分。
:::

::: lean cor:cps-analytic-holomorphic
:::

第4章证明了逆命题。在实数轴上，逆命题不成立（@pit:cps-real-series）。

::: check chk:cps-analytic
1. 将 $1/(1 - z)$在 $b = i$处展开，并求新级数的收敛半径。
2. 使用@eq:cps-recentering求$e^z$在点$b$处的级数展开。
3. $1/(1 + z^2)$ 在 $\mathbb{C} \setminus \{i, -i\}$ 上是否解析？为什么？
:::
