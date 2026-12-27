---
title: 练习
---

::: exercise exr:fil-directed-which {level=1}
哪些是定向集？

1. $\mathbb{Z}$，按通常顺序。
2. $\{ 1, 2, 3 \}$的至多含两个元素的子集，按包含关系排序。
3. $\mathbb{R}$的非空开集，且当$V \subseteq U$时$U \le V$。
4. $\mathbb{R} \setminus \{ 0 \}$，且当$|x| \le |y|$时$x \le y$。
:::

::: exercise exr:fil-tails {level=1}
写出$\mathbb{R}$中下列各序列的尾滤子，并说明它们是否收敛。

1. $x_n = 1/n$.
2. 对每个$n$，$x_n = 5$。
3. $0, 1, 0, 1, \dots$
:::

::: exercise exr:fil-finite-nbhd {level=1}
设$X = \{ a, b, c \}$赋予拓扑$\{ \emptyset, \{ a \}, \{ a, b \}, X \}$。把邻域滤子$\mathcal{N}(a)$、$\mathcal{N}(b)$、$\mathcal{N}(c)$写成主滤子（@def:club-principal）。点$a$处的主超滤子收敛到哪些点？
:::

::: exercise exr:fil-open-nets {level=2}
证明：空间$X$中的集合$U$是开集，当且仅当每个收敛于$U$中一点的网都最终落在$U$中。再用它重新证明：保持所有网的极限的映射是连续的。
:::

::: exercise exr:fil-unique-limit {level=2}
证明：在豪斯多夫空间中，一个网至多有一个极限。然后令$\mathbb{R}_c$为可数补集直线，并像证明@thm:fil-hausdorff-nets一样，构造一个收敛于$0$和$1$的网。
:::

::: exercise exr:fil-image-ultra {level=2}
证明@prop:fil-image-ultrafilter。证明点$a$处的主超滤子的像，是点$f(a)$处的主超滤子。
:::

::: exercise exr:fil-riemann {level=2}
设$f(x) = x$定义在$[0, 1]$上，$S(P) = \sum_i s_i (t_i - t_{i-1})$是带标记划分$P$（@sec:fil-nets）的黎曼和。

1. 证明$|S(P) - \tfrac12| \le \tfrac12 \max_i (t_i - t_{i-1})$。（把每个标记与其所在区间的中点比较。）
2. 证明以带标记划分为指标、按细化关系排序的网$(S(P))$收敛于$\tfrac12$。
3. 设$g$在有理数上为$1$，在其他数上为$0$。证明$g$的黎曼和网没有极限。
:::

::: exercise exr:fil-cocountable-net {level=2}
设$D$是$\mathbb{R}$的可数子集族，按包含关系排序。对每个$C \in D$选一点$x_C \in [0, 1] \setminus C$。证明$D$是有向集，且网$(x_C)_{C \in D}$在可数补集直线$\mathbb{R}_c$中收敛到$\mathbb{R}$的每一点。
:::

::: exercise exr:fil-universal-sequence {level=2}
证明普遍序列从某个指标起恒定。（若序列的每个值都只出现有限次，就选取$n_1 < n_2 < \dots$，使其值互不相同，再看由$x_{n_1}, x_{n_3}, x_{n_5}, \dots$组成的集合。）
:::

::: exercise exr:fil-lean {level=2 lean=true}
证明：在 Hausdorff 空间中，一个网至多有一个极限`tendsto_nhds_unique`。再证明：集合$s$是紧集的充要条件是，每个满足$s \in \mathcal{U}$的超滤子$\mathcal{U}$都收敛于点$s$（`isCompact_iff_ultrafilter_le_nhds`）。
:::

::: lean exr:fil-lean
:::

::: exercise exr:fil-nets-filters-proof {level=3}
1. 证明@thm:fil-nets-filters的第4部分。
2. 设$(x_d)_{d \in D}$为一个网，设$\mathcal{G}$为一个滤子，且包含其尾部滤子。设$E$为满足$(d, A)$、$A \in \mathcal{G}$和$x_d \in A$的数对集合，当$(d, A) \le (d', A')$成立时，若$d \le d'$且$A' \subseteq A$。证明$E$是定向的，且$y_{(d, A)} = x_d$是子网，其尾部滤子为$\mathcal{G}$。
:::

::: exercise exr:fil-compact-proof {level=3}
证明@thm:fil-compact-ultrafilters的第3条蕴含第1条。（设$\mathcal{C}$是具有有限交性质的闭集族。把它生成的滤子扩张为超滤子，并用@thm:tcpt-fip。）
:::

::: exercise exr:fil-universal-subnet {level=3}
用@exr:fil-nets-filters-proof和@thm:club-ultrafilter-exists证明每个网都有通用子网。然后证明：空间紧致，当且仅当其中每个通用网都收敛。
:::

::: exercise exr:fil-arens {level=3 source=arens1950}
Arens 空间$X$的点为$\infty$、$a_n$和$a_{n, m}$，其中$n, m \ge 1$。集合$U \subseteq X$为开集的条件是：若$a_n \in U$，则对充分大的$m$，有$a_{n, m} \in U$；若$\infty \in U$，则对充分大的$n$，有$a_n \in U$。

1. 验证这些集合构成一个拓扑。
2. 令$A$为所有点$a_{n, m}$组成的集合。证明$\infty \in \overline{A}$，且$A$中不存在点列收敛到$\infty$。
3. 证明$X$是序列空间。
4. 推出$X$不是第一可数的。
:::

::: exercise exr:fil-product-convergence {level=3}
设 $X = \prod_i X_i$，其投影为 $p_i$。

1. 证明：网 $(x_d)$ 在 $X$ 中收敛于 $x$ 当且仅当对每个 $i$ 都有 $p_i(x_d) \to p_i(x)$。
2. 证明：一个滤子$\mathcal{F}$在$X$上收敛于$x$当且仅当$p_i(\mathcal{F}) \to p_i(x)$对每个$i$成立。
:::

::: exercise exr:fil-moore-smith {level=4 source=moore1922}
阅读 Moore 和 Smith [@moore1922] 论文的前几节。写出他们对有向系统的定义，并与@def:fil-directed-set比较。然后证明实数的网的柯西判别法：网$(x_d)$在$\mathbb{R}$中收敛，当且仅当对每个$\varepsilon > 0$，存在$d_0$，使得对所有$d, e \ge d_0$都有$|x_d - x_e| < \varepsilon$。
:::

::: exercise exr:fil-cartan {level=4 source=cartan1937}
阅读 Cartan 1937年的两篇笔记@cartan1937。将他的滤子定义与@def:club-filter比较，将滤子收敛的定义与@def:fil-filter-limit比较。然后用超滤子证明：紧空间的连续像是紧的。
:::
