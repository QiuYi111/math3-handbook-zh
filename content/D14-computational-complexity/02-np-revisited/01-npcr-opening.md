---
title: P 与 NP-完全之间
---

一个集合 $A$ 属于 $\mathrm{NP}$，如果每个 $x \in A$ 都有一个证书，验证者能在多项式时间内验证它（@def:npc-verifier）。$A \le_p B$ 表示：一台机器在多项式时间内计算的函数 $f$ 满足 $x \in A$ 当且仅当 $f(x) \in B$（@def:npc-reduction）。一个集合 $B$ 是 NP-难的，如果对每个 $A \in \mathrm{NP}$ 都有 $A \le_p B$；如果它同时属于 $\mathrm{NP}$，它就是 NP-完全的（@def:npc-complete）。若一个 NP-完全集合属于 $\mathrm{P}$，则 $\mathrm{P} = \mathrm{NP}$（@thm:npc-complete-in-p）。

## D12 已经证明了什么

这些问题属于NP完全问题。

| 问题 | 证明 |
| --- | --- |
| CNF-SAT：满足一个合取范式公式 | @thm:ckl-cook-levin |
| 3-SAT：同上，但每个子句含三个不同的变量 | @thm:ckl-three-sat |
| 独立集、团、顶点覆盖 | @prop:ckl-independent-set, @cor:ckl-clique-cover |
| 三着色 | @thm:ckl-colouring |
| 哈密顿圈与哈密顿路，D3 没有解决 | @thm:ckl-hamiltonian, @prop:ckl-undirected, @exr:ckl-ham-path |
| 子集和问题、背包问题 | @thm:ckl-subset-sum, @cor:ckl-knapsack-partition |

第一个证明将验证器的运行表示为一个公式。其他的则是从一个问题归约到另一个问题。

我们用 $\mathrm{SAT}$ 表示所有可满足的 CNF 公式的编码集合，用 $\mathrm{3SAT}$ 表示 3-SAT 的集合。若 $\varphi$ 中出现 $m$ 个变量，则 $m \leq |\varphi|$。赋值是形如 $a \in \{0, 1\}^m$ 的词，它的第 $i$ 个字母是第 $i$ 个出现的变量的取值。

## 还有什么没有解决

$\mathrm{NP}$ 中的大多数自然问题，已知要么属于 $\mathrm{P}$，要么是 NP-完全的。下面两个问题，截至 2026 年 12 月 24 日，两者都还不知道。

- *因式分解。* 给定 $N$ 和 $d$，$N$ 是否有一个满足 $1 < e \leq d$ 的因数 $e$？我们在 @sec:npcr-tfnp 中证明这个问题属于 $\mathrm{NP} \cap \mathrm{coNP}$。所以除非 $\mathrm{NP} = \mathrm{coNP}$，否则它不是 NP-完全的。
- *图同构。* 两个给定的图在顶点改名后是否相同？证书就是这种改名。

这样的集合一定存在吗？如果 $\mathrm{P} \neq \mathrm{NP}$，那么拉格纳定理说存在（@sec:npcr-ladner）。他构造的集合是人为的，对此问题没有说明。

第二个问题是关于规模的。D12 中模拟 $T$ 步运行的公式有超过 $T^2$ 个子句。这个公式能短到什么程度？我们先回答这个问题，因为后面三章都需要这个答案。

::: check chk:npcr-opening
1. 设 $\mathrm{P} = \mathrm{NP}$。哪些集合是NP完全的？
2. 假设有人找到了一个多项式时间归约，把 $\mathrm{3SAT}$ 归约到因式分解。这对 $\mathrm{NP}$ 和 $\mathrm{coNP}$ 意味着什么？
3. 公式 $(x_2 \vee \neg x_7) \wedge (x_7)$ 含有变量 $x_2$ 和 $x_7$。哪些词 $a$ 是满足赋值？
:::
