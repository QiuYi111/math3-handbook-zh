---
title: 下一步去哪里？
---

@sec:brown-scaling-walks 表明，重缩放后的随机游走在其极限情况下具有布朗运动的有限维分布。@sec:brown-martingales 表明，它们的最大值在极限情况下服从 $\lvert B_1 \rvert$ 的分布。两者都是一个关于整个路径的定理的影子。令 $\widetilde{W}_n$ 为在时间点 $k/n$ 处的游走 $S_k / \sqrt{n}$，用直线连接，因此 $\widetilde{W}_n$ 是 $C[0, 1]$ 中的一个随机元素，配备均匀度量。

::: proposition prop:brown-donsker (Donsker 的不变性原理)
设$\xi_1, \xi_2, \ldots$相互独立且同分布，具有均值$0$和方差$1$。则$\widetilde{W}_n$在$C[0, 1]$上的分布弱收敛于$C[0, 1]$上的维纳测度。
:::

我们不加证明地陈述这一点@donsker1951；@billingsley1999，定理8.2。该证明强化了@prop:brown-walk-fdd：$\widetilde{W}_n$的路径在$n$上不能过度振荡。Prokhorov定理（@thm:wconv-prokhorov）则给出了极限。P4证明了这一点。

该定理将行走结果转化为布朗运动结果，并反过来转化。映射$w \mapsto \max_{t \le 1} w(t)$在$C[0, 1]$上是连续的，因此根据映射定理（@thm:wconv-mapping），$\max_{t \le 1} \widetilde{W}_n(t) = M_n / \sqrt{n}$依分布收敛于$\max_{t \le 1} B_t$。结合@eq:brown-walk-max-limit，这证明了@prop:brown-maximum在$t = 1$处成立。名称的含义如下：行走函数的极限与步长的分布无关。因此，我们可以针对简单行走进行计算（其中反射原理是精确的），并将结果应用于任意具有均值$0$和方差$1$的步长情形。

## 哪里使用了本章内容

- P4《随机过程》用更多方式构造布朗运动，并证明强马尔可夫性、Blumenthal 定律、重对数律和 Donsker 定理。它讨论连续时间鞅、Lévy 过程和扩散过程。
- 随机微积分始于@thm:brown-quadratic-variation。伊藤积分$\int_0^t H_s \, dB_s$作为$L^2$极限存在，因为增量的平方相加趋于$t$，伊藤公式因此多出一项$\frac12 f''(B_t) \, dt$，原因相同。
- P7 数理统计用到@sec:brown-simulation的布朗桥$B_t - tB_1$。$n$个样本的经验分布函数，经中心化再乘以$\sqrt{n}$后趋近于一个桥。柯尔莫哥洛夫-斯米尔诺夫检验用到其最大值的分布。
- P8 高维概率研究高斯过程的上确界，正如@prop:brown-gaussian-tail以及@thm:brown-levy-construction证明中的界对单层帐篷所做的那样。
- N16 埃尔戈德理论使用了@thm:brown-invariance的平移，该平移保持魏尔测度。

## 又一个里程碑

本卷的重要里程碑是具有统一可积性的鞅的收敛性（@thm:mconv-ui）。布朗运动提供了一个清晰的例子，其中鞅收敛但不收敛于$L^1$。固定$\theta \ne 0$，令$X_t = \exp(\theta B_t - \theta^2 t / 2)$。由@prop:brown-martingales知，$X$是一个正鞅，且对每个$t$有$\mathbb{E} X_t = 1$。由@prop:brown-lln知，
$$ \theta B_t - \frac{\theta^2 t}{2} = t \Big( \theta \frac{B_t}{t} - \frac{\theta^2}{2} \Big) \to -\infty , $$
所以几乎必然地成立$X_t \to 0$。在整数时刻，$(X_n)$是一个正鞅。@prop:mconv-supermartingale说明这样的鞅几乎必然收敛，且极限为$0$。该极限的期望值是$0$，而非$1$，因此收敛不是在$L^1$中成立。由@thm:mconv-ui可知，族$(X_n)$不是一致可积的。$X_t$的大部分质量集中在罕见路径上，在这些路径上$B_t$接近$\theta t$，其值可达$e^{\theta^2 t / 2}$。

@prop:brown-exit的退出问题使用了定理的另一侧。在那处，停时鞅$B_{\tau \wedge N}$是有界的，因此是统一可积的，且在$\tau$处可应用选择停止定理。

::: check chk:brown-next
1. $w \mapsto w(1)$ 在 $C[0, 1]$ 上是否连续？Donsker 定理对 $\widetilde{W}_n(1)$ 说了什么？
2. 对于$\theta = 1$，求$\mathbb{P}(X_t \ge 1)$关于$\Phi$的表达式，并求当$t \to \infty$趋于某值时的极限。
3. 映射$w \mapsto \int_0^1 w(t) \, dt$在$C[0, 1]$上是否连续？$\int_0^1 \widetilde{W}_n(t) \, dt$的极限法则是什么？
:::
