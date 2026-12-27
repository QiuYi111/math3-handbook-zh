---
title: 系统初值问题
---

N1 和 N3 分别以两种形式证明了皮卡—林德勒夫定理。N1 在短区间上针对单个方程证明（@thm:picard-lindelof），N3 在一个右端有界且利普希茨的箱形区域上针对方程组证明（@thm:cmap-picard-local）。两种形式都要求数据给在初始点周围的一个箱形区域上。本书中的方程则给出在其他集合上：单摆方程给出在整个$\mathbb{R}^2$上，种群模型给出在一个象限上，含平方根的方程给出在一个半平面上。本节确定整章所用的框架。

## 定义在开集上的系统

设$U$是$\mathbb{R} \times \mathbb{R}^n$中的开集，$\mathbf{f} \colon U \to \mathbb{R}^n$连续。我们研究方程组
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) . $$ {#eq:exu-system}
一个解是定义在区间$J$上的可微映射$\mathbf{x} \colon J \to \mathbb{R}^n$，该区间至少含两个点，且满足$(t, \mathbf{x}(t)) \in U$和$\mathbf{x}'(t) = \mathbf{f}(t, \mathbf{x}(t))$，对所有$t \in J$成立。若$J$的端点属于$J$，则该处的导数取单侧导数。点$(t, \mathbf{x}(t))$的集合是解对应的图像，它位于$U$中。对点$(t_0, \mathbf{x}_0) \in U$，初值问题要求解满足$t_0 \in J$以及
$$ \mathbf{x}(t_0) = \mathbf{x}_0 . $$ {#eq:exu-initial}
一个解是连续的，所以$t \mapsto \mathbf{f}(t, \mathbf{x}(t))$是连续的，$\mathbf{x}'$也是连续的。每一个解都是$C^1$类的。

我们给$\mathbb{R}^n$规定一个范数$\lVert \cdot \rVert$。$\mathbb{R}^n$上所有范数都等价（@prop:nsp-norms-equivalent），所以本章中凡用到范数的结论，改用其他范数时也成立，只是常数可能不同。N3 用的是最大范数，而在平面上欧几里得范数往往更自然。连续映射$\mathbf{v} \colon [a, b] \to \mathbb{R}^n$的积分是各坐标积分组成的向量，且对每个范数都有$\lVert \int_a^b \mathbf{v} \rVert \le \int_a^b \lVert \mathbf{v} \rVert$，因为该不等式对黎曼和成立，取极限后仍成立。

与 N1 和 N3 一样，方程组等价于一个积分方程。设$\mathbf{x} \colon J \to \mathbb{R}^n$连续，其图像在$U$中，并设$t_0 \in J$。则$\mathbf{x}$是满足@eq:exu-system和@eq:exu-initial的解，当且仅当
$$ \mathbf{x}(t) = \mathbf{x}_0 + \int_{t_0}^{t} \mathbf{f}(s, \mathbf{x}(s)) \, ds \qquad (t \in J) . $$ {#eq:exu-integral}
这对每个坐标就是@lem:ode-integral-equation。积分形式是我们在证明中采用的：它只要求连续，能把对$\mathbf{f}$的估计转化为对$\mathbf{x}$的估计。

$n$阶方程是一个形如@eq:exu-system的方程组，如第 2 章所述。对单摆$\theta'' = -\sin \theta$，取坐标$x_1 = \theta$和$x_2 = \theta'$，得到
$$ x_1' = x_2 , \qquad x_2' = -\sin x_1 , $$ {#eq:exu-pendulum}
其中$U = \mathbb{R} \times \mathbb{R}^2$。右端不依赖于$t$。这样的系统是自治的，如第 1 章所述，@sec:exu-flow讨论它们。

## 利普希茨条件

N3 要求在整条带形区域$[a, b] \times \mathbb{R}^n$上对$\mathbf{x}$满足利普希茨条件（@eq:cmap-lipschitz），或在箱形区域上满足。很少有非线性系统满足前者，而后者取决于箱形区域的大小。自然的条件是局部的。

::: definition def:exu-locally-lipschitz (局部利普希茨连续)
映射 $\mathbf{f} \colon U \to \mathbb{R}^n$在 $\mathbf{x}$上是**局部利普希茨连续**的，如果$U$中的每一个点都有一个邻域$V \subseteq U$和一个数$L \ge 0$使得
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \, \lVert \mathbf{x} - \mathbf{y} \rVert \qquad \text{for all } (t, \mathbf{x}), (t, \mathbf{y}) \in V . $$
:::

::: lean def:exu-locally-lipschitz
:::

常数$L$可以逐点不同。函数$f(t, x) = x^2$在$\mathbb{R}^2$上局部利普希茨，因为当$|x|, |y| \le R$时$|x^2 - y^2| = |x + y| \, |x - y| \le 2R |x - y|$成立；但它在任何条带$[a, b] \times \mathbb{R}$上都不满足利普希茨条件。函数$f(t, x) = |x|^{2/3}$不是局部利普希茨的：在点$(t, 0)$附近，商$|x|^{2/3}/|x| = |x|^{-1/3}$无界。@sec:exu-peano展示了这个函数的问题所在。

该条件对所有光滑的右端函数都成立。对于$U$上的映射$\mathbf{f}$，我们把由偏导数$\partial f_i/\partial x_j$在$(t, \mathbf{x})$处构成的$n \times n$矩阵记作$D_{\mathbf{x}}\mathbf{f}(t, \mathbf{x})$。

::: proposition prop:exu-c1-lipschitz (光滑场是局部利普希茨的)
设偏导数$\partial f_i / \partial x_j$在$U$上存在且连续。则$\mathbf{f}$关于$\mathbf{x}$局部利普希茨。
:::

::: proof
设$(t_0, \mathbf{x}_0) \in U$。因为$U$是开集，存在$a, r > 0$，使得集合$V = [t_0 - a, t_0 + a] \times \bar B$含于$U$中，其中$\bar B$是以$\mathbf{x}_0$为球心、半径为$r$的闭球。集合$V$有界闭，因而是紧集（@thm:cpt-heine-borel）。函数$(t, \mathbf{x}) \mapsto \lVert D_{\mathbf{x}}\mathbf{f}(t, \mathbf{x}) \rVert$连续，所以在$V$上取得最大值$L$（@thm:mcont-extreme-value）。固定$t$，使其满足$|t - t_0| \le a$。映射$\mathbf{x} \mapsto \mathbf{f}(t, \mathbf{x})$在闭球$\bar B$的一个邻域上可微，因为其偏导数连续，且该闭球是凸集。由@cor:chain-convex-lipschitz，先对半径为$r$的开球应用该结论，再由连续性延拓到闭球，得到$\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$对所有$\mathbf{x}, \mathbf{y} \in \bar B$成立。$V$的内部是$(t_0, \mathbf{x}_0)$的一个邻域，且该常数在此成立。
:::

::: lean prop:exu-c1-lipschitz
:::

摆 @eq:exu-pendulum 满足 $D_{\mathbf{x}}\mathbf{f} = \begin{bmatrix} 0 & 1 \\ -\cos x_1 & 0 \end{bmatrix}$，且对欧氏范数，其算子范数至多为 $1$。该界在整个凸集 $\mathbb{R}^2$ 上成立，因此摆在全体平面上满足 Lipschitz 条件，常数为 $L = 1$。系数连续的线性系统 $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ 满足 $D_{\mathbf{x}}\mathbf{f} = A(t)$，因此在每条带形区域 $[a, b] \times \mathbb{R}^n$ 上满足 Lipschitz 条件。

邻域是一个局部概念。后面几节的证明需要在更大的集合上有常数：一是局部定理中的盒子，二是解可能离开的紧集。

::: lemma lem:exu-compact-lipschitz (在每个紧集上的常数)
设$\mathbf{f}$在$U$上关于$\mathbf{x}$连续且局部利普希茨，设$K \subseteq U$是紧集。则存在数$L$，使得对所有$(t, \mathbf{x}), (t, \mathbf{y}) \in K$，都有$\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$。
:::

::: proof
假设不存在这样的$L$。那么对每一个$k$，都存在$K$中的点$(t_k, \mathbf{x}_k)$和$(t_k, \mathbf{y}_k)$，使得
$$ \lVert \mathbf{f}(t_k, \mathbf{x}_k) - \mathbf{f}(t_k, \mathbf{y}_k) \rVert > k \lVert \mathbf{x}_k - \mathbf{y}_k \rVert . $$
连续映射$\lVert \mathbf{f} \rVert$在$K$上有最大值$M$，所以左边至多为$2M$，且$\lVert \mathbf{x}_k - \mathbf{y}_k \rVert < 2M/k$。由于$K$是紧集，$(t_k, \mathbf{x}_k)$有一个子列收敛于点$(t^*, \mathbf{x}^*) \in K$（@thm:cpt-sequential-equivalence）。沿这个子列，$(t_k, \mathbf{y}_k)$也收敛于同一点。按@def:exu-locally-lipschitz取$(t^*, \mathbf{x}^*)$的邻域$V$及常数$L_V$。当子列中的$k$充分大时，这两个点都在$V$内，此时左边至多为$L_V \lVert \mathbf{x}_k - \mathbf{y}_k \rVert$。这与$k > L_V$的不等式矛盾。
:::

这两个条件只在常数定义的范围上不同。每个局部利普希茨映射在$U$的每个紧集上都满足利普希茨条件；反过来，在每一点的某个邻域上满足利普希茨条件，就是定义。像$|x|$这样的映射是局部利普希茨的，但在$0$处不可导，因此@prop:exu-c1-lipschitz给出的是充分条件，而不是必要条件。

::: check chk:exu-ivp
1. 将方程$y'' = t y - (y')^3$写成形式@eq:exu-system的系统，并计算$D_{\mathbf{x}}\mathbf{f}$。
2. $f(t, x) = t\sqrt{|x|}$在$\mathbb{R}^2$上关于$x$是局部利普希茨的吗？它在集合$x > 0$上也是吗？
3. 求$f(t, x) = \sin(tx)$在带状区域$[-2, 2] \times \mathbb{R}$上的利普希茨常数。
:::
