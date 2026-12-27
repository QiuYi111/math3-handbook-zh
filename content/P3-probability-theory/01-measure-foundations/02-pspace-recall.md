---
title: 回顾概率空间
---

P1 的@thm:rv-uniqueness指出，直线上的分布律由它的分布函数唯一确定。分布函数只给出半直线$(-\infty, x]$的概率，而分布律给出所有 Borel 集的概率。为什么半直线就够了？一个简单的例子说明这需要理由。

::: example ex:pspace-two-sets (两个不确定概率的集合)
设$\Omega = \{1, 2, 3, 4\}$，所有子集都是事件。设$\mathbb{P}$为均匀概率，设$\mathbb{Q}$给点$1$和$4$各赋予质量$\frac12$，给点$2$和$3$赋予零。这两个集合$\{1, 2\}$和$\{1, 3\}$生成$\Omega$的全部子集：它们的交是$\{1\}$，再加上补和并就能得到每个点。然而
$$ \mathbb{P}(\{1, 2\}) = \mathbb{Q}(\{1, 2\}) = \tfrac12 , \qquad \mathbb{P}(\{1, 3\}) = \mathbb{Q}(\{1, 3\}) = \tfrac12 , $$
而$\mathbb{P}(\{1\}) = \frac14$和$\mathbb{Q}(\{1\}) = \frac12$同时成立。这两个概率在生成这个 σ-代数的一族集合上相等，却并不相同。
:::

这一族集合$\{ \{1, 2\}, \{1, 3\} \}$不关于交封闭，问题就出在这里。半直线关于交封闭，因为$(-\infty, x] \cap (-\infty, y] = (-\infty, \min(x, y)]$。本节回顾 N6 中的事实，把这一说明变成证明。

## 概率空间与零概率事件

概率空间$(\Omega, \mathcal{F}, \mathbb{P})$是一个集合$\Omega$、由$\Omega$的子集组成的 σ-代数$\mathcal{F}$，以及满足$\mathbb{P}(\Omega) = 1$的可数可加函数$\mathbb{P} \colon \mathcal{F} \to [0, 1]$（P1，@def:probability-space）。用 N6 的话说，它是一个总质量为$1$的测度空间。

一个事件$N$如果满足$\mathbb{P}(N) = 0$，就称为*零事件*。如果某个性质不成立的那些结果组成的集合包含在一个零事件中，就说这个性质*几乎必然*成立，记作 a.s.，也就是 N6 中的“几乎处处”，以及 N3 中勒贝格测度下的“几乎处处”，只是换成了概率的语言。在@ex:pspace-first-head-even中，正面几乎必然出现：全零序列是唯一没有正面的结果，而它是一个零事件。

定义说的是“包含在一个零事件中”，而不是“是一个零事件”。性质不成立的那个集合不必是事件。例如，取两个随机变量$X$和$Y$，满足$X = Y$几乎必然成立，并在一个零事件的子集上改变$Y$，而这个子集本身不是事件。新的$Y$可能不再可测。完备化消除了这种麻烦：它把所有的零事件的子集都加进$\mathcal{F}$。

::: proposition prop:pspace-complete (概率空间的完备化)
设$(\Omega, \mathcal{F}, \mathbb{P})$为概率空间，设$\mathcal{N}$为零事件的所有子集组成的族。设$\bar{\mathcal{F}}$为形如$A \cup M$的集合组成的族，其中$A \in \mathcal{F}$且$M \in \mathcal{N}$，并令$\bar{\mathbb{P}}(A \cup M) = \mathbb{P}(A)$。则：

1. $\bar{\mathcal{F}}$是包含$\mathcal{F}$和$\mathcal{N}$的一个σ-代数；
2. $\bar{\mathbb{P}}$是定义良好的，并且是$\bar{\mathcal{F}}$上的概率，它延拓了$\mathbb{P}$；
3. 一个$\bar{\mathbb{P}}$-零集的每个子集都在$\bar{\mathcal{F}}$中，而且$\bar{\mathbb{P}}$是$\bar{\mathcal{F}}$上延拓$\mathbb{P}$的唯一概率。
:::

::: proof
每个$M \in \mathcal{N}$都包含在一个零事件$N$中。可数个集合$A_k \cup M_k$的并是$(\bigcup A_k) \cup (\bigcup M_k)$，且$\bigcup M_k$包含在零事件$\bigcup N_k$中。再看补集，设$M \subseteq N$，则
$$ (A \cup M)^c = (A^c \cap N^c) \cup (A^c \cap N \cap M^c) , $$
其中$A^c \cap N^c \in \mathcal{F}$和$A^c \cap N \cap M^c \subseteq N$。这证明了第一部分。

如果$A \cup M = A' \cup M'$，其中$M \subseteq N$且$M' \subseteq N'$，那么$A$和$A'$只在$N \cup N'$内不同。因此$|\mathbb{P}(A) - \mathbb{P}(A')| \le \mathbb{P}(N \cup N') = 0$，所以$\bar{\mathbb{P}}$是定义良好的。如果集合$A_k \cup M_k$互不相交，那么$A_k$也互不相交，且$\bar{\mathbb{P}}(\bigcup (A_k \cup M_k)) = \mathbb{P}(\bigcup A_k) = \sum \mathbb{P}(A_k)$。这就证明了第 2 部分。

一个$\bar{\mathbb{P}}$-零集$A \cup M$具有$\mathbb{P}(A) = 0$，因此落在零事件$A \cup N$中，它的子集都在$\mathcal{N}$中。任何$\mathbb{Q}$的$\mathbb{P}$扩张都具有$\mathbb{P}(A) \le \mathbb{Q}(A \cup M) \le \mathbb{P}(A \cup N) = \mathbb{P}(A)$。这就证明了第3部分。
:::

$[0, 1]$的博雷尔集在$\lambda$下的完备化，就是勒贝格可测集构成的σ-代数。本卷大部分内容在可能完备、也可能不完备的空间上展开。结论不会改变，因为一个事件与它在完备化中的版本只相差一个零集。第13章有一处需要完备空间，那里会说明。

## π-λ 定理

设$\mathcal{P}$是$\Omega$的一族子集，如果它对有限交封闭，就称它为*π-系统*。设$\mathcal{L}$是一族集合，如果它包含$\Omega$，只要包含$A \subseteq B$就包含$B \setminus A$，并且包含它的每个递增序列的并，就称它为*λ-系统*，也叫Dynkin系统。这两个名称取自N6第2.5节；N6的π-λ定理（@thm:salg-pi-lambda）把二者联系起来：如果λ-系统包含π-系统$\mathcal{P}$，那么它包含由$\mathcal{P}$生成的σ-代数$\sigma(\mathcal{P})$。

下面的定理是N6中@thm:salg-uniqueness的形式，也是本卷采用的形式。

::: theorem thm:pspace-law-unique (概率由它在π-系统上的取值确定。)
设$\mu$和$\nu$是可测空间$(E, \mathcal{E})$上的概率测度，设$\mathcal{P}$是具有$\sigma(\mathcal{P}) = \mathcal{E}$的π-系统。若对任意$A \in \mathcal{P}$有$\mu(A) = \nu(A)$，则$\mu = \nu$在$\mathcal{E}$上成立。特别地：

1. 在$\mathbb{R}$上的两个博雷尔集的概率，若具有相同的分布函数，则相等；
2. 在$\mathbb{R}^n$上的两个博雷尔集的概率，若具有相同的联合分布函数，则相等；
3. $\{0, 1\}^{\mathbb{N}}$的乘积σ-代数上的两个概率，如果在柱集上相等，就相等。
:::

::: proof
设 $\mathcal{L} = \{ A \in \mathcal{E} : \mu(A) = \nu(A) \}$。它包含 $E$，因为两者质量均为 $1$。若 $A \subseteq B$ 在 $\mathcal{L}$ 中，则 $\mu(B \setminus A) = \mu(B) - \mu(A) = \nu(B) - \nu(A) = \nu(B \setminus A)$。若 $A_1 \subseteq A_2 \subseteq \cdots$ 在 $\mathcal{L}$ 中，则由连续性得 $\mu(\bigcup A_k) = \lim \mu(A_k) = \lim \nu(A_k) = \nu(\bigcup A_k)$。因此 $\mathcal{L}$ 是一个 λ-系统，且包含 $\mathcal{P}$，由 π-λ 定理可知它包含 $\sigma(\mathcal{P}) = \mathcal{E}$。

第1部分：$(-\infty, x]$形如$\emptyset$的半直线构成一个π-系统。它们生成$\mathbb{R}$的博雷尔集：它们给出$(a, b] = (-\infty, b] \setminus (-\infty, a]$，开区间$(a, b)$是$(a, b - \frac1k]$的并，而每个开集都是端点有理的开区间的可数并。第2部分相同，只是改用集合$(-\infty, x_1] \times \cdots \times (-\infty, x_n]$；在每个坐标上取较小的$x_i$，就得到交集，所以这族集合对交封闭。第3部分：@eq:pspace-cylinder中带有$\emptyset$的柱集构成一个π-系统，因为两个柱集要么不相交，要么一个包含另一个；按定义，它们生成乘积σ-代数。
:::

该证明并不使用测度具有质量$1$这一性质，仅使用它们是有限的且在$E$上一致。@exr:pspace-intervals要求带有区间$(a, b]$的形式。

::: example ex:pspace-law-from-halflines (由半直线确定分布律)
设$U$在$(0, 1)$上服从均匀分布，令$X = -\ln U$。那么对$x \ge 0$，有$\mathbb{P}(X \le x) = \mathbb{P}(U \ge e^{-x}) = 1 - e^{-x}$；对$x < 0$，有$0$。这正是速率为$1$的指数分布的分布函数。由@thm:pspace-law-unique，$X$的分布律在每个博雷尔集上都等于指数分布，而不只是在半直线上。例如$\mathbb{P}(X \in \mathbb{Q}) = 0$，而对康托尔集$K$，有$\mathbb{P}(X \in K) = \int_K e^{-x} \, dx$，它的值为$0$。这两个集合都不是半直线，也不是有限个区间的并，但定理仍给出了它们的概率。
:::

::: pitfall pit:pspace-pi-system (生成器必须对交集封闭)
“$\mu$和$\nu$在一个生成σ-代数的族上取值相同”还不够，@ex:pspace-two-sets就是例子。要检查这个族是不是π-系统，或者把它的有限交添加进去。对集合$\{1, 2\}$和$\{1, 3\}$，必须添加$\{1\}$。与$\mathbb{P}$在$\{1, 2\}$、$\{1, 3\}$和$\{1\}$上取值相同的概率就是$\mathbb{P}$。
:::

::: check chk:pspace-recall
1. 证明区间族$[a, b)$中的$[0, 1)$且满足$0 \le a \le b \le 1$构成一个π-系统。
2. 设 $X = Y$ 几乎必然成立且 $Y = Z$ 几乎必然成立。证明 $X = Z$ 几乎必然成立。
3. 在$\{1, 2, 3, 4\}$上找出一个不同于均匀分布的概率，使它与均匀分布在$\{1, 2\}$和$\{2, 3\}$上取值相同。必须把哪个集合加到这两个集合中，才能构成π-系统？
:::
