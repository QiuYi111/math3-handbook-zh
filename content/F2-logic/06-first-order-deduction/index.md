---
title: 一阶逻辑的自然演绎
---

第3章给出了联结词的证明规则，第5章介绍了一阶公式及其含义。本章把两者结合起来。它在第3章的规则之外，增加了$\forall$、$\exists$和$=$的规则，并证明新系统只能推出有效结论。这些规则仿照了F1中证明的步骤。要证明“对所有$x$，$P(x)$”，我们任取一个$x$，并证明$P(x)$。要使用“存在一个$x$满足$P(x)$”，我们说“设$c$是这样的元素”，然后继续推导$c$。

::: figure fig:fnd-opening {fig=f2-fnd-opening width=0.95}
$\forall x \, (P(x) \wedge Q(x)) \to \forall x \, P(x)$的推导（左）以及同样的证明写成段落的版本（右）。彩色的步骤${\forall}\mathrm{I}$由$P(x)$推出$\forall x \, P(x)$。它是允许的，因为变量$x$在开放假设$\forall x \, (P(x) \wedge Q(x))$中不自由：“$x$是任意的”就是这个意思。
:::

@fig:fnd-opening展示了主要的新要点。“任意”这个词变成了对变量的条件，即特征变量条件，检查器可以检验它。没有这个条件，规则就会推出错误的陈述，如@sec:fnd-forall所示。

本章分为三部分。@sec:fnd-forall到@sec:fnd-equality给出量词和等式的规则，@sec:fnd-practice将这些规则应用于F1的定律、饮者公式以及群的公理。@sec:fnd-soundness证明每一个可导出的公式都是一个推论，@sec:fnd-theories将这一结果应用于理论及其一致性。@sec:fnd-checking将第3章的检查器扩展到新的规则，@sec:fnd-lean展示这些规则在Lean中作为战术的形式。

## 目标

学完本章后，你可以：

- 使用规则${\forall}\mathrm{I}$、${\forall}\mathrm{E}$、${\exists}\mathrm{I}$、${\exists}\mathrm{E}$以及等式规则，并检验它们的侧条件；
- 求一阶公式的推导，例如量词的否定律和饮者公式；
- 用推导上的归纳法证明可靠性定理，并用反模型说明某个公式没有推导。
- 证明有模型的理论是一致的，并陈述句子的演绎定理。
- 用程序检验一阶推导，并在同一遍检查中同时进行特征变量测试和其他测试。

## 先决条件

你需要第三章：推理规则、推导、开放与消去的假设，以及对推导的归纳（@def:pnd-rule、@def:pnd-derivation、@def:pnd-open-assumption、@def:pnd-derivable、@lem:pnd-induction-derivations、@alg:pnd-check）。你需要第四章的正确性定理和一致集合（@thm:psc-soundness、@def:psc-consistent）。你需要第五章的公式、自由变量、满足、蕴涵与代入（@def:fol-formula、@def:fol-free-occurrence、@def:fol-satisfaction、@def:fol-consequence、@def:fol-substitutable、@thm:fol-coincidence、@thm:fol-substitution）。你需要F1中的全称量词和存在量词，以及F1、第二章和第三章的证明。
