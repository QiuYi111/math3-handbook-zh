---
title: 哈密顿流及其截面
---

一个具有$m$个自由度的哈密顿系统在$\mathbb{R}^{2m}$（@eq:lyap-hamiltonian）的一个开集上是$\mathbf{x}' = J \nabla H(\mathbf{x})$的。这里$\mathbf{x} = (\mathbf{q}, \mathbf{p})$包含位置和动量，且
$$ J = \begin{pmatrix} 0 & I_m \\ -I_m & 0 \end{pmatrix} , \qquad \omega(\mathbf{u}, \mathbf{w}) = \mathbf{u}^{\mathsf T} J \mathbf{w} = \sum_{k=1}^{m} (u_{q_k} w_{p_k} - u_{p_k} w_{q_k}) $$ {#eq:apm-omega}
$\omega$是 A2 的标准交错形式的矩阵。当$m = 1$时，向量场$(H_p, -H_q)$的散度为$H_{pq} - H_{qp} = 0$，因此由刘维尔定理，流$\varphi_t$保持面积（@prop:dep-volume）。当$H$还依赖于$t$且以$\tau$为周期时，同样成立。@thm:dep-liouville的证明只用到变分方程，其矩阵在每个时刻的迹为$0$，因此周期映射$\mathbf{x}(0) \mapsto \mathbf{x}(\tau)$的行列式为$1$。

@fig:apm-opening中的受踢转子是这类系统的极限情形：力$K \sin\theta$在整数时刻以短脉冲形式作用。它的周期映射为
$$ T_K(\theta, r) = (\theta + r + K\sin\theta, \ r + K\sin\theta) . $$ {#eq:apm-standard}
它是踢$(\theta, r) \mapsto (\theta, r + K\sin\theta)$与自由运动$(\theta, r) \mapsto (\theta + r, r)$的复合。二者都是剪切变换，雅可比行列式为$1$，因此$T_K$处处的行列式为$1$。@fig:apm-area追踪两个圆盘在$T_{0.97}$下的运动。

::: figure fig:apm-area {fig=n10-apm-area panels=2 width=1.0}
圆盘及其在$T_K$下的像，$K = 0.97$，位于平面内。(a)~以$(\pi - 1, 0)$为圆心、半径为$0.4$的圆盘及其在$T_K, \dots, T_K^5$下的像。它们绕$(\pi, 0)$顺时针转动并发生剪切。(b)~以$(0.5, 0.2)$为圆心、半径为$0.3$的圆盘及其在$T_K, T_K^2, T_K^3$下的像。它们沿一条过$(0, 0)$的曲线被拉伸成细针状，其长度超过圆盘宽度的三倍。每个像的面积都与原圆盘相同，精确到三位数字。
:::

::: definition def:apm-area-preserving (保面积映射)
设$W \subseteq \mathbb{R}^2$为开集。映射$f \colon W \to \mathbb{R}^2$属于类$C^1$；若它是单射且对每个$\mathbf{x} \in W$都有$\det Df(\mathbf{x}) = 1$，则称它为**保面积映射**。圆柱面$\mathbb{S} \times I$上的映射，其中$\mathbb{S} = \mathbb{R}/2\pi\mathbb{Z}$在本章中定义（不是$\mathbb{R}/\mathbb{Z}$中的@sec:orb-circle），，值域为区间$I$，若其到$\mathbb{R} \times I$的提升$F$保持面积，则它保持面积，其中$F(\theta + 2\pi, r) = F(\theta, r) + (2\pi, 0)$。
:::

由反函数定理，$f$是$W$到开集$f(W)$上的微分同胚。因此对每个紧致的 Jordan 可测集$D \subseteq W$，变量替换（@thm:change-of-variables）给出$v(f(D)) = v(D)$。映射$T_K$在平面上保持面积；由于$T_K(\theta + 2\pi, r) = T_K(\theta, r) + (2\pi, 0)$和$T_K(\theta, r + 2\pi) = T_K(\theta, r) + (2\pi, 2\pi)$，它在圆柱面上和环面上也保持面积。

## 两个自由度系统的截面

对于$m = 2$，流在$\mathbb{R}^4$中保持体积，并保持能量$H$。同一水平集$H = E$上的轨道填满一个三维集合，庞加莱截面在曲面上截取它。流的导数保持的不只是体积。

::: lemma lem:apm-flow-omega (流保持$\omega$)
设$H$属于$C^2$类，且$X(t) = D\varphi_t(\mathbf{x})$成立。则$X(t)^{\mathsf T} J X(t) = J$成立，即对所有向量$\mathbf{u}$和$\mathbf{w}$，$\omega(X\mathbf{u}, X\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$成立。
:::

::: proof
由@thm:dep-differentiable，$X' = JSX$，且$X(0) = I$，其中$S$是$H$在$\varphi_t(\mathbf{x})$处的海森矩阵，它是对称的。由于$J^{\mathsf T} J = I$和$J^2 = -I$，
$$ (X^{\mathsf T} J X)' = X^{\mathsf T} \big( S J^{\mathsf T} J + J J S \big) X = X^{\mathsf T} (S - S) X = 0 . $$
所以$X^{\mathsf T} J X$始终等于它在$t = 0$处的值$J$。
:::

::: theorem thm:apm-poincare-section (庞加莱截面保持面积)
设$H$在开集$W \subseteq \mathbb{R}^4$上属于$C^2$类，设$E$是$H$的一个值，并设
$$ \Sigma = \{ \mathbf{x} \in W : q_1 = 0, \ H(\mathbf{x}) = E, \ \partial H / \partial p_1 (\mathbf{x}) > 0 \} . $$
在它的每一点附近，$\Sigma$是一个以$(q_2, p_2)$为坐标的曲面。设$U \subseteq \Sigma$为开集，$\tau \colon U \to \mathbb{R}$属于$C^1$类，且$P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$成立。那么用坐标$(q_2, p_2)$写出的$P$，其雅可比行列式为$1$。
:::

::: proof
隐函数定理在$\Sigma$的每一点附近从$H(0, q_2, p_1, p_2) = E$中解出$p_1$，所以$(q_2, p_2)$是坐标。向量$\mathbf{u}$与$\Sigma$相切当且仅当$u_{q_1} = 0$和$\nabla H \cdot \mathbf{u} = 0$成立。对于两个这样的向量，$k = 1$在@eq:apm-omega中的各项都为零，所以$\omega(\mathbf{u}, \mathbf{w}) = u_{q_2} w_{p_2} - u_{p_2} w_{q_2}$成立。这是坐标向量$\bar{\mathbf{u}} = (u_{q_2}, u_{p_2})$和$\bar{\mathbf{w}}$的行列式。

设$\mathbf{F} = J \nabla H$为该场。链式法则给出$DP(\mathbf{x})\mathbf{u} = X\mathbf{u} + (D\tau(\mathbf{x})\mathbf{u}) \, \mathbf{F}$，其中$X = D\varphi_{\tau(\mathbf{x})}(\mathbf{x})$和$\mathbf{F}$在$P(\mathbf{x})$处取值。对每个向量$\mathbf{v}$，$\omega(\mathbf{F}, \mathbf{v}) = \nabla H^{\mathsf T} J^{\mathsf T} J \mathbf{v} = \nabla H \cdot \mathbf{v}$成立。流保持$H$，所以对沿$\Sigma$切向的$\mathbf{u}$，$\nabla H \cdot X\mathbf{u} = \nabla H \cdot \mathbf{u} = 0$成立。展开得，
$$ \omega(DP\mathbf{u}, DP\mathbf{w}) = \omega(X\mathbf{u}, X\mathbf{w}) + (D\tau \, \mathbf{w}) \, \omega(X\mathbf{u}, \mathbf{F}) + (D\tau \, \mathbf{u}) \, \omega(\mathbf{F}, X\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w}) , $$
由@lem:apm-flow-omega和$\omega(\mathbf{F}, \mathbf{F}) = 0$可知。若$N$是$DP$在坐标下的矩阵，则左边为$\det(N\bar{\mathbf{u}}, N\bar{\mathbf{w}}) = \det N \det(\bar{\mathbf{u}}, \bar{\mathbf{w}})$。所以$\det N = 1$。
:::

::: example ex:apm-oscillators (两个振子)
设$H = \frac12 (p_1^2 + \nu_1^2 q_1^2) + \frac12 (p_2^2 + \nu_2^2 q_2^2)$，其中$\nu_1, \nu_2 > 0$。每一对$(q_k, p_k)$沿椭圆运动，角速度为$\nu_k$；经过时间$2\pi/\nu_1$后，轨道回到$q_1 = 0$，且$p_1 > 0$成立。设$\beta = 2\pi\nu_2/\nu_1$。则
$$ P(q_2, p_2) = \Big( q_2 \cos\beta + \frac{p_2}{\nu_2} \sin\beta , \ -\nu_2 q_2 \sin\beta + p_2 \cos\beta \Big) , $$
行列式为$\cos^2\beta + \sin^2\beta = 1$。该截面是圆盘$\frac12 (p_2^2 + \nu_2^2 q_2^2) < E$，且$P$将每条椭圆$p_2^2 + \nu_2^2 q_2^2 = c$旋转角度$\beta$。若$\nu_2/\nu_1$是有理数，则$P$的每条轨道都是周期的。否则每条轨道都在其椭圆中稠密，就像@thm:orb-irrational-rotation的旋转那样。
:::

振子系统是可积系统：第二个第一积分$\frac12 (p_2^2 + \nu_2^2 q_2^2)$把截面分成不变曲线。振子的微小耦合会破坏这个积分。@sec:apm-chaos展示了这种耦合系统的截面；在某些地方不变曲线仍存在，在另一些地方则让位于混沌区域。

::: check chk:apm-liouville
1. 把$T_K$按正确顺序写成两个剪切的复合，并求每个剪切的逆。
2. $(x, y) \mapsto (2x, y/2)$保持面积吗？它保持关于$0$的圆吗？
3. 当$\nu_2 = 2\nu_1$成立时，@ex:apm-oscillators的庞加莱映射是什么？
:::
