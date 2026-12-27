---
title: 上极限与下极限
---

一个有界的数列可能没有极限，但它总是存在最大的和最小的子列极限。这两个数值衡量了当$n$增大时，数列仍会摆动的程度。对于每一个有界数列，它们都存在，因此在尚未知道极限是否存在时，它们是一个很好的工具。

## 尾部的上确界

设$(a_n)$有界。对每个$n$，取从$n$开始的尾部的上确界和下确界：
$$ S_n = \sup \{ a_k : k \ge n \} , \qquad I_n = \inf \{ a_k : k \ge n \} . $$
它们的存在由完备性保证。从$n + 1$开始的尾部是从$n$开始的尾部的一部分，因此它的上确界不大于后者的上确界，下确界不小于后者的下确界：
$$ I_1 \le I_2 \le I_3 \le \dots \le S_3 \le S_2 \le S_1 . $$
所以$(S_n)$递减，且以$I_1$为下界，$(I_n)$递增，且以$S_1$为上界。两者根据@thm:monotone-convergence都收敛。

::: definition def:limsup (上极限)
有界数列$(a_n)$的**上极限**是
$$ \limsup_{n \to \infty} a_n = \lim_{n \to \infty} \sup \{ a_k : k \ge n \} = \inf_{n \ge 1} \sup \{ a_k : k \ge n \} . $$
:::

::: definition def:liminf (下极限)
有界数列$(a_n)$的**下极限**是
$$ \liminf_{n \to \infty} a_n = \lim_{n \to \infty} \inf \{ a_k : k \ge n \} = \sup_{n \ge 1} \inf \{ a_k : k \ge n \} . $$
:::

每个定义中的第二种形式来自@thm:monotone-convergence：递减数列趋近于其下确界，递增数列趋近于其上确界。由于$I_n \le S_n$对每一个$n$成立，@prop:limit-preserves-le给出$\liminf a_n \le \limsup a_n$。

::: example ex:cpl-limsup-alternating (一个在两个值之间来回摆动的数列)
设 $a_n = (-1)^n (1 + 1/n)$。从 $n$ 开始的尾部中最大的一项是其中第一个偶数项，因此 $S_n = 1 + 1/m$，其中 $m$ 是满足 $m \ge n$ 的最小偶数。例如 $S_1 = S_2 = \tfrac32$ 和 $S_3 = S_4 = \tfrac54$。同样地，$I_n = -(1 + 1/m')$，其中 $m'$ 是满足 $m' \ge n$ 的最小奇数。所以
$$ \limsup_{n \to \infty} a_n = 1 , \qquad \liminf_{n \to \infty} a_n = -1 . $$
@fig:cpl-limsup-liminf画出了两条阶梯曲线。
:::

::: figure fig:cpl-limsup-liminf {fig=n1-limsup-liminf width=1}
数列$a_n = (-1)^n (1 + 1/n)$为$n = 1, \dots, 24$。上层的步长是$S_n = \sup \{ a_k : k \ge n \}$，趋向于$\limsup a_n = 1$；下层的步长是$I_n = \inf \{ a_k : k \ge n \}$，趋向于$\liminf a_n = -1$。步长仅在尾部失去最大或最小元素的项处发生变化。
:::

更多例子：

1. $a_n = 1/n$: $S_n = 1/n$和$I_n = 0$，所以两者都为0。
2. $a_n = (-1)^n$: $S_n = 1$和$I_n = -1$对每一个$n$成立，因此$\limsup a_n = 1$和$\liminf a_n = -1$。
3. $a_n = \cos(n \pi / 3)$：这些值以周期 6 重复，依次为 $\tfrac12, -\tfrac12, -1, -\tfrac12, \tfrac12, 1$。所以 $\limsup a_n = 1$ 和 $\liminf a_n = -1$。

请注意，$\limsup a_n$不必是数列中的一项，而$\sup_n a_n$可能更大。对于$a_n = (-1)^n (1 + 1/n)$，所有项的上确界是$\tfrac32$，但上极限是 1。有限多项会改变上确界，但不会改变上极限。

## 一个 epsilon 测试

这个定义把上极限定义为上确界的极限，在证明中很难使用。下一个命题说明了$\limsup a_n = L$对各项本身意味着什么。

::: proposition prop:limsup-characterization (ε 形式的上极限)
设$(a_n)$有界，且$L \in \mathbb{R}$。那么$L = \limsup a_n$当且仅当对每个$\varepsilon > 0$都满足：

1. 从某个下标$N$起，对所有$n$都有$a_n < L + \varepsilon$，并且
2. 对无穷多个$n$，有$a_n > L - \varepsilon$。
:::

::: proof
假设 $L = \limsup a_n$，并设 $\varepsilon > 0$。由于 $S_n$递减趋于 $L$，存在一个 $N$，使得 $S_N < L + \varepsilon$，于是对所有 $n \ge N$有 $a_n \le S_N < L + \varepsilon$。这就是条件1。另外，由于 $L$是这些 $S_n$ 的下确界，所以对每个 $n$都有 $S_n \ge L$。因此 $L - \varepsilon$小于从 $n$ 开始的尾部的上确界 $S_n$，由 @prop:reals-sup-approx可知存在某个 $k \ge n$，使得 $a_k > L - \varepsilon$。这对每个 $n$都成立，因此对无穷多个 $k$都成立。这就是条件2。

接下来假设条件1和条件2都成立，并设 $\varepsilon > 0$。由条件1，当 $n \ge N$ 时 $S_n \le L + \varepsilon$成立，因此 $\limsup a_n \le L + \varepsilon$。由条件2，每个尾部都含有一个大于 $L - \varepsilon$ 的项，所以对每个 $n$ 有 $S_n > L - \varepsilon$，从而 $\limsup a_n \ge L - \varepsilon$。这对每个 $\varepsilon > 0$ 都成立，因此 $\limsup a_n = L$。
:::

::: lean prop:limsup-characterization
:::

用文字表述：只有有限项位于$L + \varepsilon$之上，但有无穷多项位于$L - \varepsilon$之上。对于下极限而言，情况也相同，只是不等式方向相反。

## 子列的最大极限

::: proposition prop:cpl-limsup-subsequence (子列极限中的最大值与最小值)
设$(a_n)$有界。则某子列收敛于$\limsup a_n$，某子列收敛于$\liminf a_n$。若某子列收敛于$x$，则$\liminf a_n \le x \le \limsup a_n$。
:::

::: proof
设 $L = \limsup a_n$。我们逐步选择 $n_1 < n_2 < \dots$。对于 $\varepsilon = 1/k$，@prop:limsup-characterization的条件1给出一个 $N_k$，条件2给出一个下标 $n_k > \max\{ n_{k-1}, N_k \}$，满足 $a_{n_k} > L - 1/k$。则 $L - 1/k < a_{n_k} < L + 1/k$，因此 $a_{n_k} \to L$。$\liminf a_n$的证明类似。

若$a_{n_k} \to x$，则$I_{n_k} \le a_{n_k} \le S_{n_k}$对每一个$k$成立。子列$(S_{n_k})$和$(I_{n_k})$依@prop:cpl-subsequence-limit趋近于$\limsup a_n$和$\liminf a_n$，而@prop:limit-preserves-le给出了不等式。
:::

所以$\limsup a_n$是收敛子列的最大极限，$\liminf a_n$是最小极限。该命题给出了@thm:bolzano-weierstrass的第三种证明，而且这个证明指明了极限。

::: proposition prop:cpl-converges-iff-equal (用上极限与下极限判断收敛)
有界数列$(a_n)$收敛，当且仅当$\limsup a_n = \liminf a_n$。此时这个共同的值就是它的极限。
:::

::: proof
若$\limsup a_n = \liminf a_n = L$，则$I_n \le a_n \le S_n$，而外侧的两个数列都趋于$L$，所以由@thm:squeeze得$a_n \to L$。若$a_n \to L$，则整个数列是它自身的子列，且趋于$L$；由@prop:cpl-subsequence-limit，它的每个子列都趋于$L$。由@prop:cpl-limsup-subsequence，$\limsup a_n$和$\liminf a_n$都是某个子列的极限，所以它们都等于$L$。
:::

对于没有上界的数列，我们记$\limsup a_n = \infty$；对于没有下界的数列，记$\liminf a_n = -\infty$。按照这些约定，每个数列都有上极限和下极限。第4章的根值判别法（@prop:ser-root-test）要求求$\sqrt[n]{a_n}$的极限。把该极限换成$\limsup \sqrt[n]{a_n}$后，判别法仍然成立，因此它也能判断根值没有极限时的情形。@exr:cpl-root-test-limsup要求给出证明。

::: check chk:cpl-limsup
1. 求 $\limsup a_n$ 和 $\liminf a_n$，其中 $a_n = (-1)^n + 1/n$。
2. 求 $\sup_n a_n$ 和 $\limsup a_n$，其中 $a_n = 1 + (-1)^n / n$。
3. 一个有界的数列具有$\limsup a_n = 3$。能否有无穷多个项大于$3.01$？能否有无穷多个项大于$2.99$？必须如此吗？
:::
