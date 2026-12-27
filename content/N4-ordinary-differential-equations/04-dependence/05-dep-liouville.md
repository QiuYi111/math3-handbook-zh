---
title: 利奥维尔公式
---

流动的导数$D\varphi_t(\boldsymbol{\xi})$是一个矩阵，其行列式说明了时间$t$映射在$\boldsymbol{\xi}$附近如何改变体积。这个行列式满足一个一阶线性方程，其系数是场的散度。@ex:dep-variational-pendulum的摆具有$\det X(1.5) = 1$，本节的公式解释了这一点。

## 线性方程组解的行列式

我们从一个关于线性系统的基本事实开始，该事实将在第五章中再次使用。设 $A(t)$ 是区间 $J$ 上的连续 $n \times n$ 矩阵函数。回顾一下，方阵的迹 $\operatorname{tr} B$ 是其对角线元素的和。

::: lemma lem:dep-det (解的行列式)
解$X \colon J \to \mathbb{R}^{n \times n}$得$X' = A(t) X$。然后
$$ \frac{d}{dt} \det X(t) = \operatorname{tr} A(t) \, \det X(t) , \qquad \text{so} \qquad \det X(t) = \det X(t_0) \exp \int_{t_0}^t \operatorname{tr} A(s) \, ds . $$ {#eq:dep-det}
:::

::: proof
首先证明：对于固定矩阵$B$，当$h \to 0$时，$\det(I + hB) = 1 + h \operatorname{tr} B + O(h^2)$成立。行列式是$n$个元素的乘积之和，每行每列各取一个。$\prod_i (1 + h b_{ii}) = 1 + h \sum_i b_{ii} + O(h^2)$是对角元素的乘积。其他每个乘积至少包含两个非对角元素，而每个这样的元素都含有因子$h$，因此该乘积是$O(h^2)$。

现在固定 $t$。由于 $X$可微，$X(t + h) = X(t) + hA(t)X(t) + E(h)$与$E(h)/h \to 0$相乘，因此得到 $X(t + h) = \big(I + hA(t)\big) X(t) + E(h)$。行列式是矩阵元素的多项式，所以它也是可微的，且
$$ \det X(t + h) = \det\big( (I + hA(t)) X(t) \big) + o(h) = \big( 1 + h \operatorname{tr} A(t) \big) \det X(t) + o(h) . $$
减去$\det X(t)$，除以$h$，令$h \to 0$。这是第一个公式。第二个是线性方程$u' = \operatorname{tr} A(t)\, u$对$u = \det X$的解。
:::

特别地，$\det X(t)$要么从不$0$，要么始终$0$。一个在某时刻可逆的解矩阵，在所有时刻都是可逆的。对于常数矩阵$A$和$X(t) = e^{tA}$，该引理给出
$$ \det e^{tA} = e^{t \operatorname{tr} A} . $$ {#eq:dep-det-exp}

## 流量的公式

对于类为$C^1$的域$\mathbf{f} = (f_1, \dots, f_n)$，雅可比矩阵的迹是散度：
$$ \operatorname{div} \mathbf{f} = \operatorname{tr} D\mathbf{f} = \frac{\partial f_1}{\partial x_1} + \dots + \frac{\partial f_n}{\partial x_n} . $$
N2 在平面中定义了它（@def:divergence-plane），并且在$\mathbb{R}^n$中公式相同。

::: theorem thm:dep-liouville (利奥维尔公式)
设$\mathbf{f}$在开集$W \subseteq \mathbb{R}^n$上属于类$C^1$，其在$\Omega$上的流为$\varphi$。则对$(t, \boldsymbol{\xi}) \in \Omega$
$$ \det D\varphi_t(\boldsymbol{\xi}) = \exp \int_0^t \operatorname{div} \mathbf{f}\big( \varphi_s(\boldsymbol{\xi}) \big) \, ds . $$ {#eq:dep-liouville}
:::

::: proof
由@thm:dep-differentiable，$D\varphi_t(\boldsymbol{\xi}) = X(t)$，其中$X$满足变分方程，具有$A(s) = D\mathbf{f}(\varphi_s(\boldsymbol{\xi}))$和$X(0) = I$。此处$\operatorname{tr} A(s) = \operatorname{div} \mathbf{f}(\varphi_s(\boldsymbol{\xi}))$与$\det X(0) = 1$。应用@lem:dep-det。
:::

我们称@eq:dep-liouville和@eq:dep-det为**利奥维尔公式**。对于依赖时间的系统$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$，相同的证明可得$\det D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi}) = \exp \int_{t_0}^t \operatorname{div}_{\mathbf{x}} \mathbf{f}(s, \mathbf{x}(s; \boldsymbol{\xi})) \, ds$，其中在变量$\mathbf{x}$上的散度成立。

@eq:dep-liouville的右边是正数。因此，每个时间$t$映射的导数的行列式为正：流动不会将空间翻转。

## 体积

雅可比行列式衡量一个映射的体积变化（@thm:change-of-variables）。借助利奥维尔公式，这便成为关于流的陈述。

::: proposition prop:dep-volume (移动区域的体积)
设$\mathbf{f}$在$W$上属于类$C^1$，设$t$为一个时间，设$D \subseteq W_t$是紧致且乔丹可测的。则
$$ \operatorname{vol} \varphi_t(D) = \int_D \exp \Big( \int_0^t \operatorname{div} \mathbf{f}\big( \varphi_s(\boldsymbol{\xi}) \big) \, ds \Big) \, d\boldsymbol{\xi} . $$
特别是：

1. 如果$\operatorname{div} \mathbf{f} = 0$在$W$上，则$\operatorname{vol} \varphi_t(D) = \operatorname{vol} D$。
2. 如果$\operatorname{div} \mathbf{f} = c$是常数，则$\operatorname{vol} \varphi_t(D) = e^{ct} \operatorname{vol} D$。
3. 如果$\operatorname{div} \mathbf{f} \le -c < 0$在$W$上，则$\operatorname{vol} \varphi_t(D) \le e^{-ct} \operatorname{vol} D$对$t \ge 0$成立。
:::

::: proof
时间-$t$映射是开集$W_t$到$W_{-t}$（@sec:dep-differentiable）的微分同胚。@thm:change-of-variables与函数$1$构成$\operatorname{vol} \varphi_t(D) = \int_D |\det D\varphi_t|$。代入@eq:dep-liouville，其值为正。三种情形由被积函数的界推出。
:::

体积的变化率是$\frac{d}{dt} \operatorname{vol} \varphi_t(D) = \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$，即移动区域上散度的积分。这等于@exr:dep-volume-rate，符合N2中散度作为场每单位面积产生面积速率的含义。

## 保持体积的场

单摆$x' = v$、$v' = -\sin x$的散度为$\partial v/\partial x + \partial(-\sin x)/\partial v = 0$。因此它的流保持面积，这解释了@ex:dep-variational-pendulum中的$\det X(1.5) = 1$。每个系统都同样成立。
$$ x' = \frac{\partial H}{\partial v}(x, v) , \qquad v' = -\frac{\partial H}{\partial x}(x, v) $$ {#eq:dep-hamilton-form}
设函数 $H$ 属于 $C^2$ 类，因为它的散度是 $\partial^2 H / \partial x \partial v - \partial^2 H / \partial v \partial x = 0$。单摆就是这种形式，其中 $H = \tfrac12 v^2 - \cos x$；每个方程 $x'' = g(x)$ 也是这种形式，其中 $H = \tfrac12 v^2 - G(x)$，且 $G' = g$。形如 @eq:dep-hamilton-form 的系统是哈密顿系统，第10章将研究这类系统。函数 $H$ 是第一积分（@def:exu-first-integral），因此轨线位于它的等值线上，并且流动还保持面积不变。

摩擦去掉了第二个性质。阻尼摆 $x' = v$、$v' = -\sin x - cv$ 的散度是 $-c$，由 @prop:dep-volume 可知，它的流动把面积乘以 $e^{-ct}$。@fig:dep-liouville 展示了一个初始状态圆盘在两种流动下的变化。无摩擦时，圆盘沿 $H$ 的等值线被拉长，但面积保持不变。有 $c = 0.4$ 时，圆盘缩小，每经过 $1.5$ 个时间单位，面积就乘以 $e^{-0.6} \approx 0.55$。

::: figure fig:dep-liouville {fig=n4-dep-liouville width=0.85}
以 $(0, 1.5)$ 为中心、半径为 $0.4$ 的圆盘，以及它在时间 $1.5$、$3$ 和 $4.5$ 时的像。灰色曲线是 $H = \tfrac12 v^2 - \cos x$ 的等值线。无摩擦的单摆中，这些像被拉长，每个像的面积都是 $0.503$。有摩擦的单摆 $c = 0.4$ 中，面积分别是 $0.276$、$0.151$ 和 $0.083$，即 $0.503 e^{-0.4t}$。
:::

一个保持体积不变的流动不可能存在一个吸引球内所有点的平衡点，因为这样球内的点会被带到一个更小的球中，而该小球的体积更小。

::: example ex:dep-liouville-linear (一个平面线性系统)
对于 $\mathbf{x}' = A\mathbf{x}$，其中 $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$，散度是 $a + d = \operatorname{tr} A$。像 $x' = x$、$y' = -y$ 这样的鞍点保持面积，而迹满足 $\operatorname{tr} A < 0$ 的焦点则使面积乘以 $e^{t \operatorname{tr} A}$。
:::

::: check chk:dep-liouville
1. 不计算 $e^{tA}$，求 $A = \begin{bmatrix} 1 & 2 \\ 3 & -4 \end{bmatrix}$ 的 $\det e^{tA}$。
2. $x' = y$和$y' = x - x^3 - y$的流动是否保持面积？求单位正方形在$t = 2$处像的面积。
3. 为什么$\det D\varphi_t(\boldsymbol{\xi})$永远不会为负数？
:::
