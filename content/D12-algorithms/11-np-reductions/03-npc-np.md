---
title: 验证者与NP
---

## 证书与验证器

目前还不知道求解 CLIQUE 的多项式时间算法。但如果有人声称图$G$中有一个含$k$个顶点的团，并列出这些顶点，这个说法很容易验证：检查有$k$个不同的顶点，且每对顶点之间都有边相连。这份顶点列表是“是”答案的证书。验证很快，证书也很短。

::: definition def:npc-verifier (验证者)
决策问题$L$的**验证器**是一个有两个输入的算法$V$，以及一个多项式$p$，使得$V$的运行时间是$|x|$的多项式，并且对所有$x$，都有
$$
x \in L \iff \text{there is } y \in \{0, 1\}^* \text{ with } |y| \le p(|x|) \text{ and } V(x, y) = 1 .
$$
若字符串$y$满足$V(x, y) = 1$，则它是$x$的证书。
:::

::: lean def:npc-verifier
:::

两个方向都重要。肯定实例至少有一个证书。否定实例没有证书，因此没有任何字符串能欺骗验证器。定义中并未说明如何寻找证书。

::: definition def:npc-class-np (NP 类)
**NP类**是具有验证器的决策问题的集合。
:::

::: lean def:npc-class-np
:::

这个名字表示“非确定性多项式时间”。非确定性图灵机在一个配置下可以有多个动作，并且若存在一条接受路径，它就接受$x$。一个问题属于NP，当且仅当存在一个非确定性图灵机能在多项式时间内判定它。证书是某条接受路径所做选择的记录。本章使用验证器，不需要新的机器类型。

## NP中的四个问题

@fig:npc-verifier展示了 CLIQUE 的验证器。它的证书是一列$k$个顶点，至多$n \lceil \log_2 (n + 1) \rceil$位。它检查这些顶点互不相同且两两相邻，共需$O(k^2)$次矩阵查找。

::: figure fig:npc-verifier {fig=d12-npc-verifier width=0.95}
CLIQUE 的验证器。实例是一个图和$k = 4$，证书是列表 1、2、4、5。验证器在有限步数内检查六对顶点，并回答“是”。
:::

::: algorithm alg:npc-verify-clique (验证一个团)
输入：一个图$G$，一个数$k$和一个列表$c$。

1. 如果$c$没有$k$个元素：返回 0
2. 对$c$中位置的每一对$i < j$：
3. $\quad$若$c_i = c_j$或$c_i c_j$不是$G$的边：返回 0
4. 返回 1
:::

```go file=examples/D12/np/verify.go region=verify-clique
if len(c) != k {
    return false
}
for i, u := range c {
    if u < 0 || u >= len(g) {
        return false
    }
    for _, v := range c[:i] {
        if u == v || !g[u][v] { // distinct and adjacent
            return false
        }
    }
}
return true
```

HAM-CYCLE 的证书是顶点的一个顺序$v_1, \dots, v_n$。验证者检查每个顶点恰好出现一次，并且对每个$i$，$v_i v_{i+1}$都是一条边，其中$v_{n+1} = v_1$。那么这个顺序就是一个哈密顿回路（@def:hamiltonian-cycle）。为此，图至少需要 3 个顶点。

::: algorithm alg:npc-verify-hamiltonian (验证一个哈密顿回路)
输入：一个有$n \ge 3$个顶点的图$G$和一个长度为$n$的列表$c$。

1. 对于$i = 1, \dots, n$：
2. $\quad$如果$c_i$以前出现过：返回 0
3. $\quad$将$c_i$标记为已出现；若$c_i c_{i+1}$不是边，且$c_{n+1} = c_1$：返回 0
4. 返回 1
:::

```go file=examples/D12/np/verify.go region=verify-hamiltonian
n := len(g)
if n < 3 || len(c) != n {
    return false
}
seen := make([]bool, n)
for i, v := range c {
    if v < 0 || v >= n || seen[v] {
        return false
    }
    seen[v] = true
    if !g[v][c[(i+1)%n]] {
        return false
    }
}
return true
```

对 SUBSET-SUM，证书是指标集合$S$。验证者把$i \in S$对应的$a_i$加起来，再与$t$比较。和的位数至多比最大的$a_i$多$\log_2 n$位，因此加法所需时间是输入规模的多项式。

::: algorithm alg:npc-verify-subset-sum (验证子集和)
输入：数字$a_1, \dots, a_n$，目标$t$以及一个指标列表$c$。

1. 令$\sigma = 0$；对$c$中的每个$i$：
2. $\quad$若$i$不在$\{1, \dots, n\}$中或之前已在$c$中出现：返回 0
3. $\quad$令$\sigma = \sigma + a_i$
4. 若$\sigma = t$则返回 1，否则返回 0
:::

```go file=examples/D12/np/verify.go region=verify-subset-sum
used := make([]bool, len(a))
sum := 0
for _, i := range c {
    if i < 0 || i >= len(a) || used[i] {
        return false
    }
    used[i] = true
    sum += a[i]
}
return sum == t
```

第四个问题是 COMPOSITE，即写成二进制形式的所有合数$x \ge 4$组成的集合。证书是一个因数$d$，满足$1 < d < x$。验证者用$x$除以$d$，检验余数是否为0。对$N$位的数做长除法需要$O(N^2)$次位运算，因此 COMPOSITE 属于NP。它的补集——素数——也有简短的证书，但更难找到。本章末尾的“链接”部分给出了这些证书。

`np_test.go`中的测试检查每个验证器是否接受正确的证书，并拒绝被改动的证书：重复的顶点、缺失的边、重复使用的指标。对 CLIQUE，它们将验证器与对随机图的直接测试进行比较。

## P、NP 和 EXP

::: theorem thm:npc-p-in-np (P 属于 NP) {lean="none: the proof turns a decider into a verifier that ignores the certificate, and Mathlib has no composition of machines with several stacks"}
$\mathrm{P} \subseteq \mathrm{NP}$.
:::

::: proof
设机器$M$在多项式时间内判定$L$。令$V(x, y)$在$x$上运行$M$并忽略$y$，且令$p = 0$。那么$V$在多项式时间内运行。若$x \in L$，则空字符串是证书。若$x \notin L$，则对所有$y$，$V(x, y) = 0$。
:::

设 EXP 是机器在时间$O(2^{n^k})$内可判定的问题的集合，其中$k$为常数。证书给出了 NP 的一个上界。

::: theorem thm:npc-np-in-exp (NP 属于 EXP) {lean="none: the proof runs the verifier on every certificate, and Mathlib has no composition of machines with several stacks"}
$\mathrm{NP} \subseteq \mathrm{EXP}$.
:::

::: proof
设$V$和$p$是$L$的验证器，其中$V$在长度为$n$的输入$x$上至多运行$q(n)$步。对输入$x$，对每个长度不超过$p(n)$的字符串$y$运行$V(x, y)$，若某次运行返回1，则接受。这就根据@def:npc-verifier判定了$L$。这样的字符串$y$共有$2^{p(n) + 1} - 1$个，每次运行需$q(n)$步，再加上写出$y$的时间。总时间为$O(2^{p(n) + 1} (q(n) + p(n)))$，对合适的$k$而言，它是$O(2^{n^k})$。
:::

对大多数NP类问题，已知最好的算法是穷举所有证书，至多在指数函数的底数上有所改进。一个例子是@thm:dyp-held-karp中的$O(2^n n^2)$表，它与$(n - 1)!$条路线的比较。$\mathrm{P} = \mathrm{NP}$是否成立仍未解决。多数研究者相信$\mathrm{P} \ne \mathrm{NP}$：找到一个证书可能比验证它难得多[@fortnow2009]。

::: check chk:npc-np
1. 给出一个证书，证明图@fig:npc-verifier有哈密顿回路。
2. 问题“$G$是否存在大小为$k$的独立集”的证书是什么？它的长度是多少？
3. 对 SUBSET-SUM 的实例$(3, 34, 4, 12, 5, 2;\ 9)$，给出两个证书。
:::
