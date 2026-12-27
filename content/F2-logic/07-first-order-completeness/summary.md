---
title: 本章小结
---

- 哥德尔完备性定理指出，$T \models \varphi$蕴含$T \vdash \varphi$（@thm:henk-completeness）。它等价于模型存在定理：每一个一致的理论都有一个模型（@thm:henk-model-existence）。结合正确性，$\vdash$与$\models$是同一关系（@cor:henk-strong-completeness）。
- 证明分为四个步骤（@fig:henk-plan）：见证者、最大一致理论、项模型和真理引理。
- 每个句子$\exists x \, \varphi$都会引入一个新常量$c$以及见证公理$\exists x \, \varphi \to \varphi[c/x]$，并分阶段进行，即$\mathcal{L} \subseteq \mathcal{L}_1 \subseteq \mathcal{L}_2 \subseteq \cdots$（@def:henk-witness）。新常量就像变量一样使用（@lem:henk-new-constant）。所以，见证公理会保持理论的一致性，并且不会为$\mathcal{L}$证明出任何新句子（@thm:henk-witness-conservative）。
- 把第四章的林德鲍姆引理用于由$\mathcal{L}^{+}$中的句子组成的列表，就得到一个极大一致的亨金理论$T^{*}$（@thm:henk-lindenbaum）。它包含$\exists x \, \varphi$当且仅当它包含某个实例$\varphi[t/x]$（@prop:henk-maximal-properties）。
- 项模型的元素是闭项在可证相等意义下的等价类（@def:henk-term-model）。相等性的规则使它可以良定义，并且一个原子句在这个模型中为真，当且仅当该理论能推出它（@prop:henk-well-defined）。
- 真值引理指出，$T^{*}$的项模型恰好满足$T^{*}$中的句子（@thm:henk-truth-lemma）。证明是对连接词和量词的数量作归纳，其中$\exists$的情形用到了见证。
- 可数语言中的一致理论有一个可数模型（@cor:henk-countable-model）。借助佐恩引理，该定理对任意大小的语言都成立（@prop:henk-any-language）。
- 同余闭包用并查集计算：一个有限的闭等式集能推出哪些闭等式（@alg:henk-congruence-closure, @prop:henk-closure-correct）。
- 一个程序可以列出所有有效句子（@prop:henk-listable），但没有任何程序能判定句子的有效性（@thm:henk-church）。完备性属于逻辑范畴。第11章的不完备性涉及理论。
