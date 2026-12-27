---
title: 自协调性
---

障碍法的每次中心化都是一次阻尼牛顿迭代。关于其步数的界@thm:qnwt-damped包含Hessian矩阵的常数$\mu$、$M$和$L$，而这些常数依赖于坐标。障碍函数则没有这样的常数：它的Hessian在边界处发散。Y. Nesterov 和 A. Nemirovski 找到了正确的函数类[@nesterov1994]。其条件把三阶导数与二阶导数联系起来，且在坐标变换下两边以同样方式变化。

::: definition def:ipm-self-concordant (自协调函数)
设$f$在开凸集$D \subseteq \mathbb{R}^n$上为凸函数且属于类$C^3$。则$f$是**自共轭**的，当且仅当对任意$x \in D$和$v \in \mathbb{R}^n$，函数$\phi(s) = f(x + sv)$满足
$$ \lvert \phi'''(s) \rvert \le 2 \, \phi''(s)^{3/2} $$ {#eq:ipm-self-concordant}
对所有满足$x + sv \in D$的$s$。
:::

::: lean def:ipm-self-concordant
:::

线性函数和凸二次函数是自协调的，因为$\phi''' = 0$。对$\phi(s) = -\log s$，得到$\phi'' = 1/s^2$和$\phi''' = -2/s^3$，所以@eq:ipm-self-concordant取等号成立。常数$2$是尺度选择，使$-\log$恰好满足该条件。函数$e^s$不是自协调的，因为$\phi'''/\phi''^{3/2} = e^{-s/2}$无界（@exr:ipm-log-self-concordant）。

::: proposition prop:ipm-self-concordant-calculus (自协调性的规则) {lean="none: the three rules need third derivatives of sums and compositions, which are long to handle in Lean"}
1. 若$f$自协调且$a \ge 1$，则$a f$自协调。
2. 若$f_1$和$f_2$自协调，则$f_1 + f_2$在其定义域的交集上自协调。
3. 若$f$自协调，则对任意矩阵$B$和向量$d$，$x \mapsto f(Bx + d)$自协调。
:::

::: proof
1. $\lvert a \phi''' \rvert \le 2 a \phi''^{3/2} \le 2 (a \phi'')^{3/2}$，因为$a \le a^{3/2}$。2. 令$u_k = \phi_k'' \ge 0$，则$\lvert \phi_1''' + \phi_2''' \rvert \le 2 (u_1^{3/2} + u_2^{3/2}) \le 2 (u_1 + u_2)^{3/2}$，因为$u \mapsto u^{3/2}$是凸函数且在$0$处为零，因此超可加。3. $x \mapsto f(Bx + d)$在一条直线上的限制，就是$f$在该直线上的限制。
:::

所以对每个$t \ge 0$，$t \langle c, x \rangle - \sum_i \log (b_i - a_i^{\mathsf T} x)$都自协调：经过仿射代换后，每一项都是$-\log$，而线性项对$\phi''$和$\phi'''$没有影响。这涵盖了线性规划的所有中心化问题。

## 自协调函数上的牛顿法

::: theorem thm:ipm-self-concordant-newton (自协调函数上的阻尼牛顿法) {lean="none: Mathlib has no convergence results for the Newton method on self concordant functions"}
设$f$严格凸且自协调，下水平集为闭集，最小值为$p^*$。以$\alpha \in (0, \frac12)$和$\beta \in (0, 1)$运行@alg:qnwt-damped-newton，并令
$$ \eta = \frac{1 - 2\alpha}{4} , \qquad \gamma = \frac{\alpha \beta \eta^2}{1 + \eta} . $$
1. 若$\lambda(x_k) > \eta$，则$f(x_{k+1}) \le f(x_k) - \gamma$。
2. 若$\lambda(x_k) \le \eta$，则线搜索取$t = 1$，且$2 \lambda(x_{k+1}) \le \big( 2 \lambda(x_k) \big)^2$。

因此对每个$\varepsilon \in (0, \frac12)$，当$k$至少为$(f(x_0) - p^*)/\gamma + \log_2 \log_2 (1/\varepsilon)$时，有$f(x_k) - p^* \le \varepsilon$。
:::

证明分三步 [@boyd2004，第9.6节]。设$p$为$x$处的牛顿步，并令$\lambda = \lambda(x)$。

1. 把@eq:ipm-self-concordant沿射线积分两次，得到$0 \le s < 1/\lambda$的$f(x + sp) \le f(x) - s \lambda^2 - s \lambda - \log(1 - s\lambda)$。步$s = 1/(1 + \lambda)$通过Armijo检验，所以回退在$s \ge \beta / (1 + \lambda)$处停止。于是，当$\lambda > \eta$时，下降量至少为$\alpha \beta \lambda^2 / (1 + \lambda) \ge \gamma$。
2. 当$\lambda \le \eta$时，第1步在$s = 1$处的界通过检验。对梯度做同样的积分得$\lambda(x + p) \le \lambda^2 / (1 - \lambda)^2 \le 2 \lambda^2$，因为$\lambda \le \frac14$。
3. 第1部分至多持续$(f(x_0) - p^*)/\gamma$步。第2部分中，每一步把数$2\lambda$平方，起始值小于$\frac12$，并且当$\lambda(x) \le 0.68$时有$f(x) - p^* \le \lambda(x)^2$。

该界不包含维度，也不包含$f$中的任何常数。它只依赖于$\alpha$、$\beta$和初始间隙。当$\alpha = 0.1$、$\beta = 0.8$时，因子$1/\gamma = (20 - 8\alpha)/\big(\alpha \beta (1 - 2\alpha)^2\big)$为$375$，远高于实测次数。在@exr:ipm-barrier-counts-compute对含$100$个约束的线性规划的运行中，每次中心化需要$1$到$12$步牛顿迭代。

该定理适用于线性规划的每次中心化。在旧中心$x^*(t)$处，新函数$\kappa t f + \varphi$超出其最小值的量至多为$m(\kappa - 1 - \log \kappa)$。当$\kappa = 1 + 1/\sqrt m$时，该值小于$\frac12$，因此每次中心化只需有限步牛顿迭代。大约$\sqrt m \log (m/(t_0 \varepsilon))$次中心化即可，牛顿迭代总步数为$O(\sqrt m \log (m/(t_0 \varepsilon)))$[@boyd2004，第11.5节]。@sec:ipm-path-following直接为线性规划证明了这种形式的界。

## Dikin 椭球

自协调函数的海森矩阵还说明了步长可以走多远。以$x$为中心的椭球$\{ y : (y - x)^{\mathsf T} \nabla^2 f(x) (y - x) < 1 \}$位于$f$的定义域内[@nesterov2018，第5.1节]。I. Dikin 于1967年将这些椭球用于线性规划[@dikin1967]。对于多面体的障碍函数，证明很短。记$s_i = b_i - a_i^{\mathsf T} x$，由@prop:ipm-barrier-convex可得
$$ (y - x)^{\mathsf T} \nabla^2 \varphi(x) (y - x) = \sum_i \Big( \frac{a_i^{\mathsf T} (y - x)}{s_i} \Big)^2 . $$
如果这个值小于 $1$，那么每一项都小于 $1$，且 $b_i - a_i^{\mathsf T} y = s_i - a_i^{\mathsf T}(y - x) > 0$。因此 $y$是严格可行的。@fig:ipm-self-concordance展示了这样的椭球。

::: figure fig:ipm-self-concordance {fig=c4-ipm-self-concordance width=0.75}
兰兰在四边形@fig:ipm-central-path的解析中心、靠近边$3x + y = 6$的点$(1.5, 0.9)$，以及靠近角$(0, 2)$的点$(0.25, 1.75)$处，画出三条椭圆$(y - x)^{\mathsf T} \nabla^2 \varphi(x) (y - x) < 1$。每条椭圆都位于四边形内部，且在靠近各边的方向上很细。
:::

牛顿步在海森矩阵范数下的长度为$\lambda(x)$。因此当$\lambda(x) < 1$时，完整牛顿步仍在定义域内，这是该定理纯阶段部分成立的原因之一。

::: check chk:ipm-self-concordance
设$f(x) = -\log x - \log(1 - x)$在$(0, 1)$上。计算$f''$和$f'''$，并在$x = \frac14$处直接验证@eq:ipm-self-concordant。在$x = \frac14$处，找出区间$\{ y : f''(x) (y - x)^2 < 1 \}$，并验证它位于$(0, 1)$内。
:::
