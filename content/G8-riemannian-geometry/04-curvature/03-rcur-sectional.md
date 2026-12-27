---
title: 截曲率
---

::: definition def:rcur-sectional (截曲率)
设$\sigma \subseteq T_pM$为一个平面，即维数为$2$的子空间，其基为$u, v$。$\sigma$的**截曲率**是
$$ K(\sigma) = K(u, v) = \frac{\langle R(u, v) v, u \rangle}{|u|^2 |v|^2 - \langle u, v \rangle^2} . $$ {#eq:rcur-sectional}
:::

分母是平行四边形$u$和$v$面积的平方。通过行列式为$d$的矩阵改变基时，分子和分母都乘以$d^2$，因为$R(u, v, z, w)$在$u, v$和$z, w$中是反对称的。所以$K(\sigma)$仅依赖于平面。

当$n = 2$时，每一点处都有一个平面，而$K$是$M$上的函数。即使$M$不在$\mathbb{R}^3$中，我们也称它为高斯曲率。对于$\mathbb{R}^3$中的曲面，它是G3的高斯曲率，正如我们在@eq:rcur-chart之后所见。在正交标架@ex:lcc-warped-frame中，对度量$dr^2 + f(r)^2 d\theta^2$可得$K = -f''/f$。

::: example ex:rcur-spheroid (椭球体)
将半轴分别为 $1$ 和 $c$ 的椭圆绕半长为 $c$ 的轴旋转。点 $(\sin\varphi \cos\theta, \sin\varphi \sin\theta, c \cos\varphi)$ 给出度量 $w^2 d\varphi^2 + \sin^2\varphi \, d\theta^2$ 与 $w^2 = \cos^2\varphi + c^2 \sin^2\varphi$。轮廓的弧长 $r$ 具有 $dr = w \, d\varphi$。由 $f = \sin\varphi$ 可得 $\frac{df}{dr} = \frac{\cos\varphi}{w}$。由于 $w^2 + (c^2 - 1) \cos^2\varphi = c^2$，二阶导数为 $-\frac{c^2 \sin\varphi}{w^4}$，且 $K = \frac{c^2}{w^4}$。在极点 $K = c^2$，在赤道 $K = 1/c^2$。
:::

## 平面确定了张量

::: proposition prop:rcur-sectional-determines (截面曲率决定了张量)
设$R$和$R'$在$\mathcal{R}(V)$中。若$R(u, v, v, u) = R'(u, v, v, u)$对所有$u, v \in V$成立，则$R = R'$。
:::

::: proof
差$D = R - R'$属于$\mathcal{R}(V)$，并且对所有$u, v$有$D(u, v, v, u) = 0$。令$u + w$代替$u$。混合项给出$D(u, v, v, w) + D(w, v, v, u) = 0$。由对称性，两项相等：$D(w, v, v, u) = D(v, u, w, v) = D(u, v, v, w)$。所以$D(u, v, v, w) = 0$。现令$v + z$代替$v$。得到$D(u, v, z, w) = -D(u, z, v, w)$，所以$D$对第二、第三个变量反对称。它对第一、第二个变量也反对称。因此它在前三个变量的循环置换下不变，第一比安基恒等式说明$3D = 0$。
:::

::: corollary cor:rcur-constant (常曲率)
在点$p$处，所有平面的截曲率$k$当且仅当
$$ R(X, Y) Z = k \big( \langle Y, Z \rangle X - \langle X, Z \rangle Y \big) \qquad \text{for all } X, Y, Z \in T_pM . $$ {#eq:rcur-constant}
:::

::: proof
@eq:rcur-constant的右边与$W$配对，是$\mathcal{R}(T_pM)$上的一个形式，且对它满足$K(\sigma) = k$。由@prop:rcur-sectional-determines可知，它是唯一的一个。
:::

在一张图表$R_{ijkl} = k \, (g_{il} g_{jk} - g_{ik} g_{jl})$中。我们说$M$具有常曲率$k$，如果所有点处的所有平面都有$K(\sigma) = k$。

::: example ex:rcur-models (三个模型空间)
设$\kappa$为$1$、$0$或$-1$，并取度量$g = \big( 1 + \frac{\kappa}{4} |x|^2 \big)^{-2} \sum_i (dx^i)^2$。对于$\kappa = 1$，它是立体投影坐标下的单位球面$S^n$；对于$\kappa = -1$，它是$\mathbb{H}^n$在@prop:rmet-hyperbolic-models的球模型中。在两种情况下，我们都以通常坐标表示$\frac{x}{2}$。由于$g_{ij} = \big( 1 - \frac{\kappa}{2} |x|^2 + \dots \big) \delta_{ij}$，在$x = 0$处一阶导数消失，且$\partial_k \partial_l g_{ij} = -\kappa \, \delta_{kl} \delta_{ij}$。由@eq:rcur-chart
$$ R_{ijkl} = \tfrac{\kappa}{2} \big( {-\delta_{ik} \delta_{jl}} - \delta_{jl} \delta_{ik} + \delta_{il} \delta_{jk} + \delta_{jk} \delta_{il} \big) = \kappa \, ( \delta_{il} \delta_{jk} - \delta_{ik} \delta_{jl} ) . $$
所以这一点处的所有平面曲率都是$\kappa$。由@prop:rmet-models-symmetric可知，等距可以把这一点映到任意其他点。因此$S^n$、$\mathbb{R}^n$和$\mathbb{H}^n$分别具有常曲率$1$、$0$和$-1$。
:::

如果你将$g$乘以一个常数$c^2$，那么$\nabla$和$R(X, Y)Z$不变，而$K$除以$c^2$。因此$S^n(r)$的曲率是$1/r^2$。

## 一个乘积

::: example ex:rcur-two-spheres (两个球面的乘积中的平面)
设$M = S^2 \times S^2$配备乘积度量，将$u = u_1 + u_2$表示向量在两个因子中的分量。由@exr:lcc-product可知，曲率张量是两个张量的和，因此
$$ \langle R(u, v)v, u \rangle = |u_1 \wedge v_1|^2 + |u_2 \wedge v_2|^2 , \qquad |a \wedge b|^2 = |a|^2 |b|^2 - \langle a, b \rangle^2 . $$ {#eq:rcur-product}
对于正交归一的$u, v$，这是$K(u, v)$。取$|u_1|^2 = a$和$|v_1|^2 = b$，得$0 \le K(u, v) \le ab + (1 - a)(1 - b) \le 1$。值$1$对应两个因子各自的切平面。值$0$对应一个从每个因子各取一个方向的平面。它与一个平坦环面相切，即两个大圆的乘积。

为了看到中间的值，设$(e_1, e_2)$和$(f_1, f_2)$为两个因子中的正交归一基，取$u = \cos\alpha \, e_1 + \sin\alpha \, f_1$和$v = \cos\beta \, e_2 + \sin\beta \, f_2$所张成的平面。则$K = \cos^2\alpha \cos^2\beta + \sin^2\alpha \sin^2\beta$（@fig:rcur-planes）。
:::

::: figure fig:rcur-planes {fig=g8-rcur-planes width=1.0}
@ex:rcur-two-spheres中$S^2 \times S^2$的平面的截面曲率。(a) 在角$\alpha$和$\beta$上，$K$的等值线。值$1$在两个相对的角上，$0$在另外两个角上。(b) 沿对角线$\alpha = \beta$和沿$\alpha + \beta = 90^\circ$的$K$。所有满足$\alpha = 45^\circ$的平面都有$K = \frac{1}{2}$。
:::

::: check chk:rcur-sectional
1. 计算$K$对应的度量$dr^2 + e^{2r} d\theta^2$。
2. $S^2(r) \times \mathbb{R}$的截曲率是多少？
3. 在$S^2 \times S^2$中找出一个正交归一的向量对，满足$K(u, v) = \frac{1}{4}$。
:::
