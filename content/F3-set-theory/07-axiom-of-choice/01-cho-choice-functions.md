---
title: 选择函数
---

选择公理指出存在某个函数，但并未说明是哪一个。本节命名了这些函数，并给出了选择公理的三种其他形式。每种形式出现在数学的不同部分，你可以根据当前证明的需求选用其中一种。

::: definition def:cho-choice-function (选择函数)
设 $\mathcal{F}$ 是一个非空集合的集合。$\mathcal{F}$ 的一个**选择函数**是定义在 $\mathcal{F}$ 上的函数 $f$，使得对每个 $X \in \mathcal{F}$ 都有 $f(X) \in X$。
:::

::: lean def:cho-choice-function
:::

选择公理（@def:zfc-choice）指出，每个由非空集合组成的集合族都有一个选择函数。@fig:cho-choice-function展示了五个集合组成的集合族的一个选择函数。许多集合族都有规则可用，因此不需要公理。由自然数组成的非空集合的集合族有一个选择函数，它选取最小元素。有限集合族可以通过对其大小作归纳来构造选择函数，一次选一个。当无限集合族没有规则可用时，选择公理才是必需的，例如由$\mathbb{R}$的所有非空子集组成的集合族。

::: figure fig:cho-choice-function {fig=f3-cho-choice-function width=0.85}
一个由五个非空集合组成的集合族 $X_1, \dots, X_5$ 和一个选择函数 $f$。彩色的点 $f(X_i)$ 是选择函数 $f$ 从集合 $X_i$ 中选出的点。
:::

::: proposition prop:cho-forms (选择公理的形式)
在ZF公理系统下，这些命题是等价的。

1. 每组非空集合都有一个选择函数。
2. 对于每个非空集合族$(A_i)_{i \in I}$，其积集$\prod_{i \in I} A_i$非空。
3. 每一个满射$f \colon A \to B$都有一个右逆：一个函数$g \colon B \to A$，满足对每个$b \in B$都有$f(g(b)) = b$。
4. 对于两两不相交的非空集合组成的集合族$\mathcal{F}$，存在集合$S$，使得对每个$X \in \mathcal{F}$，$S \cap X$恰好有一个元素。
:::

::: proof
1 蕴含 2。设 $c$ 是集合 $\{A_i : i \in I\}$ 的一个选择函数。则 $i \mapsto c(A_i)$ 在积集中。

由 2 推出 3。对$b \in B$，纤维$f^{-1}[\{b\}]$非空，因为$f$是满射。积$\prod_{b \in B} f^{-1}[\{b\}]$的元素$g$是一个满足$g(b) \in f^{-1}[\{b\}]$的函数，即$f(g(b)) = b$。

由 3 蕴含 4。设$A = \bigcup \mathcal{F}$。因为各集合互不相交，每个$x \in A$恰好属于一个$X \in \mathcal{F}$。设$f(x)$为该$X$。则$f \colon A \to \mathcal{F}$是满射，因为每个$X$非空。设$g$是右逆，设$S$为$g$的值域。对$X \in \mathcal{F}$，点$g(X)$在$S \cap X$中。若$y = g(Y)$在$S \cap X$中，则$Y = f(y) = X$，所以$y = g(X)$。

由 4 蕴含 1。设$\mathcal{F}$是一族非空集合。对每个$X \in \mathcal{F}$，集合$\{X\} \times X$非空且两两不相交。设$S$与每个这样的集合恰好交于一个元素对。则$S$是一个元素对的集合，它是一个函数，定义域为$\mathcal{F}$，且满足$S(X) \in X$。
:::

::: lean prop:cho-forms
:::

一个集合$S$如同第4部分所述，是$\mathcal{F}$的一个横截集。第3部分是F1第5章的一道练习题，该题利用选择公理（@exr:fun-right-inverse-choice）证明了它。命题2蕴含命题3的证明就是这道练习题。按照第6章的说法，第2部分指出：非零基数的乘积仍是非零的。

::: pitfall
从一个非空集合中选一个元素，不需要选择公理。它用到的是逻辑中一条规则：可以给存在性命题的见证命名。只有当证明同时从无穷多个集合中取元素，又没有规则指明怎么取时，才需要选择公理。
:::

::: check chk:cho-choice-functions
1. 给出$\mathbb{Z}$的非空子集族的一个选择函数，不使用选择公理。
2. 给出$\mathbb{R}$的非空开区间$(a, b)$的集合族的一个选择函数，不使用选择公理。
3. 这个证明用了@prop:cho-forms的哪种形式：“每个满足$y \ge 0$的$y \in \mathbb{R}$都有平方根，所以为每个$y$选一个”？这里需要选择公理吗？
:::
