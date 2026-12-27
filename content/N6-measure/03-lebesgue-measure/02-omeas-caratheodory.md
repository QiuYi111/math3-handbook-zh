---
title: 卡拉泰奥多里检验
---

我们只保留那些能把其他集合干净地切开的集合，作为外测度的可测集。@fig:omeas-split展示了这个检验。集合$A$把测试集$E$切成两部分：在$A$里面的部分，和在$A$外面的部分。如果对每个$E$，这两部分的外测度之和都等于$E$的外测度，它就通过了检验。

::: figure fig:omeas-split {fig=n6-omeas-split width=0.95}
卡拉泰奥多里检验。左图：面积为$1.44\pi$的椭圆$E$被圆盘$A$（虚线）切成深色部分$E \cap A$和浅色部分$E \setminus A$，两部分面积之和等于$E$的面积。右图：在直线上，$E = [0.3, 1.6]$被射线$A = [1, \infty)$切成长度分别为$0.7$和$0.6$的两段，两段长度之和为$1.3$。
:::

右图是我们用@thm:omeas-interval已经会算的：$1.3 = 0.7 + 0.6$。而对每个$E$都通过检验则要求高得多；@sec:omeas-lebesgue证明了射线都满足这一点。

## 可测集合

::: definition def:omeas-caratheodory (卡拉泰奥多里可测集)
设$\mu^*$是$X$上的外测度。集合$A \subseteq X$称为**卡拉泰奥多里可测的**，或称$\mu^*$-可测的，如果
$$ \mu^*(E) = \mu^*(E \cap A) + \mu^*(E \setminus A) \quad \text{for every } E \subseteq X. $$ {#eq:omeas-caratheodory}
我们用 $\mathcal{M}_{\mu^*}$ 表示 $\mu^*$-可测集的族。
:::

有两点让这个检验更容易用。第一，$E = (E \cap A) \cup (E \setminus A)$，所以次可加性总是给出$\mu^*(E) \le \mu^*(E \cap A) + \mu^*(E \setminus A)$。只需证明不等式$\ge$。第二，如果$\mu^*(E) = \infty$，这个不等式立即成立。因此，$A$可测，当且仅当
$$ \mu^*(E \cap A) + \mu^*(E \setminus A) \le \mu^*(E) \quad \text{for every } E \text{ with } \mu^*(E) < \infty. $$ {#eq:omeas-caratheodory-half}

只要有一个测试集不合格，检验就不通过。这里再列出@ex:omeas-outer-examples中的外测度。

::: example ex:omeas-caratheodory-examples
1. 对于计数外测度，每一个集合都通过了检验：$E$中的点数等于$E \cap A$中的点数加上$E \setminus A$中的点数。
2. 设$\mu^*(E) = 1$，其中$E$在至少有两个点的集合$X$上非空。取$A$，使其满足$\varnothing \ne A \ne X$，取测试集$E = X$。于是$\mu^*(X \cap A) + \mu^*(X \setminus A) = 1 + 1 > 1 = \mu^*(X)$，所以$A$不成立。只有$\varnothing$和$X$是可测的。
3. 令$\mu^*(E) = 0$，当$E \subseteq \mathbb{R}$可数时；否则为$1$。可数集$A$通过检验：$\mu^*(E \cap A) = 0$，而$E \setminus A$可数当且仅当$E$可数，所以$\mu^*(E \setminus A) = \mu^*(E)$。同样，补集可数的集合也通过检验。若集合$A$使$A$和$\mathbb{R} \setminus A$都不可数，它就以$E = \mathbb{R}$为测试集而不合格。因此，可测集就是可数集及其补集；它们构成一个$\sigma$-代数，第2章见过这样的代数。
:::

外测度为$0$的集合总通过检验。

::: proposition prop:omeas-null-measurable
若$\mu^*(N) = 0$，则$N$是$\mu^*$-可测的，且$N$的每一个子集也是可测的。
:::

::: proof
对测试集$E$，由单调性有$\mu^*(E \cap N) \le \mu^*(N) = 0$和$\mu^*(E \setminus N) \le \mu^*(E)$。所以@eq:omeas-caratheodory-half成立。$N$的任意子集的外测度也为$0$。
:::

## 卡拉泰奥多里定理

在@ex:omeas-caratheodory-examples的每个例子中，可测集都构成一个$\sigma$-代数，并且$\mu^*$在它上面可数可加。这一点总是成立。

::: theorem thm:omeas-caratheodory (卡拉泰奥多里)
设$\mu^*$是$X$上的外测度。那么$\mathcal{M}_{\mu^*}$是一个$\sigma$-代数，且$\mu^*$限制在$\mathcal{M}_{\mu^*}$上得到的$\mu$是一个测度。测度$\mu$是完备的：测度为$0$的集合的每个子集都在$\mathcal{M}_{\mu^*}$中。
:::

证明之前，先用一个小情形说明主要步骤。在直线上取$A = [0, 1]$、$B = [0.5, 2]$和测试集$E = [-1, 3]$。先用$A$切$E$，再用$B$切$A$外面的部分。这样得到三部分：$[0, 1]$、$(1, 2]$和$[-1, 0) \cup (2, 3]$，长度分别为$1$、$1$和$2$。前两部分合起来是$E \cap (A \cup B) = [0, 2]$，最后一部分是$E \setminus (A \cup B)$。如果$A$和$B$都能干净地切开，那么$A \cup B$也能。证明中用外测度代替长度来做这件事。

::: proof
我们分四步进行。

*第1步：补集。* 把$A$换成$X \setminus A$时，@eq:omeas-caratheodory不变，因为$E \cap (X \setminus A) = E \setminus A$和$E \setminus (X \setminus A) = E \cap A$。另外，$\varnothing$也通过检验。所以$\mathcal{M}_{\mu^*}$包含$\varnothing$，并且对取补集封闭。

*第2步：有限并。* 设$A, B \in \mathcal{M}_{\mu^*}$，再设$E \subseteq X$。先对$A$用测试集$E$检验，再对$B$用测试集$E \setminus A$检验：
$$ \mu^*(E) = \mu^*(E \cap A) + \mu^*(E \setminus A) = \mu^*(E \cap A) + \mu^*((E \setminus A) \cap B) + \mu^*(E \setminus (A \cup B)). $$
集合$E \cap A$和$(E \setminus A) \cap B$合起来构成$E \cap (A \cup B)$，所以由次可加性，它们的外测度之和至少为$\mu^*(E \cap (A \cup B))$。因此$\mu^*(E) \ge \mu^*(E \cap (A \cup B)) + \mu^*(E \setminus (A \cup B))$，且$A \cup B$通过检验。由第1步，$A \cap B = X \setminus ((X \setminus A) \cup (X \setminus B))$和$A \setminus B = A \cap (X \setminus B)$也通过检验。所以$\mathcal{M}_{\mu^*}$是一个代数。

*第3步：可数不交并。* 设$A_1, A_2, \dots \in \mathcal{M}_{\mu^*}$两两不交，$B_n = A_1 \cup \dots \cup A_n$，$B = \bigcup_j A_j$。我们断言，对每个$E$和每个$n$，
$$ \mu^*(E \cap B_n) = \sum_{j=1}^{n} \mu^*(E \cap A_j). $$ {#eq:omeas-finite-additive}
当$n = 1$时这是显然的。若它对$n - 1$成立，就用测试集$E \cap B_n$检验$A_n$。由于$A_j$两两不交，$(E \cap B_n) \cap A_n = E \cap A_n$和$(E \cap B_n) \setminus A_n = E \cap B_{n-1}$，所以$\mu^*(E \cap B_n) = \mu^*(E \cap A_n) + \mu^*(E \cap B_{n-1})$，由归纳法得证。

由第2步，$B_n \in \mathcal{M}_{\mu^*}$。由于$E \setminus B_n \supseteq E \setminus B$，由单调性和@eq:omeas-finite-additive得
$$ \mu^*(E) = \mu^*(E \cap B_n) + \mu^*(E \setminus B_n) \ge \sum_{j=1}^{n} \mu^*(E \cap A_j) + \mu^*(E \setminus B). $$
这对每一个$n$都成立，因此我们可以令$n \to \infty$：
$$ \mu^*(E) \ge \sum_{j=1}^{\infty} \mu^*(E \cap A_j) + \mu^*(E \setminus B) \ge \mu^*(E \cap B) + \mu^*(E \setminus B), $$ {#eq:omeas-countable-step}
最后一步是次可加性，因为$E \cap B = \bigcup_j (E \cap A_j)$。所以$B \in \mathcal{M}_{\mu^*}$。

代数中可数个集合$C_1, C_2, \dots$的并，等于集合$A_j = C_j \setminus (C_1 \cup \dots \cup C_{j-1})$的不交并，而这些集合由第2步仍在代数中。所以$\mathcal{M}_{\mu^*}$对可数并封闭，是一个$\sigma$-代数。

*第4步：测度。* 在@eq:omeas-countable-step中取$E = B$。两端相等，所以其中每个不等式都是等号：
$$ \mu^*(B) = \sum_{j=1}^{\infty} \mu^*(A_j). $$
所以$\mu$在$\mathcal{M}_{\mu^*}$上可数可加，并且$\mu(\varnothing) = 0$。它是一个测度。完备性由@prop:omeas-null-measurable得到。
:::

这个证明只用到外测度的三条性质。所以同一定理也给出勒贝格测度（@sec:omeas-lebesgue）、预测度的延拓（@sec:omeas-extension），以及第13章的豪斯多夫测度。

## 检验的含义

勒贝格自己的定义更贴近直观。如果集合$A \subseteq [a, b]$的外测度等于内测度$(b - a) - m^*([a, b] \setminus A)$，他就称它可测，即
$$ m^*(A) + m^*([a, b] \setminus A) = b - a. $$ {#eq:omeas-lebesgue-original}
这就是对单个测试集$E = [a, b]$的卡拉泰奥多里检验；对有界集，两种定义一致（@exr:omeas-lebesgue-original）。对每个$E$都检验，既不需要区间，也不需要内测度，所以对任意集合上的任意外测度都有意义。

::: remark rem:omeas-vitali-fails
维塔利集$V$不是勒贝格可测的。如果它可测，那么它的平移$V + q$（由@sec:omeas-outer给出）由@sec:omeas-lebesgue也可测，而@thm:omeas-caratheodory会给出$m^*$在它们上可数可加，这是不可能的。
:::

::: check chk:omeas-caratheodory
1. 设$\mu^*$是$X$上的计数外测度乘以$\infty$：$\mu^*(\varnothing) = 0$，其余情况$\mu^*(E) = \infty$。哪些集合可测？
2. 由定义证明：若$A$是$\mu^*$-可测的，且$\mu^*(A \triangle B) = 0$，那么$B$是$\mu^*$-可测的。
3. 在第3步中，证明何时使用了$A_j$互不相交这一性质？
:::
