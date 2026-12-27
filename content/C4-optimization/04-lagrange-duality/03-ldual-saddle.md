---
title: 鞍点与极小极大值
---

原问题和对偶问题都可以用拉格朗日函数来写。原问题的约束在对价格取上确界时消失。

::: proposition prop:ldual-sup-lagrange (原问题写成上确界)
对于$x \in D$，
$$ \sup_{\lambda \ge 0, \, \nu} \mathcal{L}(x, \lambda, \nu) = \begin{cases} f(x) & \text{if } x \text{ is feasible,} \\ +\infty & \text{otherwise.} \end{cases} $$
所以 $p^* = \inf_{x \in D} \sup_{\lambda \ge 0, \nu} \mathcal{L}(x, \lambda, \nu)$ 和 $d^* = \sup_{\lambda \ge 0, \nu} \inf_{x \in D} \mathcal{L}(x, \lambda, \nu)$。
:::

::: proof
若对某个$i$有$g_i(x) > 0$，令$\lambda_i \to \infty$，其余价格取$0$。若$h_j(x) \ne 0$，令$\nu_j \to \pm\infty$，符号与$h_j(x)$相同。两种情况下都有$\mathcal{L} \to +\infty$。若$x$可行，则对每个$\lambda_i g_i(x) \le 0$、每个$h_j(x) = 0$都有相应不等式，所以$\mathcal{L}(x, \lambda, \nu) \le f(x)$，且可在$\lambda = 0$处取等号。$d^*$的公式就是$q$的定义。
:::

::: lean prop:ldual-sup-lagrange
:::

所以，原问题是让最小化者先动，对手再选价格。对偶问题是让价格先动。弱对偶性说明，后动永远不会更差；这对任意二元函数都成立。

::: proposition prop:ldual-minimax-inequality (极小极大不等式)
设$X$和$Y$为任意集合，$F \colon X \times Y \to \mathbb{R}$。则
$$ \sup_{y \in Y} \inf_{x \in X} F(x, y) \le \inf_{x \in X} \sup_{y \in Y} F(x, y) . $$
:::

::: proof
对所有 $x' \in X$ 和 $y' \in Y$，都有 $\inf_x F(x, y') \le F(x', y') \le \sup_y F(x', y)$。左边与 $x'$ 无关，右边与 $y'$ 无关。在左边取关于 $y'$ 的上确界，在右边取关于 $x'$ 的下确界。
:::

::: lean prop:ldual-minimax-inequality
:::

## 鞍点

极小极大不等式中的等号成立，且两边的最小值和最大值都能取到，意义是存在一对点，在此处任何一方都不想动。

::: definition def:ldual-saddle-point (拉格朗日函数的鞍点)
拉格朗日函数的一个**鞍点**是三元组 $(x^*, \lambda^*, \nu^*)$，满足 $x^* \in D$ 和 $\lambda^* \ge 0$，使得
$$ \mathcal{L}(x^*, \lambda, \nu) \le \mathcal{L}(x^*, \lambda^*, \nu^*) \le \mathcal{L}(x, \lambda^*, \nu^*) \quad \text{for all } x \in D , \ \lambda \ge 0 , \ \nu . $$ {#eq:ldual-saddle}
:::

::: lean def:ldual-saddle-point
:::

点$x^*$使$\mathcal{L}(\cdot, \lambda^*, \nu^*)$最小，价格$(\lambda^*, \nu^*)$使$\mathcal{L}(x^*, \cdot, \cdot)$最大。N2 中的鞍点形状相同：在某些方向上是最小，在另一些方向上是最大，但那里是光滑函数的临界点。这里的两组变量各自扮演固定角色，不需要求导。

::: theorem thm:ldual-saddle (鞍点与零间隙)
一个三元组$(x^*, \lambda^*, \nu^*)$是拉格朗日函数的鞍点，当且仅当$x^*$是原问题的最优解，$(\lambda^*, \nu^*)$是对偶问题的最优解，且$p^* = d^*$。
:::

::: proof
设$(x^*, \lambda^*, \nu^*)$为一个鞍点。由@eq:ldual-saddle的第一个不等式，$\mathcal{L}(x^*, \cdot, \cdot)$关于价格的值的上确界是有限数$\mathcal{L}(x^*, \lambda^*, \nu^*)$。由@prop:ldual-sup-lagrange，$x^*$可行，且该数为$f(x^*)$。由第二个不等式，$q(\lambda^*, \nu^*) = \mathcal{L}(x^*, \lambda^*, \nu^*)$。所以$q(\lambda^*, \nu^*) = f(x^*)$，而@cor:ldual-certificate给出这三个结论。反过来见@exr:ldual-saddle-proof。
:::

::: lean thm:ldual-saddle
:::

@fig:ldual-saddle展示了运行示例@eq:ldual-running的鞍点与等值线的交点。$(x^*, \lambda^*) = (2, 2)$也是N2意义下的鞍点，它是$\mathcal{L}$的临界点，但不是局部极值点。但在$\lambda$上的最大值并不严格。约束是有效的，所以$g(2) = 0$；在直线$x = 2$上，函数$\mathcal{L}(2, \lambda) = 5 + \lambda g(2) = 5$是常数。

::: figure fig:ldual-saddle {fig=c4-ldual-saddle width=0.75}
$\mathcal{L}(x, \lambda) = x^2 + 1 + \lambda (x - 2)(x - 4)$在水平$3, 4, 5, 6$和$7$处的等值线。强调色标出的等值线$\mathcal{L} = 5$由直线$x = 2$和曲线$\lambda = (x + 2)/(4 - x)$组成，二者在鞍点$(2, 2)$处相交。沿直线$\lambda = 2$，函数$3(x - 2)^2 + 5$在$x = 2$处取得最小值。
:::

## 游戏

博弈。极小极大不等式最初是关于博弈的命题。两名玩家同时选择。行玩家从$m \times n$矩阵$A$中选择一行$i$，列玩家选择一列$j$，列玩家向行玩家支付$A_{ij}$。行玩家希望支付额大，列玩家希望支付额小。混合策略是概率向量：行玩家的为$y \in \Delta_m$，列玩家的为$x \in \Delta_n$，期望支付为$\langle y, Ax \rangle$。

如果行玩家先公布$y$，列玩家会选择最好的$x$来回应，行玩家能确保得到$\max_y \min_x \langle y, Ax \rangle$。如果列玩家先公布，支付为$\min_x \max_y \langle y, Ax \rangle$。由@prop:ldual-minimax-inequality，第一个数不超过第二个数。

::: theorem thm:ldual-von-neumann (冯·诺依曼极小极大定理)
对每个实数$m \times n$矩阵$A$，
$$ \max_{y \in \Delta_m} \min_{x \in \Delta_n} \langle y, Ax \rangle = \min_{x \in \Delta_n} \max_{y \in \Delta_m} \langle y, Ax \rangle . $$
:::

::: lean thm:ldual-von-neumann
:::

最大值和最小值都存在，因为单纯形是紧集，且函数是连续的。J. von Neumann于1928年证明了这一定理[@vonneumann1928a]。第5章把它作为两个线性规划的对偶性再次证明，@exr:ldual-von-neumann则用分离超平面来证明。这个共同值就是博弈的值。每位玩家都有能保证该值的策略，先公布策略并不会帮到对手。

*猜硬币。* 每位玩家展示一枚硬币。如果两枚硬币相同，列玩家支付$1$；否则行玩家支付$1$。因此$A$的两行是$(1, -1)$和$(-1, 1)$。在纯策略下，$\max_i \min_j A_{ij} = -1$和$\min_j \max_i A_{ij} = 1$，两者相差$2$：先公布策略的玩家会输。在混合策略下，设行玩家出示正面的概率为$s$，列玩家出示正面的概率为$r$。期望支付为
$$ F(s, r) = sr + (1 - s)(1 - r) - s(1 - r) - (1 - s) r = (2s - 1)(2r - 1) . $$
给定固定的$s$，列玩家可以使其达到$-\lvert 2s - 1 \rvert$，所以行玩家最多能保证$0$，此时$s = \frac12$。同样，列玩家可以保证$0$，此时$r = \frac12$。博弈的值是$0$，$(\frac12, \frac12)$是$F$的一个鞍点，见@fig:ldual-pennies。

::: figure fig:ldual-pennies {fig=c4-ldual-pennies width=0.6}
匹配硬币的期望支付$F(s, r) = (2s - 1)(2r - 1)$在正方形$[0, 1]^2$上。它在两个着色方格上为正，那里行玩家获利。等值线$F = \pm \frac14$和$F = \pm \frac12$是双曲线，等值线$F = 0$是经过鞍点$(\frac12, \frac12)$的两条直线。
:::

::: check chk:ldual-saddle
设$F(x, y) = \sin(x + y)$定义在$\mathbb{R} \times \mathbb{R}$上。计算极小极大不等式的两边。
:::
