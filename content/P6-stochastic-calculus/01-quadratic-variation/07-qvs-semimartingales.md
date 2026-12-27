---
title: 连续半鞅
---

具有漂移的布朗运动，$x + \sigma B_t + \mu t$，当$\mu \ne 0$时不是局部鞅，而是局部鞅加上一个有限变差过程。第二章的积分以及第五章的方程解具有相同的形式。

::: definition def:qvs-semimartingale (连续半鞅)
一个**连续半鞅**是如下形式的过程
$$ X_t = X_0 + M_t + A_t , $$ {#eq:qvs-semimartingale}
其中$X_0$是$\mathcal{F}_0$-可测的，$M$是一个连续局部鞅，具有$M_0 = 0$，而$A$是一个有限变差过程，具有$A_0 = 0$。
:::

::: proposition prop:qvs-unique-decomposition (分解是唯一的)
如果$X_0 + M + A = X_0 + M' + A'$是@eq:qvs-semimartingale中的两种分解，则$M = M'$和$A = A'$。
:::

::: proof
过程$M - M' = A' - A$是连续局部鞅，同时也是有限变差过程，它在时间$0$处的值为$0$。由@thm:qvs-fv-constant知它为$0$。
:::

所以$M$和$A$由$X$决定，它们分别称为其局部鞅部分和有限变差部分。对于两个连续半鞅$X = X_0 + M + A$和$Y = Y_0 + N + C$，定义
$$ \langle X \rangle = \langle M \rangle , \qquad \langle X, Y \rangle = \langle M, N \rangle . $$ {#eq:qvs-semimartingale-bracket}
下一个定理表明，这些仍然是沿分割的和的极限，因此有限变差部分在其中没有痕迹。

::: theorem thm:qvs-semimartingale-bracket (半鞅的括号)
设$X = X_0 + M + A$和$Y = Y_0 + N + C$为连续半鞅，设$t > 0$，且设$\pi_n$为$[0, t]$的划分，其网格趋于$0$。则
$$ \sup_{s \le t} \Big\lvert \sum_k \big( X_{t_k \wedge s} - X_{t_{k-1} \wedge s} \big) \big( Y_{t_k \wedge s} - Y_{t_{k-1} \wedge s} \big) - \langle X, Y \rangle_s \Big\rvert \to 0 $$
依概率有，其中求和沿$\pi_n$进行。特别地，依概率有$Q_s(X, \pi_n) \to \langle X \rangle_s$，且对$s \le t$一致地成立。
:::

::: proof
对于过程$Z$，记$\Delta_k Z = Z_{t_k \wedge s} - Z_{t_{k-1} \wedge s}$。则$\Delta_k X \, \Delta_k Y$是$\Delta_k M \, \Delta_k N$与三个交叉项$\Delta_k M \, \Delta_k C$、$\Delta_k A \, \Delta_k N$和$\Delta_k A \, \Delta_k C$的和。由@prop:qvs-covariation-properties的第 2 部分，$\Delta_k M \, \Delta_k N$的和依概率趋于$\langle M, N \rangle_s = \langle X, Y \rangle_s$，且对$s \le t$一致。对于$M$与$C$的交叉项，令$V$为$C$的变差过程。对每个$s \le t$，
$$ \Big\lvert \sum_k \Delta_k M \, \Delta_k C \Big\rvert \le \max_k \lvert \Delta_k M \rvert \sum_k \lvert \Delta_k C \rvert \le w(\lvert \pi_n \rvert) \, V_t , $$
其中$w(\delta)$是$M$的路径在$[0, t]$中两次时刻相距不超过$\delta$时的最大变化。路径在$[0, t]$上一致连续，因此$w(\lvert \pi_n \rvert) \to 0$，且此上界对每个$\omega$趋于$0$。另外两个交叉项的上界相同，只是最大值分别对$A$或$N$取。若干项之和依概率一致趋于$0$，则其和也如此。当 $Y = X$ 时，这些和等于 $Q_s(X, \pi_n)$。
:::

有限变差过程是满足$M = 0$的连续半鞅，所以其括号为$0$。因此，有限变差路径上的平方和趋于$0$，就像@sec:qvs-opening中光滑函数的情形。由@cor:qvs-bracket-zero知，满足$\langle X \rangle = 0$的连续半鞅是有限变差过程加上$X_0$。

::: example ex:qvs-semimartingale-examples (漂移，以及鞅的平方)
1. 设 $X_t = x + \sigma B_t + \mu t$。其组成部分为 $M = \sigma B$ 和 $A_t = \mu t$，由 @exr:qvs-scaling 可得 $\langle X \rangle_t = \sigma^2 \langle B \rangle_t = \sigma^2 t$。因此，在 $[0, t]$ 上一条路径上的平方和在极限情况下趋近于 $\sigma^2$，而漂移项 $\mu$ 在这些平方和中无迹可寻。
2. 设$M$为连续局部鞅。由@thm:qvs-bracket，
$$ M^2 = M_0^2 + \big( M^2 - \langle M \rangle - M_0^2 \big) + \langle M \rangle $$
它是连续半鞅，局部鞅部分为$M^2 - \langle M \rangle - M_0^2$，有限变差部分为$\langle M \rangle$。当$M = B$时，这就是$B_t^2 = (B_t^2 - t) + t$。同理，@prop:qvs-covariation-properties使$MN$成为连续半鞅，其有限变差部分为$\langle M, N \rangle$。
:::

@fig:qvs-semimartingale展示了$M = B$的第二种情况。

::: figure fig:qvs-semimartingale {fig=p6-qvs-semimartingale width=0.95}
半鞅$X_t = B_t^2$在$[0, 2]$上的一条路径（实线）、其局部鞅部分$M_t = B_t^2 - t$（虚线）以及有限变差部分$A_t = t$（点线）。在每个时刻$X = M + A$。
:::

::: check chk:qvs-semimartingales
1. 求出两部分及$X_t = 2 + 3B_t - t^2$的括号。
2. 设$X$为一个连续半鞅，且满足$X_0 = 0$和$\langle X \rangle_t = 0$对所有$t$成立。其局部鞅部分是什么？
:::
