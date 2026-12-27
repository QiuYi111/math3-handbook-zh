---
title: λ演算作为计算的模型
---

第1至第4章建立了三种计算模型：寄存器机、图灵机和部分递归函数。本章增加一个完全没有存储的模型。λ项是把函数写成规则，唯一的计算步骤是把规则应用于参数：$(\lambda x.\, M) N$变成$M$，其中把$x$代入$N$。Church 在1932年左右构建这一演算，作为逻辑的基础，它成为第一个证明某个问题不可判定的模型。

数被编码为迭代函数的项，因此$2$表示“把$f$应用两次”。递归来自满足$\mathsf{Y} F = F (\mathsf{Y} F)$的项$\mathsf{Y}$。用这两种编码，该演算恰好定义部分递归函数。这闭合了第4章的循环，在@fig:lcalc-opening中再次画出，其中@fig:murec-opening的虚线箭头现在变成了实线。

::: figure fig:lcalc-opening {fig=f5-lcalc-opening width=1.0}
本卷的四种模型。从一个模型指向另一个模型的箭头表示：第一个模型计算的每个部分函数都能在第二个模型中计算；标签说明如何做到。部分递归函数与λ演算之间的两个箭头分别是@prop:lcalc-recursive-definable和本章@thm:lcalc-equivalence的后半部分。
:::

步骤可以按任意顺序进行。Church–Rosser 定理说明结果与顺序无关；标准化定理说明，只要存在结果，某个固定顺序总能找到它。

Go 包`examples/F5/lambda`能解析并归约项、统计步数、把项翻译成组合子，因此你可以自己核对本章中的数字。

## 目标

学完本章后，你可以：

- 在λ项中代入而不发生变量捕获，并按正规序和应用序归约；
- 用并行归约证明 Church–Rosser 定理，并得出正规形式唯一的结论；
- 用 Church 数、真值和对进行计算，并用不动点定义递归；
- 证明：λ-可定义函数就是部分递归函数。
- 将λ项转换为组合子 $\mathsf{S}$ 和 $\mathsf{K}$。

## 预备知识

你需要 F1 中的约束变量（@sec:for-all-there-exists），以及 F2 中的代入与变量捕获（@def:fol-term-substitution、@def:fol-substitutable）。本卷中你需要部分函数（@def:rgm-partial-function）、原始递归与序列编码（@def:prec-primitive-recursive、@prop:prec-coding），以及 Kleene 正规形（@thm:murec-normal-form）。
