---
title: 辛形式
---

长度为$1$、在重力$1$作用下的单摆，其摆动角度记为$q$，动量为$p = q'$。它的能量为$H = \frac12 p^2 - \cos q$，运动方程为$q' = p$、$p' = -\sin q$。角度取值在$S^1$上，所以所有状态构成圆柱面$S^1 \times \mathbb{R}$。@fig:dfm-pendulum画出它的运动。每条轨道都位于$H$的一条等值线上，并且流动保持每个状态区域的面积。这两点都来自圆柱面上的同一个$2$-形式。

::: figure fig:dfm-pendulum {fig=g4-dfm-pendulum width=1.0}
单摆$H(q, p) = \frac12 p^2 - \cos q$。(a) 沿$q = \pi$剪开的相平面。哈密顿场$X_H = p \, \partial_q - \sin q \, \partial_p$与$H$的等值曲线相切。$H = -0.5$、$0$和$0.5$处的闭合轨道是摆动，形如$q = 2 \arcsin(k \sin s)$、$p = 2k \cos s$，其中$H = 2k^2 - 1$。在$H = 1$处的分界线$p = \pm 2 \cos(q/2)$把它们与$H = 1.6$和$2.6$处的轨道分开，后者分别在上方和下方绕行。箭头沿曲线按流动方向标出。(b) 圆柱面$S^1 \times \mathbb{R}$上的同样曲线，其中$q$是绕轴的角度，$p$是高度。绕行的轨道、分界线和$H = 0.5$处的摆动都从圆柱面背面经过，它们在背面的部分用虚线表示。
:::

## 典范形式

圆柱面是@def:tgt-cotangent-bundle的余切丛$T^*S^1$：一个状态是圆上的点$q$和$q$处的一个余向量$p \, dq$。每个余切丛都带有一个无需选择的$1$-形式。

::: definition def:dfm-tautological-form (典范一形式) {lean="none: this library has no tautological one-form yet"}
设$\pi \colon T^*M \to M$为余切丛。$T^*M$上的**典范一形式**$\lambda$定义为
$$ \lambda_\xi(v) = \xi\big( d\pi_\xi(v) \big) , \qquad \xi \in T^*M , \quad v \in T_\xi(T^*M) . $$
:::

向量$v$在点$\xi$处位于$T^*M$，投影至$M$，并将结果输入$\xi$自身。坐标图$(q^1, \dots, q^n)$ of $M$给出坐标图$(q^1, \dots, q^n, p_1, \dots, p_n)$ of $T^*M$，带有$\xi = \sum_i p_i \, dq^i$。投影$\pi$忽略了$p$，因此$d\pi(\partial_{q^i}) = \partial_{q^i}$和$d\pi(\partial_{p_i}) = 0$。然后$\lambda(\partial_{q^i}) = p_i$和$\lambda(\partial_{p_i}) = 0$，即，
$$ \lambda = \sum_{i=1}^n p_i \, dq^i . $$ {#eq:dfm-tautological}
在圆柱面上，$\lambda = p \, dq$。这个公式看起来像是坐标的选择，但由定义可知，它在所有典范坐标图中都相同。

## 辛形式

::: definition def:dfm-symplectic-form (辛形式) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
流形$M$上的**辛形式**是一个闭$2$-形式$\omega$，并且在每一点都非退化：如果$\omega_p(v, w) = 0$对所有$w \in T_pM$成立，则$v = 0$。数对$(M, \omega)$称为辛流形。
:::

在每一点，$\omega_p$是一个非退化的交错形式，所以由A2中的@thm:form-symplectic-basis，$M$的维数是偶数。曲面上的$2$-形式恰好在不是$0$的地方非退化，并且曲面上的每个$2$-形式都是闭的。因此$S^2$的面积形式$\omega$和$T^2$上的$d\theta \wedge d\varphi$都是辛形式。主要的例子是余切丛。

::: theorem thm:dfm-symplectic-canonical (典范辛形式) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
在$n$维流形$T^*M$的余切丛上，$\omega = -d\lambda$是辛形式。在每个典范坐标图中
$$ \omega = \sum_{i=1}^n dq^i \wedge dp_i , \qquad \omega^n = (-1)^{n(n-1)/2} \, n! \; dq^1 \wedge \dots \wedge dq^n \wedge dp_1 \wedge \dots \wedge dp_n . $$ {#eq:dfm-canonical}
:::

::: proof
形式$\omega$是恰当的，所以是闭的。由@eq:dfm-tautological得$d\lambda = \sum_i dp_i \wedge dq^i$，这就是第一个公式。对向量$v = \sum_i (a^i \partial_{q^i} + b_i \partial_{p_i})$，@eq:dfm-interior-covectors给出$i_v \omega = \sum_i (a^i \, dp_i - b_i \, dq^i)$。这仅在$v = 0$时等于$0$，所以$\omega$非退化。对$\omega^n$，$2$-形式$\tau_i = dq^i \wedge dp_i$两两对易，且$\tau_i \wedge \tau_i = 0$。在$(\tau_1 + \dots + \tau_n)^n$中只有不同因子的乘积存活，且$n!$种顺序各自给出$\tau_1 \wedge \dots \wedge \tau_n$。每次把$dp_i$向右移过$dq^{i+1}, \dots, dq^n$，需要$n - i$次交换，而$n - i$之和是$n(n-1)/2$。
:::

形式$\omega^n$是$T^*M$的刘维尔体积形式，且在任意点都不为$0$。对$n = 2$，该定理给出$\omega^2 = -2 \, dq^1 \wedge dq^2 \wedge dp_1 \wedge dp_2$。A2证明了每个非退化交错形式都有一个基，使其在该基下具有@eq:dfm-canonical中第一个公式的形式。达布定理指出，在辛流形的每一点附近，也都能找到这样的坐标图。它将在G16《辛几何》中证明。

## 哈密顿向量场

在每点$p$，映射$v \mapsto i_v \omega$从$T_pM$到$T_p^*M$线性且单射，且这两个空间维数相同。因此它是同构，每个余向量都是唯一一个向量$v$的$i_v \omega$。

::: definition def:dfm-hamiltonian-field (哈密顿向量场)
设$(M, \omega)$为辛流形，$H$是$M$上的光滑函数。函数$H$的**哈密顿向量场**是满足$X_H$的向量场
$$ i_{X_H} \omega = dH . $$ {#eq:dfm-hamiltonian}
:::

::: lean def:dfm-hamiltonian-field
:::

场$X_H$是光滑的，因为在坐标图中，该同构的逆具有光滑分量。在满足$\omega = \sum_i dq^i \wedge dp_i$的典范坐标中，上述证明表明，$i_{X} \omega = dH$等价于
$$ X_H = \sum_{i=1}^n \Big( \frac{\partial H}{\partial p_i} \, \partial_{q^i} - \frac{\partial H}{\partial q^i} \, \partial_{p_i} \Big) , \qquad q^{i\prime} = \frac{\partial H}{\partial p_i} , \quad p_i' = -\frac{\partial H}{\partial q^i} . $$ {#eq:dfm-hamilton-equations}
这就是哈密顿方程。对单摆，$X_H = p \, \partial_q - \sin q \, \partial_p$，描述角度随时间的变化。在带面积形式的$S^2$上，取高度$H = z$。由@eq:dfm-rotation-interior得$i_X \omega = dz$，其中$X = -y \, \partial_x + x \, \partial_y$是旋转场。所以高度的哈密顿场是绕竖直轴的旋转，它的轨道是纬线圈。

::: theorem thm:dfm-hamiltonian-flow (哈密顿流) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
设$(M, \omega)$是维数为$2n$的辛流形，$H$是光滑函数，$\theta$是$X_H$的流。

1. $X_H H = 0$，所以$H$在每条积分曲线上为常数。
2. $\mathcal{L}_{X_H} \omega = 0$，所以$\theta_t^* \omega = \omega$在$\theta_t$的定义域上成立。
3. $\mathcal{L}_{X_H} \omega^n = 0$，因此流动保持体积形式$\omega^n$。
:::

::: proof
对于性质1，$X_H H = dH(X_H) = \omega(X_H, X_H) = 0$，因为$\omega$是交错的。由@thm:dfm-cartan和$d\omega = 0$得
$$ \mathcal{L}_{X_H} \omega = d(i_{X_H} \omega) + i_{X_H} d\omega = d(dH) = 0 , $$
而@thm:tlie-invariance给出关于流的结论。对于性质3，由@sec:dfm-cartan的乘积法则得$\mathcal{L}_{X_H} \omega^n = n \, \mathcal{L}_{X_H} \omega \wedge \omega^{n-1} = 0$。
:::

第三部分是刘维尔定理：哈密顿系统的流保持状态空间中每个区域的体积。对于单摆，$n = 1$，而$\omega^1$是圆柱面上的面积形式$dq \wedge dp$。在$\mathbb{R}^{2n}$的坐标下，$X_H$的散度为$\sum_i (\partial_{q^i} \partial_{p_i} H - \partial_{p_i} \partial_{q^i} H) = 0$，而@prop:dfm-divergence-free再次给出第三部分。该程序先确认$i_{X_H} \omega = dH$来自@eq:dfm-hamilton-equations，然后对$\mathbb{R}^4$上的$20$个随机多项式函数$H$检查第一部分和第二部分。

该定理有逆命题。设$X$是满足$\mathcal{L}_X \omega = 0$的向量场。由嘉当公式，$i_X \omega$是闭形式。若它是恰当形式，即$i_X \omega = dH$，则$X = X_H$。在$S^2$上，每个闭的$1$-形式都是恰当的，这一点第10章已证明，所以保持球面面积形式的向量场都是哈密顿向量场。在环面上取$\omega = d\theta \wedge d\varphi$时，向量场$\partial_\varphi$保持$\omega$。但由@sec:dfm-closed-exact可知，$i_{\partial_\varphi} \omega = -d\theta$不是恰当形式，所以该向量场不是哈密顿向量场。

## 哈密顿系统 {#sec:dfm-symplectic-link-n4 link=N4}

N4把$\mathbb{R}^{2m}$的一个开集上的哈密顿系统写成$\mathbf{x}' = J \nabla H$（@def:lyap-hamiltonian），其中$\mathbf{x} = (\mathbf{u}, \mathbf{v})$，$\mathbf{u}' = \partial H / \partial \mathbf{v}$，$\mathbf{v}' = -\partial H / \partial \mathbf{u}$。取$\mathbf{u} = q$和$\mathbf{v} = p$时，它就是@eq:dfm-hamilton-equations。矩阵$J$在相差一个符号的意义下是$\omega$在基$\partial_q$、$\partial_p$下的矩阵，N4中$H$沿解保持为常数，这一点正是@thm:dfm-hamiltonian-flow的第一部分。形式版本适用于任意辛流形，例如$S^2$或$T^*S^1$，这些流形上不存在全局坐标。C8《经典力学》就在这一图景上建立力学。

::: check chk:dfm-symplectic
1. 计算$H = \frac12 (q^2 + p^2)$在$\mathbb{R}^2$上（取$\omega = dq \wedge dp$）的$X_H$，并描述它的流。
2. 证明 $\omega = dx \wedge dy + dz \wedge dw$ 在 $\mathbb{R}^4$ 上是辛的，并计算 $\omega \wedge \omega$。
3. 在带有面积形式的$S^2$上，对$H = x$，哪个向量场是$X_H$？
:::
