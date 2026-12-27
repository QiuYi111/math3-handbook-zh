---
title: 紧性与普罗霍罗夫定理
---

在@ex:wconv-escape中，$\delta_n$的质量移出了每个有界区间。如果一族概率测度能在同一个紧集内一致地保留大部分质量，就不会这样失去质量。本节说明，这个条件——紧性——保证了收敛子列的存在：在直线上由Helly定理保证，在波兰空间中由**普罗霍罗夫定理**保证。

## 紧族

::: definition def:wconv-tight (紧性)
度量空间$S$上的一族概率测度$\Pi$称为**紧的**，如果对每个$\varepsilon > 0$，都存在紧集$K \subseteq S$，使得对所有$\mu \in \Pi$都有$\mu(K) > 1 - \varepsilon$。
:::

在$\mathbb{R}$上，紧集都包含在区间$[-a, a]$内，因此一族概率测度是紧的，当且仅当$\sup_{\mu \in \Pi} \mu(\mathbb{R} \setminus [-a, a]) \to 0$随着$a \to \infty$。其中“一族中的上确界”指对该族中所有概率测度取上确界。

::: example ex:wconv-tight-normals (参数有界的正态分布族)
设$\Pi$为满足$|m| \le 1$和$0 < s \le 1.5$的正态分布族$N(m, s^2)$。取$\varepsilon = 0.05$，$a = 1 + 1.5 \cdot 1.96 = 3.94$。若$X$服从正态分布$N(m, s^2)$，则$|X| > a$蕴含$|X - m| > 1.5 \cdot 1.96$，且后者的概率小于$0.05$。所以，对$\Pi$中的每个概率测度，$K = [-a, a]$的概率都超过$1 - \varepsilon$。当$m \in \{-1, 0, 1\}$，$s \in \{0.5, 1, 1.5\}$时，九个正态分布在$K$之外的最大质量出现在$m = \pm 1$，$s = 1.5$时，其值为$0.0255$。

分布$N(n, 1)$，$n \ge 0$构成一族不紧的概率测度。对每个$a$，取$N(n, 1)$并满足$n > a + 2$，可使$[-a, a]$小于$\Phi(-2) = 0.0228$。
:::

@fig:wconv-tight展示了紧族中的一些概率测度，以及非紧族中的一些概率测度。

::: figure fig:wconv-tight {fig=p3-wconv-tight width=1.0 panels=2}
(a) 九个正态分布$N(m, s^2)$的密度，其中$\lvert m \rvert \le 1$，$s \le 1.5$，以及区间$K = [-3.94, 3.94]$（阴影部分）；该区间包含每个分布至少$0.95$的质量。 (b) $N(n, 1)$的密度，其中$n = 0, \ldots, 4$：没有一个固定的区间能包含它们所有分布的大部分质量。
:::

矩有界推出紧性。若$\sup_{\mu \in \Pi} \int |x| \, d\mu(x) = C < \infty$，则由马尔可夫不等式得$\mu(\mathbb{R} \setminus [-a, a]) \le C / a$对所有$\mu \in \Pi$成立，且当$a \to \infty$时它趋于$0$。有限族是紧的，因为概率测度$\mu$在$\mathbb{R}$上有$\mu([-a, a]) \to 1$。

## 直线上的紧序列

::: proposition prop:wconv-tight-real (直线上的紧性)
设$\mu_n$是定义在$\mathbb{R}$上的紧概率测度序列。则存在一个子列弱收敛于某个概率测度。此外，如果所有弱收敛的子列都有相同的极限$\mu$，则$\mu_n \Rightarrow \mu$。
:::

::: proof
由Helly定理（@thm:wconv-helly），分布函数$F_{n_k}$的一个子列在$G$的每个连续点处收敛到（次概率的）分布函数$G$。设$\varepsilon > 0$，并选取$a$，使得对所有$n$有$\mu_n([-a, a]) > 1 - \varepsilon$。选取$G$的连续点$x < -a$，$y > a$。那么
$$ G(x) = \lim_k F_{n_k}(x) \le \varepsilon , \qquad G(y) = \lim_k F_{n_k}(y) \ge 1 - \varepsilon . $$
所以对每个$\varepsilon$，有$G(-\infty) \le \varepsilon$，$G(\infty) \ge 1 - \varepsilon$，并且$G$是一个分布函数。由@prop:wconv-cdf，$\mu_{n_k}$弱收敛于分布函数为$G$的概率测度。

为证明第二个命题，假设$\mu_n \not\Rightarrow \mu$。那么存在$f \in C_b(\mathbb{R})$，$\delta > 0$，以及一个子列，使得对所有$k$有$|\int f \, d\mu_{n_k} - \int f \, d\mu| \ge \delta$。这个子列是紧的，所以由第一个命题，它有一个子列弱收敛，且由假设，其极限为$\mu$。这与不等式$\delta$矛盾。
:::

第二个论断是证明弱收敛的常规方法：先证明紧性，再确定每个收敛子列的极限。第六章通过特征函数来识别极限，第七章的林德伯格-费勒定理也是用这种方法证明的。

## 普罗霍罗夫定理

度量空间$S$上的一族概率测度$\Pi$称为*相对紧的*，如果$\Pi$中的每个序列都有一个子列，弱收敛到$S$上的某个概率测度。极限不一定属于$\Pi$。回顾G1：波兰空间是可分且度量完备的空间（@def:cplt-polish）。例子有$\mathbb{R}^d$、带sup度量的空间$C[0, 1]$，以及$\mathbb{R}^{\mathbb{N}}$。

::: theorem thm:wconv-prokhorov (普罗霍罗夫定理)
设$\Pi$是度量空间$S$上的一族概率测度。

1. 若$\Pi$是紧的，则$\Pi$是相对紧的。
2. 若$S$是波兰空间且$\Pi$是相对紧的，则$\Pi$是紧的。
:::

我们分三步证明第一部分：紧空间，嵌入紧空间，再回到原空间。用于紧空间的工具是N6中的Riesz表示定理（@thm:rmk-riesz）。它说，对紧度量空间$K$，$C(K)$上的正线性泛函$\Lambda$可表示为$\Lambda f = \int f \, d\mu$，其中有限博雷尔测度$\mu$唯一。

::: proof
第一部分，第1步：紧空间。设$K$是紧度量空间，$\nu_n$是$K$上的概率测度。由N3中的Stone-Weierstrass定理，$C(K)$是可分的（@cor:sw-separable）。设$f_1, f_2, \ldots$在$C(K)$中稠密。数$\int f_j \, d\nu_n$被$\lVert f_j \rVert_\infty$界住。像@thm:wconv-helly的证明中那样，有一个对角子列$\nu_{n_k}$，使得对每个$j$，$\int f_j \, d\nu_{n_k}$收敛。对$f \in C(K)$和$\varepsilon > 0$，选取$j$，使$\lVert f - f_j \rVert_\infty < \varepsilon$。于是数列$\int f \, d\nu_{n_k}$与一个收敛序列之差不超过$\varepsilon$。所以它们构成柯西序列，并且
$$ \Lambda f = \lim_k \int f \, d\nu_{n_k} $$
对每个$f \in C(K)$都存在。泛函$\Lambda$是线性的，对$f \ge 0$有$\Lambda f \ge 0$，并且$\Lambda 1 = 1$。由@thm:rmk-riesz，存在$K$上的测度$\nu$，满足$\Lambda f = \int f \, d\nu$和$\nu(K) = \Lambda 1 = 1$。所以$\nu_{n_k} \Rightarrow \nu$。

第2步：嵌入。设$\mu_n$是$\Pi$中的一个序列。由紧性，选取紧集$K_1 \subseteq K_2 \subseteq \cdots$，使得对所有$n$有$\mu_n(K_m) > 1 - 1/m$；如有必要，把$K_m$换成$K_1 \cup \cdots \cup K_m$。每个紧度量空间都是可分的，所以$S_0 = \bigcup_m K_m$是可分度量空间。可分度量空间是正则且第二可数的，因此由乌雷松度量化定理（@thm:metz-urysohn），存在从$S_0$到立方体$Q = [0, 1]^{\mathbb{N}}$中一个子集的同胚$\iota$。立方体是紧度量空间。每个$\mu_n$让$S_0$具有质量$1$，所以$\hat\mu_n(B) = \mu_n(\iota^{-1}(B) \cap S_0)$定义了$Q$上的概率测度$\hat\mu_n$。由第1步，有一个子列$\hat\mu_{n_k}$弱收敛于$Q$上的某个概率测度$\hat\mu$。

第3步：回到$S$。集合$\iota(K_m)$是紧集，因此在$Q$中是闭集。由@thm:wconv-portmanteau的闭集形式，
$$ \hat\mu\big(\iota(K_m)\big) \ge \limsup_k \hat\mu_{n_k}\big(\iota(K_m)\big) = \limsup_k \mu_{n_k}(K_m) \ge 1 - 1/m . $$
所以$\hat\mu$给集合$\bigcup_m \iota(K_m) = \iota(S_0)$的质量为$1$。对博雷尔集$A \subseteq S$，集合$\iota(A \cap K_m)$是紧集$\iota(K_m)$中的博雷尔集，因为$\iota$是从$K_m$到其像的同胚。令
$$ \mu(A) = \lim_m \hat\mu\big(\iota(A \cap K_m)\big) = \hat\mu\big(\iota(A \cap S_0)\big) . $$
这定义了$S$上的概率测度。设$F \subseteq S$是闭集。则$F \cap K_m$是紧集，所以$\iota(F \cap K_m)$在$Q$中是闭集，并且
$$ \limsup_k \mu_{n_k}(F) \le \frac1m + \limsup_k \mu_{n_k}(F \cap K_m) \le \frac1m + \hat\mu\big(\iota(F \cap K_m)\big) \le \frac1m + \mu(F) . $$
设$m \to \infty$。由Portmanteau定理，$\mu_{n_k} \Rightarrow \mu$。

第二部分：选择一个完备度量用于$S$；弱收敛与紧性仅依赖于拓扑结构，因此我们可以使用它。设$x_1, x_2, \ldots$在$S$中稠密，且对$m, k \ge 1$，令$G_{m,k} = \bigcup_{i \le k} B(x_i, 1/m)$为一个开集。对于固定的$m$，$G_{m,k}$随着$k \to \infty$增加到$S$。我们断言：对每个$m$和$\delta > 0$，存在$k$，使得对所有$\mu \in \Pi$都有$\mu(G_{m,k}) > 1 - \delta$。若不然，则存在$\mu_k \in \Pi$，使得对每个$k$都有$\mu_k(G_{m,k}) \le 1 - \delta$。取一个子列$\mu_{k_j}$，它弱收敛到一个分布律$\mu$。对于固定的$k$和$k_j \ge k$，有$G_{m,k} \subseteq G_{m,k_j}$，因此由开集形式的端点定理可得
$$ \mu(G_{m,k}) \le \liminf_j \mu_{k_j}(G_{m,k}) \le \liminf_j \mu_{k_j}(G_{m,k_j}) \le 1 - \delta . $$
这与$\mu(G_{m,k}) \to 1$矛盾，如$k \to \infty$所示。

现在设 $\varepsilon > 0$。对每个 $m$，选取 $k_m$，使得对所有 $\mu \in \Pi$有 $\mu(G_{m,k_m}) > 1 - \varepsilon 2^{-m}$，并令 $K$为 $\bigcap_m G_{m,k_m}$的闭包。对每个 $m$，集合 $K$被 $k_m$个半径为 $1/m$的闭球覆盖，因此 $K$是紧致的。它在完备空间 $S$中是闭集，所以是完备的，因而紧致。对每个 $\mu \in \Pi$，
$$ \mu(S \setminus K) \le \sum_m \mu(S \setminus G_{m,k_m}) < \sum_m \varepsilon 2^{-m} = \varepsilon . $$
:::

仅含一个成员的族是相对紧致的，因此第2部分可得到一个独立的结论：波兰空间上的每个概率测度都是紧的。对于$\mathbb{R}$上的概率测度，这一点显而易见；但对于$C[0, 1]$上的概率测度，它说明随机连续函数以概率$\varepsilon$落在一个紧致函数集内。根据阿泽拉-阿斯科利定理（@thm:asc-arzela-ascoli），这样的集合是等度连续函数集。P4 利用这一点证明：随机游走经时间和空间缩放后，依分布收敛到布朗运动。

::: pitfall pit:wconv-relatively-compact (极限可能不在族内)
正态律$N(0, 1/n)$构成一个紧族，并且弱收敛到$\delta_0$，而后者不是正态律。相对紧性允许极限落在$\Pi$之外。一个族只有在也包含其极限时才紧，正如紧度量空间上所有律构成的族由第 1 步所示那样。
:::

::: check chk:wconv-prokhorov
1. 均值为$\lambda \in (0, 5]$的所有泊松分布构成的族是紧的吗？所有泊松分布构成的族是紧的吗？
2. 设$X_n$为随机变量，满足$\sup_n \mathbb{E}[X_n^2] < \infty$。证明$X_n$的分布构成紧族。
3. 在证明的第3步中，为什么$F \cap K_m$必须是紧的，而不只是闭的？
:::
