---
title: 超滤子
---

滤子说明某些集合是大的。它不必对每个集合做出判断。$\omega$上的弗雷歇滤子既不包含偶数集，也不包含奇数集。超滤子则对每个集合做出判断。

::: definition def:club-ultrafilter (超滤子)
$S$上的**超滤子**是$S$上的滤子$U$，使得对每个$A \subseteq S$，有$A \in U$或$S \setminus A \in U$。
:::

::: lean def:club-ultrafilter
:::

不会同时成立：$A \cap (S \setminus A) = \emptyset$，而滤子不含$\emptyset$。所以超滤子把$S$的子集分成大集合和小集合，大集合的补集是小的。对每个点$a \in S$，主滤子$\langle \{a\} \rangle$都是超滤子。它含$A$当且仅当$a \in A$，含$S \setminus A$当且仅当$a \notin A$。我们称它为*在*$a$*处的主超滤子*。@fig:club-ultrafilter-choice展示了超滤子做出的选择。

::: figure fig:club-ultrafilter-choice {fig=f3-club-ultrafilter-choice width=0.75}
一个集合$S$被分割成一个子集$A$及其补集$S \setminus A$。一个超滤子$U$恰好包含两部分中的一个，这里为$A$，并用颜色标出。如果你再次切割$A$，那么$U$仍恰好包含两个新部分中的一个。
:::

F2 第 2 章在布尔代数中定义了滤子和超滤子（@def:bool-filter，@def:bool-ultrafilter）。$S$的子集构成一个布尔代数，其中这两个定义与我们的定义一致。下一个命题给出该定义的另外两种形式。

::: proposition prop:club-ultrafilter-char (超滤子的三种形式)
设$U$是$S$上的滤子。下列命题等价。

1. $U$是一个超滤子。
2. $U$是极大滤子：$S$上没有任何滤子把$U$作为真子集包含。
3. 对所有$A, B \subseteq S$，若$A \cup B \in U$，则$A \in U$或$B \in U$。
:::

::: proof
*1 推出 3。设 $A \cup B \in U$ 和 $A \notin U$。则 $S \setminus A \in U$，所以 $(A \cup B) \cap (S \setminus A) \in U$。这个集合是 $B$ 的子集，所以 $B \in U$。

*3 推出 1。对于每一个 $A \subseteq S$，都有 $A \cup (S \setminus A) = S \in U$。因此 $A \in U$ 或 $S \setminus A \in U$。

*1 推出 2。设$G$是一个滤子，满足$U \subseteq G$，且设$A \in G$。若$A \notin U$，则$S \setminus A \in U \subseteq G$，且$\emptyset = A \cap (S \setminus A) \in G$，矛盾。所以$G = U$。

*2 推出 1。* 设 $U$ 是极大滤子，并假设 $S \setminus A \notin U$。每个 $B \in U$ 都与 $A$ 相交：若 $B \cap A = \emptyset$，则 $B \subseteq S \setminus A$，且 $S \setminus A \in U$。有限多个 $U$ 成员的交集属于 $U$。因此 $U \cup \{A\}$ 具有有限交性质，它生成的滤子包含 $U$ 和 $A$。由极大性，这个滤子就是 $U$，所以 $A \in U$。
:::

::: lean prop:club-ultrafilter-char
:::

::: proposition prop:club-finite-principal (主超滤子)
集合 $S$ 上的超滤子 $U$ 是主的，当且仅当它包含一个有限集。这时，对某个点 $a \in S$ 有 $U = \langle \{a\} \rangle$。特别地，有限集上的每个超滤子都是主的。
:::

::: proof
设$U = \langle A \rangle$是一个超滤子，且设$a \in A$。若$A$有另一点$b$，则$\{a\}$和$S \setminus \{a\}$均不包含$A$。所以$A = \{a\}$，且$A$是有限的。

反之，设$A \in U$为有限。则$A \ne \emptyset$，因此$A = \{a_1\} \cup \dots \cup \{a_k\}$且$k \ge 1$。由@prop:club-ultrafilter-char的第3部分及对$k$的归纳，存在某个$\{a_i\}$属于$U$。于是$\langle \{a_i\} \rangle \subseteq U$。滤子$\langle \{a_i\} \rangle$是超滤子，故由第2部分知其为极大滤子，且$U = \langle \{a_i\} \rangle$。
:::

::: lean prop:club-finite-principal
:::

一个有 $n$ 个点的集合恰好有 $n$ 个超滤子。在无限集上，非主超滤子不包含任何有限集，因此包含每个余有限集：它包含弗雷歇滤子。下一个定理说明这样的超滤子存在。它需要选择公理，并用佐恩引理来证明。

::: theorem thm:club-ultrafilter-exists (超滤子引理)
假设选择公理。每个在$S$上的滤子$F$都包含于$S$上的超滤子中。
:::

::: proof
设 $P$ 为 $S$ 上所有包含 $F$ 的滤子组成的集合，按包含关系排序。它包含 $F$。设 $C$ 是 $P$ 中的一条链。若 $C$ 为空，则 $F$ 是 $C$ 的上界。若不为空，令 $G$ 为 $C$ 中各元素的并。则 $G$ 包含 $F$，所以 $S \in G$；且 $\emptyset \notin G$，因为 $\emptyset$ 不在 $C$ 的任何成员中。若 $A \in G$ 且 $A \subseteq B$，则 $A$ 属于 $C$ 的某个成员 $H$，所以 $B \in H \subseteq G$。若 $A, B \in G$，则对 $C$ 的某些成员有 $A \in H_1$ 和 $B \in H_2$。由于 $C$ 是链，其中一个包含另一个，而 $A \cap B$ 属于较大的那个。因此 $G$ 是滤子，并且是 $C$ 在 $P$ 中的上界。

由佐恩引理（@thm:cho-zorn），$P$ 有极大元 $U$。每个包含 $U$ 的滤子都包含 $F$，所以它属于 $P$，并且等于 $U$。因此 $U$ 是 $S$ 上的极大滤子，由 @prop:club-ultrafilter-char 可知它是超滤子。
:::

::: lean thm:club-ultrafilter-exists
:::

将该定理应用于弗雷歇滤子$\omega$。结果是一个超滤子$U$，它包含每个余有限集。它不包含任何有限集$A$，因为$\omega \setminus A \in U$。由@prop:club-finite-principal，$U$是非主超滤子。同样的论证适用于每个无限集。

这个证明没有告诉我们哪些集合属于 $U$。设 $E$ 为偶数集，$\mathcal{F}$ 为弗雷歇滤子。$\mathcal{F} \cup \{E\}$ 和 $\mathcal{F} \cup \{\omega \setminus E\}$ 都具有有限交性质。因此某个非主超滤子包含 $E$，另一个非主超滤子包含奇数。该证明通过佐恩引理使用选择函数，并不给出判定某个给定集合是否属于 $U$ 的规则。在这个意义上，我们无法写出一个非主超滤子：本书中的非主超滤子都来自 @thm:club-ultrafilter-exists。

*有限集上的超滤子。* 第 9.1 节的程序也会列出超滤子。它保留对每个集合都作出决定的滤子。

::: algorithm alg:club-ultrafilters (有限集上的超滤子)
1. 一个数 $n \le 4$
2. 对每个 $S = \{0, \dots, n - 1\}$ 上的滤子 $F$，从 @alg:club-filters 开始：
3. | 若对每个 $A \subseteq S$ 都有 $A \in F$ 或 $S \setminus A \in F$：
4. | | 输出 $F$
:::

在 Go 中，代码为 `a` 的集合的补集，其代码是 `full&^a`，其中 `full` 是 $S$ 的代码：

```go file=examples/F3/filter/filter.go region=ultra
if !IsFilter(n, f) {
    return false
}
full := uint(1)<<n - 1
for a := uint(0); a <= full; a++ {
    if !f.Has(a) && !f.Has(full&^a) { // neither a nor S \ a
        return false
    }
}
return true
```

对于$n = 0, \dots, 4$，该程序找出$n$个超滤子。测试验证每个超滤子成员的交集恰好包含一个点，正如@prop:club-finite-principal所述。

::: check chk:club-ultrafilters
1. 列出 $\{a, b, c\}$ 上的超滤子，以及每个超滤子的成员。
2. 设$U$是定义在$\omega$上的非主超滤子。下列哪些集合必属于$U$？(a) $\omega \setminus \{5\}$。(b) $\{n : n \ge 100\}$。(c) 偶数集。(d) 质数集。
3. 证明@prop:club-ultrafilter-char的第3部分对$\omega$上的弗雷歇滤子不成立。
:::
