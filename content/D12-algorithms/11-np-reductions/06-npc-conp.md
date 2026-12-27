---
title: coNP 以及尚未解决的问题
---

## coNP 类

证书用来证明“是”的答案。对于 CLIQUE，一个“否”的答案“$G$中没有大小为$k$的团”，没有明显的简短证明。列出所有$k$个顶点的集合，并为每个集合指出一条缺失的边，这样的列表太长了。这些“否”答案自成一类。对于问题$L$，记$\overline L = \{0, 1\}^* \setminus L$为其补问题。

::: definition def:npc-class-conp (coNP 类)
**coNP 类**是满足$\overline L \in \mathrm{NP}$的决策问题$L$的集合。
:::

::: lean def:npc-class-conp
:::

所以$L \in \mathrm{coNP}$当且仅当其“否”实例都有可由验证器在多项式时间内检查的证书。没有哈密顿回路的图组成一个 coNP 问题。素数也是，因为它们的补集（合数以及格式不正确的字符串）属于 NP。如果一个问题属于 coNP，并且 coNP 中的每个问题都能归约到它，那么它就是 coNP-完全的。由于$x \in A \iff f(x) \in B$与$x \in \overline A \iff f(x) \in \overline B$相同，从$A$到$B$的归约也是从$\overline A$到$\overline B$的归约。因此，NP-完全问题的补集是 coNP-完全的。没有哈密顿回路的图就是一个例子，第12章证明 HAM-CYCLE 是 NP-完全的后即可成立。

P 对取补封闭：一个决定$L$的机器把答案对换后就能决定$\overline L$。所以$\mathrm{P} = \mathrm{coP} \subseteq \mathrm{coNP}$，并且
$$
\mathrm{P} \subseteq \mathrm{NP} \cap \mathrm{coNP} .
$$
如果$\mathrm{P} = \mathrm{NP}$，那么$\mathrm{NP} = \mathrm{coNP}$（@exr:npc-p-np-conp）。是否$\mathrm{NP} = \mathrm{coNP}$也尚无定论。如果某个 NP-完全问题属于 coNP，那么$\mathrm{NP} = \mathrm{coNP}$。所以$\mathrm{NP} \cap \mathrm{coNP}$中的问题不太可能是 NP-完全的。

@fig:npc-landscape按人们相信的样子画出这些类。$\mathrm{NP} \cap \mathrm{coNP}$中的一些问题有多项式时间算法，但这些算法很难找到。素数就是其中之一，下一部分会说明。$\mathrm{NP} \cap \mathrm{coNP}$中还不知道有这样的算法的一个问题是因数分解，其判定形式为“$x$是否有不超过$d$的素因子？”。“是”的证书就是这样一个素因子；“否”的证书则是$x$的完整因数分解，并附上各因子为素数的证书，如本章末尾的链接部分所述。

::: figure fig:npc-landscape {fig=d12-npc-landscape width=1.0}
按假设$\mathrm{P} \ne \mathrm{NP}$画出的 P、NP 和 coNP 类。阴影带中是 NP-完全问题和 coNP-完全问题。P 包含于$\mathrm{NP} \cap \mathrm{coNP}$。因数分解属于$\mathrm{NP} \cap \mathrm{coNP}$，但不知道它是否属于 P。
:::

## 未解决的问题

$\mathrm{P} = \mathrm{NP}$是否成立，这就是**P 与 NP 问题**。S. A. Cook 于1971年提出这个问题[@cook1971]，它是数学的核心未解问题之一。证明$\mathrm{P} \ne \mathrm{NP}$就能说明 NP-完全问题没有多项式时间算法。证明$\mathrm{P} = \mathrm{NP}$就能使每个证书找起来和检查起来一样容易，最多只差一个多项式因子。L. Fortnow 综述了这个问题以及解决它的尝试[@fortnow2009]。@fig:npc-landscape画出了大多数研究者预期的情形。

三个结果限制了可能的情况。

- R. E. Ladner 在1975年证明：如果$\mathrm{P} \ne \mathrm{NP}$，那么 NP 中有一些问题既不属于 P，也不是 NP-完全的[@ladner1975]。所以$\mathrm{P} \ne \mathrm{NP}$并不会把 NP 分成两类。
- T. Baker、J. Gill 和 R. Solovay 在1975年证明，存在神谕$A$和$B$，使得$\mathrm{P}^A = \mathrm{NP}^A$且$\mathrm{P}^B \ne \mathrm{NP}^B$[@baker1975]。这里，带有神谕$A$的机器可以一步询问一个字符串是否属于$A$。对任意神谕都成立的证明，解决不了这个问题。本章的大多数证明，如模拟过程和遍历所有证书，对任意神谕都成立。
- M. Agrawal、N. Kayal 和 N. Saxena 在2004年证明素数属于 P [@agrawal2004]。从1975年起人们就知道素数属于$\mathrm{NP} \cap \mathrm{coNP}$，而证明它们属于 P 又花了近30年。

第三个结果表明，$\mathrm{NP} \cap \mathrm{coNP}$中的问题可能属于 P。第一个结果表明，如果$\mathrm{P} \ne \mathrm{NP}$，那么有些问题严格位于 P 和 NP-完全问题之间。哪些自然问题位于那里，目前还不知道。

::: check chk:npc-conp
1. 为 SUBSET-SUM 的实例$(2, 4, 6;\ 5)$的“否”答案给出一份简短证书。为什么这并不能说明 SUBSET-SUM 属于 coNP？
2. 已知 CLIQUE 是 NP-完全的之后，证明问题$L$属于 coNP 当且仅当$\overline L \le_p \text{CLIQUE}$。
3. 问题“$G$中没有大小为$k$的团”已知属于 P、NP 和 coNP 中的哪一个？
:::
