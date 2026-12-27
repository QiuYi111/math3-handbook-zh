---
title: 例子与对偶
---

我们用 $L(a, b)$ 表示 $L(a\omega_1 + b\omega_2)$，当 $\mathfrak{g}$ 的秩为二时。

## $\mathfrak{sl}_n$的模

对于$\mathfrak{sl}_3$我们有$\omega_1 = \varepsilon_1$和$\omega_2 = \varepsilon_1 + \varepsilon_2 = -\varepsilon_3$。@sec:hwm-opening的图像给出$L(1, 0) \cong \mathbb{C}^3$和$L(0, 1) \cong (\mathbb{C}^3)^*$。伴随模是$L(1, 1)$，因为$\alpha_1 + \alpha_2 = \omega_1 + \omega_2$。@ex:hwm-sym2的对称平方是$L(2, 0)$。

对于较大的$n$，基本权重属于外幂（@def:wedge-exterior-power）。代数$\mathfrak{sl}_n$通过$x(v_1 \wedge \dots \wedge v_k) = \sum_i v_1 \wedge \dots \wedge xv_i \wedge \dots \wedge v_k$作用于$\Lambda^k\mathbb{C}^n$。

::: proposition prop:hwm-sl-n-fundamental ($\mathfrak{sl}_n$的基本模) {lean="none: needs exterior powers as modules of sl n and the theorem of the highest weight; Mathlib has neither"}
设 $n \geq 2$ 且 $1 \leq k \leq n - 1$。则 $L(\omega_k) \cong \Lambda^k\mathbb{C}^n$ 作为 $\mathfrak{sl}_n$-模。其维数为 $\binom{n}{k}$，所有重数均为 $1$，且 $W = S_n$ 传递地置换各权。
:::

::: proof
由 @thm:wedge-basis 可知，对集合 $\{1, \dots, n\}$ 的含 $k$ 个元素的子集 $S$，向量 $e_S$ 构成一组基。$e_S$ 的权为 $\varepsilon_S = \sum_{i \in S} \varepsilon_i$。$H$ 上各 $\varepsilon_i$ 之间唯一的线性关系是它们的和为 $0$。若在 $H$ 上有 $\varepsilon_S = \varepsilon_T$，则 $\varepsilon_S - \varepsilon_T$ 是 $\varepsilon_1 + \dots + \varepsilon_n$ 的倍数，其系数之和为 $k - k = 0$，因此 $S = T$。故每个权空间的维数为 $1$。

若 $i \in S$ 且 $j \notin S$，则 $E_{ji}e_S = \pm e_T$，其中 $T$ 是把 $S$ 中的 $i$ 换成 $j$ 得到的集合。这样的步骤能从 $S$ 到达每个含 $k$ 个元素的子集。设 $N \neq 0$ 是一个子模。它是若干权空间之和，因此它包含某个 $e_S$，从而包含所有这些向量。所以 $\Lambda^k\mathbb{C}^n$ 不可约。对 $S = \{1, \dots, k\}$ 和 $i < j$，有 $E_{ij}e_S = 0$。所以 $e_S$ 是一个最高权向量，其权为 $\varepsilon_1 + \dots + \varepsilon_k = \omega_k$。群 $S_n$ 置换各 $\varepsilon_i$，并且在含 $k$ 个元素的子集上可迁。
:::

## 重数

@prop:hwm-weight-set给出了$L(\lambda)$的权重，但未给出其重数。一种直接的方法利用了这一事实：在$L(\lambda)$中，一个权重为$\nu \neq \lambda$且被所有$e_j$作用为零的向量是$0$。否则，它就是一个最高权重向量，并生成一个真子模。因此，当已知向量$e_1w, \dots, e_\ell w$时，就可以确定权重为$\nu$的向量$w$。由@lem:hwm-generators可知，所有权重为$\nu + \alpha_i$且满足$u$的向量$f_iu$张成$L(\lambda)_\nu$。图像$e_jf_iu$由$[e_j, f_i] = \delta_{ij}h_i$得出。对于$i \neq j$，这成立是因为$\alpha_j - \alpha_i$不是根。因此，我们可以从$\lambda$向下逐层计算权重空间，每层对应一个秩。函数`Multiplicities`在`examples/A9/weights`中通过精确分数实现了这一过程。第12章证明了两个关于重数的公式和一个关于维数的公式。

::: example ex:hwm-27 (一个 $27$ 维的 $\mathfrak{sl}_3$ 模)
设 $\lambda = 2\omega_1 + 2\omega_2$。由 @ex:hwm-dominant 可知，$19$ 个权分成五个轨道。程序给出 $(2, 2)$、$(3, 0)$ 和 $(0, 3)$ 的重数 $1$，然后给出 $(1, 1)$ 的重数 $2$，以及 $(0, 0)$ 的重数 $3$。因此 $\dim L(2, 2) = 12 \cdot 1 + 6 \cdot 2 + 1 \cdot 3 = 27$。重数 $2$ 也可由 @exr:hwm-structure 得到，因为 $\omega_1 + \omega_2 = \lambda - \alpha_1 - \alpha_2$。@fig:hwm-27 显示了六边形。
:::

::: figure fig:hwm-27 {fig=a9-hwm-27 width=0.72}
$\mathfrak{sl}_3$ 的模 $L(2, 2)$ 的权及其重数。外六边形有 $12$ 个权，重数为 $1$；内六边形有 $6$ 个权，重数为 $2$。权 $0$ 的重数为 $3$。
:::

::: example ex:hwm-g2-seven ($7$ 维的 $G_2$ 模)
设 $\mathfrak{g}$ 是 $G_2$ 型，短单根为 $\alpha_1$。由 @ex:hwm-lattice-rank-two，$\omega_1 = 2\alpha_1 + \alpha_2$ 是最高短根。另一个基本权 $\omega_2 = 3\alpha_1 + 2\alpha_2$ 是最高根，所以 $L(0, 1)$ 是伴随模，维数为 $14$。

主权 $\mu \leq \omega_1$ 属于 $Q$，并由 @eq:hwm-norm 满足 $(\mu, \mu) \leq (\omega_1, \omega_1)$。对 $\mu = a\omega_1 + b\omega_2$，其中 $a, b \geq 0$ 为整数，只剩下 $\omega_1$ 和 $0$，因为 $\omega_2$ 更长，且 $(\omega_1, \omega_2) > 0$。因此 $L(1, 0)$ 的权是六个短根，重数为 $1$，还有 $0$（@fig:hwm-g2-seven）。长根 $\alpha_2$ 不是权，所以 $L(1, 0)_0 = f_1L(1, 0)_{\alpha_1}$ 的维数为 $1$。因此 $\dim L(1, 0) = 7$。
:::

::: figure fig:hwm-g2-seven {fig=a9-hwm-g2-seven width=0.6}
$G_2$ 的模 $L(1, 0)$ 的七个权：六个短根和 $0$，重数都为 $1$。细箭头是六个长根，它们不是权。路径展示了从最高权 $\omega_1$ 到最低权 $-\omega_1$ 的映射 $f_1$ 和 $f_2$。
:::

::: example ex:hwm-b2 ($B_2$ 的模)
设 $\mathfrak{g} = \mathfrak{so}_5$，其中 $\omega_1 = \varepsilon_1$ 和 $\omega_2 = \tfrac12(\varepsilon_1 + \varepsilon_2)$。唯一满足 $\leq \omega_2$ 的主权就是 $\omega_2$ 本身，因为没有更短的主权落在 $\omega_2 + Q$ 中。所以 $L(0, 1)$ 的四个权是 $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2)$，重数为 $1$。这个维数为 $4$ 的模是 $\mathfrak{so}_5$ 的旋量模。

自然模 $\mathbb{C}^5$ 的最高权是 $\varepsilon_1$。$L(1, 0)$ 的权是 $\pm\varepsilon_1$、$\pm\varepsilon_2$ 和 $0$，所以它的维数至少为 $5$，并且 $L(1, 0) \cong \mathbb{C}^5$。表中的重数来自程序。一个轨道有 $4$ 个点，但 $(0, 0)$ 对应的是 $1$ 个点，$(1, 1)$ 对应的是 $8$ 个点。

| 模 | 主权 | 重数 | 维数 |
| --- | --- | --- | --- |
| $L(1, 0)$ | $(1, 0)$, $(0, 0)$ | $1$, $1$ | $5$ |
| $L(0, 1)$ | $(0, 1)$ | $1$ | $4$ |
| $L(0, 2)$，伴随 | $(0, 2)$，$(1, 0)$，$(0, 0)$ | $1$，$1$，$2$ | $10$ |
| $L(1, 1)$ | $(1, 1)$, $(0, 1)$ | $1$, $2$ | $16$ |
:::

## 不可约模的对偶模

设 $w_0$ 是 $W$ 的最长元素，满足 $w_0(\Phi^+) = \Phi^-$。

::: proposition prop:hwm-dual (对偶) {lean="none: needs the theorem of the highest weight and the longest element, which Mathlib does not have"}
设 $\lambda \in \Lambda^+$。则 $L(\lambda)^* \cong L(-w_0\lambda)$。对于 $\mathfrak{sl}_3$，这是 $L(a, b)^* \cong L(b, a)$。
:::

::: proof
设 $V = L(\lambda)$。若 $N \subseteq V^*$ 是子模，则 $\{v \in V : \varphi(v) = 0 \text{ for all } \varphi \in N\}$ 是 $V$ 的子模，所以它等于 $0$ 或 $V$。因此 $N$ 等于 $V^*$ 或 $0$，从而 $V^*$ 不可约。由 @prop:hwm-finite-dominant，存在 $\lambda' \in \Lambda^+$ 使得 $V^* \cong L(\lambda')$。

由 @prop:lalg-new-modules 可知，元素 $h \in H$ 在 $V^*$ 上的作用为 $(h\varphi)(v) = -\varphi(hv)$。所以 $V^*$ 的权是 $V$ 的权的相反数。设 $\mu$ 是 $V$ 的一个权，则 $w_0^{-1}\mu$ 也是权，所以 $\lambda - w_0^{-1}\mu \in Q^+$。由于 $w_0$ 把 $Q^+$ 满射到 $-Q^+$ 上，得到 $w_0\lambda - \mu \in -Q^+$，即 $\mu \geq w_0\lambda$。所以 $V^*$ 的每个权 $-\mu$ 都满足 $\leq -w_0\lambda$，且 $-w_0\lambda$ 是 $V^*$ 的一个权。因此 $\lambda' = -w_0\lambda$。

在$A_2$中，有$w_0(\alpha_1) = -\alpha_2$和$w_0(\alpha_2) = -\alpha_1$（@ex:wgrp-longest-plane）。所以$-w_0$交换$\omega_1$和$\omega_2$。
:::

对于$\mathfrak{sl}_n$，元素$w_0$将$\varepsilon_i$映射到$\varepsilon_{n+1-i}$，因此$-w_0\omega_k = \omega_{n-k}$且$(\Lambda^k\mathbb{C}^n)^* \cong \Lambda^{n-k}\mathbb{C}^n$。在$B_2$和$G_2$中，有$w_0 = -1$（@ex:wgrp-longest-plane），所以每个有限维模同构于其对偶模。

::: check chk:hwm-examples
1. 对 $\mathfrak{sl}_4$，哪一个 $L(\lambda)$ 是 $\Lambda^2\mathbb{C}^4$？它是否同构于自己的对偶？
2. 对$\mathfrak{sl}_3$的对称平方$L(2, 0)$的对偶是什么？求其权重。
3. 设 $\theta$ 是单李代数 $\mathfrak{g}$ 的伴随模的最高权。利用 @prop:hwm-dual 证明 $w_0\theta = -\theta$。
:::
