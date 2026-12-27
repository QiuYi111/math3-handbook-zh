---
title: 弗罗贝尼乌斯定理
---

平面场$du = yu \, dx + xu \, dy$在$\mathbb{R}^3$上看起来是弯的，其实是平直的，只是换了一套坐标。令$w = u e^{-xy}$。则
$$ dw = e^{-xy} \big( du - yu \, dx - xu \, dy \big) , $$
所以这些平面是$\ker dw$。在坐标图$(x, y, w)$中，它们是水平平面。它们的积分曲面是$u = c \, e^{xy}$。图@fig:frb-flat-chart显示了换坐标图前后的曲面。本节证明，每个对合分布都有这样的坐标图。

::: figure fig:frb-flat-chart {fig=g4-frb-flat-chart width=1.0}
平坦坐标图。(a) 在正方形$\lvert x \rvert, \lvert y \rvert \le 1$上方，平面场$du = yu \, dx + xu \, dy$的积分曲面$u = c \, e^{xy}$，对应五个不同的$c$。(b) 在坐标图$(x, y, w)$中，用$w = u e^{-xy}$表示的同一组曲面，它们变成了平行平面$w = c$。
:::

::: definition def:frb-flat-chart (平坦坐标图)
设$\mathcal{D}$是定义在$M$上的秩为$k$的分布。当对每个$q \in U$，$\mathcal{D}_q$在$q$处由$\partial/\partial x^1, \dots, \partial/\partial x^k$张成时，称坐标图$(U, (x^i))$为$\mathcal{D}$的平坦坐标图。
:::

::: lean def:frb-flat-chart
:::

在平坦坐标图中，切片$x^{k+1} = c^{k+1}, \dots, x^n = c^n$是积分流形。所以，在每个点都有平坦坐标图的分布是可积的。在$\mathbb{R}^3 \setminus \{0\}$上，球面角和半径按这个顺序，给出了平面场$p^\perp$的平坦坐标图：远离$z$轴时成立；在轴附近，旋转后成立。

::: theorem thm:frb-frobenius (弗罗贝尼乌斯定理) {lean="none: Mathlib has no Frobenius theorem"}
对于在$M$上的秩为$k$的分布$\mathcal{D}$，下列条件等价。

1. $\mathcal{D}$是对合的。
2. $\mathcal{D}$是可积的。
3. $M$的每一点都有关于$\mathcal{D}$的平坦坐标图。
:::

这个命题就是**弗罗贝尼乌斯定理**。平坦坐标图给出积分流形，所以 3 蕴含 2；2 蕴含 1 由@thm:frb-integrable-involutive得到。要做的是从括号关系推出坐标图。证明对$k$用归纳法。$k = 1$的情形就是流盒定理。在归纳这一步中，我们把$\mathcal{D}$中的一个场拉直，证明$\mathcal{D}$沿它的流不变，然后转到切片上秩为$k - 1$的分布。

::: proof
我们对$k$用归纳法证明 1 蕴含 3。这个问题是局部的，所以设$M$是$\mathbb{R}^n$的一个开集，且$p = 0$。对于$k = 1$，$\mathcal{D}$的一个局部标架$X$满足$X_0 \ne 0$，而@thm:vff-flow-box给出一张坐标图，在其中$X = \partial/\partial x^1$。这张坐标图是平坦的。

设$k \ge 2$，并假设秩为$k - 1$的情形成立。在$0$附近取$\mathcal{D}$的一个局部标架$X_1, \dots, X_k$。由@thm:vff-flow-box，在$0$处有一张坐标图$(y^i)$，满足$y(0) = 0$，在其中$X_1 = \partial/\partial y^1$。对于$j \ge 2$，把$X_j$换成$X_j - (X_j y^1) X_1$。新的场仍构成局部标架，而且现在有$X_j y^1 = 0$：对$j \ge 2$，$X_j$沿$\partial/\partial y^1$的分量为$0$。把坐标图缩小到坐标$y$中的立方体$U = (-\varepsilon, \varepsilon)^n$。

第一步：$\mathcal{D}$沿$y^1$不变。在坐标图中，$X_1$是常量，所以$[X_1, X_j] = \partial X_j / \partial y^1$，即每个分量的导数。它沿$\partial/\partial y^1$的分量为$\partial(X_j y^1)/\partial y^1 = 0$。由对合性，$[X_1, X_j] = \sum_l c_j^l X_l$，其中$c_j^l$光滑。把两边作用于$y^1$，得到$c_j^1 = 0$。所以对$j \ge 2$，
$$ \frac{\partial X_j}{\partial y^1} = \sum_{l \ge 2} c_j^l X_l . $$ {#eq:frb-frame-ode}
固定$u = (y^2, \dots, y^n)$，令$W(t)$为$n \times (k-1)$矩阵，其在$(t, u)$处的各列为$X_2, \dots, X_k$。则@eq:frb-frame-ode给出$W' = W C$，其中$C(t)$是矩阵$(c_j^l)$。令$\Phi$是$\Phi' = \Phi C$满足$\Phi(0) = I$的解。则$\Phi(t)$可逆：$(\det\Phi)' = \operatorname{tr} C \det\Phi$，且$\det\Phi(0) = 1$，所以$\det\Phi(t)$是$\operatorname{tr} C$的积分的指数，它不为$0$。而$W(0)\Phi(t)$与$W$满足同一个线性方程，且在$t = 0$处取值相同。所以$W(t) = W(0)\Phi(t)$，$W(t)$的各列与$W(0)$的各列张成同一个空间。

第二步：切片上的分布。设$V = (-\varepsilon, \varepsilon)^{n-1}$，坐标为$u$。由第一步，$X_2, \dots, X_k$在$(t, u)$处张成的空间$\mathcal{E}_u$与$t$无关。它位于$\partial/\partial y^2, \dots, \partial/\partial y^n$张成的空间内，所以它是$V$上秩为$k - 1$的分布，局部标架为$X_2(0, u), \dots, X_k(0, u)$。它是对合的。把$V$上$\mathcal{E}$中的场$Y$、$Z$延拓到$U$，且不依赖$y^1$，则它们仍在$\mathcal{D}$中。它们在$U$中的括号，就是它们在$V$中的括号的延拓。它在$\mathcal{D}$中，且不含$\partial/\partial y^1$方向的分量，所以它在$X_2, \dots, X_k$张成的空间中，而这个空间就是$\mathcal{E}$。

第3步：坐标卡。由秩$k - 1$的假设，在$0$处存在$V$的一个坐标卡$(z^2, \dots, z^n)$，它关于$\mathcal{E}$是平坦的。令$x = (y^1, z^2(u), \dots, z^n(u))$。它关于$y$的雅可比矩阵是对角分块矩阵，分块为$1$和$\partial z / \partial u$，因此$x$是$0$处的坐标卡。它的逆是$(x^1, x') \mapsto (x^1, z^{-1}(x'))$。所以$\partial/\partial x^1 = \partial/\partial y^1 = X_1$；并且当$j \ge 2$时，向量场$\partial/\partial x^j$是$\partial/\partial z^j$的延拓，且不依赖于$y^1$。因此$\partial/\partial x^1, \dots, \partial/\partial x^k$与$\mathcal{E}$一起张成$X_1$，即$\mathcal{D}$。坐标卡$x$是平坦的。
:::

## 可交换的场是坐标场

坐标场彼此可交换，而且线性无关。5.7 节曾承诺其逆命题也成立。

::: theorem thm:frb-commuting-frame (可交换的标架) {lean="none: the proof needs the theorem on commuting flows, which this library has not stated yet"}
设$X_1, \dots, X_k$是$p \in M$附近的光滑场，对所有$i, j$满足$[X_i, X_j] = 0$，并在$p$处线性无关。则存在以$p$为中心的坐标图$(x^i)$，对$i \le k$有$X_i = \partial/\partial x^i$。
:::

::: proof
在$p$附近，这些场仍线性无关，因此张成秩为$k$的分布$\mathcal{D}$。它是对合的，因为所有括号都是$0$。由@thm:frb-frobenius，在$p$处有平坦坐标图$(y^i)$，满足$y(p) = 0$。在其中，每个$X_i$对$a > k$都没有沿$\partial/\partial y^a$的分量，所以它的流使$y^{k+1}, \dots, y^n$保持不变。

设$\theta^i$是$X_i$的流。对小的$t \in \mathbb{R}^k$和$u \in \mathbb{R}^{n-k}$，令
$$ \psi(t, u) = \theta^1_{t_1} \circ \theta^2_{t_2} \circ \dots \circ \theta^k_{t_k} \big( y^{-1}(0, u) \big) . $$
由@thm:vff-commuting-flows，在@exr:vff-commuting-local的局部形式中，这些流在$p$附近可交换。所以我们可以把$\theta^i_{t_i}$移到前面，于是$\partial\psi/\partial t_i = X_i \circ \psi$。在原点处$\partial\psi/\partial t_i = (X_i)_p$，且$\partial\psi/\partial u^a = \partial/\partial y^{k+a}|_p$。前$k$个向量张成$\mathcal{D}_p$，即$p$处$\partial/\partial y^1, \dots, \partial/\partial y^k$张成的空间。所以全部$n$个向量构成一组基；由反函数定理，$\psi$在$0$附近是微分同胚。它的逆$x = \psi^{-1}$是一张坐标图，对$i \le k$有$x^i = t_i$，且$\partial/\partial x^i = d\psi(\partial/\partial t_i) = X_i$。
:::

映射$\psi$不需要平坦坐标图：任何过$p$且横截于$\mathcal{D}_p$的切片都可以。不过它还显示了更多：$\psi$把每个平面$u = \text{const}$映到平坦坐标图的一个切片。对$k = 1$，这个证明就是流盒定理的证明。

这个定理也有用形式表述的版本。在一点附近，把秩为$k$的分布写成独立的$1$-形式$\theta^{k+1}, \dots, \theta^n$的公共核。那么$\mathcal{D}$是对合的，当且仅当
$$ d\theta^a = \sum_{b > k} \beta^a_b \wedge \theta^b \qquad \text{for } a > k , $$ {#eq:frb-differential-ideal}
其中$\beta^a_b$是某些$1$-形式。换句话说，由$\theta^a$生成的形式理想在$d$下封闭。我们不加证明地陈述这一点。对一个形式，它就是@prop:frb-form-criterion；@exr:frb-two-forms讨论了两个形式的情形。卡坦在此基础上建立了他的外微分系统理论 [@cartan1945]。

::: check chk:frb-frobenius
1. 求$\ker(dz - 2x \, dx)$在$\mathbb{R}^3$上的平面图。
2. 在$\{x > 0\} \subseteq \mathbb{R}^3$上定义$X = \partial/\partial x$和$Y = x \, \partial/\partial y$。证明它们张成一个可积分布，但它们不是任何坐标图的前两个坐标场。找出该分布的一个可交换框架。
3. 在$\mathbb{R}^2 \setminus \{0\}$中证明$X_1 = x \, \partial/\partial x + y \, \partial/\partial y$和$X_2 = -y \, \partial/\partial x + x \, \partial/\partial y$可交换，并在$(1, 0)$附近找到$X_i = \partial/\partial x^i$的坐标图。
:::
