---
title: 多布分解与不等式
---

子上鞅是鞅加上一个一步前就已知的漂移；若鞅最终并不远离，它就不能偏离太远。

## 多布分解

::: theorem thm:mart-doob-decomposition (多布分解)
设$(X_n)$是适应的且可积的。则$X_n = X_0 + M_n + A_n$，其中$(M_n)$是鞅，满足$M_0 = 0$，$(A_n)$是可预测的，满足$A_0 = 0$。该分解在零集意义下唯一，且
$$ A_n = \sum_{k=1}^n \mathbb{E}[X_k - X_{k-1} \mid \mathcal{F}_{k-1}] . $$ {#eq:mart-compensator}
$(X_n)$是下鞅，当且仅当对每个$n$，$A_n \le A_{n+1}$几乎必然成立。
:::

::: proof
定义 $A_n$为 @eq:mart-compensator。每一项都是 $\mathcal{F}_{k-1}$-可测且可积的，因此 $A$是可预测的。设 $M_n = X_n - X_0 - A_n$。则 $M_n$是适配且可积的，且
$$ \mathbb{E}[M_k - M_{k-1} \mid \mathcal{F}_{k-1}] = \mathbb{E}[X_k - X_{k-1} \mid \mathcal{F}_{k-1}] - (A_k - A_{k-1}) = 0 , $$
因为$A_k - A_{k-1}$是$\mathcal{F}_{k-1}$-可测的。唯一性：设$X_0 + M + A = X_0 + M' + A'$是两种这样的分解，则$D = M - M' = A' - A$是可预测的鞅，满足$D_0 = 0$，所以$D_n = \mathbb{E}[D_n \mid \mathcal{F}_{n-1}] = D_{n-1}$，并用归纳法得$D_n = 0$。最后，$A_{n+1} - A_n = \mathbb{E}[X_{n+1} - X_n \mid \mathcal{F}_n]$$\ge 0$当且仅当下鞅不等式在时刻$n$成立。
:::

这就是$X$的**Doob 分解**，$A$称为它的补偿过程。对于鞅$M$，若每个$M_n \in L^2$，则下鞅$M_n^2$的补偿过程为
$$ \langle M \rangle_n = \sum_{k=1}^n \mathbb{E}\big[(M_k - M_{k-1})^2 \bigm| \mathcal{F}_{k-1}\big] , $$
因为展开$M_k^2 = \big(M_{k-1} + (M_k - M_{k-1})\big)^2$得$\mathbb{E}[M_k^2 - M_{k-1}^2 \mid \mathcal{F}_{k-1}] = \mathbb{E}[(M_k - M_{k-1})^2 \mid \mathcal{F}_{k-1}]$。这就是可预测二次变差，且$\mathbb{E}[M_n^2] = \mathbb{E}[M_0^2] + \mathbb{E}[\langle M \rangle_n]$。对公平随机游走，$\langle S \rangle_n = n$。

对于公平随机游走的下鞅$\lvert S_n \rvert$，从$\lvert S_{k-1} \rvert$出发的一步在$S_{k-1} \ne 0$时的条件期望为$0$，在$S_{k-1} = 0$时为$+1$。所以
$$ A_n = \#\{k < n : S_k = 0\} , \qquad \mathbb{E}\lvert S_n \rvert = \sum_{k=0}^{n-1} \mathbb{P}(S_k = 0) . $$
到$0$的平均距离等于此前访问$0$的平均次数；Go 函数`AbsMeanWalk`计算$\mathbb{E}\lvert S_{100} \rvert = 7.9589$。

## 极大不等式

柯尔莫哥洛夫极大不等式（@thm:slaw-maximal）的证明，是在和首次离开一个区间时停止。同样的证明对每个下鞅都给出 **Doob 极大不等式**。

::: theorem thm:mart-doob-maximal (Doob 极大不等式)
设$(X_n)$为子鞅，$\lambda > 0$，且$\bar X_n = \max_{k \le n} X_k$。则
$$ \lambda \, \mathbb{P}(\bar X_n \ge \lambda) \le \mathbb{E}\big[X_n \mathbf{1}\{\bar X_n \ge \lambda\}\big] \le \mathbb{E}[X_n^+] . $$
:::

::: proof
设 $A = \{\bar X_n \ge \lambda\}$，且设 $\tau = \min\{k : X_k \ge \lambda\} \wedge n$，为一个满足 $\tau \le n$ 的停止时间。在 $A$ 上，有 $X_\tau \ge \lambda$。在 $A$ 外，有 $\tau = n$ 和 $X_\tau = X_n$。@thm:mart-optional-stopping 的第一部分给出
$$ \mathbb{E}[X_n] \ge \mathbb{E}[X_\tau] = \mathbb{E}[X_\tau \mathbf{1}_A] + \mathbb{E}[X_n \mathbf{1}_{A^c}] \ge \lambda \, \mathbb{P}(A) + \mathbb{E}[X_n \mathbf{1}_{A^c}] . $$
两边都减去$\mathbb{E}[X_n \mathbf{1}_{A^c}]$。最后一项的界限成立是因为$X_n \le X_n^+$。
:::

对于鞅$(M_n)$和$p \ge 1$，若对每个$n$有$\mathbb{E}\lvert M_n \rvert^p < \infty$，则过程$\lvert M_n \rvert^p$是下鞅（@prop:mart-convex）。该定理给出
$$ \mathbb{P}\Big(\max_{k \le n} \lvert M_k \rvert \ge \lambda\Big) \le \frac{\mathbb{E}\lvert M_n \rvert^p}{\lambda^p} . $$ {#eq:mart-maximal-p}
当$p = 2$时，这就是柯尔莫哥洛夫不等式，现在不需要独立性。与对终点的切比雪夫不等式相比，路径上的最大值没有增加代价。

兰兰函数`MaxAbsWalk`运行$200\,000$次公平随机游走，每段共$100$步，随机种子为$5$。下表比较了$\mathbb{P}(\max_{k \le 100} \lvert S_k \rvert \ge l)$与@eq:mart-maximal-p在$p = 1$处、界$7.9589 / l$以及在$p = 2$处、柯尔莫哥洛夫界$100 / l^2$的情况。

| $l$ | $10$ | $15$ | $20$ | $25$ | $30$ |
| --- | --- | --- | --- | --- | --- |
| 模拟 | $0.63445$ | $0.26656$ | $0.09231$ | $0.02428$ | $0.00529$ |
| $p = 1$ | $0.7959$ | $0.5306$ | $0.3979$ | $0.3184$ | $0.2653$ |
| $p = 2$ | $1.0000$ | $0.4444$ | $0.2500$ | $0.1600$ | $0.1111$ |

在$\sqrt{100} = 10$附近，界$p = 1$更好；从$l = 15$起，界$p = 2$更好。真实尾部像高斯尾部一样衰减，@sec:mart-azuma捕捉到了这一点。@fig:mart-doob-maximal展示了一条路径和尾部。

::: figure fig:mart-doob-maximal {fig=p3-mart-doob-maximal width=1.0 panels=2}
$100$步公平游走的 Doob 极大不等式。(a) 一条$\lvert S_k \rvert$路径及其运行最大值，numpy 种子$10$。(b) 对数尺度下的尾部$\mathbb{P}(\max_{k \le 100} \lvert S_k \rvert \ge l)$，来自$20\,000$次游走，numpy 种子$11$（点），以及 Doob 界$\mathbb{E}\lvert S_{100} \rvert / l$和柯尔莫哥洛夫界$100 / l^2$。
:::

## $L^p$不等式

对$\lambda$积分，极大不等式给出最大值的矩的 **Doob $L^p$ 不等式**。

::: theorem thm:mart-doob-lp (Doob $L^p$ 不等式)
设 $p > 1$，设 $(X_n)$为一个非负次鞅，且对每个 $k$有 $\mathbb{E}[X_k^p] < \infty$。则
$$ \mathbb{E}\Big[\max_{k \le n} X_k^p\Big] \le \Big(\frac{p}{p - 1}\Big)^p \, \mathbb{E}[X_n^p] . $$
对于鞅 $(M_n)$，若每个 $M_k \in L^p$，则同样成立，只需用 $\lvert M_k \rvert$ 代替 $X_k$。
:::

::: proof
设 $Y = \bar X_n = \max_{k \le n} X_k$。则 $Y^p \le \sum_{k \le n} X_k^p$，因此 $\mathbb{E}[Y^p] < \infty$。利用分层公式（N6，@prop:fub-layer-cake），作代换 $t = \lambda^p$，得 @thm:mart-doob-maximal，再由托内利定理（N6，@thm:fub-tonelli）可得
$$ \mathbb{E}[Y^p] = \int_0^\infty p \lambda^{p-1} \, \mathbb{P}(Y > \lambda) \, d\lambda \le \int_0^\infty p \lambda^{p-2} \, \mathbb{E}\big[X_n \mathbf{1}\{Y \ge \lambda\}\big] \, d\lambda = \frac{p}{p - 1} \mathbb{E}[X_n Y^{p-1}] . $$
由 Hölder 不等式（N6，@thm:lsp-holder），取指数 $p$ 和 $\frac{p}{p - 1}$，
$$ \mathbb{E}[X_n Y^{p-1}] \le \mathbb{E}[X_n^p]^{1/p} \, \mathbb{E}[Y^p]^{(p-1)/p} . $$
若 $\mathbb{E}[Y^p] = 0$，则无需证明。否则除以有限的 $\mathbb{E}[Y^p]^{(p-1)/p}$，再取 $p$ 次幂。对于鞅，由 @prop:mart-convex 可知 $\lvert M_n \rvert$ 是非负次鞅。
:::

对于 $p = 2$，常数为 $4$：$\mathbb{E}[\max_{k \le n} M_k^2] \le 4 \, \mathbb{E}[M_n^2]$。对于公平随机游走，用种子 $5$ 运行得到 $\mathbb{E}[\max_{k \le 100} S_k^2] = 171.433$，而界为 $400$。对于 $p = 1$，不存在这样的不等式（@exr:mart-doob-l1）。第11章用 $L^p$ 不等式证明在 $L^p$ 中有界的鞅在 $L^p$ 中收敛。

::: check chk:mart-doob
1. 求具有独立步长、期望为$\mu$、方差为$\sigma^2$的随机游走的杜布分解$S_n^2$。
2. 设$(M_n)$为一个鞅，对每个$n$有$\mathbb{E}[M_n^2] \le 1$。给出$\mathbb{P}(\max_{k \le n} \lvert M_k \rvert \ge 10)$和$\mathbb{E}[\max_{k \le n} M_k^2]$的上界。
3. 通过列举路径来验证公式$\mathbb{E}\lvert S_n \rvert$对$n = 1, 2, 3$的正确性。
:::
