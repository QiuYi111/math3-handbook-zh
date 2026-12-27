---
title: 本章小结
---

- 一阶语言是一组常量、函数和关系符号，每个函数和关系符号都有一个元数（@def:fol-language）。变量、联结词、$\forall$、$\exists$和$=$在每种语言中都相同。
- 项由变量和常量符号通过函数符号以波兰记法构建（@def:fol-term）。权重的计数表明，一个项只有一个读法（@thm:fol-unique-readability）。
- 公式由原子公式通过联结词和量词（@def:fol-formula）构成，它们也只有一个读法（@prop:fol-formula-readability）。在子公式$\forall x \, \psi$或$\exists x \, \psi$内部，$x$的出现是受约束的，其余的出现是自由的（@def:fol-free-occurrence）。一个句子没有自由出现（@def:fol-sentence）。
- 一个结构具有非空的论域，并对每个符号给出一个解释（@def:fol-structure）。表格给出了有限结构，一个二元关系符号的结构是一个有向图。
- 塔斯基递归定义了$\mathfrak{A} \models \varphi[s]$，对每个$a$在量词（@def:fol-satisfaction）处使用$s(x \mid a)$。仅自由变量重要（@thm:fol-coincidence），因此一个句子在结构中为真或为假。在有限结构上，@alg:fol-eval决定满足性。
- 一个句子集合的模型满足其中每一个句子（@def:fol-model）。当每个满足$\Gamma$的结构和赋值也满足$\varphi$时，$\Gamma \models \varphi$成立；一个有效公式在每个结构的每种赋值下都成立（@def:fol-consequence）。句子可以表达“至少有$n$个元素”和“恰好有$n$个元素”（@prop:fol-at-least-n）。
- 代入$\varphi[t/x]$会替换$x$的自由出现（@def:fol-term-substitution）。当$t$中的变量没有被捕获（@def:fol-substitutable）时，$\varphi[t/x]$对$t$的值所说的内容，正是$\varphi$对$x$所说的内容（@thm:fol-substitution）。先重命名约束变量（@prop:fol-renaming），就能使每次代入都安全。
- 子结构保持不含量词的公式（@prop:fol-substructure-qf），同构保持所有公式（@thm:fol-isomorphism-invariance）。因此，一个句子就能说明两个结构不同构，就像密度对$(\mathbb{Z}, <)$和$(\mathbb{Q}, <)$所起的作用一样。
- 每个公式都与一个所有量词均位于前面的公式逻辑等价（@thm:fol-prenex）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $c^{\mathfrak{A}}$ | 在结构$\mathfrak{A}$中符号的解释，也即$f^{\mathfrak{A}}$和$R^{\mathfrak{A}}$ | @sec:fol-structures |
| $\operatorname{FV}(\varphi)$ | 公式中具有自由出现的变量的集合 | @sec:fol-formulas |
| $t^{\mathfrak{A}}[s]$ | 一个结构在变量赋值下的项的值 | @sec:fol-satisfaction |
| $\mathfrak{A} \models \varphi[s]$ | 结构在变量赋值下满足公式 | @sec:fol-satisfaction |
| $\Gamma \models \varphi$ | $\varphi$ 在一阶逻辑中是 $\Gamma$ 的推论 | @sec:fol-models |
| $\varphi[t/x]$ | 公式 $\varphi$ 中每个自由出现的 $x$ 都替换为项 $t$ 后得到的公式 | @sec:fol-substitution |
| $\mathfrak{A} \cong \mathfrak{B}$ | 结构是同构的 | @sec:fol-isomorphism |
