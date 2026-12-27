---
title: 路径上的求和
---

设$\pi$是$[0, t]$的一个划分$0 = t_0 < t_1 < \cdots < t_n = t$，其网格大小为$\lvert \pi \rvert = \max_k (t_k - t_{k-1})$。对$[0, t]$上的函数或路径$x$，令
$$ Q(x, \pi) = \sum_{k=1}^n (x_{t_k} - x_{t_{k-1}})^2 , \qquad V(x, \pi) = \sum_{k=1}^n \lvert x_{t_k} - x_{t_{k-1}} \rvert . $$ {#eq:qvs-sums}
第一个是沿$\pi$的平方和增量，第二个是绝对值的和。在@fig:qvs-partition中，$Q(B, \pi)$把条形的高平方后相加，$V(B, \pi)$把它们的长度相加。

::: example ex:qvs-opening-sums (路径上的和)
取一条布朗路径在$[0, 1]$上，网格为$1000$步（前进，播种$1$），将区间$\pi_n$划分成$n$等份。沿$\pi_n$的增量相互独立，服从分布$N(0, \frac1n)$，因此$\mathbb{E}[Q(B, \pi_n)] = 1$；由于$(\Delta B)^2$的方差为$2 (\Delta t)^2$，故$Q(B, \pi_n)$的标准差为$\sqrt{2/n}$。因为$\mathbb{E} \lvert \Delta B \rvert = \sqrt{2 \Delta t / \pi}$，所以$V(B, \pi_n)$的均值为$\sqrt{2n/\pi}$。

| $n$ | $Q(B, \pi_n)$ | $\sqrt{2/n}$ | $V(B, \pi_n)$ | $\sqrt{2n/\pi}$ |
| --- | --- | --- | --- | --- |
| $10$ | $0.3410$ | $0.4472$ | $1.5436$ | $2.5231$ |
| $100$ | $0.9444$ | $0.1414$ | $7.7039$ | $7.9788$ |
| $1000$ | $0.9518$ | $0.0447$ | $24.3971$ | $25.2313$ |

平方和趋近于$1$，其波动程度像$n^{-1/2}$一样缩小。绝对增量和的增长趋势像$\sqrt n$。
:::

@fig:qvs-sums展示了$n = 1, 2, 4, \ldots, 4096$时一条路径上的这两个和。

::: figure fig:qvs-sums {fig=p6-qvs-sums width=0.95 panels=2}
$[0, 1]$上的一条布朗路径，对$n = 1, 2, 4, \ldots, 4096$分成$n$等份。（a）平方和的增量与$n$的关系，它稳定在$1$附近。（b）绝对值的和与$n$的关系，虚线曲线是它的均值$\sqrt{2n/\pi}$；两个坐标轴都是对数坐标。
:::

P3 证明了：对$[0, t]$的所有网格趋于$0$的划分，$Q(B, \pi_n) \to t$在均方意义下成立（@thm:brown-quadratic-variation）。P4 证明了沿二进划分$V(B, \pi) \to \infty$，因此任何布朗路径在区间@prop:bpth-infinite-variation上都没有有限变差，并且布朗路径对自身的 Stieltjes 积分不存在（@ex:bpth-stieltjes）。光滑路径的情况正好相反。若$f$在$[0, t]$上有连续导数，则$Q(f, \pi_n) \to 0$（@exr:qvs-smooth-sums）；对$L$-Lipschitz 函数，有$Q(f, \pi) \le L^2 t \lvert \pi \rvert$（@exr:qvs-lipschitz-lean）。

于是有两个问题。哪些过程的平方和有极限？极限是什么？对于@sec:qvs-local-martingales中的连续局部鞅，极限存在，且是一个连续递增过程$\langle M \rangle$，称为括号（@thm:qvs-bracket）。加上一个有限变差过程不会改变极限（@thm:qvs-semimartingale-bracket）。对带跳跃的过程，答案分为两部分，@sec:qvs-poisson在泊松过程上展示了这两部分。

::: check chk:qvs-opening
1. 将$[0, 1]$分成$4$等份，求$Q(B, \pi)$的均值和方差。
2. 设 $f(s) = s^2$ 在 $[0, 1]$ 上。对分成 $n$ 等份的分割，计算 $Q(f, \pi_n)$，并证明它趋近于 $0$。
:::
