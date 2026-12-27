---
title: 丘奇-罗瑟定理
---

含有两个重辙的项可以有两种归约方式。如果它们能到达两个不同的范式，那么一个项就不会有唯一的值。本节证明这是不可能的。

::: theorem thm:lcalc-church-rosser (丘奇-罗瑟定理) {lean="none: the proof needs parallel reduction, and it is long"}
若$M \twoheadrightarrow_\beta N_1$和$M \twoheadrightarrow_\beta N_2$，则存在一个项$P$，具有$N_1 \twoheadrightarrow_\beta P$和$N_2 \twoheadrightarrow_\beta P$。
:::

**丘奇-罗瑟定理**也称β-归约的合流性。如果一步就能闭合一个菱形，即$N_1 \to_\beta P$且$N_2 \to_\beta P$，那么这些菱形就能把任意两个归约拼合起来。但一步可能复制一个重辙，此时需要两步才能与另一侧会合（@fig:lcalc-diamond，左图）。Tait 和 Martin-Löf 给出的解决办法是同时收缩这些副本。

*并行归约*$M \Rightarrow N$由四条规则定义：

1. $x \Rightarrow x$;
2. 如果 $M \Rightarrow M'$，那么 $\lambda x.\, M \Rightarrow \lambda x.\, M'$；
3. 如果$M \Rightarrow M'$和$N \Rightarrow N'$，那么$M N \Rightarrow M' N'$；
4. 如果$M \Rightarrow M'$和$N \Rightarrow N'$，那么$(\lambda x.\, M) N \Rightarrow M'[N'/x]$。

所以$M \Rightarrow N$一次性收缩$M$中任意一组重辙，且$M \Rightarrow M$。*完全展开*$M^*$把它们全部收缩：
$$ x^* = x, \quad (\lambda x.\, M)^* = \lambda x.\, M^*, \quad ((\lambda x.\, M) N)^* = M^*[N^*/x], \quad (M N)^* = M^* N^* \text{ otherwise}. $$ {#eq:lcalc-development}

::: figure fig:lcalc-diamond {fig=f5-lcalc-diamond width=1.0}
左：每侧各走一步β-归约不能闭合菱形，因为外层步骤复制了内层重辙。中：三角形，$M \Rightarrow N$蕴含$N \Rightarrow M^*$。右：$\Rightarrow$的菱形铺满由两个归约围成的矩形。
:::

::: proof
1. *$\to_\beta \subseteq\, \Rightarrow\, \subseteq \twoheadrightarrow_\beta$.* 一次并行归约会依次收缩它的重辙，最内层的先收缩。所以$\twoheadrightarrow_\beta$是$\Rightarrow$的自反传递闭包。
2. *若$M \Rightarrow M'$且$N \Rightarrow N'$，则$M[N/x] \Rightarrow M'[N'/x]$.* 对$M \Rightarrow M'$的推导进行归纳。唯一需要论证的情形是规则4：$M = (\lambda y.\, P) Q$且$M' = P'[Q'/y]$。由归纳假设，$P[N/x] \Rightarrow P'[N'/x]$且$Q[N/x] \Rightarrow Q'[N'/x]$，故规则4给出$M[N/x] \Rightarrow P'[N'/x]\, [\, Q'[N'/x]/y \,]$。由@prop:lcalc-substitution，这就是$M'[N'/x]$。
3. 三角形：如果 $M \Rightarrow N$，则 $N \Rightarrow M^*$。通过关于 $M$ 的归纳法证明。对于一个红化式 $M = (\lambda x.\, P) Q$，要么是 $N = (\lambda x.\, P') Q'$ 或 $N = P'[Q'/x]$，且具有 $P \Rightarrow P'$ 和 $Q \Rightarrow Q'$。由归纳法得 $P' \Rightarrow P^*$ 和 $Q' \Rightarrow Q^*$。在第一种情况下，规则 4 给出 $N \Rightarrow P^*[Q^*/x] = M^*$，而在第二种情况下，规则 2 给出。其他情况是直接的。
4. *铺砖法。* 由第 3 步，从 $M$ 出发的两个平行步骤在 $M^*$ 处相遇。已知 $M = A_0 \Rightarrow A_1 \Rightarrow \dots \Rightarrow A_m = N_1$ 和 $M = B_0 \Rightarrow \dots \Rightarrow B_n = N_2$，用 $m n$ 个菱形铺满 @fig:lcalc-diamond 中的矩形。它的远角 $P$ 既可由 $N_1$ 到达，也可由 $N_2$ 到达，于是第 1 步给出该定理。
:::

::: theorem thm:lcalc-unique-normal-form (合流性的推论) {lean="none: the proof needs the Church-Rosser theorem, which this library has not stated yet"}
1. 若 $M =_\beta N$，则 $M$ 和 $N$ 有公共的归约结果：对某个 $P$，有 $M \twoheadrightarrow_\beta P$ 和 $N \twoheadrightarrow_\beta P$。
2. 一个项至多有一个 β-正规形（不计 α-等价）。
3. 若 $M =_\beta N$ 且 $N$ 是 β-正规形，则 $M \twoheadrightarrow_\beta N$。
4. 两个不同的 β-正规形不能 β-转换。
:::

::: proof
1. $M =_\beta N$ 是一条由若干单步组成的链 $M = M_0, \dots, M_k = N$，每一步的方向可以不同。对 $k$ 用归纳法，设 $M$ 和 $M_{k - 1}$ 有公共的归约结果 $P$。若 $M_{k - 1} \to_\beta M_k$，则由 @thm:lcalc-church-rosser 把 $P$ 和 $M_k$ 连接起来；另一种情况直接可得。
2. $M$ 的两个正规形有公共的归约结果，而一个正规形只能归约到它自身。
3. 由第 1 部分，$M$ 和 $N$ 有公共的归约结果 $P$，且 $P = N$，因为 $N$ 是正规形。
4. 与第 2 部分相同，由第 1 部分可得。
:::

第 4 部分说明这个演算是相容的：$\lambda x y.\, x \ne_\beta \lambda x y.\, y$。第 3 部分说明：与某个数字 β-相等的项可以归约到该数字。

## 标准化

合流性并不意味着每次归约都能得到正规形：在 $(\lambda x.\, y)\, \Omega$ 上，应用序永远得不到正规形。有一种策略却总能得到。

::: theorem thm:lcalc-standardization (标准化与正规化) {lean="none: the proof is long and is left to a later pass"}
若 $M$ 有 β-正规形 $N$，则正规序从 $M$ 出发，经过有限步到达 $N$。
:::

::: proof
思路概要。如果某一步收缩的红基少于前一步收缩的红基的残基，就说这个归约是*标准的*。由 Curry 和 Feys 的标准化定理，若 $M \twoheadrightarrow_\beta N$，则存在从 $M$ 到 $N$ 的标准归约 [@curry1958]。设 $N$ 是正规形，$R$ 是 $M$ 的最左最外的红基。如果第一步收缩了另一个红基，那么后面没有哪一步能收缩 $R$ 的残基；该残基会一直保留，但 $N$ 中没有红基。后续每一步都是如此，所以这个标准归约就是正规序归约。
:::

因此，正规序恰好在项有正规形时停止。这正是 @sec:lcalc-equivalence 用数字编码的搜索。代价是速度，因为正规序会复制未归约的参数。

::: check chk:lcalc-church-rosser
1. 给出 $(\lambda x.\, x x)((\lambda y.\, y) z)$ 的完全展开，并验证 @fig:lcalc-reduction-graph 中的每一项都能经一步并行归约到达它。
2. 没有合流性时，@thm:lcalc-unique-normal-form 的第 2 部分为什么会失效？请举一个含四个对象的简单抽象例子。
:::
