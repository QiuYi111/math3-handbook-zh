---
title: 答案与解法
---

## 自我检测

::: answer chk:kext-opening
1. $\operatorname{Cov}(S_i, S_j) = \min(i, j)$，所以该矩阵的行是$(1, 1, 1)$、$(1, 2, 2)$和$(1, 2, 3)$。差值$S_3 - S_1 = Z_2 + Z_3$遵循规律$\mathcal{N}(0, 2)$。
2. 设$A$的行是$(1, 0, 0)$和$(0, 0, 1)$。则$(S_1, S_3) = A (S_1, S_2, S_3)$满足法则$\mathcal{N}(0, A K A^{\top})$，且$A K A^{\top}$的行是$(1, 1)$和$(1, 3)$。
3. 各单个分布说明不了联合行为。随机游走$S_n$和序列$\sqrt{n} \, Z_1$对每个$n$都满足$S_n \sim \mathcal{N}(0, n)$。在第二个序列中，$S_2 - S_1$是$S_1$的倍数，所以$\mathbb{R}^{\mathbb{N}}$上的两个分布不同。
:::

::: answer chk:kext-processes
1. $J = \{1, 2\}$，底为$(0, \infty)^2$：把路径看作$\mathbb{R}^{\mathbb{N}}$中的随机元素时，该事件就是$\pi_{\{1, 2\}}^{-1}((0, \infty)^2)$。
2. 对于$J = T$，映射$\pi_T$是$E^T$的恒等映射。因此每一个$B \in \mathcal{E}^{\otimes T}$都是圆柱体$\pi_T^{-1}(B)$。
3. 不成立。假设集合$\{\omega : \omega(n) > 0 \text{ for all } n\}$是$\pi_J^{-1}(B)$加上一个有限的$J$。令$N = \max J$。具有$\omega(n) = 1$对所有$n$的路径包含在其中，而具有$1$对$n \le N$和$-1$在$N$之后的路径，在$J$上与它一致。因此，第二条路径在$\pi_J^{-1}(B)$中，但不在该集合中。
:::

::: answer chk:kext-projective
1. $\sum_{s, t} a_s a_t s t = (\sum_t a_t t)^2 \ge 0$。由标准正态变量$Z$定义的过程$X_t = t Z$满足$\operatorname{Cov}(X_s, X_t) = st$。
2. $\nu_{t_1 t_2}(x_1, x_2) = p^{x_1 + x_2} (1 - p)^{2 - x_1 - x_2}$。对$x_2 \in \{0, 1\}$求和得$p^{x_1} (1 - p)^{1 - x_1} \, (p + 1 - p) = \nu_{t_1}(x_1)$。
3. 取$X_2 = 0$时，质量$0.81$在$(0, 0)$处，质量$0.02$在$(1, 0)$处，质量$0$在$(2, 0)$处，总和为$0.83$。还有$(\mu P^2)(0) = P^2(0, 0) = 0.9 \cdot 0.9 + 0.1 \cdot 0.2 = 0.83$。
:::

::: answer chk:kext-extension
1. 因为$S^J$是有限的，所以它们都是紧的。Ulam 引理在$K = B$时成立。
2. $\mu_0(A_n) = 2^{-n}$，以及$\bigcap_n A_n$是所有坐标都为正的路径所成的集合，它非空。第二步说明：一个递减序列若满足$\mu_0(A_n) \ge \varepsilon > 0$，就具有非空交集。当$\mu_0(A_n) \to 0$时，它不作任何说明。
3. 第一步：由$\pi_L^{-1}(B') = \pi_L^{-1}(C')$推出$B' = C'$，只是因为$\pi_L$是满射。当$S$非空时，它是满射：取$L$外的一个固定元素$s_0 \in S$，用它扩充$S^L$中的点。若$S$为空而$T$非空，则$S^J$上没有任何概率测度，因此该定理不适用。
:::

::: answer chk:kext-canonical
1. $\{X_1 = X_2\} = \{\omega : \omega(1) = \omega(2)\} = \pi_{\{1, 2\}}^{-1}(\{(0, 0), (1, 1)\})$，概率为$\frac14 + \frac14 = \frac12$。
2. $\Phi = g \circ \pi_{\{1, 2, 3\}}$与$g(x) = \max(x_1, x_2, x_3)$。由@thm:pexp-change-variables，$\mathbb{E}\, \Phi(Y) = \int g \, d\mu_{\{1, 2, 3\}}$。
3. 标准过程定义在$(S^T, \mathcal{B}(S)^{\otimes T}, \mu)$上，$\mu$来自@thm:kext-extension，这需要一个投影族。它的有限维分布则是$\mu_J$，且由@eq:kext-proj-compose可知其具有投影性。
:::

::: answer chk:kext-countable
1. 该集合是$\bigcap_q \{\omega(q) > 0\}$，即对有理数$q \in [0, 1]$取交，是可数个柱集的交。$T_0 = \mathbb{Q} \cap [0, 1]$成立。
2. $B'_t - B_t = \mathbf{1}_{\{t = U\}}$，其中对$t$取上确界，对每个$\omega$，该上确界都是$1$。因此概率是$1$，尽管对每个固定的$t$，都有$\mathbb{P}(B'_t - B_t = 1) = 0$。
3. 设$T_0$可数且$s \in [0, 1] \setminus T_0$。路径$\mathbf{1}_{\{s\}}$在$T_0$上与$0$一致，但不在$\{0\}$中。这与@thm:kext-countable-coordinates相矛盾。
:::

::: answer chk:kext-ionescu
1. 具有标准正态密度$\mathbb{P}(X_0 \in B_0, X_1 \in B_1) = \int_{B_0} \varphi(x_0) \int_{B_1} \varphi(x_1 - x_0) \, dx_1 \, dx_0$。因此$X_1 = X_0 + Z$服从$\varphi$，且$Z \sim \mathcal{N}(0, 1)$与$X_0$相互独立。该数对是高斯分布，均值为$0$、$\operatorname{Var} X_0 = 1$、$\operatorname{Cov}(X_0, X_1) = 1$和$\operatorname{Var} X_1 = 2$。
2. $\frac12 \cdot \frac23 \cdot \frac34 \cdot \frac45 = \frac15$.
3. 仅在第2步中，通过@thm:kext-extension，从而通过乌拉姆引理。第1、3和4步对每个可测空间$E$都成立。
:::

::: answer chk:kext-uses
1. 由于可交换性，任意两次抽取的分布与前两次相同。$\mathbb{P}(\text{red}, \text{red}) = \frac12 \cdot \frac23 = \frac13$，每次抽取为红色的概率是$\frac12$，且$\frac13 \ne \frac14$。
2. $(X_1, \ldots, X_n)$具有定律$\frac12 \lambda_1^{\otimes n} + \frac12 \lambda_2^{\otimes n}$。两个乘积定律在坐标置换时保持不变，因此混合物也是如此。
3. 取一个博雷尔集$B$满足$\lambda_1(B) \ne \lambda_2(B)$，考虑事件$\frac1n \sum_{k \le n} \mathbf{1}_B(X_k) \to \lambda_1(B)$。有限置换不改变极限，因此该事件属于$\mathcal{E}_X$。由强大数定律，当选定的分布为$\lambda_1$时该事件的概率为$1$，当为$\lambda_2$时概率为$0$。
:::

::: solution exr:kext-coin-cylinders
1. $\{(\omega(1), \ldots, \omega(n)) \in B\}$的补集是底面为$\{0, 1\}^n \setminus B$的柱集。以$n$个坐标为底的柱集，也是以$m \ge n$个坐标为底的柱集，其底面为$B \times \{0, 1\}^{m - n}$。因此两个柱集是以同一组$m$个坐标为底的柱集，它们的并集是以底面之并为底的柱集。
2. 这个集合是$\bigcup_k \{\omega(k) = 1\}$。假设它是以$\{1, \ldots, n\}$为底的柱集。路径$0$不在其中，而路径$\mathbf{1}_{\{n + 1\}}$在其中。它们在$\{1, \ldots, n\}$上取值相同，这与它是柱集矛盾。
:::

::: solution exr:kext-coins-consistent
排列列表会重新排列乘积的因式，因此@eq:kext-permute成立。对于@eq:kext-remove，对$x_k \in \{0, 1\}$求和。$t_k$的因子得到$p_{t_k} + (1 - p_{t_k}) = 1$，其余因子得到$\nu_{t_1 \ldots t_{k-1}}$。
:::

::: solution exr:kext-walk-positive
$S_1 = Z_1$和$S_2 = Z_1 + Z_2$。在$(Z_1, Z_2)$的平面上，$\{Z_1 > 0\}$是角度在$(-\frac{\pi}{2}, \frac{\pi}{2})$中的扇形，$\{Z_1 + Z_2 > 0\}$是角度在$(-\frac{\pi}{4}, \frac{3\pi}{4})$中的扇形。它们的交集是角度为$\frac{3\pi}{4}$的扇形$(-\frac{\pi}{4}, \frac{\pi}{2})$。$(Z_1, Z_2)$的分布具有旋转不变性，因此概率为$\frac{3\pi/4}{2\pi} = \frac38$。Go 测试`TestWalkCylinder`检查$0.375$。
:::

::: solution exr:kext-sup-not-measurable
假设集合 $A$ 属于 σ-代数，且包含可数的 $T_0$ 与 @thm:kext-countable-coordinates。选择 $s \in [0, 1] \setminus T_0$。路径 $0$ 属于 $A$，且 $2 \cdot \mathbf{1}_{\{s\}}$ 在 $T_0$ 上与之一致。所以 $2 \cdot \mathbf{1}_{\{s\}} \in A$，但其上确界是 $2$。
:::

::: solution exr:kext-cylinder-product
1. $E^T = \pi_J^{-1}(E^J)$和$E^T \setminus \pi_J^{-1}(B) = \pi_J^{-1}(E^J \setminus B)$。设$\pi_J^{-1}(B)$和$\pi_K^{-1}(C)$为柱体，且$L = J \cup K$。由@eq:kext-proj-compose、$\pi_J^{-1}(B) = \pi_L^{-1}(\pi_{LJ}^{-1}(B))$和$\pi_{LJ}^{-1}(B) \in \mathcal{E}^{\otimes L}$，由于$\pi_{LJ}$是可测的。对$C$也成立。因此并集为$\pi_L^{-1}(\pi_{LJ}^{-1}(B) \cup \pi_{LK}^{-1}(C))$，是一个柱体。
2. 设$T = \{1, 2\}$和$A \in \mathcal{E}$满足$A \ne \varnothing, E$。选择$a \in A$和$b \notin A$。集合$U = (A \times E) \cup (E \times A)$是两个单点圆柱的并集。它包含$(b, a)$但不包含$(b, b)$，因此不是形式为$B \times E$的集合。由对称性，它也不是形式为$E \times B$的集合。盒子$\pi_{t_1}^{-1}(B_1) \cap \cdots \cap \pi_{t_n}^{-1}(B_n)$构成一个π系，且生成$\mathcal{E}^{\otimes T}$，因为单点圆柱确实生成了@def:fub-product-sigma。
:::

::: solution exr:kext-gaussian-consistent
1. 对于有限 $J$ 和实数 $a_t$，有 $\sum_{s, t \in J} a_s a_t K(s, t) = \operatorname{Var}(\sum_{t \in J} a_t X_t) \ge 0$。高斯向量服从分布 $\mathcal{N}(m, C)$，其均值为 $m$，协方差为 $C$（@def:lind-gaussian-vector），因此 $(X_t)_{t \in J}$ 服从分布 $\mathcal{N}(m_J, K_J)$。
2. $\operatorname{Cov}(X_s, X_t) = \cos s \cos t + \sin s \sin t = \cos(s - t)$。每个向量$(X_t)_{t \in J}$都是$(Z_1, Z_2)$的线性像，所以是高斯向量（@prop:lind-gaussian-linear）。由第1问，函数$\cos(s - t)$正半定。
:::

::: solution exr:kext-markov-chain
1. 由@ex:kext-markov-family，分布@eq:kext-markov-fdd构成一个相容族。@thm:kext-extension在$\mathbb{N}^{\mathbb{N}}$上给出一个概率，其有限维分布为上述各分布，且标准过程具有分布@eq:kext-markov-fdd。
2. 设 $A = \{X_0 = x_0, \ldots, X_n = x_n\}$。由 @eq:kext-markov-fdd知，$\mathbb{P}(A \cap \{X_{n+1} = y\}) = \mathbb{P}(A) P(x_n, y) = \mathbb{E}[\mathbf{1}_A P(X_n, y)]$。每组 $\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$都是这样的集合 $A$的可数不交并，因此该恒等式对每个 $A \in \mathcal{F}_n$成立。
3. $X_1 = 1$，因此$\mathbb{P}(X_2 = 0) = 1 - p$。在时刻$4$到达$0$的路径有$0, 1, 0, 1, 0$和$0, 1, 2, 1, 0$，因此$\mathbb{P}(X_4 = 0) = (1 - p)^2 + p (1 - p)^2 = (1 - p)^2 (1 + p)$。
:::

::: solution exr:kext-polya
1. 当$n = 0$时，值为$1$。抽取$n$次且其中$k$次为红球后，罐中有$n + 2$个球，其中$k + 1$个是红球。抽到红球时，概率乘以$\frac{k + 1}{n + 2}$，值为$\frac{(k + 1)! \, (n - k)!}{(n + 2)!}$。抽到黑球时，概率乘以$\frac{n - k + 1}{n + 2}$，值为$\frac{k! \, (n + 1 - k)!}{(n + 2)!}$。该值只通过$k$依赖于抽取顺序，因此这些抽样是可交换的。
2. 共有$\binom{n}{k}$种顺序，因此$\binom{n}{k} \frac{k! \, (n - k)!}{(n + 1)!} = \frac{1}{n + 1}$。
3. 抽取$n$次后，比例为$R_n = \frac{1 + K_n}{n + 2}$，其中$K_n$在$\{0, \ldots, n\}$上均匀分布。因此，对$x \in [0, 1]$，有$\mathbb{P}(R_n \le x) \to x$。几乎必然收敛蕴涵依分布收敛，因此极限分布是均匀分布。
4. Go 测试`TestPolya`使用种子$1$，对$10^3$组各$10^3$次抽取得到距离$0.0353$，对$10^4$组各$10^5$次抽取得到$0.0057$。$N$个独立均匀点的平均距离接近$\sqrt{\pi / 2} \, \ln 2 / \sqrt{N}$，因此这两个值都具有典型大小。在$10^3$次抽取处停止带来的偏差是$10^{-3}$阶的，并且没有显现出来。
:::

::: solution exr:kext-not-measurable-sets
每小题中，假设集合$A$是可测的，取@thm:kext-countable-coordinates的可数子集$T_0$。集合$[0, 1] \setminus T_0$是不可数的。我们给出$\omega$和$\omega'$，它们在$T_0$上一致，其中一个属于$A$，另一个不属于。

1. $\omega = 1$不在$A$中。取$s \notin T_0$的$\omega' = 1 - \mathbf{1}_{\{s\}}$属于$A$。
2. $\omega = 0$是递增的。$\omega' = \mathbf{1}_{\{s\}}$与$s \in [0, 1) \setminus T_0$不是。
3. $\omega = 0$有界。取互不相同的$s_1, s_2, \ldots \notin T_0$，令$\omega'(s_k) = k$，在其余点令$\omega' = 0$。它无界。
4. $\omega = 0$是博雷尔集。$V \setminus T_0$不是博雷尔集，因为$T_0$可数，所以$\omega' = \mathbf{1}_{V \setminus T_0}$不是博雷尔函数。
:::

::: solution exr:kext-bridge
1. $\operatorname{Cov}(B_s - s B_1, B_t - t B_1) = \min(s, t) - t s - s t + s t = \min(s, t) - st$。协方差是半正定的，如@exr:kext-gaussian-consistent所示。
2. @cor:kext-existence的第2部分结合$m = 0$给出了该过程。在时间$t$时其方差为$t - t^2 = t (1 - t)$，在$t = \frac12$处达到最大，最大值为$\frac14$。
:::

::: solution exr:kext-ulam
1. 若$B \cap V = B' \cap V$，则博雷尔集$D = B \triangle B'$不交$V$。因此$V \subseteq [0, 1] \setminus D$且$\lambda([0, 1] \setminus D) \ge \lambda^*(V) = 1$。所以$\lambda(D) = 0$且$\lambda(B) = \lambda(B')$。若集合$B_k \cap V$两两不交，同样的论证给出对$j \ne k$，有$\lambda(B_j \cap B_k) = 0$。所以$\lambda(\bigcup_k B_k) = \sum_k \lambda(B_k)$，且$\mu(V) = \lambda([0, 1]) = 1$。
2. 紧集$K \subseteq V$在$[0, 1]$中也是紧集，因此是博雷尔集。博雷尔集$[0, 1] \setminus K$包含$[0, 1] \setminus V$，所以$\lambda([0, 1] \setminus K) \ge 1$。因此$\mu(K) = \lambda(K) = 0$，并且没有紧集$K \subseteq V$满足$\mu(V \setminus K) < 1$。
3. 第一步得到一个集合$K_0$，它在$V$中闭且完全有界，并满足$\mu(V \setminus K_0) \le \varepsilon$。由于$V$不完备，@cor:cpt-closed-totally-bounded不适用；由第2部分可知，这样的$K_0$绝不是紧的。第二步用到闭集和开集，在每个度量空间中都成立。
:::

::: solution exr:kext-extension-from-it
1. 设$Y = (Y_0, \ldots, Y_n)$，其分布为$\lambda_n$。由@thm:cexp-regular-exists，$Y_{n+1}$在$Y$（@def:cexp-regular）条件下具有正则条件分布$P_n$，是从$\mathbb{R}^{n+1}$到$\mathbb{R}$的核。对Borel$A \subseteq \mathbb{R}^{n+1}$和$B \subseteq \mathbb{R}$，
$$ \lambda_{n+1}(A \times B) = \mathbb{E}[\mathbf{1}_A(Y) \, P_n(Y, B)] = \int_A P_n(x, B) \, \lambda_n(dx) . $$
所以$\lambda_{n+1}$与@eq:kext-it-step右边的框内容一致。两者都是概率，因此在$\mathcal{B}(\mathbb{R}^{n+2})$上也一致，依据是@thm:pspace-law-unique。
2. 设$(\mu_J)$是定义在空间$\mathbb{R}^J$上的投影族，$J \subseteq \mathbb{N}$、$\lambda_n = \mu_{\{0, \ldots, n\}}$为有限集。由@eq:kext-remove、$\lambda_{n+1}(C \times \mathbb{R}) = \lambda_n(C)$可知。结合$\mu = \lambda_0$以及第一部分中的核，@thm:mkv-ionescu-tulcea在$\mathbb{R}^{\mathbb{N}}$上构成一个概率测度$\mathbb{P}$。由@eq:kext-it-fdd及第一部分可知，通过归纳法，$(X_0, \ldots, X_n)$在$\mathbb{P}$下的分布为$\lambda_n$。对于有限集合$J$和$n \ge \max J$，$\mu_J$是$\lambda_n$经@eq:kext-projective的像。因此$\mathbb{P}$的像为$\mu_J$，且由@prop:kext-fdd-determine可知其唯一性。
:::

::: solution exr:kext-countable-functions
1. 对每个有理数$q$，有$\{f < q\} \in \mathcal{E}^{\otimes T}$，所以由@thm:kext-countable-coordinates可知，它只依赖于一个可数集$T_q$。令$T_0 = \bigcup_q T_q$，它是可数的。若$\omega$与$\omega'$在$T_0$上相同，则对每个有理数$q$，$f(\omega) < q$当且仅当$f(\omega') < q$。所以$f(\omega) = f(\omega')$。
2. 在$[0, 1]$上的连续路径，其在有理数处取值的上确界与在$[0, 1]$上的相同，所以$\sup_t X_t = \sup_q X_q$，即随机变量的可数上确界。映射$\omega \mapsto \sup_q \omega(q)$在$\mathbb{R}^{[0, 1]}$上可测，它可以在连续路径之外与$\omega \mapsto \sup_t \omega(t)$不同。这里$X$只取连续路径的值，而在这些路径上两个映射相同。
:::

::: solution exr:kext-uncountable-coins
1. @cor:kext-existence的第1部分，取$S = \{0, 1\}$和$T = [0, 1]$。
2. 对每个可数$T_0$，选取$s \notin T_0$。路径$0$和$\mathbf{1}_{\{s\}}$在$T_0$上相同，且只有第二条在集合中。所以由@thm:kext-countable-coordinates可知，该集合不可测。它包含对有理数$q$取的并$\bigcup_q \{\omega(q) = 1\}$，其概率为$1 - \lim_n 2^{-n} = 1$。
3. 映射$(t, \omega) \mapsto (X_t(\omega) - \frac12)(X_s(\omega) - \frac12)$在$A \times A \times \Omega$上有界且可测，所以由Fubini定理，
$$ \mathbb{E}\Big[\Big(\int_A (X_t - \tfrac12) \, dt\Big)^2\Big] = \int_A \int_A \mathbb{E}\big[(X_s - \tfrac12)(X_t - \tfrac12)\big] \, ds \, dt . $$
由独立性，被积函数当$s = t$时为$\frac14$，当$s \ne t$时为$0$。对角线的面积为$0$，所以值为$0$。因此，几乎必然地，对所有端点为有理数的区间$A$，$\int_A (X_t - \frac12) \, dt = 0$。于是有限符号测度$(X_t(\omega) - \frac12) \, dt$在生成$\mathcal{B}[0, 1]$的π-系上为$0$，所以它是$0$，且对几乎每个$t$有$X_t(\omega) = \frac12$。但$X_t \in \{0, 1\}$。
:::

::: solution exr:kext-doob1953
Doob在第一章论述了Daniell-Kolmogorov定理，第二章第1节从一致的有限维分布族构造过程。第二章第2节处理@sec:kext-countable问题。请查阅他允许哪些状态空间，以及哪个条件起@lem:kext-ulam中紧集的作用。

1. 若$B \cap A_n = B' \cap A_n$，则Borel集$D = B \triangle B'$不与$A_n$相交。所以$A_n \subseteq D^c$且$\lambda(D^c) \ge \lambda^*(A_n) = 1$，因为$A_n \supseteq V_n$。所以$\lambda(D) = 0$且$\lambda(B) = \lambda(B')$。若集合$B_k \cap A_n$两两不交，同样的论证给出$\lambda(B_j \cap B_k) = 0$对$j \ne k$成立。所以$\lambda(\bigcup_k B_k) = \sum_k \lambda(B_k)$，且$P_n$可数可加。
2. 由于$A_n \subseteq A_k$对$k \le n$成立，对角映射将$A_n$映入$A_1 \times \cdots \times A_n$。设$C = D \cap (A_1 \times \cdots \times A_n)$，其中Borel集$D \subseteq [0, 1]^n$，并令$D' = \{x : (x, \ldots, x) \in D\}$，它是Borel集。则$\mu_n(C) = P_n(D' \cap A_n) = \lambda(D')$，且$\mu_{n+1}(C \times A_{n+1}) = P_{n+1}(D' \cap A_{n+1}) = \lambda(D')$。所以$\mu_n$一致。
3. 集合$C_n = \{\omega_1 = \cdots = \omega_n\}$属于乘积σ-代数：它的补集是对$k < n$和有理数$q$取并，即集合$\{\omega_k < q < \omega_{k+1}\}$与$\{\omega_{k+1} < q < \omega_k\}$的并。像为$\mu_n$的概率$\mu$对每个$n$有$\mu(C_n) = \mu_n(\text{diagonal}) = 1$，所以$\mu(\bigcap_n C_n) = 1$。在$\bigcap_n C_n$中的路径是常值的，对每个$n$取值$x \in A_n$。但$\bigcap_n A_n = \varnothing$，因为$V_k$两两不交。所以$\bigcap_n C_n = \varnothing$，这是矛盾。
:::

::: solution exr:kext-daniell1919
阅读部分供读者阅读。Daniell用函数的积分代替集合的测度，第2部分和第3部分就是这样做的。

1. 取$\rho(\omega, \omega') = \sum_k 2^{-k} \min(d(\omega(k), \omega'(k)), 1)$，空间$S^{\mathbb{N}}$是带乘积拓扑的度量空间。由@thm:tych-tychonoff可知它是紧的。
2. $g \circ \pi_J + h \circ \pi_K = (g \circ \pi_{LJ} + h \circ \pi_{LK}) \circ \pi_L$对$L = J \cup K$成立，对乘积也同样成立。所以$\mathcal{C}$是代数，且包含常数。若$\omega(k) \ne \omega'(k)$，则$S^{\{k\}}$上的函数$x \mapsto d(x, \omega(k))$分离$\omega$与$\omega'$。所以由@thm:sw-stone-weierstrass可知，$\mathcal{C}$稠密。
3. 若$g \circ \pi_J = h \circ \pi_K$，则$g \circ \pi_{LJ} = h \circ \pi_{LK}$，因为$\pi_L$是满射；再由@eq:kext-projective得$\int g \, d\mu_J = \int g \circ \pi_{LJ} \, d\mu_L = \int h \, d\mu_K$。所以$\Lambda$有定义，且正、线性，并满足$\lvert \Lambda f \rvert \le \lVert f \rVert_\infty$。由一致连续性，它延拓为$C(S^{\mathbb{N}})$上的正线性泛函，满足$\Lambda 1 = 1$。由@thm:rmk-riesz存在概率$\mu$，满足$\Lambda f = \int f \, d\mu$。所以对每个连续$g$，有$\int g \, d(\mu \circ \pi_J^{-1}) = \int g \, d\mu_J$，且$\mu$在$\pi_J$下的像为$\mu_J$。由于$S$可分，$S^{\mathbb{N}}$的Borel集正是$\mathcal{B}(S)^{\otimes \mathbb{N}}$的集合。
:::

::: solution exr:kext-brownian-grid
1. 当$L_{ij} = \sqrt{1/1000}$成立时，取$j \le i$；否则取$0$。则有$(L L^{\top})_{ij} = \min(i, j) / 1000 = \min(t_i, t_j)$。具有正对角元的Cholesky因子是唯一的，因此这是`Cholesky`返回的因子。Go测试`TestCholeskyMin`对其进行了检验。
2. Go 测试`TestIncrementVariances`给出了均值$0.9998 \cdot 10^{-3}$、最小值$0.9137 \cdot 10^{-3}$和最大值$1.0951 \cdot 10^{-3}$。这些是用种子$1$模拟得到的值。
3. 对$2000$个方差为$\sigma^2$的正态值，样本方差$s^2$满足：有$1999$个自由度的卡方分布对应量$1999 \, s^2 / \sigma^2$。所以$s^2 / \sigma^2$的标准差为$\sqrt{2 / 1999} \approx 0.0316$。在$1000$个值中，极值距$1$约三个标准差，与第2部分的值一样。
:::

::: solution exr:kext-lean-unique
这两个测度都是$\mu$的像族投射极限。概率的像是有限测度，由`IsProjectiveLimit.unique`得$\mu = \nu$。

```lean
open MeasureTheory

example {ι : Type*} {α : ι → Type*} [∀ i, MeasurableSpace (α i)]
    (μ ν : Measure (∀ i, α i)) [IsProbabilityMeasure μ]
    (h : ∀ I : Finset ι, μ.map I.restrict = ν.map I.restrict) : μ = ν := by
  have hμ : IsProjectiveLimit μ (fun I => μ.map I.restrict) := fun I => rfl
  have hν : IsProjectiveLimit ν (fun I => μ.map I.restrict) := fun I => (h I).symm
  exact hμ.unique hν
```

每个像都是有限测度，这一点来自`IsProbabilityMeasure μ`，因为`Measure.map`保持有限测度。
:::
