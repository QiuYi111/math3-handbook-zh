---
title: 在特征函数为零的地方
---

## 同一符号的定义域

在振动膜上撒沙子。沙子会移动到保持静止的线条上，这些线条构成节点集（@def:psv-nodal）。这些线条将膜分割成若干部分。在每一部分中，膜向上运动，而在相邻部分中则向下运动。最多可以有多少个这样的部分？

::: definition def:eei-nodal-domain (节点域)
设$u$是在开集$U$上的连续函数。函数$u$的一个**节点域**是集合$\{ x \in U : u(x) \ne 0 \}$的连通分支。
:::

一个节点域是开放的，且$u$在其上保持一个符号。在$(0, 1)$上，函数$\sin k \pi x$有$k$个节点域，它是$\lambda_k$的特征函数。在平面上，这个计数不再等于$k$，但规则的一半仍然成立。

证明的思路是使用$u$的各个部分作为试探函数。所以我们必须知道它们是被允许的。

::: lemma lem:eei-piece (一个函数的部分)
设$U$有界，设$u \in H_0^1(U)$在$U$上连续，设$N$是$u$的一个节点域。则$u \mathbf{1}_N \in H_0^1(U)$，其弱梯度为$\mathbf{1}_N \nabla u$。
:::

::: proof
令$u > 0$代入$N$。否则取$-u$。对于$\varepsilon > 0$，令$v = (u - \varepsilon)_+ \mathbf{1}_N$，并令$F = \{ x \in N : u(x) \ge \varepsilon \}$。这个集合在$U$中是闭的：设$x_j \in F$和$x_j \to x \in U$。则$u(x) \ge \varepsilon$，所以$x$位于一个节点域中。该域是开集，因此对充分大的$j$，它包含$x_j$，且它是$N$。

开集$N$和$U \setminus F$覆盖$U$。在第一个开集中$v = (u - \varepsilon)_+$，在第二个开集中$v = 0$。因此$v$具有弱梯度$\mathbf{1}_N \mathbf{1}_{\{u > \varepsilon\}} \nabla u$，首先对支撑在两个集合之一中的检验函数成立，然后通过对单位分解推广到所有函数。故得$v \in H^1(U)$。由于$0 \le v \le u_+ \in H_0^1(U)$，@prop:esb-zero-rules的第3部分给出$v \in H_0^1(U)$。对于$\varepsilon \to 0$，函数$v$及其梯度在$L^2(U)$中收敛到$u \mathbf{1}_N$和$\mathbf{1}_N \nabla u$。
:::

设$u$是$-\Delta$关于$\lambda$的特征函数。我们将$v = u \mathbf{1}_N$代入弱方程得
$$ \int_N |\nabla u|^2 \, dx = \lambda \int_N u^2 \, dx . $$ {#eq:eei-piece}
每一块的雷利商与整个函数的雷利商相同。

::: theorem thm:eei-courant (柯朗节点域定理)
设$U$有界、开且连通，设$u$为$-\Delta$在$U$内的属于特征值$\lambda_k$的特征函数，且在边界上取零值。则$u$最多有$k$个节点域。
:::

::: proof
设 $\lambda = \lambda_k$。我们可以取具有该值的最小 $k$，因此有 $\lambda_i < \lambda$ 对于 $i < k$。假设 $u$ 至少有 $k + 1$ 个节点域 $N_1, \dots, N_{k+1}$。具有 $j \le k$ 的函数 $u_j = u \mathbf{1}_{N_j}$ 是线性无关的。因此存在一个在 $L^2(U)$ 中与 $\varphi_1, \dots, \varphi_{k-1}$ 正交的函数 $w = \sum_{j=1}^k \alpha_j u_j \ne 0$：这些是 $k - 1$ 个关于 $k$ 个未知数的线性方程。

由@lem:eei-piece$w \in H_0^1(U)$。这些部分的支持集互不相交，因此@eq:eei-piece给出$\lVert \nabla w \rVert^2 = \lambda \lVert w \rVert^2$。令$w = \sum_i c_i \varphi_i$。这里$c_i = 0$对$i < k$成立，而@thm:eei-spectrum的第2部分给出
$$ \sum_{i \ge k} (\lambda_i - \lambda) \, c_i^2 = 0 . $$
所有项都是$\ge 0$。所以$c_i = 0$每当$\lambda_i > \lambda$，且$w$是$\lambda$的本征函数。

但$w = 0$在开集$N_{k+1}$上成立。函数$e^{\sqrt\lambda \, s} \, w(x)$在$U \times \mathbb{R}$上是调和的，因为$\partial_s^2$给出因子$\lambda$和$\Delta w = -\lambda w$。由@prop:plp-analytic知，它在每个点附近等于其泰勒级数之和。因此，所有导数都在该点为零的点所构成的集合是开集。它也是闭集，并包含$N_{k+1} \times \mathbb{R}$。由于$U \times \mathbb{R}$连通，故$U$中$w = 0$。这就产生了矛盾。
:::

这是**柯朗的节点域定理**。最后一步称为“唯一延拓”：在一个小球上为$0$的解在整个区域上是$0$。这一步中我们使用了算子$-\Delta$。对于具有粗糙$A$的@sec:eei-symmetric类算子，这一步骤不可用。特征函数仍然是连续的（第九章），且极小-极大公式仍给出一个上界。假设$\lambda_k = \dots = \lambda_{k+r-1} < \lambda_{k+r}$。如果该值对应的特征函数有$k + r$个节点域，则各部分的张成空间维数为$k + r$，商空间为$\le \lambda_k$，因此$\lambda_{k+r} \le \lambda_k$。故节点域最多有$k + r - 1$个。

对于$k = 1$，该定理给出一个节点域，因此$\varphi_1$有一个符号。对于$k = 2$，它恰好给出两个（@exr:eei-second）。

## 一个音调，多幅图片

::: example ex:eei-square-ten (特征值10是一个方阵的)
在$(0, \pi)^2$处，特征值是$j^2 + k^2 = 2, 5, 5, 8, 10, 10, \dots$，因此$\lambda_5 = \lambda_6 = 10$。取
$$ u_t = \sin x \sin 3y + t \, \sin 3x \sin y = \sin x \sin y \, \big( 1 + 2 \cos 2y + t \, (1 + 2 \cos 2x) \big) . $$ {#eq:eei-square-ten}
第二种形式使用$\sin 3y = \sin y \, (1 + 2 \cos 2y)$。当$t = 0$时，节点集由两条直线组成，有$3$个节点域。当$t = 1$时，它是闭曲线$\cos 2x + \cos 2y = -1$，不与边界相交，留下$2$个域。当$t = -1$时，它是$\cos 2x = \cos 2y$，即两条对角线，有$4$个节点域。由定理，$5$是极限。该族中没有函数能达到它。域的数量在$t = \frac13$处发生变化：当$0 \le t \le \frac13$时，节点线终止在边$x = 0$和$x = \pi$上；当$\frac13 < t < 3$时，它们不接触边界（@fig:eei-nodal）。
:::

::: figure fig:eei-nodal {fig=n11-eei-nodal width=0.95}
函数$u_t$在@eq:eei-square-ten中的节点线，对应六个$t$值。它们均属于特征值$10$。每个方格下方的数字是其节点域的数量，由@alg:eei-nodal计数。
:::

::: pitfall pit:eei-courant (误读定理的三种方式)
序号$k$是按重数计算的列表位置。对特征值$10$，其位置是$5$，也就是第一个，而不是$6$。其次，定理不给出下界：当$k$很大时，可能存在有$2$个节点域的特征函数。第三，$U$必须连通。在两个不相交的全等圆盘中$\lambda_1 = \lambda_2$，对应于这个值的特征函数可以有两个节点域。
:::

::: check chk:eei-nodal
1. 证明：当$u_t = \sin x \sin 2y + t \sin 2x \sin y$时，特征值$5$的特征函数$u_t$对一切实数$t$都有$2$个节点域。
2. 在$(0, \pi)^2$上，函数$\sin 2x \sin 2y$有$4$个节点域。哪一个$k$属于它？
3. 设$N$是$\lambda$的一个特征函数的节点域。证明$\lambda_1(N) \le \lambda$。（当$N$光滑时，由$u$的符号及@thm:eei-principal的第4部分可知等号成立。）
4. @thm:eei-courant的证明在两个不相交圆盘的情形下哪里失效了？
:::
