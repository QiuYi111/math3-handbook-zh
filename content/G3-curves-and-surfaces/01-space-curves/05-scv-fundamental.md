---
title: 曲线的基本定理
---

N2 在备注中指出，曲率和挠率确定一条曲线（@rem:cur-fundamental-theorem）。我们现在来证明这一点。证明是将弗雷涅方程倒过来处理。我们不是从给定的框架中读出$\kappa$和$\tau$，而是以$\kappa$和$\tau$为已知条件，求解框架的方程，然后对切向量进行积分得到曲线。有两个要点需要特别注意：方程的解必须是一个正交归一框架，且由此构建出的曲线必须具有给定的曲率和挠率。

## 框架保持正交归一

将框架表示为矩阵 $F$，其行分别为 $\mathbf{T}$、$\mathbf{N}$ 和 $\mathbf{B}$。Frenet 方程 @eq:cur-frenet 表示 $F' = KF$ 与
$$ K = \begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix} , \qquad K^{\mathsf T} = -K . $$ {#eq:scv-frenet-matrix}
一个标架是正交归一的，当且仅当$F$是正交矩阵，即$FF^{\mathsf T} = I$。反对称的$K$保持这一性质。

::: lemma lem:scv-skew-orthonormal (反对称方程组使标架保持正交归一)
设$K : [a, b] \to \mathbb{R}^{3 \times 3}$连续，对所有$s$都有$K(s)^{\mathsf T} = -K(s)$；又设$F$满足$F' = KF$，且$F(s_0)$是正交矩阵。则对所有$s \in [a, b]$，$F(s)$是正交矩阵，且$\det F(s) = \det F(s_0)$成立。
:::

::: proof
设$P = FF^{\mathsf T}$。由乘积法则和$K^{\mathsf T} = -K$可得
$$ P' = F'F^{\mathsf T} + F(F')^{\mathsf T} = KFF^{\mathsf T} + FF^{\mathsf T}K^{\mathsf T} = KP - PK . $$
这是关于$P$的九个元素的线性方程组，系数连续，且$P(s_0) = I$。常数函数$I$也满足同一方程组，因为$KI - IK = 0$。由@thm:scv-linear-ode的唯一性可知，对所有$s$有$P(s) = I$。因此$F(s)$是正交矩阵，且$\det F(s) = \pm 1$。在区间上取值于$\{1, -1\}$的连续函数是常数，这是由介值定理得出的。
:::

## 定理

::: theorem thm:scv-fundamental (曲线局部理论的基本定理)
设$I$是一个区间，$\kappa : I \to \mathbb{R}$是$C^1$类函数，且$\kappa > 0$；$\tau : I \to \mathbb{R}$连续。

1. 存在一条单位速度曲线$\boldsymbol{\beta} : I \to \mathbb{R}^3$，它是$C^3$类曲线，曲率为$\kappa$，挠率为$\tau$。
2. 给定$s_0 \in I$、一点$\mathbf{p}_0$以及满足$\mathbf{B}_0 = \mathbf{T}_0 \times \mathbf{N}_0$的正交归一基$\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$，则存在唯一一条这样的曲线，满足$\boldsymbol{\beta}(s_0) = \mathbf{p}_0$，且在$s_0$处的标架为$\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$。
3. 在$I$上、曲率$\kappa$和扭率$\tau$的单位速度曲线，经恰当刚体运动后彼此相等：$\boldsymbol{\beta}_2 = M \circ \boldsymbol{\beta}_1$。
:::

::: proof
*存在性。* 先设$I = [a, b]$。设$F$是$F' = KF$在$I$上的解，满足$K$等于@eq:scv-frenet-matrix，其中$F(s_0)$是以$\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$为行的矩阵（@thm:scv-linear-ode）。把它的各行记为$\mathbf{T}, \mathbf{N}, \mathbf{B}$。由@lem:scv-skew-orthonormal，对每个$s$，它们都构成正交归一基，且$\det F = \det F(s_0) = 1$，所以$\mathbf{B} = \mathbf{T} \times \mathbf{N}$。令
$$ \boldsymbol{\beta}(s) = \mathbf{p}_0 + \int_{s_0}^s \mathbf{T}(u)\,du . $$
然后 $\boldsymbol{\beta}' = \mathbf{T}$ 的长度是 $1$，且 $\boldsymbol{\beta}'' = \mathbf{T}' = \kappa\mathbf{N}$。由于 $\kappa$ 和 $\mathbf{N}$ 属于类别 $C^1$，因此 $\boldsymbol{\beta}$ 属于类别 $C^3$。它的曲率是 $\lVert \kappa\mathbf{N} \rVert = \kappa$，其主法向量是 $\mathbf{T}'/\kappa = \mathbf{N}$，其副法向量是 $\mathbf{T} \times \mathbf{N} = \mathbf{B}$。由 $\mathbf{B}' = -\tau\mathbf{N}$ 可得，它的扭率是 $\tau$（@def:torsion）。

*唯一性。* 设$\tilde{\boldsymbol{\beta}}$是另一条这样的曲线，在$s_0$处有相同的点和标架。由@thm:frenet-equations，它的标架$\tilde F$满足$\tilde F' = K\tilde F$，其中$K$相同，且在$s_0$处的值也相同。由@thm:scv-linear-ode得$\tilde F = F$。因此$\tilde{\boldsymbol{\beta}}' = \mathbf{T} = \boldsymbol{\beta}'$，两条曲线在$s_0$处相等，所以处处相等。

*任意区间。* 如果$I$不是有界闭区间，它就是闭区间$[a_n, b_n]$的并，这些区间都包含$s_0$，且随$n$增大而变大。由唯一性，这些区间上的曲线在重叠部分一致，合起来就是$I$上的曲线。

*刚体运动。* 设$\boldsymbol{\beta}_1$和$\boldsymbol{\beta}_2$的曲率都是$\kappa$，挠率都是$\tau$，标架分别为$F_1$和$F_2$。设$Q$是把$\boldsymbol{\beta}_1$在$s_0$处的标架映到$\boldsymbol{\beta}_2$的标架的矩阵：$Q = F_2(s_0)^{\mathsf T}F_1(s_0)$。它是正交矩阵，且$\det Q = 1 \cdot 1 = 1$。令$M(\mathbf{x}) = Q\mathbf{x} + \boldsymbol{\beta}_2(s_0) - Q\boldsymbol{\beta}_1(s_0)$。由@prop:scv-invariance，曲线$M \circ \boldsymbol{\beta}_1$的曲率为$\kappa$，挠率为$\tau$，在$s_0$处以$QF_1(s_0)$为行构成标架。这正是$\boldsymbol{\beta}_2$在$s_0$处的标架，且$M(\boldsymbol{\beta}_1(s_0)) = \boldsymbol{\beta}_2(s_0)$。由第2部分，$M \circ \boldsymbol{\beta}_1 = \boldsymbol{\beta}_2$。
:::

定理说，具有$\kappa > 0$的空间曲线的形状，由作为弧长函数的曲率和挠率这两个函数决定。它们就是它的[自然方程]{.idx}。两条曲线若$\kappa$相同而$\tau$相反，则互为镜像。第一条曲线的镜像的挠率为$-\tau$，这由@prop:scv-invariance得出；由第3部分，它与第二条曲线相差一个正常运动。所以两者相差一个非正常运动。

## 常曲率和常挠率

::: corollary cor:scv-helix-unique (具有常曲率和常挠率的曲线)
设$\kappa > 0$，$\tau$为常数。每条曲率为$\kappa$、挠率为$\tau$的单位速度曲线，在正常刚体运动下都等同于此处的螺旋线：
$$ \boldsymbol{\beta}(s) = \big(r\cos(s/w), \, r\sin(s/w), \, cs/w\big) , \qquad r = \frac{\kappa}{\kappa^2 + \tau^2} , \quad c = \frac{\tau}{\kappa^2 + \tau^2} , \quad w = \sqrt{r^2 + c^2} . $$
当$\tau = 0$时，它是半径为$1/\kappa$的圆。
:::

::: proof
由@ex:cur-helix-frenet，这条螺旋线的曲率为$r/w^2$，挠率为$c/w^2$，对$c \le 0$也成立。给定$r$和$c$，有$w^2 = r^2 + c^2 = 1/(\kappa^2 + \tau^2)$，所以$r/w^2 = \kappa$，$c/w^2 = \tau$。其余由@thm:scv-fundamental的第3部分完成。
:::

因此，螺旋线在空间曲线中的地位就像圆在平面曲线中的地位：它是唯一在每一点看起来都相同的曲线。把螺旋线沿自身移动的刚体运动（称为螺旋运动）会把点$s$移到点$s + \ell$，对每个$\ell$都成立。@fig:scv-helix-family展示了$\kappa = 1$的螺旋线。当$\tau$从$0$增大时，圆逐渐展开为螺旋线，其半径逐渐减小，螺距先增大后减小。

::: figure fig:scv-helix-family {fig=g3-scv-helix-family width=1.0}
五条长度相同的单位速度曲线，其中曲率为$\kappa = 1$，挠率分别为$0$、$0.3$、$0.7$、$1.2$和$2$。每条都是半径为$\kappa/(\kappa^2 + \tau^2)$的螺旋线，第一条是单位圆。
:::

同样的想法也适用于周期函数。如果$\kappa$和$\tau$具有周期$\ell$，则曲线$s \mapsto \boldsymbol{\beta}(s + \ell)$与$\boldsymbol{\beta}$具有相同的曲率和挠率。

::: corollary cor:scv-periodic (周期性曲率与挠率)
若$\kappa$和$\tau$在$\mathbb{R}$上有定义，且周期为$\ell > 0$，则存在正常刚体运动$M$，使对所有$s$都有$\boldsymbol{\beta}(s + \ell) = M(\boldsymbol{\beta}(s))$。该曲线以$\ell$为周期闭合，当且仅当$M$是恒等变换。
:::

::: proof
由@thm:scv-fundamental的第3部分，对$\boldsymbol{\beta}$和$s \mapsto \boldsymbol{\beta}(s + \ell)$应用该部分可得$M$。若$M$是恒等变换，则$\boldsymbol{\beta}(s + \ell) = \boldsymbol{\beta}(s)$。反之，设曲线以周期$\ell$闭合。则$M$固定点$\boldsymbol{\beta}(s_0)$，其线性部分$Q$固定$s_0$处的标架。所以$Q = I$，且$M$是恒等变换。
:::

对大多数周期性的$\kappa$和$\tau$，运动$M$不是恒等变换，曲线也不闭合。曲线在各个周期上的部分彼此全等，如@fig:scv-rebuild中的曲线所示。

::: check chk:scv-fundamental
1. 哪些单位速度曲线具有$\kappa = 2$和$\tau = 0$？哪些具有$\kappa = 1$和$\tau = -1$？
2. 在@lem:scv-skew-orthonormal的证明中，$K^{\mathsf T} = -K$在哪里被使用了？
3. 一条单位速度曲线在$s \le 0$时满足$\kappa(s) = 1$和$\tau(s) = 0$，在$s > 0$时满足$\kappa(s) = 1$和$\tau(s) = 1$。描述这条曲线。
:::
