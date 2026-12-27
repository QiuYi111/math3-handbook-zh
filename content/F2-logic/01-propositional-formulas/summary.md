---
title: 本章小结
---

- 符号是命题变量$p_0, p_1, \dots$、常量$\bot$、联结词$\neg, \wedge, \vee, \to, \leftrightarrow$和两个括号（@def:plf-propositional-variable）。公式是构造序列的最后一个字符串（@def:plf-formula）。每个公式要么是原子公式，要么是$\neg \psi$，要么是$(\psi \circ \chi)$，其中$\psi$和$\chi$是较短的公式（@lem:plf-forms）。
- 公式是对象语言中的字符串。关于它们的陈述，使用$\Rightarrow$、$\Leftrightarrow$和$\models$，属于元语言。
- 在每个公式中，左括号数减右括号数的计数为 0；对每个不是$\neg$串的非空真正前缀，该计数为正（@lem:plf-parenthesis-count）。所以公式的任何真正前缀都不是公式（@cor:plf-no-prefix）。
- 唯一可读性：每个公式只有一种形式，其组成部分也是唯一的（@thm:plf-unique-readability），所以每个公式只有一棵唯一的生成树。其证明是递归下降读法@alg:plf-parse。波兰记法不用括号也有唯一读法。
- 对公式的归纳：由原子情形和对每个联结词的一步，证明所有公式都有某性质（@thm:plf-induction-formulas）。对公式的递归：由在原子公式上的取值和对每个联结词的一条规则定义函数（@thm:plf-recursion-formulas）；唯一可读性保证它是良定义的。子公式、深度和变量都是这样定义的（@def:plf-subformula）。
- 真值赋值$v$恰好扩展为在所有公式上的一个函数$\overline{v}$，它遵循真值表（@thm:plf-valuation-extension）。$\varphi$的值只依赖于$v$在$\operatorname{var}(\varphi)$上的取值（@prop:plf-coincidence）。@alg:plf-eval和@alg:plf-truth-table计算取值和真值表。
- $\Gamma$可满足，是指某个$v$满足它的每个公式（@def:plf-satisfiable）。$\Gamma \models \varphi$是指，每个满足$\Gamma$的$v$都满足$\varphi$（@def:plf-consequence）；$\models \varphi$表示$\varphi$是重言式。$\Gamma \models \varphi$当且仅当$\Gamma \cup \{\neg \varphi\}$不可满足（@prop:plf-consequence-unsat）；$\Gamma \cup \{\varphi\} \models \psi$当且仅当$\Gamma \models \varphi \to \psi$（@prop:plf-semantic-deduction）。F1 的一个有效论证就是前提有限的蕴涵。
- 代入保持蕴涵关系和重言式（@prop:plf-substitution），因此含字母的定律对所有公式成立。用一个等价的子公式替换子公式，得到等价的公式（@prop:plf-replacement）。
- $n$个变量共有$2^{2^n}$个真值函数（@prop:plf-truth-function-count）。$p$和$\wedge$中由$n$个联结词构成的公式的个数由卡塔兰数给出（@prop:plf-catalan）。构造一个真值表所需时间的量级为$2^n \ell$，对变量较多的公式来说太耗时了。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\bot$ | 假常量，其值为0的常量公式 | @sec:plf-formulas |
| $\varphi \to \psi$ | 公式内的蕴含连接词 | @sec:plf-formulas |
| $\varphi \leftrightarrow \psi$ | 公式内部双条件联结词 | @sec:plf-formulas |
| $\operatorname{Sub}(\varphi)$ | 一个公式的子公式集合 | @sec:plf-induction |
| $\operatorname{var}(\varphi)$ | 公式中出现的变量集合 | @sec:plf-induction |
| $\overline{v}$ | 真值赋值$v$在所有公式上的扩展 | @sec:plf-valuations |
| $\Gamma \models \varphi$ | $\varphi$是$\Gamma$的语义后承 | @sec:plf-consequence |
| $\models \varphi$ | $\varphi$是永真式 | @sec:plf-consequence |
| $\theta[\psi/p]$ | 将公式$\theta$中每一个$p$替换为$\psi$所得到的公式 | @sec:plf-substitution |
