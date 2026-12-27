---
title: 有跳跃的过程
---

到目前为止，所有过程都有连续路径。本节考察一个有跳跃的过程，看看理论的哪些部分需要连续性。仅在本节中，$N$是速率为$\lambda$的泊松过程（@def:mkv-poisson-process），且$\mathcal{F}_t = \sigma(N_s : s \le t)$。设$s < t$。由@def:mkv-poisson-process的第2、3条，对一切$s_1 < \cdots < s_k \le s$，$N_t - N_s$都与$(N_{s_1}, \ldots, N_{s_k})$独立，因此由@thm:salg-pi-lambda，它与$\mathcal{F}_s$独立。它服从均值为$\lambda (t - s)$的泊松分布，其方差也是$\lambda (t - s)$。补偿过程为$M_t = N_t - \lambda t$。

::: proposition prop:qvs-poisson-brackets (补偿泊松过程的两个括号)
1. $M$是鞅，$M_t^2 - \lambda t$也是鞅。
2. 几乎必然地，对每个$t$以及$[0, t]$的所有划分$\pi$，当划分的模趋于$0$时，$Q(M, \pi) \to N_t$成立。
3. $M_t^2 - N_t$是一个鞅。
:::

::: proof
1. 每个$N_t$都具有任意阶矩。当$s < t$时，增量$M_t - M_s = (N_t - N_s) - \lambda (t - s)$与$\mathcal{F}_s$独立，均值为$0$，方差为$\lambda (t - s)$。因此$\mathbb{E}[M_t - M_s \mid \mathcal{F}_s] = 0$，并且
$$ \mathbb{E}[M_t^2 - M_s^2 \mid \mathcal{F}_s] = \mathbb{E}[(M_t - M_s)^2 \mid \mathcal{F}_s] + 2 M_s \, \mathbb{E}[M_t - M_s \mid \mathcal{F}_s] = \lambda (t - s) . $$
2. 由@def:mkv-poisson-process知，几乎必然地，每条路径在每个$[0, t]$上只有有限多个跳跃，所有跳跃的大小均为$1$，且在时刻$0$没有跳跃。固定这样一条路径及$t$，令$g > 0$为$[0, t]$内两个跳跃时刻之间的最小距离（若少于两个跳跃，则取$g = t$）。令$\pi$的网格小于$g$，其子区间$(t_{k-1}, t_k]$的长度为$h_k$。每个子区间至多包含一个跳跃，所以$\Delta_k N = N_{t_k} - N_{t_{k-1}}$为$0$或$1$，且$(\Delta_k N)^2 = \Delta_k N$。因此
$$ Q(M, \pi) = \sum_k (\Delta_k N - \lambda h_k)^2 = N_t - 2\lambda \sum_k h_k \, \Delta_k N + \lambda^2 \sum_k h_k^2 . $$
中间的项至多为$\lvert \pi \rvert N_t$，最后一项至多为$\lvert \pi \rvert t$，所以二者都趋于$0$。
3. 由第 1 部分，$M_t^2 - N_t = (M_t^2 - \lambda t) - (N_t - \lambda t)$是两个鞅的差。
:::

记$[M]_t = N_t$为平方和的极限，记$\langle M \rangle_t = \lambda t$为使$M^2 - \langle M \rangle$成为鞅的连续递增过程。对于连续局部鞅，@thm:qvs-bracket说明这两个过程是同一个。有跳跃时二者不同：$[M]$在$M$跳跃处跳跃，而$\langle M \rangle$连续。$M^2 - [M]$与$M^2 - \langle M \rangle$都是鞅，其差$N_t - \lambda t = M_t$是有有限变差的鞅，且不是常数。因此，没有连续性时@thm:qvs-fv-constant不成立，随之@thm:qvs-bracket中的唯一性也不成立。@fig:qvs-poisson给出同一条路径上的两个括号。

::: figure fig:qvs-poisson {fig=p6-qvs-poisson width=0.95}
补偿泊松过程$M_t = N_t - 2t$（速率$2$）在$[0, 1]$上的一条路径（实线），它在跳跃处上升$1$，在跳跃之间以斜率$2$下降。阶梯函数$[M]_t = N_t$（虚线）在$M$处跳跃，而$\langle M \rangle_t = 2t$（点线）是一条直线。
:::

::: example ex:qvs-poisson-rate-two (单位区间上的速率2)
设 $\lambda = 2$ 和 $t = 1$。则 $\langle M \rangle_1 = 2$是一个数，而 $[M]_1 = N_1$是随机的，其均值为 $2$，方差为 $2$。在来自 Go 包的一条路径（种子为 $11$，网格有 $100000$步）中，共有 $N_1 = 5$次跳跃。将路径分成 $n = 10$、$100$、$1000$和 $100000$等份后，各部分的平方和分别为 $3.4000$、$4.8400$、$4.9840$和 $4.9998$。当跳跃次数达到 $n = 10$时，每次跳跃已落入各自的部分，此时证明公式给出恰好为 $5 - 2 \cdot 2 \cdot 5 / n + 4 / n = 5 - 16 / n$，该值等于 $3.4$、$4.84$和 $4.984$，分别对应于 $n = 10$、$100$和 $1000$。在 $100000$条路径上，$N_1$的取值具有均值 $2.0013$和方差 $1.9937$。
:::

跳跃比括号变化更多。第二章对$M$的积分需要无法预先看到跳跃发生的被积函数，而第三章的伊藤公式则得到跳跃的求和。具有跳跃的半鞅理论通过可预测过程来处理这一问题，且每一步都更长。本卷讨论的由布朗运动驱动的方程仅需连续过程。因此从第二章开始，所有过程都是连续的，而$\langle M \rangle$是唯一的括号。

::: check chk:qvs-poisson
1. 对于速率$\lambda = 2$，求$\operatorname{Var}(M_1)$和$\mathbb{E}[N_1^2]$。
2. 在一条具有$N_1 = 4$的路径上，当$[0, 1]$的划分的网格趋于$0$时，$Q(M, \pi)$的极限是什么？
:::
