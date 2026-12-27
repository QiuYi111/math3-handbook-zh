---
title: 矩形的格林定理
---

本章中，平面上的向量场是一个映射$\mathbf{F} = (P, Q)$，它从开集$U \subseteq \mathbb{R}^2$映到$\mathbb{R}^2$。如果$\boldsymbol{\gamma}(t) = (x(t), y(t))$是$U$中包含的、由$a \le t \le b$参数化的$C^1$类分段曲线，且$\mathbf{F}$连续，则
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} P \, dx + Q \, dy = \int_a^b \big( P(\boldsymbol{\gamma}(t)) \, x'(t) + Q(\boldsymbol{\gamma}(t)) \, y'(t) \big) \, dt . $$ {#eq:green-line-integral}
由@thm:line-integral-reparametrization可知，这个数在保持方向的参数变换下不变；把曲线反向时，它变号。由若干段组成的曲线，其积分等于各段积分之和。我们也用$\int_{\boldsymbol{\gamma}} P \, dx$表示取$Q = 0$时的积分，用$\int_{\boldsymbol{\gamma}} Q \, dy$表示取$P = 0$时的积分。

## 边界的定向

::: definition def:positively-oriented-boundary (正定向边界)
设$D \subseteq \mathbb{R}^2$是闭的有界集合，其边界由有限条互不相交的分段$C^1$类闭曲线组成。若$D$位于每条曲线的左侧，则给每条曲线指定的方向就是$D$的**正定向边界**。也就是说，在曲线的每一点$\mathbf{p}$处，如果其速度$\mathbf{v}$存在且不为$\mathbf{0}$，则对任意小的$s > 0$，点$\mathbf{p} + s(-v_2, v_1)$都在$D$中。我们用$\partial D$表示带有这个方向的边界，用$\int_{\partial D}$表示沿其各曲线的线积分之和。
:::

::: lean def:positively-oriented-boundary
:::

向量$(-v_2, v_1)$是$\mathbf{v}$逆时针旋转四分之一圈。因此，如果你沿正定向边界行走，区域就在你左边。对圆盘来说，这意味着圆周逆时针走。对圆环来说，外圆逆时针走，内圆顺时针走，如@sec:green-pieces所示。

对于矩形$R = [a, b] \times [c, d]$，正向边界有四条边：

1. 从$(a, c)$到$(b, c)$的底边；
2. 从$(b, c)$到$(b, d)$的右边；
3. 从$(b, d)$到$(a, d)$的上边；
4. 从$(a, d)$到$(a, c)$的左边。

## 标量旋度

::: definition def:scalar-curl (标量旋度)
设$\mathbf{F} = (P, Q)$是开集$U \subseteq \mathbb{R}^2$上的$C^1$类向量场。$\mathbf{F}$的**标量旋度**是函数
$$ \operatorname{curl} \mathbf{F} = \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \quad \text{on } U . $$
:::

::: lean def:scalar-curl
:::

对于$\mathbf{F} = (-y, x)$得到$\operatorname{curl} \mathbf{F} = 1 - (-1) = 2$。对于梯度场$\mathbf{F} = \nabla f$，其中$f$属于$C^2$类，由二阶偏导数的对称性得到$\operatorname{curl} \mathbf{F} = f_{yx} - f_{xy} = 0$。在@sec:green-flux中可以看到，标量旋度衡量场在每一点处的旋转程度。

## 矩形上的定理

::: theorem thm:green-rectangle (矩形上的格林定理)
设$R = [a, b] \times [c, d]$，设$U$是包含$R$的开集，设$\mathbf{F} = (P, Q)$是在$U$上的$C^1$类向量场。则
$$ \int_{\partial R} P \, dx + Q \, dy = \iint_R \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$ {#eq:green-formula}
:::

::: lean thm:green-rectangle
:::

公式@eq:green-formula是**格林定理**。@fig:green-rectangle展示了四条边和证明思路。

::: proof
我们证明这两个公式
$$ \int_{\partial R} P \, dx = -\iint_R \frac{\partial P}{\partial y} \, dA , \qquad \int_{\partial R} Q \, dy = \iint_R \frac{\partial Q}{\partial x} \, dA , $$ {#eq:green-two-halves}
并将它们相加。

对第一个公式，我们逐边计算线积分。在右边和左边，$x$是常数，所以$x'(t) = 0$，且$P \, dx$的积分为0。底边是$t \mapsto (t, c)$，其中$a \le t \le b$，所以它给出$\int_a^b P(t, c) \, dt$。顶边从$(b, d)$走到$(a, d)$，与$t \mapsto (t, d)$方向相反，所以它给出$-\int_a^b P(t, d) \, dt$。因此
$$ \int_{\partial R} P \, dx = -\int_a^b \big( P(x, d) - P(x, c) \big) \, dx . $$
对每个固定的$x$，函数$y \mapsto P(x, y)$在$[c, d]$上有连续导数$\partial P / \partial y$。所以由微积分基本定理（@thm:ftc-second），$P(x, d) - P(x, c) = \int_c^d \partial P / \partial y \, (x, y) \, dy$。函数$\partial P / \partial y$在$R$上连续，所以由富比尼定理（@thm:fubini-box），累次积分可化为二重积分：
$$ \int_{\partial R} P \, dx = -\int_a^b \int_c^d \frac{\partial P}{\partial y}(x, y) \, dy \, dx = -\iint_R \frac{\partial P}{\partial y} \, dA . $$

第二个公式中角色互换。在底边和顶边，$y$是常数，所以$Q \, dy$的积分为0。右边给出$\int_c^d Q(b, y) \, dy$，左边向下走，给出$-\int_c^d Q(a, y) \, dy$。对$x$使用基本定理，并换一个顺序使用富比尼定理，
$$ \int_{\partial R} Q \, dy = \int_c^d \big( Q(b, y) - Q(a, y) \big) \, dy = \int_c^d \int_a^b \frac{\partial Q}{\partial x}(x, y) \, dx \, dy = \iint_R \frac{\partial Q}{\partial x} \, dA . $$
两个符号不同，是因为底边上$y$较小，沿$x$增加的方向；右边上$x$较大，沿$y$增加的方向。
:::

::: figure fig:green-rectangle {fig=n2-green-rectangle width=0.75}
矩形$R = [a, b] \times [c, d]$及其正向边界，每条边有一个箭头。位于$x$的一条竖直条带，与底边交于$(x, c)$，与顶边交于$(x, d)$。沿这条条带，微积分基本定理给出$P(x, d) - P(x, c) = \int_c^d P_y(x, y) \, dy$。
:::

::: example ex:green-rectangle-check (公式两边)
设$R = [0, 2] \times [0, 1]$和$\mathbf{F} = (y^2, 3xy)$。则$\operatorname{curl} \mathbf{F} = 3y - 2y = y$，且
$$ \iint_R y \, dA = \int_0^2 \int_0^1 y \, dy \, dx = 2 \cdot \tfrac{1}{2} = 1 . $$
现在计算线积分。在底边上$y = 0$，所以$P = 0$和$dy = 0$，这条边贡献 0。右边是$(2, t)$，$0 \le t \le 1$，得到$\int_0^1 Q(2, t) \, dt = \int_0^1 6t \, dt = 3$。顶边从$(2, 1)$到$(0, 1)$，其上$y = 1$，因此得到$\int_2^0 1 \, dx = -2$。在左边上$x = 0$，所以$Q = 0$和$dx = 0$。总和是$0 + 3 - 2 + 0 = 1$，与格林公式一致。
:::

::: example ex:green-rotation-field (旋转向量场)
设 $\mathbf{F} = (-y, x)$，因此 $\operatorname{curl} \mathbf{F} = 2$。对每个矩形 $R$，格林公式给出
$$ \int_{\partial R} -y \, dx + x \, dy = 2 \operatorname{area}(R) . $$
旋场沿矩形的曲线积分等于该矩形面积的两倍。在@sec:green-area中我们利用这一点来计算面积。
:::

::: check chk:green-rectangle
1. 用格林公式计算$\int_{\partial R} x y \, dx + x^2 \, dy$在$R = [0, 1] \times [0, 3]$上的值。
2. 写出$[-1, 1] \times [0, 2]$的正向边界，分为四段，每段标明起点和终点。
:::
