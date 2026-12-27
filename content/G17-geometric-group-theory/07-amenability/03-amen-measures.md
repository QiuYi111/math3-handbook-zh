---
title: 群所保持的测度
---

我们能否随机选取一个$\mathbb{Z}$中的元素，使得没有任何元素被优先考虑？通常意义上的概率测度无法做到这一点，因为每个单独的数都有相同的概率，而所有数的概率总和是$1$。我们放弃可数求和，只保留有限求和。

::: definition def:amen-measure (不变的有限可加测度)
集合$X$上的*有限可加测度*这里指从$X$的所有子集组成的集合到$[0, 1]$的函数$\mu$，满足$\mu(X) = 1$以及$\mu(A \cup B) = \mu(A) + \mu(B)$，其中$A$和$B$不相交。群$G$上的**不变有限可加测度**是指集合$X = G$上的这种测度，满足对所有的$g \in G$和$A \subseteq G$有$\mu(gA) = \mu(A)$。
:::

群从左边作用。如果$\mu$不变，那么$A \mapsto \mu(A^{-1})$在右乘下不变，所以从哪边作用只是一种约定。

::: example ex:amen-integers (整数)
设$\mu$是$\mathbb{Z}$上的不变测度。我们在@thm:amen-measure中证明了其存在性。偶数与奇数互为平移，因此两者测度均为$\frac12$。所有单元素集合的测度均为$c$，且对每个$n$有$nc \leq 1$，所以$c = 0$。因此，每个有限集合的测度为$0$。

这个测度不唯一。设$A$是区间$I_k = [4^k, 2 \cdot 4^k)$的并，又设$J_k = [2 \cdot 4^k, 4^{k+1})$。下面的证明在闭集$M_n$的交集中找到一个不变测度，这些闭集包含在长区间上的平均。给每个$M_n$加上条件$\mu(A) = 1$。集合$I_k$上的平均满足这个条件，所以交集仍然非空，于是存在满足$\mu(A) = 1$的不变测度。改用集合$J_k$，就得到满足$\mu(A) = 0$的不变测度。
:::

## 积分

我们可以对每个有界函数使用有限可加测度进行积分。设$\ell^\infty(X)$为有界函数$f \colon X \to \mathbb{R}$的空间，其范数为$\|f\|_\infty = \sup |f|$。

::: lemma lem:amen-integral (有界函数的积分)
设$\mu$是定义在$X$上的有限可加测度。存在唯一的线性映射$f \mapsto \int f \, d\mu$，从$\ell^\infty(X)$到$\mathbb{R}$，满足$\int 1_A \, d\mu = \mu(A)$对所有$A \subseteq X$成立，且$\int f \, d\mu \leq \sup f$对所有$f$成立。若$\mu$是群上的不变测度，则$\int f(gx) \, d\mu(x) = \int f \, d\mu$对所有$g$成立。
:::

::: proof
一个取有限个值的函数，对$X$的一个划分而言，是$f = \sum c_i 1_{A_i}$的，其中各划分块为集合$A_i$。设$\int f \, d\mu = \sum c_i \mu(A_i)$。若把$A_i$切成更小的部分，总和不变，因为$\mu$是可加的。对两个函数，我们使用共同的划分，因此积分是线性的。它至多为$\sup f$，因为$\sum \mu(A_i) = 1$。取$-f$可得$|\int f \, d\mu| \leq \|f\|_\infty$。

每个有界$f$都是取有限个值的函数的均匀极限：将$f$向下舍入到$\frac1n$的倍数。因此，积分恰有唯一的连续延拓到$\ell^\infty(X)$，且由$\sup f$给出的界仍然成立。每个满足此界的线性映射都是连续的，这就给出了唯一性。

对于$f = 1_A$，函数$x \mapsto f(gx)$是$1_{g^{-1}A}$，若$\mu$不变，则其积分与$f$相同。由线性性质和极限性质，这对所有$f$成立。
:::

## 两种定义一致。

::: theorem thm:amen-measure (可均群与不变测度)
设$G$是有限生成群。则$G$可均，当且仅当$G$上存在不变有限可加测度。
:::

前半部分考虑有限集合的极限。后半部分则需要从无法写出的测度中找出有限集合。

::: proof
*从集合到测度。* 设$h(G, S) = 0$。对每个$n \geq 1$，选取有限非空集$F$，使$|\partial F| \leq \frac1n |F|$，并设$\mu_n(A) = |A \cap F^{-1}| / |F|$。这是有限可加测度。对$s \in S$，$sA \cap F^{-1}$中的元素个数是$|A \cap s^{-1}F^{-1}|$，且
$$ |A \cap s^{-1}F^{-1}| - |A \cap F^{-1}| \leq |s^{-1}F^{-1} \setminus F^{-1}| = |Fs \setminus F| \leq |\partial F| . $$
所以 $\mu_n(sA) - \mu_n(A) \leq \frac1n$ 对所有 $s \in S$ 和 $A \subseteq G$ 成立。将 $s^{-1}$ 和 $sA$ 代入 $s$ 和 $A$，得到 $|\mu_n(sA) - \mu_n(A)| \leq \frac1n$。

从所有$G$的子集集合到$[0, 1]$的函数，是区间乘积中的一个点。这个乘积根据@thm:tych-tychonoff是紧致的。设$M_n$为满足$|\mu(sA) - \mu(A)| \leq \frac1n$对所有$s$和$A$成立的有限可加测度$\mu$的集合。它是一个闭集，因为其每个条件仅涉及有限多个坐标。集合$M_n$递减，且$\mu_n \in M_n$。因此它们的交集非空。其中每一个$\mu$都满足$\mu(sA) = \mu(A)$对$s \in S$，进而对$G$的所有元素成立。

*从测度到函数。* 设$\mu$是一个不变测度。设$P$为$p \geq 0$中满足下述条件的函数组成的集合：定义在$G$上，支撑有限，且$\sum p(x) = 1$。对$p \in P$和$s \in S$，令$(s \cdot p)(x) = p(s^{-1}x)$。我们断言：对每个$\epsilon > 0$，存在$p \in P$，使得
$$ \sum_{s \in S} \| s \cdot p - p \|_1 < \epsilon . $$ {#eq:amen-reiter}
若$G$有限，则取常值函数。设$G$为无限群，因此$G$可数，并设$E$为$(u_s)_{s \in S}$在$\ell^1(G)$中的族空间，其范数为$\sum_s \|u_s\|_1$。满足$p \in P$的点$(s \cdot p - p)_{s \in S}$构成$E$中的凸集$D$。它的闭包也是凸的。假设$0$不在$D$的闭包中。由@cor:hahn-closed-convex，存在$E$上的连续线性泛函$\varphi$及$c > 0$，使得对所有$d \in D$有$\varphi(d) \geq c$。由@thm:bop-dual-ell1，它具有形式$\varphi(u) = \sum_s \sum_x f_s(x) u_s(x)$，其中$f_s$是有界函数。现在对$p$取这样的函数：在$y$处为$1$，其他地方为$0$。则$s \cdot p$在$sy$处为$1$，所以
$$ \sum_{s \in S} \big( f_s(sy) - f_s(y) \big) \geq c \qquad \text{for all } y \in G . $$
对$y$关于$\mu$积分。由@lem:amen-integral，左边变为$0$，右边仍为$c$。这是矛盾，所以$0$在$D$的闭包中，这正是要证的。

*从函数到集合。* 设$p$如@eq:amen-reiter所述。对$t > 0$，设$F_t = \{ x : p(x) > t \}$。对于数$u, v \geq 0$，恰在其中一个$t > 0$下方的集合，其长度是$|u - v|$。因此
$$ \sum_{x} p(x) = \int_0^\infty |F_t| \, dt = 1 , \qquad \| s \cdot p - p \|_1 = \int_0^\infty |sF_t \mathbin{\triangle} F_t| \, dt . $$
由@eq:amen-reiter，$\epsilon |F_t| - \sum_s |sF_t \mathbin{\triangle} F_t|$的积分是正的。因此存在$t$，使$\sum_s |sF_t \mathbin{\triangle} F_t| < \epsilon |F_t|$，且这个$F_t$有限非空。设$F = F_t^{-1}$。则$|Fs \setminus F| = |s^{-1}F_t \setminus F_t|$成立。由@eq:amen-count，关于$s \in S$的求和为$|\partial F|$，且$s^{-1}$遍历$S$。所以$|\partial F| < \epsilon |F|$，且$h(G, S) = 0$。
:::

我们只对一个积分用了不变性，其余由 Hahn–Banach 定理完成。这两部分都不是构造性的：没人能写出$\mathbb{Z}$上的不变测度，但我们能计算它在每个周期集上的值。

*所有群。* 用测度给出的定义不需要生成元。从现在起，我们称每个具有不变有限可加测度的群为*可均*的，即使它不是有限生成的。对有限生成群，这就是原来的含义。

::: proposition prop:amen-local (有限生成子群已足够)
若群$G$的每个有限生成子群都可均，则$G$可均。
:::

::: proof
对于有限集$K \subseteq G$，设$M_K$为在$G$上定义的有限可加测度$\mu$的集合，满足对所有$g \in K$有$\mu(gA) = \mu(A)$，且$A \subseteq G$。该集合在前一证明中的紧积空间中是闭集。它非空：设$\nu$为在子群$H$上的不变测度，该子群由$K$生成，并令$\mu(A) = \nu(A \cap H)$。对于$g \in H$，有$gA \cap H = g(A \cap H)$，因此$\mu \in M_K$。有限多个集合$M_{K_1}, \dots, M_{K_r}$有公共点，因为$M_K$对所有$K = K_1 \cup \dots \cup K_r$都包含于这些集合之中。由紧性可知，所有$M_K$有公共点，此点是$G$上的一个不变测度。
:::

::: check chk:amen-measures
1. $\mathbb{Z}$中$3$的倍数组成的集合由哪个测度取值？正数集合与负数集合合起来呢？
2. 一个有限群有多少个不变的有限可加测度？
3. 若从球$B(n)$出发，@thm:amen-measure的证明在$F_2$的哪一步失效？
:::
