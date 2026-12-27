---
title: 数据处理
---

相机拍下街道的照片，一个程序压缩照片，另一个程序数出汽车的数量。任何程序都无法增加照片里原本没有的、关于这条街道的知识。下面我们陈述并证明这一点。

::: definition def:mutu-markov-triple (马尔可夫三元组) {lean="none: Mathlib has conditional independence, but this form for three finite variables is new"}
取有限多个值的随机变量$X, Y, Z$构成一个**马尔可夫三元组**，记作$X \to Y \to Z$，如果
$$ \mathbb{P}(Z = z \mid X = x, Y = y) = \mathbb{P}(Z = z \mid Y = y) $$ {#eq:mutu-markov}
对所有满足$\mathbb{P}(X = x, Y = y) > 0$的$x, y, z$。
:::

所以$Z$由$Y$产生，可能还加入了新的随机性，而且它不查看$X$。将@eq:mutu-markov乘以$\mathbb{P}(X = x \mid Y = y)$。那么按定义，对$Y$的每个正概率取值，$X$和$Z$在给定该取值时条件独立。由@def:mutu-conditional，
$$ X \to Y \to Z \quad \text{exactly if} \quad I(X; Z \mid Y) = 0 . $$ {#eq:mutu-markov-information}
这个条件对$X$和$Z$是相同的。所以$X \to Y \to Z$当且仅当$Z \to Y \to X$。对每个函数$g$，三元组$X \to Y \to g(Y)$是马尔可夫的。

::: theorem thm:mutu-data-processing (数据处理不等式) {lean="none: Mathlib has the inequality for the divergence, not for the information"}
设$X \to Y \to Z$是取有限多个值的马尔可夫三元组。**数据处理不等式**是
$$ I(X; Z) \le I(X; Y) . $$ {#eq:mutu-data-processing}
等号成立当且仅当$X \to Z \to Y$也是马尔可夫三元组。
:::

::: proof
由@eq:mutu-two-expansions，
$$ I(X; Y) + I(X; Z \mid Y) = I(X; Y, Z) = I(X; Z) + I(X; Y \mid Z) . $$
这里由@eq:mutu-markov-information得$I(X; Z \mid Y) = 0$。所以$I(X; Y) - I(X; Z) = I(X; Y \mid Z) \ge 0$。差值等于$0$当且仅当$I(X; Y \mid Z) = 0$，而这正意味着$X \to Z \to Y$。
:::

由于$Z \to Y \to X$也是马尔可夫三元组，$I(X; Z) \le I(Z; Y)$同样成立。两端之间的信息量不超过每一条链接中的信息量。

::: example ex:mutu-ten-copies (十份嘈杂的副本)
设$X_0$是公平比特，$X_k$是$X_{k-1}$的一个副本，它以概率$p$出错，且与之前的一切相互独立。$p_k$是$X_k \ne X_0$满足$p_k = p_{k-1} * p$的概率，其中$p_0 = 0$。由$*$的定义可得
$$ 1 - 2(a * b) = (1 - 2a)(1 - 2b) . $$ {#eq:mutu-star}
所以 $1 - 2p_k = (1 - 2p)^k$，而 $I(X_0; X_k) = 1 - h(p_k)$由 @eq:mutu-noisy-bit得出。

对$p = 0.1$和$k = 10$，这给出$p_{10} = \frac12 (1 - 0.8^{10}) = 0.4463$和$I(X_0; X_{10}) = 0.0083$。这些是@fig:mutu-processing中的柱。它们每一步都在下降，正如@thm:mutu-data-processing所述。当$k$很大时，相邻两根柱的比值接近$0.8^2 = 0.64$。@sec:mutu-contraction解释了这个数。
:::

## 不丢失信息的统计量

数据的一个函数$T = g(X)$叫做统计量。设$X$的分布依赖于未知的$U$。由@thm:mutu-data-processing，$I(U; T) \le I(U; X)$，等号成立当且仅当$U \to T \to X$。所以$T$不丢失信息，当且仅当给定$T$时数据的分布不依赖于$U$。那么对$U$的每一种分布，数据关于$U$所能说的全部信息都在$T$中。

::: example ex:mutu-number-of-heads (正面的次数)
一枚硬币出现$0.5$或$0.9$的概率各为$\frac12$，且这是$U$。我们掷它$n$次。在$U = u$时，含有$k$个正面的序列的概率为$u^k (1 - u)^{n - k}$，所以所有含$k$个正面的序列概率相同。给定正面次数$T$，该序列在$\binom nk$个序列上均匀分布，对两种硬币都是如此。所以$I(U; X^n) = I(U; T)$。

对$n = 3$，计算得到$I(U; T) = 0.3691$。问三次投掷是否全是正面，只保留了$0.2913$比特；问是否至少有两个正面，保留了$0.2406$比特。对$n = 20$，正面次数给出了隐藏在$U$中的那1比特的$0.9346$。
:::

## 散度的数据处理

通道也使两个概率分布彼此更接近。

::: theorem thm:mutu-divergence-processing (散度的数据处理) {lean="none: Mathlib has it for maps as InformationTheory.klDiv_map_le and for kernels as InformationTheory.klDiv_comp_right_le"}
设$p$和$q$是$\mathcal{X}$上的分布，设$W$是从$\mathcal{X}$到$\mathcal{Y}$的通道。则
$$ D(pW \,\Vert\, qW) \le D(p \,\Vert\, q) . $$ {#eq:mutu-divergence-processing}
特别地，对每个集合$A \subseteq \mathcal{X}$都有$d(p(A) \,\Vert\, q(A)) \le D(p \,\Vert\, q)$。
:::

::: proof
如果$D(p \,\Vert\, q) = \infty$，则无需证明。设它为有限值。固定$y$，并对数$p(x) W_x(y)$和$q(x) W_x(y)$应用@lem:mutu-log-sum，每个$x$对应一对：
$$ (pW)(y) \log \frac{(pW)(y)}{(qW)(y)} \le \sum_{x \in \mathcal{X}} p(x) W_x(y) \log \frac{p(x) W_x(y)}{q(x) W_x(y)} . $$ {#eq:mutu-processing-step}
含有$W_x(y) = 0$的项为$0$。在其余各项中，因子$W_x(y)$在商中约去。所以右边是$\sum_x p(x) W_x(y) \log \frac{p(x)}{q(x)}$，其中满足$p(x) = 0$的项为$0$。现在对$y$求和。由于$\sum_y W_x(y) = 1$，右边之和为$D(p \,\Vert\, q)$。

对于最后一个断言，令$W$在$x \in A$时把$x$送到$1$，否则送到$0$。那么$pW$和$qW$分别是正面概率为$p(A)$和$q(A)$的硬币的分布律。
:::

::: example ex:mutu-die-groups (一个有偏的骰子)
设$p$是概率为$0.1, 0.1, 0.1, 0.1, 0.1, 0.5$的骰子，设$q$是公平骰子。则$D(p \,\Vert\, q) = 0.4240$。假设我们只观察点数是否为偶数，则概率为$0.7$和$0.5$，且$d(0.7 \,\Vert\, 0.5) = 0.1187$。如果只观察是否为六，则$d(0.5 \,\Vert\, \frac16) = 0.4240$，没有信息丢失。

这源于对数和不等式取等情形。当两个点$x$的商比值$p(x)/q(x)$相同时，且$q$为正时，可无损地合并。所有面$1$至$5$的商比值均为$0.6$。
:::

定理的最后一条结论讲的是如何从散度推出事件。如果一个事件在$p$下的概率很大，在$q$下的概率很小，那么散度就很大。@sec:mutu-pinsker和@sec:mutu-testing就建立在这一结论之上。

::: check chk:mutu-data-processing
1. 设$X \to Y \to Z$，且$I(X; Y) = 0.2$、$I(Y; Z) = 0.1$。关于$I(X; Z)$，你能说些什么？
2. 设$X_0 \to X_1 \to \cdots$是一条有单一转移概率矩阵的链，从两个不同的初始分布出发，经过$k$步后的分布分别为$p_k$和$q_k$。证明$D(p_k \,\Vert\, q_k)$随$k$从不增加。
3. 给出一个马尔可夫三元组 $X \to Y \to Z$，其中 $Z = g(Y)$，$g$不是单射的，并且满足 $I(X; Z) = I(X; Y) > 0$。
:::
