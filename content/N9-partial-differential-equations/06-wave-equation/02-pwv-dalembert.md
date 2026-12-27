---
title: 达朗贝尔公式
---

## 存在性、唯一性与对数据的依赖性

我们寻找@eq:pwv-two-waves中的$F$和$G$，使其满足无限长弦上的数据。在$t = 0$处需要$F + G = g$和$c(F' - G') = h$。第二个条件给出$F - G = \frac1c H$，其中$H$是$h$的原函数。因此得到$F = \frac12 g + \frac{1}{2c} H$和$G = \frac12 g - \frac{1}{2c} H$。两个波的和就是下一个定理的公式。

::: theorem thm:pwv-dalembert (达朗贝尔公式)
设$c > 0$、$g \in C^2(\mathbb{R})$和$h \in C^1(\mathbb{R})$。令
$$ u(x, t) = \frac{g(x + ct) + g(x - ct)}{2} + \frac{1}{2c} \int_{x - ct}^{x + ct} h(y) \, dy . $$ {#eq:pwv-dalembert}

1. 函数$u$在$\mathbb{R}^2$上属于$C^2$类，并且满足$u_{tt} = c^2 u_{xx}$，其中$u(x, 0) = g(x)$、$u_t(x, 0) = h(x)$。
2. 设$T > 0$。在$\mathbb{R} \times [0, T]$上，不存在具有这些数据且属于$C^2$类的其他解。
3. 设$\tilde u$是数据$\tilde g \in C^2(\mathbb{R})$和$\tilde h \in C^1(\mathbb{R})$对应的解。那么当$0 \le t \le T$，对所有$x$，
$$ |u(x, t) - \tilde u(x, t)| \le \sup_{\mathbb{R}} |g - \tilde g| + T \sup_{\mathbb{R}} |h - \tilde h| . $$ {#eq:pwv-stability}
:::

::: lean thm:pwv-dalembert
:::

@eq:pwv-dalembert就是**达朗贝尔公式**。N8 中有速度$c = 1$的公式（@prop:fpde-dalembert）。这里的$[0, T]$上估计，以及下面只连续数据的部分是新的。

::: proof
*第一部分。* 上面的函数$F$和$G$都属于$C^2$类，因为$H' = h$属于$C^1$类。所以$u = F(x + ct) + G(x - ct)$属于$C^2$类并满足该方程。在$t = 0$处有$u = F + G = g$和$u_t = c(F' - G') = H' = h$。

*第二部分.* 设$w$为两个解的差。它在$\mathbb{R} \times [0, T]$上属于类$C^2$，且满足具有$w = w_t = 0$在$t = 0$处的方程。函数$v = w_t + cw_x$属于类$C^1$，并由@eq:pwv-factors得$v_t - cv_x = 0$。因此，$s \mapsto v(x + ct - cs, s)$的导数在$[0, t]$上为$0$，且
$$ v(x, t) = v(x + ct, 0) = w_t(x + ct, 0) + cw_x(x + ct, 0) = 0 . $$
因此 $w_t + cw_x = 0$。现在 $s \mapsto w(x - ct + cs, s)$ 的导数是 $0$，且 $w(x, t) = w(x - ct, 0) = 0$。

*第三部分.* 由线性性，$u - \tilde u$可表示为@eq:pwv-dalembert，其中$g - \tilde g$和$h - \tilde h$。两个值的平均值不超过上确界。积分区间长度为$2ct$，因此第二项至多为$\frac{2ct}{2c} \sup|h - \tilde h|$，且$t \le T$。
:::

唯一性的证明可追溯到两条线回到$t = 0$。它仅使用这些线条附近的解，因此无需对大$|x|$时$u$的增长提出条件。第3部分中的因子$T$是必需的：对于$g = 0$和$h = 1$，解为$u = t$。

::: example ex:pwv-initial-speed (区间内的初速度 1)
设$c = 1$和$g = 0$，设$h = 1$在$[-1, 1]$上，其余部分在$h = 0$上。该公式给出$[x - t, x + t]$在$[-1, 1]$内部分长度的一半。对于$t < 1$，这在中间部分$|x| \le 1 - t$中为$u = t$。对于$t \ge 1$，我们有
$$ u(x, t) = \begin{cases} 1 & \text{if } |x| \le t - 1 , \\ \frac12 (1 + t - |x|) & \text{if } t - 1 \le |x| \le t + 1 , \\ 0 & \text{if } |x| \ge t + 1 . \end{cases} $$
例如 $u(3, 2) = 0$、$u(3, 3) = \frac12$ 和 $u(3, 4) = 1$。位于 $x = 3$ 处的弦在时间 $2$ 前保持静止，直到时间 $4$ 时上升至最高点，之后便停留在高度 $1$，不再返回。波经过后，高度变为 $\frac12 \int_{\mathbb{R}} h$。
:::

## 不平滑的数据

这个例子中的速度$h$出现跃变，拨动弦的形状存在尖点。该定理不涵盖此类数据。公式在何种意义上能为它们提供解？

::: proposition prop:pwv-generalized (连续数据) {lean="none: Mathlib has no weak or generalized solutions of the wave equation with continuous data"}
设$g$和$h$在$\mathbb{R}$上连续，且$u$由@eq:pwv-dalembert在$t \ge 0$上给出。

1. 设$g_k \in C^2(\mathbb{R})$和$h_k \in C^1(\mathbb{R})$在$g_k \to g$和$h_k \to h$上一致成立，于每个有界区间上。则这些数据对应的解$u_k$趋近于$u$，于$\mathbb{R} \times [0, \infty)$的每个有界子集上一致成立。
2. 这样的$g_k$和$h_k$存在。
:::

::: proof
对于具有$|x| \le R$和$0 \le t \le T$的点，公式仅使用$I = [-R - cT, R + cT]$的数据。如同定理第3部分所述，$|u_k - u| \le \max_I |g_k - g| + T \max_I |h_k - h|$那里一样，这趋近于$0$。对于第2部分，令$g_k(x)$为双重平均值$k^2 \int_0^{1/k} \int_0^{1/k} g(x + y + z) \, dy \, dz$和$h_k(x) = k \int_0^{1/k} h(x + y) \, dy$。这些函数属于$C^2$类和$C^1$类。它们在有界区间上一致收敛，因为$g$和$h$在紧区间上是一致连续的。
:::

所以$u$是解的极限，且与数据如何平滑无关。我们称$u$为数据$g$和$h$的*广义解*。它连续，并在$t = 0$处等于$g$，但不一定具有方程中的导数。即使$u_t(x, 0) = h(x)$在$g$的角点处也会失效，因为$\frac{1}{2t}\big( g(x + ct) + g(x - ct) - 2g(x) \big)$未必趋近于$0$。若$h$有界且仅有有限个跳跃，则对合适的有界$h_k$，积分仍收敛，我们使用相同的术语。

## 影响域与影响范围

::: definition def:pwv-domains (依赖域，影响范围)
设 $t > 0$。点 $(x, t)$ 的**依赖域**是直线 $t = 0$ 上的区间 $[x - ct, x + ct]$。集合 $K \subseteq \mathbb{R}$ 在直线 $t = 0$ 上的**影响范围**是所有满足 $t \ge 0$ 且对某个 $y \in K$ 有 $|x - y| \le ct$ 的 $(x, t)$。
:::

::: lean def:pwv-domains
:::

@fig:pwv-domains展示了这两点。值$u(x, t)$只依赖于依赖域中的数据。如果$g$和$h$在$K$之外为$0$，则$u = 0$在$K$的影响范围之外也成立。所以没有信号比$c$更快。

::: figure fig:pwv-domains {fig=n9-pwv-domains width=0.95}
速度是 $c = 1$。（a）$(3, 2)$ 的依赖域是 $[1, 5]$。（b）$[1, 2]$ 的影响范围位于两条线 $x = 1 - t$ 和 $x = 2 + t$ 之间。
:::

（a）部分的三角形在更强的意义下属于点$(3, 2)$。其中每一点的依赖域都位于$[1, 5]$内。因此，$[1, 5]$上的数据决定了整个三角形内的$u$。

## 平行四边形法则

::: proposition prop:pwv-parallelogram (平行四边形法则）{lean="none: 需要一般解 F(x + ct) + G(x - ct)) of the wave equation on an open set, which Mathlib does not have"}
设$W \subseteq \mathbb{R}^2$为开集且$u \in C^2(W)$。则$u$在$W$上是$u_{tt} = c^2 u_{xx}$的解，当且仅当
$$ u(x, t) + u\big( x + c(\alpha - \beta), \, t + \alpha + \beta \big) = u(x + c\alpha, \, t + \alpha) + u(x - c\beta, \, t + \beta) $$ {#eq:pwv-parallelogram}
对所有$\alpha, \beta > 0$和$(x, t)$，只要以这四个顶点为角点的闭合平行四边形位于$W$内。
:::

平行四边形的边是直线$x \pm ct = \text{const}$的一部分，如图@fig:pwv-parallelogram所示。对于$u = F(x + ct)$，两组顶点具有相等的值，规则成立。$G(x - ct)$也是如此。@exr:pwv-parallelogram要求证明两个方向。

::: figure fig:pwv-parallelogram {fig=n9-pwv-parallelogram width=0.6}
@eq:pwv-parallelogram的规则适用于$c = 1$、$(x, t) = (2, 0.5)$、$\alpha = 1.5$和$\beta = 1$。两个填点上的数值之和等于两个空点上的数值之和。
:::

规则中没有出现导数，因此仅连续的函数即可满足该规则。广义解确实如此：规则从$u_k$过渡到极限。我们再次使用该规则来处理Leapfrog方案。

::: check chk:pwv-dalembert
1. 设 $c = 2$，$g(x) = x^2$ 和 $h(x) = x$。求 $u$，并检验方程和数据。
2. 数据位于$0$之外$[-1, 1]$，且$c = 1$。在哪些时刻绳子可以移动至$x = 10$，如果$h = 0$？如果$h \ne 0$？
3. 两个问题的数据$g$至多相差$0.01$，数据$h$至多相差$0.02$。在时间$5$时，解最多能相差多少？
:::
