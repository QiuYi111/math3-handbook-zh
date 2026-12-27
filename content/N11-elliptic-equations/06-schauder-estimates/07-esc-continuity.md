---
title: 从估计到解
---

## 从一个算子走到另一个算子

@thm:esc-global讨论的是别人给我们的解。这样的界称为 ***先验估计***：它是在我们尚不知道解存在时证明的。现在我们要说明，估计本身就能给出解。做法是把算子$L$连到一个可解的算子上，然后以固定步长沿两者之间的线段向前走。估计表明，每一步都不必比前一步短。

::: theorem thm:esc-continuity (连续性方法)
设$X$是 Banach 空间，$Y$是赋范空间，$L_0, L_1 \colon X \to Y$是有界线性映射。对$t \in [0, 1]$，令$L_t = (1 - t) L_0 + t L_1$。假设存在常数$K$，使得
$$ \lVert x \rVert_X \le K \lVert L_t x \rVert_Y \qquad \text{for all } x \in X \text{ and all } t \in [0, 1] . $$ {#eq:esc-uniform}
若$L_0$把$X$满射到$Y$，则每个$L_t$都是从$X$到$Y$的双射，且$\lVert L_t^{-1} \rVert \le K$。
:::

::: proof
由@eq:esc-uniform，每个$L_t$都是单射。假设对某个$s$，$L_s$是满射。则$T = L_s^{-1}$存在，且$\lVert T \rVert \le K$。由于$L_t = L_s + (t - s)(L_1 - L_0)$，方程$L_t x = y$等价于
$$ x - (t - s) \, T (L_0 - L_1) \, x = T y . $$ {#eq:esc-step}
设$\delta = \frac{1}{2K (\lVert L_0 \rVert + \lVert L_1 \rVert)}$。当$|t - s| \le \delta$时，$(t - s) \, T (L_0 - L_1)$作为$X$上的算子，其范数至多为$\frac12$。由@prop:cmap-neumann，对每个$y$都有解$x \in X$。因此$L_t$也是满射。数$\delta$不依赖于$s$。从$s = 0$出发，至多经$\frac1\delta + 1$步就能到达$t = 1$。
:::

这就是**连续性方法**。它的证明同时也是一个算法，@sec:esc-computing就用这个算法。图@fig:esc-continuity给出一个能走到的族和一个走不到的例子。

::: figure fig:esc-continuity {fig=n11-esc-continuity width=0.9}
两个族的$L_t^{-1}$在$(0, 1)$上的范数（边界值为 0），取最大范数。（a）$L_t u = -(1 - t) u'' - t (1 + x) u''$：范数保持有界，长度为$\frac16$的步长可以从$0$走到$1$（轴上的点）。（b）$L_t u = -u'' - 20 t u$：范数在$t = \pi^2 / 20$处趋于无穷，证明所给的步长越来越短。
:::

::: example ex:esc-walk-stops (走不到的情形)
在$(0, 1)$上，边界值为 0，令$L_0 u = -u''$，$L_1 u = -u'' - 20 u$。两者都是双射，因为$20$不是$k^2 \pi^2$中的数。但$L_t u = -u'' - 20 t u$成立，而对$t = \frac{\pi^2}{20} \approx 0.4935$，函数$\sin \pi x$是$L_t u = 0$的解。所以不存在常数$K$，这个方法无法跨过这一点。终点本身没问题，但中间的路不通。我们需要对整个族都有估计。
:::

## 霍尔德空间中的狄利克雷问题

::: theorem thm:esc-solvability (霍尔德空间中的可解性)
设$U$有界，且其边界属于类$C^\infty$，设$L$在$U$上被限定于$a_0$与$\Lambda$之间，并满足$c \ge 0$。对任意$f \in C^{0,\gamma}(\bar U)$和$G \in C^{2,\gamma}(\bar U)$，存在唯一的$u \in C^{2,\gamma}(\bar U)$，使得$Lu = f$位于$U$内，且$u = G$在$\partial U$上。它满足
$$ \lVert u \rVert_{C^{2,\gamma}(\bar U)} \le C \big( \lVert f \rVert_{C^{0,\gamma}(\bar U)} + \lVert G \rVert_{C^{2,\gamma}(\bar U)} \big) , $$ {#eq:esc-solvability}
其中$C$仅依赖于$U$、$\gamma$、$a_0$和$\Lambda$。
:::

::: proof
这个估计就是@thm:esc-global，它给出唯一性。为证存在性，我们寻找$u - G$，所以令$G = 0$。令$X$为满足在$\partial U$上$u = 0$的所有$u \in C^{2,\gamma}(\bar U)$的集合。它是闭子空间，因而由@prop:esc-rules它是 Banach 空间。令$Y = C^{0,\gamma}(\bar U)$，$L_0 = -\Delta$，$L_1 = L$。

*估计。* 算子$L_t$在$U$上有界$\min(a_0, 1)$和$\max(\Lambda, 1)$，且其最后一个系数为$tc \ge 0$。由@thm:esc-global取$G = 0$，条件@eq:esc-uniform对所有$t$以同一个常数$K$成立。从$X$到$Y$的映射$L_0$和$L_1$以@prop:esc-rules为界。

*拉普拉斯算子满射。* 设$f \in Y$。函数$\inf_{y \in U} \big( f(y) + [f]_\gamma |x - y|^\gamma \big)$在高度$\pm \sup |f|$处截断后，把$f$延拓到$\mathbb{R}^n$，上确界和半范数都不变。设$f_j$是该延拓的光滑化。平移的平均不会增大上确界和半范数，所以$\lVert f_j \rVert_Y \le \lVert f \rVert_Y$，且$f_j \to f$一致成立。由@cor:edq-classical，存在$u_j \in C^\infty(\bar U)$，满足在$U$中$-\Delta u_j = f_j$，且在$\partial U$上$u_j = 0$。估计给出$\lVert u_j \rVert_X \le K \lVert f \rVert_Y$。由@prop:esc-compact，有一个子列在$C^2(\bar U)$中收敛到函数$u$。于是$-\Delta u = f$和$u = 0$（在$\partial U$上），并由@prop:esc-rules的第 4 部分得$u \in C^{2,\gamma}(\bar U)$。

现在由@thm:esc-continuity可知，$L$把$X$满射到$Y$。
:::

这里书的两部分汇合了。能量法解决了光滑数据下的拉普拉斯方程，估计把解推广到 Hölder 连续数据，而这条“行走”又把它推广到变系数情形。算子$L$不是散度形式，它的系数也不一定可导，所以能量法不能直接解这个问题。

只需$C^{2,\gamma}$类的边界即可。用坐标图中具有相同常数的光滑区域逼近$U$，并利用@prop:esc-compact取极限；Gilbarg 和 Trudinger [@gilbargtrudinger2001, 第6章] 给出了详细说明。若没有$c$的符号，唯一性可能不成立。于是与第3章一样，两种可能中有一种成立。

::: corollary cor:esc-fredholm (赫尔德空间中的 Fredholm 二择一)
设$U$和$L$如@thm:esc-solvability中所述，但不要求条件$c \ge 0$。要么问题$Lu = f$在$U$中、$u = G$在$\partial U$上，对所有$f \in C^{0,\gamma}(\bar U)$和$G \in C^{2,\gamma}(\bar U)$都恰有一个解$u \in C^{2,\gamma}(\bar U)$；要么带$f = 0$和$G = 0$的问题有一个不是$0$的解。零数据问题的解构成一个有限维空间。
:::

其证明见@exr:esc-fredholm。证明中给$c$加上一个常数，并利用逆算子是紧算子这一性质。

::: check chk:esc-continuity
1. @thm:esc-continuity 的证明中使用了 $X$ 完备性的哪一部分？
2. 我们是否必须假设$Y$是完备的？证明它可由假设推出。
3. 在@ex:esc-walk-stops中，从$L_0$到$L_1$另选一族，例如取复数。这个"行走"还能成功吗？
4. 条件$c \ge 0$对$L$成立。为何它对每一个$L_t$都成立？
:::
