---
title: Donsker 定理
---

现在设$\xi_1, \xi_2, \ldots$是独立同分布的，具有均值$0$和方差$\sigma^2 \in (0, \infty)$，如@def:dnsk-rescaled-walk所示。由@prop:dnsk-fdd-tight可知，对于$\widetilde{W}_n$还需证明两件事：在有限个时间点上的收敛性（@fig:dnsk-fdd已证明了两个时间点的情况），以及紧性。

## 有限多个时间点

::: lemma lem:dnsk-fdd (在有限多个时间点处的收敛) {lean="none: the proof needs the multivariate central limit theorem with independent increments, which is not in Lean yet"}
1. 我们在概率意义下有$\max_{k \le n} \lvert \xi_k \rvert / (\sigma \sqrt n) \to 0$。
2. 对于$t_1, \ldots, t_m \in [0, 1]$我们有$(\widetilde{W}_n(t_1), \ldots, \widetilde{W}_n(t_m)) \Rightarrow (B_{t_1}, \ldots, B_{t_m})$。
:::

::: proof
将各步除以$\sigma$。因此可以取$\sigma = 1$。

1. 对$\varepsilon > 0$，并集界给出
$$ \mathbb{P}\big(\max_{k \le n} \lvert \xi_k \rvert > \varepsilon \sqrt n\big) \le n \, \mathbb{P}(\lvert \xi_1 \rvert > \varepsilon \sqrt n) \le \frac{1}{\varepsilon^2} \, \mathbb{E}\big[\xi_1^2 ; \lvert \xi_1 \rvert > \varepsilon \sqrt n\big] , $$
右边由控制收敛定理趋于$0$，因为$\mathbb{E}[\xi_1^2] < \infty$。
2. 设 $0 = t_0 < t_1 < \cdots < t_m \le 1$。这已足够，因为 $\widetilde{W}_n(0) = 0$。增量
$$ D_i = \frac{S_{\lfloor n t_i \rfloor} - S_{\lfloor n t_{i-1} \rfloor}}{\sqrt n} , \qquad i = 1, \ldots, m , $$
是互不相交步骤块的函数，因此是独立的。块 $i$ 包含 $k_i = \lfloor n t_i \rfloor - \lfloor n t_{i-1} \rfloor$ 步和 $k_i / n \to t_i - t_{i-1} > 0$ 步。由中心极限定理（@thm:chf-clt），该块在 $\sqrt{k_i}$ 步数下的和依分布趋于 $N(0, 1)$。乘以 $\sqrt{k_i / n}$。由 Slutsky 引理（@thm:wconv-slutsky）得 $D_i \Rightarrow N(0, t_i - t_{i-1})$。$(D_1, \ldots, D_m)$ 的特征函数是 $D_i$ 特征函数的乘积。它收敛于独立正态变量向量的特征函数，其方差为 $t_i - t_{i-1}$。因此，这些向量依分布收敛（@thm:chf-cramer-wold）。和 $D_1 + \cdots + D_i$ 是该向量的连续函数，所以
$$ \frac{1}{\sqrt n} \big(S_{\lfloor n t_1 \rfloor}, \ldots, S_{\lfloor n t_m \rfloor}\big) \Rightarrow (B_{t_1}, \ldots, B_{t_m}) . $$
时间$t_i$位于区间$[\frac{k}{n}, \frac{k+1}{n}]$中，其中$k = \lfloor n t_i \rfloor$，而$\widetilde{W}_n$在该区间上是线性的。因此$\lvert \widetilde{W}_n(t_i) - S_{\lfloor n t_i \rfloor} / \sqrt n \rvert \le \max_{k \le n} \lvert \xi_k \rvert / \sqrt n$；当$t_i = 1$时，其差为$0$。由第1部分和@lem:dnsk-close，向量$(\widetilde{W}_n(t_i))_i$具有相同的极限。
:::

::: figure fig:dnsk-fdd {fig=p4-dnsk-fdd width=1.0 panels=2}
$(\widetilde{W}_n(\frac12), \widetilde{W}_n(1))$在$500$条模拟的随机游走中的取值，步数为$E - 1$，numpy 随机种子为$8$，取$n = 4$和$n = 400$。椭圆属于$(B_{1/2}, B_1)$的图形，且落在椭圆内部的概率分别为$\frac12$和$\frac{9}{10}$。当$n = 4$时，所有点都满足$\widetilde{W}_n(\frac12) \ge -1$，并且点集有一个角。
:::

## 一个步数块的最大值

为证明紧性，我们需要一个步数块中$\lvert S_k \rvert$的最大值。柯尔莫哥洛夫不等式（@thm:slaw-maximal）给出$\mathbb{P}(\max_{k \le n} \lvert S_k \rvert \ge L \sigma \sqrt n) \le L^{-2}$。这还不够。长度为$\delta$的块需要$L$具有$\varepsilon / \sqrt\delta$的量级，因此其界的量级为$\delta / \varepsilon^2$，而对$\frac1\delta$个块求和并不趋于$0$。下一个引理更好，因为它在块的末尾使用了中心极限定理。

::: lemma lem:dnsk-maximal (一个步数块的最大值) {lean="none: the maximal inequality for walks has a long proof that is not in Lean yet"}
设各步的方差为$1$。

1. 如果 $\lambda^2 \ge 2n$，那么 $\mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge 2 \lambda\big) \le 2 \, \mathbb{P}(\lvert S_n \rvert \ge \lambda)$。
2. 我们有
$$ \lim_{L \to \infty} \limsup_{n \to \infty} L^2 \, \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge L \sqrt n\big) = 0 . $$ {#eq:dnsk-maximal}
:::

::: proof
1. 设事件$A_k$表示$k$是首次满足$\lvert S_k \rvert \ge 2 \lambda$的索引，对于$1 \le k \le n$。若$A_k$发生且$\lvert S_n - S_k \rvert \le \lambda$成立，则$\lvert S_n \rvert \ge \lambda$。事件$A_k$依赖于前$k$步，而$S_n - S_k$则依赖于其余步骤。由切比雪夫不等式得$\mathbb{P}(\lvert S_n - S_k \rvert > \lambda) \le \frac{n - k}{\lambda^2} \le \frac12$。所以
$$ \mathbb{P}(\lvert S_n \rvert \ge \lambda) \ge \sum_{k=1}^n \mathbb{P}(A_k) \, \mathbb{P}(\lvert S_n - S_k \rvert \le \lambda) \ge \frac12 \sum_{k=1}^n \mathbb{P}(A_k) , $$
最后一个和就是该命题左边的概率。
2. 设$L \ge \sqrt 8$，并对$\lambda = \frac12 L \sqrt n$使用第1部分。设$Z \sim N(0, 1)$。由中心极限定理和关于$Z^4$的马尔可夫不等式，
$$ \limsup_{n \to \infty} \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge L \sqrt n\big) \le 2 \, \mathbb{P}\big(\lvert Z \rvert \ge \tfrac L2\big) \le \frac{2 \cdot 16 \cdot \mathbb{E}[Z^4]}{L^4} = \frac{96}{L^4} . $$
所以该命题的上界至多为$96 / L^2$。
:::

步长只有二阶矩，但最大值在极限中仍然具有正态变量的尾部。步长本身不必具有四阶矩。

## 定理

::: theorem thm:dnsk-donsker (Donsker 不变性原理) {lean="none: the proof rests on tightness in the continuous functions and on convergence at finitely many times, which are not in Lean yet"}
设$\xi_1, \xi_2, \ldots$相互独立同分布，具有均值$0$和方差$\sigma^2 \in (0, \infty)$，设$\widetilde{W}_n$为标准化后的随机游走，设$B$为布朗运动。则
$$ \widetilde{W}_n \Rightarrow B \qquad \text{on } C[0, 1] . $$
这就是**Donsker 不变性原理**，也称为函数型中心极限定理。
:::

::: proof
设$\sigma = 1$。由@lem:dnsk-fdd和@prop:dnsk-fdd-tight，只需证明$\widetilde{W}_n$的分布族是紧的。由于$\widetilde{W}_n(0) = 0$，由@thm:dnsk-tightness只需证明它们的连续模一致地小。

设$\varepsilon > 0$，$0 < \delta \le 1$，$n \ge \frac1\delta$，并设$m = \lceil n \delta \rceil$。则$n \delta \le m \le 2 n \delta$。在小于$1$的时间点$\frac mn, \frac{2m}{n}, \ldots$处将$[0, 1]$分割。各块的长度为$\frac mn \ge \delta$，最后一个块可能例外，且至多有$\frac1\delta + 1 \le \frac2\delta$个块。在每个块上，路径在时间点$\frac kn$之间是线性的，所以它到块起点处取值的最大距离在某个这样的时间点取得。设$D_m = \max_{k \le m} \lvert S_k \rvert$。该距离至少为$c$的概率至多为$\mathbb{P}(D_m \ge c \sqrt n)$，对完整的块取等号。由@eq:dnsk-block-bound，
$$ \mathbb{P}\big(\omega_{\widetilde{W}_n}(\delta) \ge \varepsilon\big) \le \frac2\delta \, \mathbb{P}\Big(D_m \ge \frac{\varepsilon \sqrt n}{3}\Big) \le \frac2\delta \, \mathbb{P}\big(D_m \ge L \sqrt m\big) , \qquad L = \frac{\varepsilon}{3 \sqrt{2 \delta}} , $$
因为$\sqrt n \ge \sqrt{m / (2 \delta)}$。这里$\frac2\delta = \frac{36 L^2}{\varepsilon^2}$。当$n \to \infty$时，也有$m \to \infty$，所以
$$ \limsup_{n \to \infty} \mathbb{P}\big(\omega_{\widetilde{W}_n}(\delta) \ge \varepsilon\big) \le \frac{36}{\varepsilon^2} \, \limsup_{m \to \infty} L^2 \, \mathbb{P}\big(D_m \ge L \sqrt m\big) . $$
当$\delta \to 0$时，$L \to \infty$，且由@lem:dnsk-maximal的第2部分，右边趋于$0$。
:::

这证明了@prop:brown-donsker。@exr:bmc-chentsov1956在更强条件$\mathbb{E}[\xi_1^4] < \infty$下，通过增量的矩证明了它。词语“不变性”表示，如果改变步长的分布，极限保持不变。

::: corollary cor:dnsk-functionals (函数泛函的极限) {lean="none: the proof rests on the Donsker invariance principle, which is not in Lean yet"}
设$h : C[0, 1] \to \mathbb{R}$为 Borel 函数且在$B$处几乎必然连续，即$\mathbb{P}(B \in D_h) = 0$。则$h(\widetilde{W}_n) \Rightarrow h(B)$对步长的任意分布成立，只要其均值为$0$、方差属于$(0, \infty)$。
:::

::: proof
这就是映射定理（@thm:wconv-mapping）结合@thm:dnsk-donsker。
:::

::: example ex:dnsk-integral (随机游走下的面积)
泛函$x \mapsto \int_0^1 x(t) \, dt$是连续的。因此$\int_0^1 \widetilde{W}_n(t) \, dt \Rightarrow \int_0^1 B_t \, dt$。极限是联合正态随机变量之和的极限，所以它服从正态分布。其均值为$0$，方差为$\int_0^1 \int_0^1 \min(s, t) \, ds \, dt = \frac13$。由梯形法则，左边的积分为
$$ \frac{1}{\sigma n^{3/2}} \Big( S_1 + S_2 + \cdots + S_{n-1} + \tfrac12 S_n \Big) , $$
所以$n^{-3/2} (S_1 + \cdots + S_n) \Rightarrow N(0, \frac{\sigma^2}{3})$，因为$S_n / n^{3/2} \to 0$在概率意义下成立。
:::

::: pitfall pit:dnsk-one-time (在每个时间点处的收敛还不够)
中心极限定理对每个$t$给出$\widetilde{W}_n(t) \Rightarrow B_t$。不能由此推出最大值的极限分布。证明需要对所有$n$同时控制连续模，这来自@lem:dnsk-maximal。方差必须有限：对于满足$\mathbb{E}[\xi_1^2] = \infty$的步长，最大的一步与$\sqrt n$相比未必小。
:::

::: check chk:dnsk-donsker
1. 如果用柯尔莫哥洛夫不等式代替@lem:dnsk-maximal，证明的哪一部分会失败？
2. $\widetilde{W}_n(1) - 2 \widetilde{W}_n(\frac12)$的极限分布是什么？
3. 设$\xi_k$独立同分布，均值为$m$，方差为$1$。在时间点$\frac kn$通过$(S_k - km) / \sqrt n$的折线，依分布收敛到哪个过程？
:::
