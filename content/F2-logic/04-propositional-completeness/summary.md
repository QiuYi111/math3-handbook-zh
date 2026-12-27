---
title: 本章小结
---

- 可靠性：如果$\Gamma \vdash \varphi$，则$\Gamma \models \varphi$（@thm:psc-soundness）。证明是对推导进行归纳，依据是一个关于开放假设的断言。一个反模型，即满足$\Gamma$但不满足$\varphi$的赋值，证明了$\Gamma \nvdash \varphi$；而@alg:psc-countermodel用DPLL搜索这样一个反模型。
- 一个三值表，其中$a \to b = 1$对应$a \leq b$，使每个规则都保持值$1$，但RAA除外。因此$p \vee \neg p$、$\neg \neg p \to p$以及Peirce定律在直觉主义逻辑中不可导出（@prop:psc-peirce-not-intuitionistic）。
- $\Gamma$在$\Gamma \nvdash \bot$（@def:psc-consistent）时是一致的。$\Gamma \nvdash \varphi$当且仅当$\Gamma \cup \{\neg \varphi\}$是一致的，一个集合是一致的当且仅当其每一个有限子集都是（@prop:psc-consistent-iff）。完备性等价于：每个一致的集合都是可满足的（@prop:psc-completeness-form）。
- 极大一致集对每个$\varphi$都包含$\varphi$或$\neg \varphi$，并且符合$\neg$、$\wedge$、$\vee$和$\to$的真值表（@prop:psc-maximal-properties）。Lindenbaum引理通过列出所有公式（@thm:psc-lindenbaum），把每个一致集扩充为一个极大一致集。
- $v(p) = 1$ 对 $p \in \Gamma^*$ 的赋值使得 $\Gamma^*$ 的公式完全成立（@lem:psc-truth-lemma）。因此，每个一致集合都是可满足的，且 $\Gamma \models \varphi$ 蕴含 $\Gamma \vdash \varphi$（@thm:psc-completeness，@cor:psc-strong-completeness）。
- 对于有限的$\Gamma$，真值表可以判定$\Gamma \vdash \varphi$是否成立（@cor:psc-decidable）。
- 紧致性：一组公式可满足，当且仅当它的每个有限子集都可满足（@thm:psc-compactness）。这由完备性和推导的有限性推出。一个含无穷多个条件的问题，例如序的扩展，可以化为公式集，只要它的每个有限部分都可解，整个问题就可解。
- König引理：一棵由二进制串构成的无穷树有一条无穷路径（@thm:psc-konig）。由部分赋值构成的树给出了紧致性的第二个证明（@thm:psc-compactness-konig）。由此，无限地图可以用四种颜色着色；一组瓷砖能铺满平面，当且仅当它能铺满每个有限正方形（@prop:psc-tiling）。
- 用Zorn引理，Lindenbaum引理和完备性对任意变量集都成立（@sec:psc-zorn）。
