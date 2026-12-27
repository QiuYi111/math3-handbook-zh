---
title: 练习
---

在这些练习中，$M$是ZFC的可数传递模型。

::: exercise exr:pcar-finite {level=1}
设$\mathbb{P}$是长度至多$3$的所有零一序列组成的偏序集，较长的序列更强。

1. 最大反链有多大？对哪些无穷基数$\theta$，$\mathbb{P}$具有$\theta$-cc？
2. 设$\mathbb{Q}$是任意具有$\omega$-cc的偏序集。证明每个条件都有扩展$q$，使得$q$的所有扩展两两相容。
3. 证明：如果$\mathbb{Q} \in M$在$M$中具有$\omega$-cc，那么$\mathbb{Q}$上关于$M$的每个通用滤子都属于$M$。
:::

::: exercise exr:pcar-closed-antichain {level=1}
设$\mathbb{P}$是无原子的$\sigma$-闭偏序集。证明$\mathbb{P}$有一个大小为$2^{\aleph_0}$的反链。（对零一序列$s$构造条件$p_s$。）由此得出：无原子的$\sigma$-闭偏序集都不具有ccc。
:::

::: exercise exr:pcar-powers {level=1}
设$M[G]$是@ex:pcar-aleph-three在GCH模型$M$上的扩张。求$M[G]$中的$2^{\aleph_1}$、$2^{\aleph_2}$和$2^{\aleph_3}$。哪些无穷基数$\mu$满足$\mu \le \aleph_4$，使得$2^\mu = \mu^+$在$M[G]$中成立？
:::

::: exercise exr:pcar-countable-product {level=1}
设$\mathbb{P}, \mathbb{Q} \in M$是可数无原子偏序集，且$G \times H$在$\mathbb{P} \times \mathbb{Q}$上关于$M$通用。证明$\mathbb{P} \times \mathbb{Q}$具有ccc，并且对某个关于$M$的柯恩实数$c$，有$M[G][H] = M[c]$。
:::

::: exercise exr:pcar-theta-necessary {level=2}
设$2^{\aleph_0} \ge \aleph_2$。对每个$x \in 2^\omega$，令$A_x = \{x \restriction n : n < \omega\}$。证明这些可数集里任取三个都不构成Δ-系统。所以对于$\kappa = \omega_1$和$\theta = \omega_2$，@thm:pcar-delta-system中的条件$|\alpha|^{<\kappa} < \theta$不能省略。
:::

::: exercise exr:pcar-suslin-branch {level=2}
设$\mathbb{P} \in M$在$M$中是$\sigma$-闭的，设$T \in M$是$M$中一个层次可数的、高为$\omega_1$的树，并且$T$在$M$中没有共尾分支。证明当$G$在$\mathbb{P}$上关于$M$通用时，$T$在$M[G]$中没有共尾分支。因此，$M$中的Suslin树在$M[G]$中没有不可数分支。（假设$p$强制$\dot{b}$是一个共尾分支。证明每个$q \le p$都有两个扩展，它们强制$\dot{b}$中同一层次的不同节点。然后用@exr:pcar-closed-antichain的想法。）
:::

::: exercise exr:pcar-sigma-stationary {level=2}
设$\mathbb{P}$在$M$中是$\sigma$-闭的，且$S \in M$是$M$中$\omega_1$的平稳子集。不用初等子模型，证明$S$在$M[G]$中是平稳的。为此，令$p$强制$\dot{C}$是$\check{\omega}_1$中的闭无界集。构造一个在$p$之下的递减序列$(p_\alpha)_{\alpha < \omega_1}$和一个递增连续的序数序列$(\gamma_\alpha)_{\alpha < \omega_1}$，使得对每个$\alpha > 0$，都有$p_\alpha \Vdash \check{\gamma}_\alpha \in \dot{C}$。
:::

::: exercise exr:pcar-chain-union {level=2}
$M$中的序数组成的集合是一个可数极限序数。选取$M$中的基数$\delta_0 < \delta_1 < \dots$，使它们在其中有共尾。令$M_0 = M$，令$M_{n + 1} = M_n[G_n]$，其中$G_n$是关于$\operatorname{Fn}(\omega, \delta_n)$在$M_n$上的通用滤子。证明：$M$的任何通用扩张$M[H]$都不包含所有$M_n$的并。
:::

::: exercise exr:pcar-no-amalgam {level=2}
构造$M$上关于兰兰和本的柯恩实数$c$和$d$，使得没有与$M$具有相同序数的ZFC传递模型$N$同时包含这两个实数。（令$z \subseteq \omega$编码$\omega$的一个良序，其序型是$M$之外的最小序数。让$c$在一段位点上与稠密集相交而$d$在该处为零，然后互换两者的角色。标出每一段的终点，并在那里写下$z$的下一位数字。）
:::

::: exercise exr:pcar-cohen-knaster {level=2}
1. 若条件集$C$的每个有限子集$C$都有公共扩展，则称该条件集是*中心*的。证明：若一个偏序集是可数多个中心集的并，则它具有 Knaster 性质。
2. 用同样的方法证明$\operatorname{Fn}(\omega, 2)$具有 Knaster 性质。
3. 用同样的方法（不用 Δ-系统引理）证明$\operatorname{Fn}(2^\omega, 2)$具有该性质。（$2^\omega$的有限多个不同点有彼此不相交的邻域$N_s$，其中$N_s$是以$s$开头的$x$的集合。）
:::

::: exercise exr:pcar-collapse-cohen {level=2}
设$G$在$\operatorname{Fn}(\omega, \omega_1)^M$上关于$M$是通用的，并设$g = \bigcup G$。对每个序数$\alpha < \omega_1^M$，都有$\omega \cdot \xi + k$与$k < \omega$如下定义。若该$k$在$\alpha = g(n)$处为偶数，令$c(n) = 0$；若为奇数，令$c(n) = 1$。证明$c$是关于$M$的科恩实数。$M[c] = M[G]$是否成立？
:::

::: exercise exr:pcar-levy-homogeneous {level=2}
设$\kappa$是正则无限基数，且$\theta > \kappa$。证明$\operatorname{Col}(\kappa, {<}\theta)$是弱齐次的（@def:fpos-homogeneous）。（移动列即可。）
:::

::: exercise exr:pcar-least-theta {level=3 source=erdostarski1943}
设$\mathbb{P}$是偏序集，$s(\mathbb{P})$是最小的基数$\theta$，使得不存在大小为$\theta$的反链。假设$s(\mathbb{P})$是无限的。我们证明它既是正则的，又是不可数的。对$p \in \mathbb{P}$，设$s(p)$是全体$q \le p$所成偏序集的同一数。若对所有$q \le p$都有$s(q) = s(p)$，则称$p$是*稳定的*。

1. 证明稳定条件是稠密的。设$W$是稳定条件组成的极大反链。
2. 设$s = s(\mathbb{P})$是奇异的，或$\omega$。假设对某个$p \in W$有$s(p) = s$。在$p$之下构造一个大小为$s$的反链。
3. 假设对所有$p \in W$都有$s(p) < s$。若$s = \omega$，则得出矛盾。若$s$是奇异的，证明这些数的上确界是$s$，并再次构造一个大小为$s$的反链。
:::

::: exercise exr:pcar-shooting-complement {level=3}
设$S \in M$满足：$S$和$\omega_1 \setminus S$在$M$中是平稳的；并设$G$在$\mathbb{C}_S^M$上关于$M$是通用的。

1. 设$X$如@def:pcar-proper中对于$\mathbb{P} = \mathbb{C}_S$的情形，且满足$\delta_X \notin S$。直接证明$X$没有主条件。
2. 证明$M$中的每个平稳集$S' \subseteq S$在$M[G]$中也是平稳的。
3. 由此推出：集合$S' \in M$（满足$S' \subseteq \omega_1$）在$M[G]$中平稳，当且仅当$S' \cap S$在$M$中平稳。
:::

::: exercise exr:pcar-sigma-size {level=3}
假设连续性假设（CH）。设$\mathbb{P}$为一个无原子的$\sigma$-闭合偏序集，其基数为$\aleph_1$。证明$\operatorname{RO}(\mathbb{P})$与$\operatorname{RO}(\operatorname{Fn}(\omega_1, 2, \omega_1))$同构。（令$\mathbb{T}$为从$\beta$到$\omega_1$的所有函数的集合，其中$\beta < \omega_1$是$0$或一个后继序数，较长的函数更强。构造一个稠密嵌入$i: \mathbb{T} \to \mathbb{P}$。令$\mathbb{P} = \{p_\alpha : \alpha < \omega_1\}$，并确保每个$i(s)$满足$\operatorname{dom}(s) = \alpha + 1$时，要么在$p_\alpha$之下，要么与之不相容。连续性假设在哪里被使用？
:::

::: exercise exr:pcar-not-proper {level=4 source=fengjech1998}
本练习给出一个不破坏$\omega_1$中任何平稳集、但不是恰当的偏序集。设$T$和$T'$是$\{\delta < \omega_2 : \operatorname{cf} \delta = \omega\}$中两个不相交的平稳集；由[@jech2003第8章]可知这样的集合存在。设$\mathbb{P}$是全体带最大元素的可数闭集$c \subseteq T$以及$\emptyset$组成的集合，按端延拓排序。

1. 证明对每个$\beta < \omega_2$，$\{c : \max c > \beta\}$是稠密的。
2. 设$\theta$很大。证明存在大小为$\aleph_1$的$N \preccurlyeq H(\theta)$，满足$T, \mathbb{P} \in N$、$\omega_1 \subseteq N$和$\delta = N \cap \omega_2 \in T'$。取可数的$X \preccurlyeq N$，满足$T, \mathbb{P} \in X$和$\sup(X \cap \omega_2) = \delta$。证明$X$没有主条件。
3. 设$S \subseteq \omega_1$是平稳的，且设$p$迫使$\dot{C}$是$\check{\omega}_1$中的俱乐部。按第2部分取$N$，但要求$\delta \in T$且$p$，并在$N$中包含足够多的$\dot{C}$。将$N$写成连续递增的可数$X_\xi \preccurlyeq N$链的并，其中$\xi < \omega_1$且$\sup(X_0 \cap \omega_2) = \delta$。找一个满足$X_\xi \cap \omega_1 = \xi$的$\xi \in S$，并为这个$X_\xi$构造主条件。
4. 由此推出$\mathbb{P}$保持$\omega_1$以及$\omega_1$的所有平稳子集，并且它不是恰当的。
:::

::: exercise exr:pcar-seven {level=2 compute=true}
设$\mathcal{F}$是$\{0, \dots, 6\}$的全体三元素子集。对根的每一种可能大小，求$\mathcal{F}$中最大的 Δ-系统：先手算，再用程序算。@alg:pcar-delta能找到最大的吗？
:::

::: exercise exr:pcar-lean {level=2 lean=true}
对$\theta = \omega_1$和可数序数$\alpha$，@thm:pcar-cc证明中的集合$U$是可数多个可数集的并。在 Lean 中用 Mathlib 证明这样的集合$U \subseteq \omega_1$在$\omega_1$中有上界。Mathlib 将序数$\omega_1$写作`Ordinal.omega 1`。
:::

## 谈谈它

- 两位朋友意见不同。一位说：“在$\omega_2^M$崩溃之后，才是真正的$\omega_1$。”另一位认为$\omega_1^M$从未是不可数的，因为$M$是可数的。你会对他们说什么？
- *讲授。* 借助@fig:pcar-spectrum的两行，说明链条件为什么保护大基数，而闭性保护小基数。
- 为何链条件是关于模型与偏序集的一对陈述，而非仅关于偏序集本身？
- 项目：选三个偏函数偏序集，对每个偏序集画出$M$的基数、空隙以及$M[G]$中的名称，先在 GCH 下，再在$2^{\aleph_0} = \aleph_5$下。
