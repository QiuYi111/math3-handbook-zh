---
title: 练习
---

::: exercise exr:kkc-two-or-one {level=1}
设$\mathcal{F}$是$\{1, 2, 3\}$的子集中包含$\{1, 2\}$或$\{3\}$的上集。将$\mu_p(\mathcal{F})$表示为多项式，并求$p_c(\mathcal{F})$到四位小数。在每个$p$处找出最便宜的覆盖，并计算$q(\mathcal{F})$。
:::

::: exercise exr:kkc-triangles {level=1}
设$X$为$K_4$的$6$条边，设$\mathcal{F}$为$[4]$上含三角形的图组成的上集。求在$p = 1/2$处代价为$1/2$的覆盖，以及在$p = 1/4$处代价为$1/2$且含$2$个成员的覆盖。证明$q(\mathcal{F}) \ge 1/2$。
:::

::: exercise exr:kkc-find-sunflower {level=1}
在族$\{1, 2, 8\}$、$\{1, 3, 6\}$、$\{2, 5, 7\}$、$\{2, 6, 7\}$、$\{3, 4, 9\}$、$\{4, 7, 8\}$、$\{4, 8, 9\}$中找一个具有$3$个花瓣的太阳花。它是唯一的吗？@thm:kkc-erdos-rado是否保证大小为$3$、有$7$个集合的族中存在一个？
:::

::: exercise exr:kkc-pm-four {level=1}
证明：$K_4$的$3$个完美匹配（即@ex:kkc-three-families中$\mathcal{F}_3$的极小元）上的均匀测度是$\tau$-散射的，且$\tau = 1/\sqrt{3}$是不更小的$\tau$。@prop:kkc-spread-bound给出关于$q$和$q_f$的哪些界？将它们与$q = 1/\sqrt{6}$比较。
:::

::: exercise exr:kkc-rounds-ten {level=1}
对于$\ell = 10$，列出@sec:kkc-park-pham中各轮的界$\ell_0, \ell_1, \dots$，并求出$r$。计算$\mathbb{E}[C]$的界$\frac{1}{4} \sum_{i=1}^{r} 2^{-\ell_{i-1}}$。对于$\rho = 0.1$，比较$p' = 1 - (1 - \rho)^r$与$r \rho$。
:::

::: exercise exr:kkc-cover-cost {level=2}
设$\mathcal{F}$是非平凡上集，设$c(p)$是$\mathcal{F}$在$p$处的覆盖的最小代价。证明对每个$p \in [0, 1]$有$\mu_p(\mathcal{F}) \le c(p)$，并推出@thm:kkc-q-le-pc。证明当$\mathcal{F}$是包含固定集合$A$的集合组成的上集时，对每个$p$等号成立。
:::

::: exercise exr:kkc-rows-m {level=2}
设$m \ge 1$和$n \ge 2$，设$\mathcal{F}$是$[m] \times [n]$的子集中与每个$m$行都相交的上集。证明$1/(2n) \le q(\mathcal{F}) < 1/n$。设$L = \ln(m / \ln 2)$。证明$p_c(\mathcal{F}) \ge L/(n + L)$。对于$m = n^3$，比较$p_c(\mathcal{F}) / q(\mathcal{F})$与$\ln \ell(\mathcal{F})$。
:::

::: exercise exr:kkc-erdos-rado-most {level=2}
证明：任何由超过$w! \, (r - 1)^w$个互不相同的集合组成的族，如果每个集合至多有$w$个点，则包含具有$r$个花瓣的太阳花。给每个集合添加新点，不同集合添加不同的点，使所有集合的大小都是$w$。
:::

::: exercise exr:kkc-sunflower-graph {level=2}
设$r \ge 2$。不使用@thm:kkc-erdos-rado证明：边数超过$2 (r - 1)^2$的图有$r$条两两不相交的边，或在某个顶点处有$r$条边。证明$K_{r-1, r-1}$两者都没有。
:::

::: exercise exr:kkc-fixed-set {level=2}
设$g$是非平凡上集$\mathcal{F}$的一个弱覆盖，其成本为$c$，参数为$p$。证明$\mu_p(\mathcal{F}) \le c$，并推出@prop:kkc-fractional。对于包含固定集合$A$的上集，其中$a \ge 1$，计算$q$、$q_f$和$p_c$。
:::

::: exercise exr:kkc-lean-upset {level=2 lean=true}
在 Lean 中，设`kkcFamily`是`Fin 3`的一个子集族，其中的子集包含`{0, 1}`或`2`。证明`IsUpperSet kkcFamily`，并利用`IsUpperSet.compl`推出它的补集是一个下集。对由所有包含给定`Finset`中某个成员的集合组成的族，也做同样的证明。
:::

::: exercise exr:kkc-compute-ratio {level=2 compute=true}
画出至多含$8$个点的$50$个随机族。对每个族，用@alg:kkc-mu-p计算$\mu_p$，用@alg:kkc-critical计算$p_c$，用@alg:kkc-expectation-threshold计算$q$。打印满足$\ell \ge 2$的族的$p_c / (q \ln \ell)$。最大的比值比$46.2$低多少？
:::

::: exercise exr:kkc-fragment-uniform {level=3}
设$\mathcal{H}'$、$m$和$M_t$如@lem:kkc-fragment所述，并设$|X| = N$，但令$W$是$X$的一个均匀随机子集，其大小为$w$，并设$w + t \le N$。证明
$$ \mathbb{E}[M_t] \le \binom{m}{t} \binom{N}{w + t} \Big/ \binom{N}{w} . $$
:::

::: exercise exr:kkc-thirds {level=3}
用$\rho = 64 p$和界$\ell_i = \lfloor \ell_{i-1}/3 \rfloor$运行@thm:kkc-park-pham的证明。证明$p_c(\mathcal{F}) \le 64 \, q(\mathcal{F}) \big( \lfloor \log_3 \ell \rfloor + 1 \big)$。当$\ell$较大时，哪个界更好？
:::

::: exercise exr:kkc-hamilton-path {level=3}
设$n \ge 2$，并设$\mathcal{F}$是$[n]$上所有具有哈密顿路径的图组成的上集。证明$K_n$中哈密顿路径上的均匀测度是$(2e/n)$-spread 的，并推出$p_c(\mathcal{F}) \le 32 e \big( \lfloor \log_2 (n - 1) \rfloor + 1 \big) / n$。
:::

::: exercise exr:kkc-partite-matching {level=3}
设$k \ge 2$和$n \ge 1$。设$V_1, \dots, V_k$是互不相交的$n$个点的集合，设$X = V_1 \times \dots \times V_k$是所有可能边的集合，每条边的两个端点分别位于两部分中。设$\mathcal{F}$是由具有完美匹配的边集组成的上集。证明$p_c(\mathcal{F}) \le 16 (e/n)^{k-1} \big( \lfloor \log_2 n \rfloor + 1 \big)$。
:::

::: exercise exr:kkc-epsilon {level=4}
设$0 < \varepsilon \le 1$，设$\mathcal{F}$是非平凡上集，并设$p = 16 \, \varepsilon^{-2} q(\mathcal{F}) \big( \lfloor \log_2 \ell \rfloor + 1 \big)$。证明当$p \le 1$时$\mu_p(\mathcal{F}) \ge 1 - \varepsilon$。在@thm:kkc-park-pham的证明中修改$\rho$。
:::

::: exercise exr:kkc-duality {level=4 source=frankston2021}
设$\mathcal{F}$是非平凡上集，且不是弱$p$-小的。用线性规划对偶性证明：它的极小元支撑着一个$(2p)$-spread 测度。设$\tau^*$是使极小元支撑一个$\tau$-spread 测度的所有$\tau$的下确界。推出$q_f(\mathcal{F}) \le \tau^* \le 2 q_f(\mathcal{F})$。
:::
