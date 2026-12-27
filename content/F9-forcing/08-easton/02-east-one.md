---
title: 一次处理一个基数
---

我们从一个正则基数 $\kappa$ 开始。@thm:pcar-add-subsets 说明，$\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$ 使 $2^\kappa = \lambda$ 成立，并保持所有基数不变。对其他基数 $\mu$，$2^\mu$ 会怎样？在 $\kappa$ 以下，什么都不变。在 $\kappa$ 以上，必有变化。如果 $2^{\aleph_1} = \aleph_5$，则序律给出 $2^{\aleph_2} \ge \aleph_5$，所以 GCH 在 $\aleph_2$ 处也不成立。

::: theorem thm:east-one (一个值)
设 GCH 在 $M$ 中成立。在 $M$ 中，设 $\kappa$ 是无穷正则基数，$\lambda > \kappa$ 是满足 $\operatorname{cf}(\lambda) > \kappa$ 的基数。令 $\mathbb{P} = \operatorname{Fn}(\lambda \times \kappa, 2, \kappa)^M$，并令 $G$ 是 $\mathbb{P}$ 在 $M$ 上的脱殊滤子。那么 $M$ 与 $M[G]$ 有相同的基数和相同的共尾性。对每个无穷基数 $\mu$，在 $M[G]$ 中下列结论成立。

1. 如果 $\mu < \kappa$，那么 $2^\mu = \mu^+$，并且 $\mu$ 的子集与在 $M$ 中相同。
2. 如果 $\kappa \le \mu < \lambda$ 且 $\operatorname{cf}(\lambda) > \mu$，那么 $2^\mu = \lambda$。特别地，$2^\kappa = \lambda$。
3. 如果 $\kappa \le \mu < \lambda$ 且 $\operatorname{cf}(\lambda) \le \mu$，那么 $2^\mu = \lambda^+$。
4. 如果 $\mu \ge \lambda$，那么 $2^\mu = \mu^+$。
:::

::: proof
在 $M$ 中，由 GCH 得 $2^{<\kappa} = \kappa$。所以 @thm:pcar-add-subsets 给出了关于基数和共尾性的结论、关于 $\mu < \kappa$ 的子集的结论，以及在 $M[G]$ 中的 $2^\kappa \ge \lambda$。

*第 1 部分。* 在 $M$ 中从 $\mu^+$ 到 $\mathcal{P}(\mu)$ 的双射，在 $M[G]$ 中仍是这样的双射，因为 $\mathcal{P}(\mu)$ 是同一个集合。基数 $\mu^+$ 也相同。

*其他部分的一个上界。* 我们在 $M$ 中工作，用 @prop:cof-gch-powers 来计算。由于 $\kappa < \operatorname{cf}(\lambda)$，我们有 $\lambda^\kappa = \lambda$。非空条件是从 $\kappa$ 到 $(\lambda \times \kappa) \times 2$ 的某个函数的值域，所以 $|\mathbb{P}| \le \lambda^\kappa = \lambda$。由 @cor:pcar-fn，该偏序集具有 $(2^{<\kappa})^+$-链条件，即 $\kappa^+$-链条件。设 $\mu \ge \kappa$。那么 $\mathbb{P}$ 也具有 $\mu^+$-链条件。由 @prop:pcar-power-bound，$M[G]$ 中 $2^\mu$ 的个数至多等于 $M$ 的基数 $\lambda^\mu$。这个基数是
$$ (\lambda^\mu)^M = \begin{cases} \lambda & \text{if } \mu < \operatorname{cf}(\lambda), \\ \lambda^+ & \text{if } \operatorname{cf}(\lambda) \le \mu < \lambda, \\ \mu^+ & \text{if } \lambda \le \mu . \end{cases} $$ {#eq:east-power}

*下界。* 我们在 $M[G]$ 中工作。如果 $\kappa \le \mu < \lambda$，那么序律给出 $2^\mu \ge 2^\kappa \ge \lambda$。在第 2 部分，上界是 $\lambda$，因此等号成立。在第 3 部分，由共尾性定律得 $\operatorname{cf}(\lambda) \le \mu < \operatorname{cf}(2^\mu)$。所以 $2^\mu \ne \lambda$，从而 $2^\mu \ge \lambda^+$。这就是上界。在第 4 部分，康托定理给出 $2^\mu \ge \mu^+$。
:::

换句话说：从 $\kappa$ 起，如果已知 $2^\kappa = \lambda$，那么 $2^\mu$ 是两条定律允许的最小基数。只要可能，这个值就保持在 $\lambda$。如果 $\lambda$ 是奇异的，那么当 $\mu$ 达到 $\lambda$ 的共尾性时，值就跳到 $\lambda^+$。从 $\lambda$ 起，GCH 重新成立。

假设 $\operatorname{cf}(\lambda) > \kappa$ 不能减弱，因为对 $2^\kappa = \lambda$ 的共尾性定律正是这个假设。

::: example ex:east-values (在 ℵ₁ 的幂中作出三种选择)
设 $\kappa = \aleph_1$。我们为 $\lambda$ 取三个值。对每个值，定理给出表中的幂。

| $\lambda$ | $2^{\aleph_0}$ | $2^{\aleph_1}$ | $2^{\aleph_2}$ | $2^{\aleph_3}$ | $2^{\aleph_4}$ | $2^{\aleph_\omega}$ |
|---|---|---|---|---|---|---|
| $\aleph_4$ | $\aleph_1$ | $\aleph_4$ | $\aleph_4$ | $\aleph_4$ | $\aleph_5$ | $\aleph_{\omega + 1}$ |
| $\aleph_{\omega + 1}$ | $\aleph_1$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ |
| $\aleph_{\omega_2}$ | $\aleph_1$ | $\aleph_{\omega_2}$ | $\aleph_{\omega_2 + 1}$ | $\aleph_{\omega_2 + 1}$ | $\aleph_{\omega_2 + 1}$ | $\aleph_{\omega_2 + 1}$ |

*第一行。* 基数 $\lambda = \aleph_4$ 是正则的。所以对 $\mu = \aleph_1, \aleph_2, \aleph_3$ 有 $2^\mu = \aleph_4$，并且从 $\aleph_4$ 起 GCH 成立。

*第二行。* 基数 $\aleph_{\omega + 1}$ 也是正则的。从 $\aleph_1$ 到 $\aleph_\omega$ 的所有 $\mu$ 都小于它，所以它们的幂都是 $\aleph_{\omega + 1}$。

*第三行。* 这里 $\operatorname{cf}(\lambda) = \aleph_2$。这大于 $\aleph_1$，所以 $2^{\aleph_1} = \lambda$ 是可能的。在 $\mu = \aleph_2$ 处，共尾性定律禁止取值 $\lambda$，所以幂为 $\lambda^+$。它一直保持不变，直到 $\mu = \lambda$。
:::

现在能否把 $M[G]$ 当作新的基础模型，并在第二个基数处改变其值？如果 $\lambda > \kappa^+$，那么 GCH 在 $M[G]$ 中不成立，所以 @thm:east-one 不能再次使用。@thm:pcar-add-subsets 只要求在第二个基数处有 $2^{<\kappa} = \kappa$。下一节将说明，这能决定所有情况。

::: check chk:east-one
1. 设 $\kappa = \aleph_0$ 且 $\lambda = \aleph_{\omega_1}$。求 $M[G]$ 中的 $2^{\aleph_0}$、$2^{\aleph_1}$ 和 $2^{\aleph_{\omega_1}}$。
2. 证明用到了对 $\mu > \kappa$ 的 $\mu^+$-链条件。为什么 $\mathbb{P}$ 具有这一性质？
3. 设 $\kappa = \aleph_1$ 且 $\lambda = \aleph_\omega$，这与定理的假设矛盾。证明在 $M[G]$ 中 $2^{\aleph_1} = \aleph_{\omega + 1}$。
:::
