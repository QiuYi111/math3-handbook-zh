---
title: 练习
---

在这些练习中，$M$是ZFC的一个可数传递模型。我们用$\mathfrak{c}$表示$2^{\aleph_0}$。

::: exercise exr:itma-smaller {level=1}
设$\lambda < \kappa$是无穷基数。

1. 为什么$\mathrm{MA}(\kappa)$能推出$\mathrm{MA}(\lambda)$？
2. 假设$\mathrm{MA}(\kappa)$成立。设$p$是 ccc 偏序集中的一个条件，设$\mathcal{D}$是至多$\kappa$个稠密集的集合。证明存在一个滤子，它包含$p$且与每个$D \in \mathcal{D}$相交。
:::

::: exercise exr:itma-collapse {level=1}
找出$\operatorname{Fn}(\omega, \omega_1)$的$\aleph_1$个稠密子集，使得没有滤子与它们全部相交。@def:itma-ma中缺少了哪条假设？
:::

::: exercise exr:itma-four {level=1}
找出一个由四个自然数集合组成的几乎不相交族，其中任意两个成员恰有一个公共元素，且没有三个成员有公共元素。再找出一个集合，它与其中两个成员的交集是有限的，与另两个成员的交集是无限的。
:::

::: exercise exr:itma-aleph-one {level=1}
假设$\mathrm{MA}$和$\mathfrak{c} = \aleph_2$。设$X$为$\aleph_1$个实数构成的集合，设$f: \mathbb{R} \to \mathbb{R}$为任意函数。证明$f[X]$的测度为零，且是贫集。
:::

::: exercise exr:itma-closed {level=2}
我们能否用“每个递减序列$p_0 \ge p_1 \ge \dots$都有下界”这一条件来替代马丁公理中的ccc条件？

1. 在ZFC中证明：如果$\mathbb{P}$具有这一性质，且$\mathcal{D}$是由$\aleph_1$个稠密集组成的族，则存在一个滤子，与每个$D \in \mathcal{D}$相交。
2. 找出一个具有这一性质的偏序集，以及$\aleph_2$个稠密集，使得不存在这样的滤子。
:::

::: exercise exr:itma-boolean {level=2}
假设命题$\mathrm{MA}(\kappa)$对所有偏序集$\mathbb{B} \setminus \{0\}$成立，其中$\mathbb{B}$是完备布尔代数。证明$\mathrm{MA}(\kappa)$。（使用@lem:itma-small和@thm:fpos-completion。）
:::

::: exercise exr:itma-centered {level=2}
假设$\mathrm{MA}(\aleph_1)$。

1. 设$Y$是ccc偏序集的不可数子集。证明$Y$有一个不可数子集$Z$，使得$Z$中任意有限多个元素都有公共延拓。
2. 设 $(\mathbb{P}_i)_{i \in I}$ 是一个ccc偏序集族。*有限支持积* 由定义在有限集合 $s \subseteq I$ 上的函数 $p$ 与 $p(i) \in \mathbb{P}_i$ 构成。若 $p' \le p$ 当且仅当 $\operatorname{dom}(p) \subseteq \operatorname{dom}(p')$ 且对所有 $i \in \operatorname{dom}(p)$ 有 $p'(i) \le p(i)$，则证明其具有ccc性质。
:::

::: exercise exr:itma-dominate {level=2}
假设$\mathrm{MA}(\kappa)$，并设$F \subseteq \omega^\omega$至多有$\kappa$个元素。找出一个偏序集，其条件是形如$(s, E)$的对，其中$s$是有限序列，$E \subseteq F$是有限集，并利用它得到一个$g$，使得对所有$f \in F$都有$f \le^* g$。不得使用第9.8节。
:::

::: exercise exr:itma-check-product {level=2}
设$\mathbb{P}, \mathbb{Q} \in M$是偏序集。

1. 证明$(p, q) \mapsto (p, \check{q})$是从$\mathbb{P} \times \mathbb{Q}$到$\mathbb{P} * \check{\mathbb{Q}}$的同构。
2. 设$\dot{\mathbb{Q}}$是另一个名称，满足$\mathbb{1} \Vdash \dot{\mathbb{Q}} = \check{\mathbb{Q}}$且具有相同的序，并设所有$\check{q}$都在它的定义域中。证明该映射是到$\mathbb{P} * \dot{\mathbb{Q}}$的稠密嵌入。为什么它一般不是满射？
:::

::: exercise exr:itma-limit-cohen {level=2}
设$\mathbb{P}_\omega$是$\dot{\mathbb{Q}}_n$的有限支撑迭代，其中$n \in \omega$。假设每个$\dot{\mathbb{Q}}_n$都被迫具有两个不相容的元素。设$\dot{a}_n, \dot{b}_n$是这种元素的名称。设$G$是关于$\mathbb{P}_\omega$的脱殊集，若$\dot{a}_n$的值属于$H_n$，则令$c(n) = 1$；否则令$c(n) = 0$。证明$\{p \in \operatorname{Fn}(\omega, 2) : p \subseteq c\}$是$M$上的脱殊滤子。因此，$M[G]$在$M$上有一个科恩实数。
:::

::: exercise exr:itma-not-maximal {level=2}
1. 证明：$\omega$上的可数无限几乎不相交族不是极大的：我们还能加入一个无限集。
2. 假设$\mathrm{MA}$。证明$\omega$上的每个无限极大几乎不相交族的大小都是$\mathfrak{c}$。
:::

::: exercise exr:itma-weak-power {level=2}
1. 证明$\mathrm{MA}$蕴含$2^{<\mathfrak{c}} = \mathfrak{c}$。
2. 证明@thm:itma-solovay-tennenbaum中关于$\kappa$的两个假设都是必要的：如果$M$的一个ccc扩张满足$\mathrm{MA}$和$2^{\aleph_0} = \kappa$，那么$\kappa$在$M$中是正则的，且$2^{<\kappa} = \kappa$在$M$中成立。
:::

::: exercise exr:itma-luzin {level=3}
假设$\mathrm{MA}$。证明存在集合$X \subseteq \mathbb{R}$，满足$|X| = \mathfrak{c}$，使得对每个贫集$N$都有$|X \cap N| < \mathfrak{c}$。（可数多个闭集的并所构成的贫集共有$\mathfrak{c}$个。）
:::

::: exercise exr:itma-special {level=3}
假设$\mathrm{MA}(\aleph_1)$，设$T$是Aronszajn树。我们证明$T$是特殊的：它是可数多个反链的并。设$\mathbb{S}$是从$T$到$\omega$的有限部分函数$p$组成的偏序集，其中对$\operatorname{dom}(p)$中所有$s <_T t$都有$p(s) \ne p(t)$，按$\supseteq$排序。

1. 证明：若$\mathbb{S}$具有ccc，则$T$是特殊的。
2. 假设$\mathbb{S}$不具有ccc。找出$n \ge 1$及两两不交的集合$\{x^\alpha_1, \dots, x^\alpha_n\} \subseteq T$（$\alpha < \omega_1$），使得对所有$\alpha < \beta$，都存在$i, j$满足$x^\alpha_i <_T x^\beta_j$。
3. 取$\omega_1$上的超滤子$U$，它包含所有补集可数的集合。证明存在某个$i, j$和不可数多个$\alpha$，使得$\{\beta : x^\alpha_i <_T x^\beta_j\} \in U$。在$T$中找出一个不可数链。
:::

::: exercise exr:itma-random {level=3}
设GCH在$M$中成立。先在$M$中工作。设$I = \omega_2 \times \omega$，并设$\mu$是$2^I$上的乘积测度，其中每个坐标以概率$\frac{1}{2}$取$0$或$1$。设$\mathbb{B}$为坐标生成的σ-代数中所有正测度集合构成的偏序集，按$\subseteq$排序。

1. 证明$\mathbb{B}$具有ccc，并且$|\mathbb{B}| = \aleph_2$。
2. 设$p \Vdash \dot{f} \in \omega^\omega$。找出$q \le p$和$g \in M$，使得对所有$n$都有$q \Vdash \dot{f}(n) \le \check{g}(n)$。（对每个$n$，保留有限多个可能值，并只损失少量测度。）
3. 证明在扩张中$\mathfrak{d} = \aleph_1$且$\mathfrak{c} = \aleph_2$。
:::

::: exercise exr:itma-tower {level=4 source=rothberger1948}
证明$\mathfrak{p} = \aleph_1$蕴含$\mathfrak{t} = \aleph_1$。假设$\mathfrak{p} = \aleph_1 < \mathfrak{t}$，并设$\mathcal{F} = \{B_\alpha : \alpha < \omega_1\}$具有强有限交性质且没有伪交集。

1. 为什么我们可以假设$\mathcal{F}$对有限交封闭？
2. 设$C_0 \supseteq C_1 \supseteq \dots$是一列集合，使得对每个$B \in \mathcal{F}$，$C_n \cap B$都是无限集。利用$\aleph_1 < \mathfrak{b}$找出集合$C$，使得对所有$n$都有$C \subseteq^* C_n$，且所有$C \cap B$（$B \in \mathcal{F}$）都是无限集。
3. 构造序列$(A_\alpha)_{\alpha < \omega_1}$，使得对$\alpha < \beta$都有$A_\beta \subseteq^* A_\alpha$，且$A_{\alpha + 1} \subseteq B_\alpha$。找出矛盾。
4. 对$\mathfrak{p} = \aleph_2$，证明在哪里失败？
:::

::: exercise exr:itma-wait {level=2 compute=true}
任务$(\beta, \gamma)$从步骤$\beta$起*等待*轮到自己。考察满足$\beta, \gamma < 100$的任务。

1. 计算@alg:itma-bookkeeping的最长等待时间和平均等待时间。猜测一下式中的边$n$应有的公式，并加以证明。
2. 求沿对角线$\beta + \gamma = 0, 1, 2, \dots$从$(0, d)$走到$(d, 0)$的最长等待时间。
:::

::: exercise exr:itma-lean {level=2 lean=true}
在Lean中证明`x : ℕ → Bool`的主要部分@lem:itma-branches：每条分支都是无限的，且两条不同序列的分支交集有限。`x`的分支是列表`(List.range n).map x`构成的集合。
:::

## 讨论一下

- *解释给朋友听。* 为什么马丁公理要求ccc，并要求稠密集的个数少于$2^{\aleph_0}$？
- 在$\mathbf{V} = \mathbf{L}$下存在苏氏线，而在MA下不存在。这两个公理中哪一个更接近真理？什么样的理由才算得上理由？
- *把它讲给别人听。* 在地板上画一棵五层的二叉树。两个人从根出发，靠抛硬币沿树往下走。把他们待在一起的时间与第9.9节中的数比较一下。
