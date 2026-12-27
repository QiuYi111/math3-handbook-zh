---
title: L 能小到什么程度
---

斯科特定理说：如果存在可测基数，那么 $\mathbf{L}$ 并不是全部。它没有说第一个缺失的集合在哪里，这个集合可能秩很高。在本节中，我们在最底层找到它：几乎所有的实数都缺失了。和前面一样，一个*实数*是 $\omega$ 的子集，或者是它在 $2^\omega$ 中的特征函数。

## 大型子模型带有小型部件

这个方法来自模型论。取一个大小为 $\kappa$、带一个小部分 $P$ 的结构。由向下勒文海姆-斯科伦定理，可以找到小的初等子结构。这里我们要一个*大*的：有 $\kappa$ 个元素，但只包含 $P$ 中的少数几个元素。对可测基数，第 10.3 节的划分定理给出了这样的子结构。

::: lemma lem:msbl-rowbottom-model (一个具有可数部分的大子模型)
设 $\kappa$ 是可测基数。设 $\mathfrak{A}$ 是一个可数语言的结构，其论域 $A$ 的大小为 $\kappa$，并设 $P \subseteq A$，其中 $|P| < \kappa$。那么存在初等子结构 $\mathfrak{B} \preccurlyeq \mathfrak{A}$，其论域 $B$ 的大小为 $\kappa$，使得 $B \cap P$ 可数。
:::

::: proof
这是本节最难的证明，第一次读时可以跳过。

*Skolem 函数。*对该语言的每个公式$\varphi(y, x_1, \dots, x_n)$，选取一个函数$h_\varphi : A^n \to A$，使得$h_\varphi(\bar{a})$是$b$中的某个满足$\mathfrak{A} \models \varphi[b, \bar{a}]$的元素（如果存在的话）。不含变量$x_i$的公式会得到该变量不出现的值，所以$n \ge 1$。令$T$为使$n \ge 1$成立且包含投影$t(a_1, \dots, a_n) = a_i$和所有$h_\varphi$、并在复合下封闭的最小函数集$t : A^n \to A$。集合$T$是可数的。如果$X \subseteq A$非空，那么所有取值$t(\bar{a})$（其中$t \in T$和$\bar{a}$来自$X$）构成的集合是某个初等子结构的论域，依据 Tarski-Vaught 判别法（@thm:lsk-tarski-vaught）。

*着色。* 固定一个双射 $e : \kappa \to A$ 和 $\kappa$ 上的一个正规超滤子 $U$。对每个含 $n$ 个变元的 $t \in T$，我们给 $[\kappa]^n$ 中的集合着色。对 $\xi_1 < \dots < \xi_n$，令
$$ F_t(\{\xi_1, \dots, \xi_n\}) = \begin{cases} t(e(\xi_1), \dots, e(\xi_n)) & \text{if this element is in } P, \\ * & \text{if not,} \end{cases} $$ {#eq:msbl-term-color}
其中 $*$ 再多一种颜色。颜色至多有 $|P| + 1 < \kappa$ 种。由@thm:msbl-rowbottom可知，存在集合 $H_t \in U$ 对 $F_t$ 齐次。设 $H = \bigcap_{t \in T} H_t$。由于 $T$ 可数，$H \in U$，因此 $|H| = \kappa$。

*这个子模型。* 设 $B$ 是所有形如 $t(e(\xi_1), \dots, e(\xi_n))$ 的值构成的集合，其中 $t \in T$，且 $\xi_1, \dots, \xi_n \in H$。那么 $B$ 是初等子结构 $\mathfrak{B}$ 的论域，并且对每个 $\xi \in H$ 都有 $e(\xi) \in B$。所以 $|B| = \kappa$。

*可数部分。* 设 $b \in B \cap P$，所以 $b = t(e(\xi_1), \dots, e(\xi_n))$。序数 $\xi_1, \dots, \xi_n$ 可以任意排列，其中一些可能相等。把互不相同的按递增顺序写成 $\eta_1 < \dots < \eta_m$。那么 $b = t'(e(\eta_1), \dots, e(\eta_m))$，其中 $t'$ 是 $t$ 加上某些投影得到的。这个 $t'$ 属于 $T$。所以 $b = F_{t'}(\{\eta_1, \dots, \eta_m\})$，而这就是 $F_{t'}$ 在 $[H]^m$ 上唯一的颜色。因此 $b$ 由 $t'$ 决定，并且 $B \cap P$ 至多有 $|T| = \aleph_0$ 个元素。
:::

## L 中的实数

现在我们把引理用于结构 $(L_\kappa, \in)$ 和部分 $P = \mathcal{P}(\omega) \cap \mathbf{L}$。剩下的由凝聚引理完成：它把子模型收拢起来，而不移动实数。

::: theorem thm:msbl-reals-of-l (只有可数个实数是可构造的。)
如果存在可测基数，那么$\mathbf{L}$中的实数集合是可数的。
:::

::: proof
设 $\kappa$ 可测，且 $P = \mathcal{P}(\omega) \cap \mathbf{L}$。由 @lem:gchl-subsets 在 $\mathbf{L}$ 中的应用，对某个 $\delta = \omega_1^{\mathbf{L}} \le \omega_1 < \kappa$，$P$ 的每个元素都在 $L_\delta$ 中。所以 $P \subseteq L_\kappa$。我们有 $|L_\kappa| = \kappa$ 和 $|P| \le 2^{\aleph_0} < \kappa$，因为 $\kappa$ 是强极限基数。由 @lem:msbl-rowbottom-model 存在 $X$ 满足 $(X, \in) \preccurlyeq (L_\kappa, \in)$，使得 $|X| = \kappa$ 且 $X \cap P$ 可数。

由 @prop:cstr-l-kappa 的第 2 部分，凝聚引理的句子 $\sigma$ 在 $L_\kappa$ 中成立。所以由 @thm:gchl-condensation，$X$ 的坍缩映射 $\pi$ 是从 $X$ 到某个 $L_\beta$ 的同构，其中 $\beta \le \kappa$。由于 $|L_\beta| = |X| = \kappa$，我们有 $\beta = \kappa$。所以 $\pi$ 是从 $(X, \in)$ 到整个 $(L_\kappa, \in)$ 的同构。

数 $0, 1, 2, \dots$ 和集合 $\omega$ 在 $L_\kappa$ 中可定义。所以它们在 $X$ 中，且 $\omega \cup \{\omega\}$ 是 $X$ 的传递子集。由凝聚引理的第 2 部分，$\pi$ 固定它的每个元素。

现在设 $x \in P$。那么 $x \in L_\kappa$，所以存在 $y \in X$ 使 $x = \pi(y)$。由于 $x \subseteq \omega = \pi(\omega)$ 且 $\pi$ 是同构，\“$y \subseteq \omega$”在 $X$ 中成立，从而在 $L_\kappa$ 中成立。所以 $y \subseteq \omega \subseteq X$，且 $x = \pi(y) = \{\pi(n) : n \in y\} = y$。因此 $x \in X \cap P$。这说明 $P \subseteq X \cap P$，并且 $P$ 是可数的。
:::

@fig:msbl-small-l画出了这一情形。在 $\mathbf{L}$ 内部，集合 $P$ 是整个实数轴，且在那里不可数。在 $\mathbf{V}$ 中，它是一个可数的点集。特别地，它的勒贝格测度为 $0$，并且存在一个不在 $\mathbf{L}$ 中的实数。

::: figure fig:msbl-small-l {fig=f9-msbl-small-l width=0.85}
$\mathbf{L}$ 中的实数集，在 $\mathbf{V}$ 的实数轴上看是一个可数点集。右边是高度：$\omega_1^{\mathbf{L}}$ 是一个可数序数，而真正的 $\omega_1$ 是 $\mathbf{L}$ 中的不可达基数。
:::

同样的证明还能得到更多结论，而名字 $\omega_1^{\mathbf{L}}, \omega_2^{\mathbf{L}}, \dots$ 原来都是可数序数的名字。

::: corollary cor:msbl-omega-one ($\omega_1$ 在 L 中不可达)
设存在可测基数。那么对每个可数序数 $\alpha$，$\mathcal{P}(\alpha) \cap \mathbf{L}$ 都是可数的，并且在 $\mathbf{L}$ 中，“$\omega_1^{\mathbf{V}}$ 是不可达基数”成立。
:::

::: proof
对有限的 $\alpha$，集合 $\mathcal{P}(\alpha)$ 是有限的。设 $\omega \le \alpha < \omega_1$。我们用 $P = \mathcal{P}(\alpha) \cap \mathbf{L}$ 重复上一个证明，并给语言中的每个 $\xi \le \alpha$ 加一个常元。语言仍然可数。序数 $\omega_1$ 在 $\mathbf{L}$ 中是基数，并且 $\alpha \subseteq \omega_1$。所以由 @lem:gchl-subsets，在 $\mathbf{L}$ 中得到 $P \subseteq L_{\omega_2} \subseteq L_\kappa$。我们有 $|P| \le 2^{\aleph_0} < \kappa$。引理中的集合 $X$ 包含 $\alpha + 1$，因为有这些常元。所以 $\pi$ 固定 $\alpha \cup \{\alpha\}$ 的每个元素，并且和前面一样，每个 $x \in P$ 都在 $X$ 中。因此 $P$ 可数。

设 $\theta = \omega_1^{\mathbf{V}}$。它在 $\mathbf{V}$ 中是正则不可数基数，因此在 $\mathbf{L}$ 中也是。设 $\mu < \theta$ 是 $\mathbf{L}$ 中的一个基数。在 $\mathbf{L}$ 中存在从 $\mathcal{P}(\mu) \cap \mathbf{L}$ 到序数 $(2^\mu)^{\mathbf{L}}$ 的双射。由第一部分，这个序数在 $\mathbf{V}$ 中可数，所以 $(2^\mu)^{\mathbf{L}} < \theta$。因此 $\theta$ 在 $\mathbf{L}$ 中是强极限基数。
:::

与第 6 章对比。我们可以通过力迫给 $\mathbf{L}$ 添加实数，但如果使用科恩偏序，$\omega_1^{\mathbf{L}}$ 仍是基数。一个远在连续统之上的可测基数，却能让 $\omega_1^{\mathbf{L}}$ 变成可数。一个关于远在实数之上的集合的陈述，决定了关于实数的某些事情。

## 零号尖

有一个更精确的形式，它只需要一个自然数集合。我们不加证明地陈述它；完整的理论见F16。设$\lambda$为极限序数。如果对每个公式$\varphi(x_1, \dots, x_n)$，以及$I$中的所有$\xi_1 < \dots < \xi_n$和$\eta_1 < \dots < \eta_n$，都有$I \subseteq \lambda$是$L_\lambda$的一个*不可区分元*集合。
$$ (L_\lambda, \in) \models \varphi[\xi_1, \dots, \xi_n] \iff (L_\lambda, \in) \models \varphi[\eta_1, \dots, \eta_n] . $$ {#eq:msbl-indiscernible}

::: definition def:msbl-zero-sharp (零#（零尖）)
我们说$0^\#$*存在*，当且仅当存在一个极限序数$\lambda$，使得$L_\lambda$有一个不可数的不可区分元集合。在这种情况下，**零尖**是集合$0^\#$，它由所有公式$\varphi(x_1, \dots, x_n)$的编号组成，这些公式对某个$n$成立，并且在$(L_{\omega_\omega}, \in)$中取$x_1 = \omega_1, \dots, x_n = \omega_n$时成立。
:::

这里每个公式都按固定编码有一个编号，所以$0^\#$是一个实数。可测基数$\kappa$立刻给出这样的不可区分元。对每个有限集$\{\xi_1 < \dots < \xi_n\} \subseteq \kappa$，用在$L_\kappa$中取$\xi_1, \dots, \xi_n$时成立的公式集合给它着色。颜色至多有$2^{\aleph_0} < \kappa$种。由@thm:msbl-rowbottom的第2部分可知，存在大小为$\kappa$的齐次集$H$，并且$H$是一个不可区分元集合。

::: theorem thm:msbl-silver (西尔弗)
假设$0^\#$存在。则存在一个序数的闭合无界类$I$，具有这些性质：它包含$\mathbf{V}$中的每个不可数基数，并且对每个不可数基数$\kappa$，集合$I \cap \kappa$是$L_\kappa$的不可区分元集合。对所有不可数基数$\kappa < \lambda$，有$(L_\kappa, \in) \preccurlyeq (L_\lambda, \in)$，且$\kappa$和$\lambda$在$\mathbf{L}$中是不可达的。
:::

杰克·西尔弗在他的学位论文 [@silver1971] 中证明了这一点。书 [@jech2003, 第18章] 和 [@kanamori2003, 第9节] 中有这个证明，还有反方向。所以如果$0^\#$存在，则$\mathbf{L}$无法分辨$\mathbf{V}$中的基数$\aleph_1, \aleph_2, \dots$。实数$0^\#$不在$\mathbf{L}$中。如果它不存在，那么罗纳德·詹森的一个定理说，$\mathbf{L}$在一种精确的意义上接近$\mathbf{V}$[@jech2003, 第18章]。本书没有证明用到它。

::: check chk:msbl-reals-of-l
1. 在@thm:msbl-reals-of-l的证明中，为什么普通的向下勒文海姆-斯科伦定理帮不上忙？它给出一个$X$，使得$X \cap P$是可数的。
2. 设 $\mathfrak{A} = (L_\kappa, \in)$，并设 $P$为所有小于 $\kappa$的序数的集合。对于这个 $P$，是否存在如引理所述的 $\mathfrak{B}$？证明在哪一步失败了？
3. 如果$0^\#$存在，那么$\aleph_\omega^{\mathbf{V}}$在$\mathbf{L}$中是正则基数吗？它在$\mathbf{V}$中是奇异基数，这怎么可能？
:::
