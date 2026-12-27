---
title: 切比雪夫极小极大问题
---

设 $0 < a < b$，并假设 $A$的特征值位于 $[a, b]$。由 @eq:cgm-minmax，
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le E_k(a, b) = \min_{p \in \mathcal{P}_k^0} \max_{a \le x \le b} \lvert p(x) \rvert . $$ {#eq:cgm-ek}
第九章为这个问题给出了一个很好的候选者，即@eq:cit-chebyshev-p。第九章指出它是最优的，并把证明留给了@exr:cit-chebyshev-optimal；我们在这里给出证明，并说明唯一性。

## 里程碑

设$T_k$为$k$次切比雪夫多项式（@def:bap-chebyshev-t），因此$T_k(\cos t) = \cos k t$。令
$$ \kappa = \frac{b}{a} , \qquad \gamma = \frac{b + a}{b - a} = \frac{\kappa + 1}{\kappa - 1} , \qquad s(x) = \frac{b + a - 2x}{b - a} . $$
映射$s$把$[a, b]$映到$[-1, 1]$上，并反转顺序，还把 0 映到$\gamma > 1$。在本节中，$b$是区间的终点，而不是右端点。C1 和第九章用$\sigma$表示我们称为$\gamma$的量。缩放后的多项式是
$$ p^{*}_k(x) = \frac{T_k(s(x))}{T_k(\gamma)} . $$ {#eq:cgm-pstar}
@fig:cgm-chebyshev-scaled画出了$k = 3$和$k = 6$的图。

::: figure fig:cgm-chebyshev-scaled {fig=c3-cgm-chebyshev-scaled width=0.85}
$[a, b] = [1, 10]$上缩放后的多项式$p^{*}_3$和$p^{*}_6$。两者都经过$(0, 1)$，并在$[1, 10]$上的一对$\pm M$之间摆动，其中$M = 1/T_k(\gamma) = 0.2750$（$k = 3$），而$0.0393$（$k = 6$）。
:::

当$x \ge 1$时，多项式$T_k$有闭式表达。

::: proposition prop:cgm-cosh-form (区间外的切比雪夫多项式)
对于$\lvert x \rvert \ge 1$，
$$ T_k(x) = \tfrac12 \Bigl( \bigl( x + \sqrt{x^{2} - 1} \bigr)^{k} + \bigl( x - \sqrt{x^{2} - 1} \bigr)^{k} \Bigr) , $$ {#eq:cgm-cosh}
而对于$x \ge 1$，这是$\cosh(k \operatorname{arccosh} x)$，如同C1（@eq:bap-chebyshev-outside）。
:::

::: proof
设$w_{\pm} = x \pm \sqrt{x^{2} - 1}$是方程$w^{2} - 2 x w + 1 = 0$的根。于是$w_{\pm}^{k + 1} = 2 x w_{\pm}^{k} - w_{\pm}^{k - 1}$，且@eq:cgm-cosh的右边满足递推关系$T_{k + 1} = 2 x T_k - T_{k - 1}$。当$k = 0$时它等于 1，当$k = 1$时它等于$x$，$T_0$和$T_1$也是如此。对于$x = \cosh t$（$t \ge 0$），有$w_{\pm} = e^{\pm t}$，右边为$\cosh k t$。
:::

::: theorem thm:cgm-chebyshev-minmax (切比雪夫最值定理)
设 $0 < a < b$、$\kappa = b/a$ 和 $\sigma = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$。则
$$ E_k(a, b) = \frac{1}{T_k(\gamma)} = \frac{2}{\sigma^{k} + \sigma^{-k}} , $$ {#eq:cgm-minmax-value}
并且@eq:cgm-pstar中的$p^{*}_k$是$\mathcal{P}_k^0$中唯一使最小值达到的多项式。
:::

证明分为四个步骤。设 $M = 1/T_k(\gamma)$。

::: proof
第 1 步：交错。$p^{*}_k(0) = 1$，在$[-1, 1]$上$\lvert T_k \rvert \le 1$，所以在$[a, b]$上$p^{*}_k \in \mathcal{P}_k^0$且$\lvert p^{*}_k \rvert \le M$。在$k + 1$个点
$$ x_j = \tfrac{b + a}{2} - \tfrac{b - a}{2} \cos \tfrac{j \pi}{k} , \qquad j = 0, 1, \dots, k , $$
有$s(x_j) = \cos(j \pi / k)$，所以$p^{*}_k(x_j) = (-1)^j M$。最大值的符号交替出现，从$x_0 = a$到$x_k = b$。

第 2 步：没有多项式能做得更好。设$p \in \mathcal{P}_k^0$，在$[a, b]$上$\lvert p \rvert < M$，并设$d = p^{*}_k - p$。那么$(-1)^j d(x_j) = M - (-1)^j p(x_j) > 0$，所以$d$在$x_{j - 1}$和$x_j$之间变号，并在$(a, b)$中有$k$个零点。又因为$d(0) = 1 - 1 = 0$，且$0 < a$，所以$d$在$k + 1$处有零点，其次数至多为$k$，且$d = 0$，这与$d(x_0) > 0$矛盾。因此$E_k(a, b) = M$。

步骤3：公式。由@prop:cgm-cosh-form，得$T_k(\gamma) = \tfrac12 \bigl( (\gamma + \sqrt{\gamma^{2} - 1})^{k} + (\gamma - \sqrt{\gamma^{2} - 1})^{k} \bigr)$。

第 4 步：$\gamma$处的值。由$\gamma = (\kappa + 1)/(\kappa - 1)$得$\gamma^{2} - 1 = 4 \kappa / (\kappa - 1)^{2}$，所以
$$ \gamma + \sqrt{\gamma^{2} - 1} = \frac{\kappa + 2 \sqrt{\kappa} + 1}{\kappa - 1} = \frac{\sqrt{\kappa} + 1}{\sqrt{\kappa} - 1} = \frac{1}{\sigma} . $$
两个根$w_{\pm}$的乘积为1，所以$\gamma - \sqrt{\gamma^{2} - 1} = \sigma$，且$T_k(\gamma) = (\sigma^{-k} + \sigma^{k})/2$。

唯一性。设$p \in \mathcal{P}_k^0$，在$[a, b]$上$\lvert p \rvert \le M$，并设$P(y) = T_k(\gamma) \, p(x)$，其中$y = s(x)$。那么$P$的次数至多为$k$，在$[-1, 1]$上$\lvert P \rvert \le 1$，且$P(\gamma) = T_k(\gamma)$。对点$y_j = \cos(j \pi / k)$用拉格朗日多项式$\ell_j$插值：
$$ P(y) = \sum_{j = 0}^{k} P(y_j) \ell_j(y) , \qquad T_k(y) = \sum_{j = 0}^{k} (-1)^j \ell_j(y) . $$
对于$y > 1$，$\ell_j(y) = \prod_{i \ne j} (y - y_i)/(y_j - y_i)$的符号是$(-1)^j$，因为对所有满足$i < j$的$j$个指标，都有$y_i > y_j$。所以$P(y) \le \sum_j \lvert \ell_j(y) \rvert = T_k(y)$，且仅当对所有$j$都有$P(y_j) = (-1)^j$时取等号。在$y = \gamma$处取等号，所以$P$和$T_k$在$k + 1$个点上相同，即$P = T_k$和$p = p^{*}_k$。
:::

@fig:cgm-equioscillation展示了$k = 3$的第 2 步。一个在交错点前$k$个点处绝对值更小的竞争多项式，必定在它们之间穿过$p^{*}_3$。此时差值已没有零点可用，该竞争多项式无法在$b$处保持较小。

::: figure fig:cgm-equioscillation {fig=c3-cgm-equioscillation width=0.85}
$[1, 10]$上缩放后的多项式$p = p^{*}_3$在点 1、3.25、7.75 和 10 处与$\pm M$接触，且符号交替。竞争多项式$q = p - x(x - 2)(x - 7)/1000$也满足$q(0) = 1$。它在前三个点处的绝对值小于$M$，在 2 和 7 处穿过$p$，并在 10 处绝对值大于$M$。
:::

不等式$P(y) \le T_k(y)$对于$y \ge 1$是Mathlib中关于有界多项式导数的一个定理的零阶导数情形。@exr:cgm-lean在Lean中推导了它。

## CG 的界

::: corollary cor:cgm-kappa-bound (CG 的切比雪夫界)
设$A$为对称正定矩阵，其最大和最小特征值分别为$\lambda_1$和$\lambda_n$，$\kappa = \lambda_n / \lambda_1 > 1$，$\sigma$如@eq:cgm-sigma所定义。则
$$ \lVert e_k \rVert_A \le \frac{2}{\sigma^{k} + \sigma^{-k}} \lVert e_0 \rVert_A \le 2 \sigma^{k} \lVert e_0 \rVert_A . $$ {#eq:cgm-bound}
:::

::: proof
把@eq:cgm-ek应用于$[a, b] = [\lambda_1, \lambda_n]$和@thm:cgm-chebyshev-minmax。第二个不等式去掉了分母中的$\sigma^{k}$。
:::

这是 C1 中的@thm:itm-cg-chebyshev，并具有最佳常数。由@thm:cgm-chebyshev-minmax可知，任何只利用区间$[\lambda_1, \lambda_n]$的论证都无法给出更小的界。第一种形式比$2\sigma^{k}$小，其因子为$1 + \sigma^{2k}$，这只在最初几步中才有影响。

## 步数估计

多少步能使误差小于容差 $\varepsilon$？

::: proposition prop:cgm-steps (达到给定容差所需的步数)
如果 $k \ge \tfrac12 (\sqrt{\kappa} + 1) \ln(2 / \varepsilon)$，那么 $2 \sigma^{k} \le \varepsilon$。
:::

::: proof
令$\sigma = 1 - t$，其中$t = 2/(\sqrt{\kappa} + 1)$。由$\ln(1 - t) \le -t$得$\sigma^{k} \le e^{-k t} \le \varepsilon / 2$。
:::

当$\kappa = 100$且$\varepsilon = 10^{-6}$时，$\sigma = 9/11$，该规则要求 80 步。界$2\sigma^{k}$本身从第 73 步起就低于$10^{-6}$，因为$\ln(11/9) = 0.2007$大于$t = 2/11$。这个规则简单可靠，它说明步数大致按$\sqrt{\kappa}$增长。

::: algorithm alg:cgm-chebyshev-bound (切比雪夫界与步数)
1. $\sigma \leftarrow (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$, $\ s \leftarrow \sigma^{k}$
2. 上界 $\leftarrow 2 s / (1 + s^{2})$
3. 步数 $\leftarrow \lceil \tfrac12 (\sqrt{\kappa} + 1) \ln(2/\varepsilon) \rceil$
:::

函数`ChebyshevBound`和`Steps`计算这些量，`BoundSteps`找出第一个满足$2\sigma^{k} \le \varepsilon$的$k$。最陡下降法在最坏情况下每步最多把能量范数减小$(\kappa - 1)/(\kappa + 1)$（@sec:itm-descent），因此其步数大致按$\kappa$增长。@fig:cgm-rate比较了这两种方法。

::: figure fig:cgm-rate {fig=c3-cgm-rate width=0.85}
(a) CG 的速率$\sigma$和最陡下降法的速率$(\kappa - 1)/(\kappa + 1)$随$\kappa$的变化。(b) @prop:cgm-steps给出的 CG 达到容差$10^{-6}$所需步数，以及最陡下降法界的比较：当$\kappa = 100$时 CG 为 80 步，最陡下降法为 691 步；当$\kappa = 10^{4}$时分别为 733 步和 69078 步。
:::

## N3 中的切比雪夫多项式 {#sec:cgm-link-n3 link=N3}

本节把极小极大问题与 N3 的逼近理论联系起来。令$p(x) = 1 - x q(x)$，其中$q$的次数小于$k$。那么$E_k(a, b)$是常数 1 在区间$[a, b]$上按一致范数到函数$x q(x)$所成空间的距离。这个空间的维数是$k$，其中任何非零函数在$[a, b]$中至多有$k - 1$个零点，因为$a > 0$。N3 证明了多项式的切比雪夫等振荡定理（@thm:sw-equioscillation）。同样的刻画也适用于任何维数为$k$、且非零函数在区间内至多有$k - 1$个零点的空间，用$k + 1$个点；而本空间正是这样的空间。由@prop:sw-chebyshev-minimal可知，$T_k / 2^{k - 1}$是$k$次首一多项式，在$[-1, 1]$上具有最小的最大 abs 值；这里的归一化条件改在$\gamma$处给出。几何速率$\sigma^{k}$来自$1/x$在$[a, b]$附近解析。

::: check chk:cgm-chebyshev
1. 求$p^{*}_2$在$[a, b] = [1, 9]$上的交错点，以及值$M$。
2. 为什么证明的第2步需要$0 < a$？
3. 证明 $T_k(\gamma) \ge \tfrac12 \sigma^{-k}$。
:::
