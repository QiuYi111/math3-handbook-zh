---
title: 收敛到平衡
---

遍历定理讨论的是一条路径上平均值的性质。收敛定理讨论的是在一个很大的时刻，$X_n$的分布规律。P1通过耦合（@thm:markov-convergence）证明有限链的情形。同样的耦合适用于可数集。新的要点是，耦合的两个过程必须相遇，而在无限集上这需要正重现性。

## 乘积链

::: lemma lem:cmc-product-chain (乘积链) {lean="none: the proof needs that the return times of an aperiodic state contain all large times, a long number theory argument that is not in Lean yet"}
设$P$在$S$上不可约且非周期，令
$$ \tilde P\big((x, y), (x', y')\big) = P(x, x') \, P(y, y') $$
在$S \times S$上。则$\tilde P$不可约且非周期。若$\pi$是$P$的平稳分布，则$\pi \otimes \pi$（其中$(\pi \otimes \pi)(x, y) = \pi(x) \pi(y)$）是$\tilde P$的平稳分布。
:::

::: proof
固定 $x$、$x'$、$y$ 和 $y'$。集合 $\{n \ge 1 : P^n(x', x') > 0\}$ 对加法封闭，且其最大公约数为 $1$。由 @lem:markov-aperiodic-power 知，它包含所有 $n \ge n_0$，其中 $n_0$ 为某整数。选取 $r$ 满足 $P^r(x, x') > 0$。则 $P^{r+n}(x, x') \ge P^r(x, x') P^n(x', x') > 0$ 对于所有 $n \ge n_0$ 成立。因此 $P^m(x, x') > 0$ 对所有足够大的 $m$ 成立，同样地，$P^m(y, y') > 0$ 对所有足够大的 $m$ 成立。由于 $\tilde P^m((x, y), (x', y')) = P^m(x, x') P^m(y, y')$，这对所有足够大的 $m$ 均为正。所以 $\tilde P$ 是不可约的，其返回时间包含所有足够大的 $m$，因此是非周期的。最后
$$ \sum_{x, y} \pi(x) \pi(y) P(x, x') P(y, y') = \pi(x') \pi(y') . $$
:::

在$\tilde P$下，两个坐标都是独立的链，转移矩阵为$P$。若没有非周期性，该引理不成立。对于在偶数长度环上每次走$\pm 1$的随机游走，从奇数距离出发的两个副本始终保持奇数距离，永远不会相遇。

## 收敛定理

::: theorem thm:cmc-convergence (收敛到平衡) {lean="none: the convergence theorem needs recurrence theory and coupling for chains, which Mathlib does not have"}
设$P$不可约、非周期且是正重现的，其平稳分布为$\pi$。则对任意初始分布$\mu$，
$$ d_{TV}(\mu P^n, \pi) \to 0 \quad \text{as } n \to \infty . $$ {#eq:cmc-convergence}
特别是对所有$P^n(x, y) \to \pi(y)$成立$x, y \in S$。
:::

::: proof
设$(X_n, Y_n)$是由@lem:cmc-product-chain的矩阵$\tilde P$和初始分布$\mu \otimes \pi$确定的链。则$X$是由$\mu$的矩阵$P$确定的链，$Y$是由$\pi$的矩阵$P$确定的链，所以对每个$n$，$Y_n$服从分布$\pi$。由该引理，$\tilde P$不可约且有平稳分布，因此由@thm:cmc-positive-recurrence它正重现。设$T$是第一次满足$X_n = Y_n$的时刻$n$。它不超过对某个固定的$b$，过程到达状态$(b, b)$的首达时间；由@prop:cmc-recurrent-closed，这个首达时间几乎必然有限。因此$T < \infty$几乎必然成立。

令$Z_n = X_n$对$n < T$成立，且$Z_n = Y_n$对$n \ge T$成立。由这对过程在$T$时刻（@thm:mkv-strong-markov）的强马尔可夫性，在给定$\mathcal{F}_T$时，过程$(X_{T+k})_{k \ge 0}$和$(Y_{T+k})_{k \ge 0}$都是同一个状态$X_T = Y_T$出发、转移矩阵为$P$的链。因此，在时刻$T$从$X$切换到$Y$不改变分布，且$Z$是从$\mu$出发、转移矩阵为$P$的链。特别地，$Z_n$服从分布$\mu P^n$。由于在$\{T \le n\}$上$Z_n = Y_n$成立，耦合不等式（@lem:coupling-inequality）给出
$$ d_{TV}(\mu P^n, \pi) \le \mathbb{P}(Z_n \ne Y_n) \le \mathbb{P}(T > n) \to 0 . $$
取$\mu = \delta_x$，则$|P^n(x, y) - \pi(y)| \le d_{TV}(\delta_x P^n, \pi)$。
:::

这是P1的证明多出的一步：在有限集上，配对会相遇，因为乘积链是有限的；这里配对会相遇，是因为乘积链是正重现的。这种耦合通常归功于Doeblin [@doeblin1938]。反射随机游走的例子在@fig:cmc-coupling中。该定理没有给出速率。在有限集上，P1得到了速率$C \alpha^n$。在可数集上，速率取决于$T$的尾部，本书第4章会研究它。

::: figure fig:cmc-coupling {fig=p4-cmc-coupling width=1.0}
将反射行走的证明与$p = 0.4$耦合，从 numpy 随机种子$4$开始。复制$X$从$0$出发，复制$Y$从$8$出发。它们独立移动，直到首次相遇，时间为$T = 33$，状态为$1$。在$T$之后，路径$Z$遵循$Y$，此处路径以$X$移动。
:::

对于不是正重现的链，@thm:cmc-positive-recurrence证明中的瞬态情形给出$P^n(x, y) \to 0$。同样的极限对零常返链也成立。我们这里不证明，可参见[@norris1997, 定理1.8.5]。因为两个零常返链的乘积链可能是瞬态的（@exr:cmc-product-walks），@thm:cmc-convergence的证明不适用。@prop:cmc-null-fraction给出一个较弱的结论：当$k < n$时，$P^k(x, y)$的平均值趋于$0$。

::: example ex:cmc-rain-forecast (今天的天气能影响多久以后的天气？)
对于雨链，P1对每个两状态链都以闭式形式求出了$P^n$。取$\lambda = 1 - a - b \approx 0.3748$，
$$ P^n(x, 1) = \pi(1) + \lambda^n \big(\mathbf{1}_{\{x = 1\}} - \pi(1)\big) . $$
因此，在下雨日后三天，下雨的概率是$P^3(1, 1) \approx 0.2424$；在干燥日后三天，下雨的概率是$P^3(0, 1) \approx 0.1898$。七天后，这两个概率分别是$0.2011$和$0.2001$，两概率之差为$\lambda^7 \approx 0.00104$。对一周后的天气，除了长期比例$\pi(1) \approx 0.2003$，今天的天气几乎说明不了什么。这里$d_{TV}(\delta_x P^n, \pi) = |P^n(x, 1) - \pi(1)|$，它随$\lambda^n$增大而减小。
:::

## 周期链

周期链本身不收敛，但沿周期倍数的时刻趋于收敛。P1证明了不可约链的所有状态周期相同（@prop:markov-period-class）。

::: proposition prop:cmc-cyclic (循环类) {lean="none: the proof rests on the convergence to equilibrium for Markov chains, which is not in Lean yet"}
设$P$不可约，周期为$d$。则$S$是集合$C_0, \ldots, C_{d-1}$的不相交并集，满足：当$P(y, z) > 0$时，只有$y \in C_r$且$z \in C_{r+1}$才可能成立，其中$r$为某个数，且$C_d = C_0$。若$P$是正重现的，平稳分布为$\pi$，则对每个$r$，$\pi(C_r) = 1/d$；且对$y \in C_r$和$z \in C_s$，
$$ P^{nd + j}(y, z) \to d \, \pi(z) \quad \text{as } n \to \infty , $$ {#eq:cmc-cyclic}
其中$j \in \{0, \ldots, d - 1\}$，而$j \equiv s - r$模$d$。对于时间模$d$的其余余数，$P^n(y, z) = 0$。
:::

::: proof
固定状态$x$，令$C_r$为所有满足$P^n(x, y) > 0$的状态$y$的集合，其中$n \equiv r$模$d$。由不可约性，每个$y$都属于某个$C_r$。令$P^n(x, y) > 0$和$P^{n'}(x, y) > 0$，并选取$m$使$P^m(y, x) > 0$成立。则$n + m$和$n' + m$都是返回$x$的时间，因此$d$同时整除二者，且$n \equiv n'$模$d$。所以集合$C_r$两两不相交。若$y \in C_r$且$P(y, z) > 0$，则$z \in C_{r+1}$。因此从$C_r$出发、长度为$\ell$的路径最终到达$C_{r + \ell}$，这证明了最后一点。

在$C_r$上，矩阵$P^d$是转移矩阵，因为$P^d(y, \cdot)$落在$C_r$上（对$y \in C_r$）。它在$C_r$上不可约，因为从$y \in C_r$到$z \in C_r$的$P$路径，其长度是$d$的倍数。它回到$y$的时间，是$P$回到自身的时间除以$d$，这些时间的最大公约数为$1$。所以$P^d$在$C_r$上是非周期的。对于$z \in C_{r+1}$，只有$C_r$中的状态能一步到达$z$，因此将$\pi(z) = \sum_y \pi(y) P(y, z)$对$z \in C_{r+1}$求和得到$\pi(C_{r+1}) = \pi(C_r)$。所以$\pi(C_r) = 1/d$。同理，$\pi P^d = \pi$限制在$C_r$上，$d \, \pi$是$P^d$在$C_r$上的平稳分布。由@thm:cmc-positive-recurrence和@thm:cmc-convergence，对$w, z \in C_s$有$P^{nd}(w, z) \to d \, \pi(z)$。对于$y \in C_r$，
$$ P^{nd + j}(y, z) = \sum_{w \in C_s} P^j(y, w) \, P^{nd}(w, z) \to d \, \pi(z) , $$
由控制收敛定理，因为$\sum_{w \in C_s} P^j(y, w) = 1$。
:::

我们把集合$C_r$叫做该链的循环类。@fig:cmc-cyclic画出了一个在$\{0, \ldots, 5\}$上周期为$3$的链，其中$C_0 = \{0, 1\}$、$C_1 = \{2, 3\}$和$C_2 = \{4, 5\}$。它的一步转移为$P(0, 2) = P(0, 3) = \frac12$、$P(1, 2) = 1$、$P(2, 4) = \frac13$、$P(2, 5) = \frac23$、$P(3, 4) = 1$、$P(4, 0) = P(4, 1) = \frac12$和$P(5, 0) = 1$。其平稳分布为$\pi = \frac{1}{42}(10, 4, 9, 5, 8, 6)$，所以每个类的总概率为$\frac{14}{42} = \frac13$。数值$P^{3n}(0, 0)$趋于$3 \pi(0) = \frac57$，平均值趋于$\pi(0) = \frac{5}{21}$，正如@eq:cmc-cesaro所说。

::: figure fig:cmc-cyclic {fig=p4-cmc-cyclic width=1.0 panels=2}
一个周期为$3$的链。（a）它的图：每一步从$C_r$走到$C_{r+1}$，其中$C_3 = C_0$。（b）（虚线）$n \le 36$（圆点）时的数值$P^n(0, 0)$：若$3$不整除$n$，则值为$0$；在$3$的倍数处，它们趋于$3 \pi(0) = \frac57$。它们的滑动平均值（曲线）趋于$\pi(0) = \frac{5}{21}$（点线）。
:::

::: check chk:cmc-convergence
1. 对于雨链，满足$|P^n(0, 1) - \pi(1)| < 10^{-3}$的最小$n$是多少？
2. @thm:cmc-convergence的证明中，哪里用到了非周期性？哪里用到了正重现性？
3. 对于@fig:cmc-cyclic中的链，求$P^{3n+1}(0, 4)$和$P^{3n+2}(0, 4)$的极限。
:::
