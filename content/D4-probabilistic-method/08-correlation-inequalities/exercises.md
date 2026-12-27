---
title: 练习
---

::: exercise exr:corr-list-upsets {level=1}
列出$\mathcal{P}([2])$的所有上集。其中哪些也是下集？
:::

::: exercise exr:corr-harris-g3 {level=1}
在$G(3, p)$中，设$A$为图至少有一条边的事件，$B$为图至少有两条边的事件。求$\mathbb{P}_p(A)$、$\mathbb{P}_p(B)$和$\mathbb{P}_p(A \cap B)$，并验证@thm:corr-harris。对哪些$p$，差额$0$？
:::

::: exercise exr:corr-daykin-check {level=1}
对$\mathcal{A} = \{\{1\}, \{2\}\}$和$\mathcal{B} = \{\{1\}, [2]\}$检查@eq:corr-daykin。找出两个非空族，使@eq:corr-daykin取等号。
:::

::: exercise exr:corr-tree-edges {level=1}
完全图$K_4$有$16$棵生成树。从中均匀随机选一棵，记为$T$。对一条边$e$，求$\mathbb{P}(e \in T)$。对两条共用顶点的边，以及对两条不相交的边，分别求$\mathbb{P}(e \in T, \, f \in T)$，并与@prop:corr-spanning-tree比较。
:::

::: exercise exr:corr-conditioning {level=2}
设$Q$是图在$[n]$上的一个递增性质，$R$是一个递减性质，且满足$\mathbb{P}_p(R) > 0$。证明$\mathbb{P}_p(Q \mid R) \le \mathbb{P}_p(Q)$。推得，一个平面$G(n, p)$连通的可能性不超过$G(n, p)$本身。
:::

::: exercise exr:corr-product-mixed {level=2}
设$\mathcal{U}_1, \dots, \mathcal{U}_k$是子集族上的上集，$\mathcal{D}_1, \dots, \mathcal{D}_l$是子集族上的下集，两者都是$[n]$的子集族，且$k, l \ge 1$。设$\mathcal{I}$为这$k + l$个族族的交集。证明$\mu_p(\mathcal{I}) \le \mu_p(\bigcap_i \mathcal{U}_i) \, \mu_p(\bigcap_j \mathcal{D}_j)$，并说明$\mu_p(\mathcal{I}) \le \prod_i \mu_p(\mathcal{U}_i) \prod_j \mu_p(\mathcal{D}_j)$可能不成立。
:::

::: exercise exr:corr-daykin-downsets {level=2}
设$\mathcal{A}$和$\mathcal{B}$是$[n]$的子集族的下集。证明$\mathcal{A} \wedge \mathcal{B} = \mathcal{A} \cap \mathcal{B}$，并由@cor:corr-daykin推导出$|\mathcal{A}| \, |\mathcal{B}| \le 2^n \, |\mathcal{A} \cap \mathcal{B}|$。
:::

::: exercise exr:corr-product-lsm {level=2}
设$\mu$是$\mathcal{P}([n])$上的概率测度，对每个$S$都有$\mu(S) > 0$，且对所有$S, T$都在@eq:corr-lsm中取等号。证明：存在$p$，使每个$p_i$都在$(0, 1)$中，并满足$\mu = \mu_p$。
:::

::: exercise exr:corr-holley-monotone {level=2}
设 $p, q \in [0, 1]^n$ 对每个 $i$ 成立 $p_i \le q_i$。证明 $\mu_1 = \mu_p$ 和 $\mu_2 = \mu_q$ 满足 @eq:corr-holley，并推得对每个上集 $\mathcal{U}$ 有 $\mu_p(\mathcal{U}) \le \mu_q(\mathcal{U})$。
:::

::: exercise exr:corr-bk-example {level=2}
设$n = 3$，设$\mathcal{A}$为与$\{1, 2\}$相交的集合族，$\mathcal{B}$为与$\{2, 3\}$相交的集合族。求$\mathcal{A} \square \mathcal{B}$。在$p_1 = p_2 = p_3 = p$下，将$\mu_p(\mathcal{A} \square \mathcal{B})$分别与$\mu_p(\mathcal{A}) \, \mu_p(\mathcal{B})$和$\mu_p(\mathcal{A} \cap \mathcal{B})$比较。
:::

::: exercise exr:corr-compute {level=2 compute=true}
对$n = 2, \dots, 12$，在$\mathcal{P}([n])$上随机抽取$100$对递增函数，并为每对抽取一个随机乘积测度。用@alg:corr-exact-mean计算每个差额$\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g]$，并报告最小值和最大值。然后对$n \le 6$上的随机对数超模测度，用@alg:corr-check-four检验@thm:corr-four-functions。
:::

::: exercise exr:corr-lean {level=2 lean=true}
在 Lean 中用 Mathlib 陈述并证明：对`Finset (Fin n)`上的两个下集$\mathcal{A}, \mathcal{B}$，有`#𝒜 * #ℬ ≤ 2 ^ n * #(𝒜 ∩ ℬ)`。使用`IsLowerSet.le_card_inter_finset`。
:::

::: exercise exr:corr-harris-chains {level=3}
设 $m \ge 1$，设 $X_1, \dots, X_n$为取值于 $\{0, 1, \dots, m\}$的独立随机变量。设 $f, g \colon \{0, \dots, m\}^n \to \mathbb{R}$在每个坐标上是递增的。通过关于 $n$的归纳法证明 $\mathbb{E}[f(X) g(X)] \ge \mathbb{E}[f(X)] \, \mathbb{E}[g(X)]$，如同证明 @thm:corr-harris的过程一样。
:::

::: exercise exr:corr-four-sublattice {level=3}
设$\mathcal{L} \subseteq \mathcal{P}([n])$对并和交封闭。设$\alpha, \beta, \gamma, \delta \colon \mathcal{L} \to [0, \infty)$对所有$S, T \in \mathcal{L}$满足@eq:corr-four-hyp。证明@eq:corr-four对所有$\mathcal{A}, \mathcal{B} \subseteq \mathcal{L}$成立。由此推出$\mathcal{L}$上对数超模测度的 FKG 不等式。
:::

::: exercise exr:corr-holley-to-fkg {level=3}
设$\mu$是$\mathcal{P}([n])$上的对数超模概率测度，设$f, g$递增，且满足$g \ge 0$和$\mathbb{E}[g] > 0$。对$\mu_1 = \mu$和$\mu_2 = \mu g / \mathbb{E}[g]$应用@thm:corr-holley，推出@thm:corr-fkg。
:::

::: exercise exr:corr-kleitman-sharp {level=3}
设$n \ge 1$，$k > n$。求$k$个$[n]$的子集构成的相交族之并的最大大小。
:::

::: exercise exr:corr-fkg-paper {level=4 source=fortuin1971}
阅读 Fortuin、Kasteleyn 和 Ginibre 的论文。他们陈述了有限分配格上的一个不等式。从@exr:corr-four-sublattice和 Birkhoff 定理出发证明这一形式：每个有限分配格都同构于一个对并和交封闭的集合族。
:::

::: exercise exr:corr-ahlswede-paper {level=4 source=ahlswede1978}
阅读 Ahlswede 与 Daykin 的论文，并将他们的证明与@thm:corr-four-functions的证明作比较。然后设$\mathcal{A}$是$[n]$的子集族，设$\mathcal{A} - \mathcal{A}$是由满足$S \setminus T$且$S, T \in \mathcal{A}$的集合组成的族。证明$|\mathcal{A} - \mathcal{A}| \ge |\mathcal{A}|$。
:::
