---
title: 波斯特定理
---

前面多一个$\exists$，就要多使用一次预言的跃迁。

::: lemma lem:ahier-post-step (一个层级) {lean="none: the proof needs the jump theorem, which this library has not stated yet"}
设 $n \ge 0$ 和 $B \subseteq \mathbb{N}$。下列条件等价：

1. $B$是$\Sigma_{n + 1}$；
2. $B$是某个$\Pi_n$集合中可计算枚举的；
3. $B$是某个$\Sigma_n$集合中可计算枚举的。
:::

::: proof
（$1 \Rightarrow 2$）设 $x \in B \iff \exists y \, P(x, y)$，其中 $P$ 属于 $\Pi_n$。由 @thm:ahier-closure 的第1部分、应用于 $z \mapsto (\pi_1(z), \pi_2(z))$，可得集合 $C = \{ \pi(x, y) : P(x, y) \}$ 是 $\Pi_n$（若 $n = 0$ 则可判定）。使用预言 $C$ 的程序搜索满足 $\pi(x, y) \in C$ 的 $y$，并且恰好在$B$处停机。

($2 \Leftrightarrow 3$) 一个在 $C$ 中可枚举的集合，也在 $\overline{C}$ 中可枚举（@prop:ahier-preorder）；且 $\overline{C}$ 是 $\Sigma_n$，当且仅当 $C$ 是 $\Pi_n$。

($2 \Rightarrow 1$) 设 $B = W^C_e$，其中 $C$ 属于 $\Pi_n$。由使用原理（@prop:ahier-use），
$$ x \in B \iff \exists t \, \exists \sigma \, \big( D(x, t, \sigma) \wedge \forall i < |\sigma| \, ((\sigma(i) = 1 \wedge i \in C) \vee (\sigma(i) = 0 \wedge i \notin C)) \big), $$
其中 $\sigma$ 取遍有限串，且 $D(x, t, \sigma)$ 表示：$e$ 在 $x$ 上的运行（由 $\sigma$ 作答）在 $t$ 步内停机，且只询问 $|\sigma|$ 以下的数。这可由 @prop:ahier-use 判定。从左到右：取 $t$ 为运行的步数，取 $\sigma$ 如 @prop:ahier-use 中所示。从右到左：第二个合取项说明 $\sigma \subseteq C$，所以 $D$ 用预言 $C$ 检查该运行。现在 $i \in C$ 和 $i \notin C$ 都是 $\Sigma_{n + 1}$。由 @thm:ahier-closure 可知 $B$ 也如此。
:::

::: theorem thm:ahier-post (波斯特定理) {lean="none: the proof needs the jump theorem, which this library has not stated yet"}
对于每一个 $n \ge 0$:

1. $\emptyset^{(n + 1)}$是$\Sigma_{n + 1}$-完全的；
2. 一个集合$B$是$\Sigma_{n + 1}$当且仅当$B$在$\emptyset^{(n)}$中是可枚举的；
3. 一个集合$B$是$\Delta_{n + 1}$当且仅当$B \le_T \emptyset^{(n)}$。
:::

::: proof
我们对 $n$ 归纳，同时证明第1和第2部分，且对所有集合 $B$ 一次性成立。固定 $n$，假设当 $n \ge 1$ 时，第1部分对 $n - 1$ 成立。那么 $\emptyset^{(n)}$ 是 $\Sigma_n$，且每个 $\Sigma_n$ 集合 $C$ 都满足 $C \le_T \emptyset^{(n)}$。对于 $n = 0$，两个结论都成立，只要把 $\Sigma_0$ 理解为可判定的。

第2部分。若 $B$ 在 $\emptyset^{(n)}$（一个 $\Sigma_n$ 集合）中可枚举，则 $B$ 是 $\Sigma_{n + 1}$，这由 @lem:ahier-post-step 得到。若 $B$ 是 $\Sigma_{n + 1}$，则 $B$ 在某个 $\Sigma_n$ 集合 $C \le_T \emptyset^{(n)}$ 中可枚举，因而由 @prop:ahier-preorder 的第3部分可知它在 $\emptyset^{(n)}$ 中可枚举。

第1部分。$\emptyset^{(n + 1)}$ 在 $\emptyset^{(n)}$ 中可枚举，这由 @thm:ahier-jump 的第1部分得到，所以由第2部分可知它是 $\Sigma_{n + 1}$。若 $B$ 是 $\Sigma_{n + 1}$，则 $B$ 在 $\emptyset^{(n)}$ 中可枚举，这由第2部分得到，再由 @thm:ahier-jump 的第3部分得出 $B \le_1 \emptyset^{(n + 1)}$。

第3部分。由第2部分，$B$ 是 $\Delta_{n + 1}$，当且仅当 $B$ 和 $\overline{B}$ 都在 $\emptyset^{(n)}$ 中可枚举；由带预言机的补集定理（@sec:ahier-oracles），这也就是当 $B \le_T \emptyset^{(n)}$ 时。
:::

@fig:ahier-post在每一层画出两个箭头。

::: figure fig:ahier-post {fig=f5-ahier-post width=1.0}
波斯特定理，逐层来看。在一个 $\Pi_n$ 关系前加一个 $\exists$，得到一个在 $\emptyset^{(n)}$ 中可枚举的集合；使用原理又把它变回一个 $\Sigma_{n + 1}$ 关系。
:::

::: theorem thm:ahier-proper (该层级是真严格的) {lean="none: the proof needs Post's theorem, which this library has not stated yet"}
对每个 $n \ge 1$，集合 $\emptyset^{(n)}$ 是 $\Sigma_n$，但不是 $\Pi_n$。所以 $\Delta_n \subsetneq \Sigma_n$，$\Sigma_n \neq \Pi_n$，且 $\Sigma_n \subsetneq \Sigma_{n + 1}$。
:::

::: proof
由 @thm:ahier-post 的第1部分，$\emptyset^{(n)}$ 是 $\Sigma_n$。如果它是 $\Pi_n$，它就是 $\Delta_n$，因而由 @thm:ahier-post 的第3部分得 $\emptyset^{(n)} \le_T \emptyset^{(n - 1)}$。这与 @thm:ahier-jump 的第2部分在 $A = \emptyset^{(n - 1)}$ 时矛盾。对于最后一个结论，$\overline{\emptyset^{(n)}}$ 是 $\Pi_n$，因而 $\Sigma_{n + 1}$，但它不是 $\Sigma_n$。
:::

现在 $\mathrm{Tot}$ 不是 $\Sigma_2$：否则 $\overline{\emptyset''}$（一个 $\Pi_2$ 集合）将由 @thm:ahier-tot 和 @thm:ahier-closure 的第1部分得为 $\Sigma_2$。同样，$\mathrm{Fin}$ 不是 $\Pi_2$，$\mathrm{Cof}$ 不是 $\Pi_3$，并且 $\overline{\mathrm{Tot}} \equiv_m \mathrm{Fin} \equiv_m \emptyset''$。

::: check chk:ahier-post
1. 由波斯特定理，$\mathrm{Tot} \le_T \emptyset''$ 吗？$\mathrm{Tot} \le_T \emptyset'$ 吗？
2. 在证明@lem:ahier-post-step时，为什么$\sigma$必须记录“否”以及“是”的答案？
3. @thm:ahier-post 对于 $n = 2$，关于在 $\emptyset''$ 中可计算的集合说了什么？
:::
