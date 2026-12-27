---
title: 本章小结
---

- BHK解读把一个公式的证明读作一种构造，把一个蕴含式的证明读作一种方法（@def:cuho-bhk）。直觉主义逻辑就是这种解读的逻辑。
- 证明项是第2章的类型化项，带有$\bot$和$\operatorname{abort}$（@def:cuho-proof-term）。自然演绎的每个推导都有一个证明项，每个证明项也都有一个推导（@alg:cuho-extract、@prop:cuho-proof-to-term、@fig:cuho-opening），因此一个公式是直觉主义可推导的，当且仅当它有一个闭项（@thm:cuho-curry-howard）。
- 迂回是消去前一步中引入的连接词，或消去abort，或消去case，去掉它就是一步归约（@def:cuho-detour，@fig:cuho-detour，@alg:cuho-normalize）。每个证明项都有规范形（@thm:cuho-normalization，@lem:cuho-abort）。
- 规范项是引入、脊、脊的abort以及对脊的case（@lem:cuho-normal-shape），因此它们具有子公式性质（@thm:cuho-subformula）。这使得该逻辑一致（@prop:cuho-consistency），并赋予它析取性质（@prop:cuho-disjunction）。
- 对规范项的搜索可判定不含$\vee$的公式是否可居留（@alg:cuho-inhabit、@thm:cuho-inhabitation-decidable、@fig:cuho-search），其失败的树说明为什么皮尔士定律没有证明（@prop:cuho-peirce）。对于唯一连接词是$\to$的公式，该问题是PSPACE完全的（@thm:cuho-statman）。
- 克里普克模型（@def:cuho-kripke、@def:cuho-forcing、@lem:cuho-persistence、@fig:cuho-kripke）是可靠的（@prop:cuho-kripke-sound），并且借助素理论的标准模型，对有限模型是完备的（@thm:cuho-kripke-complete、@lem:cuho-prime、@lem:cuho-truth、@fig:cuho-canonical）。一个程序可找出反模型（@alg:cuho-kripke）。
- 否定翻译把经典逻辑嵌入直觉主义逻辑（@def:cuho-negative、@lem:cuho-stable、@prop:cuho-double-negation）。经典定律是控制算子的类型，Lean从公理中得到它们，这些公理不参与计算。
- $\to$、$\wedge$和真公式$\top$的证明项构成一个笛卡尔闭范畴，它是原子上的自由范畴，正如通往F6的链接一节所述。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Gamma \vdash_{\mathrm{i}} A$ | $A$ 可从 $\Gamma$ 直觉主义地推导出 | @sec:cuho-bhk |
| $\operatorname{abort}_A M$ | 由$\bot$的证明$M$构造的$A$的证明 | @sec:cuho-correspondence |
| $\operatorname{inl}_B M$, $\operatorname{inr}_A M$ | $A \vee B$的证明由$A$和$B$的证明构成 | @sec:cuho-correspondence |
| $\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$ | 对一个析取式的证明 $M$ 分情况讨论得到的证明 | @sec:cuho-correspondence |
| $E[M]$ | 主部为$M$的消去 | @sec:cuho-normalization |
| $\operatorname{Sub}(A)$ | $A$的所有子公式构成的集合 | @sec:cuho-normalization |
| $w \Vdash A$, $w \nVdash A$ | 世界$w$强制$A$，不强制$A$ | @sec:cuho-kripke |
| $A^{\mathrm{N}}$, $\Gamma^{\mathrm{N}}$ | 一个公式的负翻译，一组公式的负翻译 | @sec:cuho-classical |
