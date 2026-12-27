---
title: 连续时间的遍历定理
---

P3 在长时间模拟中看到，M/M/1 排队系统的平稳分布表现为时间占比，把证明留到了本卷。下面的定理对所有正常返链给出这一结论，还给出各类跳跃的频率。

设$A$是一组数对$(x, y)$，其中$x \ne y$。令$N_T(A)$表示到$T$为止，从某个$x$跳到某个$y$且$(x, y) \in A$的跳跃次数。令$d_{TV}$表示总变差距离。

::: theorem thm:ctq-ergodic (连续时间的遍历定理) {lean="none: the proof rests on the ergodic theorem for Markov chains, which is not in Lean yet"}
设$Q$不可约，且链是正常返的，平稳分布为$\pi$。那么对每个初始分布$\mu$，都有以下结论。

1. 若$\sum_x \pi(x) |f(x)| < \infty$，则当$T \to \infty$时，$\frac1T \int_0^T f(X_s) \, ds \to \sum_x \pi(x) f(x)$几乎必然成立。特别地，处于$x$的时间比例趋于$\pi(x)$。
2. 若$r(A) = \sum_{(x, y) \in A} \pi(x) q(x, y) < \infty$，则$N_T(A) / T \to r(A)$几乎必然成立。
3. 当$t \to \infty$时，$d_{TV}(\mu P_t, \pi) \to 0$。特别地，对所有$x, y$有$P_t(x, y) \to \pi(y)$。
:::

::: proof
固定状态$z$，令$H^0 < H^1 < H^2 < \cdots$是链相继进入$z$的时刻，当$X_0 = z$时取$H^0 = 0$。跳跃链不可约且常返，所以它几乎必然到达$z$（@prop:cmc-recurrent-closed），而且链不爆炸。因此所有$H^k$都有限。由于在跳跃时刻重新开始，对$k \ge 1$，$H^{k-1}$与$H^k$之间的路径段相互独立同分布，其分布与从$z$到$H_z$的路径相同。到$H^0$为止的第一段是有限的，不会改变下面的极限。对有有限均值的独立同分布变量，强大数定律（@prop:slaw-iid-truncation）给出$H^k / k \to m_z$。

（1）只需考虑$f \ge 0$。由@eq:ctq-occupation和$\lambda_z = m_z \pi$，$f(X_s)$在一段路径上的积分均值为$\sum_x \lambda_z(x) f(x) = m_z \sum_x \pi(x) f(x)$。由强大数定律，到$H^k$为止的积分除以$k$趋于这个均值。当$H^k \le T < H^{k+1}$时，到$T$为止的积分介于到$H^k$为止和到$H^{k+1}$为止的积分之间，且$H^{k+1}/H^k \to 1$。所以该比值的极限为$m_z \sum_x \pi(x) f(x) / m_z$。

（2）在一段路径中，跳跃链平均访问$x$$\mu_z(x)$次，每次以概率$\Pi(x, y)$跳向$y$。所以$A$类跳跃的平均次数为$\sum_{(x, y) \in A} \mu_z(x) \Pi(x, y)$。而$\mu_z(x) = q(x) \lambda_z(x) = m_z \pi(x) q(x)$，所以该均值为$m_z r(A)$。与（1）同样完成证明。

(3) 考虑在时间点$0, 1, 2, \ldots$上的链。它是一个离散时间链，其转移矩阵为$P_1$，该矩阵是随机的，因为不会发生爆炸。由@prop:ctq-recurrence可知，$P_1$的所有元素均为正。因此$P_1$是不可约的，且是非周期的，因为$P_1(x, x) > 0$。概率分布$\pi$是$P_1$的平稳分布，所以$P_1$是正递归的（@thm:cmc-positive-recurrence）。由@thm:cmc-convergence得$d_{TV}(\mu P_1^n, \pi) \to 0$。对于$t = n + s$，其中$0 \le s < 1$，有$\mu P_t = \mu P_1^n P_s$和$\pi = \pi P_s$。矩阵$P_s \ge 0$的各行和为$1$，因此它不会增加$\sum_x |\mu P_1^n(x) - \pi(x)|$，且$d_{TV}(\mu P_t, \pi) \le d_{TV}(\mu P_1^n, \pi)$。
:::

离散时间中，收敛需要非周期。这里停留时间是随机的，所以对每个$h > 0$有$P_h(x, x) \ge e^{-q(x) h} > 0$，任何周期都不会保留下来（@fig:ctq-ergodic）。跳跃链仍可能具有周期。对生灭链，它在偶状态和奇状态之间交替，所以从固定起点出发，$Y_n$的分布不收敛。

::: figure fig:ctq-ergodic {fig=p4-ctq-ergodic width=1.0}
这条模拟路径（numpy 种子$1$）在$T$分钟内，分别有$0$、$1$、$3$、$4$名来电者的时间占比。虚线是平稳概率$\frac19$、$\frac29$、$\frac{4}{27}$、$\frac{8}{81}$。
:::

由第 2 部分，平衡方程@eq:ctq-balance说明跳入$y$和跳出$y$一样频繁。第 2 部分还告诉我们，到达的顾客会看到什么状态。

::: example ex:ctq-arrivals-see (到达的顾客会看到什么)
设新顾客在每个状态的到达速率为$\lambda$，即每次到达是以速率$\lambda$进行的跳跃$x \to x + 1$。由第 2 部分，到达的总速率为$\sum_x \pi(x) \lambda = \lambda$，其中到达时系统处于$x$的速率为$\pi(x) \lambda$。所以到达时系统中有$x$人的顾客比例趋于$\pi(x)$，即系统处于$x$的时间比例。若到达速率依赖状态，这两个比例就不同。例如，队列满时顾客会离开，那么没有一个加入的顾客会看到队列已满。
:::

::: check chk:ctq-ergodic
1. $\{1, 2\}$上的链的速率为$q(1, 2) = q(2, 1) = 1$。从$1$出发，跳跃链的分布收敛吗？$X_t$的分布收敛吗？
2. 为什么定理没有把不爆炸列为假设？
:::
