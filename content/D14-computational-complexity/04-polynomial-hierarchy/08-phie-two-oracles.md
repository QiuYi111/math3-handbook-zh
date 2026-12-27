---
title: 两个预言机
---

本章大多数证明都是相对化的：当所有机器使用同一个预言机时，它们仍然成立。F5 指出，这样的证明无法判定是否 $\mathrm{P} = \mathrm{NP}$（@thm:pnp-baker-gill-solovay）。

::: theorem thm:phie-baker-gill-solovay (巴克尔、吉尔和索洛维) {lean="none: Mathlib has no classes defined by time"}
1. $\mathrm{P}^{\mathrm{TQBF}} = \mathrm{NP}^{\mathrm{TQBF}} = \mathrm{PSPACE}$.
2. 存在一个可判定集合 $B$，满足 $\mathrm{P}^B \neq \mathrm{NP}^B$。
:::

一个可相对化并且能判定 $\mathrm{P} = \mathrm{NP}$ 的证明，会对所有预言机给出相同的答案，这与第1部分或第2部分矛盾（@baker1975）。

## 一个强的预言机

::: proof (第1部分)
*$\mathrm{PSPACE} \subseteq \mathrm{P}^{\mathrm{TQBF}}$.* 设 $L \in \mathrm{PSPACE}$。由 @thm:spcx-tqbf，存在约化 $f$，满足 $L \leq_p \mathrm{TQBF}$。机器在查询带上写出 $f(x)$，发出询问，并在 $q_{\mathrm{yes}}$ 后接受。

*$\mathrm{NP}^{\mathrm{TQBF}} \subseteq \mathrm{PSPACE}$.* 这已经足够，因为 $\mathrm{P}^{\mathrm{TQBF}} \subseteq \mathrm{NP}^{\mathrm{TQBF}}$。设 $N$ 在时间 $p(n)$ 内借助预言机 $\mathrm{TQBF}$ 判定 $L$。一台确定性机器按二进制计数器的顺序遍历所有选择串 $b \in \{0, 1\}^{p(n)}$，并用选择 $b$ 运行 $N$。它在自己的一条带上写出 $N$ 的每个问题 $u$，满足 $|u| \leq p(n)$，并由 @thm:spcx-tqbf 在空间 $r(|u|)$ 内判定是否 $u \in \mathrm{TQBF}$，其中 $r$ 是多项式。只要有一次运行接受，它就接受。所有运行都重用同样的单元，所以空间是 $O(p(n) + r(p(n)))$，从而 $L \in \mathrm{PSPACE}$。
:::

## 隐藏一个串的预言机

对一个集合 $B$，设 $L_B = \{ 1^n : B \text{ contains a word of length } n \}$。一个使用预言机 $B$ 的非确定性机器猜测一个长度为 $n$ 的串，询问它，并在 $q_{\mathrm{yes}}$ 后接受。所以对每个 $B$ 都有 $L_B \in \mathrm{NP}^B$。我们构造 $B$，使得每台多项式时间机器都在某个输入上对 $L_B$ 判断错误。

我们需要列出带时钟的预言机机器。像在 @sec:tihi-machines 中那样，按编码给所有确定性预言机机器编号；编码现在还包括查询带和三个新状态。@lem:tihi-clock 的时钟使用自己的带，每走一步就计数，包括发出询问的步骤。所以 @prop:tihi-clocked-list 的证明可以沿用。存在预言机机器 $P_1, P_2, \dots$ 和多项式 $p_1, p_2, \dots$，使得对任意预言机 $X$，$P_j$ 都在 $p_j(n)$ 步内停机。每个 $\mathrm{P}^X$ 中的集合都能被某个使用预言机 $X$ 的 $P_j$ 判定。

::: proof (第2部分)
*各个阶段。* 设 $B_0 = \emptyset$ 和 $n_0 = 0$。在第 $i \geq 1$ 阶段，选取满足下式的最小的 $n_i$（下式见原文）。
$$ n_i > n_{i-1} , \qquad n_i > p_j(n_j) \ \text{ for all } j < i , \qquad p_i(n_i) < 2^{n_i} . $$ {#eq:phie-stage}
这样的 $n_i$ 存在，因为 $2^n$ 的增长比任何多项式都快。在输入 $1^{n_i}$ 上使用预言机 $B_{i-1}$ 运行 $P_i$。如果它接受，设 $B_i = B_{i-1}$。如果它拒绝，那么它询问的问题少于 $2^{n_i}$ 个。设 $w_i$ 为它没有询问的长度为 $n_i$ 的串中按数值顺序最小的那个，并设 $B_i = B_{i-1} \cup \{w_i\}$。设 $B$ 为所有 $B_i$ 的并集。

*后续阶段不会改变先前的答案。* 在 $1^{n_i}$ 上运行 $P_i$ 时，只询问长度至多 $p_i(n_i)$ 的串，而且没有询问 $w_i$。由 @eq:phie-stage，每个后续阶段 $j > i$ 至多添加一个长度为 $n_j > p_i(n_i)$ 的串。所以这次运行中的所有问题，从 $B$ 和 $B_{i-1}$ 得到的答案相同；因此 $P_i$ 使用预言机 $B$ 在 $1^{n_i}$ 上的回答，与阶段 $i$ 中的回答相同。

*每台机器都会判断错误。* 只有阶段 $i$ 添加长度为 $n_i$ 的串。如果 $P_i$ 接受 $1^{n_i}$，那么 $B$ 中没有长度为 $n_i$ 的串，所以 $1^{n_i} \notin L_B$。如果 $P_i$ 拒绝 $1^{n_i}$，那么 $w_i \in B$，所以 $1^{n_i} \in L_B$。在这两种情况下，$P_i$ 使用预言机 $B$ 都不能判定 $L_B$。所以 $L_B \notin \mathrm{P}^B$，因为 $\mathrm{P}^B$ 中的每个集合都能被某个 $P_i$ 判定。

*$B$ 是可判定的。* 要判定是否 $w \in B$，运行各阶段直到 $n_i \geq |w|$。每个阶段都是有限计算，因为 $p_j$ 和 $P_j$ 的编码都由 $j$ 计算得出。
:::

::: example ex:phie-stages (最初的几个阶段)
用三台小型预言机机器代替 $P_1, P_2, P_3$，每台都给出其时间界：

1. $P_1$ 询问 $0^n$，如果回答为“是”就接受；$p_1(n) = 2n$。
2. $P_2$ 询问长度为 $n$ 的前 $n$ 个串，如果有某个回答为“是”就接受；$p_2(n) = 2n^2$。
3. $P_3$询问长度为$n$的前$2n$个词，并在“是”回答的数量为偶数时接受；$p_3(n) = 4n^2$。

阶段1需要 $2n < 2^n$，它首次在 $n_1 = 3$ 时成立。$P_1$ 询问 $000$，得到“否”，并拒绝。它没有询问的长度为 $3$ 的串中最小的是 $001$，所以 $B_1 = \{001\}$。阶段2需要 $n > p_1(3) = 6$ 和 $2n^2 < 2^n$，所以 $n_2 = 7$，其中 $98 < 128$。$P_2$ 询问从 $0000000$ 到 $0000110$ 的各个串，每次都得到“否”，并拒绝。所以 $w_2 = 0000111$ 且 $B_2 = \{001, 0000111\}$。阶段3需要 $n > p_2(7) = 98$，所以 $n_3 = 99$。$P_3$ 得到 $0$ 个“是”回答并接受，所以 $B_3 = B_2$。每台机器在各自的输入上都判断错误（@fig:phie-separation）。
:::

::: figure fig:phie-separation {fig=d14-phie-separation width=0.95}
对 @ex:phie-stages 中的机器，前三个阶段按串长的对数轴排列。阶段 $i$ 的问题长度至多 $p_i(n_i)$，即 $6$、$98$ 和 $39\,204$。填入的串 $001$ 和 $0000111$ 属于 $B$。
:::

下面的程序针对一组以“函数加界”形式给出的机器列表来运行各个阶段。函数 `below(b, n)` 判断是否 $b < 2^n$。

```go file=examples/D14/hierarchy/stages.go region=stages
// Stages runs the construction of B against the machines ms. It returns the lengths n_i and
// the set B, with words written as strings of 0 and 1.
func Stages(ms []Machine) ([]int, map[string]bool) {
    b := map[string]bool{}
    var lengths []int
    low := 0 // n_i must be larger than low
    for _, m := range ms {
        n := low + 1
        for !below(m.Bound(n), n) {
            n++
        }
        asked := map[string]bool{}
        oracle := func(w string) bool { asked[w] = true; return b[w] }
        if !m.Run(n, oracle) {
            b[leastNotAsked(n, asked)] = true
        }
        lengths = append(lengths, n)
        low = max(n, m.Bound(n))
    }
    return lengths, b
}
```

一个可相对化的证明也无法区分 $\Sigma_2^p$ 与 $\Sigma_1^p$（@exr:phie-simulation）。

::: check chk:phie-two-oracles
1. 在@ex:phie-stages中，若$p_2(n) = 4n^2$，则$n_2$是什么？
2. 为什么 @eq:phie-stage 需要对所有 $j < i$ 都满足 $n_i > p_j(n_j)$，而不是只对 $j = i - 1$ 满足？
3. 在 @ex:phie-stages 的阶段1中，如果 $P_1$ 同时询问 $000$ 和 $001$ 并拒绝，那么哪个串会进入 $B$？
:::
