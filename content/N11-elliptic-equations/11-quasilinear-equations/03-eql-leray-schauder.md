---
title: 带估计的不动点
---

## 从界到解

为了解$Qu = 0$，我们固定系数。取一个函数$v$，解这个*线性*问题
$$ - \sum_{i,j} a_{ij}(\nabla v) \, \partial_{ij} u = 0 \ \text{ in } U , \qquad u = g \ \text{ on } \partial U . $$ {#eq:eql-frozen-problem}
称解为$Tv$。我们问题的一个解是不动点$u = Tu$。Schauder定理（@thm:fred-schauder-fixed-point）需要一个闭有界凸集，该集$T$映射到自身。这样的集合很难找到：如果$v$较陡，则线性问题的椭圆性较弱，且$Tv$可能比$v$更陡。下一个定理要求的条件要少得多。

::: theorem thm:eql-leray-schauder (Leray-Schauder 定理)
设$X$为巴拿赫空间，设$T \colon X \to X$连续，且对每个有界集合$D$，$T(D)$是相对紧的。假设存在一个数$M$使得
$$ x \in X , \ t \in [0, 1] , \ x = t \, T(x) \quad \Longrightarrow \quad \lVert x \rVert \le M . $$ {#eq:eql-a-priori}
则$T$有一个不动点。
:::

这是**莱瑞-施劳德定理**。用语言表述：如果所有问题$x = tT(x)$的所有可能解都位于同一个球内，那么问题$t = 1$存在解。该界仅对解本身有效，而不适用于其他元素$x$。问题@fig:eql-homotopy在直线上给出了两个例子。

::: proof
设$R = M + 1$和$D = \{ x \in X : \lVert x \rVert \le R \}$。映射$\rho(y) = y$对$\lVert y \rVert \le R$以及$\rho(y) = \frac{R}{\lVert y \rVert} \, y$对$\lVert y \rVert > R$是从$X$到$D$的连续映射。设$T^* = \rho \circ T$。它是连续的，且将$D$映到其自身。集合$T^*(D)$是$\rho \big( \overline{T(D)} \big)$作为紧集的连续像是紧的。因此@thm:fred-schauder-fixed-point给出$x \in D$，且$x = T^*(x)$.

若$\lVert T(x) \rVert \le R$，则$x = T(x)$，得证。若$\lVert T(x) \rVert > R$，则$x = t \, T(x)$且$t = \frac{R}{\lVert T(x) \rVert} < 1$，并有$\lVert x \rVert = R > M$。这与@eq:eql-a-priori矛盾。
:::

::: figure fig:eql-homotopy {fig=n11-eql-homotopy width=0.95}
$x = t \, T(x)$在直线上的解，以$t$为横轴。（a）$T(x) = 2 \cos x$。所有解位于带状区域$|x| \le 2$内，曲线从$(0, 0)$延伸至$t = 1$。（b）$T(x) = x + 1$。解$x = \frac{t}{1 - t}$没有公共界，$t = 1$也没有公共界。
:::

参数$t$将可解的问题$x = 0$与我们希望解决的问题联系起来。在@thm:esc-continuity中，连续性方法对线性问题做了同样的处理。那里从$t$到$t + \varepsilon$的步骤利用了算子具有逆运算这一性质。而在这里并不需要逆运算，对于同一个$t$可能有多个解。所必需的是紧致性，而椭圆方程具备这种性质：解算子能够提升导数。

## 狄利克雷问题

::: theorem thm:eql-reduction (梯度的界就够了)
设$U$为光滑函数，设$Q$如@def:eql-quasilinear所述，且设$g \in C^\infty(\bar U)$。假设存在$\gamma \in (0, 1)$和$M$，使得对每个$t \in [0, 1]$和每个$u \in C^2(\bar U)$
$$ Qu = 0 \ \text{ in } U , \quad u = tg \ \text{ on } \partial U \quad \Longrightarrow \quad \lVert u \rVert_{C^{1,\gamma}(\bar U)} \le M . $$ {#eq:eql-gradient-bound}
然后问题$Qu = 0$在$U$，$u = g$关于$\partial U$有且仅有一个解$u \in C^2(U) \cap C(\bar U)$，并且$u \in C^\infty(\bar U)$。
:::

::: proof
*计划。* 我们将@thm:eql-leray-schauder应用于$X = C^{1,\gamma}(\bar U)$中的线性问题@eq:eql-frozen-problem的映射$T$。

*映射 $T$。* 设$v \in X$∈$\lVert v \rVert_X \le R$。 $\nabla v$的取值都在球$|p| \le R$内。在这个球里，函数$a_{ij}$是利普希茨的，且$(a_{ij}(p))$的最小特征值有正的下界。所以系数$a_{ij}(\nabla v)$属于$C^{0,\gamma}(\bar U)$，且它们的界$a_0$和$\Lambda$只依赖于$R$。由@thm:esc-solvability，恰有一个解$u = Tv \in C^{2,\gamma}(\bar U)$，并且$\lVert u \rVert_{C^{2,\gamma}} \le C(R) \, \lVert g \rVert_{C^{2,\gamma}}$。

紧性。所以$T$将半径为$R$的$X$中的球映射到$C^{2,\gamma}(\bar U)$中的有界集。由@prop:esc-compact，该集合中的每一序列都有一个在$C^2(\bar U)$中收敛的子序列。在$C^2(\bar U)$中的收敛意味着对每个$p$在$W^{2,p}(U)$中收敛，因而由@thm:esm-embedding结合$p \ge \frac{n}{1 - \gamma}$与$p > n$，在$X$中收敛。因此该集合在$X$中是相对紧的。

*连续性。* 设$v_j \to v$在$X$中，且$u_j = T v_j$。 $u_j$的一个子列在$C^2(\bar U)$和$X$中收敛到函数$u$。由@prop:esc-rules得$u \in C^{2,\gamma}(\bar U)$。取极限时，$u$对$v$满足@eq:eql-frozen-problem。解是唯一的，所以$u = Tv$。由于$u_j$的每个子列都有进一步子列收敛到这个极限，故$T v_j \to T v$在$X$中。

*界。* 设$u = t \, Tu$成立，其中$t \in [0, 1]$。则$u \in C^{2,\gamma}(\bar U)$、$- \sum a_{ij}(\nabla u) \, \partial_{ij} u = 0$，且$u = tg$在$\partial U$上。这说明$Qu = 0$。由@eq:eql-gradient-bound得$\lVert u \rVert_X \le M$。所以$T$有一个不动点$u$，并且$u$是$C^{2,\gamma}(\bar U)$中的解。由@cor:eql-unique，它是唯一的。

*光滑性。* 设$k \ge 1$，且$u \in C^{k+1,\gamma}(\bar U)$。对$k = 1$，这一点已知。于是系数$a_{ij}(\nabla u)$属于$C^{k,\gamma}(\bar U)$。由@thm:esc-higher第2部分，$u \in C^{k+2,\gamma}(\bar U)$。所以由归纳法得$u \in C^\infty(\bar U)$。
:::

把$g$换成$tg$后的问题属于同一类。因此，只依赖于$g$的大小的先验估计对所有$t$同时成立。

::: example ex:eql-one-step (平直导线一步法)
设$U$为单位圆盘，$g = \varepsilon (x^2 - y^2)$，其中$\varepsilon$很小。对于形式为@eq:eql-lagrange的最小曲面方程，我们计算$u = Tg$，这是从$v = g$出发的第一步。取$g_x = 2 \varepsilon x$和$g_y = -2 \varepsilon y$，线性问题是
$$ \Delta u + 4 \varepsilon^2 \big( y^2 u_{xx} + 2xy \, u_{xy} + x^2 u_{yy} \big) = 0 \ \text{ in } U , \qquad u = g \ \text{ on } \partial U . $$
令$u = g + \varepsilon^3 \psi$。 $\varepsilon^3$阶项给出$\Delta \psi = 8 (x^2 - y^2)$，且在圆周上$\psi = 0$。对于平面$\Delta (|x|^2 q) = 4q + 8q = 12q$中的$2$次调和多项式$q$，有$\psi = - \frac23 (1 - |x|^2)(x^2 - y^2)$，并且
$$ Tg = g \, \Big( 1 - \tfrac23 \varepsilon^2 \, (1 - |x|^2) \Big) + O(\varepsilon^5) . $$ {#eq:eql-one-step}
薄膜在中间部分比调和函数稍平一些。对于$\varepsilon = 0.1$，变化最多为$\varepsilon$的$0.17$%。
:::

::: check chk:eql-leray-schauder
1. @thm:eql-leray-schauder的哪个条件在$T(x) = x + 1$于$\mathbb{R}$上不成立？
2. 设$T$如定理所述，且$T(X)$有界。为何总是存在不动点？
3. 为何证明选用$R = M + 1$而非$R = M$？
4. @thm:eql-reduction的证明在哪里用到$U$是光滑的？
:::
