---
title: σ-代数与柯尔莫哥洛夫公理
---

假设我们知道事件$A$“飞镖落在左半部分”的概率。那么我们也想知道“它没有落在左半部分”的概率，即补事件$A^c$。如果对所有的$n$，都知道事件“第一次出现正面是在第$n$次抛掷”的概率，那么我们还想知道这些事件的并集“在某次抛掷中出现正面”的概率。因此，事件族应当包含每个事件的补事件，以及每个事件序列的并集。这就是定义。

::: definition def:sigma-algebra (σ-代数)
设$\Omega$是一个集合。如果$\Omega$的一个子集族$\mathcal{F}$满足下列条件，那么它是$\Omega$上的一个**σ-代数**：

1. $\Omega \in \mathcal{F}$;
2. 如果 $A \in \mathcal{F}$，那么 $A^c \in \mathcal{F}$；
3. 如果 $A_1, A_2, A_3, \ldots \in \mathcal{F}$，那么 $\bigcup_{n=1}^{\infty} A_n \in \mathcal{F}$。

这对$(\Omega, \mathcal{F})$构成一个**可测空间**。
:::

::: lean def:sigma-algebra
:::

字母σ（sigma）表示“和”，这是一个表示“联合”的旧词，它提醒我们规则3涉及可数多个集合。如下一命题所示，σ-代数对我们需要的其他运算也封闭。

::: proposition prop:ps-sigma-closed (一个σ-代数包含什么)
设$\mathcal{F}$是定义在$\Omega$上的σ-代数，且设$A, B, A_1, A_2, \ldots \in \mathcal{F}$。则

1. $\varnothing \in \mathcal{F}$;
2. $A \cup B \in \mathcal{F}$，以及对每个$n$的$A_1 \cup \cdots \cup A_n \in \mathcal{F}$；
3. $\bigcap_{n=1}^{\infty} A_n \in \mathcal{F}$，且$A \cap B \in \mathcal{F}$；
4. $A \setminus B \in \mathcal{F}$.
:::

::: proof
1. $\varnothing = \Omega^c$，并由规则1得$\Omega \in \mathcal{F}$，所以$\varnothing \in \mathcal{F}$由规则2得出。
2. 取$A_1 = A$，$A_2 = B$，并对$k \ge 3$取$A_k = \varnothing$。所有这些集合都在$\mathcal{F}$中，它们的并集是$A \cup B$，所以由规则3得$A \cup B \in \mathcal{F}$。对于$n$个集合，同样对$k > n$取$A_k = \varnothing$。
3. 由集合族的德摩根定律（@prop:sets-de-morgan-families），得$\bigcap_n A_n = \left(\bigcup_n A_n^c\right)^c$。每个$A_n^c$根据规则2属于$\mathcal{F}$，其并集根据规则3得到，其补集根据规则2得到。对于两个集合，使用序列$A, B, \Omega, \Omega, \ldots$。
4. $A \setminus B = A \cap B^c$，由规则2和第3部分可知它在$\mathcal{F}$中。
:::

::: lean prop:ps-sigma-closed
:::

在σ-代数内部，我们可以任意多次取补集、有限并、可数并、有限交、可数交以及差集，而始终不会离开这个家族。

::: example ex:ps-sigma-examples (σ-代数)
1. $\{\varnothing, \Omega\}$是一个σ-代数，是$\Omega$上最小的σ-代数。它只知道“有事发生”。
2. 幂集$\mathcal{P}(\Omega)$，即所有子集构成的族，是一个σ-代数，是$\Omega$上最大的σ-代数。
3. 对每个$A \subseteq \Omega$，族$\{\varnothing, A, A^c, \Omega\}$都是一个σ-代数。每个成员的补集仍是成员，成员的并集是这四个集合之一。
4. 在$\Omega = \mathbb{N}$上，满足$A$或$A$有限的$A^c$组成的集合族对补集和有限并封闭。它不是 σ-代数：它包含每个$\{2n\}$，但不包含这些集合的并$\{0, 2, 4, \ldots\}$，因为这个集合和它的补集都是无限的。
:::

小集合上的一个非例：在 $\Omega = \{1, 2, 3\}$ 上，族 $\{\varnothing, \{1\}, \{2\}, \Omega\}$ 不是 σ-代数。$\{1\}$ 的补集是 $\{2, 3\}$，而它缺失了。若补上缺失的补集与并，就得到 $\{\varnothing, \{1\}, \{2\}, \{3\}, \{1, 2\}, \{1, 3\}, \{2, 3\}, \Omega\}$，它正是 $\mathcal{P}(\Omega)$ 的全部。

## 由一个族生成的σ-代数

最后一个例子展示了一种方法。我们从一些希望成为事件的集合开始，然后加入规则所强制产生的所有集合。结果是包含给定集合的最小σ-代数。

::: proposition prop:ps-generated (生成的σ-代数)
设$\mathcal{C}$是$\Omega$的一个子集族。所有包含$\mathcal{C}$的$\Omega$上σ-代数的交集是一个σ-代数。我们把它记作$\sigma(\mathcal{C})$，称为由$\mathcal{C}$生成的σ-代数。它包含$\mathcal{C}$，并且包含在每一个包含$\mathcal{C}$的σ-代数中。
:::

::: proof
至少存在一个包含$\mathcal{C}$的σ-代数，即$\mathcal{P}(\Omega)$，因此交集是针对一个非空家族定义的。称这个交集为$\mathcal{G}$：一个集合属于$\mathcal{G}$，当且仅当它属于每一个包含$\mathcal{C} \subseteq \mathcal{F}$的σ-代数$\mathcal{F}$。每个这样的$\mathcal{F}$都包含$\Omega$，所以$\Omega \in \mathcal{G}$成立。若$A \in \mathcal{G}$，则$A$属于每个这样的$\mathcal{F}$，所以$A^c$属于其中每一个，且$A^c \in \mathcal{G}$成立。可数并集的情形类似处理。因此$\mathcal{G}$是一个σ-代数。每个这样的$\mathcal{F}$都包含$\mathcal{C}$，所以$\mathcal{G}$包含$\mathcal{C}$。且对每个这样的$\mathcal{F}$，有$\mathcal{G} \subseteq \mathcal{F}$，由交集的定义得出。
:::

::: lean prop:ps-generated
:::

::: example ex:ps-generated-two (两个事件的σ-代数)
设$A$和$B$是$\Omega$的两个处于一般位置的子集。它们把$\Omega$分成四块，即原子$A \cap B$、$A \cap B^c$、$A^c \cap B$和$A^c \cap B^c$，如图@fig:ps-sigma-algebra(a)所示。由@prop:ps-sigma-closed可知，每个原子都在$\sigma(\{A, B\})$中。原子的每个并集也都在其中。这样的并集共有$2^4 = 16$个，每个对应一种原子选择，图(b)列出了全部。这16个集合对补集和并集封闭：原子并集的补集是其余原子的并集。所以$\sigma(\{A, B\})$恰好有16个成员。@exr:ps-generated-partition用同样的方法处理$k$个原子。
:::

::: figure fig:ps-sigma-algebra {fig=p1-sigma-algebra width=1.0}
由两个事件生成的σ代数。（a）事件$A$（左）和事件$B$（右）将$\Omega$划分为四个原子。（b）$\sigma(\{A, B\})$的16个成员：每一个都是原子的并集，已用阴影标出。第一个是$\varnothing$，最后一个为$\Omega$。
:::

在$\mathbb{R}$上，最常用的σ-代数是由区间生成的。它是博雷尔集的σ-代数，记作$\mathcal{B}(\mathbb{R})$；在区间$[a, b]$上，它由$[a, b]$的子区间生成。它包含每个区间、每个开集、每个闭集、每个可数集，以及你在本书中会遇到的所有集合。@sec:ps-vitali表明它并不包含所有子集。

## 事件与概率

::: definition def:event-general (事件)
设$(\Omega, \mathcal{F})$是可测空间。一个**事件**是$\mathcal{F}$的一个成员。
:::

::: lean def:event-general
:::

一个事件不是$\Omega$的任意子集。它是一个模型能够测量的子集。在有限模型中，我们取$\mathcal{F} = \mathcal{P}(\Omega)$，所有子集都是事件，如同离散数学课程中的情况。

::: definition def:probability-space (概率空间)
设$(\Omega, \mathcal{F})$为一个可测空间。定义在$(\Omega, \mathcal{F})$上的**概率测度**是函数$\mathbb{P} : \mathcal{F} \to [0, 1]$，使得

1. $\mathbb{P}(\Omega) = 1$;
2. （可数可加性）如果$A_1, A_2, A_3, \ldots \in \mathcal{F}$两两不相交，则
$$ \mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) = \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$

三元组$(\Omega, \mathcal{F}, \mathbb{P})$则构成一个**概率空间**。
:::

::: lean def:probability-space
:::

两两不相交是指：对所有$i \ne j$，都有$A_i \cap A_j = \varnothing$。$\mathbb{P}$的取值在$[0, 1]$中，所以右边的级数各项非负。如下文所示，它的部分和不超过1，因此由@prop:ser-nonneg-bounded可知它收敛。由@prop:ser-rearrange-absolute可知，它的和与集合的排列顺序无关，这与并集与顺序无关相吻合。

这些是柯尔莫哥洛夫于1933年提出的公理@kolmogorov1933。它们没有说明概率“是什么”：是大量试验中的频率，是信念的程度，还是试验的对称性。它们只规定规则。每一种解释都必须遵守这些公理，本书的所有定理也都由这些公理推出。

::: proposition prop:ps-finite-additivity (空集与有限可加性)
设$(\Omega, \mathcal{F}, \mathbb{P})$为一个概率空间。则$\mathbb{P}(\varnothing) = 0$。若$A_1, \ldots, A_n \in \mathcal{F}$两两互斥，则$\mathbb{P}(A_1 \cup \cdots \cup A_n) = \mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n)$。
:::

::: proof
设 $c = \mathbb{P}(\varnothing)$。集合 $\varnothing, \varnothing, \varnothing, \ldots$两两不相交，因为 $\varnothing \cap \varnothing = \varnothing$，且它们的并集为 $\varnothing$。可数可加性给出 $c = c + c + c + \cdots$。右边部分和 $nc$收敛于 $c$。它们仅在 $c = 0$时收敛，因此 $\mathbb{P}(\varnothing) = 0$。

对于有限个集合，将$A_k = \varnothing$赋值为$k > n$。序列$A_1, A_2, \ldots$是两两不相交的，其并集为$A_1 \cup \cdots \cup A_n$。可数可加性给出和$\mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n) + 0 + 0 + \cdots$，该和即为有限和。
:::

::: lean prop:ps-finite-additivity
:::

现在我们可以检验离散数学课程的有限模型符合新的框架。

::: proposition prop:finite-space-is-probability-space (有限空间是概率空间)
设$\Omega$为有限集，设$p : \Omega \to [0, \infty)$为带有$\sum_{\omega \in \Omega} p(\omega) = 1$的权重。对$A \subseteq \Omega$定义$\mathbb{P}(A) = \sum_{\omega \in A} p(\omega)$。则$(\Omega, \mathcal{P}(\Omega), \mathbb{P})$构成一个概率空间。
:::

::: proof
由@ex:ps-sigma-examples可知，$\mathcal{P}(\Omega)$是σ-代数。对每个$A$，$0 \le \mathbb{P}(A) \le \sum_{\omega \in \Omega} p(\omega) = 1$，因为权重非负。此外$\mathbb{P}(\Omega) = 1$。

对于可数可加性，设$A_1, A_2, \ldots$是$\Omega$的两两不相交的子集，其并集为$A$。由于$\Omega$是有限的，且这些集合两两不相交，其中只有有限多个非空。设这些非空集合是$A_1, \ldots, A_m$中的一些。则$A = A_1 \cup \cdots \cup A_m$，且$A$中的每个结果恰好属于一个$A_k$。因此，对$A$的求和可以拆分：
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) = \sum_{k=1}^{m} \sum_{\omega \in A_k} p(\omega) = \sum_{k=1}^{m} \mathbb{P}(A_k) . $$
含$k > m$的项为$\mathbb{P}(\varnothing) = 0$，所以可数和等于这个有限和。
:::

::: lean prop:finite-space-is-probability-space
:::

::: example ex:ps-two-dice-space (两个骰子作为一个概率空间)
对于两个骰子，$\Omega = \{1, \ldots, 6\}^2$，$\mathcal{F} = \mathcal{P}(\Omega)$，共有$2^{36}$个元素，且对每个$\omega$，$p(\omega) = \frac{1}{36}$。由@prop:finite-space-is-probability-space可知，这是一个概率空间。如果我们只关心点数之和是否为7，也可以使用σ-代数$\{\varnothing, A, A^c, \Omega\}$，其中$\mathbb{P}(A) = \frac16$和$\mathbb{P}(A^c) = \frac56$。这是同一个$\Omega$上的更小的概率空间：它无法回答“红骰是6点吗？”这个问题，因为$B$不是它的事件。
:::

::: pitfall pit:ps-finite-additivity-not-enough (两个集合不够)
一个满足$\mathbb{P}(\Omega) = 1$，且对不相交的$A$和$B$满足$\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$的函数，不一定是概率测度。在$\mathbb{N}$上，取@ex:ps-sigma-examples（4）中的集族，当$A$有限时令$\mathbb{P}(A) = 0$，当$A^c$有限时令$\mathbb{P}(A) = 1$。它是有限可加的。但$\mathbb{N}$是不相交集合$\{n\}$的并集，所以可数可加性会给出$1 = 0 + 0 + \cdots = 0$。对可数多个集合的规则是一个真正的额外条件。
:::

::: check chk:ps-axioms
1. 在$\Omega = \{1, 2, 3, 4\}$上，找出包含$\{1\}$和$\{2\}$的最小σ-代数。它有多少个元素？
2. $\mathbb{N}$的有限子集族是$\mathbb{N}$上的σ-代数吗？请说明理由。
3. 在$\Omega = \{a, b, c\}$上，以$\mathbb{P}(\{a\}) = 0.5$、$\mathbb{P}(\{b\}) = 0.3$和$\mathbb{P}(\{c\}) = 0.3$定义，并通过求和方式扩展的函数，是一个概率测度吗？
:::
