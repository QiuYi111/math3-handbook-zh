---
title: 游程
---

从$x$出发的常返链会一次又一次回到$x$。这些返回把路径切成若干段，每一段从$x$开始，到下一次访问$x$的前一步结束。由强马尔可夫性，每一段都忘掉它之前的所有段。因此各段相互独立且同分布，关于独立变量之和的极限定理便可用于它们。这就是本章的工具。第7章研究更新过程时还会再用到它。

::: definition def:cmc-excursion (链的游程)
设$x$是链在$S$上的一个常返状态，设$0 = \tau_x^{(0)} < \tau_x^{(1)} < \cdots$是在$\mathbb{P}_x$下访问$x$的时刻（@def:cmc-return-time）。对$k \ge 1$，链从$x$出发的第$k$次**游程**是有限序列
$$ E_k = \big(X_{\tau_x^{(k-1)}}, X_{\tau_x^{(k-1)} + 1}, \ldots, X_{\tau_x^{(k)} - 1}\big) , $$ {#eq:cmc-excursion}
且$L_k = \tau_x^{(k)} - \tau_x^{(k-1)}$为其长度。
:::

::: lean def:cmc-excursion
:::

每次游走从$x$出发，并且不再次访问$x$。它取值于有限状态序列的集合$W$，该集合是可数的。因此，每个$E_k$都是可数集合中的一个随机元素，其分布是一组概率。由于$x$是常返的，所有时刻$\tau_x^{(k)}$以概率$1$（@prop:markov-returns-geometric）为有限，因此所有的游走都定义良好。@fig:cmc-excursions将反射行走的路径分割为其从$0$出发的游走。

::: figure fig:cmc-excursions {fig=p4-cmc-excursions width=1.0 panels=2}
反射游走，取$p = 0.4$，从$0$出发，numpy 随机种子为$3$。(a) 前$120$步，从$0$出发的游程依次用阴影标出。长度为$1$的游程是从$0$到$0$的一步。(b) 一条路径前$20\,000$次游程长度的频率（柱）与长度的分布（点）。二者之差至多为$0.01$。
:::

::: proposition prop:cmc-excursions-iid (游程是独立同分布的。) {lean="none: the proof needs the strong Markov property for chains, which Mathlib does not have"}
设$x$为一个常返状态。在$\mathbb{P}_x$下，从$x$出发的游走$E_1, E_2, \ldots$相互独立，且都服从$E_1$的分布。特别地，长度$L_1, L_2, \ldots$是相互独立同分布的，其分布为$\tau_x^+$。
:::

::: proof
记$T_k = \tau_x^{(k)}$。每个$T_k$都是停时，因为$\{T_k = n\}$由$x$在$X_1, \ldots, X_n$中被访问的次数决定。固定$k \ge 1$和$W$中的有限序列$w_1, \ldots, w_{k+1}$。游程$E_1, \ldots, E_k$是$X_0, \ldots, X_{T_k}$的函数，因此事件$A = \{E_1 = w_1, \ldots, E_k = w_k\}$属于$\mathcal{F}_{T_k}$。游程$E_{k+1}$是路径$X \circ \theta_{T_k}$的第一个游程，即$E_{k+1} = E_1 \circ \theta_{T_k}$。在$\{T_k < \infty\}$上，有$X_{T_k} = x$。对@thm:mkv-strong-markov取$F = \mathbf{1}_{\{E_1 = w_{k+1}\}}$应用强马尔可夫性，得到
$$ \mathbb{P}_x(A \cap \{E_{k+1} = w_{k+1}\}) = \mathbb{P}_x(A) \, \mathbb{P}_x(E_1 = w_{k+1}) , $$
因为几乎必然有$T_k < \infty$。对$k$归纳，
$$ \mathbb{P}_x(E_1 = w_1, \ldots, E_k = w_k) = \prod_{j=1}^{k} \mathbb{P}_x(E_1 = w_j) $$
对所有$k$和所有$w_j$成立。这就是$E_1, \ldots, E_k$的独立性，且它们都服从$E_1$的分布。长度$L_k$是$E_k$的函数，且$L_1 = \tau_x^+$。
:::

::: example ex:cmc-rain-excursions (从下雨日开始出发的游程)
在雨链@eq:cmc-rain-chain中，从湿润状态出发的一次游走长度为$1$，其概率为该状态持续湿润的$1 - b$。否则，它由一天湿润后接一段干燥期组成，后者的长度服从几何分布，均值为$1/a$。所以
$$ m_{\text{wet}} = \mathbb{E}_{\text{wet}}[\tau_{\text{wet}}^+] = (1 - b) + b \Big(1 + \frac1a\Big) = 1 + \frac{b}{a} = \frac{1343}{269} \approx 4.993 . $$
根据@eq:cmc-rain-wet，这是$1/\pi(1)$。该记录在同一个冬季中有$506$对连续潮湿日。其中$265$对的时间间隔为$1$天，占比为$0.524$，而$1 - b = 0.5$。平均间隔为$4.42$天。和@ex:cmc-rain-spells中的干旱期一样，跨越冬季末尾的间隔会被遗漏，而这些正是较长的间隔。
:::

对于反射游走@eq:cmc-reflected-walk，从$0$出发的游走长度为$1$，其概率为游走停留在$0$且持续停留的概率$1 - p$。否则，它会走向$1$，此时游走长度为$1$加上从$1$下降到$0$所需的时间。对于$p < \frac12$，该时间的均值为$1/(1 - 2p)$，这是根据 Wald 恒等式（@thm:mart-wald）应用于$\mathbb{Z}$上步长为$\pm 1$的游走得到的。Wald 恒等式要求该时间具有有限均值，而@exr:cmc-descent证明了这一点。所以
$$ m_0 = (1 - p) + p \Big(1 + \frac{1}{1 - 2p}\Big) = \frac{1 - p}{1 - 2p} , $$ {#eq:cmc-reflected-m0}
当$p = 0.4$时，这就是$3$。

::: pitfall pit:cmc-first-excursion (从另一个状态出发路径的第一段)
设链是不可约且常返的。在分布$\mathbb{P}_\mu$下，其中$\mu \ne \delta_x$，首次访问$x$之前的路径不是从$x$出发的游走，其分布也不同于$E_1$的分布。由在时刻$\tau_x$处的强马尔可夫性质，首次访问之后的各段是从$x$出发的独立同分布游走，并且与第一段相互独立。对各段应用极限定理时，必须将第一段单独处理。在@thm:cmc-ergodic的证明中，其长度是有限的，因此不会改变平均值的极限。
:::

@prop:cmc-excursions-iid的首次使用是计数访问次数。令$V_x(n) = \sum_{k=0}^{n-1} \mathbf{1}_{\{X_k = x\}}$表示在时间$n$之前访问$x$的次数。在$\mathbb{P}_x$下，时刻$\tau_x^{(k)} = L_1 + \cdots + L_k$是独立同分布的长度之和，其均值为$m_x$，这些长度在$[1, \infty]$中取值。根据有限均值独立同分布变量的强大数定律（@prop:slaw-iid-truncation），或当$m_x = \infty$时根据@prop:slaw-infinite-mean，有$\tau_x^{(k)} / k \to m_x$几乎必然成立。在时间$n$之前的访问发生在时刻$\tau_x^{(k)} < n$，因此$\tau_x^{(V_x(n) - 1)} < n \le \tau_x^{(V_x(n))}$。除以$V_x(n)$，它趋于无穷，再令$n \to \infty$。则
$$ \frac{V_x(n)}{n} \to \frac{1}{m_x} \quad \mathbb{P}_x\text{-almost surely} , $$ {#eq:cmc-visit-fraction}
有$1/\infty = 0$。因此，一个常返状态被访问的时间比例为正，当且仅当它的平均返回时间是有限的。

::: check chk:cmc-excursions
1. 对于雨链，求从干燥状态出发的一次游走长度的分布，并验证其均值为$1/\pi(0) = 1343/1074$。
2. 雨链干期长度的序列是独立同分布的吗？这些干期属于哪些游走路径？
3. 为什么@prop:cmc-excursions-iid的证明需要$x$是常返的？
:::
