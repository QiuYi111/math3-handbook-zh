---
title: 扩展定理
---

这是主要定理。状态空间是 Polish 空间$S$（@def:cplt-polish），其贝尔集为$\mathcal{B}(S)$；指标集是任意的。

::: theorem thm:kext-extension (科尔莫戈罗夫扩展定理)
设$S$是 Polish 空间，$T$是非空集合，对每个有限非空集合$J \subseteq T$，$(\mu_J)$是空间$(S^J, \mathcal{B}(S)^{\otimes J})$上的投影概率族。则$(S^T, \mathcal{B}(S)^{\otimes T})$上存在唯一的概率测度$\mu$，使得
$$ \mu \circ \pi_J^{-1} = \mu_J \qquad \text{for each finite nonempty } J \subseteq T . $$ {#eq:kext-extension}
:::

::: lean thm:kext-extension
:::

这就是**柯尔莫哥洛夫扩展定理**。当$S = \mathbb{R}$、 $T = \mathbb{N}$时，它是@thm:indep-kolmogorov-extension，因为由@eq:kext-permute和@eq:kext-remove，$\mathbb{R}^n$上的一致序列$\nu_n$构成一个投影族。

证明的思路与 N6 中勒贝格测度的思路相同。由@prop:kext-cylinder-product可知，可测柱集构成代数$\mathcal{A}$。在$\mathcal{A}$上，该公式
$$ \mu_0\big(\pi_J^{-1}(B)\big) = \mu_J(B) $$ {#eq:kext-mu0}
定义了一个函数。我们证明$\mu_0$是预测度（@def:omeas-premeasure），然后由 N6 将其延拓。困难的一步是可数可加性，这里$S$的拓扑通过紧集发挥作用。

## 紧集承载质量

::: lemma lem:kext-ulam (乌拉姆引理)
设$\mu$是 Polish 空间$S$的贝尔集上的概率测度。对每个贝尔集$B$和每个$\varepsilon > 0$，存在紧集$K \subseteq B$满足$\mu(B \setminus K) < \varepsilon$。
:::

::: proof
在$S$上固定一个完备度量$d$和一个稠密序列$(x_i)$。首先找出一个紧集$K_0$，使$\mu(S \setminus K_0) \le \varepsilon$。对每个$n$，闭球$\bar{B}(x_i, 1/n)$覆盖$S$。由$\mu$的从下连续性（@thm:salg-continuity），存在一个$k_n$使得
$$ \mu\Big( \bigcup_{i \le k_n} \bar{B}(x_i, 1/n) \Big) > 1 - \varepsilon 2^{-n} . $$
设$K_0$是对$n$取所有这些有限并集的交集。它是闭集；对每个$n$，都有有限个半径为$1/n$的球覆盖它，所以它全有界。由于$S$完备，$K_0$是紧集（@cor:cpt-closed-totally-bounded），并且$\mu(S \setminus K_0) \le \sum_n \varepsilon 2^{-n} = \varepsilon$。

接下来，设$\mathcal{G}$为满足以下条件的 Borel 集合组成的集族$B$：对每个$\varepsilon > 0$，都存在一个闭集$F$和一个开集$G$，使得$F \subseteq B \subseteq G$且$\mu(G \setminus F) < \varepsilon$。闭集$F$属于$\mathcal{G}$，因为开集$G_n = \{x : d(x, F) < 1/n\}$单调递减趋于$F$。若$F \subseteq B \subseteq G$，则$S \setminus G \subseteq S \setminus B \subseteq S \setminus F$，所以$\mathcal{G}$对补集封闭。设$B_k \in \mathcal{G}$，其中$F_k \subseteq B_k \subseteq G_k$且$\mu(G_k \setminus F_k) < \varepsilon 2^{-k-1}$，并令$G = \bigcup_k G_k$。当$N$充分大时，闭集$F = F_1 \cup \cdots \cup F_N$满足$\mu(G \setminus F) < \varepsilon$。因此$\mathcal{G}$是包含所有闭集的 σ-代数，它就是 Borel σ-代数。对于 Borel 集合$B$，取这样的$F$。集合$K = F \cap K_0$是紧集，$K \subseteq B$，且$\mu(B \setminus K) \le \mu(B \setminus F) + \mu(S \setminus K_0) < 2 \varepsilon$。
:::

::: lean lem:kext-ulam
:::

当$J$有限时，乘积$S^J$仍是波兰空间，其度量为$\max_{t \in J} d(x_t, y_t)$。因此，乌拉姆引理适用于每一个$\mu_J$。第二个引理说明：一族底面紧致的柱集，如果其每个有限交都非空，那么它们的总交也非空。

::: lemma lem:kext-compact-class (底面紧致的柱集)
设$J_1 \subseteq J_2 \subseteq \cdots$是$T$的有限子集，设$K_n \subseteq S^{J_n}$为紧集，并设$C_n = \pi_{J_n}^{-1}(K_n)$。如果对每个$n$，$C_1 \cap \cdots \cap C_n$都非空，那么$\bigcap_n C_n$也非空。
:::

::: proof
选 $x^n \in C_1 \cap \cdots \cap C_n$。对于 $k \le n$，限制 $x^n|_{J_k}$ 位于紧度量空间 $K_k$ 中。因此，对于 $k = 1$，$(x^n|_{J_1})$ 的一个子列收敛，再取其一个子列在 $J_2$ 上收敛，依此类推。对角序列 $(x^{n_i})$ 在每个 $J_k$ 上收敛到一点 $y_k \in K_k$，因为 $K_k$ 是闭集。极限一致：$y_{k+1}|_{J_k} = y_k$。固定一点 $s_0 \in S$，令 $y(t) = y_k(t)$ 对于 $t \in J_k$，且 $y(t) = s_0$ 对于 $t$ 在 $\bigcup_k J_k$ 外部。则 $y|_{J_k} = y_k \in K_k$，因此对每个 $k$ 有 $y \in C_k$。
:::

::: lean lem:kext-compact-class
:::

图@fig:kext-compact展示了这两个引理的应用。

::: figure fig:kext-compact {fig=p4-kext-compact width=1.0 panels=2}
证明中的紧集。(a) 平面$S^J$上的基$B$，对应$J = \{t_1, t_2\}$，以及一个承载了其几乎全部质量的紧集$K \subseteq B$，其质量至多缺少$\varepsilon$。(b) 对递减的柱集$C_1 \cap \cdots \cap C_n$，在时刻$t_1, t_2, t_3, t_4$处的紧窗口；每个窗口中都包含路径$x^n$，并有一条极限路径$y$穿过所有窗口。
:::

## 证明

::: proof (@thm:kext-extension的证明)
*第一步：函数$\mu_0$。* 假设$\pi_J^{-1}(B) = \pi_K^{-1}(C)$，并令$L = J \cup K$。由@eq:kext-proj-compose，这两个集合分别是$\pi_{LJ}^{-1}(B)$和$\pi_{LK}^{-1}(C)$在$\pi_L^{-1}$下的原像。映射$\pi_L$是满射，所以这两个$S^L$的子集相等。由@eq:kext-projective，$\mu_J(B) = \mu_L(\pi_{LJ}^{-1}(B)) = \mu_L(\pi_{LK}^{-1}(C)) = \mu_K(C)$，因此@eq:kext-mu0是良定义的。两个不相交的柱集是同一个集合$L$上底面不相交的柱集，所以$\mu_0$是可加的。此外$\mu_0(S^T) = 1$。

*第二步：在空集处的连续性。* 设$A_n \in \mathcal{A}$递减，且对每个$n$有$\mu_0(A_n) \ge \varepsilon > 0$。我们证明$\bigcap_n A_n$非空。写成$A_n = \pi_{J_n}^{-1}(B_n)$。不妨取$J_1 \subseteq J_2 \subseteq \cdots$，因为可以把$J_n$换成$J_1 \cup \cdots \cup J_n$。由@lem:kext-ulam作用在$S^{J_n}$上，存在紧集$K_n \subseteq B_n$满足$\mu_{J_n}(B_n \setminus K_n) < \varepsilon 2^{-n-1}$。令$C_n = \pi_{J_n}^{-1}(K_n)$和$D_n = C_1 \cap \cdots \cap C_n$。由于对$k \le n$有$A_n \subseteq A_k$，
$$ \mu_0(A_n \setminus D_n) \le \sum_{k \le n} \mu_0(A_k \setminus C_k) = \sum_{k \le n} \mu_{J_k}(B_k \setminus K_k) < \frac{\varepsilon}{2} . $$
所以 $\mu_0(D_n) > \varepsilon / 2$，且 $D_n$非空。由 @lem:kext-compact-class知，$\bigcap_n C_n$非空，且位于 $\bigcap_n A_n$中。

*第三步：可数可加性。* 设$A \in \mathcal{A}$是$A_1, A_2, \ldots \in \mathcal{A}$的不交并。集合$R_n = A \setminus (A_1 \cup \cdots \cup A_n)$属于$\mathcal{A}$，并且单调递减趋于空集。由第二步，$\mu_0(R_n) \to 0$。由可加性，$\mu_0(A) - \sum_{j \le n} \mu_0(A_j) = \mu_0(R_n)$，所以$\mu_0(A) = \sum_j \mu_0(A_j)$。因此$\mu_0$是预测度。

*第四步：延拓与唯一性。* 由@thm:omeas-extension，$\mu_0$可以延拓为$\sigma(\mathcal{A})$上的测度$\mu$。由@prop:kext-cylinder-product，这个 σ-代数是$\mathcal{B}(S)^{\otimes T}$。于是$\mu(S^T) = 1$，且@eq:kext-extension满足@eq:kext-mu0。两个概率在@eq:kext-extension下一致，它们在代数$\mathcal{A}$上相等，所以由@thm:pspace-law-unique它们相等。
:::

拓扑只通过这两个引理起作用。若对状态空间不加条件，该定理可能不成立（@exr:kext-doob1953）。当分布来自核时，伊奥内斯库-图勒恰定理完全不需要拓扑（@sec:kext-ionescu）。

::: check chk:kext-extension
1. 设有限集$S$取离散度量。此时$S^J$的哪些子集是紧集？乌拉姆引理此时说明了什么？
2. 设坐标是独立的标准正态变量，且 $A_n = \{\omega \in \mathbb{R}^{\mathbb{N}} : \omega(k) > 0 \text{ for } k \le n\}$。求 $\mu_0(A_n)$ 和 $\bigcap_n A_n$。为何这不违背证明的第二步？
3. 证明中在哪里用到了$\pi_L$是满射？如果$S$为空集会怎样？
:::
