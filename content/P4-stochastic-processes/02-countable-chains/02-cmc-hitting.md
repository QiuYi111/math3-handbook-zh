---
title: 首次到达时间与返回时间
---

本章中，$S$始终是可数集，$P$是$S$上的转移矩阵。P3 在路径空间$S^{\mathbb{N}}$上构造了标准链，其坐标为$X_n$，从$x$出发的链的分布为$\mathbb{P}_x$，平移为$\theta_n$（@def:mkv-canonical）。其存在性由 Ionescu Tulcea 定理给出（@thm:mkv-ionescu-tulcea）。@thm:kext-ionescu-tulcea对波兰状态空间再次证明了这一点，而带离散拓扑的可数集就是波兰空间。对于$S$上的分布$\mu$，我们记$\mathbb{P}_\mu = \sum_x \mu(x) \, \mathbb{P}_x$，$\mathcal{F}_n$是$X_0, \ldots, X_n$生成的$\sigma$-代数。

## 首次到达时间与返回时间

P1 对由转移概率给出的链（@def:hitting-probability）使用了集合的首次到达时间$H_A$和状态的返回时间$T_i$。在标准链上，这些时间是停时，强马尔可夫性质对它们成立。我们用字母$\tau$表示这些时间。

::: definition def:cmc-hitting-time (首次到达时间)
设$A \subseteq S$。集合$A$的**首次到达时间**是
$$ \tau_A = \inf\{n \ge 0 : X_n \in A\} , $$
其中$\inf \emptyset = \infty$。我们记$\tau_x = \tau_{\{x\}}$。
:::

::: lean def:cmc-hitting-time
:::

时间$\tau_A$是一个停时（@def:mart-stopping-time），因为$\{\tau_A \le n\} = \bigcup_{k \le n} \{X_k \in A\}$属于$\mathcal{F}_n$。P1 的首次到达概率是$h_x = \mathbb{P}_x(\tau_A < \infty)$。

::: definition def:cmc-return-time (返回时间)
设$x \in S$。回到$x$的**首次返回时间**是
$$ \tau_x^+ = \inf\{n \ge 1 : X_n = x\} , $$
而$m_x = \mathbb{E}_x[\tau_x^+]$是$[1, \infty]$中的数，称为回到$x$的平均返回时间。设对$k \ge 1$，$\tau_x^{(0)} = 0$和$\tau_x^{(k)} = \inf\{n > \tau_x^{(k-1)} : X_n = x\}$。
:::

::: lean def:cmc-return-time
:::

$\tau_x$与$\tau_x^+$的唯一区别是时间$0$。在$\mathbb{P}_x$下，$\tau_x = 0$，而$\tau_x^+ = 1 + \tau_x \circ \theta_1$是开始后第一次回到该状态的时间。因此$\tau_x^{(1)} = \tau_x^+$，且$\tau_x^{(k)}$是时刻$0$之后第$k$次回到$x$的时间。每个$\tau_x^{(k)}$都是停时，且$\tau_x^{(k)} = \tau_x^{(k-1)} + \tau_x^+ \circ \theta_{\tau_x^{(k-1)}}$在$\{\tau_x^{(k-1)} < \infty\}$上成立。P3 用$T_y$表示$\tau_y^+$，用$T_y^{(k)}$表示$\tau_y^{(k)}$。

在这种记号下，状态$x$是常返的当且仅当$\mathbb{P}_x(\tau_x^+ < \infty) = 1$（@def:recurrent-state）。强马尔可夫性质（@thm:mkv-strong-markov）表明，对于停时$T$和路径上的有界可测函数$F$，
$$ \mathbb{E}_\mu\big[F \circ \theta_T \, \mathbf{1}_{\{T < \infty\}} \,\big|\, \mathcal{F}_T\big] = \mathbb{E}_{X_T}[F] \, \mathbf{1}_{\{T < \infty\}} \quad \text{almost surely} . $$ {#eq:cmc-strong-markov}
取$T = \tau_x^{(k-1)}$和$F = \mathbf{1}_{\{\tau_x^+ < \infty\}}$，可得$\mathbb{P}_x(\tau_x^{(k)} < \infty) = \mathbb{P}_x(\tau_x^+ < \infty)^k$。这就是@prop:markov-returns-geometric：常返状态以概率$1$被访问无穷多次，暂态状态被访问有限次。

## 常返类是封闭的

P1 表明，常返性是互通类的性质（@prop:markov-recurrence-class）。在无限集上我们还需要：从常返状态出发的链不能离开它的类，并且会到达该类中的每个状态。

::: proposition prop:cmc-recurrent-closed (常返类是封闭的) {lean="none: Mathlib has no strong Markov property and no recurrence theory for Markov chains"}
设$x$是常返的，并设$\mathbb{P}_x(\tau_y < \infty) > 0$。则$\mathbb{P}_y(\tau_x < \infty) = 1$，$\mathbb{P}_x(\tau_y < \infty) = 1$，并且$y$是常返的。特别地，若$P$不可约且常返，则对每个初始分布$\mu$和每个状态$y$，都有$\mathbb{P}_\mu(\tau_y < \infty) = 1$。
:::

::: proof
当$y = x$时显然成立。设$y \ne x$。在$\mathbb{P}_x$下，所有时间$\tau_x^{(k)}$几乎必然有限。假设$\mathbb{P}_x(\tau_y < \tau_x^+) = 0$。在时刻$\tau_x^{(k)}$应用@eq:cmc-strong-markov，则两次访问$x$之间的每一段游程几乎必然都错过$y$，整条路径也如此。这与$\mathbb{P}_x(\tau_y < \infty) > 0$矛盾。所以$\mathbb{P}_x(\tau_y < \tau_x^+) > 0$。

在事件$\{\tau_y < \tau_x^+\}$上（它属于$\mathcal{F}_{\tau_y}$），若路径在$\tau_y$之后从未到达$x$，则路径不会回到$x$。在$\tau_y$处由@eq:cmc-strong-markov，其中$X_{\tau_y} = y$，
$$ 0 = \mathbb{P}_x(\tau_x^+ = \infty) \ge \mathbb{P}_x(\tau_y < \tau_x^+) \, \mathbb{P}_y(\tau_x = \infty) . $$
所以 $\mathbb{P}_y(\tau_x = \infty) = 0$。然后 $x$ 和 $y$ 相遇，因此它们属于同一类，且 $y$ 由 @prop:markov-recurrence-class 得到是常返的。将 $x$ 和 $y$ 的角色互换，得到 $\mathbb{P}_x(\tau_y < \infty) = 1$。若 $P$ 是不可约且常返的，则对所有 $x$ 和 $y$，有 $\mathbb{P}_x(\tau_y < \infty) = 1$，且 $\mathbb{P}_\mu(\tau_y < \infty) = \sum_x \mu(x) \mathbb{P}_x(\tau_y < \infty) = 1$。
:::

所以一个常返类$C$是闭的：如果$x \in C$且$P(x, y) > 0$，则$\mathbb{P}_x(\tau_y < \infty) > 0$，且$y \in C$。进入常返类的链会一直留在其中，并无限次访问其中的每个状态。非常返类也可以是闭的。在$\mathbb{Z}$上以概率$p \ne \frac12$向上走的随机游走是不可约的，所以它只有一个闭类，但它是非常返的（@exr:cmc-walk-transient）。在有限集上这种情况不会发生，因为有限的闭类一定是常返的。

在雨链@sec:cmc-opening中，两个状态都是常返的。从干燥日开始，等到下雨的时间服从几何分布：$\mathbb{P}_0(\tau_1 > n) = (1 - a)^n$。对于反射游走，答案取决于$p$。@sec:cmc-positive表明，当$p < \frac12$时它是正常返的，而@exr:cmc-reflected-walk处理$p \ge \frac12$的情形。接下来的几节研究常返状态的时刻$\tau_x^{(k)}$。

::: check chk:cmc-hitting
1. 证明$\tau_x^+$是一个停时，并且$\tau_x^+ = 1 + \tau_x \circ \theta_1$。
2. 对于雨链@eq:cmc-rain-chain，求$\mathbb{P}_1(\tau_0 > n)$和$\mathbb{E}_1[\tau_0]$。
3. 一条链在$\{0, 1, 2\}$上具有$P(0, 0) = P(0, 1) = \frac12$、$P(1, 2) = 1$和$P(2, 1) = 1$。哪些类是闭合的？哪些类是常返的？
:::
