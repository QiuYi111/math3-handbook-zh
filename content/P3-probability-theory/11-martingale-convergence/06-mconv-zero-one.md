---
title: 莱维0-1律
---

在波利亚 urn 模型中，初始有1个红球和1个蓝球，设$A = \{M_\infty > \frac12\}$表示长期红色获胜的事件。已知前$n$次抽取的结果，此时 urn 中有$R_n$个红球和$B_n$个蓝球，模型重新从$(R_n, B_n)$开始，因此由@prop:mconv-polya可知，极限分布服从贝塔分布$\beta_{R_n, B_n}$。所以
$$ \mathbb{P}(A \mid \mathcal{F}_n) = \int_{1/2}^1 \beta_{R_n, B_n}(\theta) \, d\theta . $$
兰兰的函数`UrnAbove`将这个积分计算为二项分布尾部。沿一条可能路径：

| 画出 $n$ | $0$ | $1$ | $6$ | $50$ | $548$ |
|---|---|---|---|---|---|
| 小罐 $(R_n, B_n)$ | $(1, 1)$ | $(2, 1)$ | $(5, 3)$ | $(30, 22)$ | $(300, 250)$ |
| $\mathbb{P}(A \mid \mathcal{F}_n)$ | $0.5$ | $0.75$ | $0.77344$ | $0.86878$ | $0.98362$ |

红球的比例在最后是$0.545$，接近$\frac12$，但$A$的条件概率接近$1$。@fig:mconv-zero-one展示了二十条路径。每一条路径走向$0$或$1$，而$\mathbb{P}(A) = \frac12$。

::: figure fig:mconv-zero-one {fig=p3-mconv-zero-one width=1.0 panels=2}
在波利亚 urn 模型中，红色获胜的条件概率为 $\mathbb{P}(M_\infty > \frac12 \mid \mathcal{F}_n)$，来自 numpy 的种子 $8$。（a）二十条路径到达 $n = 2000$，以对数时间轴表示。（b）对于 $10\,000$ 个 urn，具有该概率在 $0.01$ 到 $0.99$ 之间的比例，随 $n$ 变化。
:::

::: proposition prop:mconv-levy-01 (莱维0-1律)
设$(\mathcal{F}_n)$为一个滤子，且$A \in \mathcal{F}_\infty$。则$\mathbb{P}(A \mid \mathcal{F}_n) \to 1_A$几乎必然成立且在$L^1$中成立。
:::

::: proof
将@thm:mconv-levy-upward应用于$X = 1_A$，并结合$\mathbb{E}[1_A \mid \mathcal{F}_\infty] = 1_A$。
:::

这是**莱维0-1律**。只要整个历史能决定一个事件，它就适用于该事件，无需独立性。在独立条件下，它给出了柯尔莫哥洛夫0-1律的第二种证明（@thm:indep-kolmogorov-01）。

::: proposition prop:mconv-kolmogorov-01 (柯尔莫哥洛夫的0-1律（通过鞅）)
设$X_1, X_2, \ldots$相互独立，设$A$为一个尾事件。则$\mathbb{P}(A)$是$0$或$1$。
:::

::: proof
设$\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$。则$A \in \sigma(X_{n+1}, X_{n+2}, \ldots)$，由分组引理（@thm:indep-grouping），它与$\mathcal{F}_n$独立。所以由@prop:cexp-independent得$\mathbb{P}(A \mid \mathcal{F}_n) = \mathbb{P}(A)$。又$A \in \mathcal{F}_\infty$，因此由@prop:mconv-levy-01，常数$\mathbb{P}(A)$几乎必然趋于$1_A$。所以$1_A$几乎必然是一个常数，而$\mathbb{P}(A)$为$0$或$1$。
:::

两个定律在对猜测路径的描述上有所不同。在罐子模型中，猜测$\mathbb{P}(A \mid \mathcal{F}_n)$随着抽取而移动，最终停在$0$或$1$。而对于独立序列中的尾部事件，猜测永远不会移动，因此它必须一开始就在$0$或$1$。

兰兰也把第二条贝洛-坎特利引理推广到依赖事件的情形。设 $A_n \in \mathcal{F}_n$ 和 $p_n = \mathbb{P}(A_n \mid \mathcal{F}_{n-1})$。则几乎处处，无穷多个 $A_n$ 正好发生在事件 $\{\sum_n p_n = \infty\}$ 上。我们不加证明地陈述该结论。@exr:mconv-levy-borel-cantelli 证明了其中一半情形。对于独立事件，$p_n = \mathbb{P}(A_n)$ 是一个数值，且贝洛与坎特利的两条引理随之成立。

::: check chk:mconv-zero-one
1. 在桶中，第一次抽出蓝色后，找到$\mathbb{P}(A \mid \mathcal{F}_1)$。
2. 设 $A = \{\sum_n X_n \text{ converges}\}$ 对独立的 $X_n$ 成立。$\mathbb{P}(A \mid \mathcal{F}_n)$ 是随机的吗？
3. 设$X_1$为一枚公平硬币，$\mathcal{F}_n = \sigma(X_1)$表示每个$n$。哪些事件具有$\mathbb{P}(A \mid \mathcal{F}_n) \to 1_A$？
:::
