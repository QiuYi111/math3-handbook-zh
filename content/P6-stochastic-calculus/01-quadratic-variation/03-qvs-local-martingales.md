---
title: 局部鞅
---

设$M$为过程，$T$为停时（@def:ctm-stopping-time），则停时过程为$M^T_t = M_{T \wedge t}$。它在时刻$T$之前跟随$M$，之后保持在$M_T$。本卷中许多过程只有在停时之后才成为鞅，第二章的积分就是主要例子。本节为它们命名，并说明它们在多大程度上像鞅一样表现。

::: lemma lem:qvs-stopped (停时鞅)
设$M$为连续鞅，$T$为停止时间，则$M^T$为连续鞅。
:::

::: proof
设$s < t$。随机变量$M_{T \wedge s}$是$\mathcal{F}_s$-可测的：它是渐进过程$M$（@prop:qvs-continuous-progressive）与映射$\omega \mapsto (T(\omega) \wedge s, \omega)$的复合，而该映射是从$\mathcal{F}_s$到$\mathcal{B}([0, s]) \otimes \mathcal{F}_s$的可测映射。在$\{T \le s\}$上，有$M_{T \wedge t} = M_{T \wedge s}$。时刻$T' = (T \wedge t) \vee s$是一个停时，满足$s \le T' \le t$，且在$\{T > s\}$上有$M_{T \wedge t} = M_{T'}$。由可选停止定理（@thm:ctm-optional-stopping），得$\mathbb{E}[M_{T'} \mid \mathcal{F}_s] = M_s$。由于$\{T > s\} \in \mathcal{F}_s$，
$$ \mathbb{E}[M_{T \wedge t} \mid \mathcal{F}_s] = \mathbf{1}_{\{T \le s\}} M_{T \wedge s} + \mathbf{1}_{\{T > s\}} M_s = M_{T \wedge s} . $$
由@thm:ctm-optional-stopping应用于有界停时$T \wedge t$，随机变量$M_{T \wedge t}$可积。
:::

::: definition def:qvs-local-martingale (局部鞅)
连续适应过程$M$是连续**局部鞅**，如果存在停时$T_1 \le T_2 \le \cdots$满足$T_n \to \infty$几乎必然成立，使得对每个$n$，$M^{T_n} - M_0$是鞅。这样的序列$(T_n)$称为$M$的**局部化序列**。
:::

随机变量$M_0$不必可积；在要求鞅性质之前，先把它去掉。连续鞅是局部鞅，取$T_n = n$即可。若$(T_n)$局部化$M$，则对任意停时$S_n \uparrow \infty$，$(T_n \wedge S_n)$也局部化，这是将@lem:qvs-stopped应用于$M^{T_n} - M_0$得到的。因此，两个连续局部鞅之和仍是局部鞅，其局部化序列取两个局部化序列的逐项最小值；被停时的连续局部鞅$M^S$也是局部鞅。

::: lemma lem:qvs-reduce (约化到有界鞅)
设$M$为连续局部鞅。

1. 若$S$是停时，且对所有$t$有$\lvert M^S_t - M_0 \rvert \le c$，其中$c$为常数，则$M^S - M_0$是鞅。
2. 这些时刻$T_n = \inf\{t \ge 0 : \lvert M_t - M_0 \rvert \ge n\}$构成$M$的局部化序列，且$\lvert M^{T_n} - M_0 \rvert \le n$。
:::

::: proof
1. 设$(R_k)$局部化$M$，并取$s < t$。由@lem:qvs-stopped，$M^{R_k \wedge S} - M_0$是鞅，因此$\mathbb{E}[M_{R_k \wedge S \wedge t} - M_0 \mid \mathcal{F}_s] = M_{R_k \wedge S \wedge s} - M_0$。当$k \to \infty$时，$R_k \wedge S \wedge t \to S \wedge t$，且由连续性得$M_{R_k \wedge S \wedge t} \to M_{S \wedge t}$。所有这些变量减去$M_0$后，都受$c$约束，所以由条件控制收敛定理（@prop:cexp-convergence）得$\mathbb{E}[M_{S \wedge t} - M_0 \mid \mathcal{F}_s] = M_{S \wedge s} - M_0$。
2. $T_n$是连续适应过程$\lvert M - M_0 \rvert$击中闭集$[n, \infty)$的时刻，因此是一个停时（@prop:ctm-hitting-times）。这些时刻随$n$而增加。一条连续路径在每个$[0, t]$上是有界的，所以当$n$足够大时，有$T_n > t$，且$T_n \to \infty$。由连续性$\lvert M^{T_n} - M_0 \rvert \le n$，第1部分完成证明。
:::

@fig:qvs-localizing展示了某条路径上的$T_n$时间。

::: figure fig:qvs-localizing {fig=p6-qvs-localizing width=0.95}
一条连续路径 $M$ 与 $M_0 = 0$，以及水平线 $\pm 1$、$\pm 2$、$\pm 3$（虚线）。标记显示了首次时间 $T_1 < T_2 < T_3$，此时 $\lvert M \rvert$ 达到 $1$、$2$ 和 $3$。停止路径 $M^{T_2}$（实线）在该时间点后保持其值 $T_2$，其余部分 $M$ 为虚线。
:::

::: proposition prop:qvs-supermartingale (有界的局部鞅与有下界的局部鞅)
设$M$为连续局部鞅。

1. 若存在可积的$Y$，且对所有$t$有$\lvert M_t \rvert \le Y$，则$M$是鞅。特别地，有界连续局部鞅是鞅。
2. 若$M_0$可积且对所有$t$有$M_t \ge -c$，其中$c$为常数，则$M$是超级鞅。
:::

两部分都在$\mathbb{E}[M_{T_n \wedge t} \mid \mathcal{F}_s] = M_{T_n \wedge s}$中取极限：第1部分用控制收敛定理，第2部分用Fatou引理。@exr:qvs-bounded-martingale和@exr:qvs-bounded-below给出细节。下一个定理说明了为什么局部鞅和有限变差过程可以区分开。

::: theorem thm:qvs-fv-constant (有限变差的局部鞅)
一个既是连续局部鞅又是有限变差过程的进程是常数：$M_t = M_0$对所有$t$成立。
:::

::: proof
$M - M_0$仍是有限变差的连续局部鞅，所以可以取$M_0 = 0$。设$V$为$M$的变差过程，并设$S_n = \inf\{t \ge 0 : \lvert M_t \rvert + V_t \ge n\}$。如@lem:qvs-reduce中那样，$S_n$是停时，$S_n \to \infty$，且$N = M^{S_n}$是鞅，满足对所有$t$，$\lvert N_t \rvert \le n$和$V_t(N) \le n$。

固定 $t$ 和一个划分 $0 = t_0 < \cdots < t_m = t$，并写出 $\Delta_k = N_{t_k} - N_{t_{k-1}}$。对于 $k \ge 1$，$\mathbb{E}[N_{t_{k-1}} \Delta_k] = \mathbb{E}\big[N_{t_{k-1}} \, \mathbb{E}[\Delta_k \mid \mathcal{F}_{t_{k-1}}]\big] = 0$，因此 $\mathbb{E}[N_{t_k}^2 - N_{t_{k-1}}^2] = \mathbb{E}[\Delta_k^2]$。对 $k$ 求和，
$$ \mathbb{E}[N_t^2] = \mathbb{E}\Big[\sum_{k=1}^m \Delta_k^2\Big] \le \mathbb{E}\Big[\max_k \lvert \Delta_k \rvert \sum_{k=1}^m \lvert \Delta_k \rvert\Big] \le n \, \mathbb{E}\big[\max_k \lvert \Delta_k \rvert\big] . $$
$N$的每条路径在$[0, t]$上一致连续，所以当网格趋于$0$时，$\max_k \lvert \Delta_k \rvert \to 0$。最大值不超过$2n$，故由控制收敛定理，$\mathbb{E}[N_t^2] = 0$。因此对每个$t$，$M_{S_n \wedge t} = 0$几乎必然成立；令$n \to \infty$趋于无穷，$M_t = 0$几乎必然成立。同时取所有有理数$t$，并利用连续性，得到对所有$t$，$M_t = 0$几乎必然成立。
:::

所以，一个非恒定的连续局部鞅，以正概率具有无穷变差的路径，就像@prop:bpth-infinite-variation中的布朗路径一样。

::: definition def:qvs-strict (严格局部鞅)
不是鞅的连续局部鞅称为**严格局部鞅**。
:::

鞅的期望值是常数。下一个例子的期望值降到$0$，所以它是严格的。

::: example ex:qvs-inverse-norm (三维布朗运动中的到原点距离的倒数)
设$B$为$\mathbb{R}^3$（@def:bmc-brownian-rd）中从$x$出发的布朗运动，且$\lvert x \rvert = 1$。由@prop:ctm-recurrence，几乎必然对所有$t$和$\lvert B_t \rvert \to \infty$有$B_t \ne 0$。所以$M_t = 1/\lvert B_t \rvert$是连续适应过程，满足$M_0 = 1$和$M_t \to 0$。@sec:itof-bessel证明$M$是局部鞅。下面计算它的期望值。

由于高斯密度的旋转不变性，我们可以取 $x = (1, 0, 0)$。在球坐标下，$y$的长度为 $\rho$，与$x$的夹角为$\theta$，因此$\lvert y - x \rvert^2 = \rho^2 - 2\rho \cos\theta + 1$，且
$$ \mathbb{E}[M_t] = \frac{1}{(2\pi t)^{3/2}} \int_0^\infty \int_0^\pi \frac{1}{\rho} \, e^{-(\rho^2 - 2\rho\cos\theta + 1)/2t} \, 2\pi \rho^2 \sin\theta \, d\theta \, d\rho . $$
内层积分是$\int_0^\pi e^{\rho \cos\theta / t} \sin\theta \, d\theta = \frac{t}{\rho} (e^{\rho/t} - e^{-\rho/t})$。因此
$$ \mathbb{E}[M_t] = \frac{1}{\sqrt{2\pi t}} \int_0^\infty \big( e^{-(\rho - 1)^2/2t} - e^{-(\rho + 1)^2/2t} \big) \, d\rho = 2\Phi\big(1/\sqrt t\big) - 1 , $$ {#eq:qvs-inverse-norm-mean}
因为这两个积分分别是$\mathbb{P}(\sqrt t Z > -1) = \Phi(1/\sqrt t)$和$\mathbb{P}(\sqrt t Z > 1) = 1 - \Phi(1/\sqrt t)$，其中$Z$是标准正态随机变量，分布函数为$\Phi$。当$t = 1$时，期望值是$2\Phi(1) - 1 = 0.6827$；当$t = 4$时，期望值是$2\Phi(\frac12) - 1 = 0.3829$。Go包给出$200000$次抽取的$B_t$的样本均值$0.6823$和$0.3832$（种子为$7$）。期望值从$1$降到$0$，所以$M$是严格局部鞅。由@prop:qvs-supermartingale，它是超鞅，因为$M \ge 0$。
:::

::: algorithm alg:qvs-inverse-norm (最接近原点的距离的倒数的期望值)
函数`InverseNormMean`计算起点距离为$r$时的@eq:qvs-inverse-norm-mean，此时由布朗缩放，公式变为$(2\Phi(r/\sqrt t) - 1)/r$。

```go file=examples/P6/paths/paths.go region=strict
// Phi is the standard normal distribution function.
func Phi(x float64) float64 { return 0.5 * math.Erfc(-x/math.Sqrt2) }

// InverseNormMean returns the mean of 1/|B_t| for a Brownian motion in R^3
// that starts at the distance r from 0, which is (2 Phi(r/sqrt(t)) - 1)/r.
func InverseNormMean(t, r float64) float64 {
    return (2*Phi(r/math.Sqrt(t)) - 1) / r
}
```
:::

@fig:qvs-strict绘制均值与$t$的关系图。

::: figure fig:qvs-strict {fig=p6-qvs-strict width=0.95}
当$0 \le t \le 10$（实线）时，从距$0$为$1$处出发的$\mathbb{R}^3$中布朗运动的$1/\lvert B_t \rvert$的期望值$2\Phi(1/\sqrt t) - 1$；它低于鞅会保持的常值期望$1$（虚线）。点是$t = 1$和$t = 4$处的样本均值。
:::

::: check chk:qvs-local-martingales
1. 设$M$为连续局部鞅，满足$M_0 = 0$和$\lvert M_t \rvert \le 5$对所有$t$成立。求$\mathbb{E}[M_7]$。
2. 用@eq:qvs-inverse-norm-mean为@ex:qvs-inverse-norm中的运动求$\mathbb{E}[1/\lvert B_{1/4} \rvert]$。
:::
