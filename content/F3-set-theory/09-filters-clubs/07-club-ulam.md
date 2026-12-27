---
title: 乌拉姆定理
---

勒贝格测度给大族中的每个$[0, 1]$的子集赋予一个介于$0$与$1$之间的大小，并且可数个不相交集合的大小之和等于它们并集的大小。能否为某个集合的每个子集都赋予具有这些性质的大小？我们考虑取值仅为$0$和$1$的测度。在$\omega_1$上，答案是否定的。

::: theorem thm:club-ulam (乌拉姆定理)
假设选择公理成立。不存在具有这三个性质的函数$\mu : \mathcal{P}(\omega_1) \to \{0, 1\}$。

1. $\mu(\omega_1) = 1$.
2. 每个 $\alpha < \omega_1$ 对应一个 $\mu(\{\alpha\}) = 0$。
3. 对每个由$\omega_1$的两两不相交子集组成的序列$(A_n)_{n \in \omega}$，都有$\mu(\bigcup_n A_n) = \sum_n \mu(A_n)$。
:::

首先将$\mu$转化为一个超滤子。设$U = \{A : \mu(A) = 1\}$。由性质3得$\mu(A) + \mu(\omega_1 \setminus A) = 1$，因此$U$恰好包含$A$和它的补集中的一个。若$A \subseteq B$，则$\mu(B) = \mu(A) + \mu(B \setminus A) \ge \mu(A)$。可数个测度为$0$的集合之并的测度为$0$：把它写成这些集合的不相交子集的并即可。所以由德摩根定律，$U$是对可数交封闭的超滤子，且不含任何单点集。反之，这样的超滤子给出一个具有这三个性质的$\mu$。所以@thm:club-ulam说的是：

*不存在$\omega_1$上对可数交封闭的非主超滤子。*

这样的超滤子$U$不包含任何可数集$A$。集合$\omega_1 \setminus A$是可数个集合$\omega_1 \setminus \{\alpha\}$（其中$\alpha \in A$）的交集，其中每个集合都属于$U$。所以$\omega_1 \setminus A \in U$。同样的论证表明：如果可数并$\bigcup_n A_n$属于$U$，那么某个$A_n$属于$U$。

::: proof
假设$U$是$\omega_1$上的非主超滤子，且对可数交封闭。每个$\beta < \omega_1$都是可数的。由选择公理，对每个$\beta$选取一个单射$f_\beta : \beta \to \omega$。对$\alpha < \omega_1$和$n \in \omega$，令
$$
A_{\alpha, n} = \{\beta < \omega_1 : \alpha < \beta \text{ and } f_\beta(\alpha) = n\}.
$$ {#eq:club-ulam-matrix}
这是*乌拉姆矩阵*，如@fig:club-ulam-matrix所示。它具有两个性质。

1. *一行中的集合互不相交。* 设 $\alpha \ne \alpha'$。若 $\beta \in A_{\alpha, n} \cap A_{\alpha', n}$，则 $f_\beta(\alpha) = f_\beta(\alpha') = n$，这与 $f_\beta$是单射矛盾。
2. *一列覆盖$\omega_1$中除可数多个以外的所有元素。* 固定$\alpha$时，$\bigcup_n A_{\alpha, n} = \{\beta : \beta > \alpha\}$，其补集$\alpha + 1$是可数的。

由性质2，对每个$\alpha$都有$\bigcup_n A_{\alpha, n} \in U$。因此某个$A_{\alpha, n}$属于$U$。令$n_\alpha$为最小的这样的$n$。映射$\alpha \mapsto n_\alpha$是从$\omega_1$到$\omega$的映射，所以它不是单射，存在$\alpha \ne \alpha'$使得$n_\alpha = n_{\alpha'} = n$。于是$A_{\alpha, n}$和$A_{\alpha', n}$都属于$U$，但由性质1它们不相交。这不可能。
:::

::: figure fig:club-ulam-matrix {fig=f3-club-ulam-matrix width=0.8}
乌拉姆矩阵：每行对应一个$n \in \omega$，每列对应一个$\alpha < \omega_1$。一行中的集合$A_{\alpha, n}$两两不相交。一列中的集合覆盖所有$\beta > \alpha$。如果$U$从每一列中选出一个集合（按颜色），则有两个选择位于同一行。
:::

所以对$\omega_1$的俱乐部滤子不是超滤子：它由@thm:club-club-filter满足可数交闭性，且不包含任何可数集。乌拉姆矩阵证明得更深入。对于固定的$\alpha$，并集$\bigcup_n A_{\alpha, n}$包含一个尾部，因此是站定集，由第9.5节可知，存在某个$A_{\alpha, n}$是站定集。取最小的这样的$n$作为$n_\alpha$。由@prop:cho-countable-union知，$\omega_1$不是可数个可数集的并，因此有不可数多个$\alpha$具有相同的$n_\alpha$。它们的集合$A_{\alpha, n}$两两不相交且都是站定集。因此$\omega_1$是$\aleph_1$个两两不相交的站定集的并，再加上一个剩余集合。

把$\omega_1$换成每个后继基数$\lambda^+$，同样的证明都成立，只需把单射换成$f_\beta : \beta \to \lambda$（@exr:club-ulam）。不可数基数$\kappa$若其上存在对少于$\kappa$个集合的交封闭的非主超滤子，就称为*可测的*。乌拉姆定理说明$\omega_1$不可测，@exr:club-ulam说明每个后继基数也不可测。

::: check chk:club-ulam
1. 若$\omega_1 \setminus A$可数，令$\mu(A) = 1$；否则令$\mu(A) = 0$。这违反了@thm:club-ulam的哪条性质？
2. 哪些$\beta$属于$\bigcup_n A_{5, n}$？对某些$n$而言，$A_{5, n}$能为空吗？
3. 证明中在哪里使用了选择公理？
:::
