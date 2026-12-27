---
title: 在 L² 中有界的鞅
---

第二章将随机积分构建为鞅空间中的等距映射。本节使该空间成为希尔伯特空间，并利用括号计算其范数。

设$M$为满足$\sup_t \mathbb{E}[M_t^2] < \infty$的连续鞅。由于$\mathbb{E}[M_t^+] \le (\mathbb{E}[M_t^2])^{1/2}$，由@prop:ctm-convergence几乎必然得到极限$M_\infty = \lim_{t \to \infty} M_t$。Doob 不等式（@prop:ctm-doob）给出$\mathbb{E}[\sup_{s \le t} M_s^2] \le 4 \, \mathbb{E}[M_t^2]$，而由单调收敛定理
$$ \mathbb{E}\Big[\sup_{t \ge 0} M_t^2\Big] \le 4 \sup_t \mathbb{E}[M_t^2] < \infty . $$ {#eq:qvs-doob-infinity}
所以由控制收敛定理，$M_t \to M_\infty$在$L^2$中也成立，并且$M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t]$，因为条件期望在$L^2$上是连续的。由于$M^2$是子鞅，$\mathbb{E}[M_t^2]$递增到$\mathbb{E}[M_\infty^2]$。

::: definition def:qvs-h2 (在 L² 中有界的鞅)
**平方可积有界鞅空间**是连续鞅空间$\mathbb{H}^2$，满足$M$、$M_0 = 0$和$\sup_t \mathbb{E}[M_t^2] < \infty$，配备内积和范数
$$ (M, N)_{\mathbb{H}^2} = \mathbb{E}[M_\infty N_\infty] , \qquad \lVert M \rVert_{\mathbb{H}^2} = \big(\mathbb{E}[M_\infty^2]\big)^{1/2} . $$ {#eq:qvs-h2-norm}
:::

若$\lVert M \rVert_{\mathbb{H}^2} = 0$，则对每个$t$有$M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t] = 0$，且由连续性得$M = 0$。因此@eq:qvs-h2-norm是内积。

::: theorem thm:qvs-h2-complete (这个空间是完备的)
$\mathbb{H}^2$是希尔伯特空间。
:::

::: proof
设$(M^n)$是$\mathbb{H}^2$中的柯西序列。由@eq:qvs-doob-infinity应用于$M^n - M^m$，
$$ \mathbb{E}\Big[\sup_t \lvert M^n_t - M^m_t \rvert^2\Big] \le 4 \, \lVert M^n - M^m \rVert_{\mathbb{H}^2}^2 \to 0 . $$
如同@thm:qvs-bracket证明中的第1步，有一个子序列$M^{n_k}$几乎处处在$[0, \infty)$上一致收敛到连续适应过程$M$，且$M_0 = 0$；由 Fatou 引理，当$n \to \infty$时，$\mathbb{E}[\sup_t \lvert M^n_t - M_t \rvert^2] \to 0$。因此，对每个$t$，$M^n_t \to M_t$在$L^2$中成立。在$\mathbb{E}[M^n_t \mid \mathcal{F}_s] = M^n_s$中取极限，说明$M$是鞅。由于$\sup_t \lvert M_t \rvert \le \sup_t \lvert M_t - M^n_t \rvert + \sup_t \lvert M^n_t \rvert$属于$L^2$，$M$在$L^2$中有界，所以$M \in \mathbb{H}^2$。最后，$M^n_\infty - M_\infty = \lim_t (M^n_t - M_t)$，因此
$$ \lVert M^n - M \rVert_{\mathbb{H}^2}^2 \le \mathbb{E}\Big[\sup_t \lvert M^n_t - M_t \rvert^2\Big] \to 0 . $$
:::

$\mathbb{H}^2$的范数是终值的大小。下一个命题从括号读出这个范数，第二章就是这样计算它的。

::: proposition prop:qvs-h2-bracket (范数与括号)
设$M$为连续局部鞅，且$M_0 \in L^2$。则$M$是在$L^2$中有界的鞅，当且仅当$\mathbb{E}[\langle M \rangle_\infty] < \infty$。这时，$M - M_0 \in \mathbb{H}^2$，对每个$t$有$\mathbb{E}[M_t^2] = \mathbb{E}[M_0^2] + \mathbb{E}[\langle M \rangle_t]$，并且
$$ \mathbb{E}[M_\infty^2] = \mathbb{E}[M_0^2] + \mathbb{E}[\langle M \rangle_\infty] . $$ {#eq:qvs-h2-bracket}
:::

::: proof
设$N = M - M_0$，设$T_n$为@lem:qvs-reduce的时间。由@thm:qvs-bracket的第3部分及其证明后的注记，$(N^{T_n})^2 - \langle M \rangle^{T_n}$是以$0$为起点的鞅，所以
$$ \mathbb{E}\big[N_{T_n \wedge t}^2\big] = \mathbb{E}\big[\langle M \rangle_{T_n \wedge t}\big] . $$ {#eq:qvs-stopped-energy}
设 $\mathbb{E}[\langle M \rangle_\infty] < \infty$。对鞅 $N^{T_n}$ 与 @eq:qvs-stopped-energy 分别应用 Doob 不等式，得 $\mathbb{E}[\sup_{s \le t} N_{T_n \wedge s}^2] \le 4 \, \mathbb{E}[\langle M \rangle_\infty]$。令 $n \to \infty$，再令 $t \to \infty$，由单调收敛定理知 $Y = \sup_s \lvert N_s \rvert$ 属于 $L^2$。现在 $\mathbb{E}[N_{T_n \wedge t} \mid \mathcal{F}_s] = N_{T_n \wedge s}$，且所有这些变量都被 $Y$ 有界，因此由条件支配收敛（@prop:cexp-convergence）可知 $N$ 是鞅。它在 $L^2$ 中被 $Y$ 有界，所以 $N \in \mathbb{H}^2$。在 @eq:qvs-stopped-energy 中，左边由支配收敛定理趋于 $\mathbb{E}[N_t^2]$，右边由单调收敛定理趋于 $\mathbb{E}[\langle M \rangle_t]$。

反之，设$M$是关于$L^2$有界的一个鞅。则$N$也有界，且由停时定理$N_{T_n \wedge t} = \mathbb{E}[N_t \mid \mathcal{F}_{T_n \wedge t}]$，结合条件詹森不等式和@eq:qvs-stopped-energy可得$\mathbb{E}[\langle M \rangle_{T_n \wedge t}] \le \mathbb{E}[N_t^2] \le \sup_s \mathbb{E}[N_s^2]$。由单调收敛定理得$\mathbb{E}[\langle M \rangle_\infty] < \infty$。

在两种情况下都成立 $\mathbb{E}[N_t^2] = \mathbb{E}[\langle M \rangle_t]$。由于 $\mathbb{E}[M_0 N_t] = \mathbb{E}\big[M_0 \, \mathbb{E}[N_t \mid \mathcal{F}_0]\big] = 0$，得到 $\mathbb{E}[M_t^2] = \mathbb{E}[M_0^2] + \mathbb{E}[\langle M \rangle_t]$，而 @eq:qvs-h2-bracket可由 $t \to \infty$推出。
:::

对于 $M \in \mathbb{H}^2$ 这个说法，它读作 $\lVert M \rVert_{\mathbb{H}^2}^2 = \mathbb{E}[\langle M \rangle_\infty]$。布朗运动不属于 $\mathbb{H}^2$，因为 $\mathbb{E}[B_t^2] = t$ 是无界的，但其停止过程可以属于。

::: example ex:qvs-exit-h2 (布朗运动在退出时间处停止)
设$\tau = \inf\{t \ge 0 : \lvert B_t \rvert = 1\}$为$(-1, 1)$的退出时间，它由@prop:ctm-hitting-times可知是停时。由@lem:qvs-stopped知$B^\tau$是连续鞅，且被$1$有界，因此$B^\tau \in \mathbb{H}^2$。另外，$(B^2 - t)^\tau = (B^\tau)^2 - \tau \wedge t$也是鞅，所以由@thm:qvs-bracket中的唯一性可得
$$ \langle B^\tau \rangle_t = \tau \wedge t , \qquad \langle B^\tau \rangle_\infty = \tau . $$
由@prop:qvs-h2-bracket，由$\mathbb{E}[\tau \wedge t] = \mathbb{E}[B_{\tau \wedge t}^2] \le 1$，所以$\mathbb{E}[\tau] \le 1$由单调收敛定理及$\tau < \infty$几乎必然成立。然后$\lvert B_\tau \rvert = 1$，且@eq:qvs-h2-bracket给出
$$ \mathbb{E}[\langle B^\tau \rangle_\infty] = \mathbb{E}[\tau] = \mathbb{E}[B_\tau^2] = 1 , $$
所以 $\lVert B^\tau \rVert_{\mathbb{H}^2} = 1$。这是 P4 第 12 章程序通过模拟求得的平均退出时间 $1$，对应于 $a = b = 1$（@alg:ctm-exit）。
:::

::: check chk:qvs-h2
1. 过程 $(B_{t \wedge 1})_{t \ge 0}$（在时间 $1$ 处停止的布朗运动）是否属于 $\mathbb{H}^2$？如果是，求其范数。
2. 设$\tau_a$为$(-a, a)$的退出时间。求$\mathbb{E}[\tau_a]$和$\lVert B^{\tau_a} \rVert_{\mathbb{H}^2}$。
:::
