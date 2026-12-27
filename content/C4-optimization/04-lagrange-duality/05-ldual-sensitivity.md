---
title: 灵敏度与价格
---

在 N2 中，乘子是极值随约束水平变化的速率（@prop:lag-multiplier-rate）。这只是局部结论，要求解曲线光滑。对偶性则给出全局形式，完全不需要导数。在 N2 中，乘子满足$\nabla f = \lambda \nabla g$，速率是$+\lambda$。这里，拉格朗日函数是$f + \lambda g$，所以乘子的符号会改变，且在@thm:ldual-sensitivity中速率是$-\lambda^*$。

::: definition def:ldual-value-function (最优值函数)
该问题的**最优值函数**为
$$ p^*(u, v) = \inf \{ f(x) : x \in D , \ g_i(x) \le u_i \text{ for all } i , \ h_j(x) = v_j \text{ for all } j \} , \qquad u \in \mathbb{R}^m , \ v \in \mathbb{R}^p , $$
并规定当没有$x$满足约束时，取$p^*(u, v) = +\infty$。数$p^*(0, 0)$是问题的最优值$p^*$。
:::

::: lean def:ldual-value-function
:::

正的$u_i$放松约束$g_i \le 0$，负的$u_i$收紧约束。函数$p^*$关于每个$u_i$单调递减，因为更大的$u$允许更多的点。

::: proposition prop:ldual-value-convex (最优值函数是凸函数)
若$f$和$g_i$是凸函数，且$h_j$是仿射函数，则$p^*$是取值为$\mathbb{R} \cup \{ \pm\infty \}$中元素的凸函数：它的上图是凸集。
:::

::: proof
设$p^*(u, v) < s$和$p^*(u', v') < s'$，并设$0 \le \theta \le 1$。选$x$，使$f(x) < s$满足关于$(u, v)$的约束；再选$x'$，使$f(x') < s'$对$(u', v')$成立。由凸性，点$x_\theta = (1 - \theta) x + \theta x'$满足$g_i(x_\theta) \le (1 - \theta) u_i + \theta u'_i$；又因$h_j$是仿射函数，它还满足$h_j(x_\theta) = (1 - \theta) v_j + \theta v'_j$。并且$f(x_\theta) < (1 - \theta) s + \theta s'$成立。现在设$(w, s)$和$(w', s')$位于上图中，并设$\varepsilon > 0$。则$p^*(w) < s + \varepsilon$和$p^*(w') < s' + \varepsilon$，所以上述论证对$w_\theta = (1 - \theta) w + \theta w'$给出$p^*(w_\theta) < (1 - \theta) s + \theta s' + \varepsilon$。这对每个$\varepsilon > 0$都成立，故$p^*(w_\theta) \le (1 - \theta) s + \theta s'$。
:::

::: lean prop:ldual-value-convex
:::

::: theorem thm:ldual-sensitivity (灵敏度)
设$p^* = p^*(0, 0)$有限，并设$(\lambda^*, \nu^*)$是对偶最优对，满足$q(\lambda^*, \nu^*) = p^*$。则对一切$u$和$v$，
$$ p^*(u, v) \ge p^* - \langle \lambda^*, u \rangle - \langle \nu^*, v \rangle . $$ {#eq:ldual-sensitivity}
若此外$p^*$在$(0, 0)$处可微，则
$$ \lambda^*_i = -\frac{\partial p^*}{\partial u_i}(0, 0) , \qquad \nu^*_j = -\frac{\partial p^*}{\partial v_j}(0, 0) . $$
:::

::: proof
设$x$满足关于$(u, v)$的约束。则
$$ p^* = q(\lambda^*, \nu^*) \le f(x) + \sum_i \lambda^*_i g_i(x) + \sum_j \nu^*_j h_j(x) \le f(x) + \langle \lambda^*, u \rangle + \langle \nu^*, v \rangle , $$
利用$\lambda^* \ge 0$和$g_i(x) \le u_i$。对这样的$x$取下确界。关于导数的结论是@exr:ldual-sensitivity-proof。
:::

::: lean thm:ldual-sensitivity
:::

该定理不需要凸性，只需要零间隙以及一对对偶最优解。在@thm:ldual-strong-duality的假设下，这对解存在。不等式@eq:ldual-sensitivity表明$-(\lambda^*, \nu^*)$是$p^*$在$(0, 0)$处的次梯度，当该问题是凸问题时就对应一个凸函数，其意义依@def:cvxf-subgradient而言。它针对一个约束给出了两条全局性结论。

- 当约束收紧时，$u_i < 0$，最优值至少上升$\lambda^*_i \lvert u_i \rvert$。乘子大，说明这个约束收紧的代价高。
- 当约束放松时，$u_i > 0$，最优值至多下降$\lambda^*_i u_i$。乘子小，说明这个约束放松带来的好处少。

这个界只在一边成立。上升的幅度可能大于$\lambda^*_i \lvert u_i \rvert$，下降的幅度可能小于$\lambda^*_i u_i$，因为@eq:ldual-sensitivity给出的是下界。@fig:ldual-sensitivity画出了本段示例的$p^*(u)$。

::: figure fig:ldual-sensitivity {fig=c4-ldual-sensitivity width=0.75}
“最小化$x^2 + 1$，满足$(x - 2)(x - 4) \le u$”的最优值。$-1 \le u \le 8$时为$(3 - \sqrt{1 + u})^2 + 1$，$u \ge 8$时为$1$，是一个凸函数。虚线切线$t = 5 - 2u$在$u = 0$处的斜率为$-\lambda^* = -2$，且位于图像下方。这幅图是集合$\mathcal{G}$的下边界，其中@fig:kkt-slater-separation是该集合。
:::

## 价格

第1章的饮食问题，在满足需求@eq:cvxs-diet时最小化两种食物的成本$3x + 2y$，
$$ 2x + y \ge 4 , \qquad x + y \ge 3 , \qquad x + 3y \ge 6 , \qquad x, y \ge 0 . $$
成本最低的饮食是$(1, 2)$，成本为$7$，三个需求的乘子$(1, 1, 0)$证明了这一点。根据@eq:ldual-lp-dual（写成不等式形式），对偶问题是
$$ \text{maximize } 4 y_1 + 3 y_2 + 6 y_3 \quad \text{subject to} \quad 2 y_1 + y_2 + y_3 \le 3 , \quad y_1 + y_2 + 3 y_3 \le 2 , \quad y \ge 0 , $$
且$y^* = (1, 1, 0)$的最优值为$7$。对偶问题有自己的解释。卖方以单价$y_1, y_2, y_3$出售三种营养素药片。两个约束说明，每千克每种食物所需药片的成本不超过该食物本身的价格，所以农场没有理由继续买食物。卖方使一天的营养需求带来的收入$4 y_1 + 3 y_2 + 6 y_3$最大。强对偶性表明，卖方的最佳收入等于农场的最低成本。

根据@thm:ldual-sensitivity，价格是变化率。若$N_1$的需求从$4$增加到$4 + \varepsilon$，成本最低的饮食变为$(1 + \varepsilon, 2 - \varepsilon)$，成本变为$7 + \varepsilon$，变化率为价格$y^*_1 = 1$。$N_3$的需求对应的价格是$0$：成本最低的饮食给出$x + 3y = 7$，比所需的$6$个单位多$N_3$，而这一需求的微小变化不花成本。这就是把互补松弛按经济学来解读。多余出来的营养素是免费的。随$\varepsilon$增大，@exr:ldual-diet-range随$N_1$的价格变化。

兰兰的投资组合问题@prop:kkt-markowitz有收益约束$h_1(w) = \mu^{\mathsf T} w - r = 0$，扰动$h_1(w) = v_1$要求收益为$r + v_1$。因此由@thm:ldual-sensitivity可知，其乘子为$\nu^*_1 = -\frac{d}{dr} \sigma^2(r) = -2(Ar - B)/D$，其中的常数$A, B, C, D$是该命题给出的，和本章的矩阵$A$、定义域$D$不是同一回事。那里的证明得到$\nu_1 = -2\alpha$，数值相同。在@fig:kkt-markowitz的有效前沿上，$r > B/A$且$\nu^*_1 < 0$：每增加一单位收益，方差增加$2(Ar - B)/D$。

::: check chk:ldual-sensitivity
对“最小化$x^2$，满足$1 - x \le u$”，计算$p^*(u)$以及在$u = 0$处的乘子，并检验@eq:ldual-sensitivity在$u = -1$和$u = 2$处是否成立。
:::
