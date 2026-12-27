---
title: 长时间运行、可逆性与 PageRank
---

收敛定理针对的是单个时刻$n$。一条长路径也携带信息：它在一个状态中停留的时间比例。本节说明，这个比例趋于平稳概率。然后给出一种快速求许多链的平稳分布的方法，最后介绍用来给网页排序的链。

## 遍历定理

::: theorem thm:markov-ergodic (马尔可夫链的遍历定理) {lean="none: this library has only the convergence of the means for an aperiodic chain, not the convergence with probability 1"}
设$(X_n)$是有限集$S$上的不可约链，平稳分布为$\pi$，初始分布任意。对每个函数$f : S \to \mathbb{R}$，以概率 1，
$$ \frac1n \sum_{t=0}^{n-1} f(X_t) \to \sum_{i \in S} \pi(i) f(i) \qquad (n \to \infty) . $$ {#eq:markov-ergodic}
特别地，满足$X_t = i$的时刻$t < n$所占的比例趋于$\pi(i) = \frac{1}{\mathbb{E}_i[T_i]}$。
:::

::: proof (证明梗概)
先取$f$为状态$k$的指示函数；一般的$f$是这类函数的组合。设$\tau_1 < \tau_2 < \cdots$是访问$k$的时刻。由有限不可约链是常返的，它们以概率 1 是有限的。在每次访问时由@prop:markov-restart，从$k$出发的游程长度$\tau_{r+1} - \tau_r$相互独立，且每个都服从$\mathbb{P}_k$下的$T_k$的分布；@exr:markov-excursions证明了这一点。由@lem:markov-geometric-tail，其均值$\mathbb{E}_k[T_k]$有限。由强大数定律（@thm:strong-law），以概率 1 有$\frac{\tau_r}{r} \to \mathbb{E}_k[T_k]$。设$V_n$是时刻$n$之前访问$k$的次数，于是$\tau_{V_n} < n \le \tau_{V_n + 1}$。两边除以$V_n$，它趋于$\infty$：
$$ \frac{\tau_{V_n}}{V_n} < \frac{n}{V_n} \le \frac{\tau_{V_n + 1}}{V_n + 1} \cdot \frac{V_n + 1}{V_n} . $$
两边都趋于$\mathbb{E}_k[T_k]$，所以由@eq:markov-kac得$\frac{V_n}{n} \to \frac{1}{\mathbb{E}_k[T_k]} = \pi(k)$。
:::

这个定理需要不可约性，但不需要非周期性。厄伦费斯特链长期来看在状态 1 中停留的时间比例是$\frac38$，尽管$X_n$的分布不收敛。这个定理是相依序列的大数定律，也正是马尔可夫在 1906 年想要的结果。

测试`TestOccupationMatchesStationary`让天气链运行$10^6$天。晴天、阴天和雨天的天数比例分别为$0.4562$、$0.2823$和$0.2614$，而$0.4565$、$0.2826$和$0.2609$是对应的平稳概率。这就是把$\pi$称为天气的长期分布的原因。

第 11 章的中心极限定理也有马尔可夫链的版本。对有限不可约链，误差$\frac1n \sum_{t<n} f(X_t) - \sum_i \pi(i) f(i)$乘以$\sqrt n$依分布收敛到正态分布。它的方差不是$\pi$下$f$的方差：它还包含所有滞后$s$$f(X_t)$与$f(X_{t+s})$之间的相关性。我们只陈述，不证明；注释中给出了参考文献。

遍历定理是马尔可夫链蒙特卡洛方法的基础。要计算大集合$S$上的均值$\sum_i \pi(i) f(i)$，可以构造一条平稳分布为$\pi$的链，运行它，并取路径上$f$的平均值。第 13 章将构造这样的链。

## 可逆链

解$\pi P = \pi$意味着对每个状态解一个方程。许多链满足一个更强的条件，对每对状态有一个方程，而这些方程通常容易求解。

::: definition def:reversible-chain (可逆链)
若分布$\pi$满足关于$P$的**细致平衡**方程，即
$$ \pi(i) \, P(i, j) = \pi(j) \, P(j, i) \quad \text{for all states } i, j . $$ {#eq:markov-detailed-balance}
如果一条链有一个分布$\pi$满足@eq:markov-detailed-balance，就称这条链是**可逆的**。
:::

::: lean def:reversible-chain
:::

::: proposition prop:detailed-balance-stationary (细致平衡给出平稳分布)
如果$\pi$对$P$满足细致平衡，则$\pi$是平稳分布。此外，从$\pi$出发的链正向和反向看起来一样：对每个$n$，路径$(X_n, X_{n-1}, \dots, X_0)$与$(X_0, X_1, \dots, X_n)$的分布相同。
:::

::: proof
将@eq:markov-detailed-balance加到$i$上：$\sum_i \pi(i) P(i, j) = \pi(j) \sum_i P(j, i) = \pi(j)$，因为$j$行的和为1。对于第二个论断，由@eq:markov-path及逐项应用细致平衡可得。
$$ \pi(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i_n) = P(i_1, i_0) \, \pi(i_1) P(i_1, i_2) \cdots P(i_{n-1}, i_n) = \cdots = \pi(i_n) P(i_n, i_{n-1}) \cdots P(i_1, i_0) . $$
左边是路径 $X_0, \dots, X_n$ 为 $i_0, \dots, i_n$ 的概率，右边是其为反向路径 $i_n, \dots, i_0$ 的概率。
:::

::: lean prop:detailed-balance-stationary
:::

用文字说，@eq:markov-detailed-balance表示在平稳状态下，对每一对状态，从$i$到$j$的流等于从$j$到$i$的流。厄伦费斯特链是可逆的：$\binom{M}{k} 2^{-M} \frac{M - k}{M} = \binom{M}{k+1} 2^{-M} \frac{k + 1}{M}$，这就是@ex:markov-ehrenfest-stationary中的第二个恒等式。只会在相邻整数之间移动的链，比如赌徒破产链，都具有这种形式。

天气链不可逆。其平稳分布具有如下流动
$$ \pi(0) P(0, 1) = \tfrac{21}{46} \cdot 0.2 = \tfrac{4.2}{46} , \qquad \pi(1) P(1, 0) = \tfrac{13}{46} \cdot 0.3 = \tfrac{3.9}{46} . $$
晴天转为阴天的天数多于阴天转为晴天的天数。阴天到雨天、雨天到晴天的流量也各超过反向流量，超出量同为$\frac{0.3}{46}$。所以天气有净循环：晴 → 阴 → 雨 → 晴。把平稳天气的录像倒放，看起来会和正放不同。

## 图上的随机游走

::: example ex:markov-graph-walk (图上随机游走的平稳分布)
设$G$是边集为$E$的有限连通图，游走从$u$均匀随机地移到一个邻点。令
$$ \pi(u) = \frac{\deg u}{2 |E|} . $$
这是一个分布，因为由握手引理（@thm:handshake），各度数之和为$2|E|$。对每条边$uv$，$\pi(u) P(u, v) = \frac{\deg u}{2|E|} \cdot \frac{1}{\deg u} = \frac{1}{2|E|}$，它对$u$和$v$是对称的。对不是边的一对顶点，@eq:markov-detailed-balance两边都是 0。所以游走是可逆的，由@prop:detailed-balance-stationary，$\pi$是它的平稳分布。游走是不可约的，所以$\pi$是唯一的平稳分布，游走在$u$停留的时间比例是$\frac{\deg u}{2|E|}$。@fig:random-walk-graph展示了一个 6 个顶点、8 条边的图，各点度数为$2, 2, 4, 3, 3, 2$。经过$10^5$步，每个停留时间比例与$\frac{\deg u}{16}$的差距都在$0.005$以内。
:::

::: figure fig:random-walk-graph {fig=p1-random-walk-graph width=1}
(a) 一个有 6 个顶点和 8 条边的图；每个顶点标出它的度数。(b) 随机游走在$10^5$步内停留在每个顶点的时间比例（柱），对照平稳分布$\frac{\deg u}{16}$（虚线）。度数为 4 的顶点所占份额最大，为$\frac{4}{16} = 0.25$。
:::

这个定律只取决于各顶点的度，与图的形状无关。有了@eq:markov-kac，不用计算就能得到返回时间。骑士在空棋盘上移动，每一步在它的合法走法中等概率选一格。骑士图的顶点有64个、边有168条，角落棋格的度为2。因此，从角落出发的骑士平均$\frac{2 \cdot 168}{2} = 168$步回到该角落。

## PageRank 算法

1998年，谢尔盖·布林和拉里·佩奇用马尔可夫链给网页排了序 [@brin1998]。一个随机浏览者打开一个页面后，等概率地点击其中一个链接。如果浏览者经常停留在某个页面上，也就是该页的平稳概率大，那么这个页面就重要。这样做有两个问题：没有链接的页面会把浏览者困住；而且整个网络不是不可约的。布林和佩奇用“跳跃”同时解决了这两个问题：每一步，以概率 $d$ 沿链接前进，以概率 $1 - d$ 跳到从全部 $m$ 个页面中等概率选出的一个页面。读到没有链接的页面时，她会被送到一个均匀随机的页面。该矩阵为
$$ G(i, j) = \frac{1 - d}{m} + d \, \frac{\mathbb{1}[i \text{ links to } j]}{\text{number of links on } i} $$
其中，$i$是有链接的页面，$G(i, j) = \frac1m$是无链接的页面。当$d < 1$时，$G$的每个元素都为正，所以该链不可约且非周期。由@thm:stationary-exists-unique可知，它只有一个平稳分布，即PageRank；由@thm:markov-convergence可知，幂迭代@alg:power-iteration从任意起点出发都能求出它，误差至多为$C d^n$（@exr:markov-pagerank-rate）。布林和佩奇使用了$d = 0.85$。函数`Google`用来构建该矩阵。

::: example ex:markov-pagerank (六页的网络)
给这六个页面编号为$0, \dots, 5$。第0页链接到第1页和第2页，第1页链接到第2页，第2页链接到第0页，第3页链接到第0、2、4页，第4页链接到第3页和第5页，第5页没有任何链接。取$d = 0.85$时，幂迭代在52步后因达到容差$10^{-12}$而停止，PageRank为
$$ (0.3347, \ 0.1747, \ 0.3381, \ 0.0526, \ 0.0473, \ 0.0526) . $$
第0、1和2页仅相互链接，因此浏览者会在她跳转之前始终停留在这些页面中；它们占据了约$85\%$的排名。第2页排名首位：它收到了三个页面的链接。测试`TestPageRank`运行$10^6$步时，随机浏览者在其时间中分别花费$0.3347$、$0.1753$、$0.3382$、$0.0525$、$0.0472$、$0.0521$的比例，正如遍历定理所述。
:::

::: pitfall pit:markov-detailed-balance-not-needed
细致平衡足以保证平稳分布，但不是必要条件。天气链具有平稳分布，但其不满足细致平衡。要寻找$\pi$时，先尝试细致平衡，因为这比较简单。若其方程无解，则返回$\pi P = \pi$。
:::

::: check chk:markov-ergodic
1. 一个随机游走在有7个顶点的环图上移动。它在每个顶点上停留的时间比例是多少？回到一个顶点的平均时间是多少？
2. 证明@ex:markov-three中的链不可逆。提示：看从3到1的箭头。
3. 一个车在空棋盘上移动，每一步在其14个合法落点中等概率选一个。回到角落的平均返回时间是多少？
:::
