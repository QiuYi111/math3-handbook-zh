---
title: 本章小结
---

- 一个决策问题是一组二进制字符串，编码将实例写成字符串形式。在多项式时间内可以相互转换的编码会产生相同的复杂性类，但一进制数和二进制数不会（@def:npc-decision-problem，@def:npc-encoding，@def:npc-related，@prop:npc-encodings）。
- 图灵机每步读取并写入磁带的一个单元。在最坏情况下，回文只需一台单带机$(n + 1)(n + 2)/2$步，而字 RAM（word RAM）和图灵机可以用多项式损失相互模拟（@def:npc-turing-machine，@alg:npc-turing-run，@ex:npc-palindromes）。
- P 是一台机器能在多项式时间内判定的问题类。它不依赖于计算模型或相关的编码（@def:npc-class-p）。
- NP 是那些“是”实例有长度多项式的证书、且验证器能在多项式时间内检验证书的问题类。CLIQUE、HAM-CYCLE 和 SUBSET-SUM 都属于 NP，并且$\mathrm{P} \subseteq \mathrm{NP} \subseteq \mathrm{EXP}$（@def:npc-verifier，@def:npc-class-np，@alg:npc-verify-clique，@alg:npc-verify-hamiltonian，@alg:npc-verify-subset-sum，@thm:npc-p-in-np，@thm:npc-np-in-exp）。
- 多项式时间归约将一个问题的实例映射到另一个问题的实例，并保持答案。归约可以组合，P类和NP类问题都对其封闭（@def:npc-reduction、@thm:npc-reduction-transitive、@prop:npc-p-closed）。
- 补图将独立集问题转化为团问题，集合的补集将顶点覆盖问题转化为独立集问题，新增一个顶点将哈密顿路径问题转化为哈密顿环问题（@prop:npc-independent-clique，@prop:npc-cover-independent，@prop:npc-path-cycle）。
- 如果 NP 中的每个问题都能归约到某个问题，它就叫 NP-难的；如果它本身也在 NP 中，就叫 NP-完全的。若有一个 NP-完全问题属于 P，就会得到$\mathrm{P} = \mathrm{NP}$。对 CLIQUE，有一个判定过程，就能得到一个搜索过程，调用$n + 1$次（@def:npc-complete，@thm:npc-complete-in-p，@alg:npc-search-clique，@thm:npc-search-decision）。
- coNP 包含 NP 中问题的补集。P 属于 $\mathrm{NP} \cap \mathrm{coNP}$，而 $\mathrm{P} = \mathrm{NP}$ 或 $\mathrm{NP} = \mathrm{coNP}$ 是否成立仍是开放问题（@def:npc-class-conp，@fig:npc-landscape）。
- 在 Lean 中，问题是其实例上的谓词，验证器是可判定函数，而这份列表在 Mathlib 的带栈图灵机之上定义了多项式时间归约。
- Pratt 的证书表明素数属于 NP：一个原根和$p - 1$的分解，再加上其素因子的证书，一共占用$O((\log p)^2)$位。
