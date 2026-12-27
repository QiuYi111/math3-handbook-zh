---
title: 伊斯顿积
---

现在我们同时处理许多基数。先准确说明什么是一个方案。

::: definition def:east-function (伊斯顿函数)
**伊斯顿函数**是满足以下性质的函数$E$。

- $E$的定义域是无限正则基数的集合，$E$的取值是基数。
- 如果$\kappa \le \mu$在定义域内，则$E(\kappa) \le E(\mu)$。
- 每个 $\kappa \in \operatorname{dom}(E)$ 对应一个 $\operatorname{cf}(E(\kappa)) > \kappa$。
:::

第三个性质意味着$E(\kappa) > \kappa$。当我们在$M$上力迫时，我们取$E \in M$，定义中的所有词都是在$M$中理解的。8.1 节的列表$(3, 5, 5, 7)$是一个伊斯顿函数，其定义域为$\{\aleph_0, \aleph_1, \aleph_2, \aleph_3\}$，取值为$\aleph_3, \aleph_5, \aleph_5, \aleph_7$。

对定义域中的每个$\kappa$，我们知道一个偏序集，它使$2^\kappa = E(\kappa)$成立。我们想要所有这些偏序集的积。对两个基数，一个条件是一对。对无穷多个基数，必须决定一个条件可以在多少个位置上有非空内容。伊斯顿的答案取决于位置。

::: definition def:east-product (伊斯顿积)
设$E$是一个伊斯顿函数。*伊斯顿积*$\mathbb{P}_E$是所有满足以下性质的函数$p$的集合。

- $\operatorname{dom}(p) \subseteq \operatorname{dom}(E)$，并且对每个$\kappa \in \operatorname{dom}(p)$都有$p(\kappa) \in \operatorname{Fn}(E(\kappa) \times \kappa, 2, \kappa)$。
- 对每个正则基数$\theta$，都有$|\operatorname{dom}(p) \cap \theta| < \theta$。

顺序是$p \le q$，如果对每个$\kappa \in \operatorname{dom}(q)$，满足$\operatorname{dom}(p) \supseteq \operatorname{dom}(q)$和$p(\kappa) \supseteq q(\kappa)$。集合$\operatorname{dom}(p)$是$p$的支撑集。满足第二个条件的一组正则基数称为**东斯支撑**。
:::

最大（最宽松）的条件是空函数。如果$\kappa \notin \operatorname{dom}(p)$，那么$p$对$\kappa$的子集没有任何约束。因此它等价于$p(\kappa) = \emptyset$。

::: example ex:east-condition (哪些支撑是被允许的？)
设$\operatorname{dom}(E)$为所有小于某个足够大的基数的正则基数构成的集合，并设$X \subseteq \operatorname{dom}(E)$。什么情况下$X$是伊斯顿支撑？我们依次考察正则基数$\theta$。

- $\theta = \omega$不存在小于$\omega$的无穷基数，所以$X \cap \omega = \emptyset$。
- $\theta = \aleph_{\alpha + 1}$。小于$\theta$的无穷基数是满足$\beta \le \alpha$的$\aleph_\beta$。这样的基数共有$|\alpha + 1| \le \aleph_\alpha$个。因此，对每个$X$，$|X \cap \theta| < \theta$成立。
- $\theta$是一个不可数的正则极限基数。小于$\theta$的正则基数共有$\theta$个。这时条件开始起作用：$X \cap \theta$的大小必须小于$\theta$。由于$\theta$是正则的，这等价于$X \cap \theta$在$\theta$中有界。

所以$X = \{\aleph_n : n \in \omega\}$是被允许的，所有满足$\alpha < \omega_1$的$\aleph_{\alpha + 1}$构成的集合也是被允许的。如果没有不可数的正则极限基数$\theta$满足$\theta \le \sup \operatorname{dom}(E)$，那么每个条件在所有位置上都可自由取值。在 GCH 下，每个不可数的正则极限基数都是强极限基数，因而是不可达基数。所以在 GCH 下，支撑条件只对不可达基数起作用（@fig:east-support）。
:::

::: figure fig:east-support {fig=f9-east-support width=0.92}
伊斯顿乘积中的一个条件。各列是正则基数，深色部分表示$p(\kappa)$。在不可达基数$\theta_0$和$\theta_1$以下，支撑集有界，所以它们之前各有一段空白。在$\theta_0$本身处，条件又可以自由取值。
:::

## 切分乘积

伊斯顿引理需要一个由两个因子构成的积。对每个正则$\lambda$，我们在$\lambda$处截断$\mathbb{P}_E$。对$p \in \mathbb{P}_E$，令$p^{\le \lambda}$为$p$限制到基数$\kappa \le \lambda$上，令$p^{> \lambda}$为限制到基数$\kappa > \lambda$上。令
$$ \mathbb{P}_E^{\le \lambda} = \{p \in \mathbb{P}_E : \operatorname{dom}(p) \subseteq \lambda \cup \{\lambda\}\}, \qquad \mathbb{P}_E^{> \lambda} = \{p \in \mathbb{P}_E : \operatorname{dom}(p) \cap (\lambda \cup \{\lambda\}) = \emptyset\} . $$
这些是$\lambda$（@fig:east-split）的下部和上部。坐标$\lambda$属于下部。

::: lemma lem:east-split (在 λ 处切割)
设 GCH 成立，设$E$为一个 Easton 函数，设$\lambda$为一个无穷正则基数。

1. 映射 $p \mapsto (p^{\le \lambda}, p^{> \lambda})$是从 $\mathbb{P}_E$ 到 $\mathbb{P}_E^{\le \lambda} \times \mathbb{P}_E^{> \lambda}$ 的同构。
2. $\mathbb{P}_E^{> \lambda}$是$\lambda^+$-闭的。
3. $\mathbb{P}_E^{\le \lambda}$满足$\lambda^+$链条件。
:::

::: proof
*第一部分。* 逆映射是$(p, q) \mapsto p \cup q$。函数$p \cup q$满足支撑条件，因为对每个无穷基数$\theta$，两个大小小于$\theta$的集合的并集大小仍小于$\theta$。两个映射都保序。

*第二部分.* 设$(p_\xi)_{\xi < \beta}$是上部的一个递减序列，满足$\beta < \lambda^+$。我们在每个坐标处取并集。设$q$的定义域为$\bigcup_{\xi < \beta} \operatorname{dom}(p_\xi)$，且设$q(\kappa)$是所有满足$\xi$且$\kappa \in \operatorname{dom}(p_\xi)$的$p_\xi(\kappa)$的并集。我们验证$q$是一个条件。

- *坐标。* 设$\kappa \in \operatorname{dom}(q)$。集合$p_\xi(\kappa)$递增，所以$q(\kappa)$是函数。它至多是$\lambda$个大小小于$\kappa$的集合的并集。由于$\kappa > \lambda$是正则的，所以$|q(\kappa)| < \kappa$。
- *支撑。* 设$\theta$是正则的。若$\theta \le \lambda$，则$\operatorname{dom}(q) \cap \theta = \emptyset$。若$\theta > \lambda$，则$\operatorname{dom}(q) \cap \theta$是至多$\lambda$个大小小于$\theta$的集合的并集。所以它的大小小于$\theta$，因为$\theta$是正则的。

所以$q$属于上半部分，并且是这个序列的下界。

*第三部分。* 我们把下半部分的条件$p$写成一个函数。设$I$是所有满足$\kappa \in \operatorname{dom}(E)$、$\kappa \le \lambda$、$\alpha < E(\kappa)$和$\xi < \kappa$的三元组$(\kappa, \alpha, \xi)$构成的集合。设$\hat p$是处处取$\hat p(\kappa, \alpha, \xi) = p(\kappa)(\alpha, \xi)$的函数（只要能定义）。

我们证明了$|\hat p| < \lambda$。在坐标$\lambda$处的部分是$p(\lambda)$，其大小小于$\lambda$。在$\lambda$以下有$|\operatorname{dom}(p) \cap \lambda| < \lambda$个坐标$\kappa$，由$\theta = \lambda$的支持条件可知。每个坐标对应一个集合$p(\kappa)$，其大小小于$\kappa$，因此小于$\lambda$。由于$\lambda$是正则的，少于$\lambda$个大小小于$\lambda$的集合的并集大小仍小于$\lambda$。所以$\hat p \in \operatorname{Fn}(I, 2, \lambda)$。

若$\hat p \cup \hat q$是函数，则$p$与$q$相容：满足$r(\kappa) = p(\kappa) \cup q(\kappa)$的条件$r$同时小于二者。（若其中一个未定义，就取另一个。）所以若$p$与$q$不相容，则$\hat p$与$\hat q$在$\operatorname{Fn}(I, 2, \lambda)$中也不相容。下半部分的一个反链在$\operatorname{Fn}(I, 2, \lambda)$中给出同样大小的反链。由@cor:pcar-fn，这个大小至多为$2^{<\lambda}$；由 GCH 得$2^{<\lambda} = \lambda$。
:::

第三部分有三类$\lambda$。对$\lambda = \omega$，至多只有一个坐标；对后继基数，支撑条件不起作用。对不可达基数$\lambda$，这个条件使$\hat p$很小。在@cor:pcar-fn背后是 Δ-系统引理，它需要$\lambda^{<\lambda} = \lambda$。这里用到了基模型中的 GCH。

::: figure fig:east-split {fig=f9-east-split width=0.92}
乘积$\mathbb{P}_E$在$\lambda$处切分。下半部分的坐标是$\kappa \le \lambda$，其条件大小小于$\lambda$。它满足$\lambda^+$-cc。上半部分的坐标是$\kappa > \lambda$，并且是$\lambda^+$-闭的。$M[G]$中$\lambda$的所有子集都来自下半部分。
:::

::: example ex:east-full-support (为什么不用完全支撑？)
假设我们允许每一个集合$X \subseteq \operatorname{dom}(E)$作为支撑。那么引理的第2部分仍然成立。第3部分会发生什么变化？

设GCH成立，令$\theta$为第一个不可达基数，且对所有正则$\kappa < \theta$有$E(\kappa) = \kappa^{++}$。则$\operatorname{dom}(E)$有$\theta$个元素。对每个$d : \operatorname{dom}(E) \to 2$，令$p_d$为函数，其
$$ p_d(\kappa) = \{((0, 0), d(\kappa))\} \quad \text{for all } \kappa \in \operatorname{dom}(E) . $$
所以$p_d$在每个坐标上给出一个比特。若$d \ne e$，则存在$\kappa$满足$d(\kappa) \ne e(\kappa)$，在这里$p_d$与$p_e$互相矛盾。因此$p_d$构成大小为$2^\theta = \theta^+$的反链。用完全支撑的乘积不满足$\theta^+$链条件，第 3 部分在$\lambda = \theta$处失效。这并不说明有基数丢失，只说明我们的证明无法保住$\theta^+$。
:::

::: check chk:east-product
1. 设$E$的定义域为$\{\aleph_0, \aleph_1\}$，取值为$\aleph_3$和$\aleph_5$。用第8.3节的偏序集描述$\mathbb{P}_E$。
2. $E(\aleph_n) = \aleph_\omega$对所有$n \ge 1$构成 Easton 函数吗？$E(\aleph_n) = \aleph_{\omega_n}$呢？
3. 设$E(\aleph_n) = \aleph_{n + 2}$对所有$n$成立。描述$\aleph_1$处的下半部分。它满足哪种链条件？
4. 为什么引理将坐标$\lambda$放在下半部分，而不是上半部分？
:::
