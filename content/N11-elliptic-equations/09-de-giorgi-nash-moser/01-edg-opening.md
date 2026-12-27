---
title: 希尔伯特的问题
---

## 一个我们知之甚少的线性方程

希尔伯特1900年问题列表中的第十九个问题是：规则变分问题的解是否总是解析的？[@hilbert1902b] 考虑定义在$\mathbb{R}^n$上的光滑函数$G$，其二阶导数满足
$$ a_0 |\xi|^2 \le D^2 G(p) \, \xi \cdot \xi \le a_1 |\xi|^2 \qquad \text{for all } p, \xi \in \mathbb{R}^n . $$ {#eq:edg-convex}
如果$u$在所有具有相同边界值的函数中使$\int_U G(\nabla u) \, dx$最小化，则
$$ \operatorname{div} \nabla G(\nabla u) = 0 \quad \text{in } U . $$ {#eq:edg-euler}
$u$是否光滑？对于$G(p) = \frac12 |p|^2$，这是拉普拉斯方程，答案是肯定的。一般情况下，我们沿着方向$x_k$对@eq:edg-euler求导。函数$v = \partial_k u$满足
$$ \operatorname{div} (A \nabla v) = 0 , \qquad A(x) = D^2 G(\nabla u(x)) . $$ {#eq:edg-linearized}
这是一个线性方程，由@eq:edg-convex可知它是均匀椭圆的。如果$A$是赫尔德连续的，第六章就会给出$v \in C^{1,\gamma}$。但$A$与$\nabla u$一样光滑，而这正是我们要证明的。我们知道$\nabla u \in L^2$，所以$A$可测且有界。仅此而已。

第四章的估计需要一个利普希茨矩阵，第六章的估计需要一个赫尔德连续矩阵。迈耶斯定理不需要任何条件。它给出$\nabla v \in L^p$，$p > 2$在某个范围内，这在平面上已经足够（@cor:ecz-plane）。但在$n \ge 3$中则不然。所以我们必须弄清楚，对于每一个有界矩阵$A$，什么结论成立。

## 有多少是可以为真的

::: proposition prop:edg-sharp-exponent (不是更光滑的解)
设$0 < a_0 \le a_1$和$\alpha = \sqrt{a_0 / a_1}$。在$\mathbb{R}^n$上存在对称矩阵$A$，满足@eq:ewk-elliptic，且$a_0$和$a_1$成立，使得$u = r^\alpha \cos \theta$在每个球内都是$\operatorname{div}(A \nabla u) = 0$的弱解。这里$r$和$\theta$是$x_1$-$x_2$平面上的极坐标。在$0$附近，这个$u$恰好属于$C^{0,\gamma}$当且仅当$\gamma \le \alpha$。
:::

::: proof
设$e_r$和$e_\theta$是极坐标的单位向量。设$A(x)$将$e_\theta$乘以$a_0$，并将$e_r$和垂直于平面的向量乘以$a_1$。则
$$ A \nabla u = a_1 \alpha \, r^{\alpha - 1} \cos \theta \, e_r - a_0 \, r^{\alpha - 1} \sin \theta \, e_\theta . $$
对于$r > 0$，这个场是光滑的，其散度为$(a_1 \alpha^2 - a_0) \, r^{\alpha - 2} \cos \theta = 0$。我们有$|\nabla u|^2 \le r^{2\alpha - 2}$，它是局部可积的，因此对每个球$B$都有$u \in H^1(B)$。令$\varphi \in C_c^\infty(B)$。我们在$\{ r > \varepsilon \}$上分部积分。在$\{ r = \varepsilon \}$上的积分至多为$C \varepsilon \cdot \varepsilon^{\alpha - 1} = C \varepsilon^\alpha \to 0$。所以$\int_B A \nabla u \cdot \nabla \varphi \, dx = 0$。函数$u$关于$(x_1, x_2)$中的变量是$\alpha$次齐次的，且在$r = 0$以外光滑，所以它属于$C^{0,\alpha}$。不可能有更大的指数，因为在射线$\theta = 0$上，$u = r^\alpha$。
:::

::: example ex:edg-four (对比4与对比9)
对于$a_0 = 1$和$a_1 = 4$，指数为$\frac12$（@fig:edg-sharp）。函数$r^{1/2} \cos \theta$连续，但它的梯度无界。对于$a_1 = 9$，指数为$\frac13$。热量沿射线容易传递，但绕中心传递困难。因此，温暖一侧的射线在很深处仍然温暖，而很大一部分温差在中心附近被补上。
:::

::: figure fig:edg-sharp {fig=n11-edg-sharp width=0.9}
(a) $u = r^{1/2} \cos \theta$在单位圆盘内的等值线。(b) $a_0 = 1$和$a_1 = 4$对应的矩阵。每条椭圆都是一个小圆在$A$下的像。它的长轴指向中心，因此$A$在该点没有极限。
:::

所以赫尔德连续性是我们能期望的最好结果，而且当$a_1 / a_0 \to \infty$时，指数必须趋于$0$。在平面上，对于对称矩阵，$\sqrt{a_0 / a_1}$也是最坏情形。这是 Piccinini 和 Spagnolo [@piccininispagnolo1972] 的定理，我们不证明它。

跳跃并不总会降低光滑性。

::: example ex:edg-wall (墙又出现了)
设$A = 1$对应$x_1 < \frac12$，$A = 4$对应$x_1 > \frac12$，在单位正方形中，$u = 1$位于左侧，$u = 0$位于右侧，其余边界无流动。解仅依赖于$x_1$，且是@ex:ewk-wall的解：斜率为$-1.6$和$-0.4$。该解是利普希茨连续的，即指数为$1$。平面界面破坏$\nabla u$但不会更严重。@fig:edg-opening中的奇点是颗粒在角点相接的点，而@ex:edg-quadrants计算这些点的指数。
:::

::: check chk:edg-opening
1. 在@prop:edg-sharp-exponent中，把$a_0$和$a_1$对调，以定义$A$。会得到哪个指数？这与命题的最后一句话相矛盾吗？
2. 为什么@prop:edg-sharp-exponent不违背 Meyers 定理？当$n = 2$时，哪些$p$满足$\nabla u \in L^p(B_1)$？
3. 在$1$维中对$G(p) = \sqrt{1 + |p|^2}$计算$D^2 G$。@eq:edg-convex成立吗？
:::
