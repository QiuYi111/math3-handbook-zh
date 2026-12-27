---
title: 测度
---

一个测度为每个可测集赋予一个大小，可数不相交并集的大小等于各部分大小之和。本节从有限集上的权重开始，给出定义及主要例子，并证明集合极限所遵循的规则。

## 有限集合上的权重

给$X = \{a, b, c, d, e\}$的每个点赋一个权重：
$$ w(a) = 0.10, \quad w(b) = 0.30, \quad w(c) = 0.15, \quad w(d) = 0.25, \quad w(e) = 0.20 . $$
对$E \subseteq X$，设$\mu(E)$为$E$中各点权重之和，如@fig:salg-weights所示。所以$\mu(\{b, d\}) = 0.30 + 0.25 = 0.55$，$\mu(\emptyset) = 0$，$\mu(X) = 1$。若$E$与$F$互不相交，则$E \cup F$的点是$E$的点加上$F$的点，所以$\mu(E \cup F) = \mu(E) + \mu(F)$。例如$\mu(\{a, c\}) + \mu(\{b, d\}) = 0.25 + 0.55 = 0.80 = \mu(\{a, b, c, d\})$。若$E$与$F$相交，则$E \cap F$的权重在$\mu(E) + \mu(F)$中被计算了两次，所以$\mu(E \cup F) \le \mu(E) + \mu(F)$。

::: figure fig:salg-weights {fig=n6-salg-weights width=0.7}
五个点$a, \dots, e$上的测度，画成高度为$0.10$、$0.30$、$0.15$、$0.25$和$0.20$的竖条。集合的测度是其竖条的总高度。在$b$和$d$上的竖条已标出：$\mu(\{b, d\}) = 0.55$。
:::

在无限集上，我们要求同样的规则对可数多个集合也成立。大小可以是无限的，所以测度取值于$[0, \infty]$，即数$t \ge 0$和一个比它们都大的符号$\infty$，且$t + \infty = \infty + t = \infty$。取值于$[0, \infty]$的项组成的级数总有和：若某项为$\infty$或部分和无界，和为$\infty$；否则为部分和的极限。这样的级数可以按任意顺序求和。双级数$\sum_{m, n} t_{mn}$也可以先对$m$求和，或先对$n$求和，因为一种顺序的每个部分和都不超过另一种顺序的全和。

::: definition def:salg-measure (测度)
设$(X, \mathcal{A})$为一个可测空间。定义在$\mathcal{A}$上的**测度**是函数$\mu : \mathcal{A} \to [0, \infty]$，满足

1. $\mu(\emptyset) = 0$;
2. $\mu\left(\bigcup_{n=1}^\infty E_n\right) = \sum_{n=1}^\infty \mu(E_n)$，其中$E_1, E_2, \dots \in \mathcal{A}$互不相交。

三元组$(X, \mathcal{A}, \mu)$是**测度空间**。测度$\mu$若满足$\mu(X) < \infty$，称为**有限测度**；若存在$X_n \in \mathcal{A}$中的集合满足$\mu(X_n) < \infty$，且满足$X = \bigcup_n X_n$，称为**σ-有限测度**。
:::

规则2是可数可加性，是第一章中勒贝格提出的第三条规则。将$E_n = \emptyset$代入$n > N$可得有限可加性：$\mu(E_1 \cup \dots \cup E_N) = \mu(E_1) + \dots + \mu(E_N)$对不相交的$E_1, \dots, E_N$成立。具有$\mu(X) = 1$的测度是P1的概率，而@fig:salg-weights的测度为一。

## 例子

::: example ex:salg-measure-examples (计数、狄拉克与点质量)
设$X$为一个集合，配备σ-代数$\mathcal{P}(X)$。

1. **计数测度** 给有限集$E$其点的个数$\#E$，给无限集赋值$\infty$。设$E_1, E_2, \dots$互不相交。若所有集合均为有限且仅有有限多个非空，则并集的点数等于各数之和。否则并集为无限，且各数之和为$\infty$，因为要么某个$E_n$为无限，要么有无穷多个项至少为$1$。
2. 固定$a \in X$。在$a$处的**狄拉克测度**：若$a \in E$，则为$\delta_a(E) = 1$；若$a \notin E$，则为$\delta_a(E) = 0$。对于互不相交的集合$E_n$，点$a$至多属于其中一个，所以若$a$在并集中，则$\sum \delta_a(E_n)$中恰有一项为$1$，否则一项也没有。
3. 设$x_1, x_2, \dots$为$X$中的点，$w_1, w_2, \dots \ge 0$。则$\mu = \sum_i w_i \delta_{x_i}$，即$\mu(E) = \sum_{i : x_i \in E} w_i$，是一个测度。可数可加性就是$\sum_n \sum_i w_i \delta_{x_i}(E_n)$中两个求和的交换。@fig:salg-weights的权重就是五点情形。
:::

$\mathbb{N}$上的计数测度是σ-有限的，因为$\mathbb{N}$是集合$\{n\}$的并，每个测度为$1$。$\mathbb{R}$上的计数测度不是σ-有限的：有限计数测度的集合是有限集，可数个有限集的并是可数集，而$\mathbb{R}$不是。勒贝格测度在$\mathbb{R}$上（第三章）是σ-有限的，因为$\mathbb{R} = \bigcup_n [-n, n]$。

## 测度的规则

::: proposition prop:salg-subadditive (单调且可数次可加的)
设$(X, \mathcal{A}, \mu)$为一个测度空间，设$E, F, E_1, E_2, \dots \in \mathcal{A}$。

1. 如果$E \subseteq F$，则$\mu(E) \le \mu(F)$，且$\mu(F \setminus E) = \mu(F) - \mu(E)$当$\mu(E) < \infty$时成立。
2. $\mu(E \cup F) + \mu(E \cap F) = \mu(E) + \mu(F)$.
3. $\mu\left(\bigcup_n E_n\right) \le \sum_n \mu(E_n)$.
:::

::: proof
1. 集合$E$和$F \setminus E$互不相交，且并集为$F$，因此$\mu(F) = \mu(E) + \mu(F \setminus E) \ge \mu(E)$。若$\mu(E)$是有限的，则减去它。
2. 三个互不相交的集合$E \setminus F$、$E \cap F$和$F \setminus E$的并集是$E \cup F$，因此左边是$\mu(E \setminus F) + 2 \mu(E \cap F) + \mu(F \setminus E)$。右边相同，因为$\mu(E) = \mu(E \setminus F) + \mu(E \cap F)$，同样地对$F$也成立。
3. 让这些集合两两不交：令$F_1 = E_1$，并令$F_n = E_n \setminus (E_1 \cup \dots \cup E_{n-1})$（$n \ge 2$）。$\bigcup_n E_n$中的点属于第一个满足$x \in E_n$的$F_n$，其中$n$；它不属于任何其他的$F_m$。所以$F_n$两两不交，它们的并与$E_n$的并相同，且$F_n \subseteq E_n$。由@def:salg-measure中的规则 2 和第 1 部分，$\mu\left(\bigcup_n E_n\right) = \sum_n \mu(F_n) \le \sum_n \mu(E_n)$。
:::

## 连续性

现在，限制需要的规则画在了@fig:salg-continuity中。假设长度是定义在一个包含区间的σ-代数上的测度，正如第三章所证明的那样。区间$A_n = [0, 1 - 2^{-n})$增加到$[0, 1)$，它们的长度$\frac12, \frac34, \frac78, \dots$增加到$1$，即并集的长度。

::: figure fig:salg-continuity {fig=n6-salg-continuity width=0.95}
(a) 递增区间$A_n = [0, 1 - 2^{-n})$、$n = 1, \dots, 5$，其长度递增至并集$[0, 1)$的长度$1$。(b) 递减集合$A_n = \{n, n + 1, \dots\}$，其中$\mathbb{N}$、$n = 1, \dots, 4$。每个集合的测度为$\infty$（计数测度），且它们的交集为空。
:::

::: theorem thm:salg-continuity (测度的连续性)
设$(X, \mathcal{A}, \mu)$为一个测度空间。

1. 如果$A_1 \subseteq A_2 \subseteq \dots$在$\mathcal{A}$中，则$\mu\left(\bigcup_n A_n\right) = \lim_n \mu(A_n)$。
2. 如果$A_1 \supseteq A_2 \supseteq \dots$在$\mathcal{A}$和$\mu(A_1) < \infty$中，则$\mu\left(\bigcap_n A_n\right) = \lim_n \mu(A_n)$。
:::

::: proof
1. 把并集分割成$n \ge 2$对应的环$F_1 = A_1$和$F_n = A_n \setminus A_{n-1}$。它们互不相交，且$A_n = F_1 \cup \dots \cup F_n$。所以
$$ \mu\left(\bigcup_n A_n\right) = \sum_{n=1}^\infty \mu(F_n) = \lim_{N \to \infty} \sum_{n=1}^N \mu(F_n) = \lim_{N \to \infty} \mu(A_N) . $$
2. 集合$A_1 \setminus A_n$递增，其并集为$A_1 \setminus \bigcap_n A_n$。由@prop:salg-subadditive的第1部分和本章第1部分，且所有值均为有限值，
$$ \mu(A_1) - \mu\left(\bigcap_n A_n\right) = \lim_n \left(\mu(A_1) - \mu(A_n)\right) = \mu(A_1) - \lim_n \mu(A_n) . $$
约去$\mu(A_1)$，结果为有限值。
:::

第2部分需要一个测度有限的集合。设$\mu$是$\mathbb{N}$上的计数测度，并设$A_n = \{n, n + 1, \dots\}$，如@fig:salg-continuity(b)所示。每个$A_n$都测度无限，因此对所有$n$，$\mu(A_n) = \infty$。没有数属于每一个$A_n$，所以$\bigcap_n A_n = \emptyset$的测度为$0$，且$0 \ne \lim \infty$。只要某个$A_m$的测度有限就足够，因为可以从$A_m$开始取序列。

该定理有一个逆定理，在第三章中很有用：一个有限可加的$\mu$，具有$\mu(\emptyset) = 0$，且在递增序列上连续，则是一个测度。确实，对于不相交的$E_n$，其有限并集$A_N = E_1 \cup \dots \cup E_N$递增至$\bigcup_n E_n$，且$\mu(A_N) = \sum_{n \le N} \mu(E_n)$。

::: check chk:salg-measures
1. 对于@fig:salg-weights的权重，计算$\mu(\{a, b, c\})$、$\mu(\{c, d, e\})$和$\mu(\{a, b, c\} \cup \{c, d, e\})$，并验证@prop:salg-subadditive的第2部分。
2. 设$\mu = 2 \delta_0 + 3 \delta_1$在$\mathcal{P}(\mathbb{R})$上。求$\mu([0, 1])$、$\mu((0, 1))$和$\mu(\{1, 2, 3\})$。
3. 设$\mu$是定义在$\mathbb{N}$和$A_n = \{1, \dots, n\}$上的计数测度。@thm:salg-continuity的第一部分说明了什么？
:::
