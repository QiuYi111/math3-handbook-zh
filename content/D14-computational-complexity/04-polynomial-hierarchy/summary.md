---
title: 本章小结
---

- 一个集合属于$\Sigma_k^p$，当且仅当它有一个描述，包含$k$个交替量词，这些量词作用于多项式长度的词，以$\exists$开始，并且伴随一个属于$\mathrm{P}$（@def:phie-hierarchy）的矩阵。若$k \geq 1$，且$\Sigma_k^p \subseteq \Pi_k^p$或$\Pi_k^p \subseteq \Sigma_k^p$，则$\mathrm{PH} = \Sigma_k^p$（@thm:phie-collapse）。
- 对于$k \geq 1$，$\Sigma_k\mathrm{SAT}$对$\Sigma_k^p$是完备的，$\Pi_k\mathrm{SAT}$对$\Pi_k^p$是完备的（@thm:phie-sigma-sat）。如果$\mathrm{PH}$有一个完备集，则会在层级（@cor:phie-complete-collapse）停止。
- $\Sigma_{k+1}^p = \mathrm{NP}^{\Sigma_k^p}$ 和 $\Pi_{k+1}^p = \mathrm{coNP}^{\Sigma_k^p}$ 对于 $k \geq 0$（@thm:phie-oracle）。
- 精确独立集是$\mathrm{DP}$的完全问题（@prop:phie-exact-independence）。向$\mathrm{NP}$提问对数次，与并行提问多项式次，能判定相同的集合（@prop:phie-parallel）。
- 设$T$是时间可构造的，且$S(n) \geq \log n$是空间可构造的。则$\mathrm{ATIME}(T) \subseteq \mathrm{SPACE}(T) \subseteq \mathrm{ATIME}(T^2)$，且$\mathrm{ASPACE}(S)$是类$\mathrm{DTIME}(2^{cS})$（@thm:phie-alternation）的并集。所以$\mathrm{AP} = \mathrm{PSPACE}$，$\mathrm{AL} = \mathrm{P}$和$\mathrm{APSPACE} = \mathrm{EXP}$（@cor:phie-ap）。
- 对于任何常数$c$，机器都无法在时间$c \, m^{1.2}$和空间$c \, m^{0.2}$（@thm:phie-fortnow）内决定$\mathrm{SAT}$。
- $\mathrm{P}^{\mathrm{TQBF}} = \mathrm{NP}^{\mathrm{TQBF}}$，以及$\mathrm{P}^B \neq \mathrm{NP}^B$对于某个可判定集合$B$（@thm:phie-baker-gill-solovay）。因此，一个可相对化的证明无法判断$\mathrm{P} = \mathrm{NP}$。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $\alpha(G)$ | 图$G$的独立数 | @sec:phie-opening |
| $\Sigma_k^p$, $\Pi_k^p$ | 由多项式长度的字上$k$个交替量词和$\mathrm{P}$中的矩阵定义的集合；对$\Sigma_k^p$，第一个量词为$\exists$，对$\Pi_k^p$，第一个量词为$\forall$ | @sec:phie-levels |
| $\mathrm{PH}$ | 多项式层次，类 $\Sigma_k^p$ 的并集 | @sec:phie-levels |
| $\Sigma_k\mathrm{SAT}$, $\Pi_k\mathrm{SAT}$ | 真公式的形式码，具有 $k$ 个量词块，其中 $\exists$ 个是前件，$\forall$ 个是前件 | @sec:phie-complete |
| $\mathrm{P}^A$, $\mathrm{NP}^A$ | 由具有 oracle $A$的确定性与非确定性机器在多项式时间内决定的集合 | @sec:phie-oracles |
| $B \leq_T^p A$ | $B$可通过带有预言机$A$的机器在多项式时间内归约到$A$ | @sec:phie-oracles |
| $\Delta_{k+1}^p$ | 带有$\Sigma_k^p$中预言机的确定性机器在多项式时间内判定的集合 | @sec:phie-oracles |
| $\mathrm{DP}$ | $\mathrm{NP}$中一个集合与$\mathrm{coNP}$中一个集合的交集 | @sec:phie-few-questions |
| $\mathrm{P}^{\mathrm{NP}[\log]}$, $\mathrm{P}_{\parallel}^{\mathrm{NP}}$ | 分别向$\mathrm{NP}$提问$O(\log n)$个问题，以及向$\mathrm{NP}$并行提问，在多项式时间内判定的集合 | @sec:phie-few-questions |
| $\mathrm{ATIME}(T)$, $\mathrm{ASPACE}(S)$ | 由交替机器在时间$O(T)$内和空间$O(S)$内判定的集合 | @sec:phie-alternation |
| $\mathrm{AP}$, $\mathrm{AL}$, $\mathrm{APSPACE}$ | 交替多项式时间、对数空间和多项式空间 | @sec:phie-alternation |
| $L_B$ | 满足$B$包含长度为$n$的字的字$1^n$ | @sec:phie-two-oracles |
