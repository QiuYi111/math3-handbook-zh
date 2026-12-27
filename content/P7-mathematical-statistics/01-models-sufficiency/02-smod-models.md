---
title: 模型与密度
---

统计模型是同一个可测空间 $(\mathcal{X}, \mathcal{A})$ 上的一族概率测度 $\{P_\theta : \theta \in \Theta\}$。如果对每个 $\theta \in \Theta$ 都有 $P_\theta(N) = 0$，就称集合 $N \in \mathcal{A}$ 是*模型零集*。统计量是从 $\mathcal{X}$ 到某个可测空间的可测映射 $T$。

## 适用于所有分布的一个测度

::: definition def:smod-dominated (受控模型)
如果模型 $\{P_\theta : \theta \in \Theta\}$ 存在可测空间 $\mathcal{A}$ 上的 σ-有限测度 $\mu$，使得对每个 $\theta \in \Theta$ 都有 $P_\theta \ll \mu$，就称它是**受控模型**。我们用 $p_\theta = \frac{dP_\theta}{d\mu}$ 表示 $P_\theta$ 关于 $[0, \infty)$ 的密度。
:::

由 @thm:radn-radon-nikodym，这些密度存在。在可数空间上取计数测度，此时 $p_\theta(x) = P_\theta(\{x\})$。如果 $X = (X_1, \ldots, X_n)$ 是来自分布族的样本，该分布关于 $\mu$ 的密度为 $p_\theta$，那么 $X$ 关于乘积测度 $\mu^{\otimes n}$ 的密度为 $p_\theta(x_1) \cdots p_\theta(x_n)$。

密度只在相差一个 $\mu$-零测集的范围内是确定的，而且对每个 $\theta$ 这个零测集可能不同。当 $\Theta$ 不可数时，这些零测集的并集可能就是整个空间。

::: pitfall pit:smod-versions (似然需要指明版本)
设 $P_\theta$ 是 $\mathbb{R}$ 上的正态分布 $N(\theta, 1)$，且设 $\tilde p_\theta(x) = \frac{1}{\sqrt{2\pi}} e^{-(x - \theta)^2/2}$ 对 $x \ne \theta$ 和 $\tilde p_\theta(\theta) = 0$ 成立。每个 $\tilde p_\theta$ 都是 $P_\theta$ 的密度，因为它只在一点上改动了。但对每个观测值 $x$，函数 $\theta \mapsto \tilde p_\theta(x)$ 没有最大值：当 $\theta \to x$ 时它趋近于上确界，而在 $\theta = x$ 处等于 $0$。所以，关于似然函数的陈述必须指明所用密度的版本。
:::

::: example ex:smod-not-dominated (一个不受控的模型)
对每个实数 $\theta$，设 $X = \theta + \varepsilon$，其中 $\varepsilon$ 取 $0$ 或 $1$，各以概率 $\frac12$ 取值。于是 $P_\theta(\{\theta\}) = \frac12$。假设 σ-有限测度 $\mu$ 控制所有这些分布，则对每个实数 $\theta$ 都有 $\mu(\{\theta\}) > 0$。直线是可数个满足 $\mu(B_i) < \infty$ 的集合 $B_i$ 的并。而 $B_i$ 中满足 $\mu(\{\theta\}) \ge \frac1m$ 的点 $\theta$ 至多有 $m \, \mu(B_i)$ 个。所以只有可数多个点具有正测度，矛盾。
:::

## 一个可数子族就足够了

下一个引理从模型本身构造出一个主导测度。@fig:smod-null-sets展示了这一思想。

::: figure fig:smod-null-sets {fig=p7-smod-null-sets width=0.95 panels=2}
$(\theta - \frac12, \theta + \frac12)$ 上的均匀分布，其中 $0 \le \theta \le 4$。(a) 每条水平线段是参数为 $\theta$ 的分布的支撑。对应 $\theta = 0, 1, 2, 3, 4$ 的五条粗线段合起来覆盖的直线部分，与所有线段合起来覆盖的部分只差至多四个端点。(b) 这五个分布等权混合后的密度。对混合分布是零集的集合，对模型中的每个分布也是零集。
:::

::: lemma lem:smod-halmos-savage (哈尔莫斯-萨维奇) {lean="none: Mathlib has no dominated families of laws"}
设 $\{P_\theta : \theta \in \Theta\}$ 是非空模型，且被 σ-有限测度 $\mu$ 控制。则存在 $\Theta$ 中的序列 $\theta_1, \theta_2, \ldots$（元素可以重复），使得对每个 $N \in \mathcal{A}$
$$ P_{\theta_j}(N) = 0 \text{ for all } j \quad \text{if and only if} \quad P_\theta(N) = 0 \text{ for all } \theta \in \Theta . $$
于是概率测度
$$ P^* = \sum_{j=1}^\infty 2^{-j} P_{\theta_j} $$ {#eq:smod-pstar}
满足对每个 $\theta$ 有 $P_\theta \ll P^*$，并且 $P^* \ll \mu$。它的零测集就是模型的零测集。
:::

::: proof
我们可以把 $\mu$ 换成一个具有相同零测集的有限测度。事实上，把 $\mathcal{X}$ 分成测度有限的互不相交的集合 $B_1, B_2, \ldots$，并取 $\sum_i 2^{-i} \mu(A \cap B_i)/(1 + \mu(B_i))$。所以设 $\mu(\mathcal{X}) < \infty$。

为每个 $\theta$ 选一个密度 $p_\theta$，并令 $S_\theta = \{x : p_\theta(x) > 0\}$。对可数集 $C \subseteq \Theta$，令 $S_C = \bigcup_{\theta \in C} S_\theta$，它是可测的。令 $s$ 为所有可数集 $C$ 上 $\mu(S_C)$ 的上确界。则 $s \le \mu(\mathcal{X}) < \infty$。选取可数集 $C_n$ 使 $\mu(S_{C_n}) \to s$，并令 $C$ 为它们的并。它可数，且 $\mu(S_C) = s$。对每个 $\theta \in \Theta$
$$ \mu(S_\theta \setminus S_C) = \mu(S_{C \cup \{\theta\}}) - \mu(S_C) \le s - s = 0 . $$ {#eq:smod-largest}

现在令 $P_c(N) = 0$ 对所有 $c \in C$ 成立。则 $\int_N p_c \, d\mu = 0$，且 $p_c > 0$ 在 $S_c$ 上成立，因此 $\mu(N \cap S_c) = 0$。对可数集合 $C$ 取并集得 $\mu(N \cap S_C) = 0$。对于任意 $\theta \in \Theta$，集合 $N \cap S_\theta$ 包含于 $(N \cap S_C) \cup (S_\theta \setminus S_C)$，所以它是 $\mu$-零集，由 @eq:smod-largest 得出。因此 $P_\theta(N) = P_\theta(N \cap S_\theta) = 0$。另一方向也成立，因为 $C \subseteq \Theta$。令 $\theta_1, \theta_2, \ldots$ 为一个 $C$ 的列表，若 $C$ 为有限则允许重复。一个集合 $N$ 对 $P^*$ 是零集，当且仅当它对每一个 $P_{\theta_j}$ 都是零集，因此 $P^*$ 的零集就是该模型的零集。若 $\mu(N) = 0$，则所有 $P_{\theta_j}(N) = 0$ 均成立，故 $P^* \ll \mu$。
:::

这是**Halmos–Savage 引理**[@halmossavage1949]。一个 $P^*$-几乎必然成立的命题，对每个 $\theta$ 都 $P_\theta$-几乎必然成立。

如果所有分布有相同的零测集，比如正态分布 $N(\theta, 1)$，那么一个分布就够了：对任意 $\theta_1$，都有 $P^* = P_{\theta_1}$。

::: check chk:smod-models
1. 对 $\theta > 0$ 时 $(0, \theta)$ 上的均匀分布，找出如 @lem:smod-halmos-savage 所述的一个序列 $\theta_1, \theta_2, \ldots$。取一个值就够了吗？
2. 所有定义在 $\mathbb{R}$ 上的概率测度组成的族受控吗？定义在全体整数上的呢？
3. 引理的证明在哪里用到了 $\mu$ 是 σ-有限这一条件？
:::
