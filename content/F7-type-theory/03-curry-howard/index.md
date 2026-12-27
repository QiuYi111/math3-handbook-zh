---
title: 柯里–霍华德对应
---

第二章为每一个λ项赋予了类型，其规则类似于逻辑规则：规则${\to}\mathrm{E}$是假言推理，规则${\to}\mathrm{I}$在假设下证明一个蕴含式。本章表明这种相似性是精确的。类型是一个公式，该类型的项是该公式的直觉自然演绎推导，而项的归约步骤则消除了推导中的迂回路径。@fig:cuho-opening展示了推导与其对应的项并列。

::: figure fig:cuho-opening {fig=f7-cuho-opening width=1.0}
一种证明的两种形式。左侧是$(p \to q) \to (q \to r) \to p \to r$的自然演绎推导，其中$1$、$2$、$3$标注了前提以及消去这些前提的规则。右侧是其证明项$\lambda x_1{:}p \to q.\lambda x_2{:}q \to r.\lambda x_3{:}p.x_2(x_1 x_3)$，以树的形式呈现。每个标记为$n$的规则${\to}\mathrm{I}$是一个$\lambda x_n$，每个标记为${\to}\mathrm{E}$的规则是一个应用，每个带有标签$n$的前提是变量$x_n$。
:::

本章从布劳威尔、海廷和柯尔莫哥洛夫的解读出发：证明是一种构造，而柯里和霍华德的对应使这种解读变得精确。于是第2章的强规范化成为一个关于证明的定理：正规推导具有子公式性质，因此该逻辑是一致的，并且具有析取性质。搜索项和克里普克模型可以判定直觉主义逻辑能证明什么，哥德尔和根岑的翻译把经典逻辑嵌入其中。Go 包`examples/F7/cuho`检查文中关于公式的每一个断言。

## 目标

学完本章后，你可以：

- 将直觉逻辑中的公式视为类型，推导视为项，双向进行。
- 找出推导中的绕路，移除它们，并使用正常推导来证明一致性、子公式性质和析取性质。
- 通过查找项的方式，判断由$\to$、$\wedge$和$\bot$构成的公式是否能在直觉主义逻辑中导出；
- 为不可推导的公式构造 Kripke 反模型，并证明直觉逻辑对有限 Kripke 模型的可靠性和完备性；
- 通过双重否定将经典推导转化为直觉主义推导，并说明 Lean 对经典逻辑的处理方式。

## 先决条件

你需要第二章：typing 判定（@def:stlc-typing），@sec:stlc-rules的积与和，subject reduction（@thm:stlc-subject-reduction）以及 Tait 的方法（@sec:stlc-tait）。从 F2 中你需要自然演绎（@def:pnd-rule、@def:pnd-derivation），直觉逻辑（@def:pnd-intuitionistic）以及@alg:pnd-check的检查器，本章程序读取其推导的文本格式。从 F4 中你需要在 Lean 中将命题解释为类型（@def:typ-propositions-as-types）。
