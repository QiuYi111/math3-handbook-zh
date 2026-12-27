---
title: 连续局部鞅的括号
---

对于由$0 = t_0 < t_1 < \cdots < t_m$给出的划分$\pi$和过程$M$，设
$$ Q_s(M, \pi) = \sum_{k=1}^m \big( M_{t_k \wedge s} - M_{t_{k-1} \wedge s} \big)^2 , $$ {#eq:qvs-sums-process}
沿$\pi$到时间$s$的平方增量之和。当$s = t_m$时，它等于@eq:qvs-sums的$Q(M, \pi)$。当$M$时，它是$s$的连续适应过程。

::: theorem thm:qvs-bracket (二次变差（括号）)
设$M$为连续局部鞅。

1. 存在唯一的连续递增适应过程$\langle M \rangle$，满足$\langle M \rangle_0 = 0$，使得$M^2 - \langle M \rangle$是连续局部鞅。
2. 对每个$t$，以及$[0, t]$的每个划分序列$\pi_n$，当其网格大小趋于$0$时，
$$ \sup_{s \le t} \big\lvert Q_s(M, \pi_n) - \langle M \rangle_s \big\rvert \to 0 \quad \text{in probability.} $$ {#eq:qvs-bracket-limit}
3. 若$M$是有界鞅，则$M^2 - \langle M \rangle$是鞅，且@eq:qvs-bracket-limit中的收敛在$L^2$中成立。
:::

过程$\langle M \rangle$称为$M$的**二次变差过程**，也称其括号。

::: proof
*唯一性。* 若$A$和$A'$都具有第1部分的性质，则$A - A' = (M^2 - A') - (M^2 - A)$是连续局部鞅。它也是有限变差过程，因为它是两个递增过程之差，且在时刻$0$的取值为$0$。由@thm:qvs-fv-constant得$A = A'$。

*第1步：满足$M_0 = 0$的有界鞅。* 设$\lvert M_t \rvert \le C$对所有$t$成立，并固定$K > 0$。设$\pi$是$[0, K]$的一个划分，分点为$t_k$，令$\Delta_k = M_{t_k} - M_{t_{k-1}}$，并令
$$ X^\pi_s = \sum_{k=1}^m M_{t_{k-1}} \big( M_{t_k \wedge s} - M_{t_{k-1} \wedge s} \big), \qquad 0 \le s \le K . $$
每一项都是某个有界$\mathcal{F}_{t_{k-1}}$-可测变量与鞅$M$在$[t_{k-1}, t_k] \cap [0, s]$上的增量之积，所以由塔式法则，$X^\pi$是$[0, K]$上的连续鞅。把恒等式$b^2 - a^2 = 2a(b - a) + (b - a)^2$用于$M_s^2 = \sum_k (M_{t_k \wedge s}^2 - M_{t_{k-1} \wedge s}^2)$的每一项，得到
$$ M_s^2 = 2 X^\pi_s + Q_s(M, \pi) . $$ {#eq:qvs-square-split}
对于$j < k$，变量$\Delta_j$是$\mathcal{F}_{t_{k-1}}$-可测的，且$\mathbb{E}[\Delta_k \mid \mathcal{F}_{t_{k-1}}] = 0$。所以这些增量两两正交，此外还有$\mathbb{E}\big[\sum_{k > j} \Delta_k^2 \bigm| \mathcal{F}_{t_j}\big] = \mathbb{E}[(M_K - M_{t_j})^2 \mid \mathcal{F}_{t_j}] \le 4C^2$。

我们首先估计$Q = Q_K(M, \pi)$在$L^2$中的大小。记$Q^2 = \sum_k \Delta_k^4 + 2 \sum_j \Delta_j^2 \sum_{k > j} \Delta_k^2$。对第二个和式的第$j$项关于$\mathcal{F}_{t_j}$取条件期望，得到至多$4C^2 \Delta_j^2$，并且$\Delta_k^4 \le 4C^2 \Delta_k^2$。由于$\mathbb{E}[\sum_k \Delta_k^2] = \mathbb{E}[M_K^2] \le C^2$，
$$ \mathbb{E}[Q_K(M, \pi)^2] \le 4C^4 + 8C^4 = 12 C^4 . $$ {#eq:qvs-q-bound}

现在令 $\pi$ 和 $\pi'$ 为 $[0, K]$ 的两个划分，并令 $s_0 < s_1 < \cdots < s_r$ 为 $\pi \cup \pi'$ 的点。对每个 $j$，令 $a_j$ 为 $\pi$ 的最大点，$a'_j$ 为 $\pi'$ 的不超过 $s_{j-1}$ 的最大点。$\pi$ 的每一块都是若干块 $(s_{j-1}, s_j]$ 的并，所以
$$ X^\pi_s - X^{\pi'}_s = \sum_{j=1}^r \big( M_{a_j} - M_{a'_j} \big) \big( M_{s_j \wedge s} - M_{s_{j-1} \wedge s} \big) . $$
这是一个同样类型的鞅，其各项两两正交。对$p = 2$应用 Doob 不等式（@prop:ctm-doob），再利用正交性、Cauchy-Schwarz 不等式以及划分$\pi \cup \pi'$的@eq:qvs-q-bound，得到
$$ \mathbb{E}\Big[\sup_{s \le K} \lvert X^\pi_s - X^{\pi'}_s \rvert^2\Big] \le 4 \, \mathbb{E}\big[ D \, Q_K(M, \pi \cup \pi') \big] \le 4 \sqrt{12} \, C^2 \, \big(\mathbb{E}[D^2]\big)^{1/2} , $$
其中$D = \max_j (M_{a_j} - M_{a'_j})^2$。由于$\lvert a_j - a'_j \rvert \le \lvert \pi \rvert + \lvert \pi' \rvert$，路径在$[0, K]$上的一致连续性给出：当$\lvert \pi \rvert + \lvert \pi' \rvert \to 0$时，$D \to 0$。又因为$D \le 4C^2$，由控制收敛定理得$\mathbb{E}[D^2] \to 0$。

所以，对于$[0, K]$的划分序列$\pi_n$，当其网格大小趋于$0$时，鞅$X^{\pi_n}$在范数$\lVert X \rVert = (\mathbb{E} \sup_{s \le K} \lvert X_s \rvert^2)^{1/2}$下构成柯西序列。选取$n_1 < n_2 < \cdots$，使其满足$\lVert X^{\pi_{n_{i+1}}} - X^{\pi_{n_i}} \rVert \le 2^{-i}$。则$\mathbb{E} \sum_i \sup_{s \le K} \lvert X^{\pi_{n_{i+1}}}_s - X^{\pi_{n_i}}_s \rvert < \infty$，所以几乎必然地，$X^{\pi_{n_i}}$在$[0, K]$上一致收敛。其极限$Y$（在它不收敛的零测集上设为$0$）由通常条件可知连续且适应，并且由 Fatou 引理可得$\lVert X^{\pi_n} - Y \rVert \to 0$。对于$s < t \le K$，有$X^{\pi_n}_t \to Y_t$且$X^{\pi_n}_s \to Y_s$，二者都在$L^2$中，而条件期望在$L^2$上是连续的，所以$Y$是$[0, K]$上的鞅。两个划分序列给出相同的$Y$，因为在这两个序列之间交替得到的序列，其网格大小也趋于$0$。

对$s \le K$令$A_s = M_s^2 - 2Y_s$。它连续且适应，且$A_0 = 0$；$M^2 - A = 2Y$是$[0, K]$上的鞅；由@eq:qvs-square-split得$\mathbb{E} \sup_{s \le K} \lvert Q_s(M, \pi_n) - A_s \rvert^2 \to 0$。取$\pi_n$，其分点为$jK 2^{-n}$。若$s < t$是$\pi_m$的点，则在$n \ge m$时它们也是$\pi_n$的点，而$Q_t(M, \pi_n) - Q_s(M, \pi_n)$是平方和，所以几乎必然有$A_t \ge A_s$。这对所有这样的$s, t$同时成立，并且由连续性，几乎必然地，$A$在$[0, K]$上递增；在它不成立的零测集上，令$A = 0$。

若$K < K'$，且$\pi$是$[0, K']$的一个划分，包含点$K$，则对$s \le K$，$Q_s(M, \pi)$只依赖于$K$及之前的点，这些点构成$[0, K]$的一个划分。所以分别在$[0, K]$和$[0, K']$上构造的过程在$[0, K]$上一致，它们定义了$[0, \infty)$上一个连续的递增适应过程$A$，使得$M^2 - A$是鞅。称此过程为$\langle M \rangle$；由证明开头给出的唯一性，它是唯一具有这些性质的过程。对于$[0, t]$的划分，若其网格不超过$t \le K$，那么可在$t$和$K$之间加点，将其扩充为$[0, K]$的划分，网格大小不变，且对$s \le t$，$Q_s$不变。这就对该$M$在$L^2$中证明了第2部分。

*第2步：连续局部鞅。* 设$N = M - M_0$，设$T_n$为@lem:qvs-reduce中的时刻，于是$N^{T_n}$是从$0$开始、以$n$为界的有界鞅。设$A^n = \langle N^{T_n} \rangle$是第1步构造的过程。在停时$T_n$处停止鞅$(N^{T_{n+1}})^2 - A^{n+1}$，得到鞅$(N^{T_n})^2 - (A^{n+1})^{T_n}$（@lem:qvs-stopped），所以由唯一性有$(A^{n+1})^{T_n} = A^n$。因此存在单一的连续递增适应过程$A$，对所有$n$都有$A^{T_n} = A^n$，并且$N^2 - A$是连续局部鞅，局部化序列为$(T_n)$。在$\{\lvert M_0 \rvert \le n\}$上令$S_n = T_n$，在$\{\lvert M_0 \rvert > n\}$上令$S_n = 0$。这些都是停时，且$S_n \uparrow \infty$；由于因子有界且$\mathcal{F}_0$-可测，$(2 M_0 N)^{S_n} = 2 M_0 \mathbf{1}_{\{\lvert M_0 \rvert \le n\}} N^{T_n}$是鞅。所以$2 M_0 N$是连续局部鞅，
$$ M^2 - A = (N^2 - A) + 2 M_0 N + M_0^2 . $$
这就证明了第1部分。对于第3部分，若$\lvert M \rvert \le C$，则$n > 2C$时$T_n = \infty$，此时三项都是鞅，且$Q(M, \pi) = Q(N, \pi)$，所以第1步给出$L^2$收敛。

对于第2部分，固定$t$、$\varepsilon > 0$和$\delta > 0$，选取$n$，使$\mathbb{P}(T_n \le t) < \delta$。在$\{T_n > t\}$上，对所有$s \le t$都有$Q_s(M, \pi) = Q_s(N^{T_n}, \pi)$和$\langle M \rangle_s = A^n_s$。因此
$$ \mathbb{P}\Big(\sup_{s \le t} \lvert Q_s(M, \pi_k) - \langle M \rangle_s \rvert > \varepsilon\Big) \le \delta + \mathbb{P}\Big(\sup_{s \le t} \lvert Q_s(N^{T_n}, \pi_k) - A^n_s \rvert > \varepsilon\Big) , $$
由第1步，当$k \to \infty$时，最后一项趋于$0$。
:::

证明还表明：$\langle M \rangle = \langle M - M_0 \rangle$，并且对@lem:qvs-reduce中的时刻有$\langle (M - M_0)^{T_n} \rangle = \langle M \rangle^{T_n}$。@exr:qvs-stopped-bracket证明了对每个停时$\tau$，$\langle M^\tau \rangle = \langle M \rangle^\tau$成立。

对布朗运动，$B_t^2 - t$是鞅（@prop:brown-martingales），且$t$连续、递增，在$0$处取值为$0$。由唯一性，
$$ \langle B \rangle_t = t . $$ {#eq:qvs-bracket-brownian}
这是@thm:brown-quadratic-variation的极限；现在@thm:qvs-bracket对每个连续局部鞅都给出了这种极限，并且是在概率意义下、在$[0, t]$上一致地收敛。@fig:qvs-bracket-convergence展示了一条路径上的收敛。

::: figure fig:qvs-bracket-convergence {fig=p6-qvs-bracket-convergence width=0.95}
路径上$Q_s(B, \pi_n)$的@eq:qvs-sums-process之和，作为$s \in [0, 1]$的函数，对于将$[0, 1]$分成$n = 4$、$16$、$64$和$1024$等份的分划而言，相等。在每一部分内，该和等于前面各部分之和加上路径自该段起点以来移动的距离的平方。当$n$增大时，这些曲线趋近于括号$\langle B \rangle_s = s$（虚线）。
:::

::: corollary cor:qvs-bracket-zero (不增长的括号)
设$M$是连续局部鞅，$T$是一个停时（即$\{T = \infty\}$上的$\langle M \rangle_T = \lim_{t \to \infty} \langle M \rangle_t$；由于$\langle M \rangle$递增，它在$[0, \infty]$中存在）。则几乎必然有$\langle M \rangle_T = 0$，当且仅当几乎必然对所有$t \le T$都有$M_t = M_0$。
:::

::: proof
若$M$在$[0, T]$上为常数，则对每个划分都有$Q_{s \wedge T}(M, \pi) = 0$，由@eq:qvs-bracket-limit得对每个$t$有$\langle M \rangle_{T \wedge t} = 0$，所以$\langle M \rangle_T = 0$。反之，设$\langle M \rangle_T = 0$，并设$N = M - M_0$与$T_n$如@lem:qvs-reduce所述。由@thm:qvs-bracket的第3部分及证明后的注记，$(N^{T_n})^2 - \langle M \rangle^{T_n}$是从$0$开始的鞅。在有界时间$T \wedge t$（@thm:ctm-optional-stopping）处应用可选停止定理，得到
$$ \mathbb{E}\big[N_{T_n \wedge T \wedge t}^2\big] = \mathbb{E}\big[\langle M \rangle_{T_n \wedge T \wedge t}\big] = 0 . $$
所以几乎必然有$M_{T_n \wedge T \wedge t} = M_0$。令$n \to \infty$，取遍所有有理数$t$，并利用连续性。
:::

特别地，满足$\langle M \rangle = 0$的连续局部鞅是常数。

::: check chk:qvs-bracket
1. 求$\langle 2B + 3 \rangle_t$。
2. 设$\tau = \inf\{t : \lvert B_t \rvert = 1\}$。利用@lem:qvs-stopped求$\langle B^\tau \rangle_t$。
:::
