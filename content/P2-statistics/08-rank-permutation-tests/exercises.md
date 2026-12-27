---
title: 练习
---

::: exercise exr:perm-sign-small {level=1}
小金在 12 天里比较两条去学校的路线，每天分别记录两条路线的用时。新路线有 9 天更快，3 天更慢。

1. 求“中位数无差异”的符号检验的双侧p值。
2. 在12天中，有多少天必须有利于某一条路线，才能使双侧符号检验在显著性水平0.05下拒绝原假设？求出该检验的精确显著性水平。
:::

::: exercise exr:perm-rank-sum-small {level=1}
两个样本是 $x = (1.8, 3.1, 2.4)$ 和 $y = (2.9, 4.0, 3.6, 5.2)$。

1. 把 7 个数值一起排秩。求 $y$ 样本的秩和 $W$，以及满足 $x_i < y_j$ 的数对个数 $U$，并验证 @prop:perm-u-pairs。
2. 求 $x$ 样本的秩和 $W_x$。列出从 7 个秩中取 3 个、秩和不超过 $W_x$ 的所有子集，并求“$y$ 倾向于更大”的精确单侧 p 值。
:::

::: exercise exr:perm-spearman-five {level=1}
五名学生报告了他们的学习小时数，$x = (2, 3, 5, 6, 8)$，以及他们的成绩，$y = (61, 58, 70, 66, 79)$。

1. 求$\rho_s$和肯德尔的$\tau$。
2. 这些数据的皮尔逊相关系数为 $r = 0.901$。一个录入错误把分数 79 改成了 790。$r$、$\rho_s$ 和 $\tau$ 中哪些会改变？
:::

::: exercise exr:perm-signed-rank-four {level=2}
1. 列出 $n = 4$ 的 16 种符号模式，并证明 $W^+$ 在 $0, 1, \dots, 10$ 上的零假设分布为 $\frac{1}{16}(1, 1, 1, 2, 2, 2, 2, 2, 1, 1, 1)$。
2. 验证该分布下 @prop:perm-signed-rank-moments 的均值和方差。
3. 证明：当 $n = 4$ 时，水平为 0.05 的双侧符号秩检验永远不会拒绝原假设。最小的 $n$ 是多少时，这样的检验才能拒绝原假设？
:::

::: exercise exr:perm-rank-moments {level=2}
设$(R_1, \dots, R_N)$在$1, \dots, N$的排列上服从均匀分布，如@thm:perm-ranks-uniform所述。

1. 证明 $E R_i = \frac{N+1}{2}$ 和 $\operatorname{Var} R_i = \frac{N^2 - 1}{12}$。
2. 使用$\sum_i R_i = \frac{N(N+1)}{2}$证明$\operatorname{Cov}(R_i, R_j) = -\frac{N+1}{12}$对$i \ne j$成立。
3. 推导秩和 $W$ 的均值和方差，@prop:perm-rank-sum-moments。
:::

::: exercise exr:perm-hodges-lehmann {level=2}
五个配对差值是 $1.1, -0.4, 2.3, 0.7, 1.5$。

1. 列出这 15 个 Walsh 平均值，并求 Hodges–Lehmann 估计。把它与均数和中位数作比较。
2. 求$W^+$，并求符号秩检验中$\theta = 0$对$\theta > 0$的精确单侧p值。
:::

::: exercise exr:perm-median-interval {level=2}
1. 对于$n = 15$，证明$[X_{(4)}, X_{(12)}]$是中位数的置信区间，置信水平为$0.965$，且$[X_{(5)}, X_{(11)}]$的置信水平为$0.882$。
2. 求达尔文差值@ex:perm-darwin的第一个区间，并与符号秩检验的区间进行比较。
:::

::: exercise exr:perm-two-sample-three {level=2}
两个容量为 3 的样本是 $x = (12, 15, 19)$ 和 $y = (8, 10, 11)$。

1. 求$\bar x - \bar y$的单侧和双侧排列 p 值。
2. 证明秩和检验在这里给出相同的 p 值。解释为什么基于 20 种分割的任何双侧检验，p 值都不可能低于 0.1。
:::

::: exercise exr:perm-kw-two-groups {level=2}
取@def:perm-kruskal-wallis中的$k = 2$组，各组大小为$m$、$n$和$N = m + n$。设$W$为第二组的秩和。

1. 证明： $n_1 (\bar R_1 - \frac{N+1}{2}) + n_2 (\bar R_2 - \frac{N+1}{2}) = 0$。
2. 推导得$H = \frac{(W - E W)^2}{\operatorname{Var} W}$，利用@prop:perm-rank-sum-moments的矩。因此，对于两组数据，Kruskal-Wallis 检验是带有正态近似的双侧秩和检验。
:::

::: exercise exr:perm-ks-small {level=2}
1. 对于$m = n = 2$，列出合并样本的6个顺序，并求出$D_{2,2}$的零假设分布。
2. 对于$m = n = 3$，证明$P(D_{3,3} = 1) = \frac{2}{20}$，$P(D_{3,3} = \frac23) = \frac{10}{20}$和$P(D_{3,3} = \frac13) = \frac{8}{20}$。
:::

::: exercise exr:perm-compute {level=2 compute=true}
使用包 `examples/P2/rank`。

1. 对于$n = 8, 10, 15, 20$，用`SignedRankNull`找出满足$P(W^+ \le c) \le 0.025$的最大$c$。将$c$与正态值$\frac{n(n+1)}{4} - 1.96 \sqrt{\frac{n(n+1)(2n+1)}{24}}$比较。
2. 对$m = 5, 8, 10$情形用`RankSumNull(m, m)`对$U$做同样的计算。
3. 抽取2000组大小为5、服从相同分布的正态样本，对每组运行`PermutationTest`与`AbsDiffMeans`和$B = 99$，估计$\hat p \le 0.05$的概率。
:::

::: exercise exr:perm-spearman-null {level=3}
设$X$和$Y$相互独立，具有连续分布，设$(X_i, Y_i)$为独立同分布的副本。

1. 证明$\rho_s = \frac{12}{n(n^2 - 1)} \sum_i \bigl(R_i - \frac{n+1}{2}\bigr)\bigl(S_i - \frac{n+1}{2}\bigr)$，并在独立性条件下，秩$S$服从均匀分布，且与秩$R$相互独立。
2. 使用@exr:perm-rank-moments证明$E \rho_s = 0$和$\operatorname{Var} \rho_s = \frac{1}{n - 1}$。
3. 对于@ex:perm-curved的数据，结合$n = 10$，将$\rho_s \sqrt{n - 1}$与正态分位数以及排列p值$0.0068$进行比较。
:::

::: exercise exr:perm-randomized-level {level=3}
具有$n = 9$的双侧符号检验有显著性水平$0.039$和$0.180$（@pit:perm-discrete-level）。

1. 求$\gamma$，使得检验在拒绝$S \in \{0, 1, 8, 9\}$时，对$S \in \{2, 7\}$的犯错概率为$\gamma$，其显著性水平恰好为$0.05$。
2. 证明对于每一个$\alpha$和每一个$n$，都存在这种类型的随机化检验（@def:hyt-randomized）。
3. 两位分析师用相同的数据，借助这个检验却可能得出不同的结论。讨论：为了得到精确的显著性水平，付出这样的代价是否值得。
:::

::: exercise exr:perm-are-laplace {level=3}
使用@prop:perm-are-sign和@eq:perm-are-wilcoxon。

1. 对于拉普拉斯密度$f(x) = \frac12 e^{-|x|}$，证明：符号检验相对于$t$检验的效率为 2，Wilcoxon 检验的效率为$\frac32$。
2. 对于在$[-\frac12, \frac12]$上的均匀密度，证明两种效率分别为$\frac13$和1。
3. 对于@chk:perm-efficiency的逻辑密度，$\int f^2 = \frac16$。求威尔科克森检验的效率。
:::

::: exercise exr:perm-wilcoxon1945 {level=4 source=wilcoxon1945}
威尔科克森给出了适用于两个等容量样本$n$的秩和检验，并通过计数 [@wilcoxon1945] 求出了它的零假设分布。

1. 证明其中一个样本的秩和的零分布关于$\frac{n(2n+1)}{2}$对称。
2. 对于$n = 5$，从10个等级中选出5个等级的子集，其和最多为17，以及最多为19。求单侧p值。
3. 威尔科克森把并列值赋予它们秩的平均值。证明中秩保持所有秩之和$\frac{N(N+1)}{2}$不变，并且降低了单个数值的秩的方差。
:::

::: exercise exr:perm-mann-whitney {level=4 source=mann1947}
Mann 和 Whitney 通过递推求出了样本量不等时$U$的零假设分布，并证明了$U$渐近服从正态分布 [@mann1947]。设$H_0$下$p_{m,n}(u) = P(U = u)$成立，且$U = \#\{(i, j) : X_i < Y_j\}$。

1. 视$N = m + n$的最大值属于$X$还是$Y$分别讨论，以证明
$$ p_{m,n}(u) = \frac{m}{N} \, p_{m-1,n}(u) + \frac{n}{N} \, p_{m,n-1}(u - m) . $$
2. 利用递推关系并对$N$作归纳，证明$E U = \frac{mn}{2}$和$\operatorname{Var} U = \frac{mn(N+1)}{12}$。
3. 将此递推关系与@alg:perm-rank-sum-null中的递推关系进行比较。
:::

::: exercise exr:perm-hodges-lehmann-source {level=4 source=hodges1956}
霍德斯和莱曼证明了@thm:perm-hodges-lehmann-bound的界限，并询问效率最大可以达到多大[@hodges1956]。

1. 设 $f_c = (1 - \varepsilon)\varphi + \varepsilon \varphi_c$，其中 $\varphi$为标准正态密度，$\varphi_c(x) = \frac1c \varphi(\frac xc)$和$0 < \varepsilon < 1$。证明 $\int f_c^2 \ge \frac{(1 - \varepsilon)^2}{2\sqrt\pi}$。
2. 推导可知，威尔科克森检验相对于$t$检验的效率在$c \to \infty$时趋于无穷大。
3. 证明威尔科克森检验相对于符号检验的效率为$\frac{3 (\int f^2)^2}{f(0)^2}$，并求出在正态分布和均匀分布情况下的该效率。
:::

## 讨论

- 秩检验会丢弃数值的大小，只保留其顺序。讨论一个研究中数值的大小至关重要，以至于使用秩检验会误导；另一个研究中，仅顺序是可信赖的。
- 萨拉豆类的排列检验基于她对植物的随机选择。如果她把肥料施加在距离窗户最近的4株植物上，情况会发生什么变化？
- 两个相同数据的检验得到 p 值分别为 0.041 和 0.075。小组讨论报告应如何表述，以及为何在查看数据之前必须说明所用的检验方法。
