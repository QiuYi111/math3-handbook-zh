---
title: 测度的唯一性
---

要知道一个测度在所有集合上的值，需要知道多少信息？本节回答：知道它在生成该 σ-代数的 π-系统上的值，再加上一个有限性条件就够了。在直线上，知道它在区间$(a, b]$上的值就够了。

## 有限测度

::: theorem thm:salg-uniqueness (有限测度的唯一性)
设$\mathcal{P}$是$X$上的一个π系统，设$\mu$和$\nu$是$\sigma(\mathcal{P})$上的有限测度，且对所有$A \in \mathcal{P}$有$\mu(X) = \nu(X)$和$\mu(A) = \nu(A)$。则$\mu = \nu$在$\sigma(\mathcal{P})$上成立。
:::

::: proof
设$\mathcal{D}$为满足$\mu(E) = \nu(E)$的集合$E \in \sigma(\mathcal{P})$组成的集合族。它包含$\mathcal{P}$。它是 Dynkin 系统。首先，$X \in \mathcal{D}$。其次，若$E \in \mathcal{D}$，则由@prop:salg-subadditive的第 1 部分（取有限值），$\mu(E^c) = \mu(X) - \mu(E) = \nu(X) - \nu(E) = \nu(E^c)$。最后，若$E_n \in \mathcal{D}$互不相交，则$\mu\left(\bigcup_n E_n\right) = \sum_n \mu(E_n) = \sum_n \nu(E_n) = \nu\left(\bigcup_n E_n\right)$。由@thm:salg-pi-lambda，得$\sigma(\mathcal{P}) \subseteq \mathcal{D}$。
:::

若$X \in \mathcal{P}$，则条件$\mu(X) = \nu(X)$已包含在$\mathcal{P}$上的相等条件中。两个假设都必要。

- 这个集合族必须是一个π系统。在@sec:salg-pi-lambda的已讨论情形中，$\mu = \delta_1 + \delta_3$与$\nu = \delta_2 + \delta_4$在$\{1, 2\}$、$\{2, 3\}$和$X$上一致，这些集合生成了$\{1, 2, 3, 4\}$的幂集，但$\mu \ne \nu$。
- 总质量在$X \notin \mathcal{P}$时必须一致。在$X = \{1, 2\}$上，取$\mathcal{P} = \{\{1\}\}$时，测度$\delta_1$和$\delta_1 + \delta_2$在$\mathcal{P}$处一致，在$\{2\}$处不同。

## σ-有限测度

::: proposition prop:salg-sigma-finite-uniqueness (σ-有限测度的唯一性)
设$\mathcal{P}$是$X$上的一个π系统，$\mu$和$\nu$是$\sigma(\mathcal{P})$上的测度，且在$\mathcal{P}$上一致。假设$\mathcal{P}$中存在集合$X_1 \subseteq X_2 \subseteq \dots$，使得对所有$n$都有$\bigcup_n X_n = X$和$\mu(X_n) < \infty$。那么$\mu = \nu$在$\sigma(\mathcal{P})$上成立。
:::

::: proof
固定$n$，令$\mu_n(E) = \mu(E \cap X_n)$和$\nu_n(E) = \nu(E \cap X_n)$对$E \in \sigma(\mathcal{P})$成立。它们是$\sigma(\mathcal{P})$上的有限测度：如果各$E_k$互不相交，那么各$E_k \cap X_n$也互不相交。对$A \in \mathcal{P}$，集合$A \cap X_n$属于$\mathcal{P}$，所以$\mu_n(A) = \nu_n(A)$，且$\mu_n(X) = \mu(X_n) = \nu(X_n) = \nu_n(X)$。由@thm:salg-uniqueness，得$\mu_n = \nu_n$。对$E \in \sigma(\mathcal{P})$，集合$E \cap X_n$递增到$E$，所以由@thm:salg-continuity得
$$ \mu(E) = \lim_n \mu(E \cap X_n) = \lim_n \nu(E \cap X_n) = \nu(E) . $$
:::

## 直线上的测度

@fig:salg-uniqueness展示了最重要的情形。对于$\mathcal{B}(\mathbb{R})$上的有限测度$\mu$，令$F(x) = \mu((-\infty, x])$。图（b）展示了这样一个$F$：它递增，点质量使它发生跳跃。$(a, b]$的测度就是图形上升的量$F(b) - F(a)$。

::: figure fig:salg-uniqueness {fig=n6-salg-uniqueness width=0.95}
（a）三条半直线$(-\infty, x_1]$、$(-\infty, x_2]$、$(-\infty, x_3]$。它们构成一个π系统，生成博雷尔集。（b）一个测度对应的函数$F(x) = \mu((-\infty, x])$，该测度有光滑部分和一个点质量，其中$F$发生跳跃。$(a, b]$的测度等于上升量$F(b) - F(a)$。
:::

::: corollary cor:salg-line (直线上的测度)
设$\mu$和$\nu$是定义在$\mathcal{B}(\mathbb{R})$上的测度，且对所有$a < b$有$\mu((a, b]) = \nu((a, b]) < \infty$。则$\mu = \nu$。若$\mu$和$\nu$为有限测度，且对所有$x$有$\mu((-\infty, x]) = \nu((-\infty, x])$，则$\mu = \nu$。
:::

::: proof
当$a < b$时，区间$(a, b]$与$\emptyset$一起构成一个π系统，生成$\mathcal{B}(\mathbb{R})$（@prop:salg-borel-generators），且$X_n = (-n, n]$递增到$\mathbb{R}$。应用@prop:salg-sigma-finite-uniqueness。对于第二个结论，半直线构成一个生成$\mathcal{B}(\mathbb{R})$的π系统，且由@thm:salg-continuity得$\mu(\mathbb{R}) = \lim_n \mu((-\infty, n]) = \nu(\mathbb{R})$。应用@thm:salg-uniqueness。
:::

所以，在$\mathcal{B}(\mathbb{R})$上最多存在一个满足$\mu((a, b]) = b - a$对所有$a < b$成立的测度。第三章表明，存在这样的测度，即勒贝格测度，并且更一般地，对于每一个递增的右连续函数$F$，都存在一个满足$\mu((a, b]) = F(b) - F(a)$的测度。

@cor:salg-line中的有限性是必要的。设$\mu$是$\mathcal{B}(\mathbb{R})$上的计数测度，并令$\nu = 2 \mu$。每个满足$a < b$的区间$(a, b]$都是无限的，所以$\mu((a, b]) = \nu((a, b]) = \infty$。但$\mu(\{0\}) = 1$且$\nu(\{0\}) = 2$。

在平面中，以及在$\mathbb{R}^n$中，盒子$(a_1, b_1] \times \dots \times (a_n, b_n]$扮演了区间的作用。两个这样的盒子的交集要么是一个盒子，要么是空集，因此它们构成一个π-系统，并通过@prop:salg-dyadic生成$\mathcal{B}(\mathbb{R}^n)$。所以，对$\mathcal{B}(\mathbb{R}^n)$上的测度，若其在有界盒子上有限，则由其在盒子上的取值唯一确定。特别地，至多存在一个测度使得每个盒子的测度等于其体积。

::: check chk:salg-uniqueness
1. 设$\mu$和$\nu$是定义在$\mathcal{B}(\mathbb{R})$上的概率测度，且对所有$x$有$\mu([x, \infty)) = \nu([x, \infty))$。证明$\mu = \nu$。
2. 找出$\mathcal{B}(\mathbb{R})$上两个不同的测度，它们在所有开区间上一致。
3. 设$F(x) = \mu((-\infty, x])$，其中$\mu$是有限测度。用$F$表示$\mu(\{a\})$。
:::
