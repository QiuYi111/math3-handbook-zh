---
title: 复合泊松过程与莱维过程
---

在泊松过程的到达时刻$T_1 < T_2 < \cdots$，索赔到达保险公司；时刻$T_i$的索赔金额为$\xi_i$。截至时刻$t$的索赔总额是一个按随机金额跳跃的过程。

::: definition def:ppp-compound (复合泊松过程)
设$(N_t)$为速率$\lambda > 0$的泊松过程，设$\xi_1, \xi_2, \ldots$为独立同分布的实值随机变量，其分布为$\rho$，并与$(N_t)$独立。过程$X_t = \sum_{i=1}^{N_t} \xi_i$（$t \ge 0$）是**复合泊松过程**，其速率为$\lambda$，跳跃分布为$\rho$。
:::

::: lean def:ppp-compound
:::

::: proposition prop:ppp-compound (增量与特征函数) {lean="none: the law of the compound sum needs conditioning on the count, which is not in Lean yet"}
设$\varphi(u) = \mathbb{E}[e^{iu\xi_1}]$。设$(X_t)$为复合泊松过程：

1. 在不相交区间上的增量相互独立，且对每个$s < t$，$X_t - X_s$服从$X_{t-s}$的分布；
2. 对每个实数$u$，有$\mathbb{E}[e^{iuX_t}] = \exp(t \lambda (\varphi(u) - 1))$；
3. 若$\mathbb{E}[\xi_1^2] < \infty$，则$\mathbb{E}[X_t] = \lambda t \, \mathbb{E}[\xi_1]$，且$\operatorname{Var}(X_t) = \lambda t \, \mathbb{E}[\xi_1^2]$。
:::

::: proof
由@ex:ppp-line和@thm:ppp-marking，点对$(T_i, \xi_i)$构成$[0, \infty) \times \mathbb{R}$上的泊松点过程$\hat N$，其强度为$\lambda \, dx \otimes \rho$。对于$s < t$有$X_t - X_s = \sum_i f(T_i, \xi_i)$，其中$f(x, y) = y \, \mathbf{1}_{(s, t]}(x)$。这里$\int \min(\lvert f \rvert, 1) \, d\hat\Lambda \le \lambda (t - s) < \infty$。因此，由@thm:ppp-campbell的第3部分可得
$$ \mathbb{E}\big[e^{iu(X_t - X_s)}\big] = \exp\Big(\int_s^t \int (e^{iuy} - 1) \, \rho(dy) \, \lambda \, dx\Big) = \exp\big((t - s) \lambda (\varphi(u) - 1)\big) . $$
这是$s = 0$的第2部分，因为$T_1 > 0$几乎必然成立。它只依赖$t - s$，所以$X_t - X_s$和$X_{t-s}$的分布相同。不相交区间上的增量是$\hat N$限制在不同条带上的函数，而这些限制由@prop:ppp-restriction可知相互独立。对于第3部分，$\int \lvert f \rvert \, d\hat\Lambda = \lambda(t - s) \mathbb{E}\lvert \xi_1 \rvert$和$\int f^2 \, d\hat\Lambda = \lambda (t - s) \mathbb{E}[\xi_1^2]$有限，因此@thm:ppp-campbell的第1、2部分适用。
:::

对于速率$2$、时间$t = 10$和均值为$1$的指数索赔，均值为$20$，方差为$2 \cdot 10 \cdot 2 = 40$。Go 函数`Compound`在$10^5$次、随机种子为$4$的运行中给出$19.991$和$39.762$。

## 初识莱维过程

::: definition def:ppp-levy (莱维过程)
若满足以下条件，则实值过程$(X_t)_{t \ge 0}$称为**莱维过程**：

1. $X_0 = 0$几乎必然成立；
2. 对任意$0 \le t_0 < t_1 < \cdots < t_k$，增量$X_{t_1} - X_{t_0}, \ldots, X_{t_k} - X_{t_{k-1}}$相互独立；
3. 对任意$s < t$，$X_t - X_s$服从$X_{t-s}$的分布；
4. 对几乎每个$\omega$，路径$t \mapsto X_t(\omega)$右连续，且左极限存在。
:::

::: lean def:ppp-levy
:::

直线$X_t = bt$、布朗运动（@def:brown-brownian）以及每个复合泊松过程都是莱维过程，相互独立的莱维过程之和也是莱维过程。

::: example ex:ppp-gamma (无穷多个微小跳跃)
设$\hat N$是$[0, \infty) \times (0, \infty)$上的泊松点过程，强度为$dx \otimes y^{-1} e^{-y} \, dy$，其点记为$(T_i, Y_i)$。令$X_t = \sum_{i : T_i \le t} Y_i$。积分$\int_0^\infty \min(y, 1) \, y^{-1} e^{-y} \, dy$至多为$1$，所以由@thm:ppp-campbell，对所有$t$，几乎必然有$X_t < \infty$。该路径单调递增，并且右连续，这由和的控制收敛定理得到。由@prop:ppp-compound中的论证，增量相互独立且平稳。所以$(X_t)$是莱维过程。

在$(s, t]$中大小不超过$1$的跳跃数服从$\operatorname{Poisson}\big((t - s) \int_0^1 y^{-1} e^{-y} \, dy\big) = \operatorname{Poisson}(\infty)$。所以每个区间内都有无穷多个跳跃。该过程是伽马过程：$X_t$服从$\operatorname{Gamma}(t, 1)$，且$X_1 \sim \operatorname{Exp}(1)$（@exr:ppp-gamma）。所以指数分布变量是无穷多个泊松跳跃之和。
:::

莱维过程只可能有漂移、布朗运动部分和跳跃这三类成分。跳跃是泊松过程的点；当小跳跃之和不是有限值时，需要修正。

::: proposition prop:ppp-levy-khintchine (Lévy-Khintchine 公式) {lean="none: the Lévy-Khintchine formula is not in Mathlib"}
设$(X_t)$是莱维过程。存在唯一的$b \in \mathbb{R}$、唯一的$\sigma^2 \ge 0$，以及一个$\mathbb{R}$上的测度$\nu$，满足$\nu(\{0\}) = 0$和$\int \min(y^2, 1) \, \nu(dy) < \infty$，使得对所有$t \ge 0$和实数$u$，成立$\mathbb{E}[e^{iuX_t}] = e^{t \psi(u)}$，其中
$$ \psi(u) = ibu - \frac{\sigma^2 u^2}{2} + \int \big(e^{iuy} - 1 - iuy \, \mathbf{1}\{\lvert y \rvert \le 1\}\big) \, \nu(dy) . $$ {#eq:ppp-levy-khintchine}
反之，每个这样的三元组$(b, \sigma^2, \nu)$都属于某个莱维过程。
:::

我们不证明这一点。Applebaum 给出了证明[@applebaum2009，第1章和第2章]。测度$\nu$称为莱维测度：$\nu(A)$是单位时间内大小落在$A$中的跳跃的平均个数。布朗运动的三元组是$(0, 1, 0)$。对复合泊松过程，有$\sigma^2 = 0$以及$\nu = \lambda \rho$（不含$0$处的质量），并且$b = \int_{\lvert y \rvert \le 1} y \, \nu(dy)$，所以含$b$的项与含示性函数的项相互抵消。

## 保险公司的破产

Lundberg 在1903年的论文中研究了保险公司的盈余[@lundberg1903]。保险公司初始资本为$u \ge 0$，以恒定速率$c > 0$收取保费。索赔$\xi_i > 0$在速率为$\lambda$的泊松过程的到达时刻发生。在时刻$t$的盈余为
$$ U_t = u + ct - \sum_{i=1}^{N_t} \xi_i , $$ {#eq:ppp-surplus}
这是从$u$开始的莱维过程。破产是指对某个$t$有$U_t < 0$这一事件。如果索赔的均值为$\mu$，保险公司每单位时间平均支付$\lambda \mu$，所以需要$c > \lambda \mu$。

::: proposition prop:ppp-ruin (破产与指数型索赔) {lean="none: the ruin bound needs the martingale of the compound process in continuous time, which is not in Lean yet"}
设索赔服从均值为$\mu$的指数分布，且$c > \lambda \mu$。破产概率为
$$ \mathbb{P}(U_t < 0 \text{ for some } t) = \frac{\lambda \mu}{c} \, e^{-Ru} , \qquad R = \frac{1}{\mu} - \frac{\lambda}{c} . $$ {#eq:ppp-ruin}
:::

::: proof
*步行过程*。在两次索赔之间，盈余增加，因此破产只能发生在索赔时刻。设$G_i$为泊松过程的指数间隔。在$n$次索赔之后，盈余为$u - S_n$，其中包含$S_n = \sum_{i=1}^{n} (\xi_i - c G_i)$和$S_0 = 0$。因此，破产事件为$\{\tau < \infty\}$，对$\tau = \min\{n : S_n > u\}$而言。由强定律（@prop:slaw-iid-truncation）可知，$S_n / n \to \mu - c/\lambda < 0$，所以$S_n \to -\infty$几乎必然成立。

*鞅。* 我们有$0 < R < 1/\mu$、$1 - R\mu = \lambda\mu/c$和$\lambda + cR = c/\mu$。对于均值为$\mu$、速率为$\lambda$的指数分布，
$$ \mathbb{E}[e^{R\xi_1}] = \frac{1}{1 - R\mu} = \frac{c}{\lambda \mu} , \qquad \mathbb{E}[e^{-RcG_1}] = \frac{\lambda}{\lambda + cR} = \frac{\lambda \mu}{c} . $$
乘积为$1$。所以$M_n = e^{R S_n}$是独立因子的乘积，每个因子的均值为$1$。它对于由$\xi_1, G_1, \ldots, \xi_n, G_n$生成的 σ-代数$\mathcal{F}_n$是鞅。

*停时。* 由@prop:mart-stopped，对每个$n$
$$ 1 = \mathbb{E}[M_{\tau \wedge n}] = \mathbb{E}[M_\tau \mathbf{1}\{\tau \le n\}] + \mathbb{E}[e^{R S_n} \mathbf{1}\{\tau > n\}] . $$
在$\{\tau > n\}$上我们有$S_n \le u$，因此最后一个被积函数至多为$e^{Ru}$，且由于$S_n \to -\infty$，它几乎必然趋于$0$。由控制收敛定理，最后一项趋于$0$，且$1 = \mathbb{E}[M_\tau \mathbf{1}\{\tau < \infty\}]$由单调收敛定理得出。

*过冲现象。* 在$\{\tau = k\}$中，声称$\xi_k$大于$a = u - S_{k-1} + cG_k \ge 0$。变量$a$和事件$\{\tau > k - 1\}$与$\xi_k$无关。指数律没有记忆性，因此在已知$\tau = k$的情况下，过冲$S_k - u = \xi_k - a$服从指数分布，其均值为$\mu$。所以
$$ \mathbb{E}[M_\tau \mathbf{1}\{\tau = k\}] = e^{Ru} \, \mathbb{E}[e^{R\xi_1}] \, \mathbb{P}(\tau = k) = e^{Ru} \frac{c}{\lambda \mu} \, \mathbb{P}(\tau = k) . $$
对$k \ge 1$求和：$1 = e^{Ru} \frac{c}{\lambda\mu} \mathbb{P}(\tau < \infty)$。
:::

::: example ex:ppp-ruin (需要多少资本？)
设索赔平均每月发生一次，金额的均值为$1$百万，保费为$c = 1.25$。则$R = 0.2$。初始资本为零的保险公司破产概率为$0.8$；初始资本为$u = 5$时，破产概率为$0.8 \, e^{-1} = 0.2943$；初始资本为$u = 10$时，为$0.1083$。Go 函数`Ruined`模拟$10^5$家保险公司，每家最多$500$次索赔，随机种子为$5$。它得到破产比例$0.7997$、$0.2933$和$0.1089$。要使破产概率不超过$1$%，保险公司需要$u \ge 5 \ln 80 \approx 21.9$。图@fig:ppp-compound展示了一家保险公司。
:::

::: figure fig:ppp-compound {fig=p4-ppp-compound width=1.0 panels=2}
一个模拟的保险公司，具有$\lambda = 1$，均值为$1$的指数型理赔，以及$c = 1.25$和$u = 5$，来自numpy种子$8$。（a）理赔总额，即复合泊松过程，其均值为$t$，以虚线表示。（b）盈余$U_t$，在理赔之间以斜率$1.25$增长。
:::

::: check chk:ppp-levy
1. 证明：两个独立的复合泊松过程（速率分别为$\lambda_1, \lambda_2$，跳跃分布为$\rho_1, \rho_2$）之和的特征函数，等于某个复合泊松过程的特征函数；并求出该过程的速率和跳跃分布。
2. 求$X_t = 3t + 2B_t$的三元组@prop:ppp-levy-khintchine，其中$(B_t)$是布朗运动。
3. 当$c \le \lambda \mu$时，破产的概率是多少？用强定律处理$c < \lambda \mu$。
:::
