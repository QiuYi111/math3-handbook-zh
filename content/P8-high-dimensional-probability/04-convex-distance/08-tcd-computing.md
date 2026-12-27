---
title: 计算
---

$d_T(x, A)$的定义是取遍所有价格的上确界。@prop:tcd-hull把它转化为一个几何问题：在有限集$U \subseteq \{0, 1\}^n$的凸包$V$中，找出离$0$最近的点。我们保存凸包上的一个点$v = \sum_j w_j u_j$及其权重，并不断改进它。

凸包的每个点都给出两个界，它们告诉我们何时停止。

::: proposition prop:tcd-certify (每个点的误差界) {lean="none: it uses the convex distance"}
设$U = U(x, A)$和$V = V(x, A)$，设$v \in V$满足$v \ne 0$。则
$$ \frac{\min_{u \in U} \langle v, u \rangle}{\lvert v \rvert} \le d_T(x, A) \le \lvert v \rvert . $$ {#eq:tcd-certify}
:::

::: proof
上界是 @prop:tcd-hull。$v$的坐标非负，所以 $\alpha = v/\lvert v \rvert$在 @eq:tcd-convex-distance中是允许的。它给出了下界。
:::

如果这两个界相等，$v$就是最近的点。

::: algorithm alg:tcd-least-norm (凸包中的最小范数)
输入：没有负坐标的向量$u_1, \ldots, u_N$，以及一个容差$\tau > 0$。

1. 设$v$为其中最短的向量。给它权重$1$，其余向量的权重为$0$。
2. 如果$\lvert v \rvert \le \tau$，返回界$0$和$\lvert v \rvert$。
3. 设$u_p$在所有$j$中取$\langle v, u_j \rangle$的最小值，设$u_q$在所有带正权重$w_j$的$j$中取最大值。
4. 如果$\lvert v \rvert - \langle v, u_p \rangle / \lvert v \rvert \le \tau$，返回界$\langle v, u_p \rangle / \lvert v \rvert$和$\lvert v \rvert$。
5. 令$s = \min\big( w_q, \langle v, u_q - u_p \rangle / \lvert u_q - u_p \rvert^2 \big)$。把权重$s$从$u_q$移到$u_p$，于是$v$变为$v + s(u_p - u_q)$。转到第 2 步。
:::

`examples/P8/convexdist/convexdist.go`中的函数`LeastNorm`就是这个算法，而`Distance`把它应用于一个点和一个集合的模式。

*为什么可行。* 返回的界由@prop:tcd-certify保证正确。在第 5 步中，有$\langle v, u_q \rangle \ge \lvert v \rvert^2 > \langle v, u_p \rangle$，因为$\lvert v \rvert^2$是值$\langle v, u_j \rangle$以正权重得到的加权平均。因此，$\lvert v + s(u_p - u_q) \rvert$随$s$从$0$减小到$\langle v, u_q - u_p \rangle / \lvert u_q - u_p \rvert^2$，且每一步都使$v$变短。点$v$收敛到最近的点，所以对每个$\tau > 0$，循环都会结束[@mitchell1974]。

对于@ex:tcd-two-points，一步就够了。起点是$v = (0, 0, 1)$，其中$u_p = (1, 1, 0)$，$u_q = v$。然后$s = \min(1, \frac13)$，新点是$(\frac13, \frac13, \frac23)$。现在两个界都是$\sqrt{2/3}$。

这些测试对$\{0, 1\}^3$的所有$255$个非空子集以及比特的三种分布律，检查@eq:tcd-talagrand是否成立。

::: check chk:tcd-computing
1. 如果$x \in A$，该算法会返回什么？
2. 模式$(1, 0, 0)$、$(0, 1, 0)$和$(0, 0, 1)$的凸包中，最近的点是$\frac13 (1, 1, 1)$。@eq:tcd-certify为$v = (\frac12, \frac12, 0)$给出了哪些界？
:::
