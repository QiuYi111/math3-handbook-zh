---
title: 两个环之间的肥皂膜
---

## 面积最小的方程

肥皂膜会自行收缩，直到其面积达到最小。函数$u$在$U$上的函数图像具有该面积
$$ \mathcal{A}(u) = \int_U \sqrt{1 + |\nabla u|^2} \, dx . $$ {#eq:eql-area}
这对应于能量$\int_U G(\nabla u) \, dx$，其密度为$G(p) = \sqrt{1 + |p|^2}$，即@ex:edg-area。若$u$在所有具有相同边界值的函数中面积最小，则当加上$s \varphi$与$\varphi \in C_c^\infty(U)$时，面积在一阶上不变。由此得到$\int_U \nabla G(\nabla u) \cdot \nabla \varphi \, dx = 0$（@exr:eql-first-variation），其中$\nabla G(\nabla u) = \frac{\nabla u}{W}$。

::: definition def:eql-minimal-surface (肥皂膜的方程)
一个函数$u \in C^2(U)$在$U$中满足*极小曲面方程*，如果
$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 \quad \text{in } U . $$ {#eq:eql-minimal-surface}
:::

我们求导数。由$W = \sqrt{1 + |\nabla u|^2}$得$\partial_i W = \frac1W \sum_j \partial_j u \, \partial_{ij} u$。所以
$$ \operatorname{div} \frac{\nabla u}{W} = \frac{\Delta u}{W} - \frac{1}{W^3} \sum_{i,j=1}^n \partial_i u \, \partial_j u \, \partial_{ij} u , $$
乘以$W$后，方程变为
$$ \sum_{i,j=1}^n \Big( \delta_{ij} - \frac{\partial_i u \, \partial_j u}{1 + |\nabla u|^2} \Big) \partial_{ij} u = 0 . $$ {#eq:eql-minimal-surface-open}
对于$n = 2$我们乘以$W^2$得到
$$ (1 + u_y^2) \, u_{xx} - 2 u_x u_y \, u_{xy} + (1 + u_x^2) \, u_{yy} = 0 . $$ {#eq:eql-lagrange}
当斜率较小时，这近似于 $\Delta u = 0$。矩阵在 @eq:eql-minimal-surface-open中对每个 $\nabla u$的值都是正定的。它的特征值在 $\nabla u$方向上为 $\frac{1}{1 + |\nabla u|^2}$，在 $1$方向上则不同。因此该方程是椭圆型的，但在图形陡峭处其椭圆性变得薄弱。这正是难点所在。

## 两环之间的薄膜

::: example ex:eql-catenoid (两环之间的薄膜)
设$U = \{ x \in \mathbb{R}^2 : 1 < |x| < R \}$。我们寻求一个解$u = u(r)$，$r = |x|$，其在$r = R$处的外环上取值为$0$，在内环上取值为$h > 0$。对于径向函数，有$\nabla u = u'(r) \, \frac xr$。由散度定理，@eq:eql-minimal-surface在两圆之间区域上的积分表明，穿过每个圆的通量都相同：
$$ \frac{r \, u'(r)}{\sqrt{1 + u'(r)^2}} = -c $$ {#eq:eql-first-integral}
其中$c$是常数。左边$r$的绝对值有界。这必须对所有$r > 1$成立，因此$|c| \le 1$。我们解出$u'$：
$$ u'(r) = - \frac{c}{\sqrt{r^2 - c^2}} , \qquad u(r) = c \, \Big( \operatorname{arcosh} \frac Rc - \operatorname{arcosh} \frac rc \Big) \quad \text{for } 0 < c \le 1 . $$ {#eq:eql-catenoid}
曲线$r = c \cosh \frac{z}{c}$是一条*悬链线*，也就是悬挂链条的形状，该曲面是*悬链面*。高度为
$$ h(c) = \int_1^R \frac{c}{\sqrt{r^2 - c^2}} \, dr , \qquad 0 < c \le 1 . $$ {#eq:eql-height}
它是连续的，并且随着$c$增加而增加，从$0$到
$$ h(1) = \operatorname{arcosh} R . $$ {#eq:eql-critical}
因此，对每个高度$0 < h \le \operatorname{arcosh} R$，恰好存在一个径向薄膜；超过此高度则不存在。当$R = 2$时最大高度为$\operatorname{arcosh} 2 = 1.3170$，当$R = 3$时最大高度为$\operatorname{arcosh} 3 = 1.7627$。当$c = 1$时，内环处的斜率为无穷大。
:::

数$c$有它的意义。薄膜在内环处的拉力，其竖直分量为$\int_{|x| = 1} \frac{|u'|}{W} \, dS = 2 \pi c$，以表面张力为单位。竖直的薄膜会施加$2 \pi$的拉力，而薄膜的拉力不会超过它。我们将在后面的计算中再次看到这个数。@fig:eql-catenary展示了它取五个值时的薄膜。

::: figure fig:eql-catenary {fig=n11-eql-catenary width=0.8}
在外环$r = 2$处悬挂的薄膜轮廓，对应$c$的五个取值。粗线部分是关于$1 \le r \le 2$的函数图像。细线显示悬链线如何越过其颈部继续延伸。当$c = 1$时，轮廓在$r = 1$处垂直。虚线是包络线，穿过外环的任何悬链线都不会高过它。
:::

细曲线显示了临界高度以上的情况。起初仍有一个曲面，即在两环之间有一个颈部的悬链面。但在内环附近的点上，它有两个高度，因此它不是函数图像。对于@eq:eql-minimal-surface，该问题无解。我们在@prop:eql-annulus中证明，也不存在非径向的解。

## 什么决定？

对$-\Delta u = 0$的狄利克雷问题在每个光滑区域上都是可解的。对于极小曲面方程，区域的性质很重要。我们寻求对$U$的条件，使得

$$ \operatorname{div} \frac{\nabla u}{W} = 0 \ \text{ in } U , \qquad u = g \ \text{ on } \partial U $$ {#eq:eql-problem}

对*每个*光滑的$g$都有解。该方案分四步，每一步都假设已给出一个光滑解：

1. $|u| \le \max |g|$，通过与常数（@sec:eql-comparison）比较；
2. $|\nabla u| \le K$在边界处，通过与平面比较得到。只有在这里，$U$的形状才起作用（@sec:eql-boundary-gradient）；
3. $|\nabla u| \le K$在内部，通过将$u$与其平移进行比较（@sec:eql-interior-gradient）；
4. $[\nabla u]_\gamma \le C$，根据第九章的定理（@sec:eql-gradient-holder）。

在我们尚未知道解存在之前就对解证明的一个界称为“先验估计”。第3步使椭圆性保持一致，第4步使系数具有霍尔德连续性。然后，第6章的线性理论可应用于$u$。@sec:eql-leray-schauder中的不动点定理将四个界转化为一个解。我们在比较原理之后开始使用它，因为它指明了我们需要哪些界。

::: check chk:eql-opening
1. 外环的半径是$6$厘米，内环的半径是$2$厘米。作为函数图像的薄膜，最大高度是多少？
2. 为什么$c < 0$在@ex:eql-catenoid中不需要？
3. 当内环处的斜率等于$1$时，$c$为多少？
4. 在@eq:eql-lagrange中代入$u = xy$。它是解吗？对$x > 0$，$u = \arctan \frac yx$成立吗？
:::
